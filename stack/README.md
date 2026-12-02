# IFCB stack

Runs IFCB Annotate together with the [IFCB REST API](https://github.com/WHOIGit/ifcb-rest-api)
it gets ROI images from, using published images only.

| Service | Image | Role |
|---|---|---|
| `annotate-web` | `ghcr.io/joefutrelle/ifcb-annotate` | Annotate (Django) |
| `annotate-db` | `postgres:17` | Annotate's labels and users |
| `annotate-redis` | `redis:7` | Limits concurrent ROI image requests |
| `raw-data-service` | `ghcr.io/whoigit/ifcb-rest-api/raw-data-service` | Serves ROI images and raw IFCB files |
| `auth-server` | `ghcr.io/whoigit/amplify-auth/auth-server` | Validates REST API tokens |
| `api-postgres` | `postgres:19` | Auth server's tokens |
| `api-redis` | `redis:8` | ROI image and token cache |

Annotate's web container and the REST API share one network; each app's
database and Redis are only reachable from that app.

## Setup

```bash
cp .env.example .env                    # images, data path, ports
cp annotate.env.example annotate.env    # Annotate settings and secrets
cp rest-api.env.example rest-api.env    # REST API settings and secrets
# fill them in, then
docker compose up -d
```

The `.env` files are ignored by git. Only the `.example` templates are committed.

### New databases

Initialize Annotate's database and create an admin user:

```bash
docker compose exec annotate-db sh -c \
  'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "ALTER TABLE auth_group ADD COLUMN IF NOT EXISTS power integer NOT NULL DEFAULT 0;"'
docker compose exec annotate-web python manage.py migrate
docker compose exec annotate-web python manage.py createsuperuser
```

The `ALTER TABLE` adds a column Annotate's models expect on Django's group
table but that no migration creates; without it `migrate` fails.

Then give Annotate a REST API token. This asks the auth server for a token with
the scope Annotate needs, using `ADMIN_TOKEN` from `rest-api.env`:

```bash
docker compose exec auth-server sh -c 'curl -s -X POST http://localhost:8000/auth/tokens \
  -H "Authorization: Bearer $ADMIN_TOKEN" -H "Content-Type: application/json" \
  -d "{\"name\": \"ifcb-annotate\", \"scopes\": [\"ifcb:raw:read\"]}"'
```

Put the `token` from the response in `annotate.env` as `IFCB_API_TOKEN`, then
`docker compose up -d` to restart Annotate with it.

## Updating

Change the image tags in `.env`, then:

```bash
docker compose pull
docker compose up -d
```

## Running unreleased Annotate code

The published Annotate image is built from `master`. To run another branch,
build it locally and point `.env` at it:

```bash
docker build -t ifcb-annotate:local ..
# .env: ANNOTATE_IMAGE=ifcb-annotate  ANNOTATE_TAG=local
```

## Moving from the separate compose files

If Annotate and the REST API already run from their own repos' compose files,
stop both first: two Postgres servers must never use the same data at once.

- Annotate's database: set `ANNOTATE_POSTGRES_DATA` in `.env` to the host
  directory the old setup used (its `POSTGRES_DATA`).
- The auth server's tokens: the old setup ran Postgres 15, so dump them from
  its volume, `raw_postgres_data`, into this stack's new database before
  starting the rest of the stack. Substitute your `POSTGRES_USER` and
  `POSTGRES_DB` if they aren't the defaults.

  ```bash
  docker compose up -d --wait api-postgres
  docker run -d --name old-auth-db -v raw_postgres_data:/var/lib/postgresql/data \
    postgres:15-alpine
  until docker exec old-auth-db pg_isready -q; do sleep 1; done
  docker exec old-auth-db pg_dump -U auth_user -d auth_db \
    | docker compose exec -T api-postgres psql -q -U auth_user -d auth_db -v ON_ERROR_STOP=1
  docker rm -f old-auth-db
  docker compose up -d
  ```

- `rest-api.env`: start from the REST API's old `.env`. If it has no
  `POSTGRES_*` values, the user and database names default to the old ones,
  but `POSTGRES_PASSWORD` must be set; since the database is new, any
  password works.
- `annotate.env`: start from Annotate's old `.env`. Hostnames, the REST API
  URL, `FORCE_SCRIPT_NAME` and `CACHE_DIR` now come from `compose.yml`.

## Changing the auth database password

`POSTGRES_PASSWORD` only takes effect when the auth database is first
created. To change it later, set the new password in the database and in
`rest-api.env` together, then recreate the services that read it (substitute
your `POSTGRES_USER` and `POSTGRES_DB` if they aren't the defaults):

```bash
PW=$(openssl rand -hex 24) \
  && docker compose exec -T api-postgres psql -U auth_user -d auth_db \
       -c "ALTER ROLE auth_user PASSWORD '$PW'" \
  && sed -i '/^POSTGRES_PASSWORD=/d' rest-api.env \
  && echo "POSTGRES_PASSWORD=$PW" >> rest-api.env \
  && docker compose up -d
```

## Notes

- Annotate runs on Django's development server, which serves static files
  only when `DJANGO_DEBUG=True`.
- `docker compose down` keeps data; `docker compose down -v` deletes the
  stack's volumes: the auth database, the caches, and Annotate's database too
  unless `ANNOTATE_POSTGRES_DATA` points at a host directory.
