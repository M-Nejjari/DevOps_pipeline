# Local stack adaptation
_Exported on 12/15/2025 at 11:25:41 GMT+1 from Cursor (2.2.20)_

---

**User**

@c:\Users\moham\Downloads\README.md 


using this file as source adapt the commands to the use of someone who doesnt have acces to any cloud provider and want to use this stack

---

**Cursor**

Here’s a local-friendly adaptation of that guide so you can use the stack without any cloud provider. Everything runs on your machine (Linux/macOS; on Windows use WSL2).

**What to skip**
- AWS/EKS/eksctl/OIDC/IAM steps.
- Security-group/ELB/public-IP steps.
- Worker-node SSH key steps.

**Local equivalents**
- Kubernetes: use `kind` (lightweight) or `minikube`.
- Docker: Docker Desktop or Docker Engine locally.
- Ingress/NodePorts: expose via `kubectl port-forward` or local NodePort; no cloud firewall edits.

**Setup**
- Docker
  - Linux: `sudo apt update && sudo apt install -y docker.io && sudo usermod -aG docker $USER`
  - macOS/Win: install Docker Desktop; enable Kubernetes if you want the built-in cluster.
- kind (recommended)
  ```bash
  curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
  chmod +x kind
  sudo mv kind /usr/local/bin
  kind create cluster --name bankapp
  ```
  (Or use `minikube start` if you prefer.)
- kubectl
  ```bash
  curl -LO https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
  chmod +x kubectl && sudo mv kubectl /usr/local/bin
  kubectl version --client
  ```
- Jenkins (runs locally)
  ```bash
  sudo apt update -y
  sudo apt install -y fontconfig openjdk-17-jre
  curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc >/dev/null
  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list >/dev/null
  sudo apt update -y && sudo apt install -y jenkins
  # optional: change port to 8081 in /usr/lib/systemd/system/jenkins.service (JENKINS_PORT)
  sudo systemctl daemon-reload && sudo systemctl restart jenkins
  ```
- SonarQube (Docker)
  ```bash
  docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community
  ```
- Trivy
  ```bash
  sudo apt-get install -y wget apt-transport-https gnupg lsb-release
  wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
  echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list
  sudo apt-get update -y && sudo apt-get install -y trivy
  ```

**Argo CD locally (kind/minikube)**
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Available -n argocd deploy/argocd-server --timeout=180s
# Expose UI via port-forward
kubectl port-forward -n argocd svc/argocd-server 8080:443
# Login (default pwd)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --password <pwd> --insecure
```
- Add local cluster to ArgoCD (kube context for kind is usually `kind-bankapp`):
  ```bash
  argocd cluster add kind-bankapp --name local-bankapp
  ```

**CI/CD pipeline local adjustments**
- Jenkins agents can run on the same machine; ensure Docker socket perms:
  ```bash
  sudo chmod 666 /var/run/docker.sock
  ```
- Configure credentials in Jenkins for:
  - GitHub PAT (for checkout/push).
  - Docker Hub (for pushing images) or use local registry (see below).
  - SonarQube token (from local Sonar).
- Configure tools in Jenkins:
  - SonarQube server URL: `http://<your-hostname>:9000`
  - SonarQube scanner installation.
  - Trivy available on PATH.
- Optional local registry (avoids Docker Hub):
  ```bash
  docker run -d -p 5000:5000 --name registry registry:2
  # push/tag example: docker tag bankapp:latest localhost:5000/bankapp:latest && docker push localhost:5000/bankapp:latest
  ```
- In ArgoCD app spec/Helm values, point image to your local registry (e.g., `localhost:5000/bankapp:latest`). If you stick with Docker Hub, use your repo instead of ECR.

**Ingress/Access**
- For services previously using cloud load balancers, use either:
  - `kubectl port-forward svc/<svc> <localPort>:<svcPort>`
  - NodePort on kind/minikube (enable with `kubectl patch svc ... '{"spec":{"type":"NodePort"}}'`)
  - For minikube: `minikube tunnel` for LoadBalancer types.

**Prometheus/Grafana via Helm (local)**
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace prometheus
helm install monitoring prometheus-community/kube-prometheus-stack -n prometheus
# Expose Grafana
kubectl port-forward -n prometheus svc/monitoring-grafana 3000:80
kubectl get secret --namespace prometheus monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo
```
(If you prefer NodePort, patch `svc/monitoring-grafana` and `svc/monitoring-kube-prometheus-alertmanager|prometheus`.)

**App deployment flow locally**
1) Build & test: `mvn test` (or project build) -> SonarQube analysis -> Trivy scan.
2) Build Docker image: `docker build -t localhost:5000/bankapp:latest .`
3) Push to local registry: `docker push localhost:5000/bankapp:latest`
4) ArgoCD app/Helm values reference `localhost:5000/bankapp:latest`.
5) ArgoCD sync deploys to kind/minikube.
6) Access app via port-forward or NodePort (e.g., `kubectl port-forward svc/<app-svc> 8080:80`).

**Email notifications**
- Same Jenkins email setup; use your SMTP (e.g., Gmail app password). No cloud changes needed.

**Cleanup**
- Delete cluster: `kind delete cluster --name bankapp` (or `minikube delete`).
- Stop containers: `docker stop sonarqube registry` (etc.) and `docker rm` if desired.

This preserves the stack (Docker, Jenkins, SonarQube, Trivy, ArgoCD, Helm, Prometheus/Grafana) but runs everything locally with kind/minikube instead of AWS EKS.

```shellscript
  curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
  chmod +x kind
  sudo mv kind /usr/local/bin
  kind create cluster --name bankapp
```

```shellscript
  curl -LO https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
  chmod +x kubectl && sudo mv kubectl /usr/local/bin
  kubectl version --client
```

```shellscript
  sudo apt update -y
  sudo apt install -y fontconfig openjdk-17-jre
  curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc >/dev/null
  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list >/dev/null
  sudo apt update -y && sudo apt install -y jenkins
  # optional: change port to 8081 in /usr/lib/systemd/system/jenkins.service (JENKINS_PORT)
  sudo systemctl daemon-reload && sudo systemctl restart jenkins
```

```shellscript
  docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community
```

```shellscript
  sudo apt-get install -y wget apt-transport-https gnupg lsb-release
  wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
  echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list
  sudo apt-get update -y && sudo apt-get install -y trivy
```

```shellscript
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Available -n argocd deploy/argocd-server --timeout=180s
# Expose UI via port-forward
kubectl port-forward -n argocd svc/argocd-server 8080:443
# Login (default pwd)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --password <pwd> --insecure
```

```shellscript
  argocd cluster add kind-bankapp --name local-bankapp
```

```shellscript
  sudo chmod 666 /var/run/docker.sock
```

```shellscript
  docker run -d -p 5000:5000 --name registry registry:2
  # push/tag example: docker tag bankapp:latest localhost:5000/bankapp:latest && docker push localhost:5000/bankapp:latest
```

```shellscript
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace prometheus
helm install monitoring prometheus-community/kube-prometheus-stack -n prometheus
# Expose Grafana
kubectl port-forward -n prometheus svc/monitoring-grafana 3000:80
kubectl get secret --namespace prometheus monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo
```

---

**User**

i work in a windows environement

---

**Cursor**

Here’s a Windows-friendly, no-cloud setup. The simplest path is to use WSL2 (Ubuntu) plus Docker Desktop. You can also run most pieces directly in Windows, but WSL2 avoids path/perf issues.

## Base Setup (Windows)
- Install WSL2 + Ubuntu: `wsl --install -d Ubuntu`, then reboot.
- Install Docker Desktop for Windows and enable “Use the WSL 2 based engine”. In Settings > Resources > WSL Integration, enable your Ubuntu distro.
- In Ubuntu (WSL2), install essentials:
  ```bash
  sudo apt update
  sudo apt install -y ca-certificates curl gnupg lsb-release
  ```

## Kubernetes locally
- kind (recommended inside WSL2):
  ```bash
  curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
  chmod +x kind && sudo mv kind /usr/local/bin
  kind create cluster --name bankapp
  ```
  (Alternative: minikube in WSL2 with `minikube start --driver=docker`.)
- kubectl:
  ```bash
  curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
  chmod +x kubectl && sudo mv kubectl /usr/local/bin
  kubectl version --client
  ```

## Jenkins (WSL2 Ubuntu)
```bash
sudo apt update -y
sudo apt install -y fontconfig openjdk-17-jre
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc >/dev/null
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list >/dev/null
sudo apt update -y && sudo apt install -y jenkins
# optional: change port in /usr/lib/systemd/system/jenkins.service (JENKINS_PORT=8081)
sudo systemctl daemon-reload && sudo systemctl restart jenkins
```

## SonarQube (Docker, runs on Windows/WSL2 via Docker Desktop)
```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community
```

## Trivy (WSL2 Ubuntu)
```bash
sudo apt-get install -y wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt-get update -y && sudo apt-get install -y trivy
```

## Argo CD (on kind/minikube)
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Available -n argocd deploy/argocd-server --timeout=180s
# Port-forward UI
kubectl port-forward -n argocd svc/argocd-server 8080:443
# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --password <pwd> --insecure
# Add the local cluster (context usually kind-bankapp)
argocd cluster add kind-bankapp --name local-bankapp
```

## Local registry (optional, avoids Docker Hub)
```bash
docker run -d -p 5000:5000 --name registry registry:2
# tag/push
docker build -t localhost:5000/bankapp:latest .
docker push localhost:5000/bankapp:latest
```
Point your manifests/Helm values to `localhost:5000/bankapp:latest`. If you use Docker Hub, use your repo instead.

## Prometheus/Grafana via Helm (WSL2)
```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh && ./get_helm.sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace prometheus
helm install monitoring prometheus-community/kube-prometheus-stack -n prometheus
# Expose Grafana
kubectl port-forward -n prometheus svc/monitoring-grafana 3000:80
kubectl get secret --namespace prometheus monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo
```

## Accessing services
- Jenkins: `http://localhost:8080` (or 8081 if changed).
- SonarQube: `http://localhost:9000`.
- ArgoCD UI: `http://localhost:8080` via port-forward above.
- App: use `kubectl port-forward svc/<svc> 8080:<port>` or change service to NodePort.

## CI/CD tweaks
- Docker socket perms (WSL2):
  ```bash
  sudo chmod 666 /var/run/docker.sock
  ```
- Jenkins credentials: GitHub PAT, Docker Hub (if used), SonarQube token (from local Sonar).
- Trivy and Sonar scanners available in PATH.

## Cleanup
- Delete cluster: `kind delete cluster --name bankapp` (or `minikube delete`).
- Stop/remove containers: `docker stop sonarqube registry && docker rm sonarqube registry`.

This keeps the full stack (Jenkins, SonarQube, Trivy, ArgoCD, Helm, Prometheus/Grafana) running locally on Windows via WSL2 + Docker Desktop—no cloud required.

```shellscript
  sudo apt update
  sudo apt install -y ca-certificates curl gnupg lsb-release
```

```shellscript
  curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
  chmod +x kind && sudo mv kind /usr/local/bin
  kind create cluster --name bankapp
```

```shellscript
  curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
  chmod +x kubectl && sudo mv kubectl /usr/local/bin
  kubectl version --client
```

```shellscript
sudo apt update -y
sudo apt install -y fontconfig openjdk-17-jre
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc >/dev/null
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list >/dev/null
sudo apt update -y && sudo apt install -y jenkins
# optional: change port in /usr/lib/systemd/system/jenkins.service (JENKINS_PORT=8081)
sudo systemctl daemon-reload && sudo systemctl restart jenkins
```

```shellscript
docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community
```

```shellscript
sudo apt-get install -y wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt-get update -y && sudo apt-get install -y trivy
```

```shellscript
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Available -n argocd deploy/argocd-server --timeout=180s
# Port-forward UI
kubectl port-forward -n argocd svc/argocd-server 8080:443
# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
argocd login localhost:8080 --username admin --password <pwd> --insecure
# Add the local cluster (context usually kind-bankapp)
argocd cluster add kind-bankapp --name local-bankapp
```

```shellscript
docker run -d -p 5000:5000 --name registry registry:2
# tag/push
docker build -t localhost:5000/bankapp:latest .
docker push localhost:5000/bankapp:latest
```

```shellscript
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh && ./get_helm.sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace prometheus
helm install monitoring prometheus-community/kube-prometheus-stack -n prometheus
# Expose Grafana
kubectl port-forward -n prometheus svc/monitoring-grafana 3000:80
kubectl get secret --namespace prometheus monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo
```

```shellscript
  sudo chmod 666 /var/run/docker.sock
```

