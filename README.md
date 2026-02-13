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

## Uninstall Chart

Untuk menghapus instalasi:

```bash
helm uninstall async-app
```

Data persisten RabbitMQ (PVC) tidak otomatis terhapus untuk keamanan data. Untuk menghapusnya secara manual:

```bash
kubectl delete pvc -l app=rabbitmq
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

- **Order Service**: `http://localhost:30000`
- **Shipping Service**: `http://localhost:30001`
- **RabbitMQ Management UI**: `http://localhost:31672` (Login: `guest` / `guest`)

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
