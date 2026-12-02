# ADR-007: Payload enxuto renderizado como snapshot na inserção da outbox

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (formato em `[09:43] Diego`, snapshot em `[09:52] Bruno`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Contexto

Entre a mudança de status e o envio efetivo podem passar segundos ou até horas, por causa dos retries ([ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)). Nesse intervalo o pedido pode mudar de novo. Também é preciso decidir o que vai no payload e em que momento ele é montado.

## Decisão

- O payload é **renderizado e gravado na outbox no momento da inserção** (snapshot), dentro da transação de `changeStatus`, e não montado na hora do envio (`[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`).
- Formato JSON **enxuto** (`[09:43] Diego`, `[09:44] Bruno`): `event_id`, `event_type` (`order.status_changed`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido, como `total_cents`.
- **Sem itens do pedido.** Quem precisar de detalhes consulta `GET /orders/:id` (`[09:43] Diego`).
- **Filtro na inserção**: só se cria evento para webhooks ativos do customer que assinam o `to_status`. Se nenhum assina, nada é inserido (`[09:33] Marcos`, `[09:34] Bruno`).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Guardar só `order_id` e renderizar no envio** | Se o pedido mudasse depois, o evento refletiria um estado diferente do momento da transição ("caso esquisito") (`[09:52] Larissa`). |
| **Payload completo com itens** | Infla a mensagem sem necessidade; o cliente pode buscar o detalhe por API (`[09:43] Diego`). |
| **Filtrar no envio** | Gravaria linhas que nunca seriam entregues. Filtrar na inserção economiza espaço na tabela (`[09:34] Bruno`, `[09:34] Diego`). |

## Consequências

**Positivas**
- O evento é imutável e fiel ao momento da transição; retries e replays enviam exatamente o mesmo conteúdo, o que favorece a deduplicação do [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md).
- Payload pequeno, bem abaixo do limite de 64 KB (`[09:24] Diego`).
- O worker não precisa consultar `orders` para enviar.

**Negativas / trade-offs**
- A renderização acontece dentro da transação de `changeStatus` e adiciona um pouco de trabalho a ela.
- Uma mudança no formato do payload não se aplica a eventos já gravados.
- Se o cliente mudar o filtro de status, eventos já inseridos não são afetados, e transições passadas não são recriadas.
