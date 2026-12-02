# Tracker de Rastreabilidade

Mapeia cada item registrado em [PRD](PRD.md), [RFC](RFC.md), [FDD](FDD.md) e [ADRs](adrs/README.md) até sua origem: a transcrição da reunião (`TRANSCRICAO.md`) ou o código-fonte do repositório.

- **Fonte `TRANSCRICAO`**: Localização = `[hh:mm] Nome` da fala que origina o item. Quando a decisão se forma em mais de uma fala, a localização aponta a fala que **fecha** a decisão; as demais estão citadas no próprio documento.
- **Fonte `CODIGO`**: Localização = caminho real do arquivo no repositório.
- Caminhos como `src/worker.ts` e `src/modules/webhooks/*` são **arquivos novos a criar** pela feature (nomeados na reunião em `[09:11] Larissa` e `[09:28] Bruno`). Eles não aparecem como Fonte `CODIGO`, que só aponta para arquivos que já existem.
- Itens marcados no FDD como **[detalhamento FDD]**, que não têm origem direta, estão listados separadamente no fim, em vez de ganharem uma origem forçada.

## Tabela de rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Padrão Outbox no MySQL existente | TRANSCRICAO | [09:08] Larissa |
| ADR-001-CTX-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Transação de mudança de status já é pesada (orders, history, estoque) | TRANSCRICAO | [09:04] Bruno |
| ADR-001-CTX-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | `changeStatus` roda em `prisma.$transaction` e valida com `canTransition` | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-001-CTX-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Máquina de estados de pedido | CODIGO | `src/modules/orders/order.status.ts` |
| ADR-001-D-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Inserir evento em `webhook_outbox` na mesma transação SQL | TRANSCRICAO | [09:06] Diego |
| ADR-001-D-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Restrição | Falha ao inserir na outbox → rollback da mudança de status | TRANSCRICAO | [09:40] Bruno |
| ADR-001-D-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Índices em `status` (pendente/processando/falhou/entregue) e `created_at` | TRANSCRICAO | [09:08] Diego |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Disparo síncrono no service ("fora de questão") | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Redis Streams / Redis Cluster: infraestrutura extra | TRANSCRICAO | [09:07] Larissa |
| ADR-001-TO-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Redis seria overengineering para time pequeno | TRANSCRICAO | [09:07] Diego |
| ADR-001-EXC-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Fora de escopo | Arquivamento de linhas entregues (~30 dias) | TRANSCRICAO | [09:08] Diego |
| ADR-002 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Worker em polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| ADR-002-D-01 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Polling a cada 2 s, pendentes mais antigos em batch | TRANSCRICAO | [09:09] Diego |
| ADR-002-D-02 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Restrição | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-D-03 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Entry-point `src/worker.ts` e script `npm run worker` | TRANSCRICAO | [09:11] Larissa |
| ADR-002-D-04 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Mesmo banco, `PrismaClient` próprio por processo | TRANSCRICAO | [09:30] Bruno |
| ADR-002-D-05 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Lógica em `src/modules/webhooks/webhook.worker.ts` | TRANSCRICAO | [09:28] Bruno |
| ADR-002-D-06 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Restrição | Single-worker; ordem só por `order_id` | TRANSCRICAO | [09:12] Diego |
| ADR-002-LIM-01 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Limitação conhecida | Sem garantia de ordem global | TRANSCRICAO | [09:13] Larissa |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Alternativa descartada | Trigger de banco: MySQL não tem NOTIFY/LISTEN | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Alternativa descartada | Múltiplos workers (particionar/lock) adiado | TRANSCRICAO | [09:13] Diego |
| ADR-002-CTX-01 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Contexto | Entry-point atual e padrão de bootstrap/shutdown | CODIGO | `src/server.ts` |
| ADR-002-CTX-02 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Contexto | Criação do `PrismaClient` (`createPrismaClient`) | CODIGO | `src/config/database.ts` |
| ADR-003 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | 5 tentativas, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-D-01 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Backoff exponencial com teto e DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-003-D-02 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Progressão de ~15 h entre primeira falha e última tentativa | TRANSCRICAO | [09:17] Diego |
| ADR-003-D-03 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Tabela `webhook_dead_letter` com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-D-04 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Replay manual `POST /admin/webhooks/dead-letter/:id/replay` | TRANSCRICAO | [09:18] Diego |
| ADR-003-D-05 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Restrição | Replay exige role ADMIN | TRANSCRICAO | [09:36] Larissa |
| ADR-003-D-06 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Restrição | Replay deve logar quem executou (auditoria) | TRANSCRICAO | [09:36] Sofia |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Alternativa descartada | Retry indefinido deixa evento pendurado | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Alternativa descartada | 3 tentativas (proposta de Bruno) | TRANSCRICAO | [09:16] Bruno |
| ADR-003-TO-01 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Trade-off | 3 é pouco: indisponibilidade de 2 h já ocorreu | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Alternativa descartada | DLQ como status `failed` na própria outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-003-TO-02 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Trade-off | Cliente fora por 15 h: aceitável | TRANSCRICAO | [09:17] Marcos |
| ADR-004 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Decisão | HMAC-SHA256, secret por endpoint, rotação 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-CTX-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Requisito de segurança | Cliente precisa validar origem e integridade | TRANSCRICAO | [09:19] Sofia |
| ADR-004-D-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Decisão | Assinatura HMAC no header `X-Signature` | TRANSCRICAO | [09:20] Sofia |
| ADR-004-D-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Decisão | Algoritmo SHA-256 | TRANSCRICAO | [09:20] Sofia |
| ADR-004-D-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Decisão | Secret única por endpoint | TRANSCRICAO | [09:21] Sofia |
| ADR-004-D-04 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Decisão | Rotação com grace period de 24 h | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CTX-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Contexto | Cliente já vazou secret em log | TRANSCRICAO | [09:22] Diego |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Alternativa descartada | Secret global ("se vaza uma, vaza tudo") | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONS-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Consequência | Logger precisa mascarar a secret (redact) | CODIGO | `src/shared/logger/index.ts` |
| ADR-004-DEP-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Dependência | Revisão de segurança de HMAC e secret, pelo menos 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | At-least-once com dedup por `X-Event-Id` | TRANSCRICAO | [09:26] Larissa |
| ADR-005-D-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Cliente pode receber duplicatas | TRANSCRICAO | [09:24] Diego |
| ADR-005-D-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | UUID gerado na entrada da outbox, no header `X-Event-Id` | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa descartada | Exactly-once exige coordenação bilateral | TRANSCRICAO | [09:25] Diego |
| ADR-005-TO-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Responsabilidade de dedup passa ao cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-MIT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Mitigação | Destaque no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-D-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Módulo `src/modules/webhooks` com controller/service/repository/routes/schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006-D-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Erros seguem AppError com códigos `WEBHOOK_*` | TRANSCRICAO | [09:28] Bruno |
| ADR-006-D-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Prefixo `WEBHOOK_` para todo o módulo | TRANSCRICAO | [09:29] Larissa |
| ADR-006-D-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Pino e error middleware sem mudanças | TRANSCRICAO | [09:29] Bruno |
| ADR-006-D-05 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | `publishWebhookEvent(tx, order, from, to)` recebendo o tx | TRANSCRICAO | [09:41] Bruno |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Injetar repository inteiro no `OrderService` | TRANSCRICAO | [09:41] Diego |
| ADR-006-D-06 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | IDs UUID como no resto do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-006-COD-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Padrão existente | Classe base `AppError` | CODIGO | `src/shared/errors/app-error.ts` |
| ADR-006-COD-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Padrão existente | Subclasses `InsufficientStockError`, `InvalidStatusTransitionError` | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-COD-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Padrão existente | Error middleware centralizado (AppError, Zod, Prisma) | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-006-COD-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Padrão existente | `authenticate` e `requireRole` | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-006-COD-05 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Trade-off | `validate` converte ZodError em `VALIDATION_ERROR` | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-006-COD-06 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Padrão existente | IDs `@db.Char(36)` uuid | CODIGO | `prisma/schema.prisma` |
| ADR-007 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Payload renderizado como snapshot na inserção | TRANSCRICAO | [09:52] Bruno |
| ADR-007-D-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Snapshot preserva o estado do momento da mudança | TRANSCRICAO | [09:52] Larissa |
| ADR-007-D-02 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Campos do payload JSON, sem items | TRANSCRICAO | [09:43] Diego |
| ADR-007-D-03 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Filtro de status aplicado na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| ADR-007-ALT-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Alternativa descartada | Guardar só `order_id` e renderizar no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-007-ALT-02 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Alternativa descartada | Filtrar na hora do envio | TRANSCRICAO | [09:34] Diego |
| RFC-META-01 | `docs/RFC.md` | Metadado | Larissa abre o doc de design; Bruno e Diego revisam | TRANSCRICAO | [09:50] Larissa |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | 3 clientes B2B pedem notificação; hoje fazem polling | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | `docs/RFC.md` | Restrição | "Tempo real" = abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-03 | `docs/RFC.md` | Escopo | Webhook somente outbound | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-04 | `docs/RFC.md` | Prazo | Atlas quer até fim de novembro | TRANSCRICAO | [09:45] Marcos |
| RFC-PROP-01 | `docs/RFC.md` | Estimativa | 3 sprints com revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa descartada | Disparo HTTP síncrono no `changeStatus` | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa descartada | Redis Streams / Redis Cluster | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa descartada | Trigger de banco para acordar worker | TRANSCRICAO | [09:09] Bruno |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| RFC-Q-01 | `docs/RFC.md` | Questão em aberto | Rate limiting de saída: observar e decidir | TRANSCRICAO | [09:39] Larissa |
| RFC-Q-02 | `docs/RFC.md` | Questão em aberto | Endurecer roles do CRUD de configuração | TRANSCRICAO | [09:37] Sofia |
| RFC-Q-03 | `docs/RFC.md` | Questão em aberto | Escalar para múltiplos workers | TRANSCRICAO | [09:13] Diego |
| RFC-Q-04 | `docs/RFC.md` | Questão em aberto | Notificação por email: próxima fase | TRANSCRICAO | [09:37] Larissa |
| RFC-Q-05 | `docs/RFC.md` | Questão em aberto | Arquivamento da outbox | TRANSCRICAO | [09:08] Diego |
| RFC-IMP-01 | `docs/RFC.md` | Impacto | `changeStatus` ganha um passo transacional | CODIGO | `src/modules/orders/order.service.ts` |
| RFC-IMP-02 | `docs/RFC.md` | Impacto | Novas tabelas no schema Prisma | CODIGO | `prisma/schema.prisma` |
| RFC-RISK-01 | `docs/RFC.md` | Risco | Falhas em HMAC/secret → revisão dedicada | TRANSCRICAO | [09:46] Sofia |
| FDD-OT-01 | `docs/FDD.md` | Objetivo técnico | p95 < 10 s até a 1ª tentativa | TRANSCRICAO | [09:02] Marcos |
| FDD-OT-02 | `docs/FDD.md` | Objetivo técnico | Latência mínima de ~2 s aceita | TRANSCRICAO | [09:10] Larissa |
| FDD-DADOS-01 | `docs/FDD.md` | Modelo de dados | `webhook_endpoints`: url + secret + customer_id + ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | `docs/FDD.md` | Restrição | `customer_id` vem do body/path, não do JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-DADOS-03 | `docs/FDD.md` | Modelo de dados | Lista de status assinados por endpoint | TRANSCRICAO | [09:33] Marcos |
| FDD-DADOS-04 | `docs/FDD.md` | Modelo de dados | Estados da outbox: pendente, processando, falhou, entregue | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-05 | `docs/FDD.md` | Modelo de dados | `webhook_deliveries`: sucesso/falha, payload, response, tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-06 | `docs/FDD.md` | Modelo de dados | `replayed_by_id` para auditoria do replay | TRANSCRICAO | [09:36] Sofia |
| FDD-DADOS-07 | `docs/FDD.md` | Modelo de dados | FK para `customers` e `users` | CODIGO | `prisma/schema.prisma` |
| FDD-FLUXO-01 | `docs/FDD.md` | Fluxo | Inserção na outbox dentro de `changeStatus` | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-02 | `docs/FDD.md` | Fluxo | Sem assinante para o status → não insere | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-03 | `docs/FDD.md` | Fluxo | Passos existentes da transação (update, history, estoque) | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-FLUXO-04 | `docs/FDD.md` | Fluxo | Worker lê pendentes por `created_at` em batch pequeno | TRANSCRICAO | [09:08] Diego |
| FDD-FLUXO-05 | `docs/FDD.md` | Fluxo | Payload > 64 KB → erro, sem envio | TRANSCRICAO | [09:24] Larissa |
| FDD-FLUXO-06 | `docs/FDD.md` | Fluxo | Shutdown gracioso no padrão de `server.ts` | CODIGO | `src/server.ts` |
| FDD-FLUXO-07 | `docs/FDD.md` | Fluxo | Retry com BACKOFF = 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-08 | `docs/FDD.md` | Interpretação | "Total 5 tentativas" no resumo final | TRANSCRICAO | [09:48] Larissa |
| FDD-FLUXO-09 | `docs/FDD.md` | Fluxo | Replay recoloca na outbox como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-10 | `docs/FDD.md` | Fluxo | Rotação gera nova secret; antiga válida 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | `POST /webhooks`: secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | `GET /webhooks?customerId=`: listar | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | `PATCH /webhooks/:id`: editar | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | `DELETE /webhooks/:id`: remover | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | `POST /webhooks/:id/rotate-secret` | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | `GET /webhooks/:id/deliveries`: últimos 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | `POST /admin/webhooks/dead-letter/:id/replay` | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Header `X-Event-Id` | TRANSCRICAO | [09:25] Diego |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato | Headers `X-Signature`, `X-Timestamp`, `Content-Type` | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-10 | `docs/FDD.md` | Contrato | Header `X-Webhook-Id` | TRANSCRICAO | [09:44] Sofia |
| FDD-CONTRATO-11 | `docs/FDD.md` | Contrato | Payload `order.status_changed` sem items | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-12 | `docs/FDD.md` | Contrato | CRUD aceita qualquer role autenticada | TRANSCRICAO | [09:37] Sofia |
| FDD-CONTRATO-13 | `docs/FDD.md` | Contrato | Base `/api/v1` e montagem de rotas | CODIGO | `src/app.ts` |
| FDD-CONTRATO-14 | `docs/FDD.md` | Contrato | Formato de listagem com `paginated()` | CODIGO | `src/shared/http/response.ts` |
| FDD-CONTRATO-15 | `docs/FDD.md` | Contrato | Formato `order_number` `ORD-000123` | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-CONTRATO-16 | `docs/FDD.md` | Contrato | Filtro `events` validado com `z.nativeEnum(OrderStatus)` | CODIGO | `src/modules/orders/order.schemas.ts` |
| FDD-ERRO-01 | `docs/FDD.md` | Erro | `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | `docs/FDD.md` | Erro | URL http recusada com erro de validação | TRANSCRICAO | [09:23] Sofia |
| FDD-ERRO-03 | `docs/FDD.md` | Erro | `WEBHOOK_DELIVERY_TIMEOUT` (10 s) | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-04 | `docs/FDD.md` | Erro | `WEBHOOK_PAYLOAD_TOO_LARGE` (64 KB) | TRANSCRICAO | [09:24] Diego |
| FDD-ERRO-05 | `docs/FDD.md` | Erro | `NotFoundError` gera sempre `NOT_FOUND` → nova subclasse | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Timeout de 10 s por chamada | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Truncar payload descartado; erra | TRANSCRICAO | [09:23] Sofia |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | Email não é fallback nesta fase | TRANSCRICAO | [09:37] Larissa |
| FDD-RES-04 | `docs/FDD.md` | Dependência | `fetch`/`AbortController` nativos (Node ≥ 20) | CODIGO | `package.json` |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Logs com Pino, sem biblioteca nova | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Logger e `redactPaths` existentes | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-03 | `docs/FDD.md` | Observabilidade | `X-Request-Id` / `requestId` para correlação | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-OBS-04 | `docs/FDD.md` | Observabilidade | Volume por cliente como insumo para rate limiting | TRANSCRICAO | [09:38] Diego |
| FDD-INT-01 | `docs/FDD.md` | Integração | Chamada a `publishWebhookEvent` no `changeStatus` | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Exportar novos erros | CODIGO | `src/shared/errors/index.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | `requireRole('ADMIN')` como em users | CODIGO | `src/modules/users/user.routes.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Registrar controllers em `buildControllers` | CODIGO | `src/app.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | Montar `/webhooks` e `/admin/webhooks` | CODIGO | `src/routes/index.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Worker reutiliza validação de env | CODIGO | `src/config/env.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Factories de teste | CODIGO | `tests/helpers/factories.ts` |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Documentação para clientes no portal | TRANSCRICAO | [09:40] Marcos |
| FDD-RISK-01 | `docs/FDD.md` | Risco | Ordem: clientes não pedem garantia global | TRANSCRICAO | [09:14] Marcos |
| PRD-CTX-01 | `docs/PRD.md` | Contexto | Atlas pode migrar para concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-PERS-01 | `docs/PRD.md` | Público-alvo | Usuários que representam o cliente via API | TRANSCRICAO | [09:32] Marcos |
| PRD-PERS-02 | `docs/PRD.md` | Público-alvo | Roles existentes ADMIN/OPERATOR | CODIGO | `src/middlewares/auth.middleware.ts` |
| PRD-OBJ-01 | `docs/PRD.md` | Métrica | p95 < 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Métrica | 100% dos eventos entregues ou em DLQ | TRANSCRICAO | [09:06] Diego |
| PRD-OBJ-03 | `docs/PRD.md` | Métrica | Janela de retry ≈ 15 h | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-04 | `docs/PRD.md` | Métrica | 3 de 3 clientes solicitantes ativos | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-05 | `docs/PRD.md` | Métrica | ≤ 3 sprints | TRANSCRICAO | [09:47] Larissa |
| PRD-OOS-01 | `docs/PRD.md` | Fora de escopo | Email de aviso de falha (adiado) | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-02 | `docs/PRD.md` | Fora de escopo | Dashboard visual (projeto do frontend) | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-03 | `docs/PRD.md` | Fora de escopo | Rate limiting de saída (observar) | TRANSCRICAO | [09:39] Larissa |
| PRD-OOS-04 | `docs/PRD.md` | Fora de escopo | Webhooks inbound | TRANSCRICAO | [09:02] Marcos |
| PRD-OOS-05 | `docs/PRD.md` | Fora de escopo | Ordem global / múltiplos workers | TRANSCRICAO | [09:13] Diego |
| PRD-OOS-06 | `docs/PRD.md` | Fora de escopo | Arquivamento ~30 dias | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-07 | `docs/PRD.md` | Fora de escopo | Exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook (customer no body) | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Secret gerada pela plataforma na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Filtro de status por webhook | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Notificar a cada mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Conteúdo essencial sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Identificador único para dedup | TRANSCRICAO | [09:25] Diego |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Notificação assinada | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Rotação de secret com 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Retry automático crescente | TRANSCRICAO | [09:15] Diego |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Retenção em DLQ | TRANSCRICAO | [09:18] Diego |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Replay por ADMIN com registro de autor | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-16 | `docs/PRD.md` | Requisito Funcional | Recusar URL não-HTTPS | TRANSCRICAO | [09:23] Sofia |
| PRD-FR-17 | `docs/PRD.md` | Requisito Funcional | Identificar o webhook de origem | TRANSCRICAO | [09:44] Sofia |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | < 10 s até a 1ª tentativa | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Não travar mudança de status de outros pedidos | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Atomicidade status ⇔ notificação | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | At-least-once | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | 5 retentativas em ≈ 15 h | TRANSCRICAO | [09:17] Larissa |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Timeout 10 s | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | HMAC-SHA256 com secret por webhook | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | TLS obrigatório | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Replay restrito a ADMIN | TRANSCRICAO | [09:36] Larissa |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Limite de 64 KB | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | Ordem só por pedido com single-worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Sem infraestrutura nova; processo isolado | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-13 | `docs/PRD.md` | Requisito Não Funcional | Padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:49] Sofia |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Confirmar prazo e comunicar clientes | TRANSCRICAO | [09:49] Marcos |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Sessão de revisão do design | TRANSCRICAO | [09:50] Larissa |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Atraso e perda da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Rajada de 50 notificações/min | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-05 | `docs/PRD.md` | Risco | Cliente fora > 15 h | TRANSCRICAO | [09:17] Marcos |
| PRD-TEST-01 | `docs/PRD.md` | Estratégia de teste | Vitest + Supertest no padrão existente | CODIGO | `tests/orders.test.ts` |
| PRD-TEST-02 | `docs/PRD.md` | Estratégia de teste | Configuração de testes existente | CODIGO | `vitest.config.ts` |

## Resumo de cobertura

| Fonte | Linhas | % |
|---|---|---|
| `TRANSCRICAO` | 169 | 83% |
| `CODIGO` | 34 | 17% |
| **Total** | **203** | 100% |

Todos os caminhos de `CODIGO` foram conferidos no repositório. Todas as localizações de `TRANSCRICAO` apontam para uma fala existente do falante citado.

## Itens de detalhamento sem origem direta

Decisões de implementação que o FDD precisou tomar e **não foram discutidas na reunião**. Estão marcadas como **[detalhamento FDD]** no documento e ficam pendentes da sessão de revisão com Bruno e Diego (`[09:50] Larissa`).

| ID | Item | Justificativa |
|---|---|---|
| DET-01 | Uma linha de outbox por endpoint assinante | Retry e DLQ independentes por endpoint |
| DET-02 | Coluna `next_attempt_at` e índice composto `(status, next_attempt_at)` | Necessário para agendar o backoff |
| DET-03 | Coluna `request_id` na outbox | Correlação/tracing sem dependência nova |
| DET-04 | Batch inicial de 50 eventos | "Batch pequeno" sem número definido |
| DET-05 | `PROCESSING` órfão volta para `PENDING` no boot | Recuperação de crash, coerente com at-least-once |
| DET-06 | `X-Signature` com duas assinaturas no grace period | Viabiliza o grace period de 24 h na prática; validar com Sofia |
| DET-07 | Soft delete de endpoint e eventos pendentes → DLQ `WEBHOOK_ENDPOINT_INACTIVE` | Preserva histórico e DLQ |
| DET-08 | Códigos `WEBHOOK_INVALID_EVENT_FILTER`, `WEBHOOK_INACTIVE`, `WEBHOOK_DEAD_LETTER_*` | Extensões do padrão `WEBHOOK_*` |
| DET-09 | Criação de pedido (`PENDING` inicial) não gera evento | A reunião tratou só `changeStatus` |
| DET-10 | Leitura de "5 tentativas" como envio inicial + 5 retentativas | Única leitura coerente com "quase 15 horas" |
