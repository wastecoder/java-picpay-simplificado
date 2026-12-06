# Plano de Documentação — picpay-simplificado

## Contexto

Você quer documentar o projeto criando uma pasta `doc/` na raiz com vários `.md`. A meta deste arquivo é decidir, antes de escrever uma linha:

1. **Quais** documentos terão.
2. **Em que ordem** serão criados.
3. **Quais seções** cada um terá.
4. **O que vai dentro** de cada seção.

O README da raiz será atualizado por último, referenciando tudo o que estiver em `doc/`.

---

## 1. Decisões prévias (estrutura da pasta `doc/`)

### 1.1 Nome: `doc/` ou `.doc/`?
**Recomendo `doc/`** (sem ponto). Em convenção Unix, prefixo `.` indica arquivo/pasta de configuração oculta (`.git`, `.idea`, `.gradle`). Documentação é primeiro-cidadão do projeto e deve estar visível em `ls`, em listagens do GitHub e em buscas de IDE.

### 1.2 Subpastas por tema vs. arquivos planos?
**Recomendo estrutura plana** (`doc/ARCHITECTURE.md`, `doc/TESTS.md`, ...) com subpasta **apenas** para diretórios que naturalmente crescem em muitos arquivos:

- `doc/adr/` — Architecture Decision Records (1 arquivo por decisão).
- `doc/diagrams/` — caso queira separar `.mmd` (Mermaid puro) ou imagens dos `.md`. Se todos os diagramas forem inline em Mermaid, **não cria essa pasta**.

Para temas single-file (arquitetura, testes, documentação da API, desenvolvimento), subpasta é overhead — `doc/arch/ARCHITECTURE.md` polui a navegação. Você pode mudar de ideia depois — se um doc crescer muito, é trivial movê-lo para `doc/<tema>/<arquivo>.md` e atualizar links.

### 1.3 Estrutura final proposta
```
doc/
├── README.md                  ← índice (criado por último)
├── ARCHITECTURE.md
├── DOCUMENTATION.md           ← uso da API
├── TESTS.md
├── DEVELOPMENT.md             ← setup local, comandos, troubleshooting
└── adr/                       ← opcional, mas recomendado para aprendizado
    ├── 0001-arquitetura-hexagonal.md
    ├── 0002-suffixes-e-naming.md
    └── ...
```

---

## 2. Quais documentos criar

### 2.1 Confirmados (você já listou)
- `doc/DOCUMENTATION.md` — como usar a API.
- `doc/ARCHITECTURE.md` — decisões + estrutura hexagonal.
- `doc/TESTS.md` — estratégia de testes, object mothers, JaCoCo, PIT.
- `doc/README.md` — índice das subpastas/arquivos (criar **por último**).

### 2.2 Sugestões adicionais (avaliar)

| Documento | Para quê serve | Recomendação |
|---|---|---|
| **`doc/DEVELOPMENT.md`** | Onboarding local: pré-requisitos, `./gradlew bootRun`, `docker compose up`, profiles (`docker`), env vars, troubleshooting (porta 5433 ocupada, erro de Flyway, etc) | **Forte** — separa "como rodar" de "como funciona" |
| **`doc/adr/NNNN-*.md`** | Architecture Decision Records: decisões com contexto, alternativas, consequências. 1 por decisão (hexagonal, naming `*Database`/`*Entity`, JPA `external_id` UUID, circuit breakers, etc) | **Forte** — casa com seu objetivo de aprendizado de arquitetura |
| `doc/CONTRIBUTING.md` | Padrões de PR, branch, commit, naming | **Pular por agora** — só faz sentido se houver mais devs |
| `doc/SECURITY.md` | Fluxo JWT, BCrypt, expiração, ameaças | **Pular** — cabe como seção em `DOCUMENTATION.md` ou `ARCHITECTURE.md` |
| `doc/OPERATIONS.md` | Deploy, observabilidade, métricas | **Pular** — projeto não tem deploy real, é estudo |
| `doc/GLOSSARY.md` | Glossário (Port, Adapter, Gateway, Command, Mother, etc) | **Opcional** — útil se ARCHITECTURE.md ficar denso, considere depois |

**Conjunto que recomendo construir agora:**
1. `ARCHITECTURE.md`
2. `DOCUMENTATION.md`
3. `TESTS.md`
4. `DEVELOPMENT.md`
5. `adr/0001-arquitetura-hexagonal.md` (e outros conforme você for revisitando decisões)
6. `README.md` (índice)
7. `README.md` da raiz do repo (atualizar referenciando `doc/`)

---

## 3. Ordem de criação (e por quê)

A ordem importa porque docs posteriores fazem referência aos anteriores; seguir essa sequência evita reescrever links.

| # | Documento | Por que nessa ordem |
|---|---|---|
| 1 | `ARCHITECTURE.md` | Alicerce. Define vocabulário (Port, Adapter, `*UseCase`, `*Database`, `*Entity`) que os outros docs usam. |
| 2 | `DOCUMENTATION.md` | Usa o vocabulário e o schema definidos em ARCHITECTURE para descrever endpoints sem repetir explicações. |
| 3 | `TESTS.md` | Faz referência a use-cases, gateways e adapters já documentados em ARCHITECTURE. |
| 4 | `DEVELOPMENT.md` | Independente, pode ir mais cedo, mas geralmente o último a "fechar" porque depende de você confirmar o passo a passo rodando do zero. |
| 5 | `adr/0001-…` | Cada ADR é autônomo; pode escrever junto com o doc que os referencia. |
| 6 | `doc/README.md` | Índice — só faz sentido depois que os docs existem. |
| 7 | `README.md` (raiz) | Atualizado por último, com links para `doc/`. |

---

## 4. Estrutura de cada documento

### 4.1 `doc/ARCHITECTURE.md`

**Objetivo:** explicar *como* o projeto está organizado e *por que*.

```
# Arquitetura

## 1. Visão geral
- Domínio (transferências P2P estilo PicPay simplificado)
- Stack resumida (Java 21, Spring Boot 3.2.6, PostgreSQL 16, Flyway, JWT, Feign + Resilience4j)
- Diagrama de contexto (1 Mermaid `flowchart` mostrando: cliente → API → Postgres + clients externos `notify-user` e `transfer-validation`)

## 2. Estrutura de pacotes
- Árvore da pasta `src/main/java/com/wastecoder/picpay/` com 1 linha de explicação por pasta
  (gerar a partir de: user/, transaction/, common/ → domain/, usecases/, adapter/)
- Tabela "Suffix → Papel → Localização" (já existe pronta no CLAUDE.md, copiar e adaptar)

## 3. Decisões arquiteturais
- Hexagonal por feature module (não por camada técnica)
- Domínio puro, sem Spring/JPA
- DB id (Long bigserial) interno; external_id (UUID) cruza a fronteira
- Exceções herdam de ApplicationException → ResponseStatusException; existe um GlobalExceptionHandler que padroniza o corpo de erro
- Circuit breaker por client externo (Resilience4j); fallback method por gateway
- Atomic balance updates via @Modifying JPQL (não read-modify-write) — evita race condition

## 4. Fluxos críticos
### 4.1 Criar usuário
- Texto curto: Controller → CreateUserUseCase → BCrypt → UserRepository → UserEntity
- Diagrama Mermaid `sequenceDiagram`

### 4.2 Login
- Texto curto + ponteiro para JWT em DOCUMENTATION.md

### 4.3 Transferência (mais importante)
- Texto curto descrevendo: validação de saldo → chamada externa transfer-validation → débito → crédito → notificação assíncrona
- Diagrama Mermaid `sequenceDiagram` completo (atores: Client, TransactionController, TransferUseCaseImpl, UserRepository, TransferValidationGateway, NotifyUserGateway, DB)
- Mencionar fallback de notify-user (não-bloqueante)

## 5. Diagramas
### 5.1 Diagrama de classes (domínio)
- Mermaid `classDiagram` com User, Transaction, UserType, TokenSession e relações
- Mostrar apenas o domínio (model + ports), não adapters

### 5.2 Diagrama de sequência — Transferência
- Já incluído em §4.3, ou repetir aqui consolidado

## 6. Referências
- Link para cada ADR em `doc/adr/`
```

---

### 4.2 `doc/DOCUMENTATION.md`

**Objetivo:** referência de quem vai *consumir* a API. Seu rascunho já está bom; ajustes:

```
# Documentação — Solução técnica

> Breve introdução: "Esta API expõe endpoints para criar usuário, autenticar
> e efetuar transferências entre usuários. Outros endpoints possíveis no
> escopo do desafio original não foram implementados."

## Sumário
- Stack
- Arquitetura (resumo + link para ARCHITECTURE.md)
- Schema do banco de dados
- Erros HTTP padrão
- Endpoints
  - Usuário
  - Autenticação
  - Transferências

## 1. Stack
Lista, não texto:
- Java 21
- Spring Boot 3.2.6
- Spring Cloud 2023.0.0 (OpenFeign + Resilience4j)
- Spring Data JPA + Hibernate
- Flyway (migrations)
- Spring Security + com.auth0:java-jwt (autenticação JWT)
- BCrypt (hash de senha)
- Bean Validation (`jakarta.validation`)
- springdoc-openapi 2.x (Swagger UI)
- PostgreSQL 16 (runtime), H2 (classpath)
- JUnit 5, Mockito, AssertJ, Testcontainers, WireMock (testes)
- JaCoCo, PIT (cobertura e mutation testing)

## 2. Arquitetura
- Texto curto: "Hexagonal por feature module — ver `ARCHITECTURE.md` para detalhes."
- Lista enxuta de módulos:
  - `user/` — cadastro, login, autenticação JWT
  - `transaction/` — transferências entre usuários
  - `common/` — exceções, persistência base, segurança, configs compartilhadas
- Lista enxuta das camadas:
  - `domain/` — núcleo puro (modelos, ports, exceptions, viewmodels)
  - `usecases/` — implementações dos use cases (`@Service`)
  - `adapter/` — controllers, repositories, clients Feign, crypto, token

## 3. Schema do banco de dados
Mermaid `erDiagram`. Cada entidade com colunas (nome | tipo | PK):

erDiagram
    USERS {
        bigserial id PK
        uuid external_id
        varchar(150) full_name
        varchar(50) document
        varchar(50) email
        varchar(150) password
        user_type type
        numeric balance
        timestamp created_at
        timestamp updated_at
    }
    TRANSACTIONS {
        bigserial id PK
        bigint from_user_id FK
        bigint target_user_id FK
        numeric value
        text description
        timestamp created_at
        timestamp updated_at
    }
    USERS ||--o{ TRANSACTIONS : "envia (from)"
    USERS ||--o{ TRANSACTIONS : "recebe (target)"

(observações sob o diagrama: enum user_type {COMMON, MERCHANT}; CHECK balance >= 0)

## 4. Erros HTTP padrão
Tabela com as classes de erro mapeadas pelo `GlobalExceptionHandler`:

| Status | Quando ocorre | Exemplo |
|---|---|---|
| 400 | Validação de bean (`@Valid`) falha | `email must be valid` |
| 400 | JSON malformado | corpo vazio, tipo errado |
| 400 | Regra de domínio (`ApplicationException`) | "saldo insuficiente" |
| 401 | Token JWT inválido / ausente | endpoint protegido |
| 403 | Token sem permissão | (se aplicável) |
| 404 | Recurso não encontrado (`ApplicationException`) | "user not found" |
| 422 | Validação externa negada | transfer-validation respondeu DENIED |
| 500 | Erro inesperado | bug genuíno |

Formato do corpo de erro (`ErrorResponse`):
```json
{
  "timestamp": "2026-05-05T12:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "messages": ["email must be valid"]
}
```

## 5. Endpoints

### 5.1 Usuário

#### POST /api/v1/users
Cria um usuário (COMMON ou MERCHANT).

Tabela de campos do request body:

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| full_name | string | sim | Nome completo |
| document | string | sim | CPF (COMMON) ou CNPJ (MERCHANT) |
| email | string | sim | Único |
| password | string | sim | Texto puro; armazenado como hash BCrypt |
| type | string | sim | "COMMON" ou "MERCHANT" |

Exemplo de request:
```json
{
  "full_name": "Joana Silva",
  "document": "12345678900",
  "email": "joana@example.com",
  "password": "s3nh@F0rte",
  "type": "COMMON"
}
```

Resposta:
- **201 Created** — header `Location: /api/v1/users/{external_id}`, sem body
- **400 Bad Request** — validação falhou
- **400/409** — email ou document já existem (ApplicationException)

### 5.2 Autenticação

#### POST /api/v1/auth/login

Tabela do request:

| Campo | Tipo | Descrição |
|---|---|---|
| email | string | E-mail cadastrado |
| password | string | Senha em texto puro |

Exemplo:
```json
{ "email": "joana@example.com", "password": "s3nh@F0rte" }
```

Resposta 200:
```json
{
  "user_id": "9c2…uuid…",
  "access_token": "eyJhbGciOiJIUzUxMiJ9…",
  "expires_in": 3600
}
```

- **401 Unauthorized** — credenciais inválidas

### 5.3 Transferências

#### POST /api/v1/users/{user_id}/transfer
Header: `Authorization: Bearer <jwt>` (obrigatório)

Path param: `user_id` (UUID do remetente; deve bater com o `sub` do JWT).

Tabela do request:

| Campo | Tipo | Descrição |
|---|---|---|
| target_id | string (UUID) | Destinatário |
| value | decimal | Valor (> 0) |
| description | string | Texto livre |

Exemplo:
```json
{
  "target_id": "f1a…uuid…",
  "value": 150.00,
  "description": "almoço"
}
```

Resposta 200:
```json
{
  "sent_date": "2026-05-05T12:30:00",
  "message": "Transferência efetuada com sucesso"
}
```

Erros relevantes:
- **400** — saldo insuficiente, MERCHANT não pode enviar, valor inválido
- **401** — JWT ausente/inválido
- **422** — `transfer-validation` respondeu DENIED
- **5xx (com fallback)** — quando notify-user falha, transferência ainda é completada (notificação é não-bloqueante)
```

---

### 4.3 `doc/TESTS.md`

**Objetivo:** explicar como o projeto é testado, com o vocabulário do projeto.

```
# Testes

## 1. Estratégia
Pirâmide de testes adaptada:
- Base: testes de use case (puros, com Mockito)
- Meio: testes de adapter — gateway com circuit breaker, controller com MockMvc
- Topo: integração end-to-end com PostgreSQL real (Testcontainers) + WireMock para clients externos

Tabela com a divisão atual:

| Tipo | Quantos | Tecnologias | Tarefa Gradle |
|---|---|---|---|
| Unit (use cases) | 4 classes | JUnit 5 + Mockito + AssertJ | `./gradlew test` |
| Web layer | 3 classes | `@WebMvcTest` + MockMvc | `./gradlew test` |
| Gateway | 1 classe | Mockito + Resilience4j | `./gradlew test` |
| Integration | 2 classes | `@SpringBootTest` + Testcontainers + WireMock | `./gradlew integrationTest` |

## 2. Object Mother (Martin Fowler)
- Por que: builders centralizados evitam duplicação e tornam o teste legível ("dado um usuário válido COMMON…").
- Onde: `src/test/java/.../UserMother.java`, `TransactionMother.java`, `*RequestMother.java`, `NotificationMother.java`.
- Padrão usado: métodos estáticos retornando o objeto pronto (ex: `UserMother.validCommonUser()`, `UserMother.commonUserWith(id, balance)`).
- Convenção: `*Mother.valid*()` para o caso feliz; `*Mother.with*()` para variações; `*Mother.invalid*()` para casos inválidos.
- Boa prática: o teste só sobrescreve o que importa para o cenário, herdando defaults da Mother.

## 3. Estrutura de pastas (espelha src/main)
Bloco de árvore mostrando que cada produção tem seu teste lado-a-lado.

## 4. Testes de integração
- `PicpaySimplificadoApplicationIntegrationTest` — context loads com Postgres real (smoke).
- `TransferIntegrationTest` — happy path, validator nega, race condition (concurrency).
- Como Testcontainers é configurado: `@Testcontainers`, `@DynamicPropertySource`, imagem `postgres:16-alpine`.
- Como WireMock é usado: stubs para `transfer-validation` e `notify-user`; portas dinâmicas via `@DynamicPropertySource`.

## 5. JaCoCo
- Versão: 0.8.12
- Thresholds:
  - Use cases: ≥ 85% (CLASS)
  - Global: ≥ 60%
- Excludes: DTOs, entidades, requests/responses, configs.
- Como rodar:
  - `./gradlew test jacocoTestReport`
  - Relatório em `build/reports/jacoco/test/html/index.html`
  - Verificação: `./gradlew jacocoTestCoverageVerification`

## 6. PIT (mutation testing)
- Threshold: 80%
- Mutadores: STRONGER
- Como rodar: `./gradlew pitest`
- Relatório em `build/reports/pitest/`

## 7. Como adicionar um teste novo
Receita curta:
1. Identifique a camada (use case / controller / integration).
2. Escolha (ou crie) a Mother.
3. Para use case: mocke os ports; AAA (arrange/act/assert) com AssertJ.
4. Para controller: `@WebMvcTest(SeuController.class)`, mocke os use cases.
5. Para integration: estenda padrão de `TransferIntegrationTest` (Testcontainers + WireMock).

## 8. Race conditions
Curto, faz a ponte com ARCHITECTURE.md:
- Por que `updateBalanceWithMinusOperation` é `@Modifying` JPQL e não read-modify-write.
- Teste de concorrência em `TransferIntegrationTest` (cenário com N threads disparando transferências do mesmo usuário).
```

---

### 4.4 `doc/DEVELOPMENT.md`

**Objetivo:** rodar e mexer no projeto sem fricção.

```
# Desenvolvimento

## 1. Pré-requisitos
- JDK 21
- Docker + Docker Compose (para Postgres)
- Git

## 2. Subir o ambiente
1. `docker compose up -d` — Postgres 16 em `localhost:5433`, db `picpay`, user/pass `postgres`.
2. `./gradlew bootRun` — sobe a aplicação no profile `docker` (default).
3. Swagger UI: http://localhost:8080/swagger-ui.html

## 3. Comandos úteis
Tabela: comando → o que faz.
- `./gradlew build`
- `./gradlew test`
- `./gradlew integrationTest`
- `./gradlew test --tests "FQN.ClassName.methodName"`
- `./gradlew jacocoTestReport`
- `./gradlew pitest`
- `./gradlew bootRun --args='--spring.profiles.active=local'` (se houver profile local)

## 4. Variáveis de ambiente
Tabela com nome | default | quando mudar:
- DATABASE_URL, DATABASE_USERNAME, DATABASE_PASSWORD
- JWT_GENERATOR_SIGNATURE_SECRET, APP_JWT_ISSUER
- CLIENT_TRANSFER_VALIDATOR, CLIENT_NOTIFY_SENDER

## 5. Profiles
- `docker` — default; usa Postgres em container.
- (futuro) `local`, `test`.

## 6. Migrations
- Ficam em `src/main/resources/db/migration/V{N}__descricao.sql`.
- `ddl-auto=validate` → schema só muda via Flyway, nunca por JPA.
- Para criar nova: incrementar N; rodar `./gradlew bootRun` aplica.

## 7. Troubleshooting
Lista de problemas frequentes:
- "porta 5433 ocupada" → `docker ps`, parar container conflitante
- "FlywayValidateException" → migration nova mexeu em arquivo já aplicado; criar V{N+1} em vez de editar
- "ddl-auto validate failed" → entidade JPA divergiu do schema; rodar contra DB limpo (`docker compose down -v && up`)
- "circuit breaker OPEN" → cliente externo down; consultar config em `application-docker.yml`

## 8. Onde achar as coisas
- Endpoints: `**/adapter/controller/`
- Regras de negócio: `**/usecases/`
- Domínio puro: `**/domain/`
- Ports de saída (clients HTTP, repos): `**/domain/ports/output/`
```

---

### 4.5 `doc/adr/0001-arquitetura-hexagonal.md` (template)

**Objetivo:** registrar *por que* uma decisão foi tomada — útil para revisitar daqui a meses.

Cada ADR segue o template clássico (Michael Nygard):

```
# ADR-0001: Arquitetura hexagonal por feature module

## Status
Aceito

## Contexto
- O projeto é um exercício de aprendizado de arquitetura.
- Tradução de Kotlin → Java; original também usava hexagonal.
- Necessidade de isolar domínio de framework (Spring/JPA) para testabilidade e clareza de dependência.

## Decisão
- Cada feature (`user`, `transaction`) é um módulo lógico com `domain/`, `usecases/`, `adapter/`.
- `common/` agrupa o que cruza features (exceções base, persistência base, segurança).
- Dependências apontam só para dentro: adapter → domain.

## Alternativas consideradas
- Camadas técnicas (controllers/, services/, repositories/) — rejeitada: acopla features distintas.
- DDD com bounded contexts em módulos Gradle separados — rejeitada: overhead para um projeto de estudo.

## Consequências
- (+) Domínio é Java puro, fácil de testar.
- (+) Mudar de Spring para Quarkus afetaria só `adapter/`.
- (–) Mais arquivos por feature; suffixes (`*UseCase`, `*Database`, `*Entity`) viram convenção crítica — documentar (ver ARCHITECTURE.md §2).
```

ADRs adicionais que valem ter (cada um em arquivo próprio):
- `0002-id-interno-bigserial-vs-uuid-externo.md`
- `0003-circuit-breaker-por-client-externo.md`
- `0004-atomic-balance-update-via-jpql.md`
- `0005-record-em-arquivos-separados-nao-aninhados.md` (vinda da orientação do autor original)
- `0006-testes-com-object-mother-pattern.md`

---

### 4.6 `doc/README.md` (índice — criado por último)

**Objetivo:** porta de entrada de `doc/`. Curto.

```
# Documentação

Esta pasta concentra a documentação técnica do projeto.

## Documentos

- [ARCHITECTURE.md](ARCHITECTURE.md) — visão geral da arquitetura hexagonal, estrutura de pacotes, decisões.
- [DOCUMENTATION.md](DOCUMENTATION.md) — referência da API: stack, schema, endpoints.
- [TESTS.md](TESTS.md) — estratégia de testes, Object Mother, Testcontainers, JaCoCo, PIT.
- [DEVELOPMENT.md](DEVELOPMENT.md) — como rodar, comandos, variáveis de ambiente, troubleshooting.
- [adr/](adr/) — Architecture Decision Records.

## Por onde começar
- Quero **usar a API** → DOCUMENTATION.md
- Quero **rodar localmente** → DEVELOPMENT.md
- Quero **entender o código** → ARCHITECTURE.md
- Quero **contribuir / mexer em testes** → TESTS.md + ARCHITECTURE.md
```

---

### 4.7 `README.md` (raiz — atualizar por último)

Mantém-se curto, apontando para `doc/`:

```
# picpay-simplificado

Tradução Kotlin → Java de um desafio de transferências P2P estilo PicPay.
Java 21, Spring Boot 3.2.6, PostgreSQL 16, arquitetura hexagonal.

## Quickstart
docker compose up -d
./gradlew bootRun
# Swagger: http://localhost:8080/swagger-ui.html

## Documentação
Toda em [`doc/`](doc/README.md):
- Arquitetura: [doc/ARCHITECTURE.md](doc/ARCHITECTURE.md)
- API: [doc/DOCUMENTATION.md](doc/DOCUMENTATION.md)
- Testes: [doc/TESTS.md](doc/TESTS.md)
- Desenvolvimento: [doc/DEVELOPMENT.md](doc/DEVELOPMENT.md)
- Decisões (ADRs): [doc/adr/](doc/adr/)
```

---

## 5. Critérios de qualidade que vale aplicar em todos os docs

- **Mermaid sempre que couber** — diagramas viram código, são versionáveis e renderizam no GitHub.
- **Tabelas em vez de prosa** quando estiver enumerando coisas (campos, comandos, env vars, status HTTP).
- **Linkar entre docs** — cada vez que ARCHITECTURE menciona um endpoint, link para a seção em DOCUMENTATION; cada vez que TESTS menciona um use case, link para a seção em ARCHITECTURE.
- **Não duplicar conteúdo do CLAUDE.md** sem critério: o CLAUDE.md é guia do agente; quando uma informação for útil pra humanos lendo o repo, traga para `doc/` (não basta apontar para CLAUDE.md).
- **Mostrar exemplos reais** quando possível (corpo de request, output de comando).
- **Datar decisões** nos ADRs (status pode mudar — Aceito → Substituído por ADR-NNNN).

---

## 6. Próximos passos sugeridos

1. Revisar este plano e ajustar (você edita o `possiveis-documentacoes.md` direto).
2. Quando aprovado, começar pelo `doc/ARCHITECTURE.md` — é o que dá vocabulário para os outros.
3. Para cada doc, abrir uma sessão dedicada comigo passando *só esse doc por vez*, com o esqueleto desta seção 4 já como guia.
