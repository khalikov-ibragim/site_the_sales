# site-the-sales — интернет-магазин электроники

[English version](./README.en.md)

Fullstack-проект интернет-магазина на **FastAPI** + **PostgreSQL** с авторизацией, корзиной и оформлением заказов.

Проект запускается двумя способами:

- **Docker/Podman Compose** — локальная разработка;
- **Kubernetes (k3s)** — манифесты в `k3s/`, деплой из GitHub Actions.

CI/CD: линтинг → тесты → сборка и пуш образов в Docker Hub → деплой в k3s с миграциями и откатом при неудачном rollout.

## Стек

- **Frontend:** HTML, CSS, vanilla JavaScript, Nginx
- **Backend:** FastAPI, Uvicorn, asyncpg, Pydantic, python-jose, bcrypt
- **Database:** PostgreSQL
- **Auth:** bcrypt + JWT (HS256)
- **Migrations:** Bash + psql, идемпотентные, с учётом в `schema_migrations`
- **CI/CD:** GitHub Actions, self-hosted runner
- **Оркестрация:** Kubernetes (k3s), Docker Compose, Podman Compose
- **Инфраструктура:** Ansible, Prometheus/Grafana — в отдельном репозитории

## Возможности

- Каталог товаров с фильтрами и поиском
- Корзина на клиенте (localStorage)
- Регистрация и авторизация через JWT
- Оформление заказа с транзакцией и проверкой остатков
- Swagger-документация API

## Структура проекта

```text
.
├── backend/
│   ├── migrations/        # migrate.sh + SQL-миграции
│   ├── routes/            # auth, products, orders
│   ├── auth.py            # bcrypt + JWT
│   ├── database.py        # asyncpg-подключение
│   ├── init_db.sql        # стартовая схема + тестовые товары
│   ├── main.py
│   ├── models.py          # Pydantic-модели
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── css/
│   ├── js/                # api.js, cart.js, app.js, data.js
│   ├── index.html
│   ├── nginx.conf         # прокси /api на back:8000 + SPA-фолбэк
│   └── Dockerfile
├── k3s/
│   ├── namespace.yaml
│   ├── secret.yaml.example
│   ├── configmap.yaml     # заглушка
│   ├── migration-job.yaml # шаблон Job для миграций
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

## Локальный запуск (Docker/Podman Compose)

```bash
cp .env.example .env
# заполнить .env

podman-compose up -d   # или docker-compose up -d
```

Доступ:

- **Магазин:** http://localhost:1234
- **API (Swagger):** http://localhost:8000/docs
- **pgAdmin:** http://localhost:5678

При первом запуске `backend/init_db.sql` создаёт схему и загружает 10 тестовых товаров.

## Запуск в Kubernetes (k3s)

### 1) Namespace и секреты

```bash
kubectl apply -f k3s/namespace.yaml

cp k3s/secret.yaml.example k3s/secret.yaml
# заполнить реальные значения
kubectl apply -f k3s/secret.yaml
```

`k3s/secret.yaml` — локальный файл, в репозиторий не коммитится.

### 2) Манифесты

```bash
kubectl apply -f k3s/
kubectl get pods,svc -n site-the-sales
```

Доступ — через NodePort сервисов `front` и `pg-service`. Nginx во фронтенд-поде проксирует `/api` на сервис `back:8000`; в `nginx.conf` явно задан `resolver` CoreDNS, иначе proxy_pass не резолвит сервисы в k3s.

### 3) Миграции БД

В Compose схема создаётся автоматически. В k3s миграции выполняет Kubernetes Job из `k3s/migration-job.yaml`: внутри образа бэкенда запускается `./migrations/migrate.sh`.

CI создаёт именованную копию шаблона `db-migrate-${GITHUB_SHA::7}`, ждёт её завершения, затем обновляет образы деплоев и удаляет Job:

```bash
kubectl apply -f k3s/migration-job.yaml
kubectl -n site-the-sales wait --for=condition=complete job/db-migrate --timeout=300s
```

Ручной fallback, если нужно накатить `init_db.sql` напрямую:

```bash
POD=$(kubectl get pod -n site-the-sales -l app=postgres -o jsonpath='{.items[0].metadata.name}')
kubectl cp backend/init_db.sql site-the-sales/$POD:/tmp/init_db.sql
kubectl exec -n site-the-sales $POD -- psql -U admin -d mybase -f /tmp/init_db.sql
```

## CI/CD

Workflow: [`.github/workflows/ci.yml`](./.github/workflows/ci.yml).

| Job | Что делает |
|-----|------------|
| `lint` | yamllint, hadolint, shellcheck, `kubeconform -strict k3s/` |
| `test` | compose up, ожидание `/health`, `python test_api.py`, push образов с `latest` и `${GITHUB_SHA::7}` |
| `deploy` | apply манифестов, миграционный Job, `kubectl set image`, `rollout status`, откат при ошибке |

GitHub Secrets: `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `KUBECONFIG`.

### Откат

После `kubectl set image` деплой ждёт `rollout status`. Если выкат не завершился за 120 секунд, выполняется `kubectl rollout undo` и job падает:

```bash
kubectl -n site-the-sales rollout undo deployment/frontend
kubectl -n site-the-sales rollout undo deployment/backend
```

Откат **кода** есть. Откат **схемы БД** автоматическим не является: миграции должны проектироваться по expand/contract, иначе старый код не сможет работать с новой схемой.

## Важные нюансы

- Секреты создаются из `k3s/secret.yaml.example`; реальные значения не коммитятся.
- Имена сервисов в k3s: бэкенд — `back`, база — `database` (в Compose — `bd`), фронтенд — `front`.
- `k3s/configmap.yaml` пока пустая заглушка.
- `latest` используется только как удобный тег; деплой всегда фиксируется на `${GITHUB_SHA::7}`.
