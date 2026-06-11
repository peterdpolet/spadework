# emillar_v2 — Session Snippets: 2026-06-11

Topics covered: inventory filter/search testing, serializer fixes, size filters, prod deploy, pg_dump/restore.

---

## Snippet 1 — Get an auth token (dev)

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@gmail.com","password":"PDPUbuntu_24_25"}' \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('access') or d.get('access_token') or list(d.values())[0])")

echo $TOKEN
```

> Token is valid for 30 minutes. Re-run if you get 401s.
> Login endpoint expects `email` not `username`.

---

## Snippet 2 — List users in dev database

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml exec backend python manage.py shell -c "
from django.contrib.auth import get_user_model
User = get_user_model()
[print(u.email, u.is_active, u.role) for u in User.objects.all()]
"
```

---

## Snippet 3 — Create or update a user (dev)

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml exec backend python manage.py shell -c "
from django.contrib.auth import get_user_model
User = get_user_model()
u, created = User.objects.get_or_create(email='admin@gmail.com')
u.set_password('PDPUbuntu_24_25')
u.role = 'staff'
u.is_superuser = True
u.is_staff = True
u.is_active = True
u.save()
print('created' if created else 'updated', u.email, u.role)
"
```

> Role must be set explicitly — default is 'customer'.
> After changing role, user must log out and back in (JWT tokens encode role at login time).

---

## Snippet 4 — Verify inventory API fields

After updating ItemListSerializer, confirm new fields are present:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/inventory/items/?search=diamond&limit=1" \
  | python3 -m json.tool | grep -E "colour|clarity|cut|carat_weight|certification|size|length|width|height"
```

Expected fields: `carat_weight`, `certification_number`, `colour_display`, `clarity_display`, `cut_display`, `size_display`, `length`, `width`, `height_min`, `height_max`

---

## Snippet 5 — Restart backend only (no rebuild)

For Python file changes (views, serializers, models — no migration needed):

**DEV:**
```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml restart backend
```

**PROD:**
```bash
docker compose restart backend
```

---

## Snippet 6 — Full prod deploy (backend Python changes)

```bash
git pull origin main
docker compose build --no-cache backend
docker compose up -d
docker compose restart nginx
```

---

## Snippet 7 — Full prod deploy (frontend Vue changes)

```bash
git pull origin main
docker compose build --no-cache frontend
docker compose up -d
docker compose restart nginx
```

> Frontend changes always need a rebuild on prod — Vue hot-reload only works in dev.

---

## Snippet 8 — pg_dump dev database (LAPTOP)

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml exec -T db \
  pg_dump -U dbadmin -d emdb_v1 > ~/Downloads/emillar_dev_$(date +%Y%m%d).sql

ls -lh ~/Downloads/emillar_dev_*.sql
```

---

## Snippet 9 — Restore dump to prod (SERVER)

After transferring the file via VS Code Remote SSH drag-and-drop:

```bash
# Drop and recreate database
docker compose exec db psql -U dbadmin -d postgres -c "DROP DATABASE emdb_v1;"
docker compose exec db psql -U dbadmin -d postgres -c "CREATE DATABASE emdb_v1 OWNER dbadmin;"

# Restore — replace filename with actual dated file
docker compose exec -T db psql -U dbadmin -d emdb_v1 < emillar_dev_20260611.sql

# Run migrations in case of schema differences
docker compose exec backend python manage.py migrate

# Recreate prod user (dev user data has replaced it)
docker compose exec backend python manage.py shell -c "
from django.contrib.auth import get_user_model
User = get_user_model()
u, created = User.objects.get_or_create(email='peter.d.polet@gmail.com')
u.set_password('PDPUbuntu_24_25')
u.role = 'staff'
u.is_superuser = True
u.is_staff = True
u.is_active = True
u.save()
print('done', u.email, u.role)
"
```

> ⚠️ Always use `-d postgres` for DROP/CREATE — never omit the `-d` flag.
> ⚠️ Always use `-T` for piped input (`<`) but not for interactive commands.
> ⚠️ Check Downloads for duplicate files (e.g. `filename (1).sql`) before copying.

---

## Snippet 10 — Fix git divergent branches warning

Run once on the server to silence the "how to reconcile" hint permanently:

```bash
git config pull.rebase false
git pull origin main
```

---

## What was changed today

| File | Change |
|---|---|
| `backend/inventory/serializers.py` | Added `colour_display`, `clarity_display`, `cut_display`, `size_display`, `length`, `width`, `height_min`, `height_max` to `ItemListSerializer` |
| `backend/inventory/views.py` | Added size filters: `length_min/max`, `width_min/max`, `height_min/max` to `get_queryset()` |
| `frontend/src/features/sales/components/InventorySearchModal.vue` | Fixed field names (`colour`, `currency_code`, `unit_cost`), added size filter row to filter panel, added Size column to results table |

Commit: `b1885a4`
