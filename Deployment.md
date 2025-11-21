# Deployment

## Artifact Registry Snapshot (Nov 21, 2025)

- Registry: `europe-west10-docker.pkg.dev/cloud-secrets-manager/docker-images`
- Images published & referenced: `secret-service:latest`, `audit-service:latest`
- Validation command:
  ```bash
  gcloud artifacts docker images list docker-images \
    --location=europe-west10 --project=cloud-secrets-manager
  ```
  _Run the command from a workstation with the gcloud CLI installed; this repo environment does not bundle gcloud._

## Kubernetes / Helm Deployment

1. Ensure the namespace, registry secret, and config secrets exist (`csm-*` naming) before applying workloads:
   ```bash
   kubectl apply -f infrastructure/kubernetes/k8s/namespace.yaml
   kubectl apply -n cloud-secrets-manager -f infrastructure/kubernetes/k8s/k8s-secrets.yaml
   kubectl create secret docker-registry artifact-registry-secret \
     --docker-server=europe-west10-docker.pkg.dev \
     --docker-username=_json_key \
     --docker-password="$(cat ~/k8s-image-puller-key.json)" \
     --docker-email=k8s-image-puller@cloud-secrets-manager.iam.gserviceaccount.com \
     --namespace=cloud-secrets-manager
   ```

2. Deploy with Helm (uses Artifact Registry images + pull secret). All Kubernetes objects follow the `csm-*` naming convention (`csm-secret-service`, `csm-secrets-db`, etc.) so it is easy to spot them in Docker Desktop’s Kubernetes view:
   ```bash
   helm upgrade --install cloud-secrets-manager ./infrastructure/helm/cloud-secrets-manager \
     --namespace cloud-secrets-manager --create-namespace
   ```

3. Health check / troubleshoot:
   ```bash
   kubectl get pods -n cloud-secrets-manager
   kubectl get svc -n cloud-secrets-manager
   kubectl get ingress -n cloud-secrets-manager
  kubectl describe pod <pod-name> -n cloud-secrets-manager  # image pull or secret issues
   ```

## CI/CD Integration

GitHub Actions already builds the services and can push to Artifact Registry. Add these secrets under **Settings → Secrets and variables → Actions**:

- `GCP_PROJECT_ID`
- `GCP_ARTIFACT_REGISTRY_KEY` (base64 of the JSON key for the Artifact Registry service account)
- `GCP_ARTIFACT_REGISTRY_LOCATION` (e.g., `europe-west10`)

The workflow logs in with the JSON key, builds both Docker images, tags them as  
`$LOCATION-docker.pkg.dev/$PROJECT/docker-images/{secret-service|audit-service}:latest`, and pushes before running Helm.

## Cloud Deployment Options

- **GCP (primary path)**: Artifact Registry + GKE/Docker Desktop (namespace `cloud-secrets-manager`)
- **AWS/Azure**: Bring-your-own registry + EKS/AKS (update `values.yaml` with your registry path)
- **Render/Railway**: Deploy Docker images directly (skip Kubernetes manifests)

See [Deployment Guide](deployment/secrets-manager-setup.md) for deeper steps and troubleshooting.

**Last Updated:** November 21, 2025 (revamped namespace + Artifact Registry instructions)

