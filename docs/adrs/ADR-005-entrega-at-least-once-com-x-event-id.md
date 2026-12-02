# ADR-005: Garantia de entrega at-least-once com deduplicação por `X-Event-Id`

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (fechada em `[09:26] Larissa`)
- **Decisores:** Diego (Plataforma), Larissa (Tech Lead), Sofia (Segurança), Marcos (PM)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-004](ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md)

## Contexto

Com outbox ([ADR-001](ADR-001-outbox-no-mysql.md)) e retries ([ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)), o mesmo evento pode ser enviado mais de uma vez. Por exemplo: o cliente processa, mas a resposta não chega antes do timeout de 10 s, e o worker tenta de novo. É preciso definir a garantia de entrega e como o cliente lida com duplicatas.

## Decisão

- Garantia **at-least-once**: o cliente pode receber o mesmo evento mais de uma vez e deve estar preparado para isso (`[09:24] Diego`).
- Cada evento recebe um **UUID gerado quando entra na outbox** e enviado no header **`X-Event-Id`** (também como `event_id` no payload). O UUID é único por evento e **se mantém igual em todos os retries e replays**. O cliente deduplica por ele (`[09:25] Diego`, `[09:43] Diego`).
- A responsabilidade de deduplicar será **comunicada com destaque no portal do desenvolvedor** (`[09:26] Marcos`).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Exactly-once** | Exigiria coordenação dos dois lados e ficaria muito mais complexo. At-least-once com event_id resolve a grande maioria dos casos e é o padrão de Stripe e GitHub (`[09:25] Diego`). |
| **At-most-once (sem retry)** | Incompatível com a política de retry do [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md); perderia eventos em indisponibilidades do cliente (alternativa plausível, não defendida na reunião). |

## Consequências

**Positivas**
- Nenhum evento é perdido silenciosamente: ou é entregue, ou acaba na DLQ.
- Modelo simples e conhecido pelos integradores.

**Negativas / trade-offs**
- Transfere para o cliente a responsabilidade de deduplicar (`[09:25] Sofia`: "Isso joga responsabilidade pro cliente"). Mitigado com documentação.
- O replay manual de DLQ precisa reaproveitar o `event_id` original, senão a deduplicação do cliente não funciona.
