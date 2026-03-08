# Runbook — Kafka Dead Letter Queue (DLQ)

## O que é a DLQ

Mensagens que falharam após todas as tentativas de retry são movidas para o tópico `tracking.events.dlq`. Isso evita que uma mensagem com problema bloqueie o processamento das demais.

## Quando investigar

- Alerta no Grafana: `kafka_dlq_messages_total > 0`
- Notificações não chegando ao cliente após status atualizado no MongoDB

## Listar mensagens na DLQ

```bash
kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic tracking.events.dlq \
  --from-beginning \
  --max-messages 10
```

## Passos para reprocessar

1. **Identificar o motivo da falha** — verificar logs no Kibana pelo `trackingCode` da mensagem
2. **Corrigir o problema raiz** (ex.: Notification Service fora do ar, schema inválido)
3. **Reprocessar** — mover mensagens da DLQ de volta para `tracking.events`:

```bash
kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic tracking.events.dlq \
  --from-beginning | \
kafka-console-producer \
  --bootstrap-server localhost:9092 \
  --topic tracking.events
```

4. **Verificar** — acompanhar no Grafana se as mensagens foram processadas com sucesso

## Descartar mensagens (último recurso)

Somente se as mensagens forem inválidas e não puderem ser reprocessadas:

```bash
# Avançar o offset do consumer group para o final da DLQ
kafka-consumer-groups \
  --bootstrap-server localhost:9092 \
  --group tracking-dlq-group \
  --topic tracking.events.dlq \
  --reset-offsets --to-latest --execute
```
