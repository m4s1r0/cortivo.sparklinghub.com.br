# Tarefas: Unidade e cadastros do Cortivo (C02)

**Entrada**: [spec.md](./spec.md), [plan.md](./plan.md), [research.md](./research.md),
[data-model.md](./data-model.md), [contrato da API](./contracts/api-cortivo-c02.openapi.yaml),
[interface](./contracts/interface.md) e [quickstart.md](./quickstart.md).

**Rastreabilidade**: `COR-001..004`, `COR-020`, `AC-COR-021`, `NFR-COR-001/002/007`,
`D-COR-03/04/09`, `FR-001..025` e `SC-001..008`.

**Estado**: lista de trabalho, não implementação. Os caminhos de código propostos devem ser
adaptados à estrutura efetivamente entregue por C01, preservando a divisão de responsabilidades.
Não alterar a feature ativa ou a branch para executar estas tarefas implicitamente.

**Gates bloqueantes**: C01 precisa estar implementada e validada, incluindo autenticação,
autorização, auditoria, UI e esquema v2. O artefato C02 é de propriedade do Core: confirmar a
numeração prevista `0003_cadastros`, publicar e validar a migração no Core antes de espelhá-la.
Até então não implementar substitutos inseguros, nem afirmar que a aplicação está pronta.
Na verificação de 2026-11-16 às 18h12, o checkout não contém `api/src` nem `web/src`; o
manifesto local do Core contém v1 e v2, mas não contém a migração C02. A presença da v2 no
manifesto não comprova sua aplicação às instâncias ou a validação de C01.

**Formato**: `[P]` marca apenas tarefas independentes, em arquivos distintos, depois dos seus
pré-requisitos. Os testes são exigidos pelo plano e pela constituição: escrevê-los e observar
falha relevante antes da implementação. C03 e C06 permanecem fora de escopo; usar fixtures
contratuais explícitas para cenários futuros, sem criar reservas ou movimentos de produção.

## Fase 1: Preparação

- [ ] T001 Confirmar e registrar em `specs/002-unidade-cadastros/evidence.md` que as tarefas de `specs/001-base-acesso-cortivo/tasks.md` estão concluídas e que sessão, projeção, isolamento, auditoria, API, interface e testes C01 passam; bloquear C02 se qualquer pré-requisito faltar.
- [ ] T002 Confirmar com o responsável pelo Core o manifesto e a versão seguinte à v2 em `core/produtos/cortivo/artifact/manifest.json`; registrar versão e identificação do artefato em `specs/002-unidade-cadastros/evidence.md`, sem alterar contratos `/internal/v1`.
- [ ] T003 Verificar em `api/package.json`, `web/package.json` e `package.json` os scripts e dependências do plano, MySQL 8.4 e massa sintética A/B; preservar `api/.env` existente e registrar configuração sem segredos em `specs/002-unidade-cadastros/evidence.md`.

## Fase 2: Fundação bloqueante

- [ ] T004 [P] Escrever em `api/tests/contract/c02-migracao.test.ts` testes que falhem para manifesto, checksums e espelho do artefato publicado, incluindo migração desde banco vazio e v2, proibição de FK entre bancos e privilégios append-only.
- [ ] T005 [P] Escrever em `api/tests/integration/c02-fundacao.test.ts` testes MySQL 8.4 para rollback de negócio quando auditoria falha, versão vencida `409`, idempotência e isolamento A/B com credencial operacional sem `UPDATE`/`DELETE` em auditoria.
- [ ] T006 Solicitar ao dono do Core a publicação da migração C02 em `core/produtos/cortivo/artifact/migrations/0003_cadastros.sql` e atualização de `core/produtos/cortivo/artifact/manifest.json`, usando a numeração efetivamente confirmada; incluir todas as entidades e invariantes de `data-model.md`, manter dados históricos e garantir upgrade v2 e instalação vazia.
- [ ] T007 Espelhar o artefato publicado em `api/tests/fixtures/artifact/` e validar hashes, manifesto, execução de migrações e privilégios com `api/tests/contract/c02-migracao.test.ts`; não editar o espelho como fonte de verdade.
- [ ] T008 Estender `api/tests/helpers/banco-descartavel.ts` para duas instâncias sintéticas com esquema C02, usuários operacionais restritos e fixtures mínimas por história; garantir limpeza apenas dos bancos `t_*` criados pelo teste.
- [ ] T009 Estender os tipos e transações compartilhadas de C01 em `api/src/db/` e `api/src/shared/` para UUID v7, datas UTC, valores inteiros, versão otimista, idempotência e auditoria minimizada na mesma transação; falha de auditoria reverte a mutação.
- [ ] T010 Implementar em `api/src/modules/disponibilidade/intervalos.ts` validação reutilizável de conjuntos semanais e intervalos semiabertos, interseção e subtração, sem depender de agenda ou gravação de slots; cobrir fronteiras em `api/tests/unit/intervalos.test.ts` primeiro.
- [ ] T011 Integrar em `api/src/shared/` guardas existentes de C01 para administrador, Recepção, sessão e projeção em toda operação C02; não aceitar instância, ator ou papel do cliente e manter erros, limites e paginação existentes com teto de 10.000.

**Checkpoint**: T001–T011 concluídas, artefato do Core confirmado, testes de fundação verdes.
Sem isso, as fases seguintes não são executáveis em produção nem contra dados reais.

## Fase 3: US1 — Preparar a unidade (P1; MVP)

**Objetivo**: configurar unidade e horários, visualizar prontidão e preservar fuso central.
**Teste independente**: salvar configuração e dois intervalos; rejeitar sobreposição sem alteração
parcial; verificar pendências e prontidão usando fixtures de serviço/profissional/disponibilidade.

### Testes antes da implementação

- [ ] T012 [P] [US1] Criar `api/tests/contract/unidade-c02.test.ts` para GET/PATCH de `/configuracoes/unidade`, GET/PUT de `/configuracoes/unidade/horarios` e GET de `/configuracoes/prontidao` conforme OpenAPI, incluindo autorização e erros.
- [ ] T013 [P] [US1] Criar `api/tests/integration/unidade-c02.test.ts` com persistência MySQL, duas instâncias, rollback de lote inválido, corrida de versão, identidade central, fuso protegido e critérios de prontidão `FR-001..006`.
- [ ] T014 [P] [US1] Criar `web/tests/e2e/unidade-c02.spec.ts` para formulário, pendências, teclado, erro de horário, 320/360/768/1280 px, zoom 200% e axe.

### Implementação

- [ ] T015 [US1] Implementar tipos e validações em `api/src/modules/unidade/modelo.ts`: identidade e fuso de origem «leitura da origem central; não aceitar identidade enviada como autoridade»; nome «editável pelo administrador»; contatos «textos normalizados, opcionais conforme a política de cadastro»; CEP «validado e armazenado sem máscara»; parâmetros «padrões 15/15; tolerância inteira não negativa; passo em 5, 10, 15, 20 ou 30»; `version` «todo update exige versão vigente».
- [ ] T016 [US1] Implementar em `api/src/modules/unidade/servico.ts` unidade única `id = 1`, horários «início < fim; fim exclusivo; sem sobreposição no mesmo dia», substituição atômica e prontidão com serviço ativo, profissional habilitado e disponibilidade; não permitir alteração corrente do fuso.
- [ ] T017 [US1] Integrar rotas e transações de unidade em `api/src/modules/unidade/rotas.ts` com as guardas e auditoria de C01; confirmar os testes T012–T013.
- [ ] T018 [US1] Criar em `web/src/modules/unidade/Configuracoes.tsx` a tela de unidade, horários e prontidão, máscaras, validação e estados previstos em `contracts/interface.md`; integrar à casca e rotas C01 e confirmar T014.

## Fase 4: US2 — Profissionais e disponibilidade (P1)

**Objetivo**: manter profissionais, habilitações, expediente, bloqueios e perfis.
**Teste independente**: usar serviço ativo de fixture, criar profissional sem conta, habilitá-lo,
salvar expediente com pausa e bloqueio, e verificar vínculo Barbeiro ativo e único.

### Testes antes da implementação

- [ ] T019 [P] [US2] Criar `api/tests/contract/equipe-c02.test.ts` cobrindo rotas C02 de profissional, serviços, expediente e bloqueios e as rotas C01 de criação, listagem, inativação e perfil sem duplicá-las.
- [ ] T020 [P] [US2] Criar `api/tests/integration/equipe-c02.test.ts` para unicidade concorrente de perfil, Recepção lendo profissionais, habilitações ativas, intervalos, conflitos com reservas em fixture C03, inativação, isolamento A/B e auditoria.
- [ ] T021 [P] [US2] Criar `web/tests/e2e/equipe-c02.spec.ts` para profissional sem conta, habilitação de fixture, pausa, bloqueio, perfil acumulado e conflitos, incluindo teclado e axe.
- [ ] T022 [P] [US2] Criar `api/tests/unit/disponibilidade-c02.test.ts` para interseção, pausas, fronteiras semiabertas, bloqueios de unidade/profissional e horários locais ambíguos ou inexistentes.

### Implementação

- [ ] T023 [US2] Estender `api/src/modules/equipe/profissionais.ts`: nome «obrigatório, aparado e validado»; apelido e telefone opcionais; telefone «entrada bruta de 10–11 dígitos para número brasileiro»; `membership_id` «referência do Core, sem FK; único entre vínculos ativos quando presente»; estado «padrão ativo; inativar em vez de excluir» e `version` otimista.
- [ ] T024 [US2] Estender `api/src/modules/equipe/perfis.ts` para `perfis` «pelo menos um perfil; podem ser acumulados», profissional «obrigatório exatamente quando `barbeiro` está presente; aponta a profissional ativo», unicidade entre vínculos vigentes, validação na projeção e coerência de ambas as referências; não ampliar papel central.
- [ ] T025 [US2] Implementar em `api/src/modules/disponibilidade/servico.ts` habilitações «ambas as pontas devem estar ativas ao habilitar», expediente «início < fim; intervalos não sobrepostos por profissional/dia», pausas e disponibilidade por interseção menos bloqueios; preservar histórico.
- [ ] T026 [US2] Implementar em `api/src/modules/disponibilidade/bloqueios.ts` profissional anulável para unidade, início/fim UTC «intervalo semiaberto `[início, fim)`; início < fim», motivo «obrigatório para a ação administrativa», estado «padrão ativo» e versão; recusar alterações conflitantes quando reservas existirem, listando todos os conflitos.
- [ ] T027 [US2] Integrar operações em `api/src/modules/equipe/rotas.ts` e `api/src/modules/disponibilidade/rotas.ts`, reutilizando endpoints C01, autorização por papel e transação auditada; confirmar T019–T020 e T022.
- [ ] T028 [US2] Implementar formulários de equipe e disponibilidade em `web/src/modules/equipe/Profissional.tsx`, com serviços, perfis, intervalos, bloqueios e conflitos; permitir leitura da lista por Recepção sem controles de escrita e confirmar T021.

## Fase 5: US3 — Clientes e privacidade (P1)

**Objetivo**: criar e localizar clientes, preservar histórico e escolhas de contato.
**Teste independente**: criar dois clientes com telefone compartilhado e um sem telefone, buscar
ambos e registrar preferências por canal/finalidade sem envio de mensagens.

### Testes antes da implementação

- [ ] T029 [P] [US3] Criar `api/tests/contract/clientes-c02.test.ts` para lista/criação, detalhe/edição, inativação/reativação e GET/POST de preferências segundo OpenAPI, incluindo perfil Recepção e recusas.
- [ ] T030 [P] [US3] Criar `api/tests/integration/clientes-c02.test.ts` para busca não única, normalização, opções vazias, limites de observação, histórico de preferências, concorrência, inativação com fixture de compromissos e isolamento A/B.
- [ ] T031 [P] [US3] Criar `web/tests/e2e/clientes-c02.spec.ts` para coincidência, ausência de CPF, preferência por profissional ativo, máscaras, histórico, teclado e axe.

### Implementação

- [ ] T032 [US3] Implementar em `api/src/modules/clientes/modelo.ts` nome «obrigatório»; telefone «normalizado anulável» e `telefone_busca` «indexado, não único»; e-mail «validar e normalizar quando informado»; nascimento «data civil; sem conversão de fuso»; observações «até 280 caracteres; minimizar conteúdo e não copiar para auditoria»; profissional preferido «UUID local anulável»; estado e versão.
- [ ] T033 [US3] Implementar em `api/src/modules/clientes/servico.ts` busca paginada, aviso de coincidência sem fusão, validação de profissional ativo, inativação/reativação e bloqueio por compromissos vigentes quando existirem, preservando histórico e auditoria.
- [ ] T034 [US3] Implementar em `api/src/modules/clientes/preferencias.ts` histórico append-only: canal `whatsapp`, `telefone`, `sms`; finalidade `confirmacao`, `lembrete`, `retorno`; `permitido` «escolha explícita»; origem e ator derivados do fluxo/sessão; instante do servidor; mais recente por combinação é vigente e ausência não autoriza contato.
- [ ] T035 [US3] Integrar endpoints em `api/src/modules/clientes/rotas.ts` com autorização Administrador/Recepção, versionamento, idempotência e respostas do contrato; confirmar T029–T030.
- [ ] T036 [US3] Implementar lista, formulário e preferências em `web/src/modules/clientes/Clientes.tsx`, com campos opcionais, máscara, coincidências, profissional preferido, estados e histórico; integrar rotas C01 e confirmar T031.

## Fase 6: US5 — Rastrear alterações administrativas (P1)

**Objetivo**: consultar auditoria mínima e provar integridade e minimização das alterações.
**Teste independente**: executar alterações sintéticas de cada família e consultar eventos como
administrador; negar consulta ao colaborador e impedir alteração/remoção pela credencial operacional.

### Testes antes da implementação

- [ ] T037 [P] [US5] Criar `api/tests/contract/auditoria-c02.test.ts` para GET `/auditoria`, paginação, filtros previstos e negação a usuários sem permissão administrativa.
- [ ] T038 [P] [US5] Criar `api/tests/integration/auditoria-c02.test.ts` para ator, instante, ação, resultado, entidade, correlação, motivo, integridade append-only, rollback e ausência de segredos, contato completo e observação integral; cobrir cada família após sua implementação.
- [ ] T039 [P] [US5] Criar `web/tests/e2e/auditoria-c02.spec.ts` para paginação, estados vazios e sem permissão, teclado e axe usando eventos sintéticos.

### Implementação

- [ ] T040 [US5] Implementar consulta em `api/src/modules/auditoria/servico.ts`: `ator_membership_id`, `ator_nome` da projeção; `acao`, `resultado` em «catálogo controlado»; motivo «texto opcional limitado»; snapshots «sem segredos e contatos completos»; `correlation_id` UUID; acesso somente administrativo.
- [ ] T041 [US5] Integrar GET paginado em `api/src/modules/auditoria/rotas.ts` e estender catálogo de ações na infraestrutura C01, sem oferecer atualização, exclusão, exportação ou consulta analítica; confirmar T037–T038.
- [ ] T042 [US5] Criar `web/src/modules/auditoria/Auditoria.tsx` com lista paginada minimizada, proteção da rota, estados e campos do contrato; confirmar T039.

## Fase 7: US4 — Catálogo de serviços e itens (P2)

**Objetivo**: manter catálogo, estados e dados de venda sem movimentar estoque.
**Teste independente**: criar serviço e itens de revenda/insumo, rejeitar valores inválidos e
inativar registros preservando referências históricas.

### Testes antes da implementação

- [ ] T043 [P] [US4] Criar `api/tests/contract/catalogo-c02.test.ts` cobrindo lista, criação, detalhe, edição, inativação e reativação de `/servicos` e `/itens` conforme OpenAPI, inclusive leitura Recepção.
- [ ] T044 [P] [US4] Criar `api/tests/integration/catalogo-c02.test.ts` para valores limites, estado, vínculos e histórico, versão concorrente, imutabilidade de unidade/precisão após movimento em fixture C06, auditoria e isolamento A/B.
- [ ] T045 [P] [US4] Criar `web/tests/e2e/catalogo-c02.spec.ts` para serviço, item de revenda/insumo, máscaras monetárias, estados, teclado e axe.

### Implementação

- [ ] T046 [US4] Implementar em `api/src/modules/catalogo/servicos.ts` nome «obrigatório», duração «positivo», preço em centavos «não negativo», cadência «se presente, positivo», estado «somente ativo selecionável em novas operações» e versão otimista; manter histórico.
- [ ] T047 [US4] Implementar em `api/src/modules/catalogo/itens.ts` unidade `un`, `ml` ou `g` «fixa depois do primeiro movimento»; casas «inteiro de 0 a 3» e fixas depois do movimento; uso `revenda`, `insumo` «pelo menos uma modalidade»; preço «requerido quando revenda habilitada; não negativo»; saldo mínimo «milésimos anulável/não negativo»; inativação e versão.
- [ ] T048 [US4] Integrar rotas em `api/src/modules/catalogo/rotas.ts` e transações auditadas; preservar uso de catálogo por prontidão e habilitações, sem implementar movimentos; confirmar T043–T044.
- [ ] T049 [US4] Criar `web/src/modules/catalogo/Catalogo.tsx` com abas, listagem e formulários de serviços e itens, controle de estado, máscaras e permissões; confirmar T045.

## Fase 8: Validação transversal e entrega

- [ ] T050 Executar em `api/tests/integration/c02-isolamento.test.ts` casos negativos A/B para cada nova rota, ID cruzado e associação; testar sessões revogadas, papel rebaixado, paginação, idempotência e tratamento seguro de erros.
- [ ] T051 Executar em `api/tests/integration/auditoria-c02.test.ts` a matriz completa após US1–US5, incluindo perfil, profissional, horário, bloqueio, cliente, preferência, serviço e item; provar atomicidade, privilégios e minimização.
- [ ] T052 Executar `npm run typecheck`, `npm run lint`, `npm run test:unit`, `npm run test:integration`, `npm run test:contract`, `npm run test:e2e`, `npm run build` e `npm run check:bundle` na raiz; registrar comandos e resultados em `specs/002-unidade-cadastros/evidence.md`.
- [ ] T053 Medir em `specs/002-unidade-cadastros/evidence.md` p95 de listas e busca ≤ 800 ms com 10 sessões concorrentes, 10 mil clientes e 12 profissionais sintéticos; registrar ambiente, método e resultados sem segredos.
- [ ] T054 Registrar em `specs/002-unidade-cadastros/evidence.md` os testes de usabilidade com cinco administradores/operadores e os limiares `SC-001`, `SC-007`, `SC-008` (pelo menos quatro de cinco), além de `SC-002..006`, axe, teclado, viewports e zoom 200%; não declarar aprovação sem evidência.
- [ ] T055 Atualizar `specs/002-unidade-cadastros/quickstart.md` e documentação operacional pertinente com versões efetivas, comandos verificados, migração e recuperação; não incluir dados reais, credenciais ou segredos.

## Dependências e execução

```text
T001 → T002 → T003 → T004–T005 → T006 → T007 → T008 → T009 → T010 → T011
                                                                ├→ US1 ─┐
                                                                ├→ US2 ─┤
                                                                ├→ US3 ─┤→ validação transversal
                                                                ├→ US5 ─┤
                                                                └→ US4 ─┘
```

O diagrama representa gates de entrega, não dependência de negócio entre histórias: US1 usa
fixtures para testar prontidão antes de US2/US4; US2 usa serviço de fixture antes de US4; US3
usa profissional de fixture antes de US2. A integração real entre histórias e a matriz completa
de auditoria só fecham depois de todas as histórias. US5 usa a infraestrutura de auditoria
fundacional; seu teste de cobertura completa roda novamente na fase final. T010 inclui testes
unitários antes da lógica, e T050 inclui criação dos testes antes de sua execução.

Por história, testes em arquivos separados podem ser escritos em paralelo: US1 T012–T014;
US2 T019–T022; US3 T029–T031; US5 T037–T039; US4 T043–T045. Implementações em arquivos
compartilhados ou com dependências devem ser serializadas. A marca `[P]` não permite iniciar
histórias antes do checkpoint da fundação.

**Estratégia**: entregar primeiro US1 como MVP verificável com fixtures e, depois, US2, US3 e
US5 (P1) e US4 (P2). O MVP não representa a fatia completa; prontidão real e auditoria abrangente
dependem da integração final. Não substituir as dependências C01/Core por simulações em produção.
