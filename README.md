# Tracking Service

Microserviço responsável pelo rastreio automático de pedidos na plataforma **SmartEnvios**. Integra a API da transportadora Carriers, persiste eventos de rastreio no MongoDB e propaga atualizações via Kafka para os demais serviços.

## Visão Geral

```
AWS EventBridge (cron)
        │
        ▼
Tracking Service (NestJS)
        ├── BullMQ → Workers paralelos → Carriers API
        ├── MongoDB (persistência)
        └── Kafka → Notification Service / Dashboard Service
```

## Pré-requisitos

- Node.js 20+
- Docker + Docker Compose

## Como rodar localmente

```bash
# 1. Clone o repositório
git clone https://github.com/<seu-usuario>/tracking-service.git
cd tracking-service

# 2. Instale as dependências
npm install

# 3. Configure as variáveis de ambiente
cp .env.example .env

# 4. Suba a infraestrutura local (MongoDB, Kafka, Redis)
docker-compose up -d

# 5. Inicie o serviço
npm run start:dev
```

## Variáveis de Ambiente

| Variável                  | Descrição                        | Exemplo                              |
|---------------------------|----------------------------------|--------------------------------------|
| `PORT`                    | Porta do servidor HTTP           | `3000`                               |
| `MONGO_URI`               | URI de conexão do MongoDB        | `mongodb://localhost:27017/tracking` |
| `KAFKA_BROKERS`           | Brokers Kafka                    | `localhost:9092`                     |
| `REDIS_URL`               | URL do Redis                     | `redis://localhost:6379`             |
| `CARRIERS_API_URL`        | URL base da Carriers API         | `http://api.carriers.com.br`         |
| `CARRIERS_API_USER`       | Usuário para autenticação        | `user@smartenvios.com`               |
| `CARRIERS_API_PASSWORD`   | Senha para autenticação          | `secret`                             |
| `BULLMQ_CONCURRENCY`      | Workers paralelos do BullMQ      | `10`                                 |

> Veja o arquivo [`.env.example`](.env.example) para todos os valores.

## Endpoints

| Método | Path                              | Descrição                                 |
|--------|-----------------------------------|-------------------------------------------|
| `POST` | `/tracking/sync`                  | Dispara sincronização manual de um pedido |
| `GET`  | `/tracking/:trackingCode`         | Consulta eventos de um código de rastreio |
| `GET`  | `/tracking/:trackingCode/latest`  | Retorna o evento mais recente             |

Documentação interativa (Swagger): `http://localhost:3000/api/docs`

## Testes

```bash
# Unitários
npm run test

# E2E
npm run test:e2e

# Cobertura
npm run test:cov
```

## Documentação

- [Arquitetura](docs/architecture/tracking-service.md) — visão geral, componentes, ADRs
- [Diagrama de Arquitetura](docs/architecture/diagram.md) — diagrama Mermaid
- [Runbook — Deploy](docs/runbooks/deploy.md)
- [Runbook — Incidentes](docs/runbooks/incidents.md)
- [Runbook — Kafka DLQ](docs/runbooks/kafka-dlq.md)

## Stack

| Camada          | Tecnologia                          |
|-----------------|-------------------------------------|
| Framework       | NestJS + TypeScript + Node.js 20    |
| Banco de dados  | MongoDB 7                           |
| Mensageria      | Apache Kafka (kafkajs)              |
| Fila de jobs    | BullMQ                              |
| Scheduler       | AWS EventBridge                     |
| Resiliência     | cockatiel (Circuit Breaker / Retry) |
| Cache           | Redis                               |
| Containerização | Docker + Kubernetes                 |
| CI/CD           | GitHub Actions                      |
