## Desarrollo

Astro 6.4 no implementa `astro dev --background`, `stop`, `status` ni `logs`. Este proyecto usa los mismos scripts de servidor que `07-astro-store-astro-db` (puerto 4321):

| Script | Destino |
| :----- | :------ |
| `pnpm dev` | SQLite local (`.astro/content.db`) en Node, sin adapter Cloudflare. Log en `.astro/dev.log` |
| `pnpm dev:remote` | Turso (`astro dev --remote`). Requiere `.env` |
| `pnpm logs` | Sigue `.astro/dev.log` |
| `pnpm stop` | Detiene el servidor en segundo plano |

El worker de Cloudflare no abre URLs `file:`. `pnpm dev` omite el adapter y usa Node para que libSQL lea el archivo local. `db({ mode: "web" })` se usa en `astro dev --remote`, `build --remote` y en el deploy.

## Contexto del proyecto

- **Astro 6.4.x** con `@astrojs/db` (deprecado en 6.4, eliminado en Astro 7)
- **Adapter:** `@astrojs/cloudflare`
- **Base de datos:** libSQL / Turso vía Astro DB
- **Esquema:** `db/config.ts`
- **Seed:** `db/seed.dev.ts`, a mano con `pnpm db:seed` o `pnpm db:seed:local`
- **Parche:** `patches/@astrojs__db@0.21.3.patch`, necesario para `build:remote` con Cloudflare y para que el seed no reviente cuando `ssr.runner` no existe
- **UI:** misma que `09-astro-http-postgresql-api` (dark mode, LikeCounter REST, páginas SSR)
- **API:** REST de posts, likes y clients. Sin Server Actions.

### Seed de Astro DB

El seed de datos vive en `db/seed.dev.ts` y se corre a mano. Así el arranque local no vuelve a crear las tablas ni resetea los likes.

### Scripts de base de datos

| Script | Qué hace |
| :----- | :------- |
| `pnpm db:push:local` | `astro db push` (en esta versión el CLI empuja el esquema remoto si hay credenciales en `.env`) |
| `pnpm db:seed:local` | Ejecuta `db/seed.dev.ts` en la base local. Arrancá antes `pnpm dev` para crear `.astro/content.db` |
| `pnpm db:push` | Esquema en Turso (`--remote`) |
| `pnpm db:seed` | Ejecuta `db/seed.dev.ts` en Turso (`--remote`) |
| `pnpm build` / `pnpm build:remote` | Build de producción contra Turso |

Los comandos remotos llevan `--remote`. `pnpm db:push` y `pnpm db:seed` ya lo incluyen. Esos comandos y `build:remote` necesitan las credenciales de Turso en `.env`.

### API

Rutas SSR (`prerender = false`). Los helpers HTTP viven en `src/helpers/http.ts`. Los helpers de clients y posts viven en `_helpers.ts` y Astro no los publica como endpoint.

| Recurso | Colección | Elemento |
| :------ | :-------- | :------- |
| Clients | `GET` y `POST` `/api/clients` (`index.ts`) | `GET`, `PUT`, `PATCH` y `DELETE` `/api/clients/:id` (`[id].ts`) |
| Posts | `GET` y `POST` `/api/posts` (`index.ts`) | `GET`, `PUT`, `PATCH` y `DELETE` `/api/posts/:slug` (`[slug].ts`) |
| Likes | | `GET`, `POST` y `PUT` `/api/posts/likes/:slug` |

Los ids de clients son numéricos (`/api/clients/1`). Las mutaciones de posts son una demo y no persisten. Likes y clients sí escriben en Astro DB. El seed es CLI, no hay `GET /api/seed`. La documentación de la app está en `src/data/api-endpoints.ts` (página `/api`). Los archivos `.http` están en `http/`.

### Turso

La base está en [Turso Cloud](https://app.turso.tech). Créala en el panel (o con la CLI `turso`) y copia:

- `ASTRO_DB_REMOTE_URL` — `libsql://...turso.io`
- `ASTRO_DB_APP_TOKEN` — desde **Create Token** en el panel de la base

| Archivo | Uso |
| :------ | :-- |
| `.env` | Comandos locales contra Turso: `db push --remote`, `build:remote`, `deploy` |
| `.env.production` | Build de producción: `SITE`, `BASE` y credenciales Turso |
| `.env.template` | Plantilla sin secretos |

Estas variables van sin el prefijo `PUBLIC_`.

### Parche de build en Cloudflare

`astro build --remote` falla con `@astrojs/db@0.21.3` y `@astrojs/cloudflare` (`Invalid URL string`, [#16738](https://github.com/withastro/astro/issues/16738)).

Este repo aplica dos arreglos con `pnpm patch`:

- [#16939](https://github.com/withastro/astro/pull/16939): el servidor temporal de Vite del build no carga los plugins `vite-plugin-cloudflare` (`Invalid URL string`).
- Si `environments.ssr.runner` no existe, el seed importa desde `environments.astro`.

- Parche: `patches/@astrojs__db@0.21.3.patch`
- Configuración: `pnpm-workspace.yaml` → `patchedDependencies`

Se aplica solo con `pnpm install`. Quita el parche cuando una versión publicada de `@astrojs/db` incluya el arreglo.

### CI / deploy

GitHub Actions (`.github/workflows/deploy.yml`) en cada push a `main`:

1. `pnpm install --frozen-lockfile`
2. `pnpm build:remote` con los secrets de Turso
3. Comprueba que `wrangler.jsonc` y `dist/server/wrangler.json` despliegan el mismo worker
4. `wrangler deploy`

Secrets del repositorio:

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`
- `ASTRO_DB_REMOTE_URL`
- `ASTRO_DB_APP_TOKEN`

Antes del primer deploy, sincroniza el esquema remoto una vez: `pnpm astro db push --remote`.

Worker: `devtalles-antonydev-astro-05-astro-http-turso-api`.

## Documentación

Documentación de Astro: https://docs.astro.build

Consulta estas guías antes de tareas relacionadas:

- [Astro DB (docs v5)](https://v5.docs.astro.build/en/guides/astro-db/)
- [Turso y Astro](https://docs.astro.build/en/guides/backend/turso/)
- [Páginas, rutas dinámicas y middleware](https://docs.astro.build/en/guides/routing/)
- [Componentes de Astro](https://docs.astro.build/en/basics/astro-components/)
- [Componentes de React, Vue, Svelte u otros](https://docs.astro.build/en/guides/framework-components/)
- [Contenido y content collections](https://docs.astro.build/en/guides/content-collections/)
- [Estilos y Tailwind](https://docs.astro.build/en/guides/styling/)
- [Varios idiomas](https://docs.astro.build/en/guides/internationalization/)
