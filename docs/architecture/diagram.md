# Diagrama de Arquitetura — Tracking Service

> Diagrama interativo: [Whimsical](https://whimsical.com/FSSrN1VR1MRnjnk2xg8ZeY)

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                  SmartEnvios Platform                                   │
│                                                                                         │
│  ┌─────────────────────┐                                                                │
│  │   AWS EventBridge   │                                                                │
│  │  cron · 15 min      │                                                                │
│  └──────────┬──────────┘                                                                │
│             │ POST /tracking/sync                                                        │
│             ▼                                                                           │
│  ┌──────────────────────────────────────────────────────────────────┐                  │
│  │                  Tracking Service  (NestJS + TypeScript)         │                  │
│  │                                                                  │                  │
│  │  ┌─────────────────┐     ┌──────────────────────────────────┐   │                  │
│  │  │    REST API      │     │         Service Layer            │   │                  │
│  │  │                 │────►│   syncAll()  ──►  syncOne()       │   │                  │
│  │  │ POST /sync      │     └──────────────────┬───────────────┘   │                  │
│  │  │ GET  /:code     │                        │                   │                  │
│  │  │ GET  /:code/    │                        │ enfileira job      │                  │
│  │  │       latest    │                        ▼                   │                  │
│  │  └─────────────────┘     ┌──────────────────────────────────┐   │                  │
│  │                          │       BullMQ · sync-queue         │   │                  │
│  │                          │                                  │   │                  │
│  │                          │  sync-queue ──► Workers           │   │                  │
│  │                          │               (paralelo)          │   │                  │
│  │                          └──────────────────┬───────────────┘   │                  │
│  │                                             │ syncOne()         │                  │
│  │                                             ▼                   │                  │
│  │                          ┌──────────────────────────────────┐   │                  │
│  │  ┌──────────────────┐    │      Carriers HTTP Client         │   │                  │
│  │  │      Redis       │◄──►│   cockatiel · Circuit Breaker     │   │                  │
│  │  │  JWT Token Cache │    │   Retry · Timeout                 │   │                  │
│  │  └──────────────────┘    └──────────────┬───────────────────┘   │                  │
│  │                                         │ Bearer JWT             │                  │
│  └─────────────────────────────────────────┼──────────────────────-┘                  │
│                                            │                                           │
│              ┌─────────────────────────────┼──────────────────────┐                   │
│              │                             │                       │                   │
│              │ upsert                      │ GET /Tracking/{code}  │                   │
│              ▼                             ▼                       ▼ (externo)         │
│  ┌───────────────────────┐    ┌────────────────────────┐  ┌──────────────────┐        │
│  │      MongoDB 7        │    │      Kafka Producer     │  │   Carriers API   │        │
│  │  tracking_events      │    │   acks=all · retries=3  │  │ api.carriers.    │        │
│  │  upsert trackingCode  │    └────────────┬───────────-┘  │   com.br         │        │
│  └───────────────────────┘                 │               └──────────────────┘        │
│                                            │ publica evento                            │
│                              ┌─────────────▼───────────────┐                          │
│                              │        Apache Kafka          │                          │
│                              │   tópico: tracking.events    │                          │
│                              │   6 partições · retenção 7d  │                          │
│                              │                              │                          │
│                              │   DLQ (falha → retry) ···►  │                          │
│                              └──────────────┬──────────────┘                          │
│                                             │                                          │
│                    ┌────────────────────────┴────────────────────────┐                │
│                    │                                                  │                │
│                    ▼                                                  ▼                │
│       ┌────────────────────────┐                      ┌──────────────────────────┐    │
│       │   Notification Service │                      │    Dashboard Service      │    │
│       │   e-mail · SMS · push  │                      │   Portal de Rastreamento  │    │
│       │   grupo: notification  │                      │   grupo: dashboard        │    │
│       └────────────────────────┘                      └──────────────────────────┘    │
│                                                                                        │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐  │
│  │  Observabilidade                                                                │  │
│  │  Winston + ELK Stack · · · Prometheus + Grafana · · · OpenTelemetry + Jaeger   │  │
│  └─────────────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```
