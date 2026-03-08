# Runbook — Incidentes

## Circuit Breaker aberto (Carriers API indisponível)

**Sintoma:** Alerta no Grafana — `circuit_breaker_state=open`

**Impacto:** Pedidos não estão sendo sincronizados.

**Ação:**
1. Verificar status da Carriers API
2. Checar logs no Kibana: `service:tracking AND level:error`
3. Se API recuperou: circuit breaker fecha automaticamente em 10s
4. Se não recuperou: acionar suporte da transportadora

---

## Jobs acumulando na fila BullMQ

**Sintoma:** Bull Board mostra fila crescendo sem ser processada.

**Ação:**
1. Verificar se os workers estão rodando: `kubectl get pods -l app=tracking-service`
2. Checar logs dos workers: `kubectl logs -l app=tracking-service --tail=100`
3. Se workers travados: reiniciar o pod `kubectl rollout restart deployment/tracking-service`

---

## Lag alto nos consumers Kafka

**Sintoma:** Grafana alerta `kafka_consumer_lag > 1000`

**Impacto:** Notificações e dashboard atrasados.

**Ação:**
1. Verificar saúde dos consumers no Grafana
2. Verificar se Notification Service e Dashboard Service estão rodando
3. Se necessário, aumentar número de réplicas dos consumers

---

## MongoDB com alta latência

**Sintoma:** Histograma `tracking_sync_duration_seconds` com p95 > 2s.

**Ação:**
1. Verificar índices: `trackingCode`, `status`, `updatedAt`
2. Checar conexões ativas no MongoDB Atlas / Compass
3. Verificar se TTL index está funcionando (documentos antigos sendo removidos)
