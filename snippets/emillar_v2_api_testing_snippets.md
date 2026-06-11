# emillar_v2 — Dev API Testing Snippets

A series of curl snippets for testing the API locally. Run from the project root on your laptop.
Token expires after 30 minutes — re-run Snippet 1 to refresh.

---

## Snippet 1 — Get an auth token

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@gmail.com","password":"PDPUbuntu_24_25"}' \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('access') or d.get('access_token') or list(d.values())[0])")

echo $TOKEN
```

---

## Snippet 2 — Inventory: list items (paginated)

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/inventory/items/?limit=5" | python3 -m json.tool | head -60
```

Expected: `count`, `next`, `previous`, `results` array.

---

## Snippet 3 — Inventory: search by keyword

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/inventory/items/?search=diamond&limit=3" | python3 -m json.tool | head -20
```

Searches across: `sku`, `name`, `description`, `gem_detail__certification_number`.

---

## Snippet 4 — Inventory: ordering

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/inventory/items/?ordering=name&limit=3" | python3 -m json.tool | head -20
```

Valid ordering fields: `sku`, `name`, `created_at`. Prefix with `-` for descending e.g. `?ordering=-created_at`.

---

## Snippet 5 — Inventory: filter reference data (colours, clarities, cuts)

```bash
# Colours
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/inventory/colors/" | python3 -m json.tool

# Clarities
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/inventory/clarities/" | python3 -m json.tool

# Cuts
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/inventory/cuts/" | python3 -m json.tool
```

These populate the filter dropdowns in `InventorySearchModal.vue`.

---

## Snippet 6 — Inventory: combined search + filter

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8000/api/inventory/items/?search=diamond&ordering=name&limit=5" \
  | python3 -m json.tool | head -40
```

---

## Notes

- Dev stack must be running: `docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d`
- Token is a JWT access token, valid 30 minutes
- All list endpoints are paginated — responses always have `count` / `next` / `previous` / `results`
- `$TOKEN` shell variable is lost if you open a new terminal — re-run Snippet 1
