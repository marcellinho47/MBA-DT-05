# ADR-001: Padrão Outbox no MySQL existente

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (fechada em `[09:08] Larissa`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-007](ADR-007-payload-snapshot-na-insercao.md)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) querem ser notificados quando o status de seus pedidos muda, em menos de 10 segundos (`[09:00]` e `[09:02] Marcos`). Hoje fazem polling em `GET /orders`.

A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `prisma.$transaction` que já é pesado: valida a transição com `canTransition` (`src/modules/orders/order.status.ts`), debita ou repõe `stock_quantity`, atualiza `orders` e insere em `order_status_history` (`[09:04] Bruno`).

Precisamos registrar o evento de forma que **status alterado ⇔ evento registrado**, sem acoplar a transação a chamadas HTTP externas.

## Decisão

Adotar o **padrão Transactional Outbox** sobre o **MySQL já existente**:

- Criar a tabela `webhook_outbox`. O `changeStatus` insere nela uma linha por evento **dentro da mesma transação** que atualiza `orders` e `order_status_history` (`[09:06] Diego`, `[09:40] Bruno`).
- Se a inserção na outbox falhar, a transação inteira faz rollback: "não pode ter caso de status mudar e evento não sair" (`[09:40] Bruno`, `[09:41] Diego`).
- A tabela tem índices em `status` (pendente, processando, falhou, entregue) e em `created_at` (`[09:08] Diego`).
- Um worker separado lê a outbox e faz o envio HTTP ([ADR-002](ADR-002-worker-separado-com-polling.md)).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Disparo síncrono no `changeStatus`** | Um cliente lento travaria mudanças de status de outros pedidos, e uma falha no cliente não pode causar rollback da mudança de status (`[09:04] Bruno`, `[09:06] Diego`: "fora de questão"). |
| **Redis Streams / Redis Cluster** | Exigiria subir e operar infraestrutura nova. Para um time pequeno, é overengineering (`[09:07] Larissa`, `[09:07] Diego`). |

## Consequências

**Positivas**
- Consistência garantida pela própria transação do MySQL: se a transação comita, o evento existe; se faz rollback, o evento some junto (`[09:06] Diego`).
- Nenhuma infraestrutura nova: mesmo banco, mesmo Prisma.
- A outbox também serve de registro auditável do que foi emitido.

**Negativas / trade-offs**
- A transação de `changeStatus` fica um pouco mais longa (mais um INSERT por mudança de status). Aceito em troca da consistência.
- A tabela cresce com o tempo. O arquivamento de linhas entregues (~30 dias) foi explicitamente deixado **fora do escopo** desta feature (`[09:08] Diego`).
- A latência passa a depender do intervalo de leitura do worker, não do commit ([ADR-002](ADR-002-worker-separado-com-polling.md)).
