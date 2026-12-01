# CCLTPG — Plataforma de Gestión del Centro Cultural Lucy Tejada

## 1. Resumen ejecutivo

CCLTPG es una plataforma web integrada (monolito modular NestJS) que centraliza registro de estudiantes, inscripción en programas formativos, control de asistencia, evaluación cualitativa, generación de reportes y visualización de métricas mediante dashboards interactivos. Sustituye la dependencia de la plataforma externa de la Alcaldía de Pereira y de registros manuales. En ejecución desde 2026-11-27 (commit `587066d`), en la rama `main`, árbol limpio. No existe despliegue a producción ni tag de release; `infra/deploy` es un placeholder.

## 2. Arquitectura y stack

| Capa | Tecnologías |
|---|---|
| **Runtime** | Node.js 22.19+, pnpm 9.15.4 |
| **Backend** | NestJS 12, TypeScript estricto, ESM |
| **Frontend** | React 19 + Vite + TypeScript + MUI (v5) |
| **Base de datos** | PostgreSQL 16 (Kysely para acceso y migraciones reversibles) |
| **Mensajería** | Redis 7 + BullMQ (trabajos en segundo plano) |
| **Observabilidad** | Pino (logs), OpenTelemetry opcional, Prometheus (métricas) |
| **Infra dev** | Docker Compose (Postgres 16, Redis 7, MinIO) — no ejecutado en máquina de desarrollo; integrado con PostgreSQL embebido |

## 3. Contextos (esquemas)

- `public` — núcleo compartido (identidad, auditoría, archivos, notificaciones, exportaciones, analítica).
- `academic` — negocio académico (programas, grupos, estudiantes, matrícula, asistencia, evaluación).
- `emisora` — módulo Emisora R.A.C. (RF-01…RF-12, E0–E5), esquema propio con 43 tablas y 4 migraciones.

## 4. Rutas API (prefijo `/api/v1`)

- 101 paths, 118 operaciones, 4 rutas públicas (`public-routes.json`).
- Endpoints clave: `POST /api/v1/auth/login`, `POST /api/v1/auth/password`, `GET /api/v1/health/live`, `GET /api/v1/health/ready`, `GET /api/v1/metrics`, `GET /api/v1/audit/events`, subrutas `/emisora/*`.

## 5. Autenticación y RBAC

- Login JWT HS256 kid, 900 s expiry, MFA TOTP 6 dígitos, 10 códigos recuperación uno solo uso.
- Refresh rotativo 7 días absolutos, revocación al reutilizar.
- Logout revoca familia de tokens, borra cookies `__Host-`, `Secure`, `SameSite=Strict`, `Path=/`.
- Matriz de permisos: gramática `contexto:recurso:acción`, 285 permisos (37 base + 31×8 Emisora), 16 perfiles (3 base + 13 Emisora). Denegación por defecto: `manage` implica `read`/`read_own`; `read` implica `read_own`; `update` implica `update_own`.

## 6. Migraciones

- Tres esquemas: `public` (0001–0009), `academic` (0007–0010), `emisora` (0001–0004).
- Cada migración implementa `up`/`down`; solo rol `ccltpg_migrator` puede ejecutar DDL; validación `up → down → up` sobre base vacía antes de considerar entregada.

## 7. Datos

- Tablas: 66 totales (14 en `public`, 9 en `academic`, 43 en `emisora`).
- Claves primarias UUIDv7 generadas en aplicación.
- Integridad: FK con `ON DELETE RESTRICT` salvo indicación contraria.
- Sensibles cifradas a nivel de app (email, dirección, teléfono, nombre): AES-256-GCM + HMAC-SHA256 índice ciego.

## 8. Contratos

- OpenAPI code-first en `packages/contracts/openapi.json` (101 paths, 118 operaciones, 101 eventos, 4 rutas públicas).
- Eventos: `packages/contracts/events.json` (101 eventos).
- Public routes: `public-routes.json` (4).

## 9. Pruebas y CI

- Unidades API: 41 specs; integración: 9; arquitectura: 1; web: 15 arch/files; E2E: 8 specs.
- Jobs CI: quality, contracts, integration, e2e, security (5 jobs).
- Lado de rendimiento: k6 manual `k6/emisora-programacion.js` (RNF-06) — 200 VUs, 17 960 peticiones, p95 9,82 ms, 0% fallidos, 0 errores 5xx, 53 880/53 880 checks. Umbrales cumplidos.

## 10. Seguridad

- Argon2id (m=19456 KiB, t=2, p=1) para hash passwords.
- JWT 900 s, refresh rotativo 7 d, CSRF, CSP restrictiva, HSTS, Helmet.
- Permissions-Policy sin cámara, micrófono, geolocalización, pago, USB.
- TLS 1.2+ forzado, HSTS.
- CORS lista exacta; respuesta 403 si no autorizado.
- BODY_LIMIT 1 MB; 413 si excede.
- Secrets en gestor (gitleaks), rotación con `kid`, acepta dos claves durante transición.

## 11. Despliegue

- Placeholder; no hay producción ni tag. `infra/deploy` define servicios (Postgres 5432, Redis 6379, MinIO 9000/9001).
- No se ha ejecutado Compose en máquina de desarrollo; se verificó con PostgreSQL 16 embebido.

## 15. Entorno de desarrollo

- `pnpm install --frozen-lockfile`
- `pnpm dev` (API + SPA en localhost).
- Copiar `.env.example` → `.env` con `DATABASE_URL`, `DATABASE_MIGRATOR_URL`, `REDIS_URL`, `CORS_ORIGINS`, etc.

## 16. Próximos pasos (next moves)

1. Actualizar `docs/vision-alcance.md` (estado actual).
2. Actualizar `docs/requirements/seguridad.md` (estado).
3. Reescribir `readme.md` completo (hacemos ahora).
4. Completar `docs/runbook/emisora.md` (ya existente), `packages/config/README.md` (existe), READMEs de migraciones (existen).
5. Corregir inconsistencias de numeración en documentos reescritos.
6. Validar: `git diff --check`, `pnpm contracts:validate`, `pnpm contracts:lint`, link checks.

---

*Documentación integrada — vista completa del sistema desde diseño, desarrollo, backend y frontend.*