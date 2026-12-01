# README — Documentación de CCLTPG

## Índice

| Documento | Ruta | Propósito |
| --- | --- | --- |
| `readme.md` | raíz | Presentación integral del proyecto (largo) |
| `estado-actual.md` | `docs/estado-actual.md` | Snapshot verificado del sistema (fecha, commit, estado por área) |
| `vision-alcance.md` | `docs/vision-alcance.md` | Visión, problema, objetivos, alcance, entorno de operación |
| `diseno-arquitectonico.md` | `docs/diseno-arquitectonico.md` | Arquitectura v1.0 + anexo *as-built* |
| `diseno-emisora.md` | `docs/diseno-emisora.md` | Integración Emisora R.A.C. (RF-01…RF-12, E0–E5) |
| `emisora-trazabilidad.md` | `docs/emisora-trazabilidad.md` | Trazabilidad RF/RNF → código → prueba |
| `diccionario-datos.md` | `docs/diccionario-datos.md` | Esquemas `public` y `academic` (reescrito con las 66 tablas reales) |
| `iteraciones.md` | `docs/iteraciones.md` | Historia C0–C9 + E0–E5, separando estado real de firma formal |
| `docs/requirements/README.md` | `docs/requirements/README.md` | Catálogo funcional CAR-01…CAR-12 con estado y evidencia |
| `adr/README.md` | `docs/adr/README.md` | Registro consolidado de ADR-0001…ADR-0006 |
| `runbook/README.md` | `docs/runbook/README.md` | Índice de runbooks (13) |
| `contratos/README.md` | `docs/contratos/README.md` | Índice de contratos canónicos, enmiendas y validación |
| `tasks/README.md` | `docs/tasks/README.md` | Registro de tareas por iteración |
| `apps/api/src/database/migrations/emisora/README.md` | backend migración emisora | Migraciones 0001–0004, tabla de recursos, índices, extendido `MIGRATION_SCHEMAS` |

## Problema y visión

**CCLTPG** es la plataforma web de gestión académica y administrativa del **Centro Cultural Lucy Tejada**, adscrito a la Alcaldía de Pereira, Colombia. Centraliza registro de estudiantes, inscripción en programas formativos, control de asistencia, evaluación cualitativa, generación de reportes y visualización de métricas mediante dashboards interactivos, sustituyendo la dependencia de la plataforma externa de la Alcaldía y de registros manuales.

**Releases:**
- **1.0** — autenticación, gestión de estudiantes, inscripción, consulta académica y asistencia.
- **2.0** — reportes, dashboards y notificaciones.
- **3.0** — accesibilidad, responsividad y compatibilidad extendida.

## Estructura de documentación

| Documento | Ruta | Propósito |
| --- | --- | --- |
| README | `readme.md` | Introducción general, estado, equipo, guía de inicio |
| `docs/estado-actual.md` | `docs/estado-actual.md` | Snapshot verificado (commit, estado por área, comandos) |
| `docs/vision-alcance.md` | `docs/vision-alcance.md` | Visión y alcance (V1.0) |
| `docs/diseno-arquitectonico.md` | `docs/diseno-arquitectonico.md` | Arquitectura v1.0 + anexo as-built |
| `docs/diseno-emisora.md` | `docs/diseno-emisora.md` | Plan Emisora R.A.C. (RF-01…RF-12, E0–E5) |
| `docs/emisora-trazabilidad.md` | `docs/emisora-trazabilidad.md` | RF/RNF → código → prueba |
| `docs/diccionario-datos.md` | `docs/diccionario-datos.md` | Esquemas public/academic (reescrito) |
| `docs/iteraciones.md` | `docs/iteraciones.md` | C0–C9 + E0–E5, separando implementado vs firmado |
| `docs/requirements/README.md` | `docs/requirements/README.md` | Catálogo funcional CAR-01…CAR-12 |
| `docs/adr/README.md` | `docs/adr/README.md` | ADR-0001…ADR-0006 |
| `docs/runbook/README.md` | `docs/runbook/README.md` | 13 runbooks + índice |
| `docs/contratos/README.md` | `docs/contratos/README.md` | Índice de contratos y cambios |
| `docs/reviews/README.md` | `docs/reviews/README.md` | Nota de archivo histórico de compuertas |
| `docs/tasks/README.md` | `docs/tasks/README.md` | Registro de tareas por iteración |
| `apps/api/README.md` | `apps/api/README.md` | Reescritura: ya no es esqueleto Iteración 1 |
| `apps/web/README.md` | `apps/web/README.md` | Reescritura: no es plantilla Vite |
| `packages/contracts/README.md` | `packages/contracts/README.md` | Corrección: 101 paths, 118 operations, 101 events |
| `infra/compose/README.md` | `infra/compose/README.md` | Añadir `emisora` y servicios reales |
| `infra/deploy/README.md` | `infra/deploy/README.md` | Declarar explícitamente que no hay despliegue productivo ni tag |
| READMEs de migraciones (`public`, `academic`, `migrator`) | `apps/api/src/database/migrations/*.ts` | Actualizar tablas y estados |

## Contenido rápido

- **Problema:** centralizar registro de estudiantes, inscripciones, asistencia, evaluación, reportes y métricas.
- **Arquitectura:** monolito modular NestJS, TypeScript estricto, PostgreSQL 16, Kysely, Redis, BullMQ, OpenAPI code-first.
- **Frontend:** React + Vite + MUI, cliente generado desde OpenAPI, rutas públicas/privadas, extensión Emisora.
- **Emisora R.A.C.:** nuevo contexto con esquema `emisora`, 31 recursos, 8 acciones por recurso, 54 operaciones, 64 eventos (antes 62+1 enmienda), 13 perfiles, 285 permisos.
- **Seguridad:** Argon2id, JWT 900 s, refresh rotativo 7 d, CSRF, CSP, TLS 1.2+, PII cifrado AES-256-GCM, auditoría inmutable, outbox idempotencia.
- **CI:** 5 jobs (quality, contracts, integration, e2e, security); k6 manual para rendimiento (RNF-06).
- **Despliegue:** placeholder; no hay producción ni tag.

Ver detalles en los documentos vinculados.
