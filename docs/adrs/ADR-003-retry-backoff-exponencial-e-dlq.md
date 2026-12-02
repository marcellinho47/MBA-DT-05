# ADR-003: Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (fechada em `[09:17] Larissa` e `[09:19] Larissa`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM), Sofia (Segurança)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Contexto

O endpoint do cliente pode estar fora do ar, lento ou respondendo erro. Clientes já tiveram indisponibilidades de até duas horas em manutenção planejada (`[09:16] Diego`). Precisamos tentar de novo sem deixar eventos pendurados para sempre e sem descartá-los cedo demais.

## Decisão

- **Backoff exponencial com teto de 5 tentativas.** Intervalos de **1 min, 5 min, 30 min, 2 h e 12 h**, quase 15 horas entre a primeira falha e a última tentativa (`[09:15]–[09:17] Diego`, `[09:17] Larissa`).
- Conta como falha qualquer resposta fora de 2xx, erro de rede ou **timeout de 10 s** (`[09:42] Diego`).
- Esgotadas as tentativas, o evento vai para a **tabela separada `webhook_dead_letter`**, com payload, motivo da falha e timestamp (`[09:18] Diego`).
- **Reprocessamento manual** via `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente (`[09:18] Diego`, `[09:35] Diego`). O endpoint exige role `ADMIN` e registra quem fez o replay, para auditoria (`[09:36] Sofia`, `[09:36] Larissa`).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Retry indefinido com backoff** | O evento ficaria pendurado para sempre se o cliente sumisse (`[09:15] Diego`). |
| **3 tentativas** | Cobriria só uns 30 minutos e mataria eventos em indisponibilidades comuns, como a de 2 h já observada (`[09:16] Bruno`, `[09:16] Diego`). |
| **DLQ como status `failed` na própria outbox** | Deixaria a leitura da outbox principal menos limpa. A tabela separada serve de evidência para debug e reprocessamento (`[09:17] Larissa`, `[09:18] Diego`). |

## Consequências

**Positivas**
- Cobre indisponibilidades de até ~15 h sem intervenção humana.
- A outbox fica enxuta para o worker; falhas permanentes ficam isoladas e auditáveis.
- O replay manual permite recuperar eventos depois que o cliente corrige o problema.

**Negativas / trade-offs**
- Um cliente que volta depois de 15 h precisa que um ADMIN faça o replay; não há reprocessamento automático. Considerado aceitável: "se um cliente cair por 15 horas, ele já tá com problema sério dele" (`[09:17] Marcos`).
- Retries tornam duplicatas possíveis, o que reforça a necessidade do [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md).
- Avisar o cliente por email sobre falhas repetidas **não entra nesta fase** (`[09:37] Larissa`).
