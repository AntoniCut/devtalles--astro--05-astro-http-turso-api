# 05-astro-http-turso-api

API HTTP con Astro, Astro DB y Turso. La UI y las páginas siguen a [09-astro-http-postgresql-api](../09-astro-http-postgresql-api/). La base de datos es Astro DB + Turso, como en [05-astro-http-db-turso](../05-astro-http-db-turso/).

Blog con API HTTP pensado para **Cloudflare Workers** y **Astro 6.4**.

## Quick path

1. `pnpm install`
2. `pnpm dev` (crea `.astro/content.db`; el log queda en `.astro/dev.log`)
3. `pnpm db:seed:local`
4. Abrí `http://localhost:4321`, el blog, un like y `/api`
5. `pnpm stop` cuando termines

## Stack

| Pieza | Valor |
| :---- | :---- |
| Astro | 6.4.8 (`@astrojs/db` no existe en Astro 7) |
| Base de datos | `@astrojs/db` + libSQL / Turso |
| Adapter | `@astrojs/cloudflare` |
| UI | Dark mode, LikeCounter REST, páginas SSR |
| Deploy | Wrangler + GitHub Actions (aún no desplegado) |

## Commands

| Command | Action |
| :------ | :----- |
| `pnpm install` | Instala dependencias y aplica el parche de `@astrojs/db` |
| `pnpm dev` | Servidor en segundo plano con SQLite local |
| `pnpm dev:remote` | Igual que `dev`, contra Turso (`--remote`). Requiere `.env` |
| `pnpm logs` | Sigue `.astro/dev.log` |
| `pnpm stop` | Detiene el servidor en segundo plano |
| `pnpm db:push:local` | Esquema en `.astro/content.db` |
| `pnpm db:seed:local` | Seed CLI en la base local |
| `pnpm db:push` / `pnpm db:seed` | Esquema y seed en Turso |
| `pnpm build` / `pnpm build:remote` | Build de producción contra Turso |
| `pnpm preview` | Sirve el build |
| `pnpm format` | Prettier (`js,ts,astro,mjs,vue`) y `scripts/post-prettier-style.mjs` |

## API

| Recurso | Rutas |
| :------ | :---- |
| Clients | `GET/POST /api/clients`, `GET/PUT/PATCH/DELETE /api/clients/:id` (id numérico) |
| Posts | `GET/POST /api/posts`, `GET/PUT/PATCH/DELETE /api/posts/:slug` (mutaciones demo) |
| Likes | `GET/POST/PUT /api/posts/likes/:slug` |

El seed es CLI (`pnpm db:seed:local`). No hay `GET /api/seed`.

## Turso

Copiá `.env.template` a `.env` y pegá:

```env
ASTRO_DB_REMOTE_URL=libsql://tu-base-usuario.region.turso.io
ASTRO_DB_APP_TOKEN=tu-token-aqui
```

No uses el prefijo `PUBLIC_`.

## Cloudflare

- **Worker:** `devtalles-antonydev-astro-05-astro-http-turso-api`
- **CI:** `.github/workflows/deploy.yml` en push a `main`
- **Secrets:** `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `ASTRO_DB_REMOTE_URL`, `ASTRO_DB_APP_TOKEN`

Este paso deja Worker, CI y secrets listos. El deploy real queda para después.

## Requisitos

- Node.js >= 22.12.0
- pnpm
