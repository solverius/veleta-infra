# veleta-infra

Cómo se monta Veleta (fork AGPL de Windmill, `github.com/solverius/veleta`) en un panel Easypanel: la
aplicación, el proveedor de identidad (Authentik, OIDC) y un entorno de desarrollo con HMR.
Los secretos van en el entorno de cada servicio de Easypanel y en Infisical; **nunca en este repo**.

| Carpeta | Qué es |
|---|---|
| — | Veleta: tres servicios de Easypanel (no lleva compose, ver §1) |
| `authentik/` | Compose del IdP Authentik (§2) |
| `veleta-dev/` | Compose del frontend en modo dev (Vite con HMR) contra un backend real (§3) |

En los ejemplos, `<proyecto>` es el proyecto de Easypanel. Entre servicios del mismo panel se usa el
hostname interno `<proyecto>_<servicio>`, nunca el dominio público.

## 1. Veleta

Imagen pública `ghcr.io/solverius/veleta:oss-sso-<sha>`. La construye el workflow
`Build OSS SSO image` del fork, con las features `oss_core,all_languages,jemalloc`. Despliega siempre
la etiqueta con sha, no la móvil `oss-sso`. Server y worker usan **la misma imagen**: el rol lo da
`MODE`, y se actualizan los dos a la vez.

### 1.1 Base de datos

Servicio Postgres de Easypanel, `postgres:16`, base `windmill`.

- Si el servidor descarga de Docker Hub sin credenciales y recibe `429 Too Many Requests`, usa el
  mirror `public.ecr.aws/docker/library/postgres:16`. Sin la imagen, Swarm reintenta en bucle y
  server y worker se reinician cada pocos segundos.
- `createPostgresService` ignora `resources`: aplica los límites después con `updatePostgresResources`.
- Las migraciones del fork no son compatibles con una base creada por una imagen de Windmill
  upstream (checksums distintos). Empieza con la base vacía.

### 1.2 Server

Servicio app con la imagen de Veleta.

| Variable | Valor |
|---|---|
| `DATABASE_URL` | `postgres://<user>:<password>@<proyecto>_<db>:5432/windmill?sslmode=disable` |
| `MODE` | `server` |
| `BASE_URL` | `https://<dominio público>` |
| `VELETA_ADMIN_EMAIL` | correo del superadmin de la instancia |
| `VELETA_ADMIN_PASSWORD` | su contraseña |

- Dominio público con HTTPS hacia el puerto **8000**, ruta `/`.
- **El admin viene del entorno.** Al arrancar, el server renombra el admin que siembran las
  migraciones a `VELETA_ADMIN_EMAIL` y le pone `VELETA_ADMIN_PASSWORD`. Si esa cuenta ya existe, solo
  le pone la contraseña. Cambiar la variable y reiniciar rota la contraseña. Fíjalas **antes del
  primer arranque**: en la edición abierta no hay `/api/users/setpassword` ni `/api/users/create`.
  Sin ellas, el log avisa mientras siga activa la contraseña de fábrica.

### 1.3 Worker

La misma imagen.

| Variable | Valor |
|---|---|
| `DATABASE_URL` | la del server |
| `MODE` | `worker` |
| `WORKER_GROUP` | `default` |
| `BASE_INTERNAL_URL` | `http://<proyecto>_<server>:8000` |

Lleva un volumen montado en `/tmp/windmill/cache` (caché de dependencias). El worker no tiene dominio.
Se escala añadiendo réplicas o más servicios worker.

### 1.4 Límites de recursos

En un servidor compartido, pon siempre límites duros (`updateAppResources`). Para pruebas bastan:

| Servicio | RAM | CPU |
|---|---|---|
| db | 512 MB | 0,5 |
| server | 768 MB | 0,5 |
| worker | 1 GB | 1 |

La imagen pesa varios GB en disco. Server y worker la comparten, así que se descarga una sola vez.

### 1.5 Dominio, DNS, caché y compresión

- **Orden con Cloudflare.**
  1. Crea el registro A **sin proxy** y el dominio en Easypanel (HTTPS, puerto 8000, resolvedor por
     defecto `letsencrypt`).
  2. Cuando Traefik sirva el certificado de Let's Encrypt, activa el proxy.

  Con el proxy activo desde el principio, *Always Use HTTPS* y SSL *Full (strict)* hacen fallar el
  desafío HTTP-01. Traefik no reintenta un certificado fallido hasta que cambia su configuración: crea
  el DNS antes que el dominio, o fuerza un cambio después, por ejemplo un despliegue.
- **Zona de Cloudflare:** SSL *Full (strict)*, brotli, HTTP/3, TLS 1.3 y *Always Use HTTPS*. No hace
  falta certificado de origen: basta el de Let's Encrypt del panel.
- **Compresión en el origen:** un middleware de Easypanel `veleta-compress` (tipo `compress`,
  `encodings: [br, gzip]`, `minResponseBodyBytes: 1024`, `excludedContentTypes: [text/event-stream]`)
  asignado al dominio. Comprime las respuestas de la API: `openapi.yaml` pasa de 2 MB a 200 KB.
  No toca lo que ya viene comprimido ni el streaming SSE.
- **La imagen ya trae** estáticos precomprimidos en brotli, ETag con 304, y
  `Cache-Control: max-age=31536000, immutable` en `/_app/immutable/*`. Cloudflare los cachea
  (`cf-cache-status: HIT`). El HTML va con `no-store`: pesa unos 6 KB en brotli.
- `BASE_URL` debe ser el dominio público.
- **Comprobación:**
  - `curl -sI -H 'Accept-Encoding: br' https://<dominio>/` → `content-encoding: br`;
  - un JS de `/_app/immutable/` → `immutable` y `HIT` a partir de la segunda petición;
  - `If-None-Match` con su ETag → `304`.

### 1.6 Verificación

- `/api/version` solo dice la edición (`CE`). El commit que corre está en `wm_version` de
  `/api/workers/list`, y lleva el sha.
- Entra con `VELETA_ADMIN_EMAIL` y comprueba que la contraseña de fábrica ya no funciona.

## 2. Authentik (IdP «Solverius ID»)

Compose de Easypanel desde este repo: fuente git, ruta `/authentik`, fichero `docker-compose.yml`.

| Variable (entorno del compose) | Qué es |
|---|---|
| `AK_PG_PASSWORD` | contraseña del Postgres interno de Authentik |
| `AK_SECRET_KEY` | `AUTHENTIK_SECRET_KEY` (aleatoria, ≥50 caracteres) |
| `AK_BOOTSTRAP_PASSWORD` | contraseña inicial de `akadmin` |
| `AK_BOOTSTRAP_TOKEN` | token de API inicial de `akadmin`, para configurar por API |

- El servicio `server` del compose se une a la red externa `easypanel`. Sin eso, Traefik no lo
  enruta.
- Dominio público con HTTPS hacia el servicio de compose `server`, puerto **9000**.

### 2.1 Proveedor OIDC para Veleta

Créalo en Authentik, por UI o por API con el token de bootstrap:

1. **Proveedor OAuth2/OpenID** `veleta`:
   - cliente *confidential*;
   - redirect URI en modo *strict*: `https://<dominio de Veleta>/user/login_callback/authentik`;
   - *subject mode* `user_email`;
   - *include claims in id_token* activado;
   - con clave de firma;
   - scopes `openid`, `profile` y `email`;
   - flujo de autorización por defecto.
2. **Aplicación** `Veleta`, slug `veleta`, con ese proveedor y la URL de Veleta como *launch URL*.
3. Guarda el client id y el client secret en Infisical.

### 2.2 Login con Authentik en Veleta

En Veleta: *Instance settings → Auth/OAuth*. Como superadmin, por API, es el ajuste global `oauths`:

```json
{
  "authentik": {
    "id": "<client id>",
    "secret": "<client secret>",
    "display_name": "Solverius ID",
    "login_config": {
      "scopes": ["openid", "profile", "email"],
      "auth_url": "https://<dominio de Authentik>/application/o/authorize/",
      "token_url": "https://<dominio de Authentik>/application/o/token/",
      "userinfo_url": "https://<dominio de Authentik>/application/o/userinfo/"
    }
  }
}
```

La clave `authentik` forma parte de la redirect URI (`/user/login_callback/authentik`): tienen que
coincidir. El fork no tiene el tope de usuarios SSO de la CE.

## 3. Entorno de desarrollo (`veleta-dev/`)

Vite con HMR contra el backend real. Clona la rama `dev-branding` del fork y la sigue sola (un
fast-forward cada 12 s). Genera el cliente de la API (`src/lib/gen`) cuando cambia `openapi.yaml`.

Compose de Easypanel: fuente git, ruta `/veleta-dev`.

| Variable | Valor |
|---|---|
| `VELETA_REMOTE` | `http://<proyecto>_<server>:8000` |
| `VELETA_DEV_HOSTS` | `<dominio dev>,<proyecto>_<servicio>-frontdev-1` (el segundo es el Host que reescribe Traefik) |

- Activa **`createDotEnv`** en el compose (en la API, `updateComposeEnv` con `createDotEnv: true`).
  Sin él, `${VELETA_REMOTE}` llega vacío a `docker compose`, Vite falla con `new URL('')` y el
  contenedor se reinicia en bucle.
- `VELETA_REMOTE` puede ser el dominio público HTTPS de Veleta: el proxy de Vite usa
  `changeOrigin`.
- Dominio con destino al servicio de compose `frontdev`, puerto **5173**.
- Límite de 3 GB de RAM: `npm ci` y Vite lo necesitan.
- Sirve para iterar la UI sin recompilar la imagen. Los cambios se suben a `dev-branding` y de ahí se
  mergean a la rama de producción del fork.
