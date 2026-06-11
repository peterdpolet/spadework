# Docker — Practical Reference
*Spadework tutorial content source*

---

## The Core Principle

Docker solves "works on my machine." The environment is part of the codebase.
If the container runs locally, it runs in production. No more dependency
conflicts, no more "it works on my laptop."

---

## The Mental Model

```
Image    — a blueprint (built from a Dockerfile)
Container — a running instance of an image
Volume   — persistent storage that survives container restarts
Network  — how containers talk to each other
```

Docker Compose orchestrates multiple containers as a single application.
Each service in `docker-compose.yml` becomes one container.

---

## The emillar_v2 / Riverside Stack

```
nginx       — reverse proxy, SSL termination, static files
frontend    — Vue (Vite dev server in dev / built static in prod)
backend     — Django (Gunicorn)
daphne      — Django (WebSocket via ASGI)
redis       — channel layer + cache
db          — PostgreSQL
```

Containers communicate by service name — `backend` talks to `db`, not
`localhost:5432`. This is why `DATABASE_HOST=db` in the environment variables.

---

## The Levels of Build

This is the most important thing to understand — when to run which command.

| Command | When to use | What it does |
|---------|-------------|--------------|
| `docker compose up -d` | Start existing containers | Starts containers, no rebuild |
| `docker compose up -d --build` | After any code change | Rebuilds changed images |
| `docker compose build backend` | After requirements.txt change | Rebuilds one service |
| `docker compose build --no-cache backend` | When build cache is stale | Rebuilds ignoring cache |
| `docker compose restart nginx` | After backend rebuild | Clears Nginx's cached backend IP |
| `docker compose stop` | Stop without removing | Containers preserved |
| `docker compose down` | Full teardown | Removes containers + networks |
| **NEVER** `docker compose down -v` | Destroys named volumes | **WIPES THE DATABASE** |

### The Nginx IP caching problem

When a backend container is rebuilt, it gets a new IP address. Nginx caches
backend IPs and doesn't re-resolve them automatically. After any backend
rebuild you must:

```bash
docker compose restart nginx
```

If you don't, Nginx will return 502 Bad Gateway until you restart it.

---

## Development vs Production

```bash
# Development — uses both compose files
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Production — uses only the base file
docker compose up -d
```

The dev override (`docker-compose.dev.yml`) adds:
- Volume mounts (live code reloading without rebuild)
- Django `runserver` instead of Gunicorn
- Development environment variables
- Port exposure for local access

**Never use `docker-compose.dev.yml` in production.**

---

## Essential Commands

### Starting and stopping

```bash
# Start all services in background
docker compose up -d

# Start and rebuild changed images
docker compose up -d --build

# Start with full output (useful for debugging startup)
docker compose up

# Stop all services (containers preserved)
docker compose stop

# Stop and remove containers + networks (NOT volumes)
docker compose down

# Stop a single service
docker compose stop backend

# Restart a single service
docker compose restart nginx
```

### Viewing logs

```bash
# All services
docker compose logs

# Specific service
docker compose logs backend

# Follow logs in real time
docker compose logs -f backend

# Last N lines
docker compose logs --tail=50 backend

# Multiple services
docker compose logs backend nginx
```

### Executing commands in containers

```bash
# Run a command in a running container
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py createsuperuser
docker compose exec backend python manage.py shell

# Open a shell in a container
docker compose exec backend bash
docker compose exec db psql -U postgres

# Run a one-off command (starts a new container)
docker compose run --rm backend python manage.py migrate
```

### Inspecting containers

```bash
# List running containers
docker compose ps

# All containers including stopped
docker compose ps -a

# Container resource usage
docker stats

# Inspect a container's configuration
docker inspect emillar_backend
```

---

## Django Management Commands

Always run these inside the backend container:

```bash
# Migrations
docker compose exec backend python manage.py makemigrations
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py showmigrations

# Check for migration issues
docker compose exec backend python manage.py migrate --check

# Load fixtures
docker compose exec backend python manage.py loaddata fixtures/reference_data.json

# Collect static files (production)
docker compose exec backend python manage.py collectstatic --noinput

# Django shell
docker compose exec backend python manage.py shell

# Create superuser
docker compose exec backend python manage.py createsuperuser
```

---

## Volumes

```bash
# List volumes
docker volume ls

# Inspect a volume
docker volume inspect emillar_v2_postgres_data

# Remove unused volumes (careful — check first)
docker volume prune

# NEVER: removes ALL volumes including the database
# docker compose down -v
```

### Named vs anonymous volumes

```yaml
# Named volume — survives docker compose down, has a friendly name
volumes:
  postgres_data:

services:
  db:
    volumes:
      - postgres_data:/var/lib/postgresql/data

# Bind mount — maps a host directory into the container (dev only)
  backend:
    volumes:
      - ./backend:/app    # local ./backend maps to /app in container
```

Named volumes are for persistent data (database, media files).
Bind mounts are for development (live code reloading).

---

## Networking

```bash
# List networks
docker network ls

# Inspect a network
docker network inspect emillar_v2_emillar_network

# Remove unused networks
docker network prune
```

Containers on the same Compose network talk to each other by service name:
- Django connects to PostgreSQL at host `db`, port `5432`
- Django connects to Redis at host `redis`, port `6379`
- Nginx proxies to Django at host `backend`, port `8000`

**The Vite dev server Linux gotcha:** In development, Vite's proxy can't use
`backend` as the target on Linux because the dev server runs on the host, not
in a container. Use the Docker bridge gateway IP instead:

```javascript
// vite.config.ts
server: {
  proxy: {
    '/api': {
      target: 'http://172.17.0.1:8000',  // Linux bridge gateway
      changeOrigin: true,
    }
  }
}
```

---

## Dockerfile Patterns

### Layer ordering for cache efficiency

```dockerfile
# GOOD — dependencies layer cached separately from code
FROM python:3.12-slim

WORKDIR /app

# Copy requirements first — only rebuilds when requirements change
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy code last — rebuilds on any code change
COPY . .
```

```dockerfile
# BAD — any code change invalidates the pip install layer
COPY . .
RUN pip install -r requirements.txt
```

### `.dockerignore`

Like `.gitignore` but for the Docker build context. Speeds up builds and
prevents sending secrets to the daemon:

```
.git
.env
node_modules
__pycache__
*.pyc
.pytest_cache
dist/
*.log
```

---

## Debugging Common Problems

### Container won't start

```bash
docker compose logs backend          # Check for Python errors
docker compose ps                    # Is it exiting immediately?
docker compose up backend            # Run in foreground to see output
```

### 502 Bad Gateway from Nginx

```bash
docker compose restart nginx         # Usually fixes it after backend rebuild
docker compose logs nginx            # Check for upstream errors
docker compose ps                    # Is the backend actually running?
```

### Database connection refused

```bash
docker compose ps db                 # Is PostgreSQL running?
docker compose logs db               # Any startup errors?
docker compose exec db psql -U postgres -c "\l"   # Can we connect?
```

### Migrations out of sync

```bash
docker compose exec backend python manage.py showmigrations
docker compose exec backend python manage.py migrate --check
# If dev/prod drift has occurred:
docker compose exec backend python manage.py migrate --fake-initial
```

### Port already in use

```bash
# Find what's holding the port
sudo ss -tlnp | grep 5173
sudo ss -tlnp | grep 8000

# Kill the process
sudo kill -9 <pid>

# Or if it's an orphaned Docker proxy:
docker compose down
sudo systemctl restart docker
docker compose up -d
```

### VS Code auto-forwarding ports (grabbing Docker ports)

Disable in VS Code settings:
```json
"remote.autoForwardPorts": false
```

---

## Production Deploy Checklist

```bash
# On the server
cd /home/websites/myapp
git pull origin main

# If requirements.txt changed:
docker compose build --no-cache backend

# If Dockerfile changed:
docker compose build --no-cache <service>

# Standard deploy:
docker compose up -d

# Always after backend rebuild:
docker compose restart nginx

# Run migrations:
docker compose exec backend python manage.py migrate

# Check everything is up:
docker compose ps
docker compose logs --tail=20 backend
```

---

## Environment Variables

```bash
# Check what environment a container has
docker compose exec backend env | grep DJANGO

# Verify settings module
docker compose exec backend python -c "import django; print(django.conf.settings.DEBUG)"
```

**The most common production mistake:** `DJANGO_SETTINGS_MODULE` not set,
so Django silently loads base settings. Always verify after deploy.

```yaml
# docker-compose.yml
services:
  backend:
    environment:
      DJANGO_SETTINGS_MODULE: config.settings.production
```

---

## Cleaning Up

```bash
# Remove stopped containers
docker container prune

# Remove unused images
docker image prune

# Remove unused networks
docker network prune

# Remove everything unused (careful)
docker system prune

# Show disk usage
docker system df
```

---

## Quick Reference Card

```bash
# Start dev stack
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Start prod stack
docker compose up -d

# Check status
docker compose ps

# View logs
docker compose logs -f backend

# Run migrations
docker compose exec backend python manage.py migrate

# After backend rebuild
docker compose restart nginx

# Full restart
docker compose down && docker compose up -d

# DANGER — destroys database
# docker compose down -v    ← NEVER RUN THIS
```

---
*Part of the Spadework tutorial series — spadework.co.uk*
