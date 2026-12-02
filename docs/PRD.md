# PRD: Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Product Manager** | Marcos |
| **Tech Lead** | Larissa |
| **Status** | Aprovado para desenvolvimento |
| **Data** | 2026-12-01 (baseado na reunião técnica de quinta-feira, 09:00) |
| **Prazo** | 3 sprints, com revisão de segurança incluída (`[09:47] Larissa`) |
| **Documentos** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

## 1. Resumo e contexto

O OMS vai **avisar proativamente os clientes B2B quando o status de um pedido muda**, por meio de webhooks: chamadas HTTPS que a plataforma faz para um endereço cadastrado pelo cliente. Hoje os clientes precisam consultar a API repetidamente para descobrir mudanças. O fluxo é **só de saída**: a plataforma envia, os clientes recebem (`[09:02] Marcos`).

## 2. Problema e motivação

- **Pedido formal de três clientes B2B**: Atlas Comercial, MaxDistribuição e Nova Cargo querem notificação em tempo real de mudanças de status (`[09:00] Marcos`).
- **A integração atual é lenta e cara para eles**: fazem polling periódico em `GET /orders` (`[09:00] Marcos`).
- **Risco de churn**: a Atlas sinalizou que pode migrar para um concorrente se não receber a feature até o fim do trimestre (`[09:00] Marcos`), e pediu entrega até o fim de novembro (`[09:45] Marcos`).
- **Lacuna da plataforma**: o OMS não tem nenhum mecanismo de notificação externa; a mudança de status só fica registrada internamente (`src/modules/orders/order.service.ts`).

## 3. Público-alvo e cenários de uso

| Persona | Quem é | Necessidade |
|---|---|---|
| **Integrador do cliente B2B** | Time técnico da Atlas, MaxDistribuição ou Nova Cargo, usando a API autenticada por usuários que representam o cliente (`[09:32] Marcos`) | Receber mudanças de status sem polling e confiar na origem da mensagem |
| **Operador da plataforma** | Usuário autenticado (role `OPERATOR` ou `ADMIN`) | Cadastrar e manter os webhooks dos clientes |
| **Administrador** | Usuário com role `ADMIN` (`[09:36] Sofia`) | Reprocessar entregas que falharam de vez |

**Cenários**
1. **Acompanhar a expedição.** A Atlas cadastra um webhook só para `SHIPPED` e `DELIVERED` (`[09:33] Marcos`). Quando o pedido é despachado, o sistema dela recebe a notificação em segundos e atualiza o rastreio, sem consultar a API.
2. **Cliente fora do ar.** A Nova Cargo fica 2 horas em manutenção planejada (cenário de `[09:16] Diego`). As notificações são retentadas automaticamente e entregues quando ela volta.
3. **Auditoria de integração.** O integrador da MaxDistribuição consulta o histórico das últimas entregas para entender por que uma notificação falhou (`[09:34] Marcos`).
4. **Recuperação.** Depois de uma falha longa do cliente, um administrador reenvia manualmente a notificação que ficou retida (`[09:18] Diego`).
5. **Secret vazada.** O cliente percebe que vazou a secret em log e pede uma nova. A antiga continua funcionando por 24 h enquanto ele atualiza os sistemas (`[09:21] Sofia`, `[09:22] Diego`).

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta | Origem |
|---|---|---|---|---|
| OBJ-1 | Notificação em "tempo real" | Tempo entre a mudança de status e a primeira tentativa de entrega | **p95 < 10 segundos** | `[09:02] Marcos` |
| OBJ-2 | Nenhuma notificação perdida | % de eventos que terminam entregues ou retidos para reprocessamento (DLQ) | **100%** | `[09:06] Diego`, `[09:18] Diego` |
| OBJ-3 | Tolerar indisponibilidade do cliente | Janela de retentativa automática | **≈ 15 horas** | `[09:17] Diego` |
| OBJ-4 | Reter os clientes solicitantes | Clientes solicitantes com webhook ativo | **3 de 3** (Atlas, MaxDistribuição, Nova Cargo) | `[09:00] Marcos` |
| OBJ-5 | Entregar no prazo | Sprints até produção | **≤ 3 sprints** | `[09:47] Larissa` |

## 5. Escopo

### 5.1 Incluso
- Cadastro, listagem, edição e remoção de webhooks por customer, com escolha dos status de interesse.
- Notificação automática a cada mudança de status de pedido.
- Assinatura de segurança em cada notificação e troca de secret.
- Retentativas automáticas, retenção de falhas permanentes e reprocessamento manual por administrador.
- Histórico de entregas por webhook.

### 5.2 Fora de escopo

| Item | Situação | Origem |
|---|---|---|
| **Aviso por email** quando o webhook do cliente falha repetidamente | **Adiado** para a próxima fase, depois de medir o impacto | `[09:37] Marcos`, `[09:37] Larissa` |
| **Dashboard visual** para o cliente ver seus webhooks | **Descartado** desta feature; é projeto separado do time de frontend | `[09:39] Marcos`, `[09:40] Larissa` |
| **Limite de taxa de envio** por cliente | **Adiado**: observar em produção e decidir depois | `[09:38] Diego`, `[09:39] Larissa` |
| **Webhooks de entrada** (cliente enviando para nós) | **Fora de escopo**: só saída | `[09:02] Marcos` |
| **Garantia de ordem global** e vários workers em paralelo | **Adiado** ("problema do futuro") | `[09:13] Diego`, `[09:14] Marcos` |
| **Arquivamento** de notificações antigas (~30 dias) | **Fora desta feature** | `[09:08] Diego` |
| **Entrega exactly-once** (sem duplicatas) | **Descartado** | `[09:25] Diego` |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
|---|---|---|
| FR-01 | O usuário autenticado cadastra um webhook informando o customer, a URL e os status de interesse. O customer vem no corpo da requisição, não do token | `[09:31] Marcos`, `[09:32] Larissa` |
| FR-02 | A plataforma **gera** a secret do webhook e a devolve uma única vez, na criação | `[09:31] Marcos` |
| FR-03 | O usuário lista os webhooks de um customer | `[09:33] Bruno` |
| FR-04 | O usuário edita um webhook (URL, status de interesse, ativo/inativo) | `[09:33] Bruno` |
| FR-05 | O usuário remove um webhook | `[09:33] Bruno` |
| FR-06 | Cada webhook escolhe os status que quer receber; status não assinados não geram notificação | `[09:33] Marcos`, `[09:34] Bruno` |
| FR-07 | Toda mudança de status de um pedido gera notificação para os webhooks ativos do customer que assinam o novo status | `[09:00] Marcos`, `[09:40] Bruno` |
| FR-08 | A notificação traz os dados essenciais da mudança (evento, pedido, número, status anterior e novo, customer, valor total, data/hora), sem os itens do pedido | `[09:43] Diego` |
| FR-09 | Cada notificação traz um identificador único para o cliente descartar duplicatas | `[09:25] Diego` |
| FR-10 | Cada notificação é assinada para o cliente verificar origem e integridade | `[09:19]–[09:20] Sofia` |
| FR-11 | O cliente pode pedir uma nova secret; a anterior segue válida por 24 h | `[09:21] Sofia` |
| FR-12 | Notificações que falham são retentadas automaticamente com intervalos crescentes | `[09:15] Diego` |
| FR-13 | Notificações que esgotam as retentativas ficam retidas para análise e reprocessamento | `[09:18] Diego` |
| FR-14 | Um **administrador** reprocessa manualmente uma notificação retida, e o sistema registra quem fez | `[09:18] Diego`, `[09:36] Sofia` |
| FR-15 | O cliente consulta o histórico das últimas entregas (até 100) de um webhook: sucesso/falha, conteúdo enviado, resposta e tempo de resposta | `[09:34] Marcos` |
| FR-16 | O cadastro recusa URLs que não sejam HTTPS | `[09:23] Sofia` |
| FR-17 | Cada notificação informa qual webhook cadastrado a originou | `[09:44] Sofia` |

## 7. Requisitos não funcionais

| ID | Categoria | Requisito | Origem |
|---|---|---|---|
| NFR-01 | Desempenho | Primeira tentativa de entrega em menos de 10 s após a mudança de status (mínimo esperado ~2 s) | `[09:02] Marcos`, `[09:10] Larissa` |
| NFR-02 | Desempenho | Notificar nunca bloqueia nem atrasa a mudança de status de outros pedidos | `[09:04] Bruno` |
| NFR-03 | Confiabilidade | Se o status mudou, a notificação existe; se a mudança falhou, nenhuma notificação é criada | `[09:06] Diego`, `[09:40] Bruno` |
| NFR-04 | Confiabilidade | Entrega at-least-once: o cliente pode receber duplicatas | `[09:24] Diego` |
| NFR-05 | Confiabilidade | Até 5 retentativas ao longo de ≈ 15 h | `[09:17] Larissa` |
| NFR-06 | Desempenho | O cliente tem 10 s para responder cada notificação | `[09:42] Diego` |
| NFR-07 | Segurança | Assinatura HMAC-SHA256; secret exclusiva por webhook | `[09:20]–[09:21] Sofia` |
| NFR-08 | Segurança | Só HTTPS (TLS obrigatório) | `[09:23] Sofia` |
| NFR-09 | Segurança | Reprocessamento manual restrito a `ADMIN` e auditado; o CRUD aceita qualquer usuário autenticado por enquanto | `[09:36] Sofia`, `[09:37] Sofia` |
| NFR-10 | Limites | Notificação de no máximo 64 KB; acima disso é erro, nunca truncamento | `[09:23] Sofia`, `[09:24] Diego` |
| NFR-11 | Ordem | Ordem preservada por pedido enquanto houver um único processador; sem garantia de ordem global | `[09:13] Larissa` |
| NFR-12 | Operação | Nenhuma infraestrutura nova (mesmo banco e stack); processamento isolado da API | `[09:07] Diego`, `[09:11] Diego` |
| NFR-13 | Manutenibilidade | Segue os padrões do projeto (módulos, erros com prefixo `WEBHOOK_`, logger, validação) | `[09:30] Larissa` |

## 8. Decisões e trade-offs principais

| Decisão | Ganho | Custo aceito | ADR |
|---|---|---|---|
| Outbox no MySQL existente | Consistência total, zero infra nova | Transação de status um pouco mais longa | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Processador separado com polling de 2 s | Atende os < 10 s e é isolado da API | Mínimo de ~2 s de latência; mais um processo para operar | [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) |
| 5 retentativas (≈ 15 h) e retenção em DLQ | Tolera manutenções longas sem pendências eternas | Depois de 15 h, o reprocessamento é manual | [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) |
| HMAC-SHA256 com secret por webhook e troca com 24 h | Vazamento contido e troca sem downtime | Mais complexidade na troca de secret | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md) |
| At-least-once com identificador único | Nenhuma notificação perdida, modelo de mercado | O cliente tem de deduplicar | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto | Entrega mais rápida e consistente | Herda as limitações atuais | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| Conteúdo da notificação congelado no momento da mudança | Fiel ao que aconteceu; retries idênticos | Mudanças de formato não afetam notificações já criadas | [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) |

## 9. Dependências

| Dependência | Responsável | Origem |
|---|---|---|
| Revisão de segurança (HMAC e geração de secret), pelo menos 2 dias úteis antes do deploy | Sofia | `[09:46] Sofia`, `[09:49] Sofia` |
| Documentação no portal do desenvolvedor (deduplicação, verificação da assinatura, integração via API) | Marcos | `[09:26] Marcos`, `[09:40] Marcos` |
| Confirmação de prazo com a Atlas e comunicação aos clientes | Marcos | `[09:47] Marcos`, `[09:49] Marcos` |
| Sessão de revisão do design com Bruno e Diego antes de codar | Larissa | `[09:50] Larissa` |
| Clientes expondo endpoint HTTPS e implementando verificação e deduplicação | Clientes B2B | `[09:20] Sofia`, `[09:25] Diego` |

## 10. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação | Origem |
|---|---|---|---|---|
| Atraso na entrega e perda da Atlas | Média | **Alto** | Escopo enxuto (email, dashboard e limite de taxa fora); estimativa de 3 sprints com a revisão de segurança dentro | `[09:00] Marcos`, `[09:46] Larissa` |
| Cliente não deduplica e processa a mesma notificação duas vezes | Média | Médio | Identificador único em toda notificação; destaque no portal do desenvolvedor | `[09:25] Sofia`, `[09:26] Marcos` |
| Vazamento de secret pelo cliente | Média | Alto | Secret exclusiva por webhook; troca com 24 h de convivência | `[09:21] Sofia`, `[09:22] Diego` |
| Rajada de notificações sobrecarrega o cliente (ex.: 50 em 1 minuto) | Média | Médio | Monitorar volume por cliente; limite de taxa decidido depois, com dados | `[09:38] Diego`, `[09:39] Larissa` |
| Cliente fora do ar por mais de 15 h perde notificações | Baixa | Médio | Notificações retidas em DLQ e reprocessáveis por um administrador | `[09:17] Marcos`, `[09:18] Diego` |
| Notificações fora de ordem | Baixa | Baixo | Um único processador; data/hora e status em cada notificação; clientes não exigem ordem global | `[09:13] Larissa`, `[09:14] Marcos` |

## 11. Critérios de aceitação

1. Um usuário autenticado cadastra, lista, edita e remove webhooks de um customer, e recebe a secret na criação.
2. Uma URL `http://` é recusada no cadastro.
3. Um pedido que muda para um status assinado gera notificação ao webhook em menos de 10 s; um status não assinado não gera.
4. A notificação traz identificador único, identificação do webhook, data/hora do envio e uma assinatura que o cliente verifica com a secret.
5. Com o endpoint do cliente fora do ar, a notificação é retentada em 1m, 5m, 30m, 2h e 12h e, depois disso, fica retida.
6. Só um `ADMIN` consegue reprocessar uma notificação retida; a ação fica registrada com o usuário responsável.
7. O cliente vê, para cada webhook, as últimas entregas com resultado, resposta e tempo.
8. Depois de trocar a secret, a anterior continua válida por 24 h e expira em seguida.
9. Nenhuma mudança de status é concluída sem a notificação correspondente, quando há assinante.
10. A revisão de segurança da Sofia foi concluída antes do deploy.

## 12. Estratégia de testes e validação

| Camada | O que valida | Como |
|---|---|---|
| Unitário | Assinatura HMAC, cálculo dos intervalos de retentativa, filtro de status, limite de 64 KB, recusa de URL não-HTTPS | Vitest (`vitest.config.ts` já presente) |
| Integração da API | CRUD, troca de secret, histórico, replay com `ADMIN` e com `OPERATOR` (403), códigos `WEBHOOK_*` | Supertest + Vitest, no mesmo padrão de `tests/orders.test.ts` |
| Atomicidade | Falha forçada na gravação da notificação desfaz a mudança de status | Teste de integração sobre `PATCH /orders/:id/status` |
| Ponta a ponta | Mudança de status → notificação recebida por um servidor HTTPS de teste, com headers e assinatura válidos; latência < 10 s | Worker + receptor fake |
| Resiliência | Receptor fora do ar/lento → retentativas, DLQ e replay mantendo o mesmo identificador | Relógio simulado no teste do worker |
| Segurança | Revisão manual de HMAC, geração de secret e logs (sem secret exposta) | Revisão da Sofia, pelo menos 2 dias úteis (`[09:46] Sofia`) |
| Validação de negócio | Os 3 clientes solicitantes integram e deixam de depender do polling | Acompanhamento pelo PM (`[09:49] Marcos`) |
