# Contrato de interface — fatia C03 Agenda e reservas

Aplicação de `docs/modelagem/04-interface.md` e de `NFR-COR-002`. A casca, o menu, a marca,
breadcrumbs, autenticação e cliente HTTP são os já fornecidos por C01; o layout de configuração e
parâmetros da unidade vem de C02. Esta fatia não entrega fila, atendimento ou caixa.

## Rotas e permissões

| Rota | Tela e ações | Acesso |
| --- | --- | --- |
| `/agenda` | Agenda diária por profissional; alternar entre grade e lista; filtrar data e profissional | Administrador, Recepção; Barbeiro somente agenda própria |
| `/agenda/nova` | Selecionar cliente, serviços, profissional e horário; revisar duração/preço antes de salvar | Administrador, Recepção |
| `/agenda/:id` | Detalhe da reserva; remarcar, cancelar, registrar chegada ou falta quando permitido | Administrador, Recepção; Barbeiro somente leitura da própria reserva |

Ocultar ações na interface não substitui autorização da API. Toda rota e ação verifica papel,
perfil e propriedade no servidor; um barbeiro não acessa reservas de outro profissional. C03 não
adiciona ações de iniciar atendimento, fila ou confirmar encaixe.

## Formulários e apresentação

| Fluxo | Campo/controle | Formatação e validação visível |
| --- | --- | --- |
| Agenda | Data | Data civil `AAAA-MM-DD`, exibida como data local da unidade |
| Agenda | Profissional | Apenas profissionais ativos; barbeiro vê apenas o próprio |
| Reserva | Cliente | Busca/autocomplete de clientes ativos; seleção obrigatória |
| Reserva | Serviços | Um ou mais serviços ativos; mostrar duração e preço congelados propostos |
| Reserva | Horário | Horários locais; início/fim visíveis; mostrar se janela não comporta o total |
| Reserva | Passo | Usar configuração existente de C02 (padrão 15 min; permitidos 5/10/15/20/30) |
| Remarcação | Nova data/profissional/horário | Revalidar capacidade; manter snapshots se serviços não mudarem |
| Troca de serviços | Confirmação de diferenças | Apresentar preço/duração anterior e novo antes de confirmar |
| Cancelamento | Motivo | Obrigatório, texto limitado; confirmação explícita |
| Falta | Ação | Desabilitada até a tolerância; apresentar horário-limite e estado de chegada/atendimento |

Horários inválidos, conflito, indisponibilidade, ausência de permissão e falha recuperável têm
mensagem clara e associada à ação. Uma falha de mutação mantém o estado anterior e permite
recarregar/revisar a agenda; respostas de sucesso são confirmadas pelos dados devolvidos pela API.

## Estados e feedback

Cada tela suporta carregando, vazio, sem resultados, inválido, enviando, sucesso, erro recuperável,
conflito de capacidade, sem permissão e indisponível. Conflitos apresentam motivo e alternativa de
reconsulta. Usar status com texto e ícone/semântica, não apenas cor; não depender de hover ou
arraste. A chegada/falta e o cancelamento são ações confirmadas, identificadas por rótulo textual.

## Acessibilidade e viewport

- Agenda em lista é uma opção completa, sempre disponível; em viewport estreito é a apresentação
  inicial. Grade não é o único meio de localizar ou operar um horário.
- Fluxos críticos são navegáveis por teclado, com foco visível, ordem coerente, rótulos persistentes
  e retorno de foco após diálogos.
- Não exigir interação de arrastar. Conflitos e estados são anunciados por texto e não só por cor.
- Testar 320, 360, 768 e 1280 px, zoom 200%, leitores de tela nos fluxos críticos e movimento
  reduzido. Não impor rolagem horizontal à página.
- E2E com Playwright + axe sem violações sérias/críticas nas jornadas de agenda e reserva.

## Contrato de dados

Os nomes dos campos, parâmetros, estados e respostas HTTP estão em
[api-cortivo-c03.openapi.yaml](./api-cortivo-c03.openapi.yaml). Datas de agenda representam datas
civis do fuso configurado na unidade; os instantes retornados incluem offset/UTC inequívoco.
