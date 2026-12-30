# Cómo Astro DB habla con Turso

La aplicación no abre Turso a mano. El código consulta `astro:db`; Astro elige el destino según el comando. Sin `--remote` usa un SQLite local. Con `--remote` usa Turso por HTTP libSQL.

## Quick path

1. Copiá `.env.template` a `.env` y pegá `ASTRO_DB_REMOTE_URL` y `ASTRO_DB_APP_TOKEN`.
2. `pnpm db:push` crea o actualiza las tablas en Turso.
3. `pnpm db:seed` inserta clients y posts en Turso.
4. `pnpm dev:remote` levanta el servidor contra Turso.
5. `GET http://localhost:4321/api/clients` tiene que devolver los 5 clients del seed.

Comprobación hecha el 2026-12-30: el log mostró `[astro:db] Connected to remote database.`, la API devolvió los 5 clients del seed, y `.astro/content.db` siguió con 1 client local.

## Qué hace cada pieza

| Pieza | Rol |
| :---- | :-- |
| `db/config.ts` | Define las tablas `Clients` y `Posts`. |
| `astro:db` | API de consultas (`db.select`, `db.insert`, `db.update`, `db.delete`). |
| libSQL | Driver que habla SQLite local o Turso remoto. |
| Turso | Base libSQL alojada. URL `libsql://...turso.io`. |
| `.env` | `ASTRO_DB_REMOTE_URL` y `ASTRO_DB_APP_TOKEN`. Sin prefijo `PUBLIC_`. |

El endpoint no conoce la URL de Turso. Ejemplo real:

```ts
const rows = await db.select().from(Clients);
```

Astro traduce esa llamada a SQL y la manda al destino activo.

## Local y remoto son dos bases distintas

| Comando | Destino | Evidencia en el log |
| :------ | :------ | :------------------ |
| `pnpm dev` | `.astro/content.db` | `[astro:db] New local database created.` |
| `pnpm db:seed:local` | El mismo archivo local | El seed corre sin `--remote`. |
| `pnpm db:push` | Turso | `astro db push --remote` |
| `pnpm db:seed` | Turso | `astro db execute db/seed.dev.ts --remote` |
| `pnpm dev:remote` | Turso | `[astro:db] Connected to remote database.` |
| `pnpm build` / deploy | Turso | `astro build --remote` |

Tener credenciales en `.env` no alcanza. `pnpm dev` ignora Turso y trabaja en el archivo local. Por eso la API puede responder bien aunque Turso esté vacío o desactualizado.

Los datos no se copian solos de un lado al otro. Un insert local se queda en `.astro/content.db`. Un insert remoto se queda en Turso.

## Cómo llegan los datos a Turso

Hay tres caminos, en este orden la primera vez:

1. **Esquema.** `pnpm db:push` lee `db/config.ts` y crea las tablas en Turso.
2. **Seed.** `pnpm db:seed` ejecuta `db/seed.dev.ts` contra Turso: borra `Clients` y `Posts`, inserta 5 clients y un post por cada markdown de `src/content/blog`.
3. **Uso de la API.** Con el servidor en `--remote`, `POST /api/clients`, likes y el resto de mutaciones que persisten escriben en Turso.

En remoto, libSQL envía el SQL por HTTP a `ASTRO_DB_REMOTE_URL` y autentica con `ASTRO_DB_APP_TOKEN`. Turso ejecuta y devuelve las filas.

## Cloudflare

En `astro dev --remote`, `build --remote` y el deploy, `astro.config.mjs` activa `db({ mode: "web" })`. Ese modo usa el driver web de libSQL, necesario en Cloudflare Workers porque el worker no abre URLs `file:`.

`pnpm dev` omite el adapter de Cloudflare y usa Node para que libSQL pueda leer el archivo local.

El worker de producción también necesita `ASTRO_DB_REMOTE_URL` y `ASTRO_DB_APP_TOKEN` en el entorno de deploy.

## Checklist

- [ ] `.env` tiene URL `libsql://` y token, sin `PUBLIC_`.
- [ ] `pnpm db:push` terminó con `Push complete!`.
- [ ] `pnpm db:seed` terminó con `Seed function executed`.
- [ ] `pnpm dev:remote` dejó en `.astro/dev.log` la línea `Connected to remote database`.
- [ ] `GET /api/clients` devolvió los 5 clients del seed.
- [ ] Si hace falta volver a SQLite local: `pnpm stop` y `pnpm dev`.

## Next step

Para inspeccionar la API contra Turso: `http/clients.http` y la página `/api`. Para el detalle de scripts, ver `README.md` y `AGENTS.md`.
