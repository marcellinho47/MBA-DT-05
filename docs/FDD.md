# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Status** | Pronto para implementação (sujeito à revisão de segurança da Sofia, `[09:46]`) |
| **Data** | 2026-12-01 |
| **Base** | [RFC](RFC.md) · [ADRs](adrs/README.md) · [PRD](PRD.md) · [Tracker](TRACKER.md) |
| **Módulo novo** | `src/modules/webhooks/` + entry-point `src/worker.ts` |

> **Convenção deste documento.** Tudo o que veio da reunião cita o timestamp (`[hh:mm] Nome`). Tudo o que vem do código cita o caminho do arquivo. Detalhes que **não foram discutidos** na reunião, mas são necessários para implementar, estão marcados com **[detalhamento FDD]** e devem ser confirmados na sessão de revisão com Bruno e Diego (`[09:50] Larissa`).

---

## 1. Contexto e motivação técnica

O OMS não tem nenhum mecanismo de notificação externa. Clientes B2B fazem polling em `GET /api/v1/orders` para descobrir mudanças de status (`[09:00] Marcos`). A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`, linhas 126–179) dentro de um `prisma.$transaction`, que:

1. carrega o pedido com itens;
2. valida a transição com `canTransition` (`src/modules/orders/order.status.ts`);
3. debita ou repõe estoque (`shouldDebitStock` / `shouldReplenishStock`);
4. atualiza `orders.status` e insere em `order_status_history`.

Fazer uma chamada HTTP dentro dessa transação está descartado (`[09:04] Bruno`, [ADR-001](adrs/ADR-001-outbox-no-mysql.md)). O evento precisa ser registrado de forma atômica com a mudança de status e entregue de forma assíncrona, confiável e verificável.

## 2. Objetivos técnicos

| # | Objetivo | Meta | Origem |
|---|---|---|---|
| OT-1 | Latência entre o commit da mudança de status e a primeira tentativa de entrega | p95 < 10 s; mínimo esperado ~2 s | `[09:02] Marcos`, `[09:10] Larissa` |
| OT-2 | Atomicidade entre a mudança de status e o registro do evento | 100%: nenhuma mudança comitada sem evento (quando há assinante) | `[09:40] Bruno` |
| OT-3 | Resiliência a indisponibilidade do cliente | Cobrir ~15 h de indisponibilidade sem perda | `[09:17] Diego` |
| OT-4 | Autenticidade e integridade | 100% dos envios assinados com HMAC-SHA256 | `[09:22] Sofia` |
| OT-5 | Isolamento | Worker em processo separado da API | `[09:11] Diego` |
| OT-6 | Aderência aos padrões | Zero dependências novas de logging ou erros; módulo no padrão existente | `[09:29]–[09:30]` |

## 3. Escopo e exclusões

**Incluso**
- Cadastro, listagem, edição, remoção e troca de secret de endpoints de webhook (`[09:31]–[09:33]`, `[09:21] Sofia`).
- Filtro de status por endpoint, aplicado na inserção na outbox (`[09:33]–[09:34]`).
- Outbox transacional, worker com polling, retry, DLQ e replay admin (ADR-001 a ADR-003).
- Histórico de entregas por endpoint (`[09:34] Marcos`).
- Assinatura HMAC e headers de entrega (`[09:44]–[09:45]`).

**Excluído** (com origem)

| Item | Situação | Origem |
|---|---|---|
| Webhooks inbound (cliente → OMS) | Fora de escopo | `[09:02] Marcos` |
| Notificação por email de falhas | Próxima fase | `[09:37] Larissa` |
| Dashboard visual para o cliente | Projeto separado (frontend) | `[09:40] Larissa` |
| Limite de taxa de envio por cliente | Observar e decidir depois | `[09:39] Larissa` |
| Vários workers em paralelo / ordem global | Futuro | `[09:13] Diego` |
| Arquivamento da outbox (~30 dias) | Fora desta feature | `[09:08] Diego` |
| Truncar payload grande | Descartado (erro em vez de truncar) | `[09:23] Sofia` |

---

## 4. Modelo de dados

Todas as tabelas usam UUID `@db.Char(36)`, no mesmo padrão de `prisma/schema.prisma` (`[09:51] Larissa`).

### 4.1 `webhook_endpoints`: configuração (`[09:21] Bruno`)

| Coluna | Tipo | Notas |
|---|---|---|
| `id` | Char(36) PK | uuid; enviado como `X-Webhook-Id` |
| `customer_id` | Char(36) FK → `customers.id` | vem do **body**, não do JWT (`[09:32] Larissa`) |
| `url` | VarChar(2048) | precisa ser `https://` (`[09:23] Sofia`) |
| `secret` | VarChar(128) | gerada pela plataforma (`[09:31] Marcos`) |
| `previous_secret` | VarChar(128) NULL | secret anterior, durante o grace period (`[09:21] Sofia`) |
| `previous_secret_expires_at` | DateTime NULL | `rotated_at + 24h` (`[09:21] Sofia`) |
| `event_statuses` | Json | lista de `OrderStatus` assinados (`[09:33] Marcos`) |
| `active` | Boolean, default true | (`[09:21] Bruno`) |
| `created_at` / `updated_at` | DateTime | padrão do schema |

Índice: `@@index([customer_id, active])` **[detalhamento FDD]**, usado pelo filtro na inserção.

### 4.2 `webhook_outbox`: eventos a entregar (`[09:06] Diego`)

| Coluna | Tipo | Notas |
|---|---|---|
| `id` | Char(36) PK | **é o `event_id`** / `X-Event-Id` (`[09:25] Diego`) |
| `webhook_id` | Char(36) FK → `webhook_endpoints.id` | uma linha por endpoint assinante **[detalhamento FDD]** |
| `order_id` | Char(36) | chave de ordenação lógica (`[09:12] Diego`) |
| `event_type` | VarChar(64) | `order.status_changed` (`[09:43] Diego`) |
| `payload` | Json | snapshot renderizado na inserção ([ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md)) |
| `status` | Enum `PENDING` · `PROCESSING` · `FAILED` · `DELIVERED` | os quatro estados citados em `[09:08] Diego` |
| `attempts` | Int, default 0 | |
| `next_attempt_at` | DateTime | controla o backoff **[detalhamento FDD]** |
| `last_error` | VarChar(500) NULL | |
| `request_id` | VarChar(64) NULL | `X-Request-Id` da chamada que originou a mudança, para correlação **[detalhamento FDD]** |
| `created_at` / `updated_at` | DateTime | |

Índices: `@@index([status, next_attempt_at])` e `@@index([created_at])`. Os índices em status e created_at são de `[09:08] Diego`; a composição com `next_attempt_at` é [detalhamento FDD].

> **Uma linha por endpoint.** Se o customer tem dois endpoints que assinam o mesmo status, são criadas duas linhas, cada uma com seu `event_id`. Assim cada endpoint tem estado, retry e DLQ independentes. **[detalhamento FDD]**

### 4.3 `webhook_deliveries`: histórico de tentativas (`[09:34] Marcos`)

| Coluna | Tipo | Notas |
|---|---|---|
| `id` | Char(36) PK | |
| `webhook_id` | Char(36) FK | |
| `event_id` | Char(36) | → `webhook_outbox.id` |
| `attempt` | Int | 1..N |
| `success` | Boolean | sucesso ou falha |
| `request_payload` | Json | payload enviado |
| `response_status` | Int NULL | NULL em caso de timeout ou erro de rede |
| `response_body` | Text NULL | tamanho máximo a confirmar na revisão **[detalhamento FDD]** |
| `duration_ms` | Int | tempo de resposta |
| `error_code` | VarChar(64) NULL | código `WEBHOOK_*` em caso de falha |
| `created_at` | DateTime | |

Índice: `@@index([webhook_id, created_at])`.

### 4.4 `webhook_dead_letter`: DLQ (`[09:18] Diego`)

| Coluna | Tipo | Notas |
|---|---|---|
| `id` | Char(36) PK | |
| `event_id` | Char(36) | `id` original da outbox, mantido no replay ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| `webhook_id` | Char(36) FK | |
| `payload` | Json | (`[09:18] Diego`) |
| `failure_reason` | VarChar(500) | motivo (`[09:18] Diego`) |
| `failed_at` | DateTime | timestamp (`[09:18] Diego`) |
| `replayed_at` | DateTime NULL | |
| `replayed_by_id` | Char(36) NULL FK → `users.id` | auditoria do replay (`[09:36] Sofia`) |

---

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox (dentro de `changeStatus`)

```
PATCH /api/v1/orders/:id/status
 └─ OrderService.changeStatus(id, input, userId)
     └─ prisma.$transaction(async (tx) => {
          1. tx.order.findUnique(...)                       [existente]
          2. canTransition(from, to)                        [existente]
          3. debitStock / replenishStock                    [existente]
          4. tx.order.update(status = to)                   [existente]
          5. tx.orderStatusHistory.create(...)              [existente]
          6. publishWebhookEvent(tx, order, from, to)       [NOVO]
             a. busca webhook_endpoints WHERE customer_id = order.customerId
                AND active = true
             b. filtra os que têm `to` em event_statuses       (`[09:34] Bruno`)
             c. nenhum assinante → return (não insere nada)   (`[09:34] Bruno`)
             d. para cada assinante: id = uuid(); renderiza payload snapshot;
                tx.webhookOutbox.create({ status: PENDING,
                  next_attempt_at: now(), attempts: 0, ... })
          7. refresh + return                               [existente]
        })
```

- Se o passo 6 lança exceção, a transação inteira faz **rollback** e a mudança de status não acontece (`[09:40] Bruno`). O erro sobe como 500 pelo `error.middleware.ts`, igual a qualquer falha de banco.
- `publishWebhookEvent` é uma **função** exportada pelo módulo de webhooks que recebe o `tx` (`Prisma.TransactionClient`, já tipado como `TxClient` em `order.service.ts`). Não é um repository injetado (`[09:41] Bruno/Diego`).
- `order.create` (status inicial `PENDING`) **não** gera evento: a feature trata **mudança** de status em `changeStatus` (`[09:40] Bruno`). **[detalhamento FDD: confirmar na revisão]**

### 5.2 Processamento pelo worker

```
src/worker.ts (bootstrap)
 └─ loop a cada 2 s                                       (`[09:09] Diego`)
     1. SELECT ... FROM webhook_outbox
          WHERE status = 'PENDING' AND next_attempt_at <= now()
          ORDER BY created_at ASC LIMIT :batch             (`[09:08] Diego`, `[09:12] Diego`)
     2. marca o lote como PROCESSING
     3. para cada evento, em sequência (preserva created_at):
        a. carrega o endpoint; se inativo → DLQ com
           WEBHOOK_ENDPOINT_INACTIVE, sem envio  [detalhamento FDD]
        b. body = JSON.stringify(payload); se > 64 KB → DLQ com
           WEBHOOK_PAYLOAD_TOO_LARGE, sem retry               (`[09:24] Larissa`)
        c. assina e monta os headers (seção 6.8)
        d. POST url, timeout de 10 s                          (`[09:42] Diego`)
        e. grava a linha em webhook_deliveries                 (`[09:34] Marcos`)
        f. 2xx → status = DELIVERED
           falha → fluxo 5.3
     4. espera 2 s e repete
```

- **Tamanho do lote**: "batch pequeno" (`[09:08] Diego`). Valor inicial sugerido: 50, como constante do módulo. **[detalhamento FDD]**
- **Ordem**: um único worker processando por `created_at` garante a ordem **por `order_id`** apenas no caminho feliz (`[09:12] Diego`). Ver a limitação em 5.3.
- **Shutdown**: `SIGINT`/`SIGTERM` interrompem o loop depois do lote atual e chamam `prisma.$disconnect()`, no mesmo padrão de `src/server.ts`.
- **Recuperação de crash**: no boot, o worker devolve para `PENDING` as linhas presas em `PROCESSING`. Isso pode gerar reenvio, o que é aceitável sob at-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)). **[detalhamento FDD]**

### 5.3 Retry com backoff

```
falha (não-2xx | erro de rede | timeout de 10 s)
 └─ attempts += 1
    ├─ attempts <= 5 → status = PENDING,
    │                  next_attempt_at = now() + BACKOFF[attempts-1]
    │                  BACKOFF = [1m, 5m, 30m, 2h, 12h]          (`[09:17] Diego`)
    └─ attempts > 5  → fluxo 5.4 (DLQ)
```

> **Interpretação de "5 tentativas".** São o envio inicial mais **5 retentativas** espaçadas por 1m/5m/30m/2h/12h. A soma dos intervalos dá 14 h 36 min, o que bate com "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`) e com "total 5 tentativas" do resumo (`[09:48] Larissa`), lido como 5 retentativas. **Confirmar na revisão.**

> **Limitação de ordem sob retry.** Enquanto o evento A de um pedido espera retry, um evento B posterior do mesmo pedido pode ser entregue antes. A garantia de `[09:12] Diego` vale para entregas sem falha. Isso é coerente com "não é garantia de ordering global" (`[09:13] Larissa`), mas deve ser documentado para o cliente. O `timestamp` e o `to_status` do payload permitem que ele reordene.

### 5.4 Dead-letter queue e replay

```
retentativas esgotadas | WEBHOOK_PAYLOAD_TOO_LARGE | WEBHOOK_ENDPOINT_INACTIVE
 └─ $transaction {
      insert webhook_dead_letter (event_id, webhook_id, payload,
                                  failure_reason, failed_at)   (`[09:18] Diego`)
      update webhook_outbox SET status = FAILED
    }
 └─ logger.warn('webhook_moved_to_dead_letter', ...)

POST /api/v1/admin/webhooks/dead-letter/:id/replay       (ADMIN, `[09:36] Larissa`)
 └─ $transaction {
      dead_letter.replayed_at IS NULL? senão 409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED
      update webhook_outbox (id = event_id) SET status = PENDING,
             attempts = 0, next_attempt_at = now()             (`[09:18] Diego`)
      update dead_letter SET replayed_at = now(), replayed_by_id = req.user.id
    }
 └─ logger.info('webhook_dead_letter_replayed', { userId, ... })  (`[09:36] Sofia`)
```

O replay **reaproveita a linha original da outbox**, então o `event_id` continua o mesmo e a deduplicação do cliente funciona ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).

### 5.5 Troca de secret

```
POST /api/v1/webhooks/:id/rotate-secret
 └─ previous_secret            = secret
    previous_secret_expires_at = now() + 24h        (`[09:21] Sofia`)
    secret                     = nova secret (crypto.randomBytes, 32 bytes, hex)
 └─ devolve a nova secret UMA vez
```

Uma segunda troca dentro do grace period substitui `previous_secret` pela secret vigente, e a mais antiga deixa de valer na hora. **[detalhamento FDD]**

---

## 6. Contratos públicos

Base: `/api/v1`, como em `src/app.ts`. Todos os endpoints exigem `Authorization: Bearer <jwt>` (`authenticate`). O replay de DLQ exige também role `ADMIN` (`[09:36] Larissa`). O CRUD aceita qualquer role autenticada (`[09:37] Sofia`). Os campos da API REST seguem o **camelCase** dos módulos existentes (por exemplo `customerId` em `order.schemas.ts`). O **payload enviado ao cliente** usa snake_case, como definido em `[09:43] Diego`.

Formato de erro: o padrão de `src/middlewares/error.middleware.ts`, ou seja `{ "error": { "code", "message", "details?" } }`.

### 6.1 `POST /webhooks`: cadastrar endpoint (`[09:31] Marcos`)

Request
```http
POST /api/v1/webhooks
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "customerId": "6f1c2a4e-9b7d-4c1e-8a2f-0d3b5e7f9a11",
  "url": "https://hooks.atlascomercial.com.br/oms/orders",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created` (a `secret` **só** aparece aqui e na troca de secret)
```json
{
  "id": "b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12",
  "customerId": "6f1c2a4e-9b7d-4c1e-8a2f-0d3b5e7f9a11",
  "url": "https://hooks.atlascomercial.com.br/oms/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_3f9a0c1e7b5d2a8f4e6c1b9d7a3f5e2c8b0d4a6f1e3c5b7d9a2f4e6c8b0d1a3f",
  "createdAt": "2026-12-01T13:00:00.000Z"
}
```

| Status | Quando |
|---|---|
| 201 | criado |
| 400 `VALIDATION_ERROR` | body inválido (Zod) |
| 400 `WEBHOOK_INVALID_URL` | URL não-HTTPS (`[09:23] Sofia`) |
| 400 `WEBHOOK_INVALID_EVENT_FILTER` | `events` vazio ou com valor fora de `OrderStatus` |
| 401 `UNAUTHORIZED` | sem token ou token inválido |
| 404 `NOT_FOUND` | `customerId` inexistente (reusa `NotFoundError('Customer')`) |

### 6.2 `GET /webhooks?customerId=`: listar endpoints de um customer (`[09:33] Bruno`)

Request
```http
GET /api/v1/webhooks?customerId=6f1c2a4e-9b7d-4c1e-8a2f-0d3b5e7f9a11&page=1&pageSize=20
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK` (formato de `paginated()` em `src/shared/http/response.ts`; **sem** `secret`)
```json
{
  "data": [
    {
      "id": "b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12",
      "customerId": "6f1c2a4e-9b7d-4c1e-8a2f-0d3b5e7f9a11",
      "url": "https://hooks.atlascomercial.com.br/oms/orders",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-01T13:00:00.000Z",
      "updatedAt": "2026-12-01T13:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

| Status | Quando |
|---|---|
| 200 | lista, possivelmente vazia |
| 400 `VALIDATION_ERROR` | `customerId` ausente ou não-uuid |
| 401 `UNAUTHORIZED` | |

### 6.3 `PATCH /webhooks/:id`: editar endpoint (`[09:33] Bruno`)

Request
```http
PATCH /api/v1/webhooks/b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

Response `200 OK`
```json
{
  "id": "b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12",
  "customerId": "6f1c2a4e-9b7d-4c1e-8a2f-0d3b5e7f9a11",
  "url": "https://hooks.atlascomercial.com.br/oms/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "updatedAt": "2026-12-01T14:10:00.000Z"
}
```

Campos editáveis: `url`, `events`, `active`. `customerId` e `secret` não podem ser editados aqui.

| Status | Quando |
|---|---|
| 200 | atualizado |
| 400 `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENT_FILTER` / `VALIDATION_ERROR` | |
| 401 `UNAUTHORIZED` | |
| 404 `WEBHOOK_NOT_FOUND` | id inexistente |

### 6.4 `DELETE /webhooks/:id`: remover endpoint (`[09:33] Bruno`)

```http
DELETE /api/v1/webhooks/b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12
Authorization: Bearer eyJhbGciOi...
```

Response `204 No Content` (sem corpo, como `OrderController.delete`)

| Status | Quando |
|---|---|
| 204 | removido |
| 401 `UNAUTHORIZED` | |
| 404 `WEBHOOK_NOT_FOUND` | |

Semântica: eventos `PENDING` desse endpoint ainda na outbox vão para a DLQ com `WEBHOOK_ENDPOINT_INACTIVE` quando o worker os pegar. **[detalhamento FDD]** O registro fica com `active = false` (soft delete) para manter a integridade com `webhook_deliveries` e `webhook_dead_letter`. **[detalhamento FDD]**

### 6.5 `POST /webhooks/:id/rotate-secret`: trocar secret (`[09:21] Sofia`)

```http
POST /api/v1/webhooks/b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12/rotate-secret
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`
```json
{
  "id": "b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12",
  "secret": "whsec_9c1e3a5f7b2d4e6a8c0f1b3d5e7a9c2f4b6d8e0a1c3f5b7d9e2a4c6f8b0d1e3",
  "previousSecretExpiresAt": "2026-12-02T14:30:00.000Z"
}
```

| Status | Quando |
|---|---|
| 200 | trocada |
| 401 `UNAUTHORIZED` | |
| 404 `WEBHOOK_NOT_FOUND` | |
| 409 `WEBHOOK_INACTIVE` | endpoint desativado **[detalhamento FDD]** |

### 6.6 `GET /webhooks/:id/deliveries`: histórico de entregas (`[09:34] Marcos`)

```http
GET /api/v1/webhooks/b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12/deliveries?page=1&pageSize=100
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK` (mais recentes primeiro; `pageSize` máximo de 100, como "os últimos 100")
```json
{
  "data": [
    {
      "id": "e1a3c5f7-2b4d-4e6a-8c0f-1b3d5e7a9c21",
      "eventId": "0b7e2d4a-6c8f-4a1e-9b3d-5f7a9c1e3b52",
      "attempt": 2,
      "success": false,
      "requestPayload": { "event_id": "0b7e2d4a-6c8f-4a1e-9b3d-5f7a9c1e3b52", "event_type": "order.status_changed", "...": "..." },
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "durationMs": 412,
      "errorCode": "WEBHOOK_DELIVERY_FAILED",
      "createdAt": "2026-12-01T14:01:02.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

| Status | Quando |
|---|---|
| 200 | |
| 400 `VALIDATION_ERROR` | `pageSize` > 100 |
| 401 `UNAUTHORIZED` | |
| 404 `WEBHOOK_NOT_FOUND` | |

### 6.7 `POST /admin/webhooks/dead-letter/:id/replay`: replay de DLQ (`[09:18] Diego`, `[09:35] Diego`)

```http
POST /api/v1/admin/webhooks/dead-letter/7d9f1b3e-5a2c-4e8f-a0b1-c3d5e7f9a1b4/replay
Authorization: Bearer <jwt com role ADMIN>
```

Response `202 Accepted` (o reenvio acontece de forma assíncrona pelo worker)
```json
{
  "deadLetterId": "7d9f1b3e-5a2c-4e8f-a0b1-c3d5e7f9a1b4",
  "eventId": "0b7e2d4a-6c8f-4a1e-9b3d-5f7a9c1e3b52",
  "status": "PENDING",
  "replayedAt": "2026-12-02T09:15:00.000Z",
  "replayedById": "a9c1e3f5-7b2d-4f6a-8c0e-1d3f5a7b9c20"
}
```

| Status | Quando |
|---|---|
| 202 | evento recolocado como pendente |
| 401 `UNAUTHORIZED` | |
| 403 `FORBIDDEN` | role diferente de `ADMIN` (`requireRole('ADMIN')`) |
| 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND` | |
| 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | já reprocessado |

### 6.8 Contrato de saída: o request que o cliente recebe

```http
POST https://hooks.atlascomercial.com.br/oms/orders
Content-Type: application/json
X-Event-Id: 0b7e2d4a-6c8f-4a1e-9b3d-5f7a9c1e3b52
X-Webhook-Id: b2d4f6a8-1c3e-4f5a-9b7d-2e4f6a8c0d12
X-Timestamp: 2026-12-01T14:00:03.120Z
X-Signature: sha256=5d7f9b1e3a...c2e4

{
  "event_id": "0b7e2d4a-6c8f-4a1e-9b3d-5f7a9c1e3b52",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-01T14:00:01.004Z",
  "order_id": "c3e5a7f9-1b2d-4c6e-8a0f-2d4b6e8a0c13",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a4e-9b7d-4c1e-8a2f-0d3b5e7f9a11",
  "total_cents": 15990
}
```

| Header | Conteúdo | Origem |
|---|---|---|
| `Content-Type` | `application/json` | `[09:44] Diego` |
| `X-Event-Id` | UUID do evento, estável entre retries e replay | `[09:25] Diego` |
| `X-Webhook-Id` | id do endpoint cadastrado | `[09:44] Sofia`, `[09:45] Diego` |
| `X-Timestamp` | ISO 8601 do **envio**, para o cliente detectar replay | `[09:44] Diego` |
| `X-Signature` | `sha256=` + HMAC-SHA256 hex do **corpo bruto** com a secret do endpoint | `[09:20]–[09:22] Sofia` |

- `timestamp` (no body) é o momento da **mudança de status**; `X-Timestamp` é o momento do **envio**.
- `order_number` segue o formato `ORD-000123`, gerado por `reserveOrderNumber` em `order.service.ts`.
- Sem `items` (`[09:43] Diego`). Detalhes via `GET /api/v1/orders/:id`.
- **Grace period de troca de secret**: enquanto `previous_secret_expires_at > now()`, `X-Signature` leva as duas assinaturas separadas por vírgula (`sha256=<nova>,sha256=<antiga>`), e o cliente aceita se qualquer uma bater. **[detalhamento FDD: validar com Sofia]**
- **Resposta esperada do cliente**: qualquer `2xx` em até 10 s conta como sucesso. O corpo da resposta é ignorado (só fica gravado no histórico).

---

## 7. Matriz de erros

Todos os erros HTTP herdam de `AppError` (`src/shared/errors/app-error.ts`), seguindo o padrão de `src/shared/errors/http-errors.ts`, com prefixo `WEBHOOK_` (`[09:28] Bruno`, `[09:29] Larissa`).

| Código | HTTP | Classe base | Quando | Origem |
|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | `AppError` | endpoint inexistente | `[09:28] Bruno` |
| `WEBHOOK_INVALID_URL` | 400 | `BadRequestError` | URL não-HTTPS ou malformada | `[09:28] Bruno`, `[09:23] Sofia` |
| `WEBHOOK_SECRET_REQUIRED` | n/a (worker) | `AppError` | endpoint sem secret válida no envio → DLQ | `[09:28] Bruno` |
| `WEBHOOK_INVALID_EVENT_FILTER` | 400 | `BadRequestError` | `events` vazio ou com status inválido | [detalhamento FDD] (`[09:33] Marcos`) |
| `WEBHOOK_INACTIVE` | 409 | `ConflictError` | troca de secret em endpoint inativo | [detalhamento FDD] |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `AppError` | DLQ inexistente no replay | [detalhamento FDD] (`[09:35] Diego`) |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `ConflictError` | replay duplicado | [detalhamento FDD] |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | n/a (worker) | n/a | corpo > 64 KB → DLQ sem retry | `[09:24] Larissa` |
| `WEBHOOK_DELIVERY_TIMEOUT` | n/a (worker) | n/a | sem resposta em 10 s → retry | `[09:42] Diego` |
| `WEBHOOK_DELIVERY_FAILED` | n/a (worker) | n/a | resposta não-2xx ou erro de rede → retry | `[09:15] Diego` |
| `WEBHOOK_RETRIES_EXHAUSTED` | n/a (worker) | n/a | 5 retentativas esgotadas → DLQ | `[09:17] Larissa` |
| `WEBHOOK_ENDPOINT_INACTIVE` | n/a (worker) | n/a | endpoint desativado ou removido com evento pendente → DLQ | [detalhamento FDD] |

**Observações de implementação**
- `NotFoundError` sempre gera o código `NOT_FOUND`. Para ter `WEBHOOK_NOT_FOUND`, crie uma classe `WebhookNotFoundError extends AppError` com status 404.
- `validate.middleware.ts` converte todo `ZodError` em `VALIDATION_ERROR`. Por isso a checagem de HTTPS tem de lançar `WEBHOOK_INVALID_URL` no **service** (ou num `refine` tratado lá), senão o código específico se perde.
- Os códigos de worker não viram resposta HTTP. Eles são gravados em `webhook_deliveries.error_code`, `webhook_dead_letter.failure_reason` e nos logs.

---

## 8. Estratégias de resiliência

| Aspecto | Estratégia | Origem |
|---|---|---|
| Atomicidade | Outbox na mesma transação; falha na outbox → rollback | `[09:40] Bruno` |
| Timeout | 10 s por chamada (`AbortController` + `fetch` nativo do Node ≥ 20, sem dependência nova) | `[09:42] Diego`; `package.json` `engines.node >= 20` |
| Retries | 5 retentativas, 1m/5m/30m/2h/12h | `[09:17] Larissa` |
| Backoff | Agendado via `next_attempt_at` (o worker não "dorme" por evento) | [detalhamento FDD] |
| Falha permanente | DLQ em `webhook_dead_letter` | `[09:18] Diego` |
| Fallback | Replay manual por ADMIN. **Email não é fallback nesta fase** | `[09:18] Diego`, `[09:37] Larissa` |
| Payload anormal | > 64 KB → erro e DLQ, sem truncar | `[09:23] Sofia`, `[09:24] Diego` |
| Isolamento | Worker em processo próprio com `PrismaClient` próprio | `[09:11] Diego`, `[09:30] Bruno` |
| Crash do worker | `PROCESSING` órfão volta para `PENDING` no boot (at-least-once) | [detalhamento FDD] |
| Cliente lento | O timeout limita o impacto; o envio é sequencial, então um cliente lento atrasa o lote, até 10 s por evento | `[09:42] Diego` |

---

## 9. Observabilidade

O projeto usa **Pino** (`src/shared/logger/index.ts`), com logs JSON e `requestId` por request (`src/middlewares/request-logger.middleware.ts`). Não há biblioteca de métricas nem de tracing distribuído no `package.json`, e nenhuma será adicionada (`[09:29] Bruno`). Métricas e tracing são, portanto, **derivados de logs estruturados e das tabelas**.

### 9.1 Logs (Pino, nomes no padrão `snake_case` de `server_started` e `http_request`)

| Evento | Nível | Campos |
|---|---|---|
| `webhook_event_enqueued` | info | `eventId`, `webhookId`, `orderId`, `toStatus`, `requestId` |
| `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `attempt`, `responseStatus`, `durationMs` |
| `webhook_delivery_failed` | warn | `eventId`, `webhookId`, `attempt`, `errorCode`, `responseStatus?`, `nextAttemptAt` |
| `webhook_moved_to_dead_letter` | warn | `eventId`, `webhookId`, `failureReason` |
| `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `userId` (**auditoria**, `[09:36] Sofia`) |
| `webhook_secret_rotated` | info | `webhookId`, `userId` (**nunca** a secret) |
| `worker_started` / `worker_shutdown` / `worker_batch_processed` | info / debug | `batchSize`, `durationMs` |

**Redação de secrets**: acrescentar `'*.secret'`, `'*.previousSecret'` e `'*.previous_secret'` a `redactPaths` em `src/shared/logger/index.ts` (risco citado em `[09:22] Diego`).

### 9.2 Métricas (derivadas)

| Métrica | Como obter | Uso |
|---|---|---|
| Latência de entrega (commit → 1ª tentativa) | `webhook_deliveries.created_at − webhook_outbox.created_at` (attempt = 1) | OT-1, meta p95 < 10 s |
| Taxa de sucesso na 1ª tentativa | `success` por `attempt = 1` | saúde dos clientes |
| Profundidade da outbox | `COUNT(*) WHERE status = 'PENDING' AND next_attempt_at <= now()` | detectar worker parado ou atrasado |
| Idade do evento pendente mais antigo | `now() − MIN(created_at)` dos pendentes prontos | alerta de atraso |
| Tamanho da DLQ | `COUNT(*) WHERE replayed_at IS NULL` | operação e suporte |
| Volume por cliente/minuto | contagem de `webhook_event_enqueued` por `customerId` | insumo para a questão aberta de limite de taxa (`[09:39] Larissa`) |

### 9.3 Tracing (correlação)

Cadeia de IDs ponta a ponta, sem dependências novas:

```
X-Request-Id (request-logger) ──▶ webhook_outbox.request_id ──▶ event_id
   ──▶ X-Event-Id (header ao cliente) ──▶ webhook_deliveries.event_id ──▶ logs do worker
```

Com `requestId` dá para ir da chamada `PATCH /orders/:id/status` até cada tentativa de entrega. Com `event_id`, o cliente e o suporte falam do mesmo evento.

---

## 10. Integração com o sistema existente

| Arquivo | Tipo | Como o módulo de webhooks se integra |
|---|---|---|
| `src/modules/orders/order.service.ts` | **alterado** | Em `changeStatus`, depois de `tx.orderStatusHistory.create(...)` e antes do refresh, chamar `await publishWebhookEvent(tx, order, from, to)`. Usa o `tx` e o tipo `TxClient` que já existem. Nenhum construtor muda (`[09:41] Bruno`). |
| `src/modules/orders/order.status.ts` | referência | `OrderStatus` e a máquina de estados definem os valores válidos para o filtro `events` (`z.nativeEnum(OrderStatus)`, como em `order.schemas.ts`). |
| `src/shared/errors/app-error.ts` | referência | Base das novas classes `WebhookNotFoundError` e `WebhookDeadLetterNotFoundError`. |
| `src/shared/errors/http-errors.ts` / `src/shared/errors/index.ts` | **alterado** | Novas subclasses com códigos `WEBHOOK_*`, exportadas pelo `index.ts`. `BadRequestError` e `ConflictError` são reaproveitadas com código customizado. |
| `src/middlewares/error.middleware.ts` | **sem alteração** | Já trata `AppError`, `ZodError` e Prisma; os erros novos saem no formato padrão (`[09:29] Bruno`). |
| `src/middlewares/auth.middleware.ts` | **sem alteração** | `authenticate` em todas as rotas; `requireRole('ADMIN')` no replay, como em `src/modules/users/user.routes.ts` (`[09:36] Larissa`). |
| `src/middlewares/validate.middleware.ts` | **sem alteração** | `validate({ body, params, query })` com os schemas de `webhook.schemas.ts`. |
| `src/shared/logger/index.ts` | **alterado** | Acrescentar os caminhos de secret em `redactPaths`; API e worker usam o mesmo `logger`. |
| `src/shared/http/response.ts` | referência | `paginated()` nas listagens de webhooks e deliveries. |
| `src/config/database.ts` | referência | O worker chama `createPrismaClient()` para ter sua própria instância (`[09:30] Bruno`). |
| `src/config/env.ts` | referência | O worker valida o mesmo `DATABASE_URL` / `LOG_LEVEL`; nenhuma variável nova é obrigatória. |
| `src/server.ts` | referência | Modelo de bootstrap e shutdown para `src/worker.ts` (`[09:11] Larissa`). |
| `src/app.ts` | **alterado** | Em `buildControllers`, instanciar `WebhookRepository` → `WebhookService` → `WebhookController` e expor em `Controllers`. |
| `src/routes/index.ts` | **alterado** | `router.use('/webhooks', buildWebhookRouter(...))` e `router.use('/admin/webhooks', buildWebhookAdminRouter(...))`. |
| `src/middlewares/request-logger.middleware.ts` | referência | `req.id` propagado até `publishWebhookEvent` e gravado em `webhook_outbox.request_id`. |
| `prisma/schema.prisma` | **alterado** | Modelos `WebhookEndpoint`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter`; relações com `Customer` e `User`; migration nova em `prisma/migrations/`. |
| `package.json` | **alterado** | Scripts `"worker": "node --env-file=.env dist/worker.js"` e `"worker:dev": "tsx watch --env-file=.env src/worker.ts"`, no padrão de `start`/`dev`. |
| `tests/helpers/factories.ts` | **alterado** | Factories `createTestWebhook(...)` para os testes novos. |

**Arquivos novos**

```
src/worker.ts
src/modules/webhooks/
├── webhook.controller.ts
├── webhook.service.ts           # CRUD, troca de secret, deliveries, replay
├── webhook.repository.ts
├── webhook.routes.ts            # /webhooks e /admin/webhooks
├── webhook.schemas.ts           # Zod
├── webhook.errors.ts            # classes WEBHOOK_*
├── webhook.publisher.ts         # publishWebhookEvent(tx, order, from, to)
├── webhook.signer.ts            # HMAC-SHA256 (node:crypto)
└── webhook.worker.ts            # loop de polling, envio, retry, DLQ  (`[09:28] Bruno`)
tests/webhooks.test.ts
```

---

## 11. Dependências e compatibilidade

| Item | Situação |
|---|---|
| Novas dependências npm | **Nenhuma.** `node:crypto` (HMAC, `randomBytes`), `fetch`/`AbortController` nativos (Node ≥ 20, `package.json`), `uuid` 11.0.3 já instalado, Zod 3.23.8, Pino 9.5.0, Prisma 5.22.0 |
| Banco | MySQL existente; migration aditiva (4 tabelas novas, nenhuma coluna alterada) |
| API existente | **Compatível.** `PATCH /orders/:id/status` mantém o contrato; só a latência cresce marginalmente |
| Processo | Novo processo `worker` precisa ser implantado junto com a API |
| Clientes | Precisam expor um endpoint HTTPS, validar `X-Signature` e deduplicar por `X-Event-Id` (portal do desenvolvedor, `[09:26] Marcos`) |
| Revisão | Pelo menos 2 dias úteis de revisão de segurança (Sofia) antes do deploy (`[09:46] Sofia`) |

## 12. Critérios de aceite técnicos

1. Uma mudança de status com assinante gera exatamente uma linha `PENDING` por endpoint assinante, **na mesma transação**. Um teste que força erro na inserção mostra que `orders.status` e `order_status_history` não mudaram.
2. Uma mudança de status sem assinante para o `to_status` não gera linha na outbox.
3. Com o worker rodando, o primeiro envio acontece em ≤ 10 s após o commit (p95 em teste de carga leve).
4. O request de saída tem os 5 headers da seção 6.8. `X-Signature` é verificável com HMAC-SHA256(secret, corpo bruto).
5. Uma resposta não-2xx ou um timeout de 10 s agenda retry nos intervalos 1m/5m/30m/2h/12h; depois da 5ª retentativa falha, existe uma linha em `webhook_dead_letter` e a outbox fica `FAILED`.
6. Replay com role `OPERATOR` → 403; com `ADMIN` → 202, mesmo `event_id`, `replayed_by_id` preenchido e log `webhook_dead_letter_replayed`.
7. Cadastrar com `http://` → 400 `WEBHOOK_INVALID_URL`.
8. A `secret` aparece só nas respostas de criação e troca; nunca em `GET`, nos logs ou no histórico.
9. Depois da troca, assinaturas com a secret antiga continuam válidas por 24 h e deixam de valer depois.
10. Um payload > 64 KB vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`, sem retentativa.
11. A API e o worker sobem e caem de forma independente (`npm run dev` e `npm run worker:dev`).
12. `npm run lint` e `npm test` passam; os testes existentes em `tests/orders.test.ts` continuam verdes.

## 13. Riscos e mitigação

| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| Inserção na outbox deixa `changeStatus` mais lento ou com mais deadlocks | Baixa | Médio | Uma consulta indexada (`customer_id, active`) e um INSERT por assinante; medir a duração de `PATCH /orders/:id/status` via `http_request.durationMs` |
| Eventos entregues fora de ordem durante retry | Média | Baixo | Documentado (seção 5.3); o payload traz `timestamp` e `to_status`; os clientes não pediram ordem global (`[09:14] Marcos`) |
| Alguém sobe dois workers e quebra a ordem | Baixa | Médio | Documentar como restrição de deploy (`[09:13] Larissa`); evolução registrada no RFC (Q-3) |
| Vazamento de secret (logs nossos ou do cliente) | Média | Alto | Redact no Pino, secret exibida uma vez, troca com 24 h (`[09:22] Diego`) |
| Secret guardada de forma recuperável no banco | Média | Alto | Criptografia em repouso a decidir na revisão da Sofia (`[09:46] Sofia`) |
| Cliente lento atrasa o lote (envio sequencial) | Média | Médio | Timeout de 10 s; monitorar a idade do pendente mais antigo; limite de taxa e paralelismo seguem em aberto (`[09:39] Larissa`) |
| Outbox cresce sem limite | Alta (longo prazo) | Baixo | Índices; arquivamento em fase futura (`[09:08] Diego`) |
| Worker cai em silêncio | Baixa | Alto | Métrica de idade do pendente mais antigo; log `worker_started`; processo supervisionado |
