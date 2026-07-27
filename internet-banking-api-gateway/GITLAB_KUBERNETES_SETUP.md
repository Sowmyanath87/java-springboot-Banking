# GitLab CI/CD Kubernetes Deployment Setup

## Required GitLab Variables

Go to **Settings** → **CI/CD** → **Variables** and add these:

### 1. Docker Registry Credentials
- `CI_REGISTRY_USER` = Your Docker Hub username
- `CI_REGISTRY_PASSWORD` = Your Docker Hub access token
- `CI_REGISTRY` = `docker.io`

### 2. Kubernetes Configuration (DEV)
- `KUBE_CONFIG_DEV` = Your DEV cluster kubeconfig (base64 encoded)

### 3. Kubernetes Configuration (PROD)
- `KUBE_CONFIG_PROD` = Your PROD cluster kubeconfig (base64 encoded)

### 4. Docker Credentials
- `DOCKER_USERNAME` = Your Docker Hub username
- `DOCKER_PASSWORD` = Your Docker Hub access token

## How to Get Kubeconfig

### From Your Local Machine:

**Windows PowerShell:**
```powershell
# Show kubeconfig content
cat $env:USERPROFILE\.kube\config

# Encode to base64
$content = Get-Content "$env:USERPROFILE\.kube\config" -Raw
$base64 = [Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes($content))
$base64 | Set-Clipboard
# Now paste into GitLab variable
```

**Linux/Mac:**
```bash
# Show kubeconfig
cat ~/.kube/config

# Encode to base64
cat ~/.kube/config | base64 | tr -d '\n' | pbcopy
# macOS - copies to clipboard

cat ~/.kube/config | base64 -w 0
# Linux - prints base64
```

### From Kubernetes Cluster:

**If you have kubectl access:**
```bash
kubectl config view --flatten --raw > kubeconfig.yaml
# Then base64 encode the file
```

## Pipeline Workflow

### Push to `main` branch:
```
Code Push → Build Docker → Push to Registry → Deploy to DEV (manual) → Deploy to PROD (manual)
```

### Manual Deployments:
1. Go to **CI/CD** → **Pipelines**
2. Click on your pipeline
3. Click **Deploy to DEV** button
4. Wait for deployment to complete
5. Click **Deploy to PROD** button (when ready)

### Manual Rollback:
- Click **Rollback-DEV** or **Rollback-PROD** button

## What Each Stage Does

### Build Stage
- Builds Docker image from Dockerfile
- Saves image artifacts for next stages
- Creates multiple image tags

### Push Stage
- Logs in to Docker Hub
- Pushes images to registry
- Tags with commit SHA and short SHA

### Deploy-Dev Stage
- Decodes kubeconfig
- Connects to DEV Kubernetes cluster
- Creates `dev` namespace
- Creates image pull secret
- Deploys/updates internet-banking-user-service
- Waits for pods to be ready
- Shows deployment status

### Deploy-Prod Stage
- Same as DEV but for production namespace

### Rollback Stages
- Undoes previous deployment
- Restores previous version

## Kubernetes Deployment YAML (Optional)

If you want to use explicit deployment YAML instead of kubectl commands:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: internet-banking-user-service
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: internet-banking-user-service
  template:
    metadata:
      labels:
        app: internet-banking-user-service
    spec:
      imagePullSecrets:
      - name: regcred
      containers:
      - name: app
        image: docker.io/sowmyanath/internet-banking-user-service:latest
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "kubernetes"
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 20
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: internet-banking-user-service
  namespace: dev
spec:
  selector:
    app: internet-banking-user-service
  ports:
  - protocol: TCP
    port: 8080
    targetPort: 8080
  type: LoadBalancer
```

## Troubleshooting

### "No valid kubeconfig"
- Verify `KUBE_CONFIG_DEV` is properly base64 encoded
- Test locally: `echo $KUBE_CONFIG_DEV | base64 -d`

### "Unable to connect to cluster"
- Check kubeconfig has correct cluster endpoint
- Verify firewall allows connection from GitLab runners

### "Image pull failed"
- Ensure Docker credentials are correct
- Verify image push stage completed successfully
- Check image exists in registry: `docker pull sowmyanath/internet-banking-user-service:latest`

### "Deployment timeout"
- Check pod logs: `kubectl logs -n dev -l app=internet-banking-user-service`
- Check pod events: `kubectl describe pod -n dev`
- Increase timeout in `.gitlab-ci.yml` if needed

## Testing Locally

```bash
# Build
docker build -t internet-banking-user-service:latest .

# Run
docker run -p 8080:8080 internet-banking-user-service:latest

# Test health endpoint
curl http://localhost:8080/actuator/health
```

## References

- [GitLab CI/CD Kubernetes](https://docs.gitlab.com/ee/ci/environments/kubernetes_deploy/)
- [Kubectl documentation](https://kubernetes.io/docs/reference/kubectl/)
- [Docker credentials in Kubernetes](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)
