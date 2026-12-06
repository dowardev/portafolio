# Mi Portafolio

Full-stack platform for software development professionals. Includes a responsive web interface. Allows showcasing technical knowledge, completed projects, and a content management system for blog publications.

## Demo

Access the production application at: [Production App](https://dowar.xyz)

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      FRONTEND (Ionic/Vue)                        │
│                   [direccion]:[puerto]                          │
│                              │                                   │
│   1. Generates DPoP key pair (RSA) on login                     │
│   2. Sends public key to SSO Server                             │
│   3. Receives JWT with cnf.jkt (JWK thumbprint)                 │
│   4. Creates DPoP proof (JWT signed with private key)          │
│   5. Sends JWT + DPoP proof in every API request                │
│                              │                                   │
└──────────────────────────────┼──────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                     PORTAFOLIO BACKEND                            │
│                   [direccion]:[puerto]                         │
│                              │                                   │
│   1. Validates JWT signature using JWKS from SSO                 │
│   2. Validates DPoP proof (binds token to private key)           │
│   3. Verifies jkt in token matches DPoP public key              │
│                              │                                   │
└──────────────────────────────┬──────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                          SSO SERVER                              │
│                   [direccion]:[puerto]                         │
│                              │                                   │
│   1. Stores client public key                                    │
│   2. Issues JWT with cnf.jkt (JWK thumbprint)                  │
│   3. Provides JWKS at /.well-known/jwks.json                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

### Frontend
- Ionic Framework
- Vue.js 3
- Vite
- Pinia (state management)
- Axios (HTTP client)
- `@dowardev/sso-client` (consumed through the `@tu-org/sso-client` alias)

### Backend
- Laravel 11
- Laravel Passport (OAuth2 token infrastructure)
- lcobucci/jwt (JWT validation & DPoP proof verification)
- `dowardev/sso-server` (SSO client library)
- SQLite (development) / MySQL (production)

### External
- SSO Server (centralized authentication)

---

## SEO (Blog Posts)

SEO-friendly implementation for blog posts with social media sharing support.

### Features

- **Slug-based URLs**: `/blog/post/{slug}` instead of numeric IDs (ej: `/blog/post/guia-completa-de-laravel`)
- **Open Graph meta tags**: `og:title`, `og:description`, `og:image`, `og:url` for Facebook, LinkedIn, WhatsApp
- **Twitter Cards**: `summary_large_image` with title, description, and cover image
- **Prerendering for bots**: Apache serves full HTML with meta tags to social media crawlers (Facebook, Twitter, LinkedIn, etc.)

### Implementation

| Component | Technology |
|-----------|------------|
| Dynamic meta tags (SPA) | `@unhead/vue` in `PostPage.vue` |
| Server-side prerendering | `prerender.php` + `.htaccess` bot detection |
| Slug endpoint | `GET /api/post-by-slug/{slug}` |
| SEO description | `posts.description` column (max 300 chars) |

### API Endpoints (Blog)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/posts/{date}/{status}` | List posts by date |
| `GET` | `/api/post/{id}` | Get post by ID |
| `GET` | `/api/post-by-slug/{slug}` | Get post by slug (SEO) |
| `GET` | `/api/post-dates?status=active` | List post dates |
| `GET` | `/api/search-posts/{search}` | Search posts by title |

---

## Prerequisites

- Node.js 24 (the CI runs this version; any recent LTS works locally)
- pnpm 11.3.x (the `packageManager` field pins it; the CI uses 11.25.0)
- PHP 8.4 (the CI runs this version; 8.2+ works locally)
- Composer
- MySQL (production) / SQLite (development)
- **SSO Server** running (see section below)

---

## Project Structure

```
portafolio/
├── frontend/          # Ionic/Vue application (web)
├── backend/           # Laravel API
└── README.md          # This file
```

---

## SSO Server (External Service)

The SSO Server is a **separate external service** that provides centralized authentication for multiple applications.

### Purpose
- Manages users and sessions centrally
- Issues JWT tokens for client applications
- Provides login, registration and token validation endpoints

### How to Integrate

1. **Get the SSO Server**: it lives in its own repository, `dowardev/sso`.
   ```bash
   git clone https://github.com/dowardev/sso.git
   # Follow the installation instructions in its README
   ```

2. **Configure environment variables**:

    Only the SSO-related variables are listed here. For the complete list, see the [Development Configuration](#development-configuration) section.

    **Frontend** (`.env`):

    | Variable | Descripción | Ejemplo |
    |----------|-------------|---------|
    | `VITE_SSO_URL` | URL de la API del SSO Server | `[direccion]:[puerto]/api` |
    | `VITE_SSO_FRONTEND_URL` | URL del frontend web del SSO (login visual) | `[direccion]:[puerto]` |
    | `VITE_SSO_CLIENT_ID` | ID del cliente registrado en el SSO | `main-app` |

    **Backend** (`.env`):

    | Variable | Descripción | Ejemplo |
    |----------|-------------|---------|
    | `SSO_URL` | URL de la API del SSO Server | `[direccion]:[puerto]/api` |

3. **Register client in SSO**:
    ```bash
    curl -X POST [direccion]:[puerto]/api/admin/clients \
      -H "Authorization: Bearer {admin_token}" \
      -H "Content-Type: application/json" \
      -d '{
        "name": "Mi Portafolio",
        "client_id": "main-app",
        "redirect_url": "[direccion]:[puerto]/auth/callback",
        "active": true
      }'
    ```

### Complete Documentation
For complete SSO Server details, see the SSO Server documentation.

> **Note:** The SSO Server is a separate service. Make sure it is running before starting the backend or frontend. See the [SSO Server prerequisites](#sso-server-external-service) section above.

---

## Quick Start

```bash
# Automated setup (recommended)
./setup.sh

# Manual: see sections below
```

## Installation

### 0. Prerequisites

- PHP 8.2+, Composer, MySQL
- Node.js LTS, pnpm
- SSO Server running (see [SSO Server](#sso-server-external-service))

### 1. Automated Setup (recommended)

```bash
./setup.sh
```

The script runs all manual steps: `composer install`, `.env` creation, `key:generate`, **migrations**, and `pnpm install`.

Re-running it keeps the previous answers as defaults and skips the database
prompts when the stored credentials already authenticate, so it is safe to run
again after a failed deployment. It also detects the hosting environment: on
shared hosting (cPanel) it skips the frontend build and explains how to build
it locally and upload `dist/` instead.

The script finishes with a health check of seven points: database connection,
`APP_KEY`, `SSO_URL`, `SSO_CLIENT_SECRET`, pending migrations, storage
writability and the configuration cache.

### 2. Manual Setup

#### SSO Server (First)

Make sure the SSO Server is running. For setup instructions, consult the SSO Server documentation.

#### Backend

```bash
cd backend

# Install dependencies
composer install

# Configure environment
cp .env.example .env
php artisan key:generate

# Run migrations
php artisan migrate

# Start server
php artisan serve --port=8000
```

> **Note:** `composer install` does not run the migrations of an existing project: the `migrate --graceful` hook belongs to `post-create-project-cmd`, which only fires on a new project. Run `php artisan migrate` by hand.

> **Note:** The `cache`, `jobs`, and `sessions` tables are created by the framework migrations when they are missing, so `php artisan migrate` is enough. Use `php artisan cache:table`, `php artisan queue:table` or `php artisan session:table` only if you customized those migrations.

#### Frontend

```bash
cd frontend

# Install dependencies
pnpm i

# Start development server
pnpm run dev
```

---

## Development Configuration

### Backend (.env)

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `APP_URL` | URL donde corre el backend | `[direccion]:[puerto]` |
| `DB_CONNECTION` | Driver de base de datos (sqlite/mysql) | `sqlite` |

### Frontend (.env)

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `VITE_API_URL` | URL del backend Laravel | `[direccion]:[puerto]/api` |

---

## How to Run

### Development (all services)

```bash
# Terminal 1: SSO Server (its own repository, cloned next to this one)
cd ../sso/back
php artisan serve --port=8001

# Terminal 2: Backend
cd backend
php artisan serve --port=8000

# Terminal 3: Frontend
cd frontend
pnpm run dev
```

---

## Production Deploy

See [DEPLOY.md](DEPLOY.md) for complete deploy instructions and [backend/DEPLOYMENT_CHECKLIST.md](backend/DEPLOYMENT_CHECKLIST.md) for detailed checklist.

**Production domains:**
| Service | URL |
|---------|-----|
| Frontend | `https://dowar.xyz` |
| Backend API | `https://api.dowar.xyz` |
| SSO Server | `https://sso.dowar.xyz` |

**Basic steps:**
1. Configure DNS, SSL, and server (see checklist)
2. On server: `cp .env.production.example .env.production` and complete real values
3. Deploy SSO Server at `sso.dowar.xyz`
4. GitHub Actions deploys automatically when pushing a semantic tag (`git push origin v1.0.0`). See [DEPLOY.md §9](DEPLOY.md#9-github-actions-auto-deploy-manual-alternative)

---

## Useful Commands

```bash
# Setup
./setup.sh                      # Full setup (composer, .env, migrations, pnpm)

# Backend
php artisan route:list          # List registered routes
php artisan config:clear        # Clear configuration cache
php artisan migrate             # Run migrations
php artisan migrate:status      # Check migration status
php artisan cache:table         # Generate cache table migration (if needed)
php artisan queue:table         # Generate jobs table migration (if needed)

# Frontend
pnpm run build                   # Production build (vue-tsc + vite build)
pnpm run dev                    # Development server
```

---

## License

This project is licensed under [GPL-3.0-or-later](./LICENSE).
[![Built with Gentle-AI](https://raw.githubusercontent.com/Gentleman-Programming/gentle-ai/main/docs/assets/brand/built-with-gentle-ai.png)](https://github.com/Gentleman-Programming/gentle-ai)
