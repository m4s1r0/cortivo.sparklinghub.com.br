# Data Model — 003 Agenda e reservas do Cortivo (C03)

Modelo lógico C03 compatível com [modelagem 02](../../docs/modelagem/02-modelo-de-dados.md) e
[modelo C02](../002-unidade-cadastros/data-model.md). O banco operacional é exclusivo da instância;
C03 depende das entidades de C01/C02 e acrescenta reservas. O artefato de migração executável
pertence ao SparkCore.

## Convenções e limites

- PK de negócio: `BINARY(16)` UUID v7. Referências `cliente_id`, `profissional_id` e `servico_id`
  são UUIDs locais; não há FK entre banco operacional e projeção de acesso.
- Instantes são `DATETIME(6)` UTC. Datas/horários exibidos e recebidos como horário civil são
  interpretados no fuso IANA da unidade. Intervalos de ocupação são `[início, fim)`.
- Dinheiro é `BIGINT` em centavos; duração é inteiro positivo em minutos; cada reserva preserva
  snapshots comerciais, sem depender de valores atuais do catálogo.
- Mutação de estado e auditoria append-only são atômicas. Reservar, remarcar e cancelar seguem a
  tabela de idempotência, escopada por chave, ator e operação, com retenção de 24 horas conforme
  C01.
- Agendamentos históricos não são removidos. Consultas e mutações sempre se limitam à instância
  autenticada e autorizada pelo servidor.
- O número proposto para a migração é v4 (`0004_agenda`) após C02 v3. A versão final e seu artefato
  precisam ser confirmados e publicados pelo Core antes de integração.

## Entidades

### Agendamento (`agendamento`)

Representa um compromisso de um cliente com um profissional na unidade.

| Campo lógico | Representação | Regra |
| --- | --- | --- |
| Identificador | UUID v7 binário | Chave primária local |
| Cliente | `cliente_id` UUID local | Obrigatório; cliente ativo na criação |
| Profissional | `profissional_id` UUID local | Obrigatório; ativo e habilitado para todos os serviços |
| Início/fim | instantes UTC | `fim > início`; derivado da soma das durações congeladas |
| Estado | `reservado`, `chegou`, `em_atendimento`, `concluido`, `interrompido`, `cancelado`, `falta` | Transição somente por ação permitida; estados terminais não ocupam capacidade |
| Origem | `agenda` ou `encaixe` | C03 cria `agenda`; encaixes são geridos em C04 |
| Chegada | `chegada_em` UTC opcional | Definido pelo servidor na ação de chegada |
| Motivo | texto limitado opcional | Obrigatório para cancelamento; validar tamanho e minimizar dados |
| Criador/atualizador | ator da projeção | Obtido da sessão, nunca do payload |
| Versão | inteiro sem sinal | Atualização otimista; versão divergente retorna conflito |
| Instantes de criação/atualização | UTC | Geridos pelo servidor |

**Ocupação**: `reservado`, `chegou` e `em_atendimento` ocupam a janela. A reserva continua
ocupando-a após o início previsto até transição explícita para `cancelado`, `falta` ou início do
atendimento (este último permanece ocupado até sua conclusão/interrupção, fluxo C04).

**Conflitos**: não pode haver interseção `[a.início,a.fim) ∩ [b.início,b.fim)` entre reservas
vigentes do mesmo profissional ou do mesmo cliente. A verificação é serializada na transação com
locks MySQL e revalidada após adquirir os locks; fim igual a início de outra reserva é permitido.

### Item do agendamento (`agendamento_item`)

Snapshot do serviço acordado na reserva.

| Campo lógico | Representação | Regra |
| --- | --- | --- |
| Agendamento | UUID local | Obrigatório; relação local ao agendamento |
| Ordem | inteiro não negativo | Determina a ordem dos serviços |
| Serviço | UUID local | Referência histórica ao serviço selecionado |
| Nome | texto snapshot | Não muda quando o catálogo é editado |
| Duração | inteiro positivo em minutos | Congelada no momento da criação ou inclusão confirmada |
| Preço | inteiro não negativo em centavos | Congelado no momento da criação ou inclusão confirmada |

Cada reserva tem pelo menos um item e `agendamento.fim` é igual ao início mais a soma das
durações em minutos. Trocar horário/profissional sem substituir serviços preserva os snapshots.
Inclusão/substituição exige apresentar diferenças antes da confirmação; confirmar grava os novos
snapshots e revalida capacidade dentro da transação.

### Disponibilidade (derivada)

Não é uma reserva nem um recurso persistido. Para uma data e profissional, resulta da interseção
dos horários da unidade e expediente do profissional, subtraindo pausas, bloqueios e todas as
reservas vigentes do profissional. A consulta de criação também verifica que o cliente não possui
reserva vigente sobreposta e que o profissional é elegível para cada serviço.

Uma janela sugerida não garante capacidade; a mutação sempre repete a validação dentro da
transação. Tolerância de falta e passo da grade são os parâmetros da unidade originados em C02,
com padrão 15 minutos; C03 os consome, sem criar um segundo cadastro ou fonte de configuração.

### Auditoria (existente, append-only)

Usa a entidade de infraestrutura existente, sem tabela nova C03. Registra ator, instante, ação,
entidade/reserva, correlação, resultado e snapshots seguros de alteração conforme a convenção do
produto. A credencial da aplicação não atualiza nem exclui auditoria.

Eventos C03: `agendamento.criar`, `agendamento.remarcar`, `agendamento.cancelar`,
`agendamento.chegada` e `agendamento.falta`. Motivo de cancelamento é registrado; logs e snapshots
não incluem dados pessoais além do estritamente necessário.

## Relacionamentos

- Um cliente pode ter vários agendamentos históricos; cada agendamento pertence a um único cliente.
- Um profissional pode ter vários agendamentos históricos; cada agendamento ocupa um profissional.
- Um agendamento tem um ou mais itens de serviço em ordem.
- Cada item referencia o catálogo de serviços para histórico, mas seus dados comerciais são
  independentes do estado atual desse catálogo.
- Uma reserva não cria nem depende de fila C04 ou atendimento C04 durante C03.

## Transições permitidas em C03

| Estado atual | Ação | Estado seguinte | Pré-condições e efeitos |
| --- | --- | --- | --- |
| — | Criar reserva | `reservado` | Cliente/profissional/serviços ativos, elegibilidade e disponibilidade confirmadas |
| `reservado` | Remarcar | `reservado` | Nova alocação revalidada; snapshots preservados se os serviços não mudarem |
| `reservado` | Registrar chegada | `chegou` | Reserva vigente e cliente presente; horário de chegada do servidor |
| `reservado` | Cancelar | `cancelado` | Motivo obrigatório; libera capacidade |
| `chegou` | Cancelar | `cancelado` | Motivo obrigatório e sem atendimento iniciado |
| `reservado` | Registrar falta | `falta` | Sem chegada/atendimento; instante ≥ início + tolerância |

`em_atendimento`, `concluido` e `interrompido` pertencem ao ciclo operacional de C04. Falta não é
permitida depois de chegada ou início de atendimento. Repetir uma operação com a mesma chave e
payload retorna a resposta original; reutilizar chave com outro payload retorna `409`.

## Validações derivadas dos requisitos

- O serviço tem de estar ativo no momento em que é adicionado/confirmado e o profissional deve
  estar habilitado a todos os itens.
- Duração final positiva; horários dentro do expediente, fora de pausas e bloqueios; sem conflito
  de profissional ou cliente.
- Revalidar toda alocação em criação/remarcação, ainda que a tela tenha mostrado disponibilidade.
- Cancelamento exige motivo. Falta exige ausência de chegada e atendimento e o limite da tolerância.
- Somente perfis autorizados podem executar cada ação; barbeiro tem leitura limitada à própria
  agenda e não pode mudar a autoridade enviando `profissionalId`.
- Versão/estado obsoletos retornam conflito sem substituir reserva vigente.
