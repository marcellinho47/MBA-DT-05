# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autor** | Larissa (Tech Lead). Abertura do doc de design combinada em `[09:50] Larissa` |
| **Status** | Em revisão |
| **Data** | 2026-12-01 (baseado na reunião técnica de quinta-feira, 09:00) |
| **Revisores** | Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Segurança) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B sobre mudanças de status de pedidos por **webhooks de saída**. Quando `OrderService.changeStatus` muda um status, o evento é gravado numa **outbox no MySQL**, na mesma transação. Um **worker em processo separado** lê essa outbox a cada **2 s** e entrega o evento por HTTPS, **assinado com HMAC-SHA256** usando uma secret própria do endpoint. A garantia é **at-least-once**: cada evento leva um `X-Event-Id` para o cliente descartar duplicatas, e há **5 retries** com backoff exponencial antes de o evento ir para uma **DLQ** com replay manual. Nenhuma infraestrutura nova: mesmo banco, mesma stack, padrões do projeto. Estimativa: **3 sprints**, incluindo revisão de segurança (`[09:47] Larissa`).

## 2. Contexto e problema

- Três clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) pediram formalmente para ser notificados em tempo real quando o status de seus pedidos muda. Hoje fazem polling em `GET /orders`, o que deixa a integração lenta e cara para eles (`[09:00] Marcos`).
- Para os clientes, "tempo real" é **menos de 10 segundos** (`[09:02] Marcos`).
- Risco de negócio: a Atlas sinalizou que pode migrar para um concorrente se a feature não sair até o fim do trimestre (`[09:00] Marcos`); depois pediu entrega até o fim de novembro (`[09:45] Marcos`).
- O OMS atual não tem nenhum mecanismo de eventos, filas ou notificação externa. A mudança de status é uma transação Prisma que atualiza `orders`, insere em `order_status_history` e movimenta estoque (`src/modules/orders/order.service.ts`; `[09:04] Bruno`).
- O fluxo é só de saída: os clientes recebem, não enviam (`[09:02] Marcos`, `[09:03] Sofia`).

## 3. Proposta técnica

```
 API (src/server.ts)                        Worker (src/worker.ts, processo separado)
 ┌───────────────────────────────┐          ┌─────────────────────────────────────┐
 │ PATCH /orders/:id/status      │          │ loop a cada 2 s                     │
 │  └─ OrderService.changeStatus │          │  ├─ lê pendentes (created_at asc)   │
 │      $transaction {           │  MySQL   │  ├─ assina HMAC-SHA256 + headers    │
 │        update orders          │ ───────▶ │  ├─ POST https://cliente (10 s)     │
 │        insert status_history  │  outbox  │  ├─ 2xx → entregue                  │
 │        publishWebhookEvent(tx)│          │  ├─ falha → retry 1m/5m/30m/2h/12h  │
 │      }                        │          │  └─ esgotou → webhook_dead_letter   │
 └───────────────────────────────┘          └─────────────────────────────────────┘
```

Componentes da proposta:

1. **Módulo `src/modules/webhooks/`** com a mesma estrutura dos demais módulos: CRUD de configuração de endpoints, histórico de entregas e replay de DLQ ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).
2. **Captura transacional**: `publishWebhookEvent(tx, order, fromStatus, toStatus)` é chamada dentro do `changeStatus`. Ela só grava evento se algum webhook ativo do customer assina aquele status, e grava o payload já pronto, como foto do pedido naquele momento ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md)).
3. **Entrega assíncrona** por um worker com polling de 2 s, rodando como processo separado com seu próprio `PrismaClient` ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)).
4. **Resiliência**: timeout de 10 s, 5 tentativas com backoff exponencial, DLQ em tabela separada e replay manual restrito a ADMIN ([ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)).
5. **Segurança**: HMAC-SHA256 sobre o corpo, secret por endpoint com troca e 24 h de convivência entre a antiga e a nova, HTTPS obrigatório, payload de no máximo 64 KB ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md)).
6. **Semântica de entrega**: at-least-once, com deduplicação feita pelo cliente via `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).

Contratos HTTP, modelo de dados, fluxos passo a passo, matriz de erros e observabilidade estão no [FDD](FDD.md).

## 4. Alternativas consideradas

| # | Alternativa | Trade-off que levou ao descarte | Origem |
|---|---|---|---|
| ALT-1 | **Disparo HTTP síncrono dentro de `changeStatus`** | Um cliente lento travaria mudanças de status de outros pedidos, e uma falha no cliente forçaria um rollback indevido da mudança de status. | `[09:04] Bruno`, `[09:06] Diego` |
| ALT-2 | **Fila em Redis Streams / Redis Cluster** | Daria reatividade, mas exigiria subir e operar infraestrutura nova. Overengineering para um time pequeno, quando a outbox no MySQL resolve. | `[09:07] Larissa`, `[09:07] Diego` |
| ALT-3 | **Trigger do banco para acordar o worker** | MySQL não tem `NOTIFY/LISTEN`; a trigger não avisa processo externo e exigiria gambiarras. Polling de 2 s já atende os < 10 s. | `[09:09] Bruno`, `[09:09] Diego` |
| ALT-4 | **Garantia exactly-once** | Exigiria coordenação dos dois lados e muito mais complexidade; at-least-once com event_id é o padrão de mercado. | `[09:25] Diego` |
| ALT-5 | **Secret global da plataforma** | Um vazamento comprometeria todos os clientes de uma vez. | `[09:21] Sofia` |

## 5. Questões em aberto

| # | Questão | Situação | Origem |
|---|---|---|---|
| Q-1 | **Limitar a taxa de envio por cliente**: com 50 pedidos mudando de status em um minuto, enviamos 50 chamadas? | Fora do escopo agora. **Observar em produção e decidir depois.** | `[09:38] Diego`, `[09:39] Larissa` |
| Q-2 | **Endurecer as permissões do CRUD de configuração** (hoje qualquer role autenticada) | "Por enquanto sim. Mais pra frente a gente pode endurecer." Ainda sem decisão. | `[09:36] Marcos`, `[09:37] Sofia` |
| Q-3 | **Escalar para mais de um worker** sem perder a ordem por pedido (particionar por `order_id` ou usar lock pessimista) | Adiado; "problema do futuro". | `[09:13] Diego`, `[09:13] Larissa` |
| Q-4 | **Avisar o cliente por email** quando o webhook falha repetidamente | Adiado para a próxima fase, depois de medir o impacto. | `[09:37] Marcos`, `[09:37] Larissa` |
| Q-5 | **Arquivar linhas entregues da outbox** (~30 dias) | Fora do escopo desta feature; política a definir. | `[09:08] Diego` |

## 6. Impacto e riscos

**Impacto no sistema existente**
- `src/modules/orders/order.service.ts`: `changeStatus` ganha uma chamada a mais dentro da transação. A transação fica um pouco mais longa, e uma falha na outbox passa a causar rollback da mudança de status (comportamento desejado; `[09:40] Bruno`).
- Novo processo para implantar e monitorar (`npm run worker`) e novas tabelas no `prisma/schema.prisma`.
- Clientes passam a ter de deduplicar por `X-Event-Id` e validar a assinatura, o que será documentado no portal do desenvolvedor (`[09:26] Marcos`).

**Riscos principais**

| Risco | Mitigação |
|---|---|
| Entregas fora de ordem se alguém subir mais de um worker | Single-worker documentado como limitação conhecida; ordem só por `order_id` (`[09:13] Larissa`) |
| Vazamento de secret pelo cliente | Secret por endpoint e troca com 24 h de convivência (`[09:21]–[09:22] Sofia`, `[09:22] Diego`) |
| Estouro de prazo com a Atlas | Estimativa de 3 sprints com a revisão de segurança já incluída (`[09:46]–[09:47] Larissa`) |
| Falhas no código de HMAC ou geração de secret | Revisão dedicada da Sofia (pelo menos 2 dias úteis) antes do deploy (`[09:46] Sofia`) |
| Crescimento da outbox | Índices em `status` e `created_at`; arquivamento endereçado depois (Q-5) (`[09:08] Diego`) |

## 7. Decisões relacionadas

- [ADR-001: Padrão Outbox no MySQL existente](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado com polling de 2 segundos](adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-004: Assinatura HMAC-SHA256 com secret por endpoint](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md)
- [ADR-005: Entrega at-least-once com `X-Event-Id`](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Payload snapshot na inserção](adrs/ADR-007-payload-snapshot-na-insercao.md)
