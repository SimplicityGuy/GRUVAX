# GRUVAX Fresh-Host Bring-Up Runbook

This runbook covers the first-time deployment of the GRUVAX Docker Compose stack on a
fresh deployment host (e.g. `your-server.local`). It documents volume permissions,
healthcheck verification, and the expected bring-up sequence.

## Prerequisites

- Docker Engine 26+ with Compose v2 (`docker compose` — no hyphen required)
- A running [discogsography](https://github.com/SimplicityGuy/discogsography) stack on the
  same host (provides the shared Postgres instance)
  - Deploy the canonical label/catalog pair fix from
    [discogsography PR #503](https://github.com/SimplicityGuy/discogsography/pull/503)
    before relying on correct multi-label sorting. Legacy graph releases without
    pair provenance need source-bearing reingest through the normal upstream
    release pipeline; its version backfill also processes unchanged hashes. Then complete an upstream
    collection sync and run GRUVAX **Sync now**. A GRUVAX sync alone cannot recover
    which original label supplied a catalog number. Legacy releases without
    source provenance safely return a null pair until that source is available.
- A `.env` file in the repo root with at minimum:
  - `SESSION_SECRET` — a long random string (use `python3 -c "import secrets; print(secrets.token_hex(32))"`).
    Required — `compose.yaml` uses `${SESSION_SECRET:?...}` and refuses to start the `api`
    service if unset.
  - `GRUVAX_SECRET_KEY` — a Fernet key for PAT-at-rest encryption (generate once with
    `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`
    and treat as a permanent per-deployment value — see README "Secrets bootstrap").
    Required — same `:?` guard as `SESSION_SECRET`, on both the `api` and `init-sync` services.
  - `GRUVAX_ADMIN_PIN` — the admin PIN used by the one-shot `init-sync` container to run
    the initial `gruvax-sync --profile default` sync against `DISCOGSOGRAPHY_BASE_URL`.
    Required — `init-sync` uses `${GRUVAX_ADMIN_PIN:?...}` and fails clearly if unset.
  - `DATABASE_URL` — the provisioned external PostgreSQL connection URL for
    production. Replace the development URL copied from `.env.example`.
    `GRUVAX_DB_*` supplies the connection pieces only when `DATABASE_URL` is unset;
    local development credentials are configurable through those variables.
  - `MQTT_PASSWORD` — the Mosquitto password for `gruvax-api` (optional in dev)
  - `MQTT_TOPIC_PREFIX` — choose a production namespace such as `gruvax/v1/leds`,
    distinct from the template/application development default `gruvax/v1/dev/leds`.
    Set firmware to the identical prefix. Compose honors custom `.env` values;
    `GRUVAX_ENV` does not automatically choose this namespace.
  - `DISCOGSOGRAPHY_BASE_URL` — HTTP base URL of the discogsography API (defaults to the
    bundled `fake-discogsography` sibling service, `http://fake-discogsography:8004`).
    **Override to the real discogsography service in production**; the development
    service is excluded from the default production profile.
  - `GRUVAX_ENV` — **must be absent/unset on a production host.** `.env.example` ships it
    commented out (gruvax-b51h); if `.env` was ever created from an older copy, or a stray
    `export GRUVAX_ENV=development` is in the deploy shell's environment, **remove it**
    before continuing. Setting it seeds ~3,000 synthetic records into the real
    `gruvax.profile_collection` on first boot and then permanently skips the real Discogs
    sync — see the "GRUVAX_ENV" pre-flight check and pitfall below.

## Volume Permissions

GRUVAX uses **named Docker volumes** for stateful services, not host bind-mounts for
runtime data:

| Volume | Service | Notes |
|--------|---------|-------|
| `gruvax-dev-pg-data` | `gruvax-dev-pg` | Postgres data directory. Managed by the `postgres:19` image (runs as `postgres` uid 999). No chown required. |
| `mosquitto-data` | `mosquitto` | MQTT retained message store. Managed by the `eclipse-mosquitto` image (runs as `mosquitto` uid 1883). No chown required. |
| `mosquitto-log` | `mosquitto` | Mosquitto log directory. Same ownership as above. |
| `mqtt-explorer-data` | `mqtt-explorer` | Debug-profile only. Not started in production. |

The `api` service (container `gruvax-api-1`) runs as the non-root user `gruvax` (uid created inside
the image at build time). It does **not** write to any host bind-mount directory at
runtime — only the named volumes above are writable, and those are owned by their
respective base-image users.

**On a fresh host, `docker compose up` succeeds without any manual `chown` commands.**
Named volumes are created by the Docker daemon and owned correctly by the service image
that first writes to them.

### Existing development database volumes

The PostgreSQL 19 image does not upgrade an existing PostgreSQL 18 cluster. The parent mount stays
`/var/lib/postgresql`, but the default data subdirectory changes from `18/docker` to `19/docker`;
the official image refuses an older cluster until it is migrated. Stop development writers, take a
verified logical backup of databases and roles using PostgreSQL 19 dump tools, and restore into a
**separate PostgreSQL 19 volume** before cutover. Preserve the original 18 volume and matching image
as a rollback point until new writes begin. After new writes, reverting needs a reconciliation plan.
Do not delete the original volume or use `docker compose down -v` to bypass a startup refusal. See
the [PostgreSQL upgrade guide](https://www.postgresql.org/docs/19/upgrading.html).

This concerns the optional development service only. Production continues to use its configured
external `DATABASE_URL`; this repository update does not migrate or alter that external database.

## Bring-Up Sequence

```bash
# 1. Clone the repo and enter the directory
git clone https://github.com/SimplicityGuy/GRUVAX.git
cd GRUVAX

# 2. Copy and edit the environment file
cp .env.example .env   # or create from scratch (see Prerequisites above)
$EDITOR .env

# 2a. PRE-FLIGHT CHECK (production only) — confirm GRUVAX_ENV is NOT set.
#     .env.example ships it commented out, but verify before every prod
#     bring-up (gruvax-b51h): an active GRUVAX_ENV=development seeds
#     synthetic data into the real collection and permanently skips the
#     initial Discogs sync (see the pitfall below). Expected output: no match.
grep -E '^\s*GRUVAX_ENV\s*=' .env && echo "REFUSE TO DEPLOY: unset GRUVAX_ENV in .env first" && exit 1
docker compose config | grep -q 'GRUVAX_ENV: development' && echo "REFUSE TO DEPLOY: GRUVAX_ENV=development is active in the resolved config" && exit 1
echo "GRUVAX_ENV pre-flight check passed (unset -> production default)"

# 3a. Production host (pull the published image):
docker compose pull
docker compose up -d
# The default profile pulls only the published GHCR image and Mosquitto.
# The fake API is dev-profile-only; production does not pull its local-only tag.
# Keep operator overrides absent when following this stock deployment recipe.

# 3b. Local dev (build directly from source; no override file needed):
just up-d
# Builds the api image and reuses that exact image for init-sync.

# 4. Verify all services are healthy (may take 30–60 s on first boot)
#    -a is required: plain `docker compose ps` hides exited containers, and the
#    one-shot init-sync row only appears with --all
docker compose ps -a
```

Plain `docker compose up -d` starts `api`, `mosquitto`, and the one-shot
`init-sync`. Production must configure the real `DATABASE_URL` and
`DISCOGSOGRAPHY_BASE_URL`. The bundled Postgres and fake API require the `dev`
profile; `just up` / `just up-d` enables it and development seeding automatically.
The local database publishes only on `127.0.0.1`, with configurable
`GRUVAX_DB_PUBLISHED_PORT` (default 5432). MQTT Explorer requires the `debug` profile.

> **Pitfall — `GRUVAX_ENV=development` makes `init-sync`'s "skip" output indistinguishable
> from success (gruvax-b51h).** If `GRUVAX_ENV=development` is active (see the pre-flight
> check above), the `api` container seeds ~3,000 SYNTHETIC records into
> `gruvax.profile_collection` for the default profile as part of its entrypoint, **before**
> `init-sync` ever runs. `init-sync`'s D-16 idempotency precheck then sees a non-empty
> collection and logs "profile_collection already populated for default profile; skipping
> initial sync" — **exactly the same log line and `Exited (0)` status a healthy, already-synced
> production deployment produces.** `docker compose ps -a` and `init-sync`'s own exit code
> cannot tell these two cases apart; check `docker compose logs api` for
> `"Seeding synthetic profile_collection"` (only present when `GRUVAX_ENV=development` fired)
> to confirm which one happened. The fix is prevention (the pre-flight check above), not
> after-the-fact detection — once synthetic rows exist for the default profile, `init-sync`
> will keep skipping the real sync on every future boot regardless of `GRUVAX_ENV`.

Expected output of `docker compose ps -a` when healthy (production host — the
`init-sync` `Exited (0)` row is only visible with `-a`; this shape is IDENTICAL whether
`init-sync` ran the real sync or skipped it, so it does NOT by itself confirm `GRUVAX_ENV`
was unset — see the pitfall above):

```
NAME                         IMAGE                                   STATUS                    PORTS
gruvax-api-1                 ghcr.io/simplicityguy/gruvax:latest    Up (healthy)              0.0.0.0:8000->8000/tcp
gruvax-mosquitto-1           eclipse-mosquitto:2.1.2-alpine          Up (healthy)
gruvax-init-sync             ghcr.io/simplicityguy/gruvax:latest    Exited (0)
```

The two long-running production services (`api`, `mosquitto`) must show `(healthy)` before the kiosk can load. `init-sync` is a
one-shot container (`restart: "no"`) — it should show `Exited (0)` once its idempotency
precheck either runs the initial `gruvax-sync --profile default` or logs "profile_collection
already populated for default profile; skipping initial sync" on subsequent boots.

## Verify Log Driver Configuration

Confirm the `json-file` log driver and rotation limits are applied:

```bash
# Inspect the api container log options
docker inspect gruvax-api-1 --format '{{json .HostConfig.LogConfig}}'
# Expected: {"Type":"json-file","Config":{"max-file":"3","max-size":"10m"}}

# Inspect the mosquitto container
docker inspect $(docker compose ps -q mosquitto) --format '{{json .HostConfig.LogConfig}}'
# Expected: {"Type":"json-file","Config":{"max-file":"3","max-size":"10m"}}

# Inspect the dev-pg container
docker inspect gruvax-dev-pg --format '{{json .HostConfig.LogConfig}}'
# Expected: {"Type":"json-file","Config":{"max-file":"3","max-size":"10m"}}
```

Each service is capped at `10 MB × 3 rotations = 30 MB` of log storage.

## Verify No Permission Errors on Volumes

```bash
# Check for permission-denied entries in the api log
docker compose logs api | grep -i "permission denied" || echo "No permission errors"

# Check mosquitto log
docker compose logs mosquitto | grep -i "permission denied" || echo "No permission errors"

# Check dev-pg log
docker compose logs gruvax-dev-pg | grep -i "permission denied" || echo "No permission errors"
```

## Verify API Health

```bash
curl -sf http://localhost:8000/api/health | python3 -m json.tool
```

Expected response shape:

```json
{
  "status": "ok",
  "db": "ok",
  "discogsography_api_check": "ok",
  "mqtt": "ok",
  "version": "<git-sha>",
  "started_at": "2026-...",
  "sync_age_seconds": null
}
```

`discogsography_api_check` is `"ok"`, `"failed"` (sync failed or the app token was revoked),
or `"stale"` (no successful sync in the last 24h). If `status` is `"degraded"`, inspect
individual fields (`db`, `discogsography_api_check`, `mqtt`) to identify the failing service.

## Smoke Test (Core Value SLO)

```bash
just demo
```

This runs the full Core Value smoke test:
1. Brings up the stack (builds if needed)
2. Waits for the API to become healthy
3. Searches for "Miles Davis" and asserts `took_ms < 200`
4. Locates the top result and prints the primary cube

A `PASS` message indicates the p95 search SLO is met on the current host.

## Stopping the Stack

```bash
# Stop containers, preserve volumes (DO NOT use -v — that wipes mosquitto-data)
just down
# Equivalent to: docker compose down
```

## Troubleshooting

### API fails to start: "connection refused" to Postgres

The `api` service depends on `gruvax-dev-pg` becoming healthy (condition:
`service_healthy`). Compose's `pg_isready` healthcheck retries up to 20 times at a 5 s
interval (100 s) before giving up. If Postgres is slow to initialize on first boot, `api`
simply waits — it does not start until `gruvax-dev-pg` reports healthy. Once `api` itself
starts, its entrypoint separately polls the database for up to 60 s (30 attempts × 2 s)
before running `alembic upgrade head`. Check:

```bash
docker compose logs gruvax-dev-pg --tail 20
```

### Mosquitto healthcheck fails

The `mosquitto_sub` healthcheck requires the broker to be fully listening. On first
boot the `mosquitto.conf` is mounted read-only — confirm it is present:

```bash
ls -la mosquitto/mosquitto.conf
```

### API container exits with code 1

Check the API logs for startup errors:

```bash
docker compose logs api --tail 50
```

Common causes: missing `SESSION_SECRET` or `GRUVAX_SECRET_KEY` in `.env` (both use `:?`
substitution in `compose.yaml` and abort `docker compose up` with a clear "must be set in
.env" error before any container starts — as does a missing `GRUVAX_ADMIN_PIN`), or an
Alembic migration failure. If `init-sync` is the one exiting non-zero instead, check for a
`DISCOGSOGRAPHY_BASE_URL` that the `fake-discogsography`/discogsography service can't
reach.

If Alembic fails with `role "gruvax" does not exist` / `permission denied for schema`, the
shared Postgres hasn't been provisioned for GRUVAX yet — `just provision-db` prints the
grant SQL to run as a superuser on the shared instance; create the `gruvax` role/database
first, run those grants, then re-run `docker compose up -d`.

### Real Discogs sync never happens / kiosk only ever shows the same ~3,000 synthetic records

Almost always `GRUVAX_ENV=development` was active on first boot (see the pre-flight check
and pitfall above). Confirm:

```bash
docker compose logs api | grep -i "Seeding synthetic profile_collection"
```

A match means the entrypoint seeded synthetic data instead of leaving `profile_collection`
empty for `init-sync`'s real sync to populate. Recovery: unset `GRUVAX_ENV`, then either
`docker compose down -v` (wipes ALL data, including the dev-pg volume — only safe for a
fresh install) or manually `DELETE FROM gruvax.profile_collection WHERE profile_id =
'00000000-0000-0000-0000-000000000001'` on the shared Postgres so `init-sync`'s idempotency
precheck sees an empty collection on the next `docker compose up -d` and runs the real sync.

## Authenticated broker readiness

When enabling `password_file` and `allow_anonymous false` in
`mosquitto/mosquitto.conf`, mount the generated password file using the commented
Compose volume entry and set matching `MQTT_USERNAME` / `MQTT_PASSWORD` in `.env`.
The broker healthcheck uses these same credentials to subscribe to
`$SYS/broker/uptime`. If custom ACLs are enabled, allow this account to read that
topic. Missing or incorrect credentials fail readiness; the API continues to
wait for a healthy broker. Anonymous development needs no password.
