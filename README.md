<div align="center">

# 🏥 Sistema de Pré-Agendamento de Exames

**Plataforma web full-stack para solicitação, triagem, gestão de disponibilidade e confirmação de exames do Hospital Santa Cruz de Canoinhas (SC).**

*Projeto de Extensão — Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas (ADS) • IFSC Câmpus Canoinhas*

[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Flyway](https://img.shields.io/badge/Flyway-Migrations-CC0200?style=for-the-badge&logo=flyway&logoColor=white)](https://flywaydb.org/)
[![JWT](https://img.shields.io/badge/Auth-JWT%20(JJWT%200.12.5)-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)

[Visão Geral](#-visão-geral) •
[Funcionalidades](#-funcionalidades-por-perfil) •
[Arquitetura](#-arquitetura-da-solução) •
[Estrutura de Pastas](#-estrutura-de-pastas) •
[Banco de Dados](#-modelagem-do-banco-de-dados) •
[API REST](#-referência-completa-da-api-rest) •
[Como Executar](#-como-executar-localmente) •
[Equipe](#-equipe)

</div>

---

## 📑 Sumário

1. [Visão Geral](#-visão-geral)
2. [Funcionalidades por Perfil](#-funcionalidades-por-perfil)
3. [Arquitetura da Solução](#-arquitetura-da-solução)
   - [Arquitetura Geral do Sistema](#arquitetura-geral-do-sistema)
   - [Fluxo de Autenticação e Autorização (JWT + RBAC)](#fluxo-de-autenticação-e-autorização-jwt--rbac)
   - [Ciclo de Vida do Agendamento](#ciclo-de-vida-do-agendamento)
   - [Fluxo de Disponibilidade e Controle de Concorrência](#fluxo-de-disponibilidade-e-controle-de-concorrência)
4. [Stack Tecnológica](#-stack-tecnológica)
5. [Estrutura de Pastas](#-estrutura-de-pastas)
6. [Modelagem do Banco de Dados](#-modelagem-do-banco-de-dados)
   - [Diagrama Entidade-Relacionamento (DER)](#diagrama-entidade-relacionamento-der)
   - [Decisões Arquiteturais de Dados](#decisões-arquiteturais-de-dados)
   - [Histórico de Migrations (Flyway)](#histórico-de-migrations-flyway)
7. [Referência Completa da API REST](#-referência-completa-da-api-rest)
8. [Arquitetura do Front-end](#-arquitetura-do-front-end)
9. [Regras de Negócio](#-regras-de-negócio)
10. [Como Executar Localmente](#-como-executar-localmente)
11. [Usuários de Desenvolvimento e Segurança](#-usuários-de-desenvolvimento-e-segurança)
12. [Testes e Qualidade de Código](#-testes-e-qualidade-de-código)
13. [Documentação Complementar](#-documentação-complementar)
14. [Equipe](#-equipe)

---

## 🎯 Visão Geral

O **Sistema de Pré-Agendamento de Exames** moderniza o fluxo de marcação de exames do **Hospital Santa Cruz de Canoinhas (SC)**, substituindo agendamentos manuais por um portal digital integrado que atende simultaneamente **pacientes**, **recepcionistas** e **administradores**.

### Como o fluxo funciona na prática

1. **Solicitação pelo Paciente:** após criar sua conta (com preenchimento automático de endereço via **ViaCEP**), o paciente titular pode cadastrar dependentes e enviar um pré-agendamento informando o exame e opções de data/horário livres diretamente na grade real do hospital.
2. **Triagem pela Recepção:** a equipe de recepção analisa as solicitações pendentes, escolhe uma das opções informadas, define o consultório e **confirma** o agendamento — bloqueando automaticamente aquele horário na grade para outros pacientes. Também pode **recusar**, **remarcar**, **cancelar**, **concluir** ou agendar diretamente no balcão.
3. **Gestão da Agenda e Administração:** recepcionistas e administradores controlam o horário padrão de funcionamento e exceções por data (feriados, meio expediente), enquanto administradores gerenciam o catálogo de exames, usuários, cargos, redefinição de senhas e status de contas.

---

## ✨ Funcionalidades por Perfil

O controle de acesso é baseado em cargos (**RBAC**) aplicados tanto no Spring Security quanto no roteamento dinâmico do front-end:

| Perfil | Escopo de Acesso | Principais Funcionalidades |
|---|---|---|
| **Visitante (Público)** | Portal público | • Visualização da página inicial com informações oficiais do hospital (endereço, telefone e horário)<br>• Cadastro de conta de paciente titular (com consulta automática de CEP via **ViaCEP**)<br>• Login com emissão de token JWT (validade de 24h) |
| **Paciente (`PACIENTE`)** | Portal do Paciente | • Painel resumo com próximos agendamentos e atalhos rápidos<br>• Assistente em 4 etapas para solicitar novo pré-agendamento (Paciente → Exame → Data/Horário → Confirmação)<br>• Consulta da grade real de dias e horários disponíveis<br>• Acompanhamento de solicitações, cancelamento e reagendamento de pedidos recusados<br>• Edição de dados pessoais, endereço e alteração de senha<br>• Gerenciamento completo de dependentes (`FILHO`, `CONJUGE`, `PAI_MAE`, `OUTRO`) com remoção lógica |
| **Recepcionista (`RECEPCIONISTA`)** | Painel da Recepção | • Dashboard operacional com indicadores de solicitações e exames do dia<br>• Fila de agendamentos com filtro por status (`PENDENTE`, `CONFIRMADO`, `RECUSADO`, `CONCLUIDO`, `CANCELADO`)<br>• Confirmar (escolhendo opção + consultório), recusar (com justificativa), remarcar, cancelar e concluir exames<br>• Criação direta de agendamento já confirmado para qualquer paciente<br>• Cadastro e listagem de pacientes com histórico de última consulta e próximo exame<br>• Gestão de disponibilidade da agenda (padrão de funcionamento, fechamento de dias e horários especiais)<br>• Cadastro de novos exames no catálogo |
| **Administrador (`ADMIN`)** | Recepção + Painel Admin | • Todas as funcionalidades da **Recepção**<br>• Gestão completa de usuários: listagem, edição de dados, promoção/alteração de cargo, ativação/inativação de contas, redefinição de senhas e garantia de paciente titular<br>• Cadastro de novos recepcionistas<br>• CRUD completo do catálogo de exames (criar, editar, ativar/inativar e excluir exames sem histórico) |

---

## 🏗️ Arquitetura da Solução

O projeto adota um **monorepo** organizado em `backend/` e `frontend/`, com separação estrita de responsabilidades:

- **Back-end:** API REST stateless em camadas (*Controller → Service → Repository → Entity*) com DTOs imutáveis (`record`), tratamento global de exceções, validações via Jakarta Validation, segurança stateless via JWT e versionamento de schema via Flyway.
- **Front-end:** Single Page Application (SPA) em React 19 + Vite 8 com camada dedicada de serviços HTTP (`http.js`, `api.js`, `session.js`, `viacep.js`), custom hooks por domínio e controle de páginas sensível ao cargo do usuário logado.

### Arquitetura Geral do Sistema

```mermaid
flowchart TB
    subgraph Client["Navegador Web"]
        UI["SPA React 19 + Vite 8"]
        Session["Gerenciador de Sessão (localStorage + JWT)"]
        HTTP["Cliente HTTP (fetch + timeout + auth:expired)"]
        UI --> Session
        UI --> HTTP
    end

    ViaCEP["API Externa: ViaCEP (viacep.com.br)"]
    UI -.->|"Consulta CEP (GET JSON)"| ViaCEP

    subgraph Backend["Back-end — Spring Boot 4.1.1 (Java 21)"]
        CORS["CORS + SecurityFilterChain (Stateless)"]
        JWTFilter["SecurityFilter (Validação JWT + ROLE_CARGO)"]
        Controllers["REST Controllers (12 controllers)"]
        Services["Camada de Serviços + RegrasAgenda"]
        ExHandler["GlobalExceptionHandler (ErrorResponse JSON)"]
        Repos["Spring Data JPA Repositories (9 repositórios)"]
        Seeders["DevDataSeeder & DevAdminSeeder (Profile: dev)"]

        CORS --> JWTFilter --> Controllers --> Services --> Repos
        Controllers -.-> ExHandler
        Services -.-> ExHandler
    end

    subgraph Database["Persistência — Docker Compose"]
        PG[("PostgreSQL 16 (agendamento_db)")]
        Flyway["Flyway Migrations (V1 a V8)"]
        Flyway --> PG
    end

    HTTP -->|"HTTPS/HTTP REST + Bearer Token"| CORS
    Repos -->|"JPA / Hibernate (ddl-auto=validate)"| PG
    Seeders -.->|"Inicialização em dev"| PG
```

---

### Fluxo de Autenticação e Autorização (JWT + RBAC)

```mermaid
sequenceDiagram
    autonumber
    actor User as Usuário (Paciente / Recepção / Admin)
    participant Front as Front-end (React)
    participant Auth as AuthController / AuthService
    participant Filter as SecurityFilter + SecurityConfig
    participant API as Controller Protegido
    participant DB as PostgreSQL

    User->>Front: Informa e-mail e senha
    Front->>Auth: POST /api/auth/login
    Auth->>DB: Busca usuário por e-mail
    DB-->>Auth: Usuario (ativo, senhaHash, cargo)
    Auth->>Auth: Valida conta ativa + BCryptPasswordEncoder
    alt Credenciais inválidas ou usuário inativo
        Auth-->>Front: 401 Unauthorized (ErrorResponse JSON)
        Front-->>User: Exibe mensagem de erro
    else Credenciais válidas
        Auth->>Auth: TokenService gera JWT HS256 (exp: 24h, claims: sub, publicId, cargo)
        Auth-->>Front: 200 OK { token, tipo: "Bearer", usuarioPublicId, nome, cargo }
        Front->>Front: Salva sessão no localStorage e redireciona conforme cargo
    end

    User->>Front: Acessa recurso protegido (ex.: /api/recepcao/agendamentos)
    Front->>Filter: GET /api/recepcao/agendamentos + Authorization: Bearer <token>
    Filter->>Filter: Valida assinatura/expiração do JWT e verifica usuário ativo
    Filter->>Filter: Monta GrantedAuthority ("ROLE_" + cargo) e valida RBAC
    alt Token expirado / inválido
        Filter-->>Front: 401 Unauthorized
        Front->>Front: Limpa sessão e dispara evento "auth:expired" → tela de Login
    else Cargo sem permissão
        Filter-->>Front: 403 Forbidden
    else Autorizado
        Filter->>API: Encaminha requisição com Authentication
        API-->>Front: 200 OK (JSON)
    end
```

---

### Ciclo de Vida do Agendamento

```mermaid
stateDiagram-v2
    [*] --> PENDENTE : Paciente solicita pré-agendamento\n(3 opções de horário livres)
    [*] --> CONFIRMADO : Recepção cria agendamento direto\n(horário livre + consultório)

    PENDENTE --> CONFIRMADO : Recepção confirma opção escolhida\n+ informa consultório\n[Bloqueia horário na grade]
    PENDENTE --> RECUSADO : Recepção recusa com justificativa\n[Horários seguem livres]
    PENDENTE --> CANCELADO : Paciente ou Recepção cancela\n(com motivo)

    RECUSADO --> PENDENTE : Paciente reagenda enviando\n3 novas opções de horário

    CONFIRMADO --> CONFIRMADO : Recepção remarca para\nnovo horário livre\n[Libera antigo / bloqueia novo]
    CONFIRMADO --> CONCLUIDO : Recepção marca exame como concluído\n[Mantém histórico e ocupação]
    CONFIRMADO --> CANCELADO : Paciente ou Recepção cancela\n[Libera horário na grade]

    CONCLUIDO --> [*]
    CANCELADO --> [*]
```

---

### Fluxo de Disponibilidade e Controle de Concorrência

```mermaid
flowchart LR
    Req["Operação de Agenda\n(Confirmar / Criar / Remarcar / Alterar Grade)"] --> Lock["SELECT ... FOR UPDATE\nem configuracao_agenda (id = 1)"]
    Lock --> Load["Carrega Padrão (06:30–21:00, 30 min)\n+ Exceção em dias_agenda"]
    Load --> CheckDay{"Dia aberto e\nno futuro?"}
    CheckDay -- "Não" --> Err1["400 Bad Request\n(Dia fechado ou passado)"]
    CheckDay -- "Sim" --> CheckSlot{"Horário pertence\nà grade (America/Sao_Paulo)?"}
    CheckSlot -- "Não" --> Err2["400 Bad Request\n(Fora da janela/slot)"]
    CheckSlot -- "Sim" --> CheckBusy{"Existe agendamento\nCONFIRMADO ou CONCLUIDO\nnesse horário?"}
    CheckBusy -- "Sim" --> Err3["400 Bad Request\n(Horário já reservado)"]
    CheckBusy -- "Não" --> Commit["Persiste operação e\nlibera lock transacional"]
```

> **Proteção contra conflitos:** qualquer alteração no horário padrão ou fechamento de um dia também passa por verificação — o sistema **recusa** a alteração caso ela deixe algum agendamento `CONFIRMADO` futuro fora do novo expediente, listando exemplos para que a recepção remarque ou cancele antes.

---

## 🛠️ Stack Tecnológica

### Back-end (`backend/`)

| Tecnologia | Versão | Finalidade |
|---|---|---|
| **Java** | `21` (LTS) | Linguagem principal (Records, Text Blocks, Pattern Matching) |
| **Spring Boot** | `4.1.1` | Framework base da API REST (`webmvc`, `actuator`, `devtools`) |
| **Spring Security** | Gerenciada pelo Boot | Autenticação stateless via JWT, RBAC e política de CORS |
| **Spring Data JPA / Hibernate** | Gerenciada pelo Boot | Mapeamento objeto-relacional com validação estrita (`ddl-auto=validate`) |
| **Spring Validation** | Gerenciada pelo Boot | Validação declarativa de DTOs (`@Valid`, Jakarta Bean Validation) |
| **JJWT (`io.jsonwebtoken`)** | `0.12.5` | Geração, assinatura HMAC e validação de tokens JWT |
| **Flyway** | Gerenciada pelo Boot | Versionamento e evolução controlada do schema PostgreSQL (`V1`–`V8`) |
| **PostgreSQL Driver** | Gerenciada pelo Boot | Conectividade JDBC com PostgreSQL 16 |
| **Lombok** | Gerenciada pelo Boot | Redução de boilerplate em entidades e classes de domínio |
| **JUnit / Spring Boot Test** | Gerenciada pelo Boot | Testes unitários das regras de negócio e testes de contexto |

### Front-end (`frontend/`)

| Tecnologia | Versão | Finalidade |
|---|---|---|
| **React** | `19.2.8` | Construção da interface reativa baseada em componentes e hooks |
| **Vite** | `8.2.2` | Dev server ultrarrápido com HMR e empacotamento de produção |
| **Phosphor Icons** | `2.1.10` | Biblioteca consistente de ícones vetoriais |
| **ESLint** | `10.9.0` | Análise estática e padronização de código (`react-hooks`, `react-refresh`) |
| **CSS Modular por Página/Componente** | Nativo | Estilização responsiva sem dependências pesadas |
| **ViaCEP API** | REST Pública | Preenchimento automático de logradouro, bairro, cidade e UF por CEP |

### Banco de Dados & Infraestrutura

| Tecnologia | Versão | Finalidade |
|---|---|---|
| **PostgreSQL** | `16` | Banco de dados relacional principal com suporte a UUID (`pgcrypto`) e índices parciais |
| **Docker Compose** | `compose.yaml` | Provisionamento automatizado do banco PostgreSQL com healthcheck |
| **Maven Wrapper** | `./mvnw` | Build reproduzível do back-end sem exigir Maven instalado globalmente |

---

## 📂 Estrutura de Pastas

### Visão Geral do Monorepo

```text
Sistema-de-Agendamento/
├── .gitignore                        # Regras globais de exclusão (SO, IDEs, .env, logs)
├── README.md                         # Documentação completa do projeto (este arquivo)
├── backend/                          # API REST em Java 21 + Spring Boot 4.1.1
│   ├── .env.example                  # Modelo de variáveis de ambiente do back-end
│   ├── AGENDA-DISPONIBILIDADE.md     # Guia detalhado do módulo de disponibilidade da agenda
│   ├── README.md                     # Relatório técnico do back-end
│   ├── compose.yaml                  # PostgreSQL 16 via Docker Compose
│   ├── mvnw / mvnw.cmd               # Maven Wrapper (Linux/macOS e Windows)
│   ├── pom.xml                       # Dependências e configuração do build Maven
│   └── src/                          # Código-fonte Java, migrations Flyway e testes
└── frontend/                         # SPA em React 19 + Vite 8
    ├── .env.example                  # Exemplo de variáveis de ambiente do front-end
    ├── README.md                     # Documentação detalhada do front-end
    ├── eslint.config.js              # Configuração do ESLint 10
    ├── index.html                    # HTML raiz da SPA
    ├── package.json                  # Dependências e scripts npm
    ├── public/                       # Assets estáticos (hospital.jpg)
    ├── src/                          # Componentes, páginas, hooks, serviços e utilitários
    └── vite.config.js                # Configuração do bundler Vite
```

### Mapa Completo do Back-end (`backend/src/`)

```text
backend/src/
├── main/
│   ├── java/com/hospital/agendamento_api/
│   │   ├── AgendamentoApiApplication.java        # Classe principal (@SpringBootApplication)
│   │   ├── config/
│   │   │   └── SecurityConfig.java               # SecurityFilterChain, RBAC, CORS, BCrypt, JSON 401/403
│   │   ├── controller/
│   │   │   ├── AdminExameController.java         # /api/admin/exames (CRUD + ativação)
│   │   │   ├── AdminUsuarioController.java       # /api/admin/usuarios (gestão completa + recepcionistas)
│   │   │   ├── AgendaController.java             # /api/agenda (consulta de dias e grade de horários)
│   │   │   ├── AgendamentoController.java        # /api/agendamentos (fluxo do paciente)
│   │   │   ├── AuthController.java               # /api/auth/login
│   │   │   ├── ExameController.java              # /api/exames (catálogo ativo)
│   │   │   ├── PacienteController.java           # /api/pacientes (meus pacientes e dependentes)
│   │   │   ├── RecepcaoAgendaController.java     # /api/recepcao/agenda (padrão e exceções diárias)
│   │   │   ├── RecepcaoAgendamentoController.java# /api/recepcao/agendamentos (triagem e operação)
│   │   │   ├── RecepcaoExameController.java      # /api/recepcao/exames (cadastro de exame)
│   │   │   ├── RecepcaoPacienteController.java   # /api/recepcao/pacientes (listagem e cadastro)
│   │   │   └── UsuarioController.java            # /api/usuarios (cadastro público, /me e consultas)
│   │   ├── dto/                                  # 33 DTOs tipados (Request/Response Records)
│   │   ├── entity/
│   │   │   ├── Agendamento.java                  # Solicitação/agendamento com 3 opções + data confirmada
│   │   │   ├── Cargo.java                        # Papéis: PACIENTE, RECEPCIONISTA, ADMIN
│   │   │   ├── ConfiguracaoAgenda.java           # Padrão global de expediente (linha única id=1)
│   │   │   ├── DiaAgenda.java                    # Exceções por data (dia fechado ou horário próprio)
│   │   │   ├── Endereco.java                     # Endereço completo do usuário
│   │   │   ├── Exame.java                        # Catálogo de exames laboratoriais/imagem
│   │   │   ├── Medico.java                       # Extensão 1:1 de Usuario (CRM, UF, especialidade)
│   │   │   ├── Paciente.java                     # Titulares e dependentes vinculados a um responsável
│   │   │   └── Usuario.java                      # Conta de autenticação e dados cadastrais
│   │   ├── exception/
│   │   │   ├── BusinessException.java            # Erros de regra de negócio (400)
│   │   │   ├── ErrorResponse.java                # Payload padronizado de erro JSON
│   │   │   ├── GlobalExceptionHandler.java       # @RestControllerAdvice centralizado
│   │   │   ├── ResourceNotFoundException.java    # Recurso não encontrado (404)
│   │   │   └── UnauthorizedException.java        # Falha de autenticação/permissão (401)
│   │   ├── repository/                           # 9 Spring Data JPA Repositories
│   │   ├── runner/
│   │   │   ├── DevAdminSeeder.java               # Cria admin@hospital.com no profile "dev"
│   │   │   ├── DevDataSeeder.java                # Cria recepcao@hospital.com no profile "dev"
│   │   │   └── TestRunner.java                   # Runner auxiliar de ambiente de teste
│   │   ├── security/
│   │   │   ├── SecurityFilter.java               # Filtro OncePerRequestFilter para Bearer JWT
│   │   │   └── TokenService.java                 # Geração e validação JWT (JJWT 0.12.5)
│   │   └── service/
│   │       ├── AgendaService.java                # Gestão de grade, ocupação e locks transacionais
│   │       ├── AgendamentoMapper.java            # Conversão Entity ↔ AgendamentoResponseDTO
│   │       ├── AgendamentoService.java           # Fluxo do paciente (solicitar, reagendar, cancelar)
│   │       ├── AuthService.java                  # Validação de credenciais e emissão de token
│   │       ├── ExameService.java                 # Regras do catálogo de exames
│   │       ├── PacienteService.java              # Regras de titular e dependentes (soft delete)
│   │       ├── RecepcaoAgendamentoService.java   # Fluxo da recepção (confirmar, recusar, remarcar...)
│   │       ├── RecepcaoPacienteService.java      # Listagem enriquecida e cadastro pela recepção
│   │       ├── RegrasAgenda.java                 # Regras puras da grade de horários (testáveis)
│   │       └── UsuarioService.java               # Cadastro, perfil, senha e administração de usuários
│   └── resources/
│       ├── application.properties                # Configuração do datasource, JPA, porta e JWT
│       └── db/migration/                         # Migrations Flyway versionadas (V1 a V8)
│           ├── V1__Criacao_Banco_completo.sql
│           ├── V2__Criacao_Role_Paciente.sql
│           ├── V3__Teste_Popula_exames_iniciais.sql
│           ├── V4__Cria_Role_Recepcionista.sql
│           ├── V5__Adiciona_Consultorio_Agendamento.sql
│           ├── V6__Paciente_Ativo.sql
│           ├── V7__Cria_Role_Admin.sql
│           └── V8__Cria_Agenda_Disponibilidade.sql
└── test/java/com/hospital/agendamento_api/
    ├── AgendamentoApiApplicationTests.java       # Teste de carregamento de contexto Spring
    └── service/
        └── RegrasAgendaTest.java                 # 10 testes unitários das regras de disponibilidade
```

### Mapa Completo do Front-end (`frontend/src/`)

```text
frontend/src/
├── main.jsx                          # Entrypoint React + ErrorBoundary
├── App.jsx / App.css                 # Roteador de páginas por sessão/cargo (RBAC no front)
├── Footer.jsx / Footer.css           # Rodapé institucional do hospital
├── index.css                         # Reset e variáveis globais de estilo
├── components/
│   ├── AdminLayout.jsx / .css        # Layout com sidebar para Recepção e Administração
│   ├── Agenda.css                    # Estilos compartilhados do calendário e grade de horários
│   ├── CalendarioAgenda.jsx          # Calendário interativo com dias abertos, lotados e fechados
│   ├── CampoSenha.jsx / .css         # Input de senha com alternância de visibilidade
│   ├── ErrorBoundary.jsx / .css      # Captura de erros inesperados na árvore React
│   ├── FormularioUsuario.jsx         # Formulário reutilizável de usuário + consulta ViaCEP
│   ├── Header.jsx / .css             # Barra de navegação do portal público e do paciente
│   ├── Hero.jsx / .css               # Seção hero da página inicial
│   ├── Icone.jsx                     # Wrapper padronizado para ícones Phosphor
│   ├── Info.jsx / .css               # Cards informativos da Home (endereço, telefone, horário)
│   └── SeletorHorario.jsx            # Grade visual de horários (LIVRE / OCUPADO / PASSADO)
├── config/
│   ├── agendamento.js                # Feature flag VITE_BACKEND_DATAS_OPCIONAIS
│   └── hospital.js                   # Dados oficiais do Hospital Santa Cruz de Canoinhas
├── hooks/
│   ├── useAdminAgendamentos.js       # Estado e ações da fila de agendamentos da recepção
│   ├── useAdminUsuarios.js           # Estado e ações do gerenciamento de usuários (Admin)
│   ├── useAgenda.js                  # Consulta reativa de dias e horários disponíveis
│   └── useAgendamentos.js            # Agendamentos do paciente logado
├── pages/
│   ├── Home/                         # Landing page institucional
│   ├── Login/                        # Tela de autenticação
│   ├── Cadastro/                     # Criação de conta de paciente titular
│   ├── Painel/                       # Dashboard do paciente logado
│   ├── ConsultarExames/              # Listagem, detalhes, cancelamento e reagendamento
│   ├── Perfil/                       # Dados pessoais, senha e gestão de dependentes
│   ├── NovoExame/                    # Wizard de solicitação em 4 etapas
│   │   ├── NovoExame.jsx / .css
│   │   ├── ProgressoEtapas.jsx
│   │   └── etapas/
│   │       ├── EtapaPaciente.jsx     # Etapa 1: escolha do titular ou dependente
│   │       ├── EtapaExame.jsx        # Etapa 2: seleção do exame ativo
│   │       ├── EtapaDataHorario.jsx  # Etapa 3: seleção de datas e horários livres
│   │       └── EtapaConfirmacao.jsx  # Etapa 4: revisão e envio
│   └── Admin/                        # Área operacional (Recepção + Administração)
│       ├── Admin.css
│       ├── AdminDashboard.jsx        # Visão geral e métricas da recepção
│       ├── AdminAgendamentos.jsx     # Lista filtrável de agendamentos
│       ├── AdminAgendamentoModal.jsx # Modal de confirmação, recusa, remarcação e conclusão
│       ├── AdminAgenda.jsx           # Configuração de horário padrão e exceções por data
│       ├── AdminPacientes.jsx        # Listagem de pacientes (Recepção)
│       ├── AdminPacienteModal.jsx    # Detalhes e agendamento rápido do paciente
│       ├── AdminNovoPaciente.jsx     # Cadastro de paciente no balcão
│       ├── AgendarExameForm.jsx      # Formulário de agendamento direto pela recepção
│       ├── AdminUsuarios.jsx         # Gestão de usuários (somente Admin)
│       ├── AdminUsuarioModal.jsx     # Edição, cargo, senha e status de usuário
│       ├── AdminNovoRecepcionista.jsx# Cadastro de recepcionista (somente Admin)
│       └── AdminExames.jsx           # CRUD do catálogo de exames (somente Admin)
├── services/
│   ├── api.js                        # Funções de integração com todos os endpoints da API
│   ├── http.js                       # Wrapper fetch (timeout, JWT, tratamento de 401/erros)
│   ├── session.js                    # Persistência da sessão, decodificação de exp e helpers de cargo
│   └── viacep.js                     # Integração com ViaCEP com AbortController e timeout
└── utils/
    ├── admin.js                      # Helpers de formatação e filtros do painel administrativo
    ├── agenda.js                     # Cálculos e helpers da grade de horários
    ├── agendamento.js                # Helpers de status, rótulos e validações de agendamento
    ├── datas.js                      # Formatação e montagem de timestamps ISO/local
    └── mascaras.js                   # Máscaras de CPF, telefone, CEP e sanitização
```

---

## 🗄️ Modelagem do Banco de Dados

### Diagrama Entidade-Relacionamento (DER)

```mermaid
erDiagram
    cargos ||--o{ usuarios : "define cargo"
    enderecos ||--o{ usuarios : "reside em"
    usuarios ||--o| medicos : "extensao 1:1"
    usuarios ||--o{ pacientes : "responsavel por"
    pacientes ||--o{ agendamentos : "atendido em"
    usuarios ||--o{ agendamentos : "solicita"
    exames ||--o{ agendamentos : "referente a"
    medicos |o--o{ agendamentos : "realiza (opcional)"
    usuarios |o--o{ agendamentos : "atende / altera"
    usuarios |o--o{ configuracao_agenda : "atualiza padrao"
    usuarios |o--o{ dias_agenda : "atualiza excecao"

    cargos {
        bigint id PK
        varchar nome UK
    }

    enderecos {
        bigint id PK
        uuid public_id UK
        varchar cep
        varchar logradouro
        varchar numero
        varchar complemento
        varchar bairro
        varchar cidade
        varchar estado
    }

    usuarios {
        bigint id PK
        uuid public_id UK
        varchar nome
        varchar cpf UK
        varchar email UK
        varchar senha_hash
        varchar telefone
        date data_nascimento
        boolean ativo
        timestamptz data_criacao
        bigint cargo_id FK
        bigint endereco_id FK
    }

    pacientes {
        bigint id PK
        uuid public_id UK
        bigint usuario_responsavel_id FK
        varchar nome
        varchar cpf
        date data_nascimento
        varchar parentesco
        varchar convenio
        varchar numero_carteirinha
        varchar tipo_sanguineo
        text alergias
        boolean ativo
    }

    medicos {
        bigint usuario_id PK, FK
        varchar crm
        varchar uf_crm
        varchar especialidade
    }

    exames {
        bigint id PK
        uuid public_id UK
        varchar nome
        text descricao
        boolean ativo
    }

    agendamentos {
        bigint id PK
        uuid public_id UK
        bigint paciente_id FK
        bigint solicitante_id FK
        bigint exame_id FK
        bigint medico_id FK
        bigint atendente_id FK
        varchar status
        timestamptz data_opcao_1
        timestamptz data_opcao_2
        timestamptz data_opcao_3
        timestamptz data_confirmada
        varchar consultorio
        text observacao
        bigint alterado_por FK
        timestamptz alterado_em
        timestamptz data_criacao
    }

    configuracao_agenda {
        bigint id PK
        time horario_inicio
        time horario_fim
        integer duracao_slot_minutos
        timestamptz atualizado_em
        bigint atualizado_por FK
    }

    dias_agenda {
        bigint id PK
        date data UK
        boolean disponivel
        time horario_inicio
        time horario_fim
        varchar motivo
        timestamptz atualizado_em
        bigint atualizado_por FK
    }
```

### Decisões Arquiteturais de Dados

- **Estratégia Dual-ID (`id` + `public_id`):** chaves primárias sequenciais (`BIGINT IDENTITY`) garantem alta performance em `JOIN`s internos, enquanto `public_id` (`UUID` gerado via `gen_random_uuid()`) é o único identificador exposto na API, evitando enumeração de registros.
- **Separação `usuarios` × `pacientes`:** permite que um usuário titular agende exames para dependentes (filhos, cônjuge, pais) que não possuem conta de login própria, mantendo índice único parcial garantindo apenas um `TITULAR` por usuário responsável (`idx_pacientes_titular_unico`).
- **Exclusão Lógica (Soft Delete) em Dependentes:** `pacientes.ativo` preserva o histórico clínico de agendamentos (`ON DELETE RESTRICT`), enquanto o índice único parcial `idx_pacientes_cpf_unico` (`WHERE cpf IS NOT NULL AND ativo`) permite recadastrar um CPF previamente inativado.
- **Integridade Referencial Criteriosa:** `ON DELETE RESTRICT` protege histórico médico/administrativo (`paciente`, `solicitante`, `exame`, `cargo`, `endereco`); `ON DELETE SET NULL` protege vínculos opcionais (`medico`, `atendente`, `alterado_por`); `ON DELETE CASCADE` liga `medicos` como extensão direta de `usuarios`.
- **Tabela Singleton `configuracao_agenda`:** protegida por `CHECK (id = 1)`, centraliza o expediente padrão e atua como ponto de serialização transacional (`SELECT ... FOR UPDATE`) para impedir *race conditions* na confirmação simultânea do mesmo horário.

### Histórico de Migrations (Flyway)

| Versão | Arquivo | Descrição |
|---|---|---|
| **V1** | `V1__Criacao_Banco_completo.sql` | Cria extensão `pgcrypto`, tabelas `cargos`, `enderecos`, `usuarios`, `pacientes`, `medicos`, `exames`, `agendamentos`, constraints e índices |
| **V2** | `V2__Criacao_Role_Paciente.sql` | Insere o cargo `PACIENTE` |
| **V3** | `V3__Teste_Popula_exames_iniciais.sql` | Popula 3 exames iniciais (Hemograma Completo, Raio-X de Tórax e Ultrassonografia Abdominal) |
| **V4** | `V4__Cria_Role_Recepcionista.sql` | Insere o cargo `RECEPCIONISTA` |
| **V5** | `V5__Adiciona_Consultorio_Agendamento.sql` | Adiciona a coluna `consultorio` em `agendamentos` |
| **V6** | `V6__Paciente_Ativo.sql` | Adiciona `ativo` em `pacientes` e recria índice único parcial de CPF apenas para pacientes ativos |
| **V7** | `V7__Cria_Role_Admin.sql` | Insere o cargo `ADMIN` |
| **V8** | `V8__Cria_Agenda_Disponibilidade.sql` | Cria `configuracao_agenda` (padrão `06:30–21:00`, 30 min), `dias_agenda` e índice parcial `idx_agendamentos_data_confirmada` |

---

## 🔌 Referência Completa da API REST

Todas as rotas — exceto `POST /api/auth/login` e `POST /api/usuarios` — exigem o cabeçalho:

```http
Authorization: Bearer <seu_token_jwt>
```

### 1. Autenticação (`/api/auth`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `POST` | `/api/auth/login` | Público | Autentica usuário por e-mail/senha e retorna JWT + dados da sessão |

### 2. Usuários e Perfil (`/api/usuarios`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `POST` | `/api/usuarios` | Público | Cadastra novo usuário com cargo `PACIENTE` e cria automaticamente o paciente `TITULAR` |
| `GET` | `/api/usuarios/me` | Autenticado | Retorna os dados do perfil e endereço do usuário logado |
| `PUT` | `/api/usuarios/me` | Autenticado | Atualiza dados pessoais, endereço e informações do titular |
| `PATCH` | `/api/usuarios/me/senha` | Autenticado | Altera a senha do usuário logado validando a senha atual |
| `GET` | `/api/usuarios` | Recepção / Admin | Lista todos os usuários cadastrados |
| `GET` | `/api/usuarios/{publicId}` | Recepção / Admin | Consulta detalhes de um usuário específico |

### 3. Catálogo de Exames (`/api/exames`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/api/exames` | Autenticado | Lista todos os exames ativos disponíveis para agendamento |

### 4. Pacientes e Dependentes (`/api/pacientes`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/api/pacientes/meus-pacientes` | Autenticado | Lista o titular e todos os dependentes ativos vinculados ao usuário logado |
| `POST` | `/api/pacientes/dependentes` | Autenticado | Cadastra um novo dependente (`FILHO`, `CONJUGE`, `PAI_MAE`, `OUTRO`) |
| `PUT` | `/api/pacientes/dependentes/{publicId}` | Autenticado | Atualiza os dados cadastrais/convênio de um dependente |
| `DELETE` | `/api/pacientes/dependentes/{publicId}` | Autenticado | Inativa logicamente um dependente preservando seu histórico |

### 5. Consulta de Disponibilidade da Agenda (`/api/agenda`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/api/agenda/dias?inicio=YYYY-MM-DD&fim=YYYY-MM-DD` | Autenticado | Retorna status de cada dia no período (máx. 93 dias): aberto/fechado, janela, total de horários e horários livres |
| `GET` | `/api/agenda/dias/{data}/horarios` | Autenticado | Retorna a grade completa do dia com status de cada slot (`LIVRE`, `OCUPADO`, `PASSADO`) |

### 6. Agendamentos do Paciente (`/api/agendamentos`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `POST` | `/api/agendamentos` | Autenticado | Cria nova solicitação de pré-agendamento (`PENDENTE`) com 3 opções de data/horário |
| `GET` | `/api/agendamentos/meus-agendamentos` | Autenticado | Lista todos os agendamentos do titular e seus dependentes |
| `GET` | `/api/agendamentos/{publicId}` | Autenticado | Detalha um agendamento específico |
| `POST` | `/api/agendamentos/{publicId}/reagendar` | Autenticado | Envia 3 novas opções de horário para um agendamento recusado |
| `PATCH` | `/api/agendamentos/{publicId}/cancelar` | Autenticado | Cancela um agendamento (`PENDENTE` ou `CONFIRMADO`) liberando o horário |

### 7. Recepção — Agendamentos (`/api/recepcao/agendamentos`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/api/recepcao/agendamentos?status=...` | Recepção / Admin | Lista agendamentos (com filtro opcional por status) |
| `POST` | `/api/recepcao/agendamentos` | Recepção / Admin | Cria um agendamento diretamente no status `CONFIRMADO` (com consultório) |
| `PATCH` | `/api/recepcao/agendamentos/{publicId}/confirmar` | Recepção / Admin | Confirma uma das opções solicitadas e define o consultório |
| `PATCH` | `/api/recepcao/agendamentos/{publicId}/recusar` | Recepção / Admin | Recusa a solicitação registrando a observação/motivo |
| `PATCH` | `/api/recepcao/agendamentos/{publicId}/remarcar` | Recepção / Admin | Remarca data/horário e/ou consultório de um agendamento confirmado |
| `PATCH` | `/api/recepcao/agendamentos/{publicId}/concluir` | Recepção / Admin | Marca o agendamento confirmado como `CONCLUIDO` |
| `PATCH` | `/api/recepcao/agendamentos/{publicId}/cancelar` | Recepção / Admin | Cancela o agendamento com registro de motivo e autoria |

### 8. Recepção — Disponibilidade da Agenda (`/api/recepcao/agenda`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/api/recepcao/agenda/padrao` | Recepção / Admin | Obtém o padrão global de funcionamento (início, fim e duração do slot) |
| `PUT` | `/api/recepcao/agenda/padrao` | Recepção / Admin | Atualiza o padrão global de funcionamento (bloqueado se conflitar com confirmados futuros) |
| `PUT` | `/api/recepcao/agenda/dias/{data}` | Recepção / Admin | Fecha uma data específica, define expediente especial ou reabre no padrão |
| `DELETE` | `/api/recepcao/agenda/dias/{data}` | Recepção / Admin | Remove a exceção de uma data, restaurando o padrão global |

### 9. Recepção — Pacientes e Exames

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/api/recepcao/pacientes` | Recepção / Admin | Lista pacientes (titulares e dependentes) com contato, última consulta e próximo exame |
| `POST` | `/api/recepcao/pacientes` | Recepção / Admin | Cadastra novo paciente com acesso ao portal e retorna o titular pronto para agendar |
| `POST` | `/api/recepcao/exames` | Recepção / Admin | Cadastra um novo exame no catálogo |

### 10. Administração — Usuários (`/api/admin/usuarios`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/api/admin/usuarios` | Somente Admin | Lista todos os usuários do sistema |
| `GET` | `/api/admin/usuarios/{publicId}` | Somente Admin | Busca usuário específico por `publicId` |
| `POST` | `/api/admin/usuarios/recepcionistas` | Somente Admin | Cadastra novo usuário diretamente com o cargo `RECEPCIONISTA` |
| `PUT` | `/api/admin/usuarios/{publicId}` | Somente Admin | Atualiza dados cadastrais e endereço de um usuário |
| `POST` | `/api/admin/usuarios/{publicId}/paciente-titular` | Somente Admin | Garante/cria registro de paciente titular para um usuário |
| `PATCH` | `/api/admin/usuarios/{publicId}/senha` | Somente Admin | Redefine a senha de um usuário |
| `PATCH` | `/api/admin/usuarios/{publicId}/cargo` | Somente Admin | Altera o cargo do usuário (`PACIENTE`, `RECEPCIONISTA`, `ADMIN`) |
| `PATCH` | `/api/admin/usuarios/{publicId}/status` | Somente Admin | Ativa ou inativa a conta de um usuário |

### 11. Administração — Catálogo de Exames (`/api/admin/exames`)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/api/admin/exames` | Somente Admin | Lista todos os exames (ativos e inativos) com metadados administrativos |
| `POST` | `/api/admin/exames` | Somente Admin | Cadastra novo exame no catálogo |
| `PUT` | `/api/admin/exames/{publicId}` | Somente Admin | Edita nome e descrição/preparo de um exame |
| `PATCH` | `/api/admin/exames/{publicId}/status` | Somente Admin | Ativa ou inativa um exame no catálogo |
| `DELETE` | `/api/admin/exames/{publicId}` | Somente Admin | Exclui um exame que não possui agendamentos vinculados |

### Padronização de Respostas de Erro

Todos os erros tratados pelo `GlobalExceptionHandler` e pelo `SecurityConfig` seguem o contrato JSON:

```json
{
  "timestamp": "2026-11-26T10:00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Descrição clara do erro para exibição no front-end."
}
```

| Código HTTP | Situação |
|---|---|
| `400 Bad Request` | Violação de regra de negócio (`BusinessException`), parâmetros inválidos ou falha de validação de campos (`@Valid`) |
| `401 Unauthorized` | Credenciais incorretas, usuário inativo ou token JWT ausente/inválido/expirado |
| `403 Forbidden` | Usuário autenticado sem o cargo necessário (`RECEPCIONISTA` ou `ADMIN`) |
| `404 Not Found` | Recurso não localizado (`ResourceNotFoundException`) |
| `500 Internal Server Error` | Falha inesperada no servidor |

---

## 💻 Arquitetura do Front-end

O front-end controla a navegação em `src/App.jsx` por meio da função `resolverPagina(pagina, session)`, aplicando as mesmas fronteiras de acesso da API:

- **Sessão JWT (`services/session.js`):** persiste `{ token, tipo, usuarioPublicId, nome, cargo }` no `localStorage`, decodifica o claim `exp` do JWT para descartar sessões vencidas antes mesmo de chamar a API e expõe `ehCargoRecepcao()` e `ehCargoAdmin()`.
- **Camada HTTP resiliente (`services/http.js`):** injeta automaticamente o header `Authorization: Bearer`, aplica timeout configurável, traduz falhas de rede/HTTP em `ApiError` amigável e dispara o evento global `auth:expired` ao receber `401`, redirecionando imediatamente para o login.
- **Assistente de Pré-Agendamento (`pages/NovoExame/`):** guia o usuário por 4 etapas validadas (`EtapaPaciente` → `EtapaExame` → `EtapaDataHorario` → `EtapaConfirmacao`) integradas em tempo real ao `CalendarioAgenda` e `SeletorHorario`.
- **Preenchimento automático de CEP (`services/viacep.js`):** consulta `https://viacep.com.br/ws/{cep}/json/` com `AbortController` e timeout de 8 segundos para preencher endereço nos formulários de cadastro e perfil.

---

## 📋 Regras de Negócio

1. **Unicidade de Solicitação Pendente:** só pode existir **uma solicitação `PENDENTE` por combinação de paciente + exame**.
2. **Opções de Data e Horário:** o back-end exige 3 opções (`dataOpcao1`, `dataOpcao2`, `dataOpcao3`) válidas, futuras e livres na grade. No front-end, a flag `VITE_BACKEND_DATAS_OPCIONAIS=false` replica automaticamente a última opção escolhida caso o usuário informe apenas 1 ou 2 preferências.
3. **Grade Padrão de Funcionamento:** todos os dias nascem abertos seguindo o expediente oficial do hospital (**06:30 às 21:00**, intervalos de **30 minutos**, último slot às 20:30), personalizável pela recepção.
4. **Bloqueio Global de Horário:** qualquer agendamento `CONFIRMADO` ou `CONCLUIDO` bloqueia aquele horário na grade para outros pacientes. Cancelar, recusar ou remarcar libera o horário imediatamente.
5. **Fuso Horário Oficial:** todas as validações de data, janela de expediente e slots são processadas em **`America/Sao_Paulo`**.
6. **Parentescos Permitidos:** `FILHO`, `CONJUGE`, `PAI_MAE` e `OUTRO` para dependentes; `TITULAR` é criado automaticamente no cadastro da conta.

---

## 🚀 Como Executar Localmente

### Pré-requisitos

- **Java JDK 21+**
- **Node.js 20+** e **npm**
- **Docker + Docker Compose** *(recomendado)* ou **PostgreSQL 16+** instalado localmente

### 1. Clonar o repositório

```bash
git clone https://github.com/Lucas-Eduardo-Karvat/Sistema-de-Agendamento.git
cd Sistema-de-Agendamento
```

### 2. Subir o banco de dados PostgreSQL (Docker Compose)

```bash
cd backend
docker compose up -d
```

Isso iniciará o container `postgres:16` na porta `5432` com o banco `agendamento_db`, usuário `postgres` e senha `teste123`.

### 3. Executar o Back-end (Spring Boot)

Ainda dentro da pasta `backend/`, copie o modelo de variáveis de ambiente (o Spring Boot carrega `backend/.env` automaticamente via `spring.config.import`) e inicie a API:

```bash
cp .env.example .env
# Edite o .env caso queira alterar banco, porta, CORS ou chave JWT
./mvnw spring-boot:run
```

> **Windows (PowerShell):**
> ```powershell
> Copy-Item .env.example .env
> .\mvnw.cmd spring-boot:run
> ```

Na inicialização, o **Flyway** executa automaticamente todas as migrations (`V1` a `V8`) e a API fica disponível em **`http://localhost:8080`**.

#### Variáveis de Ambiente do Back-end (`backend/.env`)

| Variável | Padrão Local | Descrição |
|---|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/agendamento_db` | URL JDBC do PostgreSQL |
| `DB_USER` | `postgres` | Usuário do banco de dados |
| `DB_PASSWORD` | `teste123` | Senha do banco de dados |
| `SERVER_PORT` | `8080` | Porta HTTP da API |
| `SPRING_PROFILES_ACTIVE` | `dev` | Profile Spring ativo (`dev` ativa seeders; usar `prod` em produção) |
| `API_SECURITY_TOKEN_SECRET` | *(chave local)* | Chave HMAC-SHA para assinatura JWT (mínimo 32 caracteres) |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:*,http://127.0.0.1:*` | Origens permitidas no CORS separadas por vírgula |
| `APP_DEV_ADMIN_SENHA` | `admin123` | Senha inicial do admin criado no profile `dev` |
| `APP_DEV_RECEPCAO_SENHA` | `recepcao123` | Senha inicial da recepção criada no profile `dev` |

### 4. Executar o Front-end (React + Vite)

Em um segundo terminal, a partir da raiz do repositório:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Acesse a aplicação em **`http://localhost:5173`**.

#### Variáveis de Ambiente do Front-end (`frontend/.env`)

| Variável | Padrão | Descrição |
|---|---|---|
| `VITE_API_URL` | `http://localhost:8080` | Endereço base da API REST Spring Boot |
| `VITE_BACKEND_DATAS_OPCIONAIS` | `false` | Defina `true` apenas se o back-end passar a aceitar `dataOpcao2`/`dataOpcao3` nulas |

#### Scripts do Front-end

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor de desenvolvimento Vite com HMR |
| `npm run build` | Gera o bundle otimizado de produção em `frontend/dist/` |
| `npm run preview` | Pré-visualiza localmente o build de produção |
| `npm run lint` | Executa a validação estática via ESLint |

---

## 🔐 Usuários de Desenvolvimento e Segurança

Com o profile `dev` ativo (padrão local), `DevAdminSeeder` e `DevDataSeeder` criam automaticamente duas contas administrativas caso ainda não existam:

| Perfil | E-mail | Senha Padrão | Origem |
|---|---|---|---|
| **Administrador** | `admin@hospital.com` | `admin123` | `DevAdminSeeder` (`app.dev.admin-senha`) |
| **Recepcionista** | `recepcao@hospital.com` | `recepcao123` | `DevDataSeeder` (`app.dev.recepcao-senha`) |

Contas de **Paciente** podem ser criadas livremente pela tela **Entrar → Criar conta** (`POST /api/usuarios`).

> ⚠️ **Boas práticas para ambiente de produção:**
> - **Nunca** execute em produção com `SPRING_PROFILES_ACTIVE=dev`.
> - Configure `DB_URL`, `DB_USER`, `DB_PASSWORD`, `API_SECURITY_TOKEN_SECRET` e `CORS_ALLOWED_ORIGINS` exclusivamente via variáveis de ambiente/secrets do provedor (nunca versione o arquivo `.env`).
> - Defina `CORS_ALLOWED_ORIGINS` com o domínio oficial do front-end (ex.: `https://seu-app.vercel.app`).

---

## ✅ Testes e Qualidade de Código

### Back-end

Executar os testes unitários das regras de agenda (não exige banco conectado):

```bash
cd backend
./mvnw test -Dtest=RegrasAgendaTest
```

Executar toda a suíte de testes (com o PostgreSQL configurado e acessível):

```bash
cd backend
./mvnw test
```

### Front-end

Validar lint e build de produção:

```bash
cd frontend
npm run lint
npm run build
```

---

## 📚 Documentação Complementar

- 📄 [**`backend/AGENDA-DISPONIBILIDADE.md`**](backend/AGENDA-DISPONIBILIDADE.md) — Especificação detalhada das regras de agenda, bloqueio de horários, concorrência e contratos de payload.
- 📄 [**`backend/README.md`**](backend/README.md) — Relatório técnico do back-end e histórico de decisões de engenharia.
- 📄 [**`frontend/README.md`**](frontend/README.md) — Detalhamento da estrutura do front-end e integração com a API.

---

## 👥 Equipe

Desenvolvido no âmbito do **Projeto de Extensão** do curso de **Análise e Desenvolvimento de Sistemas (ADS)** do **IFSC – Câmpus Canoinhas**, em parceria com o **Hospital Santa Cruz de Canoinhas (SC)**.

| Integrante | GitHub |
|---|---|
| **Lucas Eduardo Karvat** | [@Lucas-Eduardo-Karvat](https://github.com/Lucas-Eduardo-Karvat) |
| **Matheus Victório Wormsbecker** | [@Tioski](https://github.com/Tioski) |
| **Giovany Wittilich** | [@GiovanyW](https://github.com/GiovanyW) |
| **Silvano Veiga Moreschi** | [@SilvanoMoreschi](https://github.com/SilvanoMoreschi) |

**Orientação:** Prof. Carlos Rafael Guerber

---

<div align="center">
  <sub>Hospital Santa Cruz de Canoinhas • Rua João da Cruz Kreiling, 1050 — Centro, Canoinhas/SC • (47) 3621-7300</sub>
</div>
