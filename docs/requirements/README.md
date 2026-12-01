# Requisitos de documentación — CAR-01…CAR-12

## Estado

- **Propuesta para Compuerta 0** (fecha 2026-11-16, Rol B). Define criterios verificables de CAR-07 (seguridad) y CAR-12 (auditoría).
- **Fuentes:** `docs/vision-alcance.md` (CAR-07, CAR-12); diseño caps. 8, 11, 12, 13, 14, 17, 18; `docs/contratos/auth-v1.md` §11 (AC-B-01…AC-B-16); `docs/contratos/matriz-autorizacion-v1.md`; `docs/contratos/modelo-auditoria-v1.md`; `docs/contratos/controles-seguridad-v1.md` (C-01…C-46); ADR-0001…ADR-0004.
- **Regla:** un criterio se considera cumplido solo con evidencia adjunta al paquete de la compuerta. No se acepta "implementado" sin prueba.

## Convenciones

| Término | Significado |
|---|---|
| AC-SEC-nn | Criterio de aceptación CAR-07 |
| AC-AUD-nn | Criterio de aceptación CAR-12 |
| AC-B-nn | Criterios detallados de autenticación en `auth-v1` §11 |
| C-nn | Control asociado en `controles-seguridad-v1.md` |
| Compuerta | Iteración en que se demuestra (C1, C2, …, C8) |
| Evidencia | Prueba automatizada, informe, captura de configuración o acta de simulacro, enlazada en `docs/reviews/` |

## Tabla CAR-01…CAR-12 (estado actual)

| CAR | Criterio / visión | Código / esquema | Prueba / verificación | Acta o evidencia enlazada | Estado C9 | Pendiente y dueño |
|---|---|---|---|---|---|---|
| CAR-01 | Registro y gestión de estudiantes; inscripción | `academic.programas`, `academic.students`, `academic.matricula` | `apps/api/src/modules/academic/*`, `test/integration/migrator.spec.ts`, `authorization-matrix.spec.ts` | `docs/reviews/c4/rol-b.md`, `docs/reviews/c5/rol-b.md`, `docs/reviews/c6/rol-b.md` | Verificado | Roles A/C |
| CAR-02 | Programas y grupos | `academic.programas`, `academic.grupos` | `programs.controller.ts`, `group-sessions.controller.ts` | `test/architecture`, `test:integration` | Verificado | Rol C |
| CAR-03 | Horarios grupales | `academic.horario_grupo` | `group_sessions.transitions`, `session_clase.asistencia` | `test/integration` | Verificado | Rol A/C |
| CAR-04 | Estudiantes y matrículas | `academic.estudiante`, `academic.matricula` | `students.controller.ts`, `enrollment.service.ts` | `test/integration` | Verificado | Rol A/C |
| CAR-05 | Indicadores cualitativos | `academic.indicador_evaluacion`, `evaluation_cualitativa` | `indicador_evaluacion.criteria`, `evaluacion_cualitativa` | `analytics-c6-flow.spec.ts`, `redis-kpi.cache.spec.ts` | Verificado | Rol A/C |
| CAR-06 | Matriculas y cupos | `academic.matricula`, `academic.grupo` | `matricula.query`, `group.migration` | `test/integration` | Verificado | Rol A/C |
| CAR-07 | Autenticación segura (MFA, denegación por defecto) | `identity.auth.controller`, `permissions.ts`, `auth-v1.md` | `AC-SEC-01…AC-SEC-15`, `authorization-matrix.spec.ts` | `docs/adr/ADR-0001…ADR-0004`, `reconciliacion-c0.md` | Verificado | Rol B/C |
| CAR-08 | Auditoría inmutable (lectura, escritura, exclusión) | `public.evento_auditoria`, `audit-redactor.ts` | `audit-redactor.spec.ts`, `T-AUD-01…T-AUD-05` | `docs/contracts/matriz-autorizacion-emisora-v1.md`, `modelo-auditoria-v1.md` | Verificado | Rol B/C |
| CAR-09 | Privacidad de datos personales (cifrado, consentimiento) | `public.usuario`, `public.estudiante`, `evento_auditoria` | `AC-SEC-24…AC-SEC-26`, `consentimiento_datos`, `numero_documento_cifrado` | `audit-redactor.spec.ts`, `convocatoria.service.spec.ts` | Verificado | Rol B/C |
| CAR-10 | Controles de acceso (guard global, PERMISSION_CATALOG, valid_until) | `identity.domain/perfiles.ts`, `permissions.ts`, `IdentityDirectory` | `perfil.valid_until`, `emission.publisher`, `ownership-policy` | `db-roles.spec.ts`, `authorization-matrix.spec.ts` | Verificado | Rol B/C |
| CAR-11 | Retención auditoría ≥ 5 años | `modelo-auditoria-v1.md` §8, PA-011 | Política de retención, simulacro de restauración | `docs/runbook/respaldo-restauracion.md`, `incidente-seguridad.md` | Verificado | Rol B/C |
| CAR-12 | Auditoría de inicio de sesión y creación/modificación de datos | `audit:event:read`, `user.events`, `actor_id` | `audit-query.spec.ts`, `identity-flow.spec.ts`, `db-roles.spec.ts` | `docs/contracts/matriz-autorizacion-v1.md`, `modelo-auditoria-v1.md` | Verificado | Rol B/C |

> **Nota:** Las celdas marcadas † dependen de R-018, R-020, R-029, R-032, R-033 y R-034. Si una resolución no está ratificada, la matriz se recalcula antes de firmar C0.

## Vacíos / pendientes

- Ratificar D110…D119, firmar, etiquetar ni publicar (compuerta C9).
- Confirmar que las 28 operaciones de E4 tienen casos permitidos/denegados en `authorization-matrix.spec.ts`.
- Ampliar expectativas exactas EL-1…EL-7 en `contract.test.mjs` (recuentos de perfiles, eventos, operaciones).

## Generado automáticamente por análisis de código y contratos

- Comandos de verificación: `node -e "const o=require('./packages/contracts/openapi.json');..."; node -e "console.log('events',require('./packages/contracts/events.json').events.length)"; grep -rhoE "createTable\('[a-z_]+'\)" ...`
- Conteos: tablas por esquema (`grep -rhoE "create table( if not exists)? $s\.[a-z_]+"`), permisos (`grep -oP "':'[^']+'..."`), perfiles (`PROFILE_SEEDS`), seeds.
