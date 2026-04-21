#!/bin/bash

set -e

echo "🚀 Starting full DevOps setup..."

############################
# 1. Update system
############################
apt update && apt upgrade -y

############################
# 2. Install basic tools
############################
apt install -y curl wget git unzip apt-transport-https ca-certificates gnupg lsb-release software-properties-common

############################
# 3. Install Docker
############################
echo "🐳 Installing Docker..."

mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

systemctl enable docker
systemctl start docker

############################
# 4. Install Docker Compose (standalone optional)
############################
echo "📦 Installing Docker Compose..."

curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
-o /usr/local/bin/docker-compose

chmod +x /usr/local/bin/docker-compose

############################
# 5. Install kubectl
############################
echo "☸️ Installing kubectl..."

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

############################
# 6. Install k3d
############################
echo "⚡ Installing k3d..."

curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

############################
# 7. Install Helm
############################
echo "📦 Installing Helm..."

curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

############################
# 8. Create K3d Cluster
############################
echo "🚀 Creating k3d cluster..."

k3d cluster create mycluster \
  --agents 1 \
  --servers 1 \
  -p "80:80@loadbalancer" \
  -p "443:443@loadbalancer"

############################
# 9. Setup kubectl context
############################
export KUBECONFIG=$(k3d kubeconfig write mycluster)

############################
# 10. Install cert-manager
############################
echo "🔐 Installing cert-manager..."

kubectl create namespace cert-manager || true

helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --set installCRDs=true

############################
# 11. Wait for cert-manager
############################
echo "⏳ Waiting for cert-manager pods..."

kubectl wait --for=condition=Ready pods \
  --all -n cert-manager \
  --timeout=120s

############################
# 12. Install NGINX Ingress
############################
echo "🌐 Installing NGINX Ingress..."

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

############################
# DONE
############################
echo "✅ Setup Complete!"
echo "Run: kubectl get nodes"
echo "Run: kubectl get pods -A"
