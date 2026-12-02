# ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (fechada em `[09:30] Larissa`)
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-com-polling.md), [ADR-004](ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md)

## Contexto

A codebase tem padrões consolidados. Cada domínio é um módulo em `src/modules/<dominio>/` com controller, service, repository, routes e schemas (por exemplo `src/modules/orders/`). Os erros herdam de `AppError` (`src/shared/errors/app-error.ts`), com subclasses em `src/shared/errors/http-errors.ts` e códigos em SCREAMING_SNAKE_CASE (`INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION`). Um middleware de erro centralizado (`src/middlewares/error.middleware.ts`) trata `AppError`, `ZodError` e erros conhecidos do Prisma. O logging usa Pino (`src/shared/logger/index.ts`), e a autorização usa `requireRole` (`src/middlewares/auth.middleware.ts`) (`[09:27]–[09:29] Bruno`).

A feature nova pode seguir esses padrões ou trazer estruturas próprias.

## Decisão

**Reuso máximo do que já existe** (`[09:30] Larissa`):

| Padrão | Como o webhook usa |
|---|---|
| Estrutura de módulo | `src/modules/webhooks/` com `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts` (`[09:27] Bruno`) |
| Erros | Subclasses de `AppError` / `http-errors.ts`, com códigos prefixados **`WEBHOOK_`** (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) (`[09:28] Bruno`, `[09:29] Larissa`) |
| Error middleware | `error.middleware.ts` passa a tratar os novos erros **sem alteração** (`[09:29] Bruno`) |
| Logger | Pino de `src/shared/logger/index.ts`; nenhuma biblioteca nova (`[09:29] Bruno`) |
| Validação | Schemas Zod com `validate()` de `src/middlewares/validate.middleware.ts` (`[09:30] Larissa`, `[09:23] Sofia`) |
| Autorização | `authenticate` em todo o CRUD; `requireRole('ADMIN')` no replay de DLQ (`[09:36] Larissa`) |
| Identificadores | UUID, como em todo o `prisma/schema.prisma` (`[09:51] Larissa`) |
| Acesso a dados | Prisma no mesmo MySQL; o worker cria seu próprio client com `createPrismaClient()` de `src/config/database.ts` (`[09:30] Bruno`) |
| Integração com pedidos | Função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `Prisma.TransactionClient`, chamada por `OrderService.changeStatus`. **Não** injetar o repository inteiro (`[09:41] Bruno`, `[09:41] Diego`) |

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Injetar `WebhookRepository` no `OrderService`** | Acoplaria demais os módulos. Uma função pura que recebe o `tx` basta (`[09:41] Diego`). |
| **Estrutura e biblioteca próprias para o módulo** (outro logger, outro formato de erro) | Alternativa plausível, rejeitada pela decisão de não introduzir nada novo (`[09:29] Bruno`). |

## Consequências

**Positivas**
- Curva de aprendizado mínima: o módulo se parece com `orders`, `customers` e os demais.
- Respostas de erro padronizadas (`{ error: { code, message, details } }`) sem mexer no middleware.
- Menos dependências e menos superfície para revisão de segurança.

**Negativas / trade-offs**
- Fica preso às limitações atuais. Exemplo: `validate.middleware.ts` converte qualquer `ZodError` em `VALIDATION_ERROR`, então um código específico como `WEBHOOK_INVALID_URL` precisa ser lançado no service, e não só no schema.
- `OrderService.changeStatus` passa a depender do módulo de webhooks (por meio de uma única função).
