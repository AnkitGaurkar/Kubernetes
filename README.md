# Kubernetes
# 🚀 EKS + Kubernetes Deployment Project

![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployment-blue)
![AWS](https://img.shields.io/badge/AWS-EKS-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📘 Project Overview
This project demonstrates how to provision an Amazon EKS cluster, install required CLI tools, create Kubernetes namespaces, deploy containerized applications using YAML manifests, and expose services using Kubernetes networking.

---

## 🧰 Tools Used

| Tool | Purpose |
|------|--------|
| AWS CLI | Interact with AWS services |
| eksctl | Create/manage EKS clusters |
| kubectl | Manage Kubernetes resources |
| YAML | Define Kubernetes objects |

---

## ⚙️ Installation Steps

### Install AWS CLI
```bash
curl https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

Configure credentials:
```bash
aws configure
```

---

### Install eksctl
```bash
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

---

### Install kubectl
```bash
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin
kubectl version --client
```

---

## ☁️ Create EKS Cluster

```bash
eksctl create cluster \
--name ankit-cluster \
--region us-east-2 \
--version 1.30 \
--without-nodegroup
```

---

### Add Worker Nodegroup
```bash
eksctl create nodegroup \
--cluster=ankit-cluster \
--region=us-east-2 \
--name=ankit-cluster \
--node-type=t3.small \
--nodes=2 \
--nodes-min=2 \
--nodes-max=2 \
--node-volume-size=20 \
--ssh-access \
--ssh-public-key=aws-key
```

---

### Connect kubectl to Cluster
```bash
aws eks update-kubeconfig --region us-east-2 --name ankit-cluster
kubectl get nodes
```

---

# 📂 Kubernetes YAML Manifests

---

## Namespace
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: nginx-ns
```

Apply:
```bash
kubectl apply -f namespace.yml
```

---

## Pod
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: nginx-ns
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80
```

---

## Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: nginx-ns
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

---

## 🌐 Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: nginx-ns
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
```

Apply:
```bash
kubectl apply -f service.yml
```

Check:
```bash
kubectl get svc -n nginx-ns
```

---

## 🔎 Service Types

| Type | Description |
|------|-------------|
ClusterIP | Internal communication |
NodePort | External access via node IP |
LoadBalancer | Cloud load balancer |

---

## ⏱ Wait for Deployment Ready
```bash
kubectl -n nginx-ns wait --for=condition=Available deployment/nginx-deployment --timeout=60s
```

---

## 📊 Useful Commands

| Command | Description |
|--------|-------------|
kubectl get nodes | List cluster nodes |
kubectl get pods -n nginx-ns | List pods |
kubectl get svc -n nginx-ns | List services |
kubectl delete -f . | Delete all resources |
kubectl describe pod NAME | Debug pod |

---

## 🧹 Delete Cluster
```bash
eksctl delete cluster --region us-east-2 --name ankit-cluster
```

---

## 🧠 Concepts Covered
- Kubernetes Architecture
- EKS Cluster Provisioning
- Nodegroups
- Pods vs Deployments
- Namespaces
- Services
- YAML manifests
- CLI Automation

---

## 🎯 Interview Summary
> Provisioned a production-style Amazon EKS cluster using eksctl, deployed containerized workloads via Kubernetes manifests, and exposed applications using services for networking access.

---

## ⭐ Best Practices
- Validate YAML before deployment  
  ```bash
  kubectl apply -f file.yml --dry-run=client
  ```
- Use Deployments instead of Pods
- Use namespaces for environment isolation
- Use Services for networking abstraction

---

## 🏁 Workflow
```
Provision → Configure → Deploy → Expose → Verify → Destroy
```

---

## 👨‍💻 Author
**Ankit Sunil Gaurkar**

DevOps | AWS | Kubernetes | Linux
