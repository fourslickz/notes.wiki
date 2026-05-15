# Setup K3s + Envoy Gateway

## Arsitektur

```text
Internet
   ↓
Envoy Gateway
   ↓
Gateway API
   ↓
Service
   ↓
Pods
```

---

# 1. Install K3s

Install tanpa Traefik dan tanpa ServiceLB bawaan.

```bash
curl -sfL https://get.k3s.io | sh -s - \
  --disable traefik \
  --disable servicelb
```

---

# 2. Setup kubectl

## Copy kubeconfig

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
```

## Export kubeconfig

```bash
export KUBECONFIG=~/.kube/config
```

## Optional permanen

```bash
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

## Verifikasi

```bash
kubectl get nodes
```

---

# 3. Install Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

## Verifikasi

```bash
helm version
```

---

# 4. Install Gateway API CRD

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.1.0/standard-install.yaml
```

## Verifikasi

```bash
kubectl get crd | grep gateway
```

---

# 5. Install Envoy Gateway

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.4.6 \
  -n envoy-gateway-system \
  --create-namespace
```

## Verifikasi

```bash
kubectl get pods -n envoy-gateway-system
```

---

# 6. Buat GatewayClass

## gatewayclass.yaml

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: envoy
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

## Apply

```bash
kubectl apply -f gatewayclass.yaml
```

## Verifikasi

```bash
kubectl get gatewayclass
```

Harus muncul:

```text
NAME    CONTROLLER                                      ACCEPTED
envoy   gateway.envoyproxy.io/gatewayclass-controller   True
```

---

# 7. Buat Gateway

## gateway.yaml

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main-gateway
spec:
  gatewayClassName: envoy
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
```

## Apply

```bash
kubectl apply -f gateway.yaml
```

## Verifikasi

```bash
kubectl get gateway
```

---

# 8. Cek Envoy Service

```bash
kubectl get svc -A
```

Contoh:

```text
envoy-default-main-gateway-xxxxx   LoadBalancer   103.196.155.38
```

---

# 9. Deploy Sample App

## nginx.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 1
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
          image: nginx
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

## Apply

```bash
kubectl apply -f nginx.yaml
```

---

# 10. Buat HTTPRoute

## route.yaml

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nginx-route
spec:
  parentRefs:
    - name: main-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: nginx
          port: 80
```

## Apply

```bash
kubectl apply -f route.yaml
```

---

# 11. Testing

```bash
curl http://IP-ENVOY
```

Contoh:

```bash
curl http://103.196.155.38
```

Harus muncul:

```text
Welcome to nginx!
```

---

# Verifikasi Resource

## Pods

```bash
kubectl get pods -A
```

## Services

```bash
kubectl get svc -A
```

## Gateway

```bash
kubectl get gateway
```

## HTTPRoute

```bash
kubectl get httproute
```

---

# Penjelasan Komponen

| Komponen | Fungsi |
|---|---|
| K3s | Kubernetes ringan |
| Helm | Package manager Kubernetes |
| Gateway API | Networking modern Kubernetes |
| Envoy Gateway | Reverse proxy / ingress modern |
| GatewayClass | Menghubungkan Gateway dengan controller Envoy |
| Gateway | Entry point traffic |
| HTTPRoute | Routing request ke service |
| Service | Expose pod internal |
| Pod | Container aplikasi |

---

# Flow Request

```text
Internet
   ↓
Envoy Gateway
   ↓
Gateway
   ↓
HTTPRoute
   ↓
Kubernetes Service
   ↓
Pod
```

---

# Next Step Production

Rekomendasi berikutnya:

- HTTPS / TLS
- cert-manager
- Cloudflare
- Multi domain
- Websocket
- gRPC
- Grafana
- Loki
- Prometheus
- ArgoCD

---

# Dokumentasi

- https://k3s.io/
- https://gateway.envoyproxy.io/
- https://gateway-api.sigs.k8s.io/