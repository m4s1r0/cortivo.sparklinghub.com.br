# Research — 003 Agenda e reservas do Cortivo (C03)

Decisões derivadas da especificação C03, constituição do Cortivo, requisitos de produto, modelo
lógico, contratos C01/C02 e manifests existentes. Não há questão funcional em aberto que bloqueie
o design. Dependências de implementação e do Core são pré-condições registradas, não decisões
presumidas.

## R-01 — Limite funcional e capacidades de agenda

**Decision**: C03 inclui consulta da agenda e janelas livres, criação/remarcação/cancelamento,
chegada e falta. A consulta de capacidade para 30/35 minutos do `AC-COR-005` é informativa; não
cria fila, reserva encaixe ou atendimento.

**Rationale**: O plano SDD separa C03 (`COR-005/006`) de C04 (`COR-007..010`). O cenário de aceite
inclui consulta de encaixe, mas a criação e conversão de entradas de fila são explicitamente C04.

**Alternatives considered**: Implementar a fila/encaixe completo em C03 foi rejeitado por quebrar
sequência, propriedade de escopo e teste independente de C04.

## R-02 — Stack e estrutura de aplicação

**Decision**: Manter TypeScript 5.8 / Node.js 22, Hono 4, Kysely 0.29, mysql2 3 e uuid 11 na API;
React 19, React Router 7, TanStack Query 5, design system 0.5.0, Tailwind 4 e Vite 7 na SPA.
Manter Vitest, Playwright e axe para validação.

**Rationale**: São as versões declaradas nos manifests do workspace `api/` e `web/`, e a estrutura
monolítica é mandatória na constituição. Nenhuma nova dependência é necessária para C03.

**Alternatives considered**: Introduzir serviço separado ou outro sistema de calendário foi
rejeitado por aumentar a superfície e desviar da arquitetura/stack existentes.

## R-03 — Persistência, snapshots e esquema

**Decision**: Persistir reserva e itens no banco operacional exclusivo da instância. Usar UUID v7,
instantes UTC (`DATETIME(6)`), estado explícito, versão otimista e snapshots imutáveis de nome,
duração e preço do serviço. Aplicar migração aditiva depois do esquema C02 v3; reservar `0004_agenda`
até confirmação/publicação formal pelo Core.

**Rationale**: O modelo canônico define `agendamento` e `agendamento_item`, e exige que a duração
fim-a-fim corresponda à soma dos snapshots. O Core é dono do artefato executável; versão proposta
não deve ser aplicada ou anunciada como publicada antes da confirmação de C02 e do Core.

**Alternatives considered**: Gravar apenas IDs do catálogo foi rejeitado porque uma mudança futura
de serviço alteraria retroativamente preço/duração; executar migração local independente foi
rejeitado pela constituição e pelo provisionamento central.

## R-04 — Disponibilidade, intervalos e horário local

**Decision**: Calcular disponibilidade como interseção do horário da unidade e expediente do
profissional, subtraindo pausas/bloqueios e reservas vigentes. Tratar reservas como intervalos
semiabertos `[início, fim)`: intervalos adjacentes não conflitam. Receber datas/horários civis no
fuso IANA da unidade e persistir instantes UTC; duração é soma de minutos inteiros congelados.

**Rationale**: `COR-004/005`, D-COR-04 e modelagem 02 estabelecem a disponibilidade, fuso operacional,
intervalos semiabertos e snapshots. A fronteira `[09:00,09:30)` / `[09:30,10:00)` permite
atendimentos consecutivos sem falso conflito.

**Alternatives considered**: Fazer aritmética em horário do navegador ou usar intervalos fechados
foi rejeitado por inconsistência de fuso e conflito incorreto na fronteira.

## R-05 — Serialização da capacidade e idempotência

**Decision**: Validar disponibilidade novamente na transação de cada mutação; serializar
requisições concorrentes que compartilham profissional ou cliente em MySQL, adquirir locks em
ordem determinística e então consultar/revalidar sobreposições. Reservar, remarcar e cancelar usam
o mecanismo compartilhado `Idempotency-Key`; mesma chave e payload repete resultado, payload
diferente retorna conflito.

**Rationale**: Disponibilidade pré-consultada pode ficar obsoleta. A constituição exige que a
capacidade seja protegida contra corrida em MySQL 8.4 real, bem como idempotência nas operações
críticas.

**Alternatives considered**: Confiar somente no estado visual da agenda ou em validação em memória
foi rejeitado por não proteger duas requisições independentes nem instâncias de processo distintas.

## R-06 — Estados, falta e auditoria

**Decision**: Manter os estados de reserva definidos no modelo canônico; permitir transições apenas
por ações válidas. A falta exige ausência de chegada/atendimento e instante atual igual ou posterior
ao início previsto mais a tolerância configurada (padrão 15 min). Até cancelamento, falta ou início
de atendimento, a reserva continua ocupando capacidade. Registrar alterações críticas na auditoria
append-only, atômica com a mutação.

**Rationale**: `COR-006`, D-COR-04, `AC-COR-007` e Princípios IV/VI estabelecem essas invariantes.
Não deve haver liberação automática ao fim da tolerância.

**Alternatives considered**: Liberar automaticamente a janela no vencimento foi rejeitado porque
o requisito mantém a reserva ocupada até ação explícita da equipe.

## R-07 — Contratos e autorização

**Decision**: Expor contrato aditivo na API interna do produto em `/api`, preservando sessão,
proteção de origem, JSON, cabeçalhos, envelope de erro, UUID de correlação e limite de corpo de
C01. Admin e recepção operam reservas; barbeiro consulta somente a própria agenda; serviços sempre
verificam perfil, papel, instância e escopo do objeto no servidor. Nenhuma mudança em
`/internal/v1`.

**Rationale**: A matriz e as rotas de agenda estão em `docs/modelagem/04-interface.md`; os princípios
I/II/III e a linha de base SEC-BASE são mandatórios.

**Alternatives considered**: Tratar papel/perfil enviado pelo browser como autoridade ou ampliar
permissão de barbeiro para alterar reservas foi rejeitado por violar o modelo de autorização.

## R-08 — Interface e acessibilidade

**Decision**: Disponibilizar agenda diária em grade e em lista, com lista acessível sempre
selecionável e preferencial em viewport estreito. Não depender de arrastar, cor ou hover; ações
críticas funcionam por teclado, mostram conflitos e estados distinguíveis, e respeitam 320 px/zoom
200%.

**Rationale**: `NFR-COR-002` e `docs/modelagem/04-interface.md` exigem a alternativa em lista porque
o design system não fornece componente nativo de agenda.

**Alternatives considered**: Grade exclusiva ou interação por arraste foi rejeitada por não ser
acessível nem adequada a telas estreitas.

## R-09 — Dependências de execução

**Decision**: Tratar implementação validada de C01 e C02 como pré-requisito, além da publicação
pelo Core do artefato de esquema C03. Usar dados sintéticos até decisão D-COR-07.

**Rationale**: O checkout atual tem manifests e documentos de planejamento, mas não possui
`api/src` ou `web/src`; C02 fornece os cadastros/parâmetros consumidos por C03. A constituição
reserva ao Core o artefato executável.

**Alternatives considered**: Duplicar autenticação, cadastros ou provisionamento no trabalho C03 foi
rejeitado. Se C01/C02 ainda não estiverem implementadas, a execução deve ser bloqueada ou as
dependências planejadas explicitamente antes de código dependente.
