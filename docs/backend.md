# Backend — CCLTPG (NestJS)

## 1. Stack y runtime

- **Runtime:** Node.js 22.19+, pnpm 9.15.4
- **Framework:** NestJS 12, TypeScript estricto, ESM
- **Base de datos:** PostgreSQL 16 (Kysely para acceso a datos y migraciones reversibles)
- **Mensajería:** Redis 7 + BullMQ para trabajos en segundo plano
- **Observabilidad:** Pino (logs), OpenTelemetry (traces), Prometheus (métricas)
- **Contratos:** OpenAPI code-first (generado desde controladores/DTOs), `packages/contracts/openapi.json`, `events.json`, `public-routes.json`

## 2. Contextos de negocio (8)

| Contexto | Responsabilidad | Tablas (esquema) | Operaciones clave | Pruebas |
| --- | --- | --- | --- | --- |
| **academic** | Programas, grupos, estudiantes, matrícula, sesiones, asistencia, evaluación | 9 tablas (academic) | `programacion-diaria`, `programacion-item`, `convocatoria`, `realizador`, `proyecto_programa`, `comite`, `grabacion`, `asistencia-cabina`, `audio`, `informe_realizador`, `incentivo`, `resolucion_incentivo`, `orden_emision`, `promo`, `publicacion`, `transmision`, `viatico`, `prestamo_mifi`, `turno_operador`, `lectura`, `bitacora`, `obra`, `reporte_obra`, `pago_derechos`, `parametro_reporte`, `planilla_emision`, `archivo_emisora`, `tramite_externo`, `soporte_tramite` | `apps/api/test/integration/*emisora*.spec.ts` y `apps/api/test/integration/migrator.spec.ts`, `db-roles.spec.ts` |
| **analytics** | KPIs, dashboards, reportes, métricas | `public` (vistas de lectura) | `kpis`, `reportes`, `reportes-desplazamiento`, `reportes-obras` | `apps/api/test/architecture` |
| **audit** | Auditoría inmutable, auditoría de auditoría | `public` (evento_auditoria, archivo_outbox, idempotency_key) | `audit:event:create`, `audit:event:read` | `apps/api/test/integration/db-roles.spec.ts` |
| **files** | Gestión de archivos (carga, descarga, cuarentena) | `public` (archivo, archivo_emisora) | `files:document:create`, `files:document:download`, `files:document:delete` | `apps/api/test/api/security-headers.spec.ts` |
| **notifications** | Notificaciones persistidas, canales app/email | `public` (notificacion, plantilla_notificacion, preferencia_notificacion) | `notifications:notification:create`, `notifications:notification:read_own`, `notifications:preference:read_own` | `apps/api/test/api/authorization-matrix.spec.ts` |
| **exports** | Generación y descarga de reportes (PDF/XLSX/CSV) | `public` (exportes, reportes) | `exports:report:export`, `exports:report:generate` | `apps/api/test/integration/exports.spec.ts` |
| **identity** | Autenticación, MFA, refresh, logout, password reset | `public` (usuario, perfil, perfil_permiso, usuario_perfil, refresh_token) | `auth:login`, `auth:mfa/verify`, `auth:mfa/enroll`, `auth:mfa/recovery-codes`, `auth:refresh`, `auth:logout`, `auth:pwd` | `apps/api/test/api/security-headers.spec.ts`, `apps/api/test/api/authorization-matrix.spec.ts` |
| **health** | Liveness (`/health/live`), readiness (`/health/ready`) | `public` (health) | `health:live`, `health:ready` | `pnpm test:integration` |

| Contexto | Responsabilidad | Tablas (esquema) | Operaciones clave | Pruebas |
| --- | --- | --- | --- | --- |
| **metrics** | Métricas Prometheus, health endpoints | `metrics` (endpoint `/metrics` fuera de `/api/v1`) | `ccltpg_http_requests_total`, `ccltpg_http_request_duration_seconds` | `pnpm test:security` |

## 3. Autenticación y MFA

- **Login:** `POST /api/v1/auth/login` → JWT 900 s, firma `HS256`, `kid`, sin PII.
- **MFA:** TOTP 6 dígitos, 10 códigos de recuperación únicos, cada código único de uso, regenerar invalida anteriores.
- **Refresh:** 7 días absolutos, rotación en cada uso, familia de tokens con `kid`, revocación al reutilizar.
- **Logout:** revoca familia de tokens, borra cookies (`__Host-`, `Secure`, `SameSite=Strict`, `Path=/`).
- **Cambio de contraseña:** `POST /api/v1/auth/password` → `debe_cambiar_password` → hash Argon2id `m=19456 KiB, t=2, p=1`.

## 4. Autorización y RBAC

- **Gramática:** `contexto:recurso:acción` (p. ej. `emisora:programacion:manage`).
- **Matriz ejecutable:** 285 permisos (37 base + 31×8 Emisora), 16 perfiles (3 base + 13 Emisora).
- **Denegación por defecto:** `manage` implica `read` y `read_own`; `read` implica `read_own`; `update` implica `update_own`.
- **`*` solo en recurso:** permite `read`/`write` de cualquier acción en el recurso.
- **Permisos de recursos:** `emisora:*` (31 recursos) con 8 acciones por recurso (p. ej. `manage`, `create`, `update`, `read`, `read_own`, `update_own`, `delete`, `export`).
- **Pruebas:** matriz de autorización (`authorization-matrix.spec.ts`) sobre las 118 operaciones del contrato.

## 5. Migraciones

- **Por esquema:** `public`, `academic`, `emisora`. Cada esquema tiene historial `kysely_migration` y candado `kysely_migration_lock`.
- **Ejecución:** `pnpm --filter @ccltpg/api migrate:up public`, `pnpm --filter @ccltpg/api migrate:up academic`, `pnpm --filter @ccltpg/api migrate:up emisora`.
- **Reversión:** `down` requiere esquema explícito.
- **Regla de validación:** `up → down → up` sobre base vacía antes de aceptar.

## 6. Migraciones y semillas (detalle)

- **Migraciones base:** `public` 0001–0009, `academic` 0007–0010, `emisora` 0001–0004.
- **Migraciones de `emisora`:** `apps/api/src/database/migrations/emisora/0001_create_emisora_core.ts`, `0002_create_emisora_operation.ts`, `0003_create_emisora_reporting.ts`, `0004_emisora_indexes.ts`.
- **Semillas:** `apps/api/src/database/seeds/run.ts` ejecuta `seedIdentity` (con `DATABASE_MIGRATOR_URL` y guard de producción) y luego `seedEmisora`.
- **Roles y esquemas:** los esquemas y roles los crea `infra/compose/postgres/init/00-roles.sql`, no una migración.

## 7. Observabilidad

- **Logs:** Pino estructurado con `requestId` (UUIDv7), `traceId`/`spanId` si OTEL está activo, redacción de PII (email, documento, teléfono, dirección, nombres).
- **Métricas:** `ccltpg_http_requests_total`, `ccltpg_http_request_duration_seconds`, métricas por defecto de Node con prefijo `ccltpg_`.
- **Trazas:** OpenTelemetry opcional (`OTEL_ENABLED=true`), instrumenta HTTP, Express, PostgreSQL y Redis, exporta por OTLP/HTTP.

## 8. Seguridad HTTP

- **Helmet:** CSP restrictiva, `nosniff`, `SAMEORIGIN`, `no-referrer`, COOP/CORP y HSTS en producción.
- **Permissions-Policy:** sin cámara, micrófono, geolocalización, pago ni USB.
- **CORS:** lista exacta; respuesta `403 CORS_ORIGIN_DENIED` si no está autorizado.
- **BODY_LIMIT:** 1 MB por defecto, 413 si se supera.
- **Prefijo:** `/api/v1` global; `/metrics` fuera de `/api/v1` y excluido del contrato.

## 9. Pruebas y validación

- **API unitarias:** `test/api` (health, Problem Details, cabeceras, CORS, 413, redacción de PII).
- **Integración:** `test/integration` (migraciones `up/down/up`, historiales por esquema, privilegios de roles).
- **Arquitectura:** `test/architecture` (reglas de `dependency-cruiser`, violaciones deliberadas).
- **Contratos:** `pnpm contracts:validate`, `pnpm contracts:lint`, `pnpm test:contracts`.
- **Seguridad:** `pnpm test:security` (escáner de secretos, casos negativos).

## 10. Limitaciones conocidas

- **Docker:** Compose no se ha ejecutado en la máquina de desarrollo; la integración se verificó con PostgreSQL 16 embebido.
- **Migraciones:** No se copian a `dist` en el build; el empaquetado de producción se resuelve en C5.
- **Guard de autorización:** No existe aún; solo `@Public()` y la allowlist de contrato para C2.
- **Trazas:** Requieren colector externo; C1 no incluye backend de trazas.
- **Bundle web:** >500 kB, se resuelve en C5.
- **Contratos:** La tabla `public-routes.json` debe actualizarse manualmente cuando se añada una ruta pública.

## 11. Referencias

- `readme.md`, `docs/estado-actual.md`
- `docs/diseno-arquitectonico.md`, `docs/backend.md` (este documento)
- `docs/contratos/`, `docs/runbook/`, `docs/adr/`, `docs/requirements/seguridad.md`
- `docs/reviews/` y `docs/tasks/` (histórico)
