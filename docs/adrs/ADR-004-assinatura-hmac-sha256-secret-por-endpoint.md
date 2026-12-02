# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (fechada em `[09:22] Sofia`)
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Relacionados:** [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)

## Contexto

Os webhooks levam dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa conseguir verificar que a requisição veio de nós e que o payload não foi adulterado no caminho (`[09:19] Sofia`). O fluxo é só de saída (outbound) (`[09:02] Marcos`, `[09:03] Sofia`).

Há histórico de cliente que vazou secret em log de aplicação (`[09:22] Diego`).

## Decisão

- Assinar o **corpo do request** com **HMAC-SHA256** e enviar a assinatura no header **`X-Signature`** (`[09:20] Sofia`, `[09:22] Sofia`).
- Cada endpoint cadastrado tem uma **secret única**, nunca uma secret global da plataforma (`[09:21] Sofia`). A configuração guarda url, secret, customer_id e estado ativo (`[09:21] Bruno`, `[09:21] Sofia`).
- A secret é **gerada pela plataforma** e devolvida ao cliente na criação do webhook (`[09:31] Marcos`).
- A secret pode ser **trocada pela API**. Depois da troca, a antiga continua válida por **24 horas** em paralelo e então é invalidada (`[09:21] Sofia`).
- Regras de transporte ligadas a isso: só URLs **`https://`** (cadastro com `http` é recusado como erro de validação) (`[09:23] Sofia`). Payload limitado a **64 KB**, com erro se passar, sem truncar (`[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`).
- O código de HMAC e de geração de secret passa por **revisão de segurança da Sofia** (pelo menos 2 dias úteis) antes do deploy (`[09:46] Sofia`).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Secret global da plataforma** | "Se vaza uma, vaza tudo" (`[09:21] Sofia`). |
| **Secret sem rotação** | Um vazamento obrigaria a recadastrar o webhook, sem janela de migração. O caso real de vazamento em log motivou a rotação (`[09:22] Diego`). |
| **Rotação com corte imediato da secret antiga** | Quebraria a validação do cliente enquanto ele atualiza os sistemas; daí o grace period de 24 h (`[09:21] Sofia`). |

## Consequências

**Positivas**
- O cliente valida origem e integridade com uma biblioteca padrão de mercado (`[09:20] Sofia`).
- Um vazamento atinge só um endpoint e pode ser contido com uma troca de secret sem downtime.

**Negativas / trade-offs**
- Durante as 24 h de grace period há duas secrets válidas, o que deixa a assinatura e a verificação mais complexas.
- A secret precisa ser recuperável para assinar (não dá para guardar só um hash), o que exige cuidado com armazenamento e logs. O logger em `src/shared/logger/index.ts` precisa mascarar o campo da secret.
- Verificar a assinatura passa a ser responsabilidade do cliente; isso será documentado no portal do desenvolvedor (`[09:26] Marcos`).
