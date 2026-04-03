# ai-monitoring-postgresql

PostgreSQL for the AI Log Monitoring system. Deploys via Bitnami Helm chart.

## Quick start

```bash
DB_PASSWORD='YourSecurePassword' JWT_SECRET='JWTSecret' ./deployments/install.sh
```

Creates `ai-monitoring-secrets` and installs PostgreSQL. **Run this first** among the four dependency repos.

## Deploy via PR comment

`/deploy aks` or `/deploy openshift` on any PR.

## Required GitHub secrets

- **AKS:** AZURE_CREDENTIALS, AKS_RESOURCE_GROUP, AKS_CLUSTER_NAME
- **OpenShift:** OPENSHIFT_TOKEN, OPENSHIFT_SERVER, OPENSHIFT_PROJECT
- **Both:** DB_PASSWORD, JWT_SECRET
- **Optional:** REDIS_PASSWORD, RABBITMQ_PASSWORD (default to DB_PASSWORD)
