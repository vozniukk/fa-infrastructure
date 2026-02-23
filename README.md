# FA Infrastructure

K8s manifests и Docker configurations для развертывания Фазы 1.

## Структура

```
k8s/
├── namespace.yaml                 # K8s namespace who-fa-app
├── secrets/
│   ├── google-oauth-secret.yaml   # Google OAuth2 credentials
│   ├── jwt-secret.yaml            # JWT secret key
│   └── postgres-secret.yaml       # PostgreSQL credentials
├── configmaps/
│   └── app-config.yaml            # Application settings
├── deployments/
│   ├── auth-service.yaml
│   ├── user-service.yaml
│   └── api-gateway.yaml
├── services/
│   ├── auth-service-service.yaml
│   ├── user-service-service.yaml
│   └── api-gateway-service.yaml
└── ingress/
    └── ingress.yaml               # Ingress configuration

sql/
├── schema.sql                     # Database DDL
└── seed-data.sql                  # Initial data

docker-compose.local.yml           # Local development

helm/                              # Helm charts (опционально)
```

## Развертывание локально

```bash
docker-compose -f docker-compose.local.yml up -d
```

## Развертывание на K8s

```bash
# Создать namespace
kubectl apply -f k8s/namespace.yaml

# Создать secrets
kubectl apply -f k8s/secrets/

# Применить конфиги
kubectl apply -f k8s/configmaps/

# Применить deployments
kubectl apply -f k8s/deployments/
kubectl apply -f k8s/services/

# Применить ingress
kubectl apply -f k8s/ingress/

# Проверить статус
kubectl get pods -n who-fa-app
kubectl get svc -n who-fa-app
kubectl get ingress -n who-fa-app
```

## Управление

### Просмотр логов

```bash
kubectl logs -n who-fa-app deployment/fa-auth-service -f
kubectl logs -n who-fa-app deployment/fa-user-service -f
kubectl logs -n who-fa-app deployment/fa-api-gateway -f
```

### Масштабирование

```bash
kubectl scale deployment/fa-auth-service --replicas=3 -n who-fa-app
```

### Редеплой последней версии

```bash
kubectl rollout restart deployment/fa-auth-service -n who-fa-app
```

---

**Дата:** 2026-02-23  
**K8s version:** 1.26+  
**Namespace:** who-fa-app

