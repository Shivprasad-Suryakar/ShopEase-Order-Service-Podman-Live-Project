ShopEase Order Service
Podman Live Project: Containerfile, podman-compose and Pod YAML
1. Industry Scenario
ShopEase is a mid-sized e-commerce company. Its order-tracking service has three
components:
Component
Technology
Role
gateway
Nginx
Stores orders (schema and sample data baked into the
image)
Reverse proxy, the only public entry point
api
Python Flask + Gunicorn
REST API to create, list and update orders
db
PostgreSQL 16
The company is moving off Docker because of licensing and security reviews. The platform
team chose Podman because it is daemonless and rootless, and it understands Kubernetes
YAML. Their workflow is:
• Build: every component has its own Containerfile.
• Develop: developers run the full stack locally with podman-compose (compose.yaml).
• Stage: the same images run as a single Pod from Kubernetes YAML with podman kube
play. The same YAML style is later reused on OpenShift or GKE.
Architecture
          host :8080 (compose)  /  host :8081 (pod)
                         │
                  ┌──────▼──────┐
                  │   gateway   │  nginx
                  └──────┬──────┘
                         │ /api/*
                  ┌──────▼──────┐
                  │     api     │  flask :5000
                  └──────┬──────┘
                         │
                  ┌──────▼──────┐
                  │     db      │  postgres :5432
                  └─────────────┘
Project Structure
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
Page 1
ShopEase Order Service – Podman Live Project
Prerequisites
podman --version            # 4.x or later
pip install podman-compose  # or: sudo dnf install podman-compose
2. Source Files
Create the folders and files below exactly as shown.
API service
app/app.py
import os
import psycopg2
import psycopg2.extras
from flask import Flask, jsonify, request
app = Flask(__name__)
DB_CONFIG = {
    "host": os.getenv("DB_HOST", "127.0.0.1"),
    "port": int(os.getenv("DB_PORT", "5432")),
    "dbname": os.getenv("DB_NAME", "orders"),
    "user": os.getenv("DB_USER", "shopease"),
    "password": os.getenv("DB_PASSWORD", "shopease123"),
}
def get_conn():
    return psycopg2.connect(**DB_CONFIG)
@app.get("/api/health")
def health():
    try:
        with get_conn() as conn, conn.cursor() as cur:
            cur.execute("SELECT 1")
        return jsonify(status="ok", database="connected")
    except Exception as exc:
        return jsonify(status="degraded", database=str(exc)), 503
@app.get("/api/orders")
def list_orders():
    with get_conn() as conn, conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute("SELECT id, customer, item, quantity, status FROM orders ORDER BY id")
        return jsonify(cur.fetchall())
@app.get("/api/orders/<int:order_id>")
def get_order(order_id):
    with get_conn() as conn, conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute("SELECT id, customer, item, quantity, status FROM orders WHERE id = %s", (order_id,))
        row = cur.fetchone()
    if row is None:
        return jsonify(error="order not found"), 404
    return jsonify(row)
@app.post("/api/orders")
def create_order():
    data = request.get_json(silent=True) or {}
    missing = [f for f in ("customer", "item", "quantity") if f not in data]
    if missing:
        return jsonify(error=f"missing fields: {', '.join(missing)}"), 400
    with get_conn() as conn, conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
Page 2
ShopEase Order Service – Podman Live Project
        cur.execute(
            "INSERT INTO orders (customer, item, quantity) VALUES (%s, %s, %s) "
            "RETURNING id, customer, item, quantity, status",
            (data["customer"], data["item"], int(data["quantity"])),
        )
        return jsonify(cur.fetchone()), 201
@app.patch("/api/orders/<int:order_id>")
def update_status(order_id):
    status = (request.get_json(silent=True) or {}).get("status")
    if status not in ("PLACED", "PACKED", "SHIPPED", "DELIVERED"):
        return jsonify(error="status must be PLACED, PACKED, SHIPPED or DELIVERED"), 400
    with get_conn() as conn, conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
        cur.execute(
            "UPDATE orders SET status = %s WHERE id = %s "
            "RETURNING id, customer, item, quantity, status",
            (status, order_id),
        )
        row = cur.fetchone()
    if row is None:
        return jsonify(error="order not found"), 404
    return jsonify(row)
app/requirements.txt
flask==3.0.3
gunicorn==22.0.0
psycopg2-binary==2.9.9
app/Containerfile
# ---------- Order API image ---------
FROM docker.io/library/python:3.12-slim
LABEL maintainer="platform-team@shopease.example" \
      app="shopease-order-api" \
      version="1.0"
WORKDIR /app
# Install dependencies first to use layer caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
# Run as a non-root user (security best practice)
RUN useradd --uid 1001 --no-create-home appuser
USER 1001
EXPOSE 5000
# Production WSGI server instead of Flask dev server
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
Database
db/init.sql
CREATE TABLE IF NOT EXISTS orders (
    id         SERIAL PRIMARY KEY,
    customer   VARCHAR(100) NOT NULL,
    item       VARCHAR(100) NOT NULL,
    quantity   INTEGER      NOT NULL CHECK (quantity > 0),
    status     VARCHAR(20)  NOT NULL DEFAULT 'PLACED',
    created_at TIMESTAMP    NOT NULL DEFAULT NOW()
);
Page 3
ShopEase Order Service – Podman Live Project
INSERT INTO orders (customer, item, quantity, status) VALUES
  ('Asha Rao',      'Wireless Mouse',      2, 'SHIPPED'),
  ('Vikram Shah',   'Mechanical Keyboard', 1, 'PACKED'),
  ('Neha Kulkarni', 'USB-C Hub',           3, 'PLACED');
db/Containerfile
# ---------- Database image with schema + seed data baked in ---------
FROM docker.io/library/postgres:16-alpine
LABEL app="shopease-order-db" version="1.0"
# Any .sql file here runs automatically on first start
COPY init.sql /docker-entrypoint-initdb.d/01-init.sql
EXPOSE 5432
Gateway
nginx/default.conf.template
# API_HOST is injected at container start:
#   compose  -> "api"        (service name DNS)
#   pod YAML -> "127.0.0.1"  (containers share localhost)
upstream order_api {
    server ${API_HOST}:5000;
}
server {
    listen 80;
    server_name _;
    location / {
        default_type text/plain;
        return 200 "ShopEase Order Service - try /api/orders\n";
    }
    location /api/ {
        proxy_pass         http://order_api;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_read_timeout 30s;
    }
}
nginx/Containerfile
# ---------- Reverse proxy / gateway image ---------
FROM docker.io/library/nginx:1.27-alpine
LABEL app="shopease-gateway" version="1.0"
# nginx image renders /etc/nginx/templates/*.template with envsubst at startup
COPY default.conf.template /etc/nginx/templates/default.conf.template
EXPOSE 80
Compose file (development)
compose.yaml
# Local development stack - run with: podman-compose up -d --build
services:
  db:
    build: ./db
    image: localhost/shopease-order-db:1.0
    container_name: shopease-db
    environment:
Page 4
ShopEase Order Service – Podman Live Project
      POSTGRES_DB: orders
      POSTGRES_USER: shopease
      POSTGRES_PASSWORD: shopease123
  api:
    build: ./app
    image: localhost/shopease-order-api:1.0
    container_name: shopease-api
    environment:
      DB_HOST: db            # compose service name
      DB_NAME: orders
      DB_USER: shopease
      DB_PASSWORD: shopease123
    depends_on:
      - db
    restart: on-failure
  gateway:
    build: ./nginx
    image: localhost/shopease-gateway:1.0
    container_name: shopease-gateway
    environment:
      API_HOST: api          # compose service name
    ports:
      - "8080:80"
    depends_on:
      - api
Pod YAML (staging)
kube/order-pod.yaml
# Staging deployment - run with: podman kube play kube/order-pod.yaml
# Uses the SAME images built by podman-compose / podman build.
apiVersion: v1
kind: Pod
metadata:
  name: shopease-orders
  labels:
    app: shopease-orders
    env: staging
spec:
  restartPolicy: OnFailure
  containers:
    - name: db
      image: localhost/shopease-order-db:1.0
      env:
        - name: POSTGRES_DB
          value: orders
        - name: POSTGRES_USER
          value: shopease
        - name: POSTGRES_PASSWORD
          value: shopease123
    - name: api
      image: localhost/shopease-order-api:1.0
      env:
        - name: DB_HOST
          value: 127.0.0.1   # same pod = shared localhost
        - name: DB_NAME
          value: orders
        - name: DB_USER
          value: shopease
        - name: DB_PASSWORD
          value: shopease123
    - name: gateway
      image: localhost/shopease-gateway:1.0
Page 5
ShopEase Order Service – Podman Live Project
      env:
        - name: API_HOST
          value: 127.0.0.1   # same pod = shared localhost
      ports:
        - containerPort: 80
          hostPort: 8081     # different port so it can run next to compose
Page 6
ShopEase Order Service – Podman Live Project
3. Lab Steps
Part 1: Build images with Containerfiles
cd shopease-orders
podman build -t localhost/shopease-order-db:1.0  ./db
podman build -t localhost/shopease-order-api:1.0 ./app
podman build -t localhost/shopease-gateway:1.0   ./nginx
podman images | grep shopease
podman image inspect localhost/shopease-order-api:1.0 --format '{{.Config.User}}'
# Output 1001 = image runs as non-root
Part 2: Local development with podman-compose
podman-compose up -d --build
podman-compose ps
podman-compose logs api
Test the API (wait about 10 seconds for Postgres on first start):
curl http://localhost:8080/api/health
curl http://localhost:8080/api/orders
curl http://localhost:8080/api/orders/1
# Place a new order
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"customer":"Rahul Mehta","item":"Laptop Stand","quantity":1}'
# Move it through the order lifecycle
curl -X PATCH http://localhost:8080/api/orders/4 \
  -H "Content-Type: application/json" \
  -d '{"status":"SHIPPED"}'
Show that the gateway is the only exposed service:
podman port shopease-gateway   # 80/tcp -> 0.0.0.0:8080
podman port shopease-api       # nothing: API is internal only
Stop the development stack:
podman-compose down
Part 3: Staging with Pod YAML
podman kube play kube/order-pod.yaml
podman pod ps
podman ps --pod --filter pod=shopease-orders
curl http://localhost:8081/api/health
curl http://localhost:8081/api/orders
Container names follow the pattern <pod>-<container>:
podman logs shopease-orders-api
podman exec -it shopease-orders-db psql -U shopease -d orders -c "SELECT * FROM orders;"
Roll out a change (for example, edit an image tag or env value), then tear down:
podman kube play --replace kube/order-pod.yaml
podman kube down kube/order-pod.yaml
Part 4 (bonus): Generate YAML from a running pod
podman kube play kube/order-pod.yaml
podman kube generate shopease-orders -s -f generated-pod.yaml
Page 7
ShopEase Order Service – Podman Live Project
diff kube/order-pod.yaml generated-pod.yaml   # discuss the extra fields Podman adds
podman kube down kube/order-pod.yaml
4. Key Teaching Points
Same images, two run models. Compose and the pod use identical images. Only
configuration changes, which is how real teams promote builds from development to staging.
Networking difference (the most important concept):
podman-compose
Pod YAML
How containers find each other
Service name DNS (db, api)
Shared localhost (127.0.0.1)
DB_HOST
db
127.0.0.1
API_HOST
api
127.0.0.1
This is why the application reads hosts from environment variables instead of hard-coding
them.
Containerfile best practices shown: pinned base image tags, dependency layer caching, a
non-root USER, a production server (Gunicorn), labels, and configuration injected at runtime
with templates.
Security: only the gateway publishes a port. The API and database are never exposed to the
host.
Note: no volumes are used, so new orders are lost when containers are removed. Adding a
volume for /var/lib/postgresql/data is a good follow-up exercise.
5. Exercises for Learners
• Add a GET /api/orders?status=SHIPPED filter to app.py, rebuild with tag 1.1, and roll it out
with podman kube play --replace.
• Move the database password into a Kubernetes Secret and reference it from the pod YAML.
• Add a readinessProbe on /api/health to the api container.
• Run the pod as a systemd service using a Quadlet .kube file so it starts on boot.
Page 8
ShopEase Order Service – Podman Live Project
