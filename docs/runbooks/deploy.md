# Runbook — Deploy

## Pré-requisitos

- Acesso ao repositório no GitHub
- Docker instalado
- Acesso ao cluster Kubernetes (produção)

## Deploy via GitHub Actions (automático)

Todo push na branch `main` dispara o pipeline de CI/CD automaticamente:

1. Build e testes
2. Build da imagem Docker
3. Push para o registry
4. Deploy no Kubernetes

Acompanhe em: `GitHub → Actions → CI/CD Pipeline`

## Deploy manual

```bash
# 1. Build da imagem
docker build -t tracking-service:latest .

# 2. Push para o registry
docker tag tracking-service:latest <registry>/tracking-service:latest
docker push <registry>/tracking-service:latest

# 3. Deploy no Kubernetes
kubectl set image deployment/tracking-service \
  tracking-service=<registry>/tracking-service:latest
```

## Rollback

```bash
kubectl rollout undo deployment/tracking-service
```

## Verificar status

```bash
kubectl get pods -l app=tracking-service
kubectl logs -l app=tracking-service --tail=50
```
