# apps/api — Backend (CCLTPG)

Backend NestJS (TypeScript estricto, ESM) del monolito modular CCLTPG. Aloja los contextos `academic`, `analytics`, `audit`, `emisora`, `exports`, `files`, `identity` y `notifications` (esquema `public`), más `health` y `metrics`.

## Requisitos

- Node.js 22.19+ (`.nvmrc` en la raíz).
- pnpm 9.15.4.
- PostgreSQL 16 y Redis 7 (vía `infra/compose`).

## Comandos

```bash
pnpm install                       # desde la raíz
pnpm --filter @ccltpg/api dev      # nest start --watch
pnpm --filter @ccltpg/api build    # nest build
pnpm --filter @ccltpg/api typecheck
pnpm --filter @ccltpg/api lint
pnpm --filter @ccltpg/api test             # unitarias + API (Vitest)
pnpm --filter @ccltpg/api test:integration # PostgreSQL real
pnpm --filter @ccltpg/api test:architecture
pnpm --filter @ccltpg/api openapi:generate
```

Migraciones (requieren `DATABASE_MIGRATOR_URL`):

```bash
pnpm --filter @ccltpg/api migrate:status
pnpm --filter @ccltpg/api migrate:up [public|academic|emisora|all]
pnpm --filter @ccltpg/api migrate:down public|academic|emisora
pnpm --filter @ccltpg/api db:seed          # tsx src/database/seeds/run.ts
pnpm --filter @ccltpg/api openapi:generate # regenera packages/contracts/openapi.json y events.json
```

## Endpoints

| Método | Ruta | Descripción |
| --- | --- | --- |
| GET | `/api/v1/health/live` | Liveness: proceso vivo, `uptimeSeconds`, `timestamp`, `requestId` |
| GET | `/api/v1/health/ready` | Readiness: PostgreSQL y Redis; 503 en Problem Details si fallan |
| GET | `/metrics` | Métricas Prometheus; fuera de `/api/v1`, excluido del contrato y restringido por red/mTLS en producción |

Contrato completo: `packages/contracts/openapi.json` (101 paths, 118 operaciones, 101 eventos, 4 rutas públicas). Ver `packages/contracts/README.md`.

## Seguridad HTTP

`src/bootstrap/configure-app.ts` concentra la línea base:

- Helmet con CSP restrictiva, `nosniff`, `SAMEORIGIN`, `no-referrer`, COOP/CORP y HSTS en producción.
- `Permissions-Policy` sin cámara, micrófono, geolocalización, pago ni USB.
- CORS por lista exacta; un `Origin` no permitido responde **403** `CORS_ORIGIN_DENIED` en Problem Details.
- Límite de cuerpo configurable (`BODY_LIMIT`, 1 MB por defecto); el exceso responde 413.
- Prefijo global `/api/v1`; `/metrics` queda excluido.
- `X-Powered-By` deshabilitado.
- Validación global con `whitelist` y `forbidNonWhitelisted`.

## Observabilidad

- **Logs:** Pino estructurado con `requestId` (UUIDv7), `traceId`/`spanId` cuando OTel está activo y redacción de tokens y PII (email, documento, teléfono, dirección, nombres).
- **Métricas:** `prom-client` en `/metrics` con `ccltpg_http_requests_total`, `ccltpg_http_request_duration_seconds` y métricas por defecto de Node con prefijo `ccltpg_`.
- **Trazas:** OpenTelemetry opcional. Se activan con `OTEL_ENABLED=true`; instrumentan HTTP, Express, PostgreSQL y Redis y exportan por OTLP/HTTP.

## Estructura

```text
src/
  main.ts                         # arranque, métricas y escucha
  app.module.ts                   # registra contextos (incluye EmisoraModule)
  bootstrap/configure-app.ts      # Helmet, CORS, límites, prefijo y filtros
  database/                       # Kysely + Redis y migrador por esquema
    migrations/
      public/                     # 0001–0009 (14 tablas)
      academic/                   # 0007–0010 (9 tablas)
      emisora/                    # 0001–0004 (43 tablas)
    seeds/                        # identity.seed.ts, emisora.seed.ts, run.ts
  health/                         # liveness, readiness y DTOs del contrato
  metrics/                        # endpoint Prometheus (fuera de /api/v1)
  openapi/                        # construcción y generación del contrato
  shared/
    auth/                         # @Public() para la allowlist de C2
    config/env.ts                 # validación de entorno con zod
    errors/                       # Problem Details, DTOs y validación
    http/                         # requestId tipado
    observability/                # pino, métricas, trazas e instrumentación
    openapi/                      # decorador ApiContract (x-* de R-028)
  modules/
    academic/                     # programas, grupos, estudiantes, matrícula, asistencia, evaluación
    analytics/                    # KPIs, dashboards
    audit/                        # auditoría inmutable
    emisora/                      # RF-01…RF-12, RNF-01…RNF-06 (E0–E5)
    exports/                      # reportes PDF/XLSX/CSV
    files/                        # archivos, cuarentena
    identity/                     # autenticación, MFA, RBAC
    notifications/                # notificaciones y plantillas
```

## Variables de entorno

Copiar `.env.example` de la raíz a `.env`. Mínimas para arrancar:

- `DATABASE_URL` (rol `ccltpg_app`).
- `DATABASE_MIGRATOR_URL` (rol `ccltpg_migrator`, solo migraciones).
- `DATABASE_READONLY_URL` (rol `ccltpg_readonly`, pruebas y consultas).
- `REDIS_URL`.
- `CORS_ORIGINS`, `BODY_LIMIT`, `HEALTH_TIMEOUT_MS`, `LOG_LEVEL`.

Opcionales de observabilidad:

- `OTEL_ENABLED` (`false` por defecto).
- `OTEL_SERVICE_NAME` (`ccltpg-api` por defecto).
- `OTEL_EXPORTER_OTLP_ENDPOINT` (`http://localhost:4318/v1/traces` por defecto).

La API valida el entorno con zod y falla al arrancar si una variable obligatoria es inválida.

## Pruebas

| Suite | Qué cubre |
| --- | --- |
| `test/api` | Salud, Problem Details, cabeceras, CORS, 413, métricas y redacción de PII |
| `test/integration` | Migrador `up/down/up`, historiales por esquema y privilegios de roles |
| `test/architecture` | Reglas de `dependency-cruiser` + violaciones deliberadas de dominio y contextos |
| `pnpm test:security` | Escáner de secretos y sus casos negativos |
| `pnpm test:contracts` | Validador R-028/R-031/allowlist |

## Limitaciones conocidas

- Sin Docker en la máquina de desarrollo actual: Compose no se ha ejecutado; la integración se verificó con PostgreSQL 16 embebido.
- Las carpetas de migraciones no se copian a `dist` en el build; el empaquetado de producción se resuelve en C5.
- Sin guard de autorización todavía; solo existe la marca `@Public()` y la allowlist de contrato para C2.
- Las trazas requieren un colector externo; C1 no incluye un backend de trazas.
- El bundle web supera 500 kB; se resuelve en C5.

## Referencias

- `docs/diseno-arquitectonico.md` (caps. 4–6, 16–19)
- `docs/contratos/` (propuestas pendientes de ratificación de C0)
- `docs/diccionario-datos.md`
- `docs/runbook/` (arranque, migraciones, operación, secretos e incidentes)
- `docs/reviews/` y `docs/tasks/` (histórico)