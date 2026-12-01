# Tasks: Agenda e reservas do Cortivo (C03)

**Input**: Design documents from `/specs/003-agenda-reservas/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`,
`quickstart.md`; C01/C02 implementadas e validadas; artefato C03 v4 publicado pelo Core.

**Tests**: Incluídos porque a constituição exige provas unitárias, integração com MySQL 8.4 real,
contratos, E2E e cenários de concorrência para capacidades de agenda.

**Organization**: Tasks are grouped by user story to enable independent implementation and
testing of each story after shared prerequisites are complete.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirmar que os pré-requisitos externos e de repositório permitem iniciar C03.

- [ ] T001 Confirmar implementação e evidência aprovada de C01 e C02 em `specs/001-base-acesso-cortivo/evidence.md`, `specs/002-unidade-cadastros/evidence.md`, `api/src/` e `web/src/`; se ausentes, bloquear C03 e concluir as fatias anteriores antes de prosseguir.
- [ ] T002 Confirmar que o Core publicou a migração C03 e que o espelho local em `api/tests/fixtures/artifact/manifest.json` declara a próxima versão após C02 v3; registrar versão, hash e evidência em `specs/003-agenda-reservas/evidence.md`; não criar migração local alternativa nem assumir v4 até a confirmação.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Integrar o esquema e os limites comuns antes das histórias de agenda.

**⚠️ CRITICAL**: Nenhuma história começa até T001 e T002 passarem e a base C01/C02 estar disponível.

- [ ] T003 Integrar o espelho validado do artefato publicado pelo Core ao carregamento de esquema em `api/src/db/`; preservar a versão anterior suportada e rejeitar versões fora da faixa declarada.
- [ ] T004 Registrar o módulo de agenda e as rotas do contrato em `api/src/app.ts`, reutilizando sessão, autorização, correlação, validação, envelope de erro, transações e idempotência já fornecidos por C01/C02.
- [ ] T005 Confirmar em `api/src/modules/disponibilidade/janelas.ts` a interface reutilizável de expediente e bloqueios criada em C02; adaptar os consumidores C03 sem duplicar regras nem alterar comportamento de C02.

**Checkpoint**: C01/C02 e migração Core C03 confirmadas; rotas e dependências compartilhadas disponíveis.

---

## Phase 3: User Story 1 - Consultar disponibilidade e reservar (Priority: P1)

**Goal**: Consultar capacidade por dia/profissional e criar reservas válidas para cliente identificado, impedindo conflitos inclusive sob concorrência.

**Independent Test**: Com unidade/profissional/serviços/expediente/cliente sintéticos, demonstrar consulta e reserva; recusar a sobreposição 09h15–09h45 entre reserva 09h–09h30 e reserva às 10h; indicar que 30 minutos cabem e 35 minutos não cabem na janela 09h30–10h.

### Tests for User Story 1

- [ ] T006 [P] [US1] Criar testes unitários de disponibilidade em `api/tests/unit/modules/disponibilidade/janelas.test.ts` para interseção de expediente, pausas, bloqueios, reservas, intervalo `[início, fim)` e capacidade de 30/35 minutos.
- [ ] T007 [P] [US1] Criar testes de integração MySQL 8.4 em `api/tests/integration/modules/agenda/criar-agendamento.test.ts` para criação, conflito por profissional/cliente, reserva adjacente, serviço não elegível, estado inativo e concorrência de duas requisições independentes.
- [ ] T008 [P] [US1] Validar o contrato OpenAPI de agenda em `api/tests/contract/agenda.openapi.test.ts`, cobrindo operações, schemas, referências, respostas de conflito e campos obrigatórios.

### Implementation for User Story 1

- [ ] T009 [P] [US1] Mapear `agendamento` em `api/src/modules/agenda/agendamento.model.ts` com UUID v7; `cliente_id` e `profissional_id` obrigatórios; início/fim UTC com `fim > início`; estados `reservado`, `chegou`, `em_atendimento`, `concluido`, `interrompido`, `cancelado`, `falta`; origem `agenda` ou `encaixe`; ator do servidor; `version` sem sinal.
- [ ] T010 [P] [US1] Mapear `agendamento_item` em `api/src/modules/agenda/agendamento-item.model.ts` com ordem não negativa, serviço local, nome snapshot, duração snapshot inteira positiva em minutos e preço snapshot inteiro não negativo em centavos; impor ao menos um item e fim igual ao início mais a soma das durações.
- [ ] T011 [US1] Implementar as regras puras de capacidade e conflito em `api/src/modules/agenda/disponibilidade.ts`: interseção entre horário da unidade e expediente, subtração de pausas/bloqueios/reservas vigentes, elegibilidade para todos os serviços, conflito por cliente/profissional e intervalos adjacentes permitidos.
- [ ] T012 [US1] Implementar consulta de agenda e disponibilidade em `api/src/modules/agenda/agenda.service.ts`, interpretando data civil no fuso IANA da unidade, retornando instantes inequívocos e duração/preço dos snapshots; a consulta de janela não cria fila ou reserva.
- [ ] T013 [US1] Implementar criação em `api/src/modules/agenda/agendamento.service.ts` com cliente ativo, profissional ativo, um ou mais serviços ativos elegíveis, snapshots de catálogo, duração total positiva, revalidação e gravação atômica.
- [ ] T014 [US1] Proteger reserva concorrente em `api/src/modules/agenda/agendamento.repository.ts` e `api/src/modules/agenda/agendamento.service.ts` usando transação e locks MySQL em ordem determinística para cliente/profissional; usar `Idempotency-Key` por ator/operação, repetição idêntica por 24 horas e `409` para reutilização com payload diferente.
- [ ] T015 [US1] Expor `GET /agenda`, `GET /agenda/disponibilidade`, `POST /agendamentos` e `GET /agendamentos/{agendamentoId}` em `api/src/modules/agenda/agenda.rotas.ts`, validando papel/perfil/escopo no servidor e cobrindo os schemas de `specs/003-agenda-reservas/contracts/api-cortivo-c03.openapi.yaml`.
- [ ] T016 [US1] Implementar cliente de API para consultas e criação em `web/src/modules/agenda/agenda.api.ts`, usando a sessão, correlação, chaves de idempotência e envelope de erro do cliente compartilhado em `web/src/shared/`.
- [ ] T017 [US1] Construir visualização diária em grade e lista em `web/src/modules/agenda/AgendaPage.tsx` e `web/src/modules/agenda/AgendaList.tsx`; manter lista selecionável sempre e como padrão em viewport estreito, sem depender de arrastar, cor ou hover.
- [ ] T018 [US1] Construir formulário de reserva e seleção de janelas em `web/src/modules/agenda/NovaReservaPage.tsx`, `web/src/modules/agenda/ReservaForm.tsx` e `web/src/modules/agenda/agenda.routes.tsx`; exigir cliente, serviços, profissional e horário, mostrar duração/preço e estados de carregamento, vazio, conflito e erro.
- [ ] T019 [US1] Implementar fluxo E2E em `web/tests/e2e/agenda-reservas.spec.ts` para cenário AC-COR-005, criação válida, reserva adjacente, conflito, janela 30/35 minutos, navegação por teclado, lista e viewport de 320 px.

**Checkpoint**: Consulta e criação funcionam isoladamente e a prova de capacidade concorrente passa em MySQL 8.4 real.

---

## Phase 4: User Story 2 - Remarcar, cancelar e registrar chegada (Priority: P1)

**Goal**: Atualizar compromissos com segurança, preservando a reserva anterior em caso de conflito e os snapshots acordados quando serviços não mudarem.

**Independent Test**: Criar reserva, editar o catálogo e remarcar sem alterar serviços; confirmar snapshots preservados. Testar remarcação em horário bloqueado, troca de serviço com apresentação prévia, cancelamento com motivo e chegada registrada pelo servidor.

### Tests for User Story 2

- [ ] T020 [P] [US2] Criar testes de integração MySQL 8.4 em `api/tests/integration/modules/agenda/alterar-agendamento.test.ts` para snapshots preservados, conflito mantendo estado anterior, versionamento, motivo obrigatório, chegada única e tentativas em estados inválidos.
- [ ] T021 [P] [US2] Acrescentar ao contrato em `api/tests/contract/agenda.openapi.test.ts` as validações de remarcação, cancelamento e chegada, incluindo campos obrigatórios, `Idempotency-Key` e respostas 404/409/422.

### Implementation for User Story 2

- [ ] T022 [US2] Implementar remarcação em `api/src/modules/agenda/agendamento.service.ts`: exigir versão vigente e estado remarcável, revalidar a alocação na mesma transação e preservar todos os snapshots quando `servicoIds` não for enviado.
- [ ] T023 [US2] Implementar confirmação de troca de serviço em `api/src/modules/agenda/agendamento.service.ts`: quando `servicoIds` for enviado, calcular e retornar diferenças de preço/duração antes da confirmação; congelar novos snapshots somente após confirmação e revalidar capacidade.
- [ ] T024 [US2] Implementar cancelamento em `api/src/modules/agenda/agendamento.service.ts`: exigir motivo não vazio de até 280 caracteres e versão vigente; liberar capacidade apenas após mutação bem-sucedida e rejeitar estados não canceláveis.
- [ ] T025 [US2] Implementar registro de chegada em `api/src/modules/agenda/agendamento.service.ts`: aceitar somente reserva `reservado`, registrar instante UTC pelo servidor e transicionar uma única vez para `chegou`.
- [ ] T026 [US2] Expor `POST /agendamentos/{agendamentoId}/remarcar`, `/cancelar` e `/chegada` em `api/src/modules/agenda/agenda.rotas.ts`, exigindo idempotência nas mutações e retornando conflito seguro sem substituir o estado vigente.
- [ ] T027 [US2] Construir página de detalhe e formulário de remarcação em `web/src/modules/agenda/ReservaDetalhePage.tsx` e `web/src/modules/agenda/RemarcarReservaForm.tsx`, exibindo snapshots atuais, diferenças de serviço antes da confirmação e conflitos com opção de recarregar.
- [ ] T028 [US2] Implementar ações de cancelamento e chegada em `web/src/modules/agenda/ReservaAcoes.tsx` e ligá-las à rota `/agenda/:id` em `web/src/modules/agenda/agenda.routes.tsx`; cancelamento exige motivo e confirmação explícita, chegada apresenta resultado confirmado pela API.
- [ ] T029 [US2] Acrescentar jornadas Playwright em `web/tests/e2e/agenda-reservas.spec.ts` para remarcação válida/inválida, preço/duração congelados, troca de serviço revisada, cancelamento com motivo e registro de chegada.

**Checkpoint**: Remarcação, cancelamento e chegada são atômicos, versionados, auditados e testáveis independentemente de C04.

---

## Phase 5: User Story 3 - Registrar falta após a tolerância (Priority: P2)

**Goal**: Registrar falta somente após a tolerância da unidade, sem chegada ou atendimento iniciado, mantendo a ocupação até a decisão explícita da equipe.

**Independent Test**: Usar relógio controlado com uma reserva sem chegada; recusar falta antes do limite e permitir no limite e depois dele; confirmar que chegada/atendimento impedem falta e que o período residual fica livre após a transição.

### Tests for User Story 3

- [ ] T030 [P] [US3] Criar testes unitários de tolerância em `api/tests/unit/modules/agenda/falta.test.ts` cobrindo valor padrão 15 minutos, limite exato `início + tolerância`, tolerância configurada em C02, ausência de chegada e relógio controlado.
- [ ] T031 [P] [US3] Criar testes de integração MySQL 8.4 em `api/tests/integration/modules/agenda/falta.test.ts` para recusa antes do limite, sucesso no limite e depois, concorrência com chegada e manutenção/liberação correta da capacidade.

### Implementation for User Story 3

- [ ] T032 [US3] Implementar a regra pura de elegibilidade de falta em `api/src/modules/agenda/falta.ts`: exigir estado `reservado`, ausência de chegada/atendimento e instante do servidor maior ou igual ao início previsto acrescido da tolerância da unidade.
- [ ] T033 [US3] Implementar `POST /agendamentos/{agendamentoId}/falta` em `api/src/modules/agenda/agenda.rotas.ts` e a transição em `api/src/modules/agenda/agendamento.service.ts`; ler a tolerância existente da unidade, revalidar dentro da transação, exigir idempotência e não liberar horário automaticamente antes da ação.
- [ ] T034 [US3] Implementar apresentação do limite e ação de falta em `web/src/modules/agenda/ReservaAcoes.tsx` e `web/src/modules/agenda/ReservaDetalhePage.tsx`; desabilitar antes do limite, explicar a condição e atualizar a reserva somente com confirmação da API.
- [ ] T035 [US3] Acrescentar jornadas Playwright em `web/tests/e2e/agenda-reservas.spec.ts` para tentativa antes/depois da tolerância, bloqueio após chegada e liberação de capacidade residual.

**Checkpoint**: Falta só é efetivada por ação explícita elegível após tolerância e não pode ocorrer após chegada ou início de atendimento.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Fechar segurança, acessibilidade, desempenho, rastreabilidade e validação integrada.

- [ ] T036 [P] Confirmar auditoria append-only atômica para criar, remarcar, cancelar, chegada e falta em `api/src/modules/agenda/agendamento.service.ts` e adicionar a prova de falha/rollback em `api/tests/integration/modules/agenda/auditoria.test.ts`.
- [ ] T037 [P] Adicionar casos de isolamento A/B e matriz administrador/recepção/barbeiro para agenda, reserva por ID e mutações em `api/tests/integration/modules/agenda/isolamento-autorizacao.test.ts`; confirmar que IDs de outra instância não revelam existência.
- [ ] T038 [P] Validar teclado, leitores de tela, foco, movimento reduzido, lista/grade, 320/360/768/1280 px e zoom 200% em `web/tests/e2e/agenda-acessibilidade.spec.ts` com axe, sem violações sérias/críticas.
- [ ] T039 Medir os p95 de consulta e mutações em `api/tests/performance/agenda.perf.test.ts` com massa declarada de 12 profissionais, 10 mil clientes, 100 mil reservas históricas, até 150 reservas/dia e 10 sessões concorrentes; registrar resultados e ambiente em `specs/003-agenda-reservas/evidence.md` contra `NFR-COR-003`.
- [ ] T040 Executar os gates e as jornadas de `specs/003-agenda-reservas/quickstart.md`; registrar resultados por requisito, cenário, versão de esquema e MySQL em `specs/003-agenda-reservas/evidence.md`.
- [ ] T041 Atualizar `docs/design-system-updates.md` somente se a composição da grade exigir desvio documentado ou novo componente; registrar tokens usados, justificativa, alternativa em lista e confirmação de que não foi introduzida biblioteca.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001/T002 verificam pré-requisitos externos e de repositório; caso qualquer um falhe, C03 fica bloqueada. Não iniciar tarefas de código até ambos passarem.
- **Foundational (Phase 2)**: T003 depende de T002 e T001; T004/T005 dependem de C01/C02 implementadas. A Fase 2 bloqueia as histórias.
- **User Stories**: US1 depende da Fundação. US2 depende de US1 para criar reservas a alterar; US3 depende de US1 para possuir reserva elegível e de US2 para ações concorrentes de chegada. A ordem recomendada é US1 → US2 → US3, sem paralelizar histórias.
- **Polish**: T036–T041 dependem das histórias que validam; acessibilidade e isolamento podem rodar em paralelo após as rotas/UI existirem, desempenho e quickstart fecham por último.

### User Story Dependencies

- **US1 (P1)**: depois da Fundação; entrega consulta, disponibilidade e criação de reservas. É o MVP recomendado.
- **US2 (P1)**: depende de US1 para a reserva inicial e componentes de agenda; agrega remarcação, cancelamento e chegada.
- **US3 (P2)**: depende de US1 para reservas e reutiliza estado/ações detalhados em US2; pode começar quando os estados básicos da reserva estiverem completos, mas a validação de concorrência de chegada requer T025.

### Parallel Opportunities

- Setup e verificação de Core/repositório são tarefas distintas, mas ambas precisam passar antes de implementação.
- Em US1, T006, T007 e T008 podem ser preparados em arquivos diferentes; T009 e T010 também são mapeamentos em arquivos distintos. Implementação de regra, serviço, rotas e UI depende das entidades e contratos.
- Em US2, T020 e T021 podem ser executados em paralelo; serviço e componentes de UI só depois de US1.
- Em US3, T030 e T031 podem ser preparados em paralelo; regra/API/UI seguem dependências de estado.
- No Polish, T037 e T038 podem rodar em paralelo; executar T039/T040 após a integração completa.

## Parallel Example: User Story 1

```text
Task: "T006 — testes unitários em api/tests/unit/modules/disponibilidade/janelas.test.ts"
Task: "T007 — testes de concorrência em api/tests/integration/modules/agenda/criar-agendamento.test.ts"
Task: "T008 — contrato OpenAPI em api/tests/contract/agenda.openapi.test.ts"

Task: "T009 — entidade em api/src/modules/agenda/agendamento.model.ts"
Task: "T010 — itens snapshot em api/src/modules/agenda/agendamento-item.model.ts"
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Concluir T001/T002; se pré-requisitos C01, C02 ou migração Core não estiverem prontos, parar e
   registrar o bloqueio sem contorná-lo.
2. Concluir a Fundação (T003–T005).
3. Implementar US1 (T006–T019): consultar agenda/disponibilidade e reservar com proteção de
   concorrência.
4. **STOP AND VALIDATE**: provar AC-COR-005, cenários de disponibilidade e concorrência com
   MySQL 8.4 real e E2E de agenda independente.
5. Demonstrar US1 antes de avançar para remarcação/cancelamento/chegada.

### Incremental Delivery

1. Pré-condições + Fundação → infraestrutura pronta.
2. US1 → agenda consultável e reserva válida demonstrável (MVP).
3. US2 → manutenção de reservas e chegada.
4. US3 → falta com tolerância configurável.
5. Polish → regressão, isolamento, acessibilidade, desempenho e evidências; cada história preserva
   as anteriores.

## Notes

- Cada tarefa de história segue o formato `- [ ] Tnnn [P?] [USn] descrição com caminho`.
- `[P]` aparece somente onde os arquivos podem ser trabalhados sem depender de alteração da mesma
  etapa; todas as tarefas de história identificam sua história.
- Tasks de testes são exigidas aqui pelos portões da constituição e devem usar MySQL 8.4 real para
  concorrência/persistência, não mocks de banco.
- Não criar os diretórios-fonte por fora das dependências: confirmar C01/C02 em T001. O escopo Core
  é somente pré-condição/artefato publicado; nenhuma alteração no repositório Core é presumida por
  estas tarefas.
