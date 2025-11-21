# Deployment

This page tracks the current deployment workflow for Cloud Secrets Manager, including a quick start checklist, Artifact Registry verification, Kubernetes rollout, and troubleshooting tips.

---

## ⚡ Quick Start (Local GKE-on-Docker Desktop)

1. **Authenticate and verify Artifact Registry images**
   ```bash
   gcloud auth login            # first time only
   gcloud config set project cloud-secrets-manager
   gcloud artifacts docker images list \
     europe-west10-docker.pkg.dev/cloud-secrets-manager/docker-images
   ```

2. **Set up Kubernetes namespace + secrets**
   ```bash
   kubectl apply -f infrastructure/kubernetes/k8s/namespace.yaml
   kubectl apply -n cloud-secrets-manager -f infrastructure/kubernetes/k8s/k8s-secrets.yaml
   kubectl create secret docker-registry artifact-registry-secret \
     --docker-server=europe-west10-docker.pkg.dev \
     --docker-username=_json_key \
     --docker-password="$(cat ~/k8s-image-puller-key.json)" \
     --docker-email=k8s-image-puller@cloud-secrets-manager.iam.gserviceaccount.com \
     --namespace=cloud-secrets-manager
   kubectl create secret generic csm-google-service-account \
     --from-file=service-account.json=apps/backend/secret-service/src/main/resources/service-account.json \
     --namespace=cloud-secrets-manager
   ```

3. **Deploy everything**
   ```bash
   kubectl apply -n cloud-secrets-manager -f infrastructure/kubernetes/k8s/
   kubectl get pods -n cloud-secrets-manager
   ```

4. **Troubleshoot**
   ```bash
   kubectl describe pod <pod> -n cloud-secrets-manager  # image pull / secret issues
   kubectl logs <pod> -n cloud-secrets-manager          # Spring Boot / DB schema issues
   ```

---

## Artifact Registry Snapshot (Nov 21, 2025)

- Repository: `europe-west10-docker.pkg.dev/cloud-secrets-manager/docker-images`
- Images: `secret-service:latest`, `audit-service:latest` (verified with `gcloud artifacts docker images list …`)
- Image pull secret: `artifact-registry-secret` (namespace `cloud-secrets-manager`)
- Service account requirements:
  - Artifact Registry Reader for image pulls
  - Separate Google Identity service account (`csm-google-service-account`) mounted into pods at `/app/service-account.json`

---

## Kubernetes Deployment Flow (Detailed)

1. **Namespace + Config Secrets**
   - `namespace.yaml` creates `cloud-secrets-manager`
   - `k8s-secrets.yaml` seeds:
     - `csm-db-secrets` (DB credentials)
     - `csm-app-config` (JWT + AES + Google project settings; AES key must be 32 bytes)
   - Registry secret and Google service account secret created manually (see Quick Start)

2. **Apply Workloads**
   ```bash
   kubectl apply -n cloud-secrets-manager -f infrastructure/kubernetes/k8s/
   ```
   - Deployments: `csm-secret-service`, `csm-audit-service`, `csm-secrets-db`, `csm-audit-db`
   - Services: `csm-secret-service`, `csm-audit-service`, `csm-secrets-db`, `csm-audit-db`
   - Ingress: `csm-api-ingress` (host `secrets.local`)

3. **Rolling Updates**
   ```bash
   kubectl rollout restart deployment \
     csm-secret-service csm-audit-service \
     -n cloud-secrets-manager
   ```

4. **Health Checks**
   ```bash
   kubectl get pods,svc,ingress -n cloud-secrets-manager
   kubectl logs deployment/csm-secret-service -n cloud-secrets-manager
   ```

---

## Troubleshooting Matrix

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `ImagePullBackOff` + `Unauthenticated` | Missing/expired `artifact-registry-secret` | Recreate secret using fresh JSON key |
| `FailedMount csm-google-service-account` | Secret not created after namespace reset | `kubectl create secret generic csm-google-service-account --from-file=...` |
| `Schema-validation: missing table ...` | Databases empty after PVC recreation | Set `SPRING_JPA_HIBERNATE_DDL_AUTO=update` (already in manifests) and redeploy |
| `Encryption key must be exactly 32 bytes` | `AES_KEY` value incorrect | Update `k8s-secrets.yaml` and reapply |

---

## CI/CD Notes

- GitHub Actions workflow builds and pushes both services to Artifact Registry using secrets:
  - `GCP_PROJECT_ID`
  - `GCP_ARTIFACT_REGISTRY_LOCATION`
  - `GCP_ARTIFACT_REGISTRY_KEY` (base64 JSON)
- Deployment step calls Helm charts (`infrastructure/helm/cloud-secrets-manager`) which mirror the raw manifests (namespace, imagePullSecrets, `csm-*` naming).

---

**Last Updated:** November 21, 2025 (Quick Start + troubleshooting refresh)

