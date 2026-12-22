# VPS operations — portfolio (admin + front)

- **Snapshot:** 2026-12-22 21:55 NPT (Asia/Kathmandu)
- **Host:** `PersonalVPS` (Ubuntu 24.04.4 LTS, shared)
- **Apps in scope:** `portfolio-admin` (Payload CMS, port 3001) and `portfolio-front` (Next.js public site, port 3002)

This is the VPS-level runbook for the portfolio stack. App-level deployment
and troubleshooting stay in
[`portfolio-admin/DEPLOY.md`](../DEPLOY.md),
[`portfolio-admin/RUNBOOK.md`](../RUNBOOK.md),
[`portfolio-front/DEPLOY.md`](../../portfolio-front/DEPLOY.md) and
[`portfolio-front/RUNBOOK.md`](../../portfolio-front/RUNBOOK.md).

> **The VPS is shared with other apps and sites.** Never run `pm2 reload all`,
> `pm2 delete all`, restart Redis, or reload nginx without `nginx -t`. Use PM2
> app names, not numeric IDs (IDs change when processes are recreated).

---

## 1. TL;DR

| Item | Value |
|---|---|
| SSH | `ssh PersonalVPS` (root, key-only) |
| Admin UI | `https://aayurtshrestha.com.np/admin/admin` (also `https://rujamaharjan.com.np/admin/admin`) |
| Admin shortcut | `/admin` and `/admin/` return `302` → `/admin/admin` |
| Admin API | `https://aayurtshrestha.com.np/admin/api/` |
| Public front | `https://aayurtshrestha.com.np/`, `https://rujamaharjan.com.np/` (+ `www`), `https://www.aayurtshrestha.com.np/` |
| PM2 apps | `multi-tenant-portfolio` (admin, 3001), `portfolio` (front, 3002) |
| Runtime | PM2 daemon under Node 18; both portfolio apps pinned to Node 24.13.1 |
| Database | Neon Postgres (managed, external) — not on this VPS |
| Deploy | GitHub Actions on push to `main`; local `scripts/deploy-standalone.sh` as fallback |
| Boot persistence | `pm2-root.service` (systemd) enabled 2026-12-22; **not reboot-tested yet** |
| Media | `/var/www/portfolio-admin/public/media` — disk-only, not in git |
| Smoke check | Front `/` → 200; admin `/admin/api/tenants?limit=1` → 200 (no dedicated health endpoint yet) |

Do not push to `main` in either repo just to "save" work — it deploys to
production. Nginx, TLS and DNS are **not** updated by the app pipelines.

---

## 2. Host and constraints

- Ubuntu 24.04.4 LTS, 1 vCPU, 1,855 MB RAM, 58 GB disk (36 GB used / 22 GB free
  at the snapshot). Memory availability has been observed anywhere from ~0.3 GB
  to ~0.9 GB; it is the tightest resource.
- Do **not** run `next build`, `pnpm install`, or other heavy builds on the VPS.
  Builds belong on the GitHub runner (CI) or locally. The only server-side build
  step is the admin's `sharp` rebuild, which must run under Node 24.
- Node versions installed:
  - system: **18.19.1** (`/usr/bin/node`) — runs the PM2 daemon
  - nvm: **20.20.2**, **24.13.1**
  - portfolio ecosystems pin `/root/.nvm/versions/node/v24.13.1/bin/node`.
  - Other apps depend on their own interpreters/runtime assumptions. Don't
    replace `/usr/bin/node`, remove nvm versions, or reinstall PM2 without
    checking every app in `pm2 ls`.
- The VPS also runs non-portfolio PM2 apps (`syasha-samaj` on Node 18;
  `syasha-samaj-staging`, `astro-backend`, `astro-web` on Node 24) and other nginx sites
  (`8848.aayurtshrestha.com.np`, `astro.ratosuryaonline.com`,
  `kandsbeauty.com.np`, `ratosuryaonline.com`, `reely.ratosuryaonline.com`,
  `staging.syasyahsamaj.com`, `syasyahsamaj.com`). Other listeners
  (3006, 3007, 3099, 8085, 8086, Redis 6379) are not part of the portfolio
  stack. Leave them alone.
- Read-only helper `portfolio-mcp` is not deployed by these pipelines.
- A `pm2-root` systemd unit was installed on 2026-12-22 (see §4). The root cron
  entry still exists for syasha monitoring. Neither should be removed casually.

---

## 3. Access, ownership and secrets

- **SSH:** `ssh PersonalVPS` (alias in the local `~/.ssh/config`). Root login is
  key-only: `PermitRootLogin without-password`, `PasswordAuthentication no`,
  `PubkeyAuthentication yes`. `fail2ban` is active for `sshd`; `ufw` is
  inactive. CI connects using the `VPS_HOST` / `VPS_USER` /
  `VPS_SSH_PRIVATE_KEY` secrets — never hardcode the IP in configs or docs.
- **Local workspace** is `/Users/aayurtshrestha/Projects/self/porfolio`. It is
  not a git repository itself; the three subdirectories are independent repos.
- **Ownership on the VPS** (as observed): deploy roots and the front `.env`
  belong to uid 501 (`staff`); the admin `.env` is root-owned; the PM2 daemon
  and its apps run as **root**. Don't blindly `chown` deploy files.
- **Secrets live in** `/var/www/portfolio-admin/.env`, `/var/www/portfolio/.env`
  and GitHub repository secrets. This document lists key names only. Never
  commit, print, or paste values. Env backups are under `/root/env-backups`
  (root-only, mode 600 files); treat them as secret material.
- Admin app can write media to `/var/www/portfolio-admin/public/media`
  (`MEDIA_STATIC_DIR`). The deploy does not touch that directory.

### Directory layout

```text
/var/www/portfolio-admin/             admin deploy root
  .env                                admin runtime secrets (root-owned, never synced)
  ecosystem.config.cjs
  .next/standalone/                   deployed Next.js bundle
  public/media/                       authoritative uploaded media (50 MB / 408 files at snapshot)
  public/images/
/var/www/portfolio/                   front deploy root
  .env                                front runtime env (rewritten by CI; uid 501)
  ecosystem.config.cjs
  .next/standalone/                   deployed Next.js bundle
  data/                               visits runtime data (VISITS_DIR; root-owned; visits.jsonl)
/etc/nginx/sites-enabled/
  aayurtshrestha.com.np
  rujamaharjan.com.np
/root/nginx-backups/                  manual nginx config backups
/root/env-backups/                    manual front .env backup from 2026-12-22
/etc/systemd/system/pm2-root.service  PM2 boot unit (enabled)
/root/pm2-monitor.sh                  syasha-only health monitor (root cron)
/root/.pm2/                           daemon socket, dump.pm2, logs/
```

---

## 4. Request path and processes

### Hosts served here

| Public host | DNS / edge | Ends up at |
|---|---|---|
| `aayurtshrestha.com.np` | Cloudflare proxy | nginx → admin/front (tenant `aayurtshrestha`) |
| `www.aayurtshrestha.com.np` | **direct A record to the VPS** (not Cloudflare) | same nginx config |
| `rujamaharjan.com.np`, `www.rujamaharjan.com.np` | Cloudflare proxy | nginx → admin/front (tenant `ruja`) |
| `aayushshrestha.com` (+ `www`) | Cloudflare; not this portfolio nginx | unrelated site; **no `aayush` tenant exists** |

```text
client
  │
  ├─ Cloudflare proxy (apex + www ruja)  ─┐
  └─ direct DNS (www.aayurtshrestha)      ─┼─► nginx :80/:443
                                            │   sites-enabled/aayurtshrestha.com.np
                                            │   sites-enabled/rujamaharjan.com.np
                                            │
                                            ├─ exact /admin, /admin/ ──► 302 /admin/admin
                                            ├─ /admin/ ─────────────────► 127.0.0.1:3001  multi-tenant-portfolio
                                            └─ / ───────────────────────► 127.0.0.1:3002  portfolio
                                                                            ├─ Payload API: https://…/admin/api
                                                                            └─ Neon Postgres (external)
```

There is no portfolio `default_server`. A request to the VPS with an
unrecognised `Host` falls to the first-loaded server block (the `8848` static
site), not to this stack. Use a `Host`-specific check when diagnosing DNS/edge
problems.

### Tenant resolution (front)

`portfolio-front/src/utils/getSlug.ts` resolves the tenant from the request
`Host` by **substring match** against the build-time
`NEXT_PUBLIC_DOMAIN_LIST`, falling back to `NEXT_PUBLIC_SLUG`:

- `rujamaharjan.com.np` (and `www.rujamaharjan.com.np`) → `ruja`
- everything else reaching the front, including both `aayurtshrestha` hosts →
  `aayurtshrestha` (the current fallback/baked slug)
- `aayushshrestha.com` is still listed in the domain map with slug `aayush`,
  but no such tenant exists and the host is not routed here. That entry is
  stale — do not add routing for it without deciding ownership and seeding a
  tenant.

`NEXT_PUBLIC_*` values are **baked at build time**. Editing the server `.env`
alone does not change tenant resolution; redeploy with the correct build-time
value.

### PM2 apps in scope

| PM2 name | Role | Port | Deploy root | Node |
|---|---|---|---|---|
| `multi-tenant-portfolio` | Payload admin + content API | 3001 | `/var/www/portfolio-admin` | **24.13.1** (pinned in ecosystem) |
| `portfolio` | Public front | 3002 | `/var/www/portfolio` | **24.13.1** (pinned in ecosystem) |

At the snapshot: both online, 0 restarts for the admin since it was started, and
the front had been up since 2026-11-23. IDs were 13 and 11; ignore IDs and use
names. Both ecosystems use **fork mode** and pass `--env-file=.env`; keep it
that way (cluster mode ignores `interpreter`, and Node 18 cannot parse
`--env-file`). Each sets a 300 MB heap cap and a 1 GB `max_memory_restart`.

Other apps on the box (`syasha-samaj` on Node 18; `syasha-samaj-staging`,
`astro-backend`, `astro-web` on Node 24) are out of scope; don't reload them
when fixing the portfolio.

### Boot and persistence

There was **no systemd unit or `@reboot` entry** before 2026-12-22. The root
cron job started the PM2 daemon (via `pm2 jlist`) but did not call
`pm2 resurrect`. PM2's daemon does not auto-resurrect a saved dump on start, so
a reboot started only what cron or a human started. This explains how a reboot
could leave the admin missing while the already-running front stayed up; it does
not prove when the admin originally stopped.

On 2026-12-22, `/etc/systemd/system/pm2-root.service` was installed and
**enabled** (via `pm2 startup systemd -u root --hp /root`):

- `ExecStart=/usr/local/lib/node_modules/pm2/bin/pm2 resurrect`
- `PM2_HOME=/root/.pm2`, `PIDFile=/root/.pm2/pm2.pid`, `Type=forking`,
  `WantedBy=multi-user.target`
- Uses the system PATH (Node 18 for the daemon); apps still use their pinned
  Node 24.
- The currently running daemon was started by cron, so the unit currently
  reports `active=inactive` while `is-enabled=enabled`. It takes over at the
  next boot. This has **not** been reboot-tested.

Operational rules:

1. After any command that changes the PM2 process list (add/remove/rename/start),
   run `pm2 save`. The workflows do this; manual starts do not automatically.
2. The dump `/root/.pm2/dump.pm2` is the resurrection source. Keep it current.
3. After the next reboot (or next maintenance window), verify.
4. The root cron entry `* * * * * /root/pm2-monitor.sh` remains. It is a
   **syasha-samaj-only** monitor (offline/restart/memory/health via ntfy); it
   does not watch the portfolio apps.

Post-reboot / boot verification:

```sh
ssh PersonalVPS
systemctl is-enabled pm2-root
systemctl status pm2-root --no-pager
pm2 ls
curl -s -o /dev/null -w "admin:%{http_code}\n" "http://localhost:3001/admin/api/tenants?limit=1"
curl -s -o /dev/null -w "front:%{http_code}\n" http://localhost:3002/
```

If the unit failed but the daemon is up, run `pm2 resurrect && pm2 save` and
check `journalctl -u pm2-root -n 100 --no-pager`. If the unit failed and no
daemon is running, start the daemon (`pm2 ls` starts it) and then resurrect.

### Safe PM2 commands

```sh
ssh PersonalVPS
pm2 ls                                            # names + state, no secrets
pm2 describe multi-tenant-portfolio
pm2 logs multi-tenant-portfolio --lines 100       # Ctrl-C to detach
pm2 logs portfolio --lines 100
pm2 reload ecosystem.config.cjs --only multi-tenant-portfolio --update-env
pm2 save

# front (workflow uses delete+start; a restart is usually enough for an outage):
cd /var/www/portfolio && pm2 restart portfolio

# full workflow-equivalent replacement (short outage):
cd /var/www/portfolio
pm2 delete portfolio 2>/dev/null || true
pm2 start ecosystem.config.cjs && pm2 save
```

Never use `pm2 reload all`, `pm2 restart all`, `pm2 delete all`, or
`pm2 flush` on this shared box. Never run `pm2 kill` unless you are deliberately
stopping every managed app and will resurrect immediately.

---

## 5. Deploying

### GitHub Actions (primary)

Both repos deploy on **push to `main`** and via manual **Actions → Deploy → Run
workflow**. Each has a single concurrency group; deployments are not cancelled
mid-flight. Pushing to `main` is a production deployment.

| Secret | Repo | Purpose |
|---|---|---|
| `VPS_HOST`, `VPS_USER`, `VPS_SSH_PRIVATE_KEY` | both | SSH from the runner |
| `DATABASE_URI`, `PAYLOAD_SECRET`, `NEXT_PUBLIC_SERVER_URL`, `NEXT_PUBLIC_SLUG`, `CRON_SECRET`, `PREVIEW_SECRET` | admin | Build + API/auth config |
| `FIREBASE_SERVICE_ACCOUNT`, `NEXT_PUBLIC_FIREBASE_*` (API key, auth domain, project id, storage bucket, messaging sender id, app id, measurement id, VAPID key), `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | admin | Firebase / Better Auth / Google OAuth (empty allowed if unused) |
| `NEXT_PUBLIC_API`, `NEXT_PUBLIC_SLUG`, `NEXT_PUBLIC_DOMAIN_LIST`, `PAGE_ACCESS_PASSWORD` | front | Build-time tenant/API config + password gate |

The full current lists are in the workflow headers:
`portfolio-admin/.github/workflows/deploy.yml` and
`portfolio-front/.github/workflows/deploy.yml`. Secret **names** can be viewed
in repo **Settings → Secrets and variables → Actions**, but secret **values are
write-only**: GitHub never displays them again and `gh secret list` prints only
names and update times (it returned 403 here because of local token scopes). To
change a value, overwrite it in Settings or with `gh secret set`; you cannot
read it back to "double-check". Confirm the effect from a deploy's behavior,
not by inspecting the old value.

**Admin deploy workflow** (`portfolio-admin/.github/workflows/deploy.yml`,
job `build-and-deploy`):

1. Build, lint, generate types on Node 24 on the runner using the admin secrets.
   The build has the production `DATABASE_URI`/Payload secrets in its
   environment.
2. Assemble `.next/standalone/`; rsync it to
   `/var/www/portfolio-admin/.next/standalone/`.
3. Rebuild `sharp` **on the VPS under Node 24** (ABI pin; a runner-built native
   binary segfaults under Node 24 at runtime).
4. Sync `ecosystem.config.cjs`, `pm2 reload --only multi-tenant-portfolio
   --update-env` (or `pm2 start --only …` if absent), `pm2 save`.
5. Report `admin api:200` (curl without `-f`; **informational only** — the job
   can still be green on a non-2xx).

The server-side admin `.env` is **never overwritten** by the pipeline. Change
runtime values or secrets directly in `/var/www/portfolio-admin/.env` (root) and
reload the app; keep a root-only backup first.

**Front deploy workflow** (`portfolio-front/.github/workflows/deploy.yml`,
job `build-and-deploy`):

1. Build, lint on Node 24 from GitHub secrets with prod fallbacks
   (`NEXT_PUBLIC_API=https://aayurtshrestha.com.np/admin`,
   `NEXT_PUBLIC_SLUG=aayurtshrestha`, a Ruja/Aayush domain list).
2. Assemble `.next/standalone/`; rsync **with `--delete`** into
   `/var/www/portfolio/.next/standalone/` (only the bundle directory; deploy
   root, `.env`, and `data/` are not deleted).
3. Rewrite `/var/www/portfolio/.env` with this precedence per key:
   non-empty GitHub secret → existing server value → prod default.
   `PAGE_ACCESS_PASSWORD` is preserved from the server when the secret is empty.
4. Copy the ecosystem and run `pm2 delete portfolio` + `pm2 start` + `pm2 save`
   (short restart window).
5. Report `front:200` — also **informational only** (no `-f`).

The server `.env` keys currently are `NEXT_PUBLIC_API`, `NEXT_PUBLIC_SLUG`,
`NEXT_PUBLIC_DOMAIN_LIST`, `VISITS_DIR=/var/www/portfolio/data`, and
`PAGE_ACCESS_PASSWORD`. Optional `ANALYTICS_TOKEN` is documented but not
currently set on the server and is not managed by the workflow.

Build-time vs runtime traps:

- `NEXT_PUBLIC_*` are **baked into the bundle**. Changing them in the server
  `.env` or in the workflow's env-write step does not change the running app
  until a rebuild/deploy. The build step is authoritative.
- Both the workflow and the local deploy script now default the slug to
  `aayurtshrestha`. Previously the fallback was the obsolete `aayurt`, and the
  local script also let a local `.env` domain map (with `localhost`) leak into
  production builds. The 2026-12-22 source edits fix both; the live server
  `.env` was corrected to `aayurtshrestha` (backup:
  `/root/env-backups/portfolio.env.20261222-213301.bak`).
- A **non-empty** GitHub `NEXT_PUBLIC_SLUG` secret still overrides the corrected
  fallback. Secrets are write-only, so the old value cannot be read in Settings
  or through `gh` (`gh secret list` returned 403 here and never shows values
  anyway). Before the next front deploy, **overwrite** `NEXT_PUBLIC_SLUG` with
  `aayurtshrestha` (re-setting an already-correct value is harmless) and confirm
  the live site after deployment. Do the same for any other front build secret
  you are unsure about.
- CI's Verify checks are informational; check the job log and verify the site
  yourself after a deploy.

### Database migrations

Deploys do **not** run Payload migrations. Production Neon's migrations table
has only the `dev` entry while the repo contains `20260602_add_tenant_indexes`
and later schema work; blindly running `pnpm payload migrate` risks a failed or
duplicate migration. Treat schema changes as maintenance-window work with a
tested restore path (see `portfolio-admin/RUNBOOK.md` and ADR-0002).

### Local fallback deploys

Only when Actions is unavailable or a controlled manual deploy is needed; both
require a clean local build and are uncommitted/unreviewed from CI's point of
view.

- **Admin:** `sh scripts/deploy-standalone.sh PersonalVPS` (canonical; builds
  locally, ships only the standalone bundle, keeps the server `.env`). Run
  `pnpm lint && pnpm build` first. The legacy root `./deploy-personalvps.sh` is
  deprecated — it hardcodes the old `aayurt` slug, rewrites the local `.env`,
  and has Node-18-era assumptions. Don't use it.
- **Front:** `sh scripts/deploy-standalone.sh PersonalVPS` (or
  `--local-only` to build only). It now builds with explicit production
  `NEXT_PUBLIC_*` values from the `PROD_*` variables at the top of the script
  (overridable by exporting them), writes the same values to the server `.env`,
  then `pm2 delete` + `pm2 start`. The old local `.env`-leak behaviour is
  fixed.
- Neither local script runs CI's lint gate automatically; do it before running
  them.

Deploy order when both apps change: admin first, then front. Nginx/TLS/DNS
changes are separate manual steps.

### Rollback

There is no versioned standalone artifact or automated rollback. The rollback
is to redeploy the last known-good commit:

- CI: `git revert <bad-commit>` (or otherwise restore the last good source) and
  push to `main`, or run the workflow from a good commit on a branch.
- Local: check out the known-good commit and run the local deploy script.
- Keep the previous PM2/nginx config updates small so a rollback is a short,
  well-understood change.

### Nginx is not deployed by CI

Any route, hostname, redirect or certificate change is manual; see the next
section. The app pipelines only ship bundles and PM2 configs.

---

## 6. nginx, DNS and TLS

### Routing (both portfolio sites)

Both `/etc/nginx/sites-enabled/aayurtshrestha.com.np` and
`/etc/nginx/sites-enabled/rujamaharjan.com.np` use the same shape:

```nginx
server_name aayurtshrestha.com.np www.aayurtshrestha.com.np;   # or rujamaharjan…

location = /admin  { return 302 /admin/admin; }
location = /admin/ { return 302 /admin/admin; }
location /admin/   { proxy_pass http://localhost:3001; ... }   # admin
location /         { proxy_pass http://localhost:3002; ... }   # front
```

Why: Payload runs under Next's `basePath: /admin` and its admin route is
`/admin`, so the real UI URL is `/admin/admin`. Without the exact-match
redirects, `/admin/` looped (nginx proxied it to the admin app, which redirected
to `/admin/admin`, which matched `/admin/` again), and `/admin` would fall
through to the front's `/`. The two `location =` blocks **must remain above** the
`/admin/` prefix proxy. API and static media under `/admin/...` are unaffected by
the redirects.

Verified 2026-12-22: `/admin` and `/admin/` → 302 → `/admin/admin` 200;
`/admin/admin/login` 200; `/admin/api/tenants?limit=1` 200 on both hosts.

### Changing nginx

```sh
ssh PersonalVPS
install -d -m 700 /root/nginx-backups
cp -a /etc/nginx/sites-enabled/aayurtshrestha.com.np \
  /root/nginx-backups/aayurtshrestha.com.np.$(date +%s).bak
# edit, then:
nginx -t && systemctl reload nginx
```

- Backups from the 2026-12-22 work are in `/root/nginx-backups/`
  (`*.pre-dup-fix.bak`, `*.pre-admin-redirect.bak`).
- Keep exactly one `listen 80;` per server block; a duplicate listen was removed
  from the Ruja config on 2026-12-22 (`nginx -t` is warning-free now).
- Don't remove the admin exact-match redirects unless the UI route is
  intentionally changed everywhere (docs, nginx, tests).
- After any change, test with a Host-specific curl from outside (via
  Cloudflare/DNS) and directly against the origin if needed.

### Certificates

- `certbot.timer` is active; certs renew automatically. Renewal needs port 80
  reachable and DNS still pointing at this VPS.
- At the snapshot (2026-12-22): cert for `aayurtshrestha.com.np` expires
  **2027-03-14**; cert for `rujamaharjan.com.np` expires **2027-02-27**.
  Certbot reports all managed certificates valid.
- Check: `certbot certificates`; dry run: `certbot renew --dry-run`.
- Don't disable the timer or block ACME paths in nginx/Cloudflare. If an origin
  cert expires, browsers see a HTTPS error even though Cloudflare is healthy.

### DNS / Cloudflare notes

- Apex `aayurtshrestha.com.np`, Ruja apex + `www`, and Aayush apex + `www` are
  Cloudflare-proxied.
- **`www.aayurtshrestha.com.np` is a direct A record to the VPS**, so it bypasses
  Cloudflare. It still serves the site correctly with the same nginx config and
  certificate. This is an inconsistency, not a current outage; see gaps.
- Keep Cloudflare SSL/TLS mode at **Full (strict)** (or at least Full) while the
  origin serves HTTPS with a valid Let's Encrypt cert. Do not switch to
  Flexible.
- `aayushshrestha.com` is not configured in this VPS's portfolio nginx and has
  no `aayush` tenant in the portfolio database. At the snapshot, Cloudflare
  serves an unrelated "Afno Events" site there, while a direct Host-header
  request to this VPS falls to the default 8848 site. It is out of scope for
  this stack; the stale front domain-map entry is noted in §4.
- Cloudflare proxies hide the origin; the direct `www` record is an origin
  exposure route. Treat the origin as internet-reachable when changing firewall
  or access rules.

---

## 7. Data

### Production database

- Managed **Neon Postgres** (external; connection string in the admin server
  `.env` as `DATABASE_URI`). Only the admin app talks to it; the front consumes
  the admin API. No database runs on the VPS for production.
- Snapshot taken from a Neon dump restored locally on 2026-12-22: 88 tables;
  tenants `aayurtshrestha` (id 11), `ruja` (id 12), `/` (id 13, "Home"); 9
  projects, all under `aayurtshrestha`. IDs and counts can change.
- No VPS-side database backup job. Neon's own history/PITR depends on the plan
  and has not been verified here. A one-off dump was used for the local restore;
  it was removed from `/tmp` afterwards. Establish a periodic `pg_dump` if
  Neon's window is insufficient, and test a restore.
- Do not run `payload migrate` blindly. See §5 and ADR-0002.

### Media and runtime data

- Uploaded media is authoritative only at
  `/var/www/portfolio-admin/public/media` (50 MB, 408 files at snapshot). It is
  gitignored, uploaded by editors through the admin, and excluded from app
  deploys. `public/images` is treated the same way.
- Local pull:
  `cd portfolio-admin && sh scripts/sync-media.sh` — rsyncs `media/` and
  `images/` from the VPS into `public/`, with `--delete`. This is one-way
  (VPS → local) and is **not a backup** unless run on a schedule and stored
  offsite. A local copy existed at the snapshot (49 MB, 408 files for media).
- Front runtime data lives in `/var/www/portfolio/data` (`VISITS_DIR`), not in
  the database. At the snapshot it was root-owned and contained `visits.jsonl`
  (~600 KB). Back it up with media if visit analytics matter.
- There is no offsite backup of media or `data/` configured here. Losing the VPS
  disk (or deleting these directories) loses them.

### Local development (for contrast)

- Local Postgres 18.6 has a database named `portfolio` restored from the Neon
  dump on 2026-12-22 (88 tables; same tenants/projects as production). It
  contains production content — treat it as sensitive; do not expose it or
  commit credentials. This local DB is not used by production.
- Local ports in this workspace: admin dev on **3000**, front dev on **3002**
  (because 3001 is occupied by an unrelated local service). Production is
  3001/3002 on the VPS; don't confuse the two when curling or editing nginx.
- Local `.env` files differ from production; production behavior comes from the
  deployed bundle and server `.env`. The local front fallback build used to bake
  a `localhost` domain-map entry from local `.env`; that leak is fixed in
  `scripts/deploy-standalone.sh` and will disappear from the bundle on the next
  deploy.

---

## 8. Health checks and logs

### HTTP checks

```sh
# Public (through Cloudflare for the apex; -L follows /admin redirects)
curl -s -o /dev/null -w "front apex: %{http_code}\n"      https://aayurtshrestha.com.np/
curl -s -o /dev/null -w "front ruja: %{http_code}\n"      https://rujamaharjan.com.np/
curl -s -o /dev/null -w "front www:  %{http_code}\n"      https://www.aayurtshrestha.com.np/
curl -sL -o /dev/null -w "admin UI:   %{http_code} %{url_effective}\n" https://aayurtshrestha.com.np/admin
curl -s -o /dev/null -w "admin API:  %{http_code}\n"      "https://aayurtshrestha.com.np/admin/api/tenants?limit=1"

# On the VPS (origin; bypasses Cloudflare/edge caching)
curl -s -o /dev/null -w "admin origin: %{http_code}\n" "http://localhost:3001/admin/api/tenants?limit=1"
curl -s -o /dev/null -w "front origin: %{http_code}\n" http://localhost:3002/
```

Expected from the 2026-12-22 snapshot: front apex/ruja/www 200; `/admin` and
`/admin/` end at 200 `/admin/admin`; admin API 200; origin checks 200. A
Cloudflare 5xx can still be an origin failure behind a working localhost check —
check both.

### Logs

```sh
ssh PersonalVPS
pm2 logs multi-tenant-portfolio --lines 100
pm2 logs portfolio --lines 100
tail -n 100 /var/log/nginx/error.log
tail -n 100 /var/log/nginx/access.log
journalctl -u nginx -n 100 --no-pager
journalctl -u pm2-root -n 100 --no-pager
```

PM2 logs are under `/root/.pm2/logs` and were **217 MB** at the snapshot. There
is no log rotation configured. Don't paste env values or full `.env` contents
into logs/tickets; grep for key names without values when triaging.

---

## 9. Recovery runbook

### Admin UI/API 502 or missing from `pm2 ls`

1. `pm2 ls` — is `multi-tenant-portfolio` present/online?
2. If absent:
   ```sh
   cd /var/www/portfolio-admin
   pm2 start ecosystem.config.cjs --only multi-tenant-portfolio
   pm2 save
   ```
   (This is the exact failure fixed on 2026-12-22; the ecosystem pins Node 24.)
3. `pm2 logs multi-tenant-portfolio --lines 100` and check for
   `ReferenceError: File is not defined` (Node 18 — interpreter pin missing),
   `bad option: --env-file` (Node 18), or silent sharp segfaults (sharp built
   under the wrong ABI; re-run the Node 24 sharp rebuild).
4. Check the server `.env` exists and `DATABASE_URI` is reachable (Neon).
5. Check nginx `curl http://localhost:3001/admin/api/tenants?limit=1`; reload
   nginx only after `nginx -t`.

### Front 502 / missing

1. `pm2 ls`; if absent:
   ```sh
   cd /var/www/portfolio
   pm2 start ecosystem.config.cjs
   pm2 save
   ```
2. `pm2 logs portfolio --lines 100`; verify Node 24 was used and `.env` exists.
3. Confirm admin API is reachable on the origin (front degrades to empty on
   fetch failure, but some paths still throw).
4. Nginx must route `/` to 3002 and `/admin/` to 3001.

### `/admin` loops or shows the front

- Confirm the exact-match `location = /admin` and `location = /admin/` blocks
  exist in both portfolio nginx files, above `location /admin/`, then
  `nginx -t && systemctl reload nginx`.
- On local dev (no nginx) go directly to `/admin/admin`.

### After a reboot

- Check `systemctl status pm2-root` and `pm2 ls`; the unit should have
  resurrected the saved apps. If not, `pm2 resurrect`, then `pm2 save`.
- Verify both portfolio origins and public hosts with §8; check certs still
  valid; check `/root/pm2-monitor.sh` cron still running.
- The first boot with the unit is untested; report any discrepancy so the
  unit/dump can be fixed.

### Certificate or TLS failure

- `certbot certificates` and `certbot renew --dry-run`.
- Ensure DNS still points at the VPS and port 80 is open/reachable; don't block
  `/.well-known/acme-challenge/` in nginx or Cloudflare.
- `journalctl -u certbot.timer` / certbot logs for renewal errors.

### Wrong tenant or apex 404 after a deploy

- `NEXT_PUBLIC_SLUG` / `NEXT_PUBLIC_DOMAIN_LIST` are build-time. Check the
  deployed bundle's baked values and query the tenant list from the admin API.
  GitHub secrets are write-only, so if the baked value is wrong, overwrite the
  secret and redeploy (don't try to inspect the old value). Apex fallback must
  be `aayurtshrestha`; Ruja hostnames must map to `ruja`.
- Rebuild/redeploy with the correct values; editing only `.env` is not enough.

### Disk or log pressure

- First check `du -sh /root/.pm2/logs`, `df -h /`, nginx logs and the deploy
  roots. Don't delete active logs or `public/media`. Log rotation is not yet
  configured; see gaps.

---

## 10. Security notes

- Root SSH is key-only; password auth is disabled; fail2ban guards sshd.
  Preserve this when changing access. `ufw` is currently inactive — see gaps.
- Production secrets are in server `.env` files and GitHub Actions secrets, not
  in git or docs. `.env` backups under `/root/env-backups` are root-only, mode
  600; rotate credentials if a backup or the VPS is exposed.
- Media uploads and the admin API are the main app attack surface; keep Payload
  and dependencies updated and rely on Cloudflare for the proxied hosts. Note
  that `www.aayurtshrestha.com.np` bypasses Cloudflare and reaches the origin
  directly.
- The shared box runs other production sites. Least-privilege/own-service only:
  `pm2` operations with `--only <portfolio app>`, no Redis flush, no global
  package upgrades, no nginx reload without `nginx -t`.
- Root cron monitor `/root/pm2-monitor.sh` writes/uses an ntfy topic and checks
  syasha only; don't change its thresholds or remove it while working on the
  portfolio.

---

## 11. Known gaps and next steps

| Priority | Gap | Why it matters | Suggested next step |
|---|---|---|---|
| High | Boot persistence not reboot-tested | Admin was found missing and nothing auto-resurrected it; the new unit is now the only boot mechanism | Next maintenance window: reboot (or test the unit) and run the post-reboot checklist; confirm the saved apps return |
| High | No portfolio monitoring/alerting | Admin outage was silent; the only monitor watches syasha | Add external uptime checks for front `/` + admin API and an alert channel (ntfy/email); optionally extend monitoring |
| High | Front slug GitHub secret may still be stale (values are write-only) | If `NEXT_PUBLIC_SLUG` is still `aayurt`, it overrides the new fallback and breaks the apex | Overwrite repo secret `NEXT_PUBLIC_SLUG` with `aayurtshrestha` before the next front deploy; overwrite the other front build secrets if in doubt |
| High | No automated offsite backups for media/`data/`; Neon restore untested | Losing the VPS disk or Neon history loses content/analytics | Schedule `sync-media.sh`/`data` backup to offsite storage; set up periodic DB dump (if Neon plan needs it) and test a restore |
| Medium | No PM2 log rotation | 217 MB and growing; can fill disk over months | Install/configure `pm2-logrotate` with size/retention, verify no interruption to apps |
| Medium | CI Verify steps fail open | A green deploy can leave a broken site | Add `-f`/retry to the Verify curls or rely on external checks |
| Medium | `www.aayurtshrestha.com.np` bypasses Cloudflare | Origin exposure and inconsistent protection | Proxy the `www` A record through Cloudflare if desired; verify cert/renewal |
| Medium | Migration baseline incomplete (`dev` only; `20260602_add_tenant_indexes` unrecorded) | Running migrations could fail or duplicate changes | Write/test a migration baseline plan on the local clone before any schema deploy |
| Medium | UFW inactive | Host relies on provider/Cloudflare/fail2ban controls | Confirm provider firewall; enable UFW allowing SSH/80/443 and required app ports, tested carefully |
| Low | Stale front domain map (`aayushshrestha.com` → `aayush`), no tenant; `ANALYTICS_TOKEN` absent from server env | Confusing/unused entry; analytics may be off | Remove or seed intentionally; decide if analytics token is needed |
| Low | No base64/versioned deploy artifact or staging | Rollback requires a rebuild; deploy briefly restarts front | Consider artifacts/release tags and a staging target; at minimum keep deploys small and documented |
| Low | Shared 1.8 GB VPS, no swap data/headroom analysis | Memory spikes affect unrelated apps too | Monitor memory; add swap or move heavy work off-box if needed |

---

## 12. Change log

### 2026-12-22 (Asia/Kathmandu)

- **Admin restored:** the admin app was missing from PM2 (502). Added the Node 24
  `interpreter` pin to `portfolio-admin/ecosystem.config.cjs`, synced it, started
  `multi-tenant-portfolio`, verified the API, and ran `pm2 save`.
- **Admin redirects fixed:** nginx configs for both portfolio sites now return
  `302` from `/admin` and `/admin/` to `/admin/admin`, eliminating the redirect
  loop. Backups under `/root/nginx-backups/`.
- **Ruja nginx cleanup:** removed a duplicate port-80 `listen`; `nginx -t` is
  warning-free.
- **Boot persistence added:** installed and enabled `pm2-root.service` (via
  `pm2 startup systemd -u root --hp /root`; this was an unplanned side effect of
  inspection, kept because boot persistence was otherwise absent). Snapshot:
  `enabled`, currently `inactive`; not reboot-tested.
- **Front build/env drift fixed:** changed the CI and local deploy fallbacks
  from `aayurt` to `aayurtshrestha`; the local script now builds with explicit
  prod `NEXT_PUBLIC_*` values instead of leaking local `.env`; corrected the
  live `/var/www/portfolio/.env` slug (backup at
  `/root/env-backups/portfolio.env.20261222-213301.bak`). No app restart was
  needed for the `.env` change; the running bundle was already on the correct
  slug.
- **Local DB restored:** recreated the missing local `portfolio` DB from a Neon
  dump (88 tables; 3 tenants; 9 projects).
- **Docs:** added this file and linked it from the admin README; corrected admin
  UI paths to `/admin/admin`; corrected front dev/test ports to 3002 and
  documented the deploy-time env rules.
- **Verified at ~21:55:** admin `/admin` and `/admin/` → 200 `/admin/admin`;
  `/admin/admin/login` 200; admin API 200; front apex/Ruja/www 200; PM2 all six
  apps online; `nginx -t` clean; certificates valid.
- **Later doc review (same day):** corrected the guidance on GitHub secrets
  (write-only; values cannot be read back), removed an unproven boot-cause
  claim, labelled the existing checks as smoke tests, and tightened a few
  commands and explanations. No production change.
- **Uncommitted:** the source/doc edits in this workspace (admin ecosystem,
  front workflow/script/docs, VPS doc) are uncommitted at the snapshot. No
  GitHub Actions deploy was triggered by this work; production changes were the
  manual PM2/nginx/systemd actions and the front `.env` slug edit above. Commit
  and push deliberately.
- **Deploy hazard until these are committed:** `main` in `portfolio-admin` still
  has the old `ecosystem.config.cjs` without the Node 24 pin, and the admin
  workflow rsyncs that file from the commit being deployed. An admin deploy from
  `main` before the pin is committed/pushed would sync the old config and can
  break the admin again (Node 18 cannot parse `--env-file`). A front deploy from
  `main` before the workflow/script fixes land would use the old `aayurt`
  fallback and default if the relevant secrets are empty. Commit/push these
  fixes before the next deploy of either app.
