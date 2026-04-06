# AI Webapp Starter AWS

English | [日本語](README.md)

**A full-fledged starter repository for launching AI-specialized web services at blazing speed.**

Built-in Claude Code agent and skill definitions, enabling an immediate TDD × Docker × AWS development workflow.

---

## ✨ What you can do with this starter

| Capability                               | Details                                                                                                                                              |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🤖 **AI/LLM Integration**                | OpenAI / Anthropic integrated interchangeably via Provider pattern. Includes design guidelines for RAG, streaming, and quality evaluation pipelines. |
| 🐳 **One-command Docker Startup**        | Just `make up` to launch PostgreSQL + NestJS API + Next.js frontend.                                                                                 |
| 🧪 **Immediate TDD**                     | Jest (API/Web) + Playwright (E2E) pre-configured. Sample test files included.                                                                        |
| 🤝 **Claude Code Integration**           | 10 agents × 28 skills pre-defined. Claude Code automatically references appropriate procedures depending on the task.                                |
| ☁️ **AWS Deployment Ready**              | CI/CD pipelines and CloudFormation templates for App Runner / ECS, RDS, and ECR.                                                                     |
| 🔒 **Built-in Security**                 | PentAGI scanning, OWASP countermeasures, and prompt injection defense guidelines.                                                                    |
| 📏 **Automated Code Quality Management** | Pre-commit hooks, Conventional Commits, spell checking, and unused code detection automated.                                                         |
| 📦 **Monorepo Structure**                | Turborepo + npm workspaces to manage API / Web / Shared packages together.                                                                           |

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/DSasakiBusiness/ai-webapp-starter-aws.git
cd ai-webapp-starter-aws

# 2. Setup (Copy .env, install dependencies, generate Prisma Client)
make setup

# 3. Edit .env to set LLM API keys (Optional)
#    OPENAI_API_KEY=sk-...
#    ANTHROPIC_API_KEY=sk-ant-...

# 4. Start with Docker
make up

# 5. DB Migration & Seed
make db-migrate
make db-seed
```

| Service       | URL                                      |
| ------------- | ---------------------------------------- |
| Web (Next.js) | http://localhost:3000                    |
| API (NestJS)  | http://localhost:3001/api/v1/health      |
| Prisma Studio | `make db-studio` → http://localhost:5555 |

---

## 🛠 Technology Stack

### Application

| Layer        | Technology                             | Notes                                         |
| ------------ | -------------------------------------- | --------------------------------------------- |
| Frontend     | **Next.js 15** (App Router) + React 19 | TypeScript, SSR/SSG Support                   |
| Backend      | **NestJS 10** + Prisma ORM             | DI, Guard, Filter, Interceptor patterns       |
| Database     | **PostgreSQL 16**                      | Auto-starts with Docker, includes Healthcheck |
| Shared Types | `packages/shared`                      | API response types, Chat message types, etc.  |
| Monorepo Mgt | **Turborepo** + npm workspaces         | Build, test, and lint cache optimization      |

### AI / LLM

| Item                | Details                                                          |
| ------------------- | ---------------------------------------------------------------- |
| Supported Providers | OpenAI, Anthropic (Addable via Provider pattern)                 |
| Design Patterns     | Applies [8 curated Agentic Patterns](docs/ai-patterns/README.md) |
| Streaming           | Server-Sent Events (SSE)                                         |
| RAG                 | 3-stage design: Retrieval → Augmentation → Generation            |
| Quality Evaluation  | Self-Critique Loop + Structured Output (Zod)                     |
| Security            | Hook-Based Safety Guard Rails (Input/Output hooks)               |
| Cost Management     | Budget-Aware Model Routing + LLM Observability                   |

### Infrastructure / CI/CD

| Item              | Details                                         |
| ----------------- | ----------------------------------------------- |
| Local Development | **Docker Compose** (PostgreSQL + API + Web)     |
| CI                | **GitHub Actions** — lint / test / build / E2E  |
| Security Scanning | Trivy (Docker), TruffleHog (secrets), npm audit |
| Deployment        | **AWS** — App Runner or ECS/Fargate + RDS + ECR |
| IaC               | CloudFormation Templates                        |

---

## 📏 Code Quality Tools

A set of automated tools running on commit, and manual execution commands are provided.

### Automated Execution (Git Hooks)

| Tool                        | Timing       | Behavior                                            |
| --------------------------- | ------------ | --------------------------------------------------- |
| **husky** + **lint-staged** | `pre-commit` | Automatically run Prettier + cspell on staged files |
| **commitlint**              | `commit-msg` | Enforces Conventional Commits like `feat:`, `fix:`  |

### Manual Execution

| Tool                  | Command            | Purpose                                        |
| --------------------- | ------------------ | ---------------------------------------------- |
| **cspell**            | `make spell`       | In-code spell check                            |
| **knip**              | `make knip`        | Detect unused files, exports, and dependencies |
| **madge**             | `make circular`    | Detect circular imports                        |
| **depcheck**          | `make deps-check`  | Detect unused dependencies                     |
| **ncu**               | `make deps-update` | Check for dependency package updates           |
| **sort-package-json** | `make sort-pkg`    | Sort keys in package.json                      |
| **Prettier**          | `make format`      | Code formatting                                |

### Batch Execution

```bash
make quality  # Run lint + format-check + spell + knip + circular all at once
```

---

## 🧪 Testing

| Type             | Tool                         | Command                 | Environment   |
| ---------------- | ---------------------------- | ----------------------- | ------------- |
| API Unit Test    | Jest                         | `make test-unit`        | Inside Docker |
| Web Unit Test    | Jest + React Testing Library | `make test-unit`        | Inside Docker |
| Integration Test | Jest + Prisma                | `make test-integration` | Inside Docker |
| E2E Test         | Playwright                   | `make test-e2e`         | Host          |
| Coverage         | Jest --coverage              | `make test-cov`         | Inside Docker |

Includes sample tests:

- `apps/api/src/health/health.controller.spec.ts` — DB connection success/failure test
- `apps/web/src/app/page.test.tsx` — Page rendering test

---

## 🤝 Claude Code Integration

This repository sets `.claude/` configuration for Claude Code as the single source of truth.

### CLAUDE.md

Cross-project rules (TDD required, Docker dev, no console.log, security, etc.).

### Agents (10 Types)

| Category        | Agent                 | Responsibilities                                           |
| --------------- | --------------------- | ---------------------------------------------------------- |
| **Product**     | product-manager       | Requirements definition, MVP strategy, acceptance criteria |
| **Engineering** | solution-architect    | Architecture design, technology selection                  |
|                 | frontend-developer    | Next.js UI implementation                                  |
|                 | backend-developer     | NestJS API implementation, Prisma schema                   |
|                 | ai-engineer           | LLM integration, RAG, AI quality evaluation                |
| **Testing**     | tdd-coach             | TDD cycle coaching, test policy                            |
|                 | qa-reviewer           | Code quality review                                        |
|                 | e2e-tester            | Playwright E2E scenarios                                   |
|                 | security-reviewer     | Security audit, vulnerability check                        |
| **AWS**         | aws-platform-engineer | AWS infrastructure setup and operation                     |

### Skills (28 Types)

<details>
<summary>Common Skills (23 Types)</summary>

| Skill                          | Purpose                              |
| ------------------------------ | ------------------------------------ |
| `tdd-feature-delivery`         | Feature implementation in TDD cycle  |
| `implement-nestjs-api`         | NestJS API endpoint implementation   |
| `implement-nextjs-ui`          | Next.js UI component implementation  |
| `implement-prisma-schema`      | Prisma schema design                 |
| `integrate-llm-feature`        | LLM feature integration              |
| `build-rag-pipeline`           | Construct RAG pipeline               |
| `run-ai-evals`                 | Run AI output quality evaluation     |
| `review-ai-output-quality`     | AI output quality review             |
| `write-api-contract`           | Define API contract (schema)         |
| `generate-ui-spec`             | Generate UI specifications           |
| `setup-docker-dev-environment` | Docker dev environment setup         |
| `manage-prisma-in-docker`      | Operate Prisma inside Docker         |
| `run-tests-in-docker`          | Run tests inside Docker              |
| `e2e-readiness-pipeline`       | Preparation pipeline for E2E testing |
| `setup-pentagi-scan`           | Setup PentAGI security scan          |
| `review-security-with-pentagi` | Security review with PentAGI         |
| `secure-release-pipeline`      | Secure release pipeline              |
| `review-performance`           | Performance review                   |
| `review-release-readiness`     | Check release readiness              |
| `clarify-product-requirements` | Clarify product requirements         |
| `clarify-ai-requirements`      | Clarify AI requirements              |
| `clarify-test-scope`           | Clarify test scope                   |
| `define-mvp`                   | Define MVP                           |

</details>

<details>
<summary>AWS Skills (5 Types)</summary>

| Skill                     | Purpose                       |
| ------------------------- | ----------------------------- |
| `design-aws-architecture` | Design AWS architecture       |
| `deploy-to-aws`           | Execute deployment to AWS     |
| `setup-aws-ci-cd`         | Construct AWS CI/CD pipeline  |
| `configure-aws-secrets`   | Configure AWS Secrets Manager |
| `monitor-on-aws`          | Configure AWS monitoring      |

</details>

---

## 📁 Directory Structure

```
ai-webapp-starter-aws/
├── .claude/                        # Source of truth for Claude Code
│   ├── CLAUDE.md                   #   Cross-project rules
│   ├── agents/                     #   Agent definitions (10 types)
│   │   ├── product/                #     product-manager
│   │   ├── engineering/            #     solution-architect, frontend/backend-developer, ai-engineer
│   │   ├── testing/                #     qa-reviewer, tdd-coach, e2e-tester, security-reviewer
│   │   └── aws/                    #     aws-platform-engineer
│   └── skills/                     #   Skill procedures (28 types)
│       ├── common/                 #     Common skills (23)
│       └── aws/                    #     AWS specific skills (5)
│
├── apps/
│   ├── api/                        # NestJS Backend
│   │   ├── src/
│   │   │   ├── common/             #   HttpExceptionFilter, LoggingInterceptor
│   │   │   ├── health/             #   Healthcheck (with tests)
│   │   │   └── prisma/             #   Prisma service
│   │   ├── prisma/                 #   Schema, migrations, seeding
│   │   ├── Dockerfile              #   For production (multi-stage build)
│   │   └── Dockerfile.dev          #   For development (hot-reload support)
│   └── web/                        # Next.js Frontend
│       ├── src/
│       │   ├── app/                #   App Router pages (with tests)
│       │   └── lib/                #   Type-safe API Client
│       ├── jest.config.ts          #   Jest config
│       ├── Dockerfile              #   For production
│       └── Dockerfile.dev          #   For development
│
├── packages/
│   └── shared/                     # Shared type definitions
│       └── src/index.ts            #   ApiResponse, ChatMessage, TokenUsage, etc.
│
├── tests/
│   └── e2e/                        # Playwright E2E tests
│       └── playwright.config.ts
│
├── docs/                           # Documentation
│   ├── ai-patterns/                #   AI Agent patterns (8 curated types)
│   ├── development-guide.md        #   Development workflow, naming conventions
│   ├── architecture.md             #   System architecture
│   ├── testing-strategy.md         #   Testing pyramid
│   ├── ai-integration.md           #   LLM Integration Guide
│   ├── security.md                 #   Security policies
│   ├── docker-development.md       #   Docker development guide
│   └── aws-deployment.md           #   AWS deployment guide
│
├── infra/
│   └── aws/cloudformation/         # AWS CloudFormation templates
│
├── scripts/
│   ├── setup.sh                    # First-time setup script
│   └── wait-for-it.sh              # TCP port waiting utility
│
├── .github/workflows/
│   ├── ci.yml                      # CI pipeline (lint, test, build, E2E)
│   ├── deploy.yml                  # AWS deployment pipeline
│   └── security-scan.yml           # Security scan
│
├── docker-compose.yml              # Local development environment (PostgreSQL + API + Web)
├── Makefile                        # Dev shortcuts (30+ targets)
├── .prettierrc                     # Prettier config
├── commitlint.config.mjs           # Conventional Commits config
├── cspell.json                     # Spell check dictionary
├── knip.json                       # Unused code detection config
├── tsconfig.base.json              # TypeScript common config
└── turbo.json                      # Turborepo config
```

---

## 📋 Full Command List

### Docker

| Command         | Description                                        |
| --------------- | -------------------------------------------------- |
| `make setup`    | Initial setup (.env, npm install, Prisma generate) |
| `make up`       | Start all services in the background               |
| `make down`     | Stop all services                                  |
| `make restart`  | Restart all services                               |
| `make build`    | Build all services without cache                   |
| `make logs`     | Show all logs                                      |
| `make logs-api` | Show API logs only                                 |
| `make logs-web` | Show Web logs only                                 |
| `make clean`    | Completely remove containers and volumes           |
| `make check`    | Healthcheck                                        |

### Database

| Command            | Description                   |
| ------------------ | ----------------------------- |
| `make db-migrate`  | Run Prisma migration          |
| `make db-generate` | Generate Prisma Client        |
| `make db-seed`     | Insert seed data              |
| `make db-studio`   | Start Prisma Studio (GUI)     |
| `make db-reset`    | Reset DB entirely + migration |

### Testing

| Command                 | Description                    |
| ----------------------- | ------------------------------ |
| `make test`             | All tests (unit + integration) |
| `make test-unit`        | Unit tests                     |
| `make test-integration` | Integration tests              |
| `make test-e2e`         | E2E test (Playwright)          |
| `make test-e2e-ui`      | E2E test (UI mode)             |
| `make test-cov`         | Tests with coverage            |

### Code Quality

| Command             | Description                            |
| ------------------- | -------------------------------------- |
| `make quality`      | **Execute all quality checks at once** |
| `make lint`         | Run ESLint                             |
| `make format`       | Prettier formatter                     |
| `make format-check` | Format check (For CI)                  |
| `make spell`        | Spell check                            |
| `make knip`         | Unused code detection                  |
| `make circular`     | Circular dependency detection          |
| `make deps-check`   | Unused dependencies detection          |
| `make deps-update`  | Check dependency updates               |
| `make sort-pkg`     | Sort package.json                      |

### Shell / Production

| Command                  | Description                       |
| ------------------------ | --------------------------------- |
| `make shell-api`         | Shell connection to API container |
| `make shell-web`         | Shell connection to Web container |
| `make shell-db`          | Connect to DB via psql            |
| `make docker-build-prod` | Build Docker image for production |

---

## 📚 Documents

| Document                                       | Contents                                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Development Guide](docs/development-guide.md) | Dev workflow, TDD cycle, naming conventions, troubleshooting                          |
| [AI Patterns](docs/ai-patterns/README.md)      | Curated 8 patterns (Structured Output, Plan-then-Execute, Budget-Aware Routing, etc.) |
| [Architecture](docs/architecture.md)           | System structure, layer design                                                        |
| [Testing Strategy](docs/testing-strategy.md)   | Testing pyramid, TDD, AI testing policy                                               |
| [AI Integration](docs/ai-integration.md)       | LLM Provider pattern, streaming, RAG                                                  |
| [Docker Dev](docs/docker-development.md)       | Docker Compose operations and Prisma management                                       |
| [Security](docs/security.md)                   | PentAGI ops, OWASP countermeasures, LLM security                                      |
| [AWS Deployment](docs/aws-deployment.md)       | App Runner / ECS, CloudFormation, CI/CD                                               |

---

## 🔧 Environment Variables

Copy `.env.example` to `.env` and edit it. Major variables:

| Variable            | Purpose               | Example                                                |
| ------------------- | --------------------- | ------------------------------------------------------ |
| `DATABASE_URL`      | PostgreSQL connection | `postgresql://postgres:postgres@db:5432/ai_webapp_dev` |
| `JWT_SECRET`        | JWT signing key       | `your-secret-key`                                      |
| `OPENAI_API_KEY`    | OpenAI API Key        | `sk-...`                                               |
| `ANTHROPIC_API_KEY` | Anthropic API Key     | `sk-ant-...`                                           |
| `LLM_PROVIDER`      | LLM Provider to use   | `openai` or `anthropic`                                |
| `LLM_MODEL`         | Model to use          | `gpt-4o`                                               |
| `LLM_MAX_TOKENS`    | Max Tokens            | `4096`                                                 |
| `LLM_TEMPERATURE`   | Temperature           | `0.7`                                                  |

---

## License

MIT
