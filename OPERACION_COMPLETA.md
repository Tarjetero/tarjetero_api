# Operación completa · Tarjetero API

Cómo levantarlo, sus variables y secretos, servicios conectados y cómo publicarlo. Vigente al **14-dic-2026**.

> **Aquí no hay secretos.** Cada variable dice *dónde vive* su valor. Nunca pegues valores reales en este archivo.

## 1. Qué es

API del Tarjetero (control de gastos de tarjetas), consumida por `tarjetero_app`.

**Tecnología:** Laravel 11, MySQL, con `Dockerfile` y carpeta `docker/`.

## 2. Levantar en tu PC

Con Laragon encendido (servidor web + MySQL):

```powershell
composer install
copy .env.example .env      # y llena la sección de variables
php artisan key:generate
php artisan migrate          # sobre la base MySQL de Laragon
npm install
npm run dev                  # Vite (en otra terminal)
php artisan serve            # o por el virtual host de Laragon
php artisan test             # pruebas
```

O con Docker: `docker build -t tarjetero-api .` (ver `docker/`).

## 3. Variables de entorno y secretos

| Grupo | Variables | Para qué |
|---|---|---|
| App | `APP_NAME`, `APP_ENV`, `APP_KEY` (**secreto**, `php artisan key:generate`), `APP_DEBUG` (`false` en producción), `APP_URL` | Identidad y modo de la app |
| Base de datos | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` (**secreto**) | Conexión MySQL |
| Correo | `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` (**secreto**), `MAIL_ENCRYPTION`, `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | Envío de correos |
| Archivos | `FILESYSTEM_DISK`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (**secreto**), `AWS_DEFAULT_REGION`, `AWS_BUCKET`, `AWS_USE_PATH_STYLE_ENDPOINT` | Solo si se guardan archivos en S3 |
| Infraestructura | `CACHE_*`, `SESSION_*`, `QUEUE_*`, `BROADCAST_*`, `LOG_*` | Caché, sesiones, colas y bitácoras |
| Propias | `APP_JWT_KEY` (**secreto**), `APP_JWT_EXP`, `APP_SALT` (**secreto**), `APP_TIMEZONE` | Tokens JWT de la app móvil |

Valores reales: `.env` local (no versionado) y el del servidor.

## 4. Servicios externos y accesos

| Servicio | Para qué |
|---|---|
| MySQL | Base de datos |
| GitHub | Código (organización `Tarjetero/tarjetero_api`) |

## 5. Publicar

Con la imagen Docker o en un hosting PHP (`composer install --no-dev`, `php artisan migrate --force`).

## 6. Notas

- Los archivos reales `.env` / `.dev.vars` nunca se versionan; los respaldos `.zip` fechados y las bases locales tampoco.
- Cliente: `tarjetero_app`.
