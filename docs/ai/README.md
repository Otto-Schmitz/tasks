# Tasks — AI‑Native Developer Task Management

Tasks é uma plataforma de gerenciamento de tasks estilo Trello, porém focada em desenvolvedores e times de produto.

O diferencial é ser **AI‑native**: cada task pode ser consumida por agentes de IA que podem:
- Executar tarefas automaticamente
- Sugerir soluções
- Abrir PRs
- Gerar código, testes e docs
- Atuar como copiloto do dev

Tasks é pensado como backend-first, API-first e automation-first.

---

## Principais Features

- Boards, Lists, Tasks, Labels, Comments
- Permissões e papéis (DEV, REVIEWER, ADMIN)
- Webhooks e Event Bus
- Integração com agentes de IA
- Audit log completo
- API REST versionada
- Observabilidade (metrics + tracing)
- Arquitetura pronta para microservices

---

## Stack

- Java 21
- Spring Boot 3
- PostgreSQL
- JWT Auth
- Maven
- OpenAPI/Swagger
- Docker

---

## Quick Start

### Docker

cp .env.example .env
docker compose up --build

### Local

mvn clean package
java -jar target/tasks.jar
