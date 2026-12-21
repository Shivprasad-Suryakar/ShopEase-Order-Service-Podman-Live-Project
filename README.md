# 🛒 ShopEase Order Service – Podman Live Project

### Containerfile | Podman Compose | Kubernetes Pod YAML

![Podman](https://img.shields.io/badge/Container-Podman-purple?logo=podman)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL_16-blue?logo=postgresql)
![Python](https://img.shields.io/badge/Backend-Python_3.12-yellow?logo=python)
![Nginx](https://img.shields.io/badge/Proxy-Nginx-green?logo=nginx)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes_YAML-blue?logo=kubernetes)
![Platform](https://img.shields.io/badge/Platform-Linux-orange?logo=linux)

---

## 1. Project Overview

ShopEase is a mid-sized e-commerce company. This project builds and deploys its three-tier order-tracking application using Podman.

| Component | Technology | Role |
|---|---|---|
| gateway | Nginx | Reverse proxy, the only public entry point |
| api | Python Flask + Gunicorn | REST API to create, list and update orders |
| db | PostgreSQL 16 | Stores orders (schema and sample data baked into the image) |

**Why Podman?** The company is moving off Docker because of licensing and security reviews. Podman is daemonless, rootless and understands Kubernetes YAML.

- **Build:** every component has its own Containerfile.
- **Develop:** the full stack runs locally with podman-compose.
- **Stage:** the same images run as a single Pod with `podman kube play`. The same YAML style can later be reused on OpenShift or GKE.


| Component | Technology | Role |
|---|---|---|
| gateway | Nginx | Reverse proxy, the only public entry point |
| api | Python Flask + Gunicorn | REST API to create, list and update orders |
| db | PostgreSQL 16 | Stores orders (schema and sample data baked into the image) |

## 🏗️ 2. Project Architecture

The application follows a three-tier architecture.

```text
                  CLIENT
                    |
                    |
             Host Port :8080
             Host Port :8081
                    |
                    ▼
          ┌──────────────────┐
          │     GATEWAY      │
          │      NGINX       │
          │    Port :80      │
          └────────┬─────────┘
                   |
                   | /api/*
                   ▼
          ┌──────────────────┐
          │       API        │
          │   Flask +        │
          │    Gunicorn      │
          │    Port :5000    │
          └────────┬─────────┘
                   |
                   ▼
          ┌──────────────────┐
          │     DATABASE     │
          │   PostgreSQL 16  │
          │    Port :5432    │
          └──────────────────┘
```

## 3. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | API and database health |
| GET | `/api/orders` | List all orders |
| GET | `/api/orders/<id>` | Get one order |
| POST | `/api/orders` | Create an order |
| PATCH | `/api/orders/<id>` | Update status: `PLACED`, `PACKED`, `SHIPPED`, `DELIVERED` |

## 4. Prerequisites

```bash
podman --version            # 4.x or later
python3 --version
git --version
curl --version
pip install podman-compose  # or: sudo dnf install podman-compose
podman-compose --version
```

## 5. Get the Project

```bash
git clone https://github.com/Shivprasad-Suryakar/shopease-orders.git
cd shopease-orders
```

## 6. Project Structure

```text
shopease-orders/
├── app/
│   ├── Containerfile          # API image (non-root, gunicorn)
│   ├── app.py                 # REST API
│   └── requirements.txt
├── db/
│   ├── Containerfile          # Postgres image with schema baked in
│   └── init.sql
├── nginx/
│   ├── Containerfile          # Gateway image
│   └── default.conf.template  # API_HOST injected at runtime
├── compose.yaml               # Local dev with podman-compose
└── kube/
    └── order-pod.yaml         # Staging pod for podman kube play
```

## 7. Part 1 – Build Container Images

Run from the project root:

```bash
podman build -t localhost/shopease-order-db:1.0  ./db
podman build -t localhost/shopease-order-api:1.0 ./app
podman build -t localhost/shopease-gateway:1.0   ./nginx
podman images | grep shopease
podman image inspect localhost/shopease-order-api:1.0 --format '{{.Config.User}}'
```

Expected output of the last command is `1001`, which confirms the API image runs as a non-root user.

## 8. Part 2 – Deploy Using Podman Compose

```bash
podman-compose up -d --build
podman-compose ps
podman-compose logs db
podman-compose logs api
podman-compose logs gateway
```

Allow about 10 seconds for PostgreSQL to initialize on first start.

### 8.1 Test the API

```bash
# Health check
curl http://localhost:8080/api/health

# All orders, then one order
curl http://localhost:8080/api/orders
curl http://localhost:8080/api/orders/1

# Create an order (returns HTTP 201)
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"customer":"Rahul Mehta","item":"Laptop Stand","quantity":1}'

# Update order status
curl -X PATCH http://localhost:8080/api/orders/4 \
  -H "Content-Type: application/json" \
  -d '{"status":"SHIPPED"}'
```

Expected health response:

```json
{"database": "connected", "status": "ok"}
```

### 8.2 Verify Port Exposure

```bash
podman port shopease-gateway   # 80/tcp -> 0.0.0.0:8080
podman port shopease-api       # nothing: API is internal only
```

### 8.3 Stop the Development Environment

```bash
podman-compose down
```

## 9. Part 3 – Deploy Using Kubernetes Pod YAML

Staging uses the same images built in Part 1.

```bash
podman kube play kube/order-pod.yaml
podman pod ps
podman ps --pod --filter pod=shopease-orders
curl http://localhost:8081/api/health
curl http://localhost:8081/api/orders
```

### 9.1 Logs and Database Access

Container names follow the pattern `<pod>-<container>`.

```bash
podman logs shopease-orders-db
podman logs shopease-orders-api
podman logs shopease-orders-gateway
podman exec -it shopease-orders-db psql -U shopease -d orders -c "SELECT * FROM orders;"
```

### 9.2 Roll Out Changes and Remove

```bash
podman kube play --replace kube/order-pod.yaml
podman kube down kube/order-pod.yaml
```

## 10. Part 4 (Bonus) – Generate Kubernetes YAML

```bash
podman kube play kube/order-pod.yaml
podman kube generate shopease-orders -s -f generated-pod.yaml
diff kube/order-pod.yaml generated-pod.yaml   # note the extra fields Podman adds
podman kube down kube/order-pod.yaml
```

## 11. Key Concepts

### Networking

| | podman-compose | Pod YAML |
|---|---|---|
| How containers find each other | Service name DNS | Shared localhost |
| `DB_HOST` | `db` | `127.0.0.1` |
| `API_HOST` | `api` | `127.0.0.1` |

This is why service addresses are read from environment variables instead of being hard-coded.

### Containerfile Best Practices and Security

- Pinned base image tags and dependency layer caching.
- Non-root `USER` for the API and a production server (Gunicorn).
- Labels, and runtime configuration through Nginx templates.
- Only the gateway publishes a port; the API and database are not exposed to the host.


## 🔄 10. Development-to-Staging Workflow

The same container images are reused in both environments.

```text
       APPLICATION SOURCE
                |
                ▼
       CONTAINERFILE BUILD
                |
                ▼
        PODMAN IMAGES
                |
                ▼
       ┌─────────────────┐
       │  DEVELOPMENT    │
       │  PODMAN COMPOSE │
       │  Port: 8080     │
       └────────┬────────┘
                |
                | Same Images
                ▼
       ┌─────────────────┐
       │     STAGING     │
       │   PODMAN KUBE   │
       │   Port: 8081    │
       └────────┬────────┘
                |
                ▼
         APPLICATION TESTING
```

### Why This Approach?

- Reduces environment inconsistencies.
- Avoids unnecessary image rebuilding.
- Makes application promotion easier.
- Separates application images from environment configuration.
- Introduces Kubernetes-compatible deployment workflows.

---

## 🧪 11. Additional Podman Features

### Kubernetes YAML Generation

The project also explores generating Kubernetes-style YAML from an existing Pod.

This helps developers understand the relationship between running Podman containers and Kubernetes configuration.

### YAML Comparison

The generated configuration can be compared with the original Pod YAML to understand additional fields introduced by Podman.

---

## 📚 12. Hands-on Exercises

The following exercises can be completed to extend the project.

### Exercise 1: Order Filtering

Add the ability to filter orders based on their status.

- Introduce a status query parameter.
- Test filtering for shipped orders.
- Rebuild the API image with version 1.1.
- Deploy the updated image.

### Exercise 2: Kubernetes Secrets

Improve database credential management.

- Create a Kubernetes Secret.
- Store the database password securely.
- Reference the Secret from the Pod configuration.

### Exercise 3: Readiness Probe

Implement an application readiness check.

- Configure a readiness probe.
- Use the API health endpoint.
- Verify application readiness.

### Exercise 4: Systemd Integration

Configure automatic application startup.

- Explore Podman Quadlet.
- Create a `.kube` configuration.
- Configure the application as a systemd-managed service.
- Verify startup after reboot.

---

## ⚠️ 13. Limitations and Future Improvements

### Current Limitations

- No persistent database volume is configured.
- Database data can be lost when containers are removed.
- Database credentials are defined through environment variables.
- No automated monitoring is configured.
- No centralized logging is configured.
- No automated image vulnerability scanning is included.

### Future Enhancements

- Add persistent PostgreSQL storage.
- Implement Kubernetes Secrets.
- Integrate Prometheus and Grafana.
- Implement centralized logging.
- Add automated CI/CD pipelines.
- Introduce container image scanning.
- Add application readiness and liveness checks.
- Deploy the application to OpenShift or GKE.

---

## 🎓 14. Key Learning Outcomes

After completing this project, learners should understand:

- How to create container images using Containerfiles.
- How to build and manage images using Podman.
- How to deploy multi-container applications using Podman Compose.
- How to deploy applications using Kubernetes Pod YAML.
- How containers communicate in different networking environments.
- How to implement non-root container execution.
- How to expose services securely.
- How to reuse container images across environments.
- How Podman integrates with Kubernetes-compatible workflows.
- How to extend containerized applications with persistent storage and secrets.

---

## 🏁 15. Conclusion

The ShopEase Order Service project demonstrates a practical approach to containerizing and deploying a multi-tier e-commerce application using Podman.

It covers the complete workflow from image building to local development and staging deployment.

By using the same container images with different runtime configurations, the project demonstrates an effective approach to environment consistency and application portability.

**This project provides hands-on experience with modern container technologies, Linux administration, application networking, security practices, and Kubernetes-compatible deployment workflows.**

---

## 👨‍💻 Project Information

**Project Name:** ShopEase Order Service – Podman Live Project

**Technologies Used:**
- Podman
- Podman Compose
- Kubernetes YAML
- Python
- Flask
- Gunicorn
- PostgreSQL 16
- Nginx
- Linux

**Project Type:** Containerization and Deployment

**Environment:** Local Development and Staging

---

⭐ **If you find this project useful, consider starring the repository!**

