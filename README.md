# Argo CD + GitOps Demo (Codespaces)

Este repositório contém um exemplo prático e funcional para demonstrar GitOps usando Argo CD em um ambiente GitHub Codespaces.

## Como usar em aula

1. Abra o repositório no GitHub
2. Clique em Code → Codespaces → Create codespace
3. Aguarde o ambiente subir

## Passos no terminal

### Instalar kubectl e Minikube

```bash
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
chmod +x minikube
sudo mv minikube /usr/local/bin/
```

### Subir o cluster

```bash
minikube start --driver=docker
kubectl get nodes
```

### Instalar o Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Acessar o dashboard

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Usuário: admin  
Senha:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## Demonstração GitOps

1. Crie uma Application no Argo CD apontando para este repositório
2. Path: k8s
3. Altere replicas no deployment.yaml
4. Commit no Git
5. Observe OutOfSync → Sync → Healthy