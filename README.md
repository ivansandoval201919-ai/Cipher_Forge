# Cipher Photo — Cipher Forge

Plataforma web para que fotógrafos y videógrafos de eventos suban, organicen y
entreguen su trabajo a sus clientes con marca de agua, sin perder calidad y sin
depender de WhatsApp ni de plataformas que retienen comisiones.

**Proyecto de Egreso de UTU, desarrollado con un cliente real:** Lemuel Swec.

> **Estado del proyecto:** primera versión funcional pensada para **entorno
> local / laboratorio y evaluación en UTU**, no para producción pública. Las
> decisiones que hay que tomar y los cambios necesarios para llevarla a
> producción están relevados y documentados; ver
> [Contexto y estado](#8-contexto-no-pensado-para-producción-y-camino-a-producción).

---

## 1. ¿Qué es?

Hoy el material de un evento se entrega mucho por WhatsApp — que degrada la
imagen hasta pixelar —, o por plataformas de terceros (Pixieset, Lumepic) que
cobran una comisión cercana al 20 % y demoran la liquidación al fotógrafo. Y
una vez que el cliente tiene la copia, el fotógrafo pierde el control sobre
su trabajo.

Cipher Photo resuelve ese circuito con una «librería» del material:

- El **fotógrafo** crea colecciones (públicas o privadas), sube fotos y videos
  y genera enlaces/QR de acceso. Todo lo que se ve en galería lleva **marca de
  agua automática**; el archivo descargable no.
- El **cliente** explora colecciones públicas (filtradas por hashtags), marca
  favoritas, canjea invitaciones a colecciones privadas y descarga cada
  archivo en dos niveles: **buena calidad** (copia optimizada) y **alta
  calidad** (original).
- Los **invitados a un evento** escanean un QR colaborativo y suben sus propias
  fotos y videos sin registrarse. Solo pueden subir: no ven ni descargan lo
  que ya hay en la colección. El fotógrafo aprueba o rechaza esos aportes
  (los no aprobados se eliminan a las 24 h).

El cobro directo sin intermediarios era la prioridad comercial del cliente,
pero quedó **fuera de esta primera versión** por restricción institucional de
UTU (ver [Contexto y estado](#8-contexto-no-pensado-para-producción-y-camino-a-producción)). La descarga, por lo tanto, es directa y sin pago en esta
entrega.

## 2. Funcionalidades principales

### Fotógrafo — `frontend-fotografo/`

- Registro con verificación de correo, inicio de sesión y aceptación
  obligatoria de Términos, Política de Privacidad y **Ley 18.331** en el
  primer ingreso.
- Colecciones públicas o privadas (la visibilidad la decide el fotógrafo,
  nunca cambia sola), con hashtags en las públicas.
- Subida de JPG (hasta 30 MB) y MP4 (hasta 800 MB), con vista previa liviana:
  imagen redimensionada a 1280 px con marca de agua, y clip de 15 segundos +
  póster para videos.
- Cuota de almacenamiento de **3 GB** por fotógrafo; en subidas múltiples se
  guardan los archivos válidos y se informa cuáles exceden la cuota.
- QR de **acceso permanente** a una colección y QR **colaborativo** de evento
  (caducidad 24 h, imprimible para el salón).
- Panel de moderación de aportes de invitados, edición/eliminación de
  archivos y de su perfil, y consulta de su cuota.

### Cliente — `frontend-cliente/`

- Exploración de colecciones públicas y filtrado por hashtags.
- Favoritos sobre colecciones públicas completas (información privada).
- Acceso a colecciones privadas canjeando la invitación recibida
  (`Tus colecciones`).
- Visualización con marca de agua y descarga individual en buena o alta
  calidad.

### Invitado y landing

- Carga colaborativa anónima desde el QR (`pages/colaborativo.html`), sin ver
  el contenido de la colección.
- Landing pública de presentación en `lading-page/paginaprincipal.html`
  (así, con una sola «d»: es el nombre real de la carpeta).

## 3. Stack tecnológico

| Capa | Tecnología | Notas |
| :--- | :--- | :--- |
| Frontend | HTML5 semántico, CSS vanilla (variables, Flexbox/Grid, responsive) y JavaScript vanilla (módulos ES, `fetch` + `async/await`) | Sin framework ni build. Dos aplicaciones independientes (`frontend-fotografo/`, `frontend-cliente/`), separadas en `dom/` (interfaz) y `services/` (HTTP, único punto con `fetch`). En `frontend-cliente/`, npm se usa **solo para tests** (`jsdom`/`playwright-core`), no en runtime. |
| Backend | PHP 8.2, OOP vanilla con autoloader PSR-4 propio, **sin Composer** | Arquitectura en capas: `controllers → services → repositories` (PDO con sentencias preparadas), con validadores, DTO inmutables y middlewares propios. JWT HS256 y generador de QR en SVG implementados en PHP puro. |
| Servidor web | Apache 2.4 (`mod_rewrite`) dentro del contenedor | `DocumentRoot` en `public/`; el resto del backend no se sirve por HTTP y `uploads/` se deniega expresamente. |
| Base de datos | MySQL 8.0 | 11 tablas (`usuarios` como tabla padre de `fotografos`/`clientes`, `colecciones`, `multimedia`, `qr_tokens`, `favoritos`, `acceso_colecciones`, `hashtags`, `coleccion_hashtags`, `backups`). Esquema en `backend/database/schema.sql` + migración idempotente en el arranque. |
| Multimedia | GD (marca de agua y copias en calidad estándar) y FFmpeg (clip de 15 s, póster y re-codificación) | Archivos en volumen Docker `uploads_data`: `originals/`, `previews/`, `standard/`. |
| Correo | SMTP (`Mailer` propio) | En desarrollo, Mailpit como buzón local; en un despliegue real, SMTP de un proveedor. |
| Infraestructura | Docker + Docker Compose v2 (servicios `app`, `worker`, `db`, `mailpit`) | Correr un solo comando levanta todo. El `worker` ejecuta el respaldo diario (rotación de 3 copias) y la purga de colaborativos vencidos. |
| Seguridad implementada | Contraseñas con `password_hash`, JWT en cookie `HttpOnly` + `SameSite=Strict`, autorización server-side en cada endpoint, rate limiting en auth, validación de MIME real y tamaños, secretos obligatorios por `.env` | Análisis SAST con SonarQube documentado en `docs/`. |

La justificación completa de cada elección (y de las alternativas
descartadas: Laravel, React, librerías JWT/QR de Composer, XAMPP…) está en la
[justificación tecnológica de `docs/02-modelado.md`](Gestion-fotografias/docs/02-modelado.md#4-justificación-tecnológica).

```mermaid
graph LR
    FOTO["Fotógrafo<br/>frontend-fotografo"] --> API
    CLI["Cliente<br/>frontend-cliente"] --> API
    INV["Invitado (QR)<br/>frontend-cliente"] --> API
    API["API PHP 8.2 + Apache :8080<br/>app"] --> DB[("MySQL 8.0<br/>db")]
    API --> VOL[("uploads_data<br/>originals / previews / standard")]
    API --> GD["GD + FFmpeg"]
    API -.->|"solo desarrollo"| MAIL["Mailpit"]
    WORKER["worker<br/>backup diario + purga 24 h"] --> DB
    WORKER --> VOL
```

## 4. Cómo levantarlo (desarrollo local)

### Requisitos

- **Git** y **Docker Desktop** en ejecución (Docker Compose v2).
- **VS Code con Live Server** (el repo ya fija el puerto 5501 en
  `.vscode/settings.json`).
- Puertos locales libres: `5501` (frontend), `8080` (API), `8025`/`1025`
  (Mailpit). Detener XAMPP/Wamp/MySQL locales si ocupan esos puertos.

### Paso 1 — Clonar y configurar el entorno

```bash
git clone https://github.com/NicolasNegretto7/Cipher_Forge.git
cd Cipher_Forge/Gestion-fotografias/backend
cp .env.example .env        # en PowerShell: Copy-Item .env.example .env
```

Completar en `.env` los valores obligatorios (sin ellos, `docker compose`
falla a propósito — *fail closed*):

| Variable | Valor de ejemplo |
| :--- | :--- |
| `MYSQL_ROOT_PASSWORD` | cualquier clave de desarrollo |
| `MYSQL_PASSWORD` | cualquier clave de desarrollo |
| `JWT_SECRET` | salida de `openssl rand -hex 32` |
| `FRONTEND_URL` | `http://127.0.0.1:5501/Gestion-fotografias` |

> `FRONTEND_URL` debe coincidir con el host que ve el navegador (cookies
> `SameSite=Strict` y enlaces QR): apunta a la carpeta que contiene ambos
> frontends. Nunca se sube `.env` al repositorio (ya está en `.gitignore`).

### Paso 2 — Levantar el backend

```bash
docker compose up -d --build
docker compose ps           # app, worker, db y mailpit en Up
curl http://127.0.0.1:8080/api/ping
```

La primera construcción tarda unos minutos (compila GD y trae FFmpeg). La
respuesta esperada es `{"ok": true, "mensaje": "Conexión exitosa con el
backend", ...}`. En el primer arranque se crean la base, las 11 tablas y las
carpetas de `uploads/`.

### Paso 3 — Levantar el frontend

Abrir la carpeta **raíz del repo** (`Cipher_Forge/`) con Live Server en el
puerto 5501. **No abrir los HTML con doble clic**: usan módulos ES
(`<script type="module">`) y el navegador los bloquea desde `file://`.

- Landing: `http://127.0.0.1:5501/Gestion-fotografias/lading-page/paginaprincipal.html`
- Fotógrafo (login): `http://127.0.0.1:5501/Gestion-fotografias/frontend-fotografo/pages/login.html`
- Cliente (login): `http://127.0.0.1:5501/Gestion-fotografias/frontend-cliente/pages/login.html`
- Correos de verificación (Mailpit): `http://127.0.0.1:8025` — el código de
  verificación del registro llega ahí.

La API queda en `http://127.0.0.1:8080`; cada frontend la apunta desde su
`services/config.js`. Si cambian host o puerto, ajustar `FRONTEND_URL` en
`backend/.env`, recrear los contenedores (`docker compose up -d
--force-recreate`) y regenerar los QR (nacen de `FRONTEND_URL`).

### Comandos útiles

```bash
docker compose logs -f app          # ver logs
docker compose exec app php cron-backup.php   # respaldo manual ahora
docker compose down                 # bajar (conserva los datos)
docker compose down -v              # ¡destructivo! borra base de datos y fotos
```

Tests del frontend cliente (opcionales): `cd frontend-cliente && npm install
&& npm test`.

### Servidor Ubuntu (laboratorio / camino a producción)

El script [`Gestion-fotografias/script.sh`](Gestion-fotografias/script.sh)
automatiza en un servidor Ubuntu/Debian lo que documenta
[`docs/manual-de-usuario-tecnico.md`](Gestion-fotografias/docs/manual-de-usuario-tecnico.md):
instala Docker, genera el `.env` con claves nuevas, reemplaza el Compose de
desarrollo por uno sin Mailpit, publica el sitio con Nginx en el mismo origen
que la API, activa el firewall y — si el DNS ya resuelve — pide el certificado
HTTPS con Certbot.

```bash
sudo bash script.sh --simular       # ver qué haría, sin cambiar nada
sudo bash script.sh --verificar     # revisar el estado actual
sudo bash script.sh --dominio tu-dominio.com --correo tu@correo.com
```

Esto deja la infraestructura lista para contratar dominio, HTTPS y correo
reales; no significa que el proyecto esté desplegado en producción (ver
[Contexto y estado](#8-contexto-no-pensado-para-producción-y-camino-a-producción)). El detalle paso a paso está en
[`docs/manual-migracion-serverubuntu.md`](Gestion-fotografias/docs/manual-migracion-serverubuntu.md)
y [`docs/guia_reconstruccion.md`](Gestion-fotografias/docs/guia_reconstruccion.md).

## 5. Estructura del repositorio

```text
Cipher_Forge/
├── README.md                  ← este archivo
└── Gestion-fotografias/
    ├── frontend-fotografo/    Portal del fotógrafo (pages/ + dom/ + services/ + css/)
    ├── frontend-cliente/      Portal del cliente e invitados (idem)
    ├── lading-page/           Landing pública (grafía real del repo)
    ├── backend/               API PHP 8.2 + MySQL + Docker
    │   ├── src/               controllers, services, repository, validators, helpers…
    │   ├── database/          schema.sql (11 tablas) y migration.sql
    │   ├── docker-compose.yml / Dockerfile / php.ini
    │   └── cron-backup.php    Respaldo diario + purga de colaborativos
    ├── script.sh              Instalador para servidor Ubuntu (Nginx/HTTPS/SMTP)
    ├── sonar-project.properties
    └── docs/                  Requerimientos, modelado, seguridad, actas, manuales
```

El `README.md` dentro de `Gestion-fotografias/` detalla cómo leer el código
de los frontends (`dom/` vs. `services/`) y el flujo de cada rol.

## 6. Equipo y roles

Equipo de desarrollo reducido, con roles de producto y de gestión definidos
desde el *Project Charter* ([`docs/project_charter.md`](Gestion-fotografias/docs/project_charter.md)):

| Persona | Rol en el proyecto | Responsabilidad principal |
| :--- | :--- | :--- |
| **Lemuel Swec** | Cliente / sponsor (fotógrafo real) | Planteó la necesidad en la entrevista inicial, definió prioridades (subida/bajada, marca de agua y cobro) y validó alcance y decisiones de visibilidad de colecciones. |
| **Nicolás Negretto** | Líder / Scrum Master / Frontend | Coordinación del equipo y del proceso Scrum, desarrollo de los frontends y validación de la documentación. |
| **Iván Sandoval** | Sub-líder / Backend | Desarrollo del backend PHP/MySQL y de la infraestructura Docker; transcripción y documentación de la entrevista con el cliente. |
| **Augusto Fernández** | Desarrollador Frontend | Desarrollo de los frontends, documentación de la entrevista y protecciones de seguridad. |

**Metodología:** Scrum — 5 sprints de 3 semanas (15 semanas, 91 puntos de
historia) con revisión del incremento prevista al cierre de cada sprint
([`docs/04_sprint_review.md`](Gestion-fotografias/docs/04_sprint_review.md)).
El cierre formal quedó registrado en el
[`docs/10-acta_de_cierre.md`](Gestion-fotografias/docs/10-acta_de_cierre.md)
(entrega documentada; aceptación firmada del cliente pendiente a esa fecha).

## 7. Documentación del proyecto

Índice completo en [`Gestion-fotografias/docs/README.md`](Gestion-fotografias/docs/README.md).
Los documentos centrales de la carpeta de egreso:

- [`01-requerimientos.md`](Gestion-fotografias/docs/01-requerimientos.md) —
  entrevista con el cliente, RF/RNF, épicas y backlog priorizado.
- [`02-modelado.md`](Gestion-fotografias/docs/02-modelado.md) — arquitectura
  en capas, DER, flujos de subida/descarga y justificación tecnológica.
- [`03-seguridad.md`](Gestion-fotografias/docs/03-seguridad.md) — análisis de
  amenazas (STRIDE/OWASP), Ley 18.331 y controles implementados.
- [`infraestructura.md`](Gestion-fotografias/docs/infraestructura.md) —
  Docker, persistencia, respaldos y **brechas para producción**.
- [`06-testing.md`](Gestion-fotografias/docs/06-testing.md) y
  [`SAST-SonarQube-Reporte.md`](Gestion-fotografias/docs/SAST-SonarQube-Reporte.md)
  — pruebas y análisis estático de seguridad/calidad.
- Manuales de usuario, de despliegue técnico y de migración a Ubuntu Server
  en la misma carpeta `docs/`.

## 8. Contexto: no pensado para producción (y camino a producción)

### Por qué esta versión no es de producción

El alcance lo fijó una **restricción institucional de UTU**: el equipo era
menor de edad y no podía contratar hosting/dominio ni procesar pagos reales.
Por eso la primera versión corre en local/lab (Docker Desktop en desarrollo;
laboratorio en Ubuntu Server con Nginx detrás de NAT), la descarga es sin
cobro y el alcance excluyó, entre otros: app móvil nativa, pasarelas de pago,
descarga masiva en `.zip`, hosting/dominio público y subida directa a
almacenamiento en la nube con colas asíncronas (detalle en el
[Project Charter](Gestion-fotografias/docs/project_charter.md) y en el
[alcance excluido de la primera versión](Gestion-fotografias/docs/01-requerimientos.md#10-alcance-excluido-para-esta-primera-versión)).

### Lo que ya se implementó pensando en producción

- **Secretos fuera del código:** `.env` obligatorio y *fail closed* (sin
  `MYSQL_*`, `JWT_SECRET` o `FRONTEND_URL` el stack no arranca), jamás
  versionado.
- **Superficie mínima:** la API y Mailpit escuchan solo en `127.0.0.1`, la
  base no publica puertos, `DocumentRoot` apunta a `public/`, `uploads/` y
  `backups/` se deniegan por HTTP y el contenedor corre como `www-data`.
- **Seguridad de aplicación:** contraseñas hasheadas, JWT en cookie
  `HttpOnly` + `SameSite=Strict`, sentencias preparadas (sin inyección SQL),
  autorización siempre en el servidor, verificación de correo y *rate
  limiting* en login/registro/verificación.
- **Resiliencia básica:** respaldos diarios automáticos con rotación de 3
  copias, purga automática de colaborativos no aprobados, validación de
  formato real, tamaños y cuota antes de aceptar archivos.
- **Ruta de migración preparada:** `script.sh` + manuales para pasar a un
  VPS Ubuntu con Nginx, HTTPS y SMTP reales sin tocar el código de la app.

### Lo que falta antes de un despliegue productivo real

Relevado en detalle en la
[arquitectura y requisitos de producción](Gestion-fotografias/docs/infraestructura.md#5-arquitectura-y-requisitos-de-producción-brechas-no-hechos)
y en [riesgos, restricciones y decisiones pendientes](Gestion-fotografias/docs/infraestructura.md#6-riesgos-restricciones-y-decisiones-pendientes)
de `docs/infraestructura.md`, y en [`docs/implementaciones-futuras.md`](Gestion-fotografias/docs/implementaciones-futuras.md):

1. **Contratar** hosting/VPS, dominio y correo SMTP real (reemplazar Mailpit;
   `MAIL_FROM` del dominio propio), y activar HTTPS (`COOKIE_SECURE=true`).
2. **Integrar una pasarela de pago** (el cliente mencionó BROU o Prex como
   ejemplos) para cumplir el objetivo comercial original sin intermediarios.
3. **Almacenamiento y respaldos en serio:** almacenamiento de objetos/CDN
   para los archivos, copias *off-site* que incluyan los binarios de
   `uploads/`, y una **restauración probada** (RPO/RTO definidos).
4. **Imagen inmutable y versionada** (sin bind mount del código), versiones
   pinneadas, *healthcheck* que consulte la base de datos y monitoreo/alertas.
5. **Endurecer lo heredado del entorno local:** CORS con lista cerrada en vez
   de `*`, retirar el token en la URL, errores 500 sin detalle interno,
   *rate limiting* también en subidas, paginación y procesamiento de video
   asíncrono con colas.
6. **Cerrar el ciclo con el cliente:** aceptación formal de la entrega y
   capacitación de uso (registradas como pendientes en el acta de cierre).

Al egresar el equipo y poder el cliente contratar los servicios, la
migración es de **configuración e infraestructura** (`.env`, Compose de
producción, Nginx/TLS, SMTP): el código de aplicación no cambia.

## 9. Licencia / uso

Proyecto académico de egreso de UTU, sin presupuesto asignado. El código se
publica con fines educativos y de evaluación; su uso comercial requiere el
acuerdo con el cliente y, para un entorno real, completar lo que falta
según [Contexto y estado](#8-contexto-no-pensado-para-producción-y-camino-a-producción).
