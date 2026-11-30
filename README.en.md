# site-the-sales — e-commerce store

[Русская версия](./Readme.md)

Fullstack e-commerce project built with **FastAPI** + **PostgreSQL**, with authentication, cart and order checkout.

Two run modes:

- **Docker/Podman Compose** — local development;
- **Kubernetes (k3s)** — manifests in `k3s/`, deployed by GitHub Actions.

CI/CD: lint → tests → build and push images to Docker Hub → deploy to k3s with DB migrations and rollback on a failed rollout.

## Stack

- **Frontend:** HTML, CSS, vanilla JavaScript, Nginx
- **Backend:** FastAPI, Uvicorn, asyncpg, Pydantic, python-jose, bcrypt
- **Database:** PostgreSQL
- **Auth:** bcrypt + JWT (HS256)
- **Migrations:** Bash + psql, idempotent, tracked in `schema_migrations`
- **CI/CD:** GitHub Actions, self-hosted runner
- **Orchestration:** Kubernetes (k3s), Docker Compose, Podman Compose
- **Infrastructure:** Ansible and Prometheus/Grafana live in a separate repository

## Features

- Product catalogue with filters and search
- Client-side cart (localStorage)
- JWT registration and login
- Transactional checkout with stock checks
- Swagger API documentation

## Project structure

```text
.
├── backend/
│   ├── migrations/        # migrate.sh + SQL migrations
│   ├── routes/            # auth, products, orders
│   ├── auth.py            # bcrypt + JWT
│   ├── database.py        # asyncpg connection
│   ├── init_db.sql        # initial schema + sample products
│   ├── main.py
│   ├── models.py          # Pydantic models
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── css/
│   ├── js/                # api.js, cart.js, app.js, data.js
│   ├── index.html
│   ├── nginx.conf         # proxies /api to back:8000 + SPA fallback
│   └── Dockerfile
├── k3s/
│   ├── namespace.yaml
│   ├── secret.yaml.example
│   ├── configmap.yaml     # placeholder
│   ├── migration-job.yaml # Job template for migrations
│   ├── deployment-backend.yaml
│   ├── deployment-database.yaml
│   ├── deployment-frontend.yaml
│   ├── deployment-pgadmin.yaml
│   └── service.yaml
├── .github/workflows/ci.yml
├── docker-compose.yml
├── .env.example
└── Readme.md
```

## Local run (Docker/Podman Compose)

```bash
cp .env.example .env
# fill in .env

podman-compose up -d   # or docker-compose up -d
```

Access:

- **Store:** http://localhost:1234
- **API (Swagger):** http://localhost:8000/docs
- **pgAdmin:** http://localhost:5678

On first start `backend/init_db.sql` creates the schema and loads 10 sample products.

## Kubernetes (k3s) deployment

### 1) Namespace and secrets

```bash
kubectl apply -f k3s/namespace.yaml

cp k3s/secret.yaml.example k3s/secret.yaml
# fill in real values
kubectl apply -f k3s/secret.yaml
```

`k3s/secret.yaml` is local only and must never be committed.

### 2) Manifests

```bash
kubectl apply -f k3s/
kubectl get pods,svc -n site-the-sales
```

Access is through the NodePort services `front` and `pg-service`. The frontend nginx proxies `/api` to `back:8000`; `nginx.conf` sets an explicit CoreDNS `resolver`, otherwise `proxy_pass` cannot resolve services in k3s.

### 3) Database migrations

Compose creates the schema automatically. In k3s, migrations are run by a Kubernetes Job from `k3s/migration-job.yaml`: the backend image executes `./migrations/migrate.sh`.

CI creates a named copy `db-migrate-${GITHUB_SHA::7}` from the template, waits for completion, then updates deployment images and deletes the Job:

```bash
kubectl apply -f k3s/migration-job.yaml
kubectl -n site-the-sales wait --for=condition=complete job/db-migrate --timeout=300s
```

Manual fallback with `init_db.sql`:

```bash
POD=$(kubectl get pod -n site-the-sales -l app=postgres -o jsonpath='{.items[0].metadata.name}')
kubectl cp backend/init_db.sql site-the-sales/$POD:/tmp/init_db.sql
kubectl exec -n site-the-sales $POD -- psql -U admin -d mybase -f /tmp/init_db.sql
```

## CI/CD

Workflow: [`.github/workflows/ci.yml`](./.github/workflows/ci.yml).

| Job | What it does |
|-----|--------------|
| `lint` | yamllint, hadolint, shellcheck, `kubeconform -strict k3s/` |
| `test` | compose up, `/health` wait, `python test_api.py`, push images with `latest` and `${GITHUB_SHA::7}` |
| `deploy` | apply manifests, migration Job, `kubectl set image`, `rollout status`, rollback on failure |

GitHub Secrets: `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `KUBECONFIG`.

### Rollback

After `kubectl set image`, the pipeline waits for `rollout status`. If the rollout does not finish within 120 seconds, it runs `kubectl rollout undo` and fails the job:

```bash
kubectl -n site-the-sales rollout undo deployment/frontend
kubectl -n site-the-sales rollout undo deployment/backend
```

**Code** rollback is implemented. **Database schema** rollback is not automatic: migrations must be designed with expand/contract, otherwise the old code will not work with the new schema.

## Notes

- Secrets are created from `k3s/secret.yaml.example`; real values are never committed.
- k3s service names: backend — `back`, database — `database` (in Compose — `bd`), frontend — `front`.
- `k3s/configmap.yaml` is still an empty placeholder.
- `latest` is only a convenience tag; deployments are pinned to `${GITHUB_SHA::7}`.
