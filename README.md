# Flask App on Self-Hosted Kubernetes

## Project Overview
A simple Python Flask REST API containerized using Docker and deployed on a self-hosted Kubernetes cluster set up using kubeadm on an AWS EC2 instance (Amazon Linux, t2.medium). The application is accessible externally via NodePort service on port 30080.

---

## Project Structure

k8s-implementation/
├── app.py               # Flask REST API application
├── requirements.txt     # Python dependencies
├── Dockerfile           # Docker image definition
├── deployment.yaml      # Kubernetes Deployment manifest
├── service.yaml         # Kubernetes Service manifest
└── README.md            # Project documentation

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python Flask | REST API application |
| Docker | Containerization |
| DockerHub | Container image registry |
| kubeadm | Kubernetes cluster setup |
| Kubernetes | Container orchestration |
| Calico | Kubernetes network plugin |
| AWS EC2 | Self-hosted server (t2.medium) |

---

## Prerequisites

- AWS account with EC2 access
- EC2 instance: t2.medium, Amazon Linux 2
- Ports open: 22, 6443, 10250, 30000-32767
- Docker installed on local machine
- DockerHub account
- Git installed on local machine

---

## 1. Application

### app.py
```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/')
def home():
    return jsonify({
        "message": "Hello from Flask on Kubernetes!",
        "status": "running"
    })

@app.route('/health')
def health():
    return jsonify({"status": "healthy"})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### API Endpoints

| Endpoint | Method | Response |
|----------|--------|----------|
| `/` | GET | `{"message": "Hello from Flask on Kubernetes!", "status": "running"}` |
| `/health` | GET | `{"status": "healthy"}` |

---

## 2. Docker Setup

### Dockerfile
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Build the image
```bash
docker build -t aryamolreji/flask-k8s-app:v1 .
```

### Test locally
```bash
docker run -p 5000:5000 aryamolreji/flask-k8s-app:v1
# Visit http://localhost:5000
```

### Push to DockerHub
```bash
docker login
docker push aryamolreji/flask-k8s-app:v1
```

DockerHub: https://hub.docker.com/r/aryamolreji/flask-k8s-app

---

## 3. Kubernetes Cluster Setup

### 3.1 Launch EC2 Instance
- Instance type: **t2.medium** (2 vCPU, 4GB RAM)
- OS: **Amazon Linux 2**
- Authentication: SSH key pair
- Security group inbound rules:

| Port | Purpose |
|------|---------|
| 22 | SSH |
| 6443 | Kubernetes API |
| 10250 | Kubelet |
| 30000-32767 | NodePort range |

### 3.2 SSH into the instance
```bash
chmod 400 Kubeapplicationkey.pem
ssh -i Kubeapplicationkey.pem ec2-user@18.212.48.122
```

### 3.3 Disable swap
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

### 3.4 Load kernel modules
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

### 3.5 Apply sysctl network settings
```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

### 3.6 Install and configure containerd
```bash
sudo yum install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```

### 3.7 Install kubeadm, kubelet, kubectl
```bash
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.29/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.29/rpm/repodata/repomd.xml.key
EOF

sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
sudo systemctl enable --now kubelet
```

### 3.8 Initialize the cluster
```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

### 3.9 Configure kubectl
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 3.10 Install Calico network plugin
```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

### 3.11 Remove control-plane taint (single node)
```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

### 3.12 Verify cluster
```bash
kubectl get nodes
```

Expected output:
NAME                          STATUS   ROLES           AGE   VERSION
ip-172-31-92-8.ec2.internal   Ready    control-plane   5m    v1.29.15

---

## 4. Kubernetes Manifests

### deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
  labels:
    app: flask-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask-app
  template:
    metadata:
      labels:
        app: flask-app
    spec:
      containers:
      - name: flask-app
        image: aryamolreji/flask-k8s-app:v1
        ports:
        - containerPort: 5000
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

### service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: flask-service
spec:
  type: NodePort
  selector:
    app: flask-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 5000
    nodePort: 30080
```

---

## 5. Deployment Steps

### Apply manifests on EC2
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Verify pods
```bash
kubectl get pods
```

Expected output:
NAME                        READY   STATUS    RESTARTS   AGE
flask-app-5d5977684-dx27v   1/1     Running   0          21s
flask-app-5d5977684-vnggr   1/1     Running   0          21s

### Verify services
```bash
kubectl get services
```

Expected output:
NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
flask-service   NodePort    10.97.141.79   <none>        80:30080/TCP   72s
kubernetes      ClusterIP   10.96.0.1      <none>        443/TCP        9m

---

## 6. How to Access the Application

### Via curl
```bash
curl http://18.212.48.122:30080
```

### Via browser
http://18.212.48.122:30080

### Expected response
```json
{
  "message": "Hello from Flask on Kubernetes!",
  "status": "running"
}
```

### Health check endpoint
```bash
curl http://18.212.48.122:30080/health
```

Expected response:
```json
{
  "status": "healthy"
}
```

---

## 7. Basic Security

- SSH key-based authentication is enabled using `Kubeapplicationkey.pem`
- Password authentication is disabled on the server
- Configuration in `/etc/ssh/sshd_config`:
PasswordAuthentication no
PubkeyAuthentication yes

---

## 8. Screenshots

| Screenshot | Command Used |
|------------|-------------|

| Cluster node status | `kubectl get nodes` |(screenshots/kubectl-get-nodes.png)

| Running pods | `kubectl get pods` |(screenshots/kubectl-get-pods.png)

| Services | `kubectl get services` |(screenshots/kubectl-get-services.png)

| Live application | `curl http://18.212.48.122:30080` |(screenshots/curl-output.png)


---

## Author

**Aryamol Reji**  
Cloud & SRE Engineer  
aryamolreji29@gmail.com  
https://linkedin.com/in/aryamol-reji