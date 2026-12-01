# Quickstart de validação — 003 Agenda e reservas do Cortivo (C03)

Guia de prova da fatia C03; torna-se executável após implementação e publicação do esquema. Usar
somente dados sintéticos. Contratos e regras estão em [api-cortivo-c03.openapi.yaml](./contracts/api-cortivo-c03.openapi.yaml),
[interface.md](./contracts/interface.md) e [data-model.md](./data-model.md).

## Pré-requisitos

- Node.js 22 LTS, npm 10+ e Docker.
- C01 e C02 implementadas e validadas no checkout; identidade, sessão, autorização, cliente,
  catálogo, profissional, expediente, bloqueios e parâmetros da unidade disponíveis.
- MySQL 8.4 de desenvolvimento acessível em `127.0.0.1:3307`.
- Instâncias Cortivo A e B sintéticas, cada qual com banco operacional e projeção de acesso
  isolados; usuário administrador e recepção em A e usuário barbeiro associado a profissional.
- Artefato C03 v4 confirmado/publicado pelo Core e espelhado na fixture antes de aplicar a migração.
- D-COR-07 permanece aberta: não usar dados reais.

## Iniciar e executar gates

Na raiz do repositório, com as dependências já instaladas conforme o quickstart de C01:

```powershell
npm run dev
```

Confirmar a API em `http://127.0.0.1:3003/api/saude` e abrir a SPA em
`http://127.0.0.1:5177`. Executar os gates:

```powershell
npm run typecheck
npm run lint
npm run test:unit
npm run test:integration
npm run test:contract
npm run test:e2e
npm run build
```

Esperado: tudo passa; integração usa MySQL 8.4 real e bancos descartáveis A/B, E2E usa Playwright
e axe. Não substituir teste de concorrência/persistência por mock de banco.

## Jornadas de validação

1. Em A, configure massa sintética com unidade aberta, profissional elegível e expediente, sem
   bloqueios, cliente ativo e serviços de 30 e 35 minutos. Confirme passo e tolerância padrão de
   15 minutos.
2. Crie uma reserva das 09h às 09h30 e outra às 10h para o mesmo profissional. Tente reservar
   09h15–09h45: a ação deve ser recusada, as reservas existentes permanecer e o conflito ser
   explicado.
3. Consulte janela das 09h30 às 10h para serviço de 30 e 35 minutos. A primeira duração cabe; a
   segunda não. A consulta não cria reserva nem fila.
4. Tente reservar exatamente após o fim de uma reserva: intervalos adjacentes são aceitos; qualquer
   sobreposição de profissional ou cliente é recusada.
5. Remarque uma reserva para outra janela sem alterar serviço depois de editar o preço e duração do
   catálogo. A reserva mantém os snapshots originais. Tente remarcar para período bloqueado ou
   ocupado: recebe conflito e a reserva anterior continua válida.
6. Remarque substituindo serviço: a UI deve apresentar preço/duração anteriores e novos antes da
   confirmação. Após confirmação, novos snapshots ficam na reserva.
7. Cancele com motivo e consulte novamente a agenda; o intervalo fica disponível e o motivo consta
   do histórico seguro. Tentativa de cancelar sem motivo é recusada sem alteração.
8. Em reserva sem chegada, tente registrar falta antes do início + tolerância e depois exatamente
   no limite e após ele. Antes do limite é recusado; no limite ou depois é permitido. Confirme que
   uma reserva com chegada ou atendimento não pode ser marcada como falta.
9. Execute duas requisições independentes concorrendo pela última janela do mesmo profissional,
   e repita a requisição vencedora com a mesma chave. Só uma reserva existe; replay retorna o
   resultado original. Mesma chave com payload diferente retorna `409`.
10. Com sessão de A, tente ler ou alterar reserva usando IDs de B; não há leitura nem efeito e a
    resposta não revela existência em B. Barbeiro só consulta a própria agenda; tentativa de
    alterar a reserva é recusada.
11. Percorra agenda em grade e lista por teclado, 320/360/768/1280 px e zoom 200%; confirme foco,
    mensagens, estados acessíveis e ausência de rolagem horizontal na página.

## Evidência

Registrar resultado por `FR-*`, histórias, `COR-005/006`, `AC-COR-005/007`,
`NFR-COR-001/002/003/007`, D-COR-04, versão do artefato e versão MySQL em `evidence.md` da fatia.
Usar somente IDs e massa sintéticos; não salvar tokens, contatos completos ou capturas com dados
pessoais.
