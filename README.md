# Async Communication Helm Chart

Helm chart ini digunakan untuk men-deploy aplikasi microservices sederhana yang mendemonstrasikan komunikasi asynchronous menggunakan RabbitMQ di Kubernetes.

Aplikasi terdiri dari:

- **Order Service**: Menerima request order, menyimpannya ke antrian RabbitMQ.
- **Shipping Service**: Mengambil (consume) pesan order dari antrian RabbitMQ untuk diproses.
- **RabbitMQ**: Message broker yang memfasilitasi komunikasi antar service.

## Arsitektur

```mermaid
graph LR
    User[User/Client] -->|POST /order| OrderService[Order Service]
    OrderService -->|Publish Message| RabbitMQ[(RabbitMQ)]
    ShippingService[Shipping Service] -->|Consume Message| RabbitMQ
```

## Prasyarat

Sebelum menginstall chart ini, pastikan Anda telah memiliki:

- Kubernetes Cluster 1.19+ (Minikube, Kind, Docker Desktop, atau OrbStack)
- Helm 3.0+
- `kubectl`

## Instalasi Chart

### 1. Persiapan Istio (Service Mesh)

Chart ini menggunakan Istio Service Mesh. Jika belum terinstall, ikuti langkah berikut:

**1. Download & Install `istioctl`**

```bash
# Download versi terbaru
curl -L https://istio.io/downloadIstio | sh -

# Masuk ke direktori hasil download (sesuaikan version-nya)
cd istio-*

# Tambahkan ke PATH (opsional, untuk sesi terminal ini)
export PATH=$PWD/bin:$PATH

# Kembali ke root project
cd ..
```

**2. Install Istio ke Cluster**

```bash
# Install profil demo (lengkap dengan ingress gateway)
istioctl install --set profile=demo -y

# Aktifkan auto-injection sidecar pada namespace default
kubectl label namespace default istio-injection=enabled --overwrite
```

**3. Verifikasi Instalasi**
Pastikan pod Istio sudah running:

```bash
kubectl get pods -n istio-system
```

### 2. Deploy Aplikasi

Untuk menginstall chart dengan nama release `async-app`:

```bash
helm install async-app .
```

Output yang diharapkan:

```
NAME: async-app
LAST DEPLOYED: ...
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

## Cleanup (Hapus Resource)

Untuk membersihkan semua resource yang telah dibuat:

**1. Hapus Aplikasi**

```bash
helm uninstall async-app
```

**2. Hapus Data Persisten (PVC)**

```bash
kubectl delete pvc -l app=rabbitmq
```

**3. Hapus Istio**

```bash
# Uninstall Istio dari cluster
istioctl uninstall --purge -y

# Hapus namespace istio-system
kubectl delete namespace istio-system

# Hapus label injection dari namespace default
kubectl label namespace default istio-injection-
```

**4. Hapus File Lokal (Opsional)**
Jika Anda mendownload Istio di folder ini:

```bash
rm -rf istio-*
```

## Konfigurasi (Values)

Parameter berikut dapat dikonfigurasi melalui file `values.yaml` atau menggunakan flag `--set`.

### RabbitMQ

| Parameter                               | Deskripsi                        | Default        |
| --------------------------------------- | -------------------------------- | -------------- |
| `rabbitmq.name`                         | Nama resource RabbitMQ           | `rabbitmq`     |
| `rabbitmq.replicas`                     | Jumlah replika pod RabbitMQ      | `1`            |
| `rabbitmq.image.repository`             | Image repository RabbitMQ        | `rabbitmq`     |
| `rabbitmq.image.tag`                    | Tag image RabbitMQ               | `3-management` |
| `rabbitmq.auth.username`                | Username default RabbitMQ        | `guest`        |
| `rabbitmq.auth.password`                | Password default RabbitMQ        | `guest`        |
| `rabbitmq.service.type`                 | Tipe Service untuk Management UI | `NodePort`     |
| `rabbitmq.persistence.storageClassName` | Storage Class PVC                | `local-path`   |
| `rabbitmq.persistence.storage`          | Ukuran disk PVC                  | `1Gi`          |

### Order Service

| Parameter                       | Deskripsi               | Default                              |
| ------------------------------- | ----------------------- | ------------------------------------ |
| `orderService.replicaCount`     | Jumlah replika pod      | `1`                                  |
| `orderService.image.repository` | Image repository        | `ghcr.io/taqiyyaghazi/order-service` |
| `orderService.service.port`     | Port aplikasi container | `3000`                               |
| `orderService.service.nodePort` | Port akses eksternal    | `30000`                              |

### Shipping Service

| Parameter                          | Deskripsi               | Default                                 |
| ---------------------------------- | ----------------------- | --------------------------------------- |
| `shippingService.replicaCount`     | Jumlah replika pod      | `1`                                     |
| `shippingService.image.repository` | Image repository        | `ghcr.io/taqiyyaghazi/shipping-service` |
| `shippingService.service.port`     | Port aplikasi container | `3001`                                  |
| `shippingService.service.nodePort` | Port akses eksternal    | `30001`                                 |

## Akses Aplikasi

Secara default, aplikasi diekspos menggunakan `NodePort` pada port berikut di localhost (jika menggunakan Docker Desktop/OrbStack):

### Via NodePort (Localhost)

- **Order Service**: `http://localhost:30000`
- **Shipping Service**: `http://localhost:30001`
- **RabbitMQ Management UI**: `http://localhost:31672` (Login: `guest` / `guest`)

### Via Istio Ingress Gateway

Anda dapat mengakses melalui gateway (LoadBalancer IP). Cek IP Gateway:

```bash
kubectl get svc istio-ingressgateway -n istio-system
```

Akses endpoint: `http://<EXTERNAL-IP>/order`

## Uji Coba

Anda dapat mengirimkan request order baru untuk menguji aliran data:

1. **Kirim Order (POST)**

   ```bash
   curl -X POST http://localhost:30000/order \
     -H "Content-Type: application/json" \
     -d '{
       "order": {
           "book_name": "Harry Potter",
           "author": "J.K Rowling",
           "buyer": "Fikri Helmi Setiawan",
           "shipping_address": "Jl. Batik Kumeli no 50 Bandung"
       }
   }'
   ```

2. **Verifikasi**
   Cek log pada shipping-service untuk melihat apakah pesan telah diterima:
   ```bash
   kubectl logs -l app=shipping-service
   ```
   Output yang diharapkan:
   ```
   Connected to the queue!
   Order received: {"book_name":"Harry Potter",...}
   ** Will be shipped soon! **
   ```
