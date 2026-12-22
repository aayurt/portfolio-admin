# Deployment — portfolio-admin

Payload CMS backend. Serves the admin UI at `/admin/admin` (`/admin` and
`/admin/` 302 there via nginx) and the content API at `/admin/api/` (consumed
by `portfolio-front`). Proxied by nginx to port 3001.

## Servers

| Alias (ssh)   | Role  | Deploy dir                 | pm2 app                  | Port |
|---------------|-------|----------------------------|--------------------------|------|
| `PersonalVPS` | prod  | `/var/www/portfolio-admin` | `multi-tenant-portfolio` | 3001 |

Front lives at `/var/www/portfolio` (see `portfolio-front/DEPLOY.md`).
SSH entry: `ssh PersonalVPS`.

Shared VPS setup (PM2, nginx, TLS, Cloudflare/DNS, data, recovery):
[docs/VPS.md](./docs/VPS.md).

## Deploy

GitHub Actions (`.github/workflows/deploy.yml`) is the primary path:
push to `main` builds on the runner (linux-x64), rsyncs
`.next/standalone/` to the VPS (server `.env` untouched), rebuilds
sharp **on the server under Node 24**, reloads pm2, and reports a health check
against `/admin/api/tenants?limit=1`. The check is informational — the workflow
does not fail on a non-2xx. Manual trigger via Actions → Deploy.

Local fallback, ship the standalone bundle to the selected server:

```sh
sh scripts/deploy-standalone.sh                 # interactive server picker
sh scripts/deploy-standalone.sh PersonalVPS     # direct
```

`./deploy-personalvps.sh` at the repo root is a legacy wrapper around the
same target — always via the `PersonalVPS` ssh alias, never a hardcoded IP.
Treat it as deprecated: it hardcodes the old `aayurt` slug, rewrites the local
`.env`, and predates the Node 24/sharp pin. Prefer
`scripts/deploy-standalone.sh` (it ships only the standalone bundle).

What it does:

1. `pnpm install --frozen-lockfile` + `pnpm run build` (uses your local `.env`).
2. Assembles `.next/standalone/` (+ `public/`, `.next/static`).
3. rsyncs the bundle to `<server>:/var/www/portfolio-admin/.next/standalone/`
   (server `.env` is never overwritten).
4. Rebuilds `sharp` **on the server under Node 24** (ABI-tied native binding —
   a Node 18 build segfaults silently seconds after boot under Node 24).
5. Syncs `ecosystem.config.cjs`, reloads (or starts) pm2, saves the list.
6. Health-checks `http://localhost:3001/admin/api/tenants?limit=1`.

## Environment

* Build-time: GitHub Actions secrets for CI; local `.env` for the local
  fallback. Never commit secrets — `.env` is gitignored.
* Runtime: server `/var/www/portfolio-admin/.env` (`DATABASE_URI`,
  `PAYLOAD_SECRET`, …). The deploy never syncs `.env`; edit it on the server
  when a runtime value or secret changes.

## Verify

```sh
# /admin and /admin/ 302 to /admin/admin; -L follows the redirect (expect 200).
curl -sL -o /dev/null -w "admin UI: %{http_code}\n" https://aayurtshrestha.com.np/admin/
curl -s -o /dev/null -w "admin API: %{http_code}\n" "https://aayurtshrestha.com.np/admin/api/tenants?limit=1"
ssh PersonalVPS "pm2 describe multi-tenant-portfolio | grep -E 'status|uptime|restarts'"
```

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Cannot find module .../standalone/server.js`, thousands of restarts | No successful build was ever deployed. Run the deploy script. |
| `ReferenceError: File is not defined` | Running under Node 18. `ecosystem.config.cjs` pins `interpreter` to Node 24 — never remove it. |
| Worker Ready, then silent death ~2s later, empty stderr | sharp built for the wrong Node ABI (segfault). Re-run step 4 of the script. |
| `pm2` runs the wrong Node despite `interpreter` | pm2 ignores `interpreter` in `cluster` mode — the config uses `fork`, keep it. |
| Front shows "Server Components render" error | This admin unreachable (`Bad Gateway` in front logs). Fix here, not in the front. |
