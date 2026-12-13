# Monarchy

Aplicação full-stack para cadastro e consulta de membros da nobreza, países, reinados e relações genealógicas, utilizando banco de dados orientado a grafos (**Neo4j**).

## Visão Geral

O projeto é dividido em dois módulos principais:

- **`api/` (Backend):** API REST desenvolvida em **Java 17** com **Spring Boot 2.7.14**, **Spring Data Neo4j** e **Gradle**.
  - **Modelo de dados em grafo:**
    - `Noble`: representa um nobre (`name`, `fullName`, `gender`, `born`, `death`), com relacionamentos `IS_CHILD_OF` (ascendência) e `REIGNED` (reinados).
    - `Country`: representa um país (`name`, `code`).
    - `Reign`: relacionamento rico (`@RelationshipProperties`) entre `Noble` e `Country` com `title`, `from` e `to`.
  - **Principais rotas:** `/noble`, `/country` e `/reign` (CORS configurado para `http://localhost:4200`).
- **`front/` (Frontend):** Aplicação SPA desenvolvida em **Angular 15**, com **Angular Material**, **Bootstrap 5**, **FontAwesome** e **flag-icon-css**.
  - **Funcionalidades/rotas:** listagem e detalhes de nobres (`/nobles`, `/noble/:id`), países (`/countries`, `/country/:id`) e parentesco (`/kinship`).

## Estrutura do Repositório

```text
monarchy/
├── api/     # Backend Spring Boot + Spring Data Neo4j (Gradle)
└── front/   # Frontend Angular 15
```

## Pré-requisitos

- **Java JDK 17**
- **Node.js** e **npm** (compatíveis com Angular 15)
- **Neo4j** em execução na porta padrão `7687` (Bolt)

## Configuração do Banco de Dados (Neo4j)

Por padrão, a API está configurada em `api/src/main/resources/application.properties` para se conectar ao Neo4j com as seguintes credenciais:

```properties
spring.data.neo4j.uri=bolt://localhost:7687
spring.data.neo4j.username=neo4j
spring.data.neo4j.password=Monarchy
```

Certifique-se de que o serviço do Neo4j esteja rodando com essa URI e senha, ou ajuste o arquivo `api/src/main/resources/application.properties` conforme o seu ambiente.

## Instalação e Execução

### 1. Backend (`api/`)

Acesse a pasta `api/` e execute a aplicação usando o Gradle Wrapper (não é necessário ter o Gradle instalado globalmente):

- **Windows (PowerShell / CMD):**
  ```powershell
  cd api
  .\gradlew.bat bootRun
  ```

- **Linux / macOS:**
  ```bash
  cd api
  ./gradlew bootRun
  ```

A API ficará disponível em `http://localhost:8080`.

Para executar os testes do backend:

```bash
# Windows
.\gradlew.bat test

# Linux / macOS
./gradlew test
```

### 2. Frontend (`front/`)

Em outro terminal, acesse a pasta `front/`, instale as dependências e inicie o servidor de desenvolvimento:

```bash
cd front
npm install
npm start
```

A aplicação ficará disponível em `http://localhost:4200` e se comunicará com a API em `http://localhost:8080` (definido em `front/src/environments/environment.ts`).

Outros comandos úteis no diretório `front/`:

- **Build de produção:** `npm run build`
- **Testes unitários (Karma):** `npm test`
