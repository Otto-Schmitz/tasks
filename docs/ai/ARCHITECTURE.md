# Architecture

Tasks segue Clean Architecture + DDD.

Camadas:

API Layer
Application Layer
Domain Layer
Infrastructure Layer

Separação clara entre domínio e frameworks.

## Event Driven

Todos eventos de domínio são publicados:

TASK_CREATED
TASK_UPDATED
TASK_COMPLETED
COMMENT_ADDED

Publicação via:
- Webhooks
- Kafka/RabbitMQ (opcional)
- MCP Stream

## Escalabilidade

Stateless API
Horizontal scaling
DB connection pooling
Cache layer (Redis opcional)
