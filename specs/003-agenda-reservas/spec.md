# Feature Specification: Agenda e reservas do Cortivo (C03)

**Feature Branch**: `003-C03-agenda-e-reservas`

**Created**: 2026-11-16

**Status**: Draft

**Input**: User description: "`OR-006`; `AC-COR-005`, `AC-COR-007`"

**Rastreabilidade**: Fatia `C03`; requisitos canônicos `COR-005` e `COR-006` (o identificador informado como `OR-006` corresponde a `COR-006` no escopo); aceites `AC-COR-005` e `AC-COR-007`; decisão `D-COR-04`.

**Referências de escopo**: [requisitos funcionais](../../docs/escopo/03-requisitos-funcionais.md), [qualidade e aceite](../../docs/escopo/05-qualidade-e-aceite.md), [plano SDD](../../docs/escopo/06-plano-sdd.md), [decisões do Cortivo](../../docs/modelagem/05-decisoes.md) e [modelo de dados](../../docs/modelagem/02-modelo-de-dados.md).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Consultar disponibilidade e reservar (Priority: P1)

A recepção consulta a agenda por dia e profissional, encontra horários compatíveis com os serviços pedidos e reserva um horário para um cliente identificado. A agenda deve apresentar horários locais e deixar claro quando um horário não comporta o atendimento.

**Why this priority**: Reservas válidas são a atividade central da agenda e a base para a operação diária da unidade.

**Independent Test**: Preparar unidade, profissional, serviços, expediente e cliente; consultar a agenda e criar reservas válidas e inválidas, verificando a duração calculada, a disponibilidade e a resposta a conflitos.

**Acceptance Scenarios**:

1. **Given** profissional elegível, expediente disponível e cliente sem outra reserva vigente no período, **When** a recepção reserva serviços com duração total compatível com a janela, **Then** a reserva é confirmada para o intervalo correto e os horários são apresentados no fuso da unidade.
2. **Given** uma reserva das 09h às 09h30 e outra às 10h para o mesmo profissional, **When** a recepção tenta reservar das 09h15 às 09h45, **Then** a sobreposição é recusada, a agenda explica o conflito e as reservas existentes permanecem inalteradas.
3. **Given** a janela livre das 09h30 às 10h, **When** a recepção consulta se há espaço para um atendimento de 30 ou 35 minutos, **Then** 30 minutos são indicados como compatíveis e 35 minutos como incompatíveis.
4. **Given** duas solicitações concorrentes para horários que conflitam, **When** ambas tentam reservar, **Then** no máximo uma reserva conflitante é confirmada e a outra recebe a indicação de indisponibilidade atualizada.

### User Story 2 - Remarcar, cancelar e registrar chegada (Priority: P1)

A recepção localiza uma reserva vigente, altera seu horário ou profissional quando necessário, cancela compromissos com um motivo ou registra que o cliente chegou. A reserva deve continuar consistente com a disponibilidade e preservar as condições dos serviços já combinados quando estes não forem alterados.

**Why this priority**: A equipe precisa manter a agenda confiável diante de mudanças de planos e da chegada dos clientes.

**Independent Test**: Criar reservas, remarcar sem alterar serviços, tentar alterações que conflitam, cancelar com motivo e registrar a chegada; verificar os horários liberados e o histórico de cada ação.

**Acceptance Scenarios**:

1. **Given** uma reserva vigente, **When** a recepção remarca para outro horário ou profissional disponível sem trocar serviços, **Then** a reserva atualizada mantém os preços e as durações originalmente combinados.
2. **Given** uma remarcação que conflita com expediente, bloqueio, reserva vigente do profissional ou compromisso do cliente, **When** a recepção confirma a mudança, **Then** a alteração é recusada com explicação do conflito e a reserva anterior permanece válida.
3. **Given** uma reserva vigente, **When** a recepção a cancela informando o motivo, **Then** o intervalo deixa de ocupar a agenda e o motivo fica associado ao cancelamento.
4. **Given** um cliente presente com reserva vigente, **When** a equipe registra sua chegada, **Then** a reserva passa a indicar a chegada e mantém os dados previamente combinados.
5. **Given** uma reserva que será remarcada com serviço incluído ou substituído, **When** a recepção inicia a confirmação, **Then** vê as mudanças de preço e duração antes de aceitar e, após confirmar, a reserva passa a refletir os novos serviços.

### User Story 3 - Registrar falta após a tolerância (Priority: P2)

A equipe identifica uma reserva sem chegada ou atendimento iniciado e pode registrá-la como falta somente depois da tolerância configurada para a unidade. Até essa decisão, a reserva continua ocupando o horário; após registrar a falta, o tempo restante pode ser disponibilizado.

**Why this priority**: Uma regra explícita evita liberar horários prematuramente ou manter indisponível um período que já pode ser reaproveitado.

**Independent Test**: Criar uma reserva sem chegada, verificar que não pode ser marcada como falta antes do limite, avançar o relógio de teste além da tolerância e registrar a falta; verificar a liberação do período residual.

**Acceptance Scenarios**:

1. **Given** uma reserva sem chegada e sem atendimento iniciado, **When** a equipe tenta registrar falta antes do início previsto acrescido da tolerância configurada, **Then** a ação é recusada e a reserva continua ocupando o intervalo.
2. **Given** uma reserva sem chegada e sem atendimento iniciado, **When** a equipe registra falta a partir do fim da tolerância configurada, **Then** a falta é registrada e o horário residual deixa de ser ocupado.
3. **Given** que o atendimento da reserva já foi iniciado, **When** a equipe tenta registrar falta, **Then** a ação é recusada.
4. **Given** que a tolerância da unidade não foi alterada, **When** a equipe consulta o limite de falta, **Then** o padrão é de 15 minutos.
5. **Given** que a unidade ainda não ajustou seus parâmetros, **When** a equipe consulta a grade, **Then** o passo padrão é de 15 minutos; ao configurar, só são aceitos passos de 5, 10, 15, 20 ou 30 minutos e tolerâncias inteiras não negativas.

### Edge Cases

- Um serviço está inativo ou o profissional não está habilitado para todos os serviços solicitados.
- O horário solicitado ultrapassa o expediente, atravessa uma pausa ou coincide com bloqueio.
- A reserva termina exatamente quando outra começa; intervalos adjacentes são permitidos, mas qualquer sobreposição não.
- O cliente já possui outra reserva vigente no período solicitado, ainda que seja com outro profissional.
- Uma reserva alcança o horário previsto, mas ainda está dentro da tolerância; continua ocupando o intervalo até a equipe decidir a ação permitida.
- Duas alterações simultâneas tentam ocupar a mesma capacidade; conflitos são revalidados no momento da confirmação.
- Uma reserva já cancelada, marcada como falta ou em atendimento recebe uma nova tentativa de alteração incompatível com seu estado.
- A unidade altera a duração ou o preço de um serviço após a reserva; os valores e duração originalmente acordados não mudam por essa alteração.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A recepção MUST poder consultar a agenda por dia e profissional, com os horários exibidos no fuso local da unidade.
- **FR-002**: A recepção MUST poder criar uma reserva para cliente identificado, selecionando um ou mais serviços ativos e um profissional habilitado para todos eles.
- **FR-003**: O horário reservado MUST corresponder à soma das durações dos serviços no momento da reserva e caber integralmente no expediente, sem sobrepor bloqueio, reserva vigente do profissional ou reserva vigente do cliente.
- **FR-004**: A disponibilidade apresentada MUST ser revalidada na confirmação da reserva; em concorrência, reservas conflitantes não podem ambas ser confirmadas.
- **FR-005**: A agenda MUST permitir consultar se uma janela comporta a duração solicitada, inclusive para avaliar a disponibilidade de um encaixe, sem incluir nesta fatia o gerenciamento da fila ou a confirmação de encaixes.
- **FR-006**: Pessoas autorizadas MUST poder remarcar uma reserva, revalidando toda a alocação; quando os serviços não forem trocados, a mudança MUST preservar seus preços e durações acordados.
- **FR-007**: Quando a remarcação incluir ou substituir serviços, a equipe MUST ver as alterações de preço e duração antes de confirmar; os novos serviços passam a ser as condições acordadas da reserva após a confirmação.
- **FR-008**: Pessoas autorizadas MUST poder cancelar uma reserva informando o motivo; após o cancelamento, o período deve deixar de bloquear a agenda.
- **FR-009**: A equipe MUST poder registrar a chegada do cliente em uma reserva vigente, sem alterar os serviços ou as condições comerciais da reserva.
- **FR-010**: A equipe MUST poder registrar falta somente quando não houver chegada nem atendimento iniciado e o horário atual tiver alcançado o início previsto acrescido da tolerância da unidade; o padrão da tolerância MUST ser 15 minutos.
- **FR-011**: Uma reserva que ultrapassou o horário previsto MUST continuar ocupando sua capacidade até ser cancelada, marcada como falta ou ter o atendimento iniciado; ao registrar falta, a capacidade residual MUST ser liberada.
- **FR-012**: A unidade MUST poder configurar a tolerância de falta e o passo da grade em minutos inteiros não negativos para tolerância e em um dos valores 5, 10, 15, 20 ou 30 para o passo; ambos MUST iniciar em 15 minutos.
- **FR-013**: Operações que alterem uma reserva MUST apresentar um resultado compreensível quando a ação for recusada por conflito, estado inválido ou falta de permissão; os dados vigentes não podem ser substituídos por uma alteração recusada.

### Key Entities

- **Reserva**: compromisso de um cliente com um profissional, com início, fim, estado, serviços combinados e histórico de alterações operacionais.
- **Item da reserva**: serviço acordado, incluindo o nome, a duração e o preço válidos no momento em que foi reservado.
- **Disponibilidade**: períodos em que a unidade e o profissional podem atender, considerando expediente, pausas, bloqueios e reservas vigentes.
- **Chegada**: registro de que o cliente compareceu para uma reserva, associado ao instante e à reserva correspondente.
- **Falta**: estado registrado pela equipe para uma reserva elegível após a tolerância da unidade.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos testes para intervalos sobrepostos são recusados e 100% dos intervalos adjacentes sem sobreposição são aceitos.
- **SC-002**: Nos casos do `AC-COR-005`, o sistema recusa a reserva 09h15–09h45, reconhece que 30 minutos cabem entre 09h30 e 10h e reconhece que 35 minutos não cabem.
- **SC-003**: Nos casos do `AC-COR-007`, 100% das remarcações sem troca de serviço preservam o preço e a duração originais; bloqueios conflitantes são recusados; e a falta só libera o tempo residual depois da tolerância.
- **SC-004**: Em todos os testes concorrentes de capacidade, no máximo uma reserva conflitante é confirmada.
- **SC-005**: Em um teste de usabilidade com cinco profissionais de recepção, ao menos quatro conseguem criar ou remarcar uma reserva válida em até dois minutos sem ajuda externa.
- **SC-006**: Em pesquisa pós-tarefa com cinco profissionais de recepção, ao menos quatro identificam corretamente por que uma reserva foi recusada e qual ação podem tomar em seguida.

## Assumptions

- C01 e C02 já fornecem unidade, fuso, clientes, serviços, profissionais, habilitações, expediente, pausas, bloqueios e perfis de acesso.
- O usuário que opera agenda é administrador ou colaborador com perfil e permissão compatíveis; a autorização é verificada pela unidade e pela reserva afetada.
- O passo padrão da grade e a tolerância padrão de falta são 15 minutos, conforme D-COR-04; os dois valores são configuráveis por unidade.
- A tolerância de falta se completa no instante correspondente ao início previsto mais a tolerância configurada.
- Valores e durações dos serviços são preservados na reserva; mudança do catálogo não altera compromissos já feitos.
- Os intervalos são tratados como início incluído e fim excluído: dois compromissos consecutivos podem compartilhar a fronteira sem se sobrepor.
- A fatia C03 cobre agenda, reservas, remarcação, cancelamento, chegada e falta. Fila de espera, ordenação, encaixe confirmado e atendimento pertencem à fatia C04.
- Testes e demonstrações usam dados sintéticos; o uso de dados reais permanece sujeito às decisões de retenção e privacidade do produto.
