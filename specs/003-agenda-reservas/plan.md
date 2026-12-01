# Implementation Plan: Agenda e reservas do Cortivo (C03)

**Branch**: `003-c003-agenda` | **Date**: 2026-11-16 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/003-agenda-reservas/spec.md`

## Summary

Entregar C03: consulta da agenda e disponibilidade, criação e remarcação de reservas, cancelamento,
registro de chegada e registro de falta após a tolerância da unidade. Cálculo de janelas usa os
serviços, profissional, cliente, expediente e bloqueios já cadastrados em C02; toda mutação revalida
capacidade no momento da gravação e preserva os snapshots dos serviços reservados.

Abordagem:

- **Persistência**: ampliar o esquema operacional da instância com `agendamento` e
  `agendamento_item`, usando UUID v7, instantes UTC, preço/duração congelados e trilha de auditoria
  existente. Reservar a próxima versão do artefato do Cortivo como `0004_agenda`, condicionada à
  confirmação e publicação pelo Core depois da migração C02 v3.
- **API**: estender o monólito Hono com o módulo `agenda`, rotas REST para consultar agenda e
  disponibilidade e para criar, remarcar, cancelar, registrar chegada e falta. Usar sessão,
  autorização, envelope de erro, correlação, validação, transações e tabela de idempotência já
  estabelecidos nas fatias anteriores. Não altera `/internal/v1` do SparkCore.
- **Web**: adicionar a agenda diária, visualização em grade e lista acessível, e fluxos de nova
  reserva, detalhe, remarcação e cancelamento. Respeitar a casca e o design system 0.5.0 existentes.
- **Prova**: testar regras puras de intervalos e datas, concorrência/idempotência em MySQL 8.4 real,
  isolamento de instâncias A/B, contratos da API e jornadas Playwright + axe.

Decisões e pesquisa em [research.md](./research.md).

## Technical Context

**Language/Version**: TypeScript 5.8 (`strict`, `noUncheckedIndexedAccess`) em Node.js 22 LTS ESM;
React 19 no navegador.

**Primary Dependencies**: API — Hono 4, `@hono/node-server` 2, Kysely 0.29, mysql2 3, uuid 11.
Web — React/React DOM 19, React Router 7, TanStack Query 5, design system 0.5.0 vendorizado,
Tailwind 4 e Vite 7. Testes — Vitest 5, Playwright 1 e axe. Reutilizar dependências declaradas,
sem biblioteca nova nesta fatia.

**Storage**: MySQL 8.4 exclusivo por instância. Esquema C02 v3 como base; migração de agenda
reservada como v4 (`0004_agenda`), a confirmar/publicar pelo Core. Instantes UTC; datas/horários
operacionais no fuso IANA da unidade; dinheiro em centavos; intervalo semiaberto `[início, fim)`.

**Testing**: `npm run typecheck`, `npm run lint`, `npm run test:unit`,
`npm run test:integration` contra MySQL 8.4 real, `npm run test:contract`,
`npm run test:e2e` com Playwright/axe e `npm run build`. Suítes e infraestrutura estão declaradas;
os diretórios-fonte `api/src` e `web/src` não existem neste checkout.

**Target Platform**: API Linux com Node 22, um processo por instância; navegadores evergreen de
320 px a desktop, zoom de 200%.

**Project Type**: aplicação web em monólito modular `api/` + `web/`, SPA e API na mesma origem fora
do ambiente de desenvolvimento.

**Performance Goals**: Com ambiente e massa declarados (12 profissionais, 10 mil clientes, 100 mil
reservas históricas, até 150 reservas por dia e 10 sessões concorrentes), medir p95 do backend da
agenda ≤ 500 ms e de mutações operacionais críticas ≤ 800 ms, conforme hipótese `NFR-COR-003`.
Excluir inicialização fria e relatar separadamente.

**Constraints**:

- C01 e C02 são pré-requisitos: sessão/projeção e autorização do Core, além de cadastros, serviços,
  horários, expediente, bloqueios e parâmetros da unidade. Não presumir que documentação equivale
  a implementação; confirmar as fatias entregues antes de executar C03.
- Instância, ator, papel e perfil vêm do contexto validado no servidor; identificadores informados
  pelo cliente nunca são autoridade. Leituras e escritas limitam-se ao banco da instância.
- Reserva, remarcação e cancelamento aceitam `Idempotency-Key`; proteção de capacidade e replay são
  provados com requisições concorrentes independentes em MySQL real.
- Mudanças de reserva e eventos de auditoria são atômicos; operação recusada não altera a reserva.
- Serviço inativo não pode ser selecionado; mudança no catálogo não altera snapshots de reservas
  existentes. Clientes inativos não podem receber novas reservas.
- Não incluir fila de espera, confirmação de encaixe, início/conclusão de atendimento, comanda,
  caixa, mensagens ou relatórios nesta fatia. A consulta de janela compatível requerida por
  `AC-COR-005` não cria uma entrada de fila nem reserva um encaixe.
- Não introduzir dependência ou alteração de contrato do SparkCore; usar dados sintéticos até a
  decisão D-COR-07 ser fechada.

**Scale/Scope**: Uma unidade por instância; entidades `agendamento` e `agendamento_item`; rotas
`/agenda`, `/agenda/disponibilidade` e `/agendamentos`; telas de agenda, nova reserva e detalhe.
Cobertura `COR-005`, `COR-006`, `AC-COR-005`, `AC-COR-007`, `NFR-COR-001`, `NFR-COR-002`,
`NFR-COR-003` e `NFR-COR-007`.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Constituição do Cortivo **1.0.0**. Resultado pré-pesquisa: **PASS**, sem desvio de princípio e sem
decisão funcional pendente. Resultado pós-design: **PASS**, condicionado às dependências de
implementação e publicação registradas abaixo; nenhuma viola a constituição.

**Pré-condições observadas**: este checkout não contém `api/src` nem `web/src`; as fatias C01/C02
precisam estar implementadas e validadas antes da execução de C03. C02 reserva o esquema v3; o Core
deve confirmar e publicar o artefato C03 v4 (`0004_agenda`) antes da integração da migração. Não
contornar essas dependências criando autorização, cadastros ou provisionamento paralelo no Cortivo.

| Princípio | Como o plano cumpre | Evidência / teste |
| --- | --- | --- |
| **I Isolamento por instância** | Todas as consultas e mutações usam o banco da instância validada em C01; IDs de A não consultam nem alteram B; nenhum contexto do cliente seleciona instância | Integração A/B em MySQL 8.4, incluindo agenda, detalhe, remarcação e mutações; recurso externo retorna a resposta genérica de inexistência |
| **II Identidade e autorização no servidor** | Reutiliza a projeção C01 a cada requisição e a matriz de perfil; administrador/recepção operam reservas; barbeiro só consulta a própria agenda, conforme a matriz de interface | Testes de papel/perfil, membro revogado, acesso direto às rotas e escopo do profissional |
| **III Contratos versionados com Core** | Nenhuma chamada ou alteração de `/internal/v1`; IDs do Core permanecem opacos; migração do produto é publicada pelo Core e espelhada/validada localmente | Contrato local OpenAPI e teste de deriva do artefato; dependência v4 explicitada |
| **IV Idempotência e concorrência** | Mutação de reserva aceita idempotência; conflitos são revalidados e serializados em transação; mudanças de estado verificam pré-condições; snapshots não são sobrescritos por alterações no catálogo | MySQL 8.4 real com duas requisições concorrentes para profissional/cliente, repetição idempotente, chave reutilizada com payload diferente e falhas transacionais |
| **V Verificação com MySQL real** | Typecheck, lint, unidade, integração real, contrato, E2E + axe; migração testada do zero e a partir da versão anterior suportada | Cenários de fronteira para horários e estados, `AC-COR-005/007`, roteiro e evidência por requisito |
| **VI Rastreabilidade, auditoria e privacidade** | IDs C03 e AC nos artefatos/testes; mutações e auditoria na mesma transação; snapshots e logs minimizam dados pessoais; apenas dados sintéticos | Teste de atomia, privilégio append-only, varredura de logs e captura |
| **VII Monólito e disciplina de escopo** | Mantém API + SPA no monorepo; sem serviço separado; fila/encaixe confirmado e atendimento permanecem em C04 | Revisão do escopo de rotas e telas contra `COR-005/006` e dependências do plano SDD |
| **VIII Interface pelo DS e padrão canônico** | Design system 0.5.0, casca e breadcrumbs reutilizados; agenda tem alternativa em lista utilizável por teclado e sem depender de cor, hover ou arraste | Playwright/axe em 320/360/768/1280 px e zoom 200%; fluxos de lista e grade |
| **IX Linha de base de segurança** | Sessão, origem, JSON, corpo, cabeçalhos, correlação e erro seguro herdados de C01; autorização em cada objeto e dados mínimos em respostas | Teste por SEC-BASE aplicável, duas instâncias A/B, acesso negado e varredura de erros/logs |

### Portões ECO-016

| Portão | Situação no plano |
| --- | --- |
| G1 Ready | Atendido por [api-cortivo-c03.openapi.yaml](./contracts/api-cortivo-c03.openapi.yaml), [interface.md](./contracts/interface.md) e [data-model.md](./data-model.md): estados, permissões, conflitos, idempotência e limites da fatia definidos |
| G2 Isolamento | Integração A/B para leitura, escrita e IDs cruzados em agenda e reservas |
| G3 Segurança | Sessão e origem herdadas, autorização por objeto, minimização, erros seguros e baseline aplicável testados |
| G4 Interface | E2E de agenda em grade/lista, teclado, viewport e axe |
| G5 Contrato Core | Sem alteração em `/internal/v1`; confirmar e espelhar a migração v4 antes da integração |
| G6 Design System | Mantida a versão fixada 0.5.0; diferenças estritamente necessárias para a grade são registradas em `docs/design-system-updates.md` |

## Project Structure

### Documentation (this feature)

```text
specs/003-agenda-reservas/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── api-cortivo-c03.openapi.yaml
│   └── interface.md
└── tasks.md                 # próxima fase; /speckit-plan não cria
```

### Source Code (repository root)

```text
api/
├── src/
│   ├── modules/
│   │   ├── agenda/           # rotas, serviços, consultas e validações de reserva
│   │   ├── disponibilidade/  # reutiliza regras de expediente/bloqueio de C02
│   │   └── comum/            # sessão, autorização, erros, idempotência e transações anteriores
│   ├── db/                   # conexão e migrações espelhadas do artefato publicado pelo Core
│   └── app.ts
└── tests/
    ├── unit/
    ├── integration/          # MySQL 8.4 real; instâncias sintéticas A/B
    └── contract/

web/
├── src/
│   ├── app/                  # rotas e casca existentes de C01
│   ├── modules/
│   │   └── agenda/           # grade/lista, nova reserva, detalhe e ações
│   └── shared/               # cliente HTTP e design system existentes
└── tests/
    ├── unit/
    └── e2e/
```

**Structure Decision**: monólito modular existente `api/` + `web/`; a feature acrescenta o módulo
`agenda` na API e UI, reutilizando autenticação, autorização, banco, disponibilidade e componentes
de C01/C02. O artefato de migração executável continua propriedade do Core; o repositório Cortivo
mantém apenas o espelho verificado. Os diretórios-fonte não existem neste checkout e devem vir das
fases prévias, não ser recriados como atalho.

## Complexity Tracking

Sem violações da constituição que exijam justificativa.
