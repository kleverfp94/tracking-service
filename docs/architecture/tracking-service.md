# Arquitetura — Microserviço de Rastreio de Pedidos

## 1. Visão Geral

O **Tracking Service** automatiza o rastreio de pedidos integrando a API da transportadora **Carriers** à plataforma SmartEnvios. O serviço consulta periodicamente a API externa, persiste os eventos de rastreio em MongoDB e propaga atualizações via Kafka para os demais microsserviços interessados.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SmartEnvios Platform                         │
│                                                                     │
│  ┌──────────────┐   HTTP    ┌─────────────────────┐                │
│  │   Scheduler  │ ────────► │  Tracking Service   │                │
│  │    (AWS      │           │                     │                │
│  │ EventBridge) │           │  - Fetch & Persist  │                │
│  └──────────────┘           │  - Publish Events   │                │
│                             └──────────┬──────────┘                │
│                                        │                            │
│                    ┌───────────────────┼───────────────────┐       │
│                    │ HTTP              │ MongoDB            │       │
│                    ▼                  ▼                    │       │
│         ┌──────────────────┐  ┌───────────────┐           │       │
│         │  Carriers API    │  │   tracking_   │           │       │
│         │  (external)      │  │   events DB   │           │       │
│         └──────────────────┘  └───────────────┘           │       │
│                                        │                   │       │
│                                        │ Kafka Publish     │       │
│                                        ▼                   │       │
│                             ┌──────────────────┐           │       │
│                             │  Kafka Topic:    │           │       │
│                             │  tracking.events │           │       │
│                             └────────┬─────────┘           │       │
│                                      │                     │       │
│                    ┌─────────────────┴──────────────┐      │       │
│                    ▼                                ▼      │       │
│         ┌────────────────────┐          ┌───────────────┐  │       │
│         │ Notification Svc   │          │  Dashboard    │  │       │
│         │ (e-mail / SMS /    │          │  (Portal de   │  │       │
│         │  push)             │          │  Rastreamento)│  │       │
│         └────────────────────┘          └───────────────┘  │       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Componentes

### 2.1 Scheduler

| Atributo         | Valor                                                 |
|------------------|-------------------------------------------------------|
| Tecnologia       | **AWS EventBridge** (regra cron)                      |
| Frequência       | Configurável — recomendado 15 min para pedidos ativos |
| Responsabilidade | Disparar o job de consulta no Tracking Service        |

O scheduler aciona o Tracking Service via HTTP para cada lote de códigos de rastreio pendentes (status != "Entregue" e != "Devolvido").

---

### 2.2 Tracking Service

Microserviço TypeScript/NestJS responsável pela orquestração central.

**Responsabilidades:**
- Recuperar do MongoDB os pedidos com rastreio ativo.
- Enfileirar um job BullMQ por `trackingCode` (processamento paralelo).
- Chamar a API da transportadora Carriers para cada código.
- Comparar os eventos retornados com os já armazenados.
- Persistir novos eventos no MongoDB.
- Publicar mensagem no Kafka quando houver atualização.

**Endpoints internos expostos:**

| Método | Path                              | Descrição                                  |
|--------|-----------------------------------|--------------------------------------------|
| `POST` | `/tracking/sync`                  | Dispara sincronização manual de um pedido  |
| `GET`  | `/tracking/:trackingCode`         | Consulta eventos de um código de rastreio  |
| `GET`  | `/tracking/:trackingCode/latest`  | Retorna o evento mais recente              |

---

### 2.3 Integração com API Carriers

**Endpoint externo:**
```
GET http://api.carriers.com.br/client/Carriers/Tracking/{trackingCode}
Authorization: Bearer <JWT>
```

**Exemplo de requisição:**
```bash
curl --request GET \
  --url http://api.carriers.com.br/client/Carriers/Tracking/SM82886187440BM \
  --header 'Authorization: Bearer <token>'
```

**Contrato de resposta esperado (mapeado internamente):**

```json
{
  "trackingCode": "SM82886187440BM",
  "events": [
    {
      "timestamp": "2025-01-20T10:30:00Z",
      "status": "Em trânsito",
      "location": "São Paulo, SP"
    },
    {
      "timestamp": "2025-01-21T14:00:00Z",
      "status": "Entregue",
      "location": "Rio de Janeiro, RJ"
    }
  ]
}
```

**Gestão do token JWT:**
- O token é obtido via endpoint de login da Carriers API.
- Armazenado em cache via `@nestjs/cache-manager` + Redis.
- Renovado automaticamente antes da expiração.

---

### 2.4 Banco de Dados — MongoDB

**Collection:** `tracking_events`

**Schema:**

```json
{
  "trackingCode": "SM82886187440BM",
  "carrier": "Carriers",
  "orderId": "ORD-00123",
  "status": "Entregue",
  "createdAt": "2025-01-19T08:00:00Z",
  "updatedAt": "2025-01-21T14:00:00Z",
  "events": [
    {
      "timestamp": "2025-01-20T10:30:00Z",
      "status": "Em trânsito",
      "location": "São Paulo, SP"
    },
    {
      "timestamp": "2025-01-21T14:00:00Z",
      "status": "Entregue",
      "location": "Rio de Janeiro, RJ"
    }
  ]
}
```

**Índices:**

| Campo          | Tipo    | Justificativa                            |
|----------------|---------|------------------------------------------|
| `trackingCode` | Único   | Chave primária de busca                  |
| `orderId`      | Simples | Correlação com pedidos                   |
| `status`       | Simples | Filtrar pedidos com rastreio ativo        |
| `updatedAt`    | TTL     | Expirar documentos antigos (ex.: 1 ano)  |

**Justificativa NoSQL:**
- Estrutura de eventos é variável por transportadora.
- Alto volume de leituras/escritas de documentos independentes.
- Escala horizontal nativa.

---

### 2.5 Kafka Producer

O Tracking Service publica no tópico `tracking.events` após cada atualização detectada.

**Tópico:** `tracking.events`

**Payload da mensagem:**

```json
{
  "eventId": "uuid-v4",
  "trackingCode": "SM82886187440BM",
  "carrier": "Carriers",
  "orderId": "ORD-00123",
  "previousStatus": "Em trânsito",
  "currentStatus": "Entregue",
  "latestEvent": {
    "timestamp": "2025-01-21T14:00:00Z",
    "status": "Entregue",
    "location": "Rio de Janeiro, RJ"
  },
  "publishedAt": "2025-01-21T14:05:00Z"
}
```

**Configurações recomendadas:**

| Parâmetro     | Valor    |
|---------------|----------|
| `acks`        | `all`    |
| `retries`     | `3`      |
| `partitions`  | `6`      |
| `replication` | `3`      |
| `retention`   | `7 dias` |

---

### 2.6 Kafka Consumers

#### Notification Service
- **Grupo:** `tracking-notification-group`
- **Ação:** Envia e-mail, SMS ou push notification ao cliente com o novo status.
- **Filtro:** Processa apenas eventos com mudança de status relevante (ex.: "Saiu para entrega", "Entregue", "Tentativa de entrega").

#### Dashboard Service
- **Grupo:** `tracking-dashboard-group`
- **Ação:** Atualiza a view em tempo real no portal de rastreamento.
- **Filtro:** Consome todos os eventos para manter o dashboard sincronizado.

---

## 3. Fluxo de Execução

```
1. AWS EventBridge dispara (a cada 15 min)
         │  POST /tracking/sync
         ▼
2. syncAll(): busca no MongoDB os pedidos com status ativo
         │
         ▼
3. Para cada trackingCode → enfileira job no BullMQ (sync-queue)
         │
         ▼
4. Workers BullMQ processam os jobs em paralelo → syncOne(trackingCode):
   a. GET http://api.carriers.com.br/.../Tracking/{code}
   b. Compara eventos retornados com eventos armazenados
   c. Se houver novos eventos:
      - Persiste no MongoDB (upsert)
      - Publica mensagem no Kafka (tracking.events)
         │
         ▼
5. Kafka Consumers processam o evento:
   - Notification Service → notifica o cliente
   - Dashboard Service   → atualiza portal
```

---

## 4. Tratamento de Erros e Resiliência

| Cenário                             | Estratégia                                                        |
|-------------------------------------|-------------------------------------------------------------------|
| API Carriers indisponível           | Retry com backoff exponencial (3 tentativas); log de falha        |
| Token JWT expirado                  | Renovação automática antes da requisição                          |
| Timeout na API externa              | Circuit Breaker (cockatiel); fallback para status anterior        |
| Falha em job BullMQ                 | Retry automático por job; job isolado — não afeta os demais       |
| Falha na publicação Kafka           | Retry; Dead Letter Queue (DLQ) para mensagens não entregues       |
| Falha na escrita MongoDB            | Transação idempotente com `upsert` por `trackingCode`             |

---

## 5. Observabilidade

| Aspecto   | Ferramenta sugerida                                  |
|-----------|------------------------------------------------------|
| Logs      | Winston + ELK Stack (Elasticsearch, Logstash, Kibana)|
| Métricas  | `@willsoto/nestjs-prometheus` + Grafana              |
| Tracing   | OpenTelemetry + Jaeger                               |
| Alertas   | Grafana Alerting ou PagerDuty                        |

**Métricas-chave a monitorar:**
- Taxa de sucesso/falha nas chamadas à API Carriers.
- Latência média de sincronização por código de rastreio.
- Número de pedidos com rastreio ativo.
- Lag dos consumers Kafka.

---

## 6. Stack Tecnológica

| Camada            | Tecnologia                          |
|-------------------|-------------------------------------|
| Linguagem         | TypeScript + Node.js 20             |
| Framework         | NestJS                              |
| Banco de dados    | MongoDB 7 (`@nestjs/mongoose`)      |
| Mensageria        | Apache Kafka (`kafkajs`)            |
| Fila de jobs      | BullMQ (`@nestjs/bullmq`)           |
| Scheduler         | AWS EventBridge                     |
| Resiliência       | `cockatiel` (Circuit Breaker/Retry) |
| Cache de token    | Redis (`@nestjs/cache-manager`)     |
| Containerização   | Docker + Kubernetes                 |
| CI/CD             | GitHub Actions                      |

---

## 7. Estrutura de Módulos do Projeto

```
tracking-service/
├── src/
│   ├── api/                        # Controllers REST
│   │   └── tracking.controller.ts
│   ├── client/                     # HTTP Client → Carriers API
│   │   └── carriers.client.ts
│   ├── config/                     # Configurações (Kafka, MongoDB, Redis)
│   │   ├── kafka.config.ts
│   │   ├── mongo.config.ts
│   │   └── redis.config.ts
│   ├── domain/                     # Interfaces e value objects
│   │   └── tracking-event.model.ts
│   ├── job/                        # Handler do job (acionado pelo EventBridge)
│   │   └── sync.job.ts
│   ├── queue/                      # BullMQ — fila e worker
│   │   ├── sync.queue.ts           # Enfileira jobs por trackingCode
│   │   └── sync.worker.ts          # Processa syncOne() em paralelo
│   ├── kafka/
│   │   └── producer/
│   │       └── tracking.producer.ts
│   ├── repository/                 # Repositórios MongoDB
│   │   └── tracking.repository.ts
│   ├── service/                    # Lógica de negócio
│   │   └── tracking.service.ts
│   ├── app.module.ts
│   └── main.ts
├── test/
├── docs/
├── .env
├── .env.example
├── Dockerfile
├── docker-compose.yml
└── package.json
```

---

## 8. Decisões Arquiteturais (ADRs)

### ADR-001: MongoDB como banco de dados de rastreio
- **Decisão:** Usar MongoDB em vez de banco relacional.
- **Motivo:** Estrutura de eventos varia por transportadora; volume alto de escritas; schema flexível facilita evolução sem migrações.

### ADR-002: Kafka como mecanismo de integração assíncrona
- **Decisão:** Publicar eventos de atualização via Kafka em vez de chamadas HTTP diretas.
- **Motivo:** Desacoplamento entre serviços; tolerância a falhas; possibilidade de replay de eventos; múltiplos consumidores sem impacto no Tracking Service.

### ADR-003: AWS EventBridge como scheduler
- **Decisão:** Usar exclusivamente AWS EventBridge (regra cron) para acionar o Tracking Service.
- **Motivo:** Confiabilidade gerenciada, sem necessidade de manter estado do scheduler na aplicação; integração nativa com o ecossistema AWS.

### ADR-005: BullMQ para processamento paralelo dos jobs de sincronização
- **Decisão:** Usar BullMQ para enfileirar e processar um job por `trackingCode` em paralelo.
- **Motivo:** Evita processamento sequencial (gargalo com alto volume de pedidos); retry isolado por job sem afetar o lote; controle de concorrência para não sobrecarregar a Carriers API; visibilidade via Bull Board.

### ADR-004: Idempotência nas escritas MongoDB
- **Decisão:** Usar `upsert` baseado em `trackingCode` como chave.
- **Motivo:** Garantir que reprocessamentos ou retries não gerem duplicidade de dados.

