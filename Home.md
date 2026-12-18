Esta Wiki apresenta o **Portal e Sistema de Gestão de Demandas da ITES** (Incubadora Tecnológica de Economia Solidária do IFRJ Campus Niterói). Ela explica o que o sistema faz, como foi construído e onde está cada parte no repositório.

> **Resumo:** é um MVP funcional que junta o portal institucional público e a gestão das demandas enviadas à incubadora. Ele sobe inteiro com um comando (`docker compose up`) e é testado automaticamente a cada envio de código. Tem 11 histórias de usuário, arquitetura em camadas MVCS, 25 casos de teste de sistema com Playwright, 12 dívidas técnicas registradas, banco PostgreSQL e uma solução complementar em MongoDB.

**Páginas desta Wiki:** [Testes](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/wiki/Testes)

---

## 1. Equipe

| Integrante | GitHub |
|---|---|
| Gabriel Sklenica Froes Hainfellner | [gbfroes](https://github.com/gbfroes) |
| João Gabriel Souza Cardoso | [joaogcardoso](https://github.com/joaogcardoso) |
| Kauã Fiuza Clemente | [kauafiuza](https://github.com/kauafiuza) |
| Victor Hugo Lima Monteiro | [vhlima1008](https://github.com/vhlima1008) |

## 2. O problema e a solução

A ITES recebe pedidos de apoio de grupos e organizações de economia solidária, e mantém um site institucional. Sem um sistema, os pedidos chegam por canais soltos e não há registro de quem decidiu o quê.

O sistema resolve isso com **três perfis**:

| Perfil | O que faz | Onde |
|---|---|---|
| **Visitante** | Conhece a ITES pelo portal público, sem login | `/` |
| **Solicitante** | Registra uma demanda, recebe um código `ITES-…` e acompanha a situação | `/cadastro`, `/entrar`, `/demandas` |
| **Equipe ITES** | Analisa a fila, aceita ou recusa com justificativa, edita e publica páginas, administra permissões | `/administracao/demandas`, `/administracao/editor`, `/administracao/permissoes` |

**Ciclo de vida da demanda:** Pendente → Aceita para atendimento → Em atendimento → Concluída. Uma demanda também pode ser Recusada ou Cancelada. Toda mudança exige justificativa, e a conclusão exige nota. Cada decisão fica gravada num histórico que não pode ser alterado.

## 3. Requisitos

Os requisitos partiram do [documento de proposta da ITES](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/requirements/proposta-portal-e-sistema-de-gestao-ites.pdf) e viraram **11 histórias de usuário**, cada uma com critérios de aceitação ([user-stories.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/requirements/user-stories.md)).

| Área | Histórias |
|---|---|
| Portal | HU01 Consultar o portal · HU09 Editar, pré-visualizar e publicar páginas |
| Conta e acesso | HU02 Autenticar-se · HU03 Manter perfil e organização · HU08 Administrar papéis e permissões |
| Demandas | HU04 Registrar · HU05 Acompanhar · HU06 Localizar e classificar · HU07 Decidir e atualizar |
| Indicadores | HU10 Indicadores e relatórios · HU11 Respostas de formulários |

O mesmo arquivo traz as regras de negócio, os requisitos não funcionais, 3 casos de uso (UC01 a UC03) e a matriz de rastreabilidade. A especificação completa está em [specification.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/requirements/specification.md).

## 4. Arquitetura

O sistema segue uma **arquitetura em camadas MVCS (Model, View, Controller e Service)**. O frontend e o servidor são aplicações separadas, que conversam por uma API REST.

| Camada | Papel | No projeto |
|---|---|---|
| **View** | Telas que o usuário vê | React + TypeScript + Vite, em [`web/`](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/web) |
| **Controller** | Recebe o pedido HTTP e confere autenticação | 21 controllers em `server/…/controllers` |
| **Service** | Regras de negócio | 21 services em `server/…/services` |
| **Repository** | Acesso ao banco | 17 repositories em `server/…/repositories` |
| **Model** | Entidades e dados | `server/…/models` + PostgreSQL 16 |

**Exemplo:** quando a equipe aceita uma demanda, a tela chama o `DemandController`. Ele confere quem está logado e passa o pedido ao `DemandService`, que valida a regra (justificativa obrigatória, transição permitida). Por fim, a decisão é gravada no banco, junto com o histórico.

**Por que MVCS:** no MVC puro, a regra de negócio fica no Controller. Separar a camada Service deixa o código mais organizado e mais fácil de testar.

**Tecnologias**

| Parte | Tecnologia |
|---|---|
| Frontend | React, TypeScript, Vite, servido por nginx |
| Backend | Java, Spring Boot, autenticação JWT com segundo fator (TOTP) |
| Banco | PostgreSQL 16; estrutura criada por **27 migrações Flyway** |
| Infraestrutura | Docker e Docker Compose |
| CI | GitHub Actions |
| Testes de sistema | Playwright |

As **migrações Flyway** ficam em [`server/src/main/resources/db/migration/`](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/server/src/main/resources/db/migration). Cada mudança no banco é um script numerado (V1, V2…), aplicado automaticamente quando o servidor sobe. Assim, o banco fica igual em qualquer máquina e no CI.

**Decisões de arquitetura registradas** ([target.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/architecture/target.md)):

| ADR | Decisão |
|---|---|
| ADR-001 | React, Spring Boot, PostgreSQL e Flyway formam a base técnica |
| ADR-002 | Portal, solicitantes e administração compartilham identidade, autorização e banco |
| ADR-003 | A condição de representação é registrada por demanda |
| ADR-004 | Mudanças de situação devem ser consistentes e rastreáveis |
| ADR-005 | O editor visual altera páginas por componentes validados |
| ADR-006 | Dados de demonstração ficam separados da produção |

**Estrutura do repositório**

```
web/        Frontend React (portal, área do solicitante, administração e editor)
server/     API Spring Boot (controllers, services, repositories, models, migrações)
database/   Scripts SQL do modelo relacional e solução NoSQL (MongoDB)
e2e/        Testes de sistema com Playwright
docs/       Requisitos, arquitetura, banco, testes, dívidas técnicas e implantação
.github/    Pipeline de integração contínua
```

## 5. Como executar

Pré-requisitos: Docker e Docker Compose.

```sh
cp .env.example .env        # preencha a senha do banco, os dois segredos e o administrador inicial
docker compose up --build -d
```

- O portal abre em `http://localhost:3000`, e a API responde em `/api/`.
- O primeiro administrador é criado automaticamente com o e-mail e a senha do `.env`.
- O passo a passo completo está no [README](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/README.md).

**O que o MVP já faz:**
- login, contas, organizações, papéis e permissões;
- registro, decisão e acompanhamento de demandas com histórico;
- páginas com rascunho, pré-visualização, publicação e retirada;
- painel de indicadores, exportação em CSV e impressão em PDF.

## 6. Banco de dados

### 6.1 Modelo relacional (PostgreSQL)

O modelo tem **12 tabelas**. O centro é `demands`, ligada ao solicitante (`users`), à organização (`organizations`) e ao histórico de decisões (`demand_events`). Papéis e permissões são relações N:N, por meio de `user_roles` e `role_permissions`. Páginas têm versões e eventos de publicação.

![Modelo lógico](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/database/logical-model.png?raw=true)

| Script ([`database/coursework/`](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/database/coursework)) | Conteúdo |
|---|---|
| `01_schema.sql` | Criação das tabelas, com chaves primárias e estrangeiras, CHECK e UNIQUE |
| `02_seed.sql` | Carga com pelo menos 20 registros por tabela |
| `03_queries.sql` | 11 consultas: 5 simples, 3 com JOIN, 3 subconsultas (EXISTS, comparação, IN) |
| `04_routines.sql` | 3 functions, 3 triggers e 5 procedures |
| `05_security.sql` | Perfis de acesso: aplicação e relatórios |
| `06_validation.sql` e `07_security_tests.sql` | Testes das regras e da segurança |
| `run_all.sql` | Executa tudo em ordem |

**Regras garantidas pelo próprio banco:**
- triggers bloqueiam transições de situação inválidas;
- triggers impedem alterar ou apagar o histórico de decisões;
- procedures fazem cada operação completa numa transação.

**Documentação:** dicionário de dados e explicação de cada consulta e rotina em [technical.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/database/technical.md). As evidências de execução no PostgreSQL 16 estão em [`docs/database/evidence/`](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/docs/database/evidence).

### 6.2 Solução NoSQL (MongoDB)

Como complemento, o módulo de demandas também foi modelado no **MongoDB**, um banco orientado a documentos. As 4 tabelas `demands`, `users`, `organizations` e `demand_events` viram **um único documento por demanda**, com o solicitante e a organização embutidos e o histórico numa lista. Assim, a demanda completa é lida numa só operação, sem JOIN.

| Script ([`database/nosql/`](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/database/nosql)) | Conteúdo |
|---|---|
| `01_modelagem.js` | Coleção, validador `$jsonSchema` e 5 índices |
| `02_seed.js` | 30 documentos gerados a partir dos dados do PostgreSQL |
| `03_crud.js` | Inserção, consulta, atualização e exclusão, com verificação automática |
| `04_consultas.js` | 7 agregações que refazem as consultas do relacional sem JOIN |

O PostgreSQL continua sendo a fonte oficial dos dados, e o MongoDB funciona como uma visão de leitura. Detalhes e limites estão em [nosql.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/database/nosql.md).

## 7. Qualidade e testes

**Integração contínua:** a cada envio de código, o GitHub Actions roda 5 jobs:
- **frontend:** tipos, lint, testes e build;
- **backend:** testes de integração com banco real;
- **imagens Docker;**
- **implantação de teste com Docker Compose;**
- **testes de sistema (E2E).**

Detalhes em [ci.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/ci.md).

**Testes de sistema com Playwright:**
- cobrem **5 funcionalidades**: login, registrar demanda, acompanhar, analisar e decidir, e portal público;
- são **25 casos de teste**, especificados com classes de equivalência e valor-limite;
- o Playwright abre um navegador real, faz o que o usuário faria e confere o resultado na tela.

Na execução final, **23 casos passaram**. Os 2 que falharam revelaram **falhas reais do sistema**:
- **F01:** o papel Gestor de demandas foi criado sem permissões, e quem tem esse papel recebe "acesso negado" (403);
- **F02:** a fila de demandas com o filtro "Todas" dá erro no servidor (500).

Cada falha virou uma issue para correção.

Tudo sobre os testes está na página **[Testes](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/wiki/Testes)** desta Wiki: casos, suítes, procedimentos, matriz de rastreabilidade, relatório e evidências.

## 8. Dívidas técnicas

Mapeamos **12 dívidas técnicas**. Cada uma está classificada por tipo e pela intencionalidade (se foi uma escolha consciente ou não). Delas, 11 estão pendentes e 1 foi tratada parcialmente. O registro completo está em [technical-debt.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/technical-debt.md), e cada dívida tem uma issue e um cartão no Kanban, conforme [dt-tasks.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/dt-tasks.md).

| ID | Dívida | Tipo | Situação |
|---|---|---|---|
| DT-01 | Papel Gestor de demandas sem permissões (F01) | Requisitos, autorização e código | Pendente |
| DT-02 | Fila sem filtro retorna erro 500 (F02) | Código e testes | Pendente |
| DT-03 | Mensagem genérica em validações de formulário | Requisitos, usabilidade e código | Pendente |
| DT-04 | Modelo acadêmico do banco não reconciliado com o schema da aplicação | Banco de dados e modelagem | Pendente |
| DT-05 | Mesma credencial de banco para migração e operação | Banco de dados e arquitetura | Pendente |
| DT-06 | Editor ainda não gerencia todas as páginas | Arquitetura e requisitos | Pendente |
| DT-07 | Sem implantação real com domínio, TLS e backups | Implantação e operação | Pendente |
| DT-08 | Proteção da branch principal ainda não configurada | Processo e CI | Pendente |
| DT-09 | Faltam testes E2E de painel, respostas e PDF | Testes | Pendente |
| DT-10 | Parte do conteúdo do portal ainda é estática | Requisitos, arquitetura e código | Pendente |
| DT-11 | Ausência de testes E2E dos fluxos principais | Testes e documentação | Tratada parcialmente |
| DT-12 | PDF depende da impressão do navegador | Código | Pendente |

## 9. Processo de trabalho

- **Git e GitHub:** 78 commits dos 4 integrantes, com pull requests para integrar o trabalho.
- **Kanban:** tarefas, falhas e dívidas técnicas acompanhadas na aba **Projects**.
- **Documentação versionada:** toda a documentação fica em `docs/`, junto com o código.

## 10. Mapa da documentação

| Assunto | Onde |
|---|---|
| Índice geral | [docs/INDEX.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/INDEX.md) |
| Requisitos e histórias | [docs/requirements/](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/docs/requirements) |
| Arquitetura | [docs/architecture/](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/docs/architecture) |
| Banco de dados | [docs/database/](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/docs/database) |
| Testes | [docs/testes/](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/docs/testes) e Wiki [Testes](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/wiki/Testes) |
| Dívidas técnicas | [docs/technical-debt.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/technical-debt.md) |
| Segurança | [docs/security/](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/tree/main/docs/security) |
| Integração contínua | [docs/ci.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/ci.md) |
| Implantação | [docs/deployment.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/deployment.md) |
| Estado da implementação | [docs/IMPLEMENTATION_STATUS.md](https://github.com/kauafiuza/Website-e-Sistema-de-gestao-da-ITES/blob/main/docs/IMPLEMENTATION_STATUS.md) |
