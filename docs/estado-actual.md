# Estado actual — CCLTPG

- **Fecha:** 2026-12-01
- **Commit:** `587066d` (rama `main`, árbol limpio)
- **Método:** verificación por lectura de código, contratos y migraciones; comandos reproducibles en §7.

## 1. Resumen

CCLTPG es un monorepo pnpm (Node 22, pnpm 9.15.4) con backend NestJS (`@ccltpg/api`), SPA React/Vite/MUI (`@ccltpg/web`), configuración compartida (`@ccltpg/config`) y contratos (`@ccltpg/contracts`). El sistema cubre identidad/acceso, auditoría, archivos, notificaciones, exportaciones, analítica, académico y el módulo Emisora R.A.C. (E0–E5). No existe despliegue a producción ni tag de release.

## 2. Backend

| Área | Estado |
| --- | --- |
| Runtime | Node 22, NestJS 12, TypeScript estricto, ESM |
| Contextos de negocio | 8: `academic`, `analytics`, `audit`, `emisora`, `exports`, `files`, `identity`, `notifications` |
| Transversales | `health` (live/ready), `metrics` (Prometheus, fuera de `/api/v1`) |
| API | 101 paths, 118 operaciones, prefijo `/api/v1` |
| Autenticación | Login, MFA TOTP, enroll/confirm, recovery codes, refresh rotativo, logout, cambio de contraseña |
| Autorización | RBAC con 16 perfiles, 285 permisos, guard global, denegación por defecto |
| Auditoría | 101 eventos en catálogo, escritura transaccional, inmutabilidad por privilegios + disparador |
| Datos | PostgreSQL 16, Kysely, 3 esquemas, 66 tablas, 17 migraciones, seeds idempotentes |
| Observabilidad | Pino, OpenTelemetry opcional, métricas Prometheus |

## 3. Frontend

| Área | Estado |
| --- | --- |
| Stack | React 19 + Vite + TypeScript + MUI |
| Rutas | 24 entradas en `App.tsx` (5 públicas + 19 privadas) + 4 subrutas de Emisora |
| Navegación | `SideDrawer` filtrada por permisos (`hasPermission`) |
| Autenticación | Login, MFA verify/enroll, cambio de contraseña, restauración de sesión |
| Cliente API | `src/api/client.ts` con tipos generados, errores, idempotencia y descargas autenticadas |
| Accesibilidad | Pruebas `axe`, responsive y teclado |
| Emisora | Extensión bajo `/emisora/*`: Home, Operación, Operación E3, Operación E4 |

## 4. Contratos y datos

| Artefacto | Valor |
| --- | --- |
| `packages/contracts/openapi.json` | 101 paths, 118 operaciones |
| `packages/contracts/events.json` | 101 eventos |
| `packages/contracts/public-routes.json` | 4 rutas públicas |
| Esquemas | `public` (14 tablas), `academic` (9), `emisora` (43) |
| Migraciones | `public` 0001–0009, `academic` 0007–0010, `emisora` 0001–0004 |
| Seeds | `identity.seed.ts`, `emisora.seed.ts`, `run.ts` |

## 5. Pruebas y CI

| Suite | Archivos / casos |
| --- | --- |
| API unitarias/API | 41 specs |
| Integración | 9 specs |
| Arquitectura | 1 spec |
| Web | 15 archivos |
| E2E | 8 specs |
| Casos `it/test` aproximados | ~409 |
| Jobs CI | 5: `quality`, `contracts`, `integration`, `e2e`, `security` |
| Carga | k6 manual (`pnpm load:emisora`), no en CI |

## 6. Despliegue y estado formal

- No hay despliegue a producción.
- No hay tag de release.
- `infra/deploy` es solo un README placeholder.
- Las compuertas C0–C9 pueden estar abiertas o sin firmar; eso no implica que el código no exista. La distinción es: **implementado**, **verificado**, **firmado**, **etiquetado**, **desplegado**.

## 7. Comandos de verificación

```bash
# Contrato
node -e "const o=require('./packages/contracts/openapi.json');let n=0;for(const p of Object.values(o.paths))for(const m of ['get','post','put','patch','delete'])if(p[m])n++;console.log('paths',Object.keys(o.paths).length,'ops',n)"
node -e "console.log('events',require('./packages/contracts/events.json').events.length)"
node -e "console.log('public',require('./packages/contracts/public-routes.json').routes.length)"

# Permisos y perfiles
grep -c "':'" apps/api/src/modules/identity/domain/permissions.ts
grep -c "codigo:" apps/api/src/modules/identity/domain/perfiles.ts

# Tablas por esquema
for s in public academic emisora; do echo -n "$s "; grep -rhoE "create table( if not exists)? $s\.[a-z_]+" apps/api/src/database/migrations/$s/*.ts | wc -l; done

# Rutas web
grep -cE "<Route" apps/web/src/App.tsx
```

## 8. Vacíos conocidos

- No existe catálogo funcional CAR-01…CAR-12 previo; se crea en `docs/requirements/funcionales.md`.
- No hay índice de contratos; se crea en `docs/contratos/README.md`.
- No hay README de migraciones `emisora`; se crea.
- `docs/reviews` y `docs/tasks` son históricos y no reflejan el estado actual.