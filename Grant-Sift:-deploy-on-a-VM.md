A walk-through for putting the compose stack on a Linux VM, written from a real
first deployment. [docker/compose/README.md](https://github.com/ncsa/grant-sift/blob/main/docker/compose/README.md) describes the stack and its settings;
this is the order to do things in, and what to watch for.

Throughout, `<domain>` is the name the VM is reached at, and commands run on the
VM in `~/grant-sift/docker/compose` unless marked **laptop**.

## 0. Before you start

You need:

- Docker with Compose **v2.24 or newer** (`docker compose version`).
- A DNS name for the VM, with ports 80 and 443 reachable from the internet.
  Let's Encrypt has to reach them to issue the certificate.
- A Lumen project key (`sk_…`), and optionally a SAM.gov key.
- On your laptop: `config/roster.yaml`, and the staff file if you have one
  (`config/staff.yaml`, or `config/ncsa_staff.yaml`, its older name).

Find out what already holds ports 80 and 443:

```bash
sudo ss -ltnp '( sport = :80 or sport = :443 )'
```

```bash
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Ports}}'
```

```bash
systemctl status caddy --no-pager | head -5
```

That decides how traffic reaches the stack:

| On the VM | Use | `COMPOSE_PROFILES` |
|---|---|---|
| Nothing on 80/443 | the bundled Caddy | `caddy,keycloak,grafana` |
| A Caddy (or other proxy) installed on the host | the host's proxy, pointed at the stack's loopback ports | `keycloak,grafana` |

If the VM is managed by configuration management (Ansible, Puppet, …), check
whether it owns the proxy's config file or service. A later run can restore the
old file, or start a proxy you stopped. Tell whoever manages the VM about the
change.

Also note the ports other services publish on `127.0.0.1`. The stack uses
`4180` (oauth2-proxy), `8081` (Keycloak) and `3000` (Grafana) by default; move
any that clash in `.env` (`GRANT_SIFT_HTTP_PORT`, `KEYCLOAK_HTTP_PORT`,
`GRAFANA_HTTP_PORT`).

## 1. Code

```bash
git clone https://github.com/ncsa/grant-sift.git ~/grant-sift && cd ~/grant-sift/docker/compose
```

Until [ncsa/grant-sift#88](https://github.com/ncsa/grant-sift/pull/88) is merged, the stack lives on its branch: run
`git checkout 87-docker-compose-stack` in `~/grant-sift` first.

## 2. `.env`

```bash
cp .env.example .env && chmod 600 .env
```

Generate every secret straight into the file, so none is ever printed or
pasted:

```bash
for v in OAUTH2_PROXY_CLIENT_SECRET OAUTH2_PROXY_COOKIE_SECRET KEYCLOAK_ADMIN_PASSWORD KEYCLOAK_DB_PASSWORD GRAFANA_OAUTH_CLIENT_SECRET GRAFANA_ADMIN_PASSWORD; do sed -i "s|^$v=\$|$v=$(openssl rand -hex 16)|" .env; done
```

Then edit `.env` by hand:

| Line | Value |
|---|---|
| `COMPOSE_PROFILES` | from the table in step 0 |
| `GRANT_SIFT_DOMAIN` | `<domain>` |
| `GRANT_SIFT_LLM_API_KEY` | the Lumen key |
| `GRANT_SIFT_LLM_MODELS` | optional fallback list, e.g. `gemma-4-31b-it,nemotron-3-super-120b-a12b,deepseek-v4-flash` |
| `GRANT_SIFT_SAM_API_KEY` | optional |
| `GRANT_SIFT_SMTP_HOST`, `GRANT_SIFT_FROM` | the mail relay and sender, for digests. A campus relay usually accepts the VM's campus address. |
| `GRANT_SIFT_DAILY_CATCHUP` | `off` if you are seeding a database (step 4) and want the first run at the scheduled time rather than at startup |

Check that no secret was left empty. This prints names only, never values:

```bash
grep -E '^(OAUTH2_PROXY_CLIENT_SECRET|OAUTH2_PROXY_COOKIE_SECRET|KEYCLOAK_ADMIN_PASSWORD|KEYCLOAK_DB_PASSWORD|GRAFANA_OAUTH_CLIENT_SECRET|GRAFANA_ADMIN_PASSWORD)=$' .env || echo "all set"
```

A container only sees a change to `.env` after it is recreated:
`docker compose up -d`, not `restart`.

## 3. Roster and staff files

**Laptop**, from the repo's `config/` folder:

```bash
scp roster.yaml staff.yaml <vm>:grant-sift/docker/compose/config/
```

If your staff file still has its old name, copy `ncsa_staff.yaml` instead and
rename it on the VM with `mv config/ncsa_staff.yaml config/staff.yaml`.

The roster is mounted by `compose.yaml` and is required. The staff file is
optional, so it is mounted by an override file:

```bash
printf 'services:\n  app:\n    volumes:\n      - ./config/staff.yaml:/app/config/staff.yaml:ro\n' > compose.override.yaml
```

Leave both files readable (`-rw-r--r--`). The app runs as uid 1000 in the
container, and cannot read a `chmod 600` file owned by your login. All of these
files are gitignored.

## 4. Optional: start from an existing database

Skip this to start empty; the first run then crawls and scores everything
(roughly 0.6 Lumen coins for 600 calls on gemma).

**Laptop.** Take a consistent snapshot with SQLite's backup API, not `cp` of a
live file. Give the full path and open it read-only: from the wrong folder,
plain `sqlite3.connect('grant-sift.db')` creates a new empty file and you copy
nothing. The command prints the row count as a check:

```bash
python3 -c "import sqlite3; s=sqlite3.connect('file:/full/path/to/grant-sift.db?mode=ro', uri=True); d=sqlite3.connect('/tmp/seed.db'); s.backup(d); print(d.execute('select count(*) from opportunities').fetchone()[0], 'calls'); d.close()"
```

```bash
scp /tmp/seed.db <vm>:grant-sift/docker/compose/ && rm /tmp/seed.db
```

**VM.** Load it before the app first starts. If it is already running, run
`docker compose stop app` first.

```bash
docker compose pull app && docker compose create app && docker compose cp seed.db app:/data/grant-sift.db
```

```bash
docker compose run --rm --no-deps --user root --entrypoint sh app -c 'rm -f /data/grant-sift.db-wal /data/grant-sift.db-shm && chown 1000:1000 /data/grant-sift.db' && rm seed.db
```

The app upgrades an older schema itself on startup. A seed can contain
subscriber addresses, which is why both copies are deleted once loaded.

## 5. Start

```bash
docker compose up -d && docker compose ps
```

```bash
docker compose exec app python run.py status
```

`status` lists the sources and how many calls are stored and scored. On its
first start Keycloak takes 30–60 seconds to import the realm; until then its
login page does not load. That is not an error.

## 6. Route traffic

**Bundled Caddy:** nothing to do. Watch it get the certificate with
`docker compose logs -f caddy`.

**A Caddy on the host:** check the stack answers on loopback first:

```bash
curl -s -o /dev/null -w 'proxy %{http_code}\n' http://127.0.0.1:4180/ping; curl -s -o /dev/null -w 'keycloak %{http_code}\n' http://127.0.0.1:8081/auth/realms/Grant-Sift; curl -s -o /dev/null -w 'grafana %{http_code}\n' http://127.0.0.1:3000/grafana/api/health
```

Back up the existing Caddyfile, replace the site block with
[Caddyfile.host-example](https://github.com/ncsa/grant-sift/blob/main/docker/compose/Caddyfile.host-example) (your domain, your ports),
then validate and reload. A failed validation leaves the running Caddy alone,
and the existing certificate for the name is reused.

```bash
sudo cp -p /etc/caddy/Caddyfile /etc/caddy/Caddyfile.before-grant-sift
```

```bash
sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile && sudo systemctl reload caddy
```

If you stopped another app to free the name, stop it with plain
`docker compose down`, never `down -v`, so its data survives a rollback.

## 7. Optional: turn off self-registration

The realm is imported with self-registration on, as on Kubernetes. If you'd
rather add people yourself, turn it off from the VM. The admin password is read
from `.env` and never printed:

```bash
docker compose exec keycloak /opt/keycloak/bin/kcadm.sh config credentials --server http://localhost:8080/auth --realm master --user admin --password "$(grep '^KEYCLOAK_ADMIN_PASSWORD=' .env | cut -d= -f2-)"
```

```bash
docker compose exec keycloak /opt/keycloak/bin/kcadm.sh update realms/Grant-Sift -s registrationAllowed=false
```

List the accounts, and delete any you don't recognize
(`kcadm.sh delete users/<id> -r Grant-Sift`):

```bash
docker compose exec keycloak /opt/keycloak/bin/kcadm.sh get users -r Grant-Sift --fields id,username,email,createdTimestamp
```

Add people yourself. The temporary password must be changed at first login:

```bash
docker compose exec keycloak /opt/keycloak/bin/kcadm.sh create users -r Grant-Sift -s username=<user> -s email=<email> -s enabled=true && docker compose exec keycloak /opt/keycloak/bin/kcadm.sh set-password -r Grant-Sift --username <user> --new-password '<temporary>' --temporary
```

In the admin console, `https://<domain>/auth/admin`, the bootstrap `admin` shows
as a *temporary* admin. It has full rights; the console lists realms under
**Manage realms** in the sidebar. Create a permanent admin in the `master`
realm and delete the temporary one when convenient.

## 8. Check

1. `https://<domain>`: sign in, and the dashboard loads.
2. `https://<domain>/grafana`: the Ops & Signal board loads without a login.
   **Sign in with Keycloak** gives Editor.
3. **Laptop**, the MCP server:

   ```bash
   claude mcp add --transport http grant-sift https://<domain>/mcp --client-id grant-sift-mcp --callback-port 33418
   ```

4. Grafana stays empty until telemetry exists. It is written at the end of
   each nightly run, so fill today's point now:

   ```bash
   docker compose exec app python run.py telemetry
   ```

   Each panel then shows one point, and the lines grow by a point per night.

## The nightly run

There is no cron job. The app container runs the pipeline itself at
`GRANT_SIFT_DAILY_AT` (default `04:00`) in `GRANT_SIFT_DAILY_TZ` (default
`America/Chicago`): ingest, then scoring, digests, and telemetry last.

With `GRANT_SIFT_DAILY_CATCHUP=on` (the default) it also runs 2 minutes after
startup whenever the last run is more than 20 hours old. That way, a restart
across 04:00 doesn't skip a day, but it also means the first start of a seeded
or stale database starts a full run at once. Set it to `off` and recreate
the app (`docker compose up -d app`) to wait for the scheduled time; stopping
a run part-way is safe.

To see where a run is, filter out the web requests:

```bash
docker compose logs -t --since 30m app | grep -vE '"(GET|POST|PUT) /' | tail -30
```

The stages log in order: one line per source, then scoring, then digests, and
`telemetry: N row(s) for …` last. Log timestamps are UTC; the schedule is in
`GRANT_SIFT_DAILY_TZ`.

Digests go out only during the nightly run. Subscribing does not send
anything. To test mail without waiting (this emails every subscriber of that
feed):

```bash
docker compose exec app python run.py digest --feed closing-soon --since 30 --send
```

## Day to day

| | |
|---|---|
| Logs | `docker compose logs -f app` |
| Status | `docker compose exec app python run.py status` |
| Update | `git pull && docker compose pull && docker compose up -d` |
| Stop | `docker compose down`. **Never `down -v`**, which deletes the data. |

Back up the named volumes; nothing does it for you:

- `grant-sift_data`: the Grant Sift database
- `grant-sift_keycloak_db`: users and the realm
- `grant-sift_grafana_data`: Grafana users and settings

`caddy_data` holds certificates, which are reissued if lost.

---

Source: [`docker/compose/DEPLOY.md`](https://github.com/ncsa/grant-sift/blob/main/docker/compose/DEPLOY.md) in the repo. Change it there, then update this page.
