# Deployment Guide

This guide covers deploying the Portfolio application on traditional hosting (shared hosting, VPS, or dedicated server).

> **Note:** These instructions assume your local development environment is ready. The server only needs to serve the compiled files.
>
> Deploy can be done:
>
> - **Manually via SSH/FTP** (sections 2–7) — upload files, run migrations by hand
> - **Automatically via GitHub Actions** on tags (section 9) — push a `vX.Y.Z` tag, the workflow deploys
> - **Manually via local script** (section 10) — runs the same deploy steps from your machine, no CI minutes consumed
>
> For a detailed step-by-step checklist, see [backend/DEPLOYMENT_CHECKLIST.md](backend/DEPLOYMENT_CHECKLIST.md).

---

## 1. Prerequisites

- PHP 8.2+
- Composer
- Node.js
- Ionic CLI
- MySQL database (provided by your hosting)
- Domain pointing to your hosting

---

## 2. Backend Deployment  (Manual Complete — Step by Step)

> **This block (sections 2–7) is the MANUAL COMPLETE approach.**
> You upload files yourself (scp/rsync/FTP/panel), SSH into the server, and run every command by hand.
> Use for: first-time setup, no SSH from your machine, or step-by-step server debugging.

### 1. Install Dependencies

```bash
cd backend
composer install --no-dev --optimize-autoloader
```

### 2. Configure Environment

Create the backend environment file from the example and configure it with production values:

```bash
cp .env.production.example .env
```

> Laravel always loads `.env`. The production-specific file is only read when
> the hosting defines `APP_ENV=production` as a real environment variable,
> which shared hosting does not guarantee. That is why `setup.sh` and the
> deploy script both write `backend/.env`: it is the single source of truth
> on the server.

| Variable | Description | Example |
|----------|-------------|---------|
| `APP_NAME` | Application name | `Portfolio` |
| `APP_ENV` | Environment | `production` |
| `APP_DEBUG` | Debug mode (false in prod) | `false` |
| `APP_URL` | Backend URL | `https://api.dowar.xyz` |
| `DB_CONNECTION` | Database driver | `mysql` |
| `DB_HOST` | MySQL host | `[mysql_host_from_provider]` |
| `DB_PORT` | MySQL port | `3306` |
| `DB_DATABASE` | Database name | `[database_name]` |
| `DB_USERNAME` | Database user | `[database_user]` |
| `DB_PASSWORD` | Database password | `[database_password]` |
| `SESSION_DRIVER` | Session driver | `database` |
| `MAIL_MAILER` | Mail driver | `smtp` |
| `MAIL_HOST` | SMTP server | `smtp.gmail.com` |
| `MAIL_PORT` | SMTP port | `587` |
| `MAIL_USERNAME` | SMTP user | `[your_email@example.com]` |
| `MAIL_PASSWORD` | SMTP password | `[your_password]` |
| `MAIL_ENCRYPTION` | Encryption (tls/ssl) | `tls` |
| `MAIL_FROM_ADDRESS` | Sender email | `noreply@dowar.xyz` |
| `MAIL_FROM_NAME` | Sender name | `Portfolio` |
| `SSO_URL` | SSO Server API URL | `https://sso.dowar.xyz/api` |

### 3. Upload Files

Upload the `backend/` folder to your hosting. The deploy script builds a
tarball instead of copying the folder as is: it excludes `.git`,
`node_modules`, `vendor`, the environment files, `storage/*` and
`bootstrap/cache/*.php`, and it keeps the `.env.production.example` template
so `setup.sh` can create the real file on the server. Common paths:

- Shared hosting: `/home/[user]/[project_folder]/`
- cPanel: `/home/[user]/public_html/[project_folder]/`

### 4. Run Migrations

**Important:** The production environment uses `CACHE_STORE=database`, `QUEUE_CONNECTION=database`, and `SESSION_DRIVER=database`. These require the `cache`, `jobs`, and `sessions` tables.

Run this on your hosting (via SSH, terminal, or hosting panel):

```bash
# Run all migrations; the framework creates the cache, jobs and sessions
# tables if their migrations are missing
php artisan migrate --force

# Verify everything is migrated
php artisan migrate:status

# Cache for production
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

> **Note:** `php artisan migrate` creates the `cache`, `jobs` and `sessions` tables through the framework migrations, so no extra command is needed. Use `php artisan cache:table`, `php artisan queue:table` or `php artisan session:table` only if you customized those migrations.

> **Note:** `composer install` does not run the migrations of an existing project: the `migrate --graceful` hook belongs to `post-create-project-cmd`, which only fires on a new project. The deploy script and `setup.sh` run `php artisan migrate --force` explicitly.

---

## 3. Frontend Deployment

### 1. Configure Environment

Create the `frontend/.env.production` file from the example:

```bash
cp .env.production.example .env.production
```

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_API_URL` | Laravel backend URL | `https://api.dowar.xyz/api` |
| `VITE_SSO_URL` | SSO Server API URL | `https://sso.dowar.xyz/api` |
| `VITE_SSO_FRONTEND_URL` | SSO web frontend URL | `https://sso.dowar.xyz` |
| `VITE_SSO_CLIENT_ID` | Client ID registered in SSO | `main-app` |

### 2. Build for Production

```bash
cd frontend
pnpm run build
```

### 3. Upload Files

Upload the contents of `frontend/dist/` to your hosting public directory:

- Shared hosting: `/home/[user]/public_html/`
- The `index.html` and `assets/` folder must be directly accessible

### Default Template (theme)

The app-wide default template/theme is managed in a single place:

- **File:** `frontend/src/utils/themeDefaults.ts` — constant `DEFAULT_THEME`
- **What it controls:** which home template (`template1` | `template2` | `template3`) ships as the default, plus the selected variant and theme options

To change the default (e.g. switch from `template3` to another template), edit only that constant and rebuild the frontend:

```bash
cd frontend
# edit src/utils/themeDefaults.ts → change template: "template3" to the desired value
pnpm run build
```

No other file needs to change: the store, controller, and `App.vue` all read from this constant. Existing users who already have a saved theme keep their choice; the default only affects clean installs / first visits.

---

## 4. Web Server Configuration

### Apache (.htaccess)

Place this in your public directory (where index.html is located):

```apache
RewriteEngine On

# API URL for prerender.php (change for staging overrides)
SetEnv API_URL "https://api.dowar.xyz"

# Social media bots → prerender.php (full HTML with OG/Twitter meta tags)
RewriteCond %{REQUEST_URI} ^/blog/post/[a-z0-9\-]+$ [NC]
RewriteCond %{HTTP_USER_AGENT} "facebookexternalhit|Facebot|Twitterbot|Twitter|WhatsApp|Googlebot|LinkedInBot|Slackbot|Discordbot|TelegramBot|Pinterestbot|Slurp|DuckDuckBot|Applebot|baiduspider|yandexbot|semrushbot|ahrefsbot|dotbot" [NC]
RewriteRule ^blog/post/([a-z0-9\-]+)$ /prerender.php?slug=$1 [L,QSA]

# SPA fallback (serve index.html for any non-file route)
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

### SEO Prerendering

Social media crawlers (Facebook, Twitter, LinkedIn, WhatsApp, Google) do not execute JavaScript. The `.htaccess` rules redirect known bot user agents to `prerender.php`, which fetches the post data from the Laravel API and generates a full HTML page with Open Graph and Twitter Card meta tags.

The `prerender.php` reads the API URL from the `API_URL` environment variable (set via `SetEnv` in `.htaccess`). The fallback is `https://api.dowar.xyz`.

Configure per environment:

| Environment | `.htaccess` SetEnv |
|-------------|-------------------|
| Production | `SetEnv API_URL "https://api.dowar.xyz"` |
| Staging | `SetEnv API_URL "https://api-staging.dowar.xyz"` |

The site URL (used for `og:url`) is auto-detected from `HTTP_HOST`, so no additional configuration is needed per domain.

> **Note:** `.env.production` is not committed. It is generated on the server from `.env.production.example`.

### Nginx

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

> **Note:** If your hosting uses a custom directory structure, adjust the paths accordingly. Contact your hosting provider for the correct paths.

---

## 5. SSL Configuration

Enable HTTPS through your hosting panel (most providers offer free Let's Encrypt certificates) or manually configure your SSL certificate.

After enabling SSL, update your `.env.production` files to use `https://` instead of `http://`.

---

## 6. Deployment Checklist

- [ ] Backend files uploaded to hosting
- [ ] Frontend files uploaded to public directory
- [ ] Database configured and migrations executed (`php artisan migrate:status` all "Ran")
- [ ] Optional cache/queue/session table migrations generated (`cache:table`, `queue:table`, `session:table` if needed)
- [ ] Environment variables configured for production
- [ ] SSO URLs updated to production domains
- [ ] SSL/HTTPS enabled
- [ ] Rewrite rules working (no 404 when navigating)
- [ ] Bot detection `.htaccess` rules uploaded (for SEO prerendering)
- [ ] `SetEnv API_URL` configured for correct environment
- [ ] Test authentication flow
- [ ] Check application logs for errors

---

## 7. Troubleshooting

### 404 when refreshing page (SPA)

Make sure rewrite rules are correctly configured in your `.htaccess` or server configuration.

### Database connection error

Verify your database credentials in `backend/.env.production`. Contact your hosting provider for the correct database host.

### Assets not loading

Verify that frontend files are in the correct public directory and that paths in `index.html` are correct.

### SSO authentication not working

Verify that `VITE_SSO_URL` and `SSO_URL` point to the production SSO server in your `.env.production` files.

### Table 'cache' doesn't exist

The `CACHE_STORE=database` driver requires the `cache` table. Run:
```bash
php artisan cache:table && php artisan migrate --force
```
Same applies for `queue:table` (`QUEUE_CONNECTION=database`) and `session:table` (`SESSION_DRIVER=database`).

See [section 2.4](#4-run-migrations) for details.

---

## 8. Domain Summary

| Service | Development | Production |
|---------|-------------|------------|
| Frontend | `http://localhost:8100` | `https://dowar.xyz` |
| Backend API | `http://localhost:8000` | `https://api.dowar.xyz` |
| SSO Server | `http://localhost:8001` | `https://sso.dowar.xyz` |
| SSO Frontend | `http://localhost:8101` | `https://sso.dowar.xyz` |

---

## 9. GitHub Actions Auto-Deploy (manual alternative)

The `.github/workflows/release.yml` workflow enables automatic deploy when pushing a semantic tag.

### Prerequisites

Configure these at **Settings → Secrets and variables → Actions**: `SSH_PRIVATE_KEY` is a repository **secret**; the rest are repository **variables** (the Variables tab).

| Variable | Value | Where |
|----------|-------|--------|
| `SSH_PRIVATE_KEY` | Server SSH private key | secret |
| `SSH_HOST` | `your-server.com` | variable |
| `SSH_PORT` | `22` | variable |
| `SSH_USER` | `your-ssh-user` | variable |
| `DEPLOY_PATH_BACKEND` | `/home/your-user/path/to/backend` | variable |
| `DEPLOY_PATH_FRONTEND` | `/home/your-user/path/to/frontend` | variable |
| `VITE_API_URL` | `https://api.yourdomain.com/api/` | variable |
| `VITE_SSO_URL` | `https://auth.yourdomain.com/api/` | variable |
| `VITE_SSO_FRONTEND_URL` | `https://auth.yourdomain.com` | variable |
| `VITE_SSO_CLIENT_ID` | `your-sso-client-id` | variable |
| `VITE_APP_NAME` | `Your App Name` | variable |

### SSH key preflight

Before anything is built, the `ssh_preflight` job checks that the deploy key
is actually authorized on the server: the secret is not empty, it is a valid
private key, and the host accepts it. A missing or unauthorized key fails in
seconds with a message that says what to do, instead of failing at the end of
the deploy.

To authorize it, add the **public** key of `SSH_PRIVATE_KEY` to the hosting
panel (SSH keys of the deploy user) and make sure `SSH_KNOWN_HOSTS` holds the
matching host key entry.

The check lives in `.github/scripts/ssh-preflight.sh` and it tells apart the
ways it can fail, because each one needs a different fix:

| Message | What it means | What to do |
| --- | --- | --- |
| `the deploy key secret is empty` | `SSH_PRIVATE_KEY` is not set | Set the secret |
| `the deploy key secret does not hold a valid private key` | The secret is not a valid private key | Replace the secret with the real key |
| `the deploy key is not authorized on ...` | The server rejected the key (`Permission denied (publickey)`) | Add the public key in the hosting panel (SSH Keys) |
| `the host key of ... does not match the known_hosts entry` | The server host key changed | Update `SSH_KNOWN_HOSTS` |
| `the deploy host ... did not answer after 3 attempts` | The server did not answer (network or host down) | Retry the release; the check already retries three times on its own |

The script is covered by `.github/scripts/ssh-preflight.test.sh`, which runs on
every workflow run, pull requests and releases, in the `workflow_scripts` job: it replaces `ssh` with a stub
that reproduces each failure and asserts the message, the retry count and the
exit code.

### Deploy trigger

```bash
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
```

The pipeline runs on three triggers:

- **`pull_request`**: lint, tests and builds only. Nothing is deployed.
- **`push` of a tag matching `vX.Y.Z`**: the full pipeline, including the deploy.
- **`workflow_dispatch`**: the manual rollback.

The tag is what triggers a deploy. Normal pushes to `main` **do not trigger
deploy**.

A `release_gate` job validates the tag before anything else runs: it checks
the semver pattern and, when it does not match, no other job starts.

- **Backend**: `lint` → `test` → `build` → `deploy` (tar+scp, runs `php artisan migrate --force`)
- **Frontend**: `lint` → `test` → `build` → `deploy` → `rollback` (uploads compressed `dist/`)

The backend also builds its own Vite assets in the `backend_assets_build` job
and uploads them as a separate `backend-assets` artifact. The backend tests
run against an in-memory SQLite database, so no external database is needed
to validate a pull request.

### Validation deploys (dryrun)

To exercise the pipeline end-to-end against the real server without polluting
release history, push a tag with the `-dryrun.N` suffix:

```bash
git tag -a v0.0.0-dryrun.1 -m "dryrun: validate CI changes against server"
git push origin v0.0.0-dryrun.1
# ... watch pipeline, verify behaviour ...
git tag -d v0.0.0-dryrun.1
git push origin :refs/tags/v0.0.0-dryrun.1
```

The pipeline accepts `vX.Y.Z`, `vX.Y.Z-alpha.N`, `vX.Y.Z-beta.N`,
`vX.Y.Z-rc.N`, and `vX.Y.Z-dryrun.N`. Anything else is ignored. The
prerelease suffix needs the dot before the number: `v1.0.0-alpha.1`,
`v1.0.0-beta.2`, `v1.0.0-rc.3`, `v1.0.0-dryrun.4`.

### Pipeline sequence (frontend)

```mermaid
graph LR
    L[lint] --> T[test] --> B[build] --> D[deploy] --> R[rollback]
```

`rollback` is manual (`when: manual`), so it does not run automatically on success. The remaining stages are sequential: if `lint`, `test`, or `build` fails, the pipeline stops and won't deploy.

---

## 10. Local Deploy Script (CI/CD bypass)  (Script Automatizado — Un Comando)

> **Este bloque (sección 10) es el enfoque SCRIPT LOCAL.**
> Corrés **un comando** en tu máquina (`./scripts/deploy/deploy.sh --tag vX.Y.Z`); el script hace **lint + tests → build → tar → scp → ssh-deploy** (los **mismos pasos** que el pipeline completo de CI: lint, test, build, deploy).
> Usalo cuando: querés automatización sin depender de CI/CD, preferís deployar desde tu laptop, o necesitás controlar el deploy manualmente.

El script `scripts/deploy/deploy.sh` reproduce el pipeline completo de `.github/workflows/release.yml` (lint → test → build → deploy) y lo corre localmente por SSH. **Por defecto corre lint y tests** antes de buildear — si fallan, el deploy se aborta y no sube errores a producción.

Podés saltar los checks con `--skip-checks` (solo para emergencias / hotfixes controlados):

```bash
# Deploy normal: lint + tests + build + deploy (DEFAULT)
./scripts/deploy/deploy.sh

# Saltar lint+tests — ÚSALO BAJO TU RESPONSABILIDAD
./scripts/deploy/deploy.sh --skip-checks
```

### Prerrequisitos

- Mismo toolchain que desarrollo local: `php`, `composer`, `node`, `pnpm`
- `scp` y `ssh` en `PATH`
- Clave SSH privada del server en disco (ruta declarada en `.env`, opcional)
- `SSH_USER` debe poder escribir en `DEPLOY_PATH_BACKEND` y `DEPLOY_PATH_FRONTEND` en el server

### Setup

Copiá la plantilla y completá tus datos del server:

```bash
cp .env.example .env
# Editá .env y seteá SSH_HOST, SSH_PORT, SSH_USER,
# DEPLOY_PATH_BACKEND, DEPLOY_PATH_FRONTEND
# SSH_PRIVATE_KEY_PATH es opcional — por defecto ~/.ssh/id_rsa.
# Descomentá solo si usás una ubicación distinta.
```

`.env` está en gitignore (root `.gitignore`: `.env.*`). La plantilla de ejemplo
está commiteada como documentación.

### Uso

```bash
# Deploy normal: lint + tests + build + deploy (DEFAULT)
./scripts/deploy/deploy.sh

# Saltar lint+tests — ÚSALO BAJO TU RESPONSABILIDAD
./scripts/deploy/deploy.sh --skip-checks

# Solo un lado
./scripts/deploy/deploy.sh --backend
./scripts/deploy/deploy.sh --frontend

# Checkout de un tag y luego deploy
./scripts/deploy/deploy.sh --tag v19.4.0

# Imprime todos los comandos sin ejecutar scp/ssh — seguro para probar
# sin credenciales y verificar que el wiring está bien
./scripts/deploy/deploy.sh --dry-run
```

### Qué hace (1:1 con pipeline completo `.github/workflows/release.yml`)

**Pre-deploy checks (lint + test) — igual que stages `lint` y `test` del CI:**

- Backend: `vendor/bin/pint --test` + `php artisan test`
- Frontend: `pnpm run lint` (oxlint y eslint) + `pnpm run test:unit` (vitest)
- Se aborta si fallan (usa `--skip-checks` para saltar)

Antes de compilar el frontend, el script verifica que el archivo de entorno
de producción del frontend exista y tenga las cuatro variables `VITE_*`
(`VITE_API_URL`, `VITE_SSO_URL`, `VITE_SSO_FRONTEND_URL`, `VITE_SSO_CLIENT_ID`)
con valor: si falta alguna, aborta el deploy en lugar de publicar un bundle
sin configurar. Los repositorios locales de Composer (`../packages/*`) se
preparan dentro del tarball para que `composer install` los pueda resolver.

El deploy sube también las plantillas de ejemplo de entorno al servidor, para
que `setup.sh` pueda generar los archivos reales en el primer arranque.

**Version check (informativo, nunca bloquea)** — compara la versión local con
la publicada y deja el resultado en `PKG_CHECK_RESULT`:

- `match`: la versión local y la publicada son iguales.
- `local-newer`: la local es más nueva que la publicada.
- `local-older`: la publicada es más nueva que la local.
- `unpublished`: el paquete todavía no existe en el registro.
- `unknown`: no se pudo leer la versión local.

Se consulta el registro de npm (`VERSION_CHECK_PKG`) y el de Packagist
(`COMPOSER_CHECK_PKG`); son opcionales y se activan por configuración.

**Health check (opcional)** — si existe `scripts/hooks/health-check.sh` y es
ejecutable, corre después del deploy; un código de salida distinto de cero
marca el deploy como fallido.

Con `--dry-run` el script imprime los comandos sin ejecutar `scp` ni `ssh`, y
saltea el version check y el health check.

**Backend deploy** espeja `backend_deploy`:

1. `composer install --no-dev --optimize-autoloader --no-interaction`
2. `php artisan config:cache && php artisan route:cache`
3. `tar -czf /tmp/backend.tar.gz` con la misma lista `--exclude` que el CI
   (`.git`, `node_modules`, `vendor`, `.env*`, `storage/*`, `bootstrap/cache/*.php`)
4. `scp` del tarball al server
5. `ssh` al server: `tar -xzf` → `composer install --no-dev` →
   `php artisan migrate --force` → `config:cache` → `route:cache` → cleanup

**Frontend deploy** espeja `frontend_deploy`:

1. `corepack enable && pnpm install --frozen-lockfile`
2. `pnpm exec vite build`
3. `tar -czf /tmp/frontend.tar.gz -C frontend/dist .`
4. `scp` del tarball al server
5. `ssh` al server: `tar -xzf` → cleanup

### When to use this vs. CI

| Scenario | Recommendation |
|----------|---------------|
| Routine release, CI minutes available | Push tag → CI (section 9) |
| CI minutes exhausted, urgent release | `./scripts/deploy/deploy.sh --tag vX.Y.Z` |
| Want to verify deploy wiring before CI picks up the tag | `./scripts/deploy/deploy.sh --dry-run` |
| Debug a deploy-specific failure on your machine | `./scripts/deploy/deploy.sh --backend` to isolate |

### Notes

- The script does **not** run `php artisan cache:table`, `queue:table`, or
  `session:table`. Those are one-time migrations; if they haven't been run on
  the server yet, see [section 2.4](#4-run-migrations).
- The server still needs a working `.env.production` (or `.env`) — the tarball
  excludes `.env*` so server-side configuration is never overwritten.
- No `dryrun`-style safety net beyond `--dry-run` itself — make sure you trust
  the ref you're on before running without the flag.

