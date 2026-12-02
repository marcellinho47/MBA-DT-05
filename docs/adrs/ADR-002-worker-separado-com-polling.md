# ADR-002: Worker em processo separado com polling de 2 segundos

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (fechada em `[09:10] Larissa`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)

## Contexto

Com a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa ler os eventos pendentes e entregá-los. O requisito de negócio é latência abaixo de 10 segundos (`[09:02] Marcos`).

Hoje a aplicação tem um único entry-point, `src/server.ts`, que sobe a API Express e o `PrismaClient` criado em `src/config/database.ts`.

## Decisão

1. **Polling em loop a cada 2 segundos**: buscar os eventos pendentes mais antigos em batch pequeno, processar e marcar (`[09:08]–[09:09] Diego`). Pior caso de latência mínima: 2 s, aceito (`[09:10] Larissa`, `[09:10] Marcos`).
2. **Processo separado da API**: novo entry-point `src/worker.ts` (arquivo a criar), executado por um script `npm run worker` (`[09:11] Diego`, `[09:11] Larissa`). Se a API reinicia, o worker não é afetado.
3. **Mesmo banco, mesma stack, instância própria do `PrismaClient`**: mesma `DATABASE_URL`, mas um client novo, porque `PrismaClient` é por processo (`[09:11] Bruno`, `[09:30] Bruno`).
4. A lógica de processamento fica dentro do novo módulo, em `src/modules/webhooks/webhook.worker.ts` (ou `webhook.processor.ts`), arquivo a criar; `src/worker.ts` só faz o bootstrap (`[09:28] Bruno`).
5. **Um único worker** nesta fase. Ordenação garantida apenas por `order_id`, e apenas enquanto houver um só worker, processando por `created_at`. Isso é uma **limitação conhecida**, não uma garantia de ordem global (`[09:12] Diego`, `[09:13] Larissa`).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Trigger do banco para ser reativo** | MySQL não tem listener nativo como `NOTIFY/LISTEN` do Postgres; a trigger só executa SQL e não avisa processo externo. Seria preciso improvisar (escrever arquivo, chamar endpoint) (`[09:09] Bruno`, `[09:09] Diego`). |
| **Worker dentro do processo da API** | Um restart da API derruba o worker junto (`[09:11] Diego`). |
| **Múltiplos workers em paralelo** | Perde a garantia de ordem por pedido. Particionar por `order_id` ou usar lock pessimista fica para o futuro (`[09:13] Diego`). |

## Consequências

**Positivas**
- Atende os < 10 s com folga, usando só MySQL, sem infra nova.
- Isolamento de falhas: API e worker reiniciam de forma independente.
- `src/worker.ts` reaproveita o padrão de bootstrap e shutdown de `src/server.ts`.

**Negativas / trade-offs**
- Consultas ao banco a cada 2 s mesmo sem eventos (custo baixo, aceito).
- Latência mínima de até 2 s, inerente ao polling (`[09:10] Larissa`).
- O single-worker é ponto único de vazão; escalar exige uma nova decisão.
- Mais um processo para implantar e monitorar.
