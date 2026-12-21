# 🛒 ShopEase Order Service – Podman Live Project

### Containerfile | Podman Compose | Kubernetes Pod YAML

![Podman](https://img.shields.io/badge/Container-Podman-purple?logo=podman)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL_16-blue?logo=postgresql)
![Python](https://img.shields.io/badge/Backend-Python_3.12-yellow?logo=python)
![Nginx](https://img.shields.io/badge/Proxy-Nginx-green?logo=nginx)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes_YAML-blue?logo=kubernetes)
![Platform](https://img.shields.io/badge/Platform-Linux-orange?logo=linux)

---

## 📌 1. Project Overview

ShopEase is a mid-sized e-commerce company that requires a containerized order-tracking application.

The project demonstrates how to build and deploy a multi-container application using **Podman instead of Docker**.

The application consists of three main components:

| Component | Technology | Responsibility |
|---|---|---|
| Gateway | Nginx | Reverse proxy and public entry point |
| API | Python Flask + Gunicorn | REST API for order management |
| Database | PostgreSQL 16 | Stores order information |

### 🎯 Project Objectives

- Build container images using individual Containerfiles.
- Deploy a complete application using Podman.
- Run the application locally using Podman Compose.
- Deploy the same images using Kubernetes Pod YAML.
- Understand container networking and service communication.
- Implement basic container security practices.
- Learn the difference between Compose networking and Pod networking.

---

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

### 🔄 Application Request Flow

1. The client sends an HTTP request to the Nginx gateway.
2. Nginx receives the request and forwards API requests to Flask.
3. Flask processes the request.
4. The API communicates with PostgreSQL.
5. PostgreSQL returns the requested information.
6. The API sends the response back through Nginx.

**Important:** Nginx is the only publicly exposed application component.

---

## 📁 3. Project Directory Structure

```text
shopease-orders/
│
├── app/
│   ├── Containerfile
│   ├── app.py
│   └── requirements.txt
│
├── db/
│   ├── Containerfile
│   └── init.sql
│
├── nginx/
│   ├── Containerfile
│   └── default.conf.template
│
├── compose.yaml
│
└── kube/
    └── order-pod.yaml
```

### 📄 File Descriptions

| Filename | Description |
|---|---|
| `app/Containerfile` | Builds the Python API image |
| `app/app.py` | Implements REST API functionality |
| `app/requirements.txt` | Defines Python dependencies |
| `db/Containerfile` | Builds the PostgreSQL image |
| `db/init.sql` | Database schema and sample order data |
| `nginx/Containerfile` | Builds the Nginx gateway image |
| `nginx/default.conf.template` | Nginx reverse proxy configuration template |
| `compose.yaml` | Defines the local development environment |
| `kube/order-pod.yaml` | Defines the staging Pod deployment |

---

## ⚙️ 4. Prerequisites

Before starting the project, ensure the following tools are available:

- Linux operating system
- Podman 4.x or later
- Podman Compose
- Python 3
- Git
- curl
- PostgreSQL client (optional, for database inspection)

### Required Knowledge

- Linux fundamentals
- Containerization concepts
- Networking fundamentals
- YAML configuration
- Basic Python knowledge
- REST API concepts

---

## 🐳 5. Container Image Building

Each application component has its own Containerfile.

### Images Created

| Image | Version | Purpose |
|---|---|---|
| `localhost/shopease-order-db` | 1.0 | PostgreSQL database |
| `localhost/shopease-order-api` | 1.0 | Flask REST API |
| `localhost/shopease-gateway` | 1.0 | Nginx gateway |

### Containerfile Best Practices

This project demonstrates:

- Pinned base image versions.
- Dependency installation before application file copying.
- Image layer caching.
- Non-root container execution.
- Production WSGI server using Gunicorn.
- Image metadata through labels.
- Runtime configuration through environment variables.
- Nginx template-based configuration.

### 🔐 Security Implementation

The API container runs using a dedicated non-root user.

The database and API are not directly exposed to the host.

---

## 🚀 6. Local Development Using Podman Compose

The local development environment uses `compose.yaml`.

### Services

- **db:** PostgreSQL database.
- **api:** Flask application.
- **gateway:** Nginx reverse proxy.

### Deployment Workflow

1. Navigate to the project directory.
2. Build the application images.
3. Start all application services.
4. Verify container status.
5. Inspect API logs.
6. Test API endpoints.
7. Verify gateway port exposure.
8. Stop the development environment.

### 🌐 Local Application Access

| Service | Access |
|---|---|
| Gateway | `http://localhost:8080` |
| API Health | `http://localhost:8080/api/health` |
| List Orders | `http://localhost:8080/api/orders` |
| Get Order | `http://localhost:8080/api/orders/1` |

### REST API Functionality

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check application and database health |
| GET | `/api/orders` | Retrieve all orders |
| GET | `/api/orders/<id>` | Retrieve a specific order |
| POST | `/api/orders` | Create a new order |
| PATCH | `/api/orders/<id>` | Update order status |

### 📦 Order Lifecycle

The application supports the following order statuses:

1. PLACED
2. PACKED
3. SHIPPED
4. DELIVERED

### Database Sample Records

The database initialization includes sample orders for:

- Asha Rao – Wireless Mouse
- Vikram Shah – Mechanical Keyboard
- Neha Kulkarni – USB-C Hub

---

## ☸️ 7. Staging Deployment Using Kubernetes YAML

The staging environment uses:

**`kube/order-pod.yaml`**

Instead of running individual containers through Compose, all three application containers run inside a single Pod.

### Pod Components

| Container | Responsibility |
|---|---|
| db | PostgreSQL database |
| api | Flask REST API |
| gateway | Nginx reverse proxy |

### Deployment Workflow

1. Use the images built for the development environment.
2. Deploy the Pod using Kubernetes YAML.
3. Verify Pod status.
4. Verify individual container status.
5. Test application health.
6. Retrieve order information.
7. Inspect database records.
8. Apply configuration or image changes.
9. Replace the existing Pod.
10. Remove the staging deployment when finished.

### 🌐 Staging Application Access

| Service | Access |
|---|---|
| Gateway | `http://localhost:8081` |
| API Health | `http://localhost:8081/api/health` |
| List Orders | `http://localhost:8081/api/orders` |

**Note:** The staging environment uses port 8081 so that it can run alongside the development environment.

---

## 🔗 8. Container Networking

One of the most important concepts demonstrated in this project is the difference between Compose networking and Pod networking.

### Compose Networking

Containers communicate using service names.

| Component | Hostname |
|---|---|
| Database | `db` |
| API | `api` |

### Pod Networking

Containers inside the same Pod share a network namespace.

They communicate through localhost.

| Component | Host |
|---|---|
| Database | `127.0.0.1` |
| API | `127.0.0.1` |

### Networking Comparison

| Feature | Podman Compose | Podman Pod |
|---|---|---|
| Communication | Service DNS | Shared localhost |
| Database host | `db` | `127.0.0.1` |
| API host | `api` | `127.0.0.1` |
| Configuration | Environment variables | Environment variables |
| Deployment | Multiple services | Single Pod |

### 💡 Key Learning

The application uses environment variables instead of hard-coded service addresses.

This allows the same container images to run in different environments without rebuilding the application.

---

## 🔐 9. Security Best Practices

The project demonstrates several important container security practices.

### Implemented Security Features

- **Rootless Podman:** Supports running containers without requiring root privileges.
- **Non-root API:** The Flask application runs using a dedicated application user.
- **Limited Exposure:** Only the Nginx gateway publishes a host port.
- **Internal Communication:** API and database services are not directly exposed.
- **Pinned Images:** Uses specific base image versions.
- **Runtime Configuration:** Service addresses are injected through environment variables.
- **Production Server:** Gunicorn is used instead of the Flask development server.

### Security Improvement Opportunities

- Store database credentials in Kubernetes Secrets.
- Use stronger database credentials.
- Add health and readiness checks.
- Apply resource limits.
- Use image vulnerability scanning.
- Implement persistent storage.
- Restrict container capabilities.

---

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


