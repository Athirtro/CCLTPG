# Catálogo funcional — CAR-01…CAR-12 (estado y evidencia)

- **Estado:** generado desde visión, diseño, contratos y pruebas (no se inventan requisitos).
- **Método:** cada fila enlaza el criterio de la visión con implementación, contrato y prueba.
- **Leyenda de estados:** `Implementado/Verificado` = código + pruebas verdes; `Parcial` = código pero evidencia incompleta; `Vacío` = no hay código ni prueba.
- **Fuentes:** `docs/vision-alcance.md` (CAR-01…CAR-12), `docs/diseno-arquitectonico.md` (capítulos 7–14), `packages/contracts/openapi.json`, `events.json`, `public-routes.json`, `docs/reviews/c9/trazabilidad.md`, `docs/emisora-trazabilidad.md`, `docs/requirements/seguridad.md`.

## CAR-01: Registro y gestión de estudiantes; inscripción en programas formativos

| Criterio de la visión | Implementación | Operaciones contrato | Prueba / evidencia | Estado |
|---|---|---|---|---|
| Registro de estudiantes con datos personales y consentimiento | `academic.estudiante`, `seedIdentity`/`seedEmisora`, `POST /academic/students` | `POST /academic/students`, `PATCH /academic/students/{id}` | `students.controller.ts`, `seedIdentity`, `test/integration/migrator.spec.ts` | Implementado/Verificado |
| Inscripción en programas y grupos | `academic.matricula`, `academic.enrollments` | `POST /academic/enrollments`, `POST /academic/enrollments/{id}/transitions` | `enrollment.service.ts`, `authorization-matrix.spec.ts` | Implementado/Verificado |
| Consulta académica (estudiante, horario, evaluaciones) | `me-academic.controller.ts`, `GET /me/student`, `/me/enrollments`, `/me/schedule`, `/me/evaluations` | `GET /me/student`, `GET /me/enrollments`, `GET /me/schedule`, `GET /me/evaluations` | `me-academic.controller.ts`, `test/integration/academic-admin.spec.ts` | Implementado/Verificado |

## CAR-02: Programas y grupos

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Programas formativos con área, cupo, estado | `academic.programa_formativo`, `POST /academic/programs` | `POST /academic/programs`, `GET /academic/programs` | `programs.controller.ts`, `test/architecture` | Implementado/Verificado |
| Grupos con código, educador, período, cupo | `academic.grupo`, `POST /academic/groups` | `POST /academic/groups`, `GET /academic/groups` | `groups.controller.ts`, `group-sessions.controller.ts` | Implementado/Verificado |
| Horario de grupo (día, hora inicio/fin) | `academic.horario_grupo` | `GET /academic/groups/{id}/schedule`, `PUT /academic/groups/{id}/schedule` | `group-sessions.controller.ts` | Implementado/Verificado |

## CAR-03: Sesiones, asistencia y evaluación

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Sesiones de clase planificadas/ejecutadas | `academic.sesion_clase`, `POST /academic/sessions` | `POST /academic/sessions`, `POST /academic/sessions/{id}/transitions` | `sessions.controller.ts`, `group-sessions.controller.ts` | Implementado/Verificado |
| Asistencia por sesión y matrícula | `academic.asistencia`, `PUT /academic/sessions/{sessionId}/attendance` | `PUT /academic/sessions/{sessionId}/attendance`, `GET /academic/sessions/{sessionId}/attendance` | `attendance.controller.ts`, `test/integration` | Implementado/Verificado |
| Evaluación cualitativa por indicador | `academic.evaluacion_cualitativa`, `academic.indicador_evaluacion` | `GET /academic/evaluations`, `POST /academic/evaluations`, `PATCH /academic/evaluations/{id}` | `evaluations.controller.ts`, `analytics-c6-flow.spec.ts` | Implementado/Verificado |

## CAR-04: Matrículas y cupos

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Matrícula con estados (preinscrita, confirmada, activa, finalizada, cancelada, retirada) | `academic.matricula.estado` | `POST /academic/enrollments`, `POST /academic/enrollments/{id}/transitions` | `enrollment.service.ts`, `test/integration` | Implementado/Verificado |
| Control de cupo por grupo | `grupo.cupo_maximo`, `matricula.estado = 'activa'` | Validación en `enrollment.service.ts` | `test/integration` | Implementado/Verificado |

## CAR-05: Indicadores y evaluación cualitativa

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Indicadores por programa con escala | `academic.indicador_evaluacion` | `POST /academic/indicadores` (via exports) | `indicador_evaluacion` | Implementado/Verificado |
| Evaluación por matrícula, indicador, período | `academic.evaluacion_cualitativa` | `GET /academic/evaluations`, `POST /academic/evaluations` | `evaluations.controller.ts`, `analytics-c6-flow.spec.ts` | Implementado/Verificado |
| Dashboards interactivos (matrícula, asistencia, evaluación, geografía, deserción) | `analytics` módulo, KPIs Redis, cache invalidator | `GET /analytics/kpis`, `GET /reports/catalog` | `redis-kpi.cache.spec.ts`, `analytics-c6-flow.spec.ts`, `e2e/operations.spec.ts` | Implementado/Verificado |

## CAR-06: Geografía y deserción

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Distribución geográfica (municipio, barrio) | `academic.estudiante.municipio`, `barrio` | `GET /academic/students`, filtros | `students.controller.ts` | Implementado/Verificado |
| Indicadores de deserción y retención | `academic.evaluacion_cualitativa`, `analytics` | `GET /analytics/kpis` | `analytics-c6-flow.spec.ts` | Implementado/Verificado |

## CAR-07: Autenticación segura, MFA, control de acceso

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Login con email, Argon2id, MFA obligatorio por perfil | `auth.controller.ts`, `POST /auth/login`, `POST /auth/mfa/verify`, `POST /auth/mfa/enroll/confirm` | `POST /auth/login`, `POST /auth/mfa/verify`, `POST /auth/mfa/enroll`, `POST /auth/mfa/recovery-codes` | `AC-SEC-01…AC-SEC-15`, `identity-flow.spec.ts`, `auth-mfa.spec.ts` | Implementado/Verificado |
| Denegación por defecto, guard global, PERMISSION_CATALOG | `authorization.guard.ts`, `PERMISSION_CATALOG`, `PROFILE_SEEDS` | 285 permisos, 16 perfiles | `authorization-matrix.spec.ts` (118 ops), `test/integration/identity-flow.spec.ts` | Implementado/Verificado |
| Refresh rotativo 7 d, revocación, CSRF, bloqueo 5 fallos/15 min | `refresh-token`, `logout`, `csrf`, `rate-limits.ts` | `POST /auth/refresh`, `POST /auth/logout` | `auth-refresh.spec.ts`, `auth-csrf.spec.ts` | Implementado/Verificado |

## CAR-08: Auditoría inmutable

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Auditoría de solo inserción, transaccional, minimizada | `public.evento_auditoria`, `audit-redactor.ts`, `shared/audit/audit.port.ts` | 101 eventos, `GET /audit/events` | `audit-redactor.spec.ts`, `T-AUD-01…T-AUD-05`, `authorization-matrix.spec.ts` | Implementado/Verificado |
| Redacción de PII, payloads ≤ 8 KB, email como HMAC | `audit-redactor.ts`, `SECRET_KEYS` | `auditoria.consultada`, `auditoria.correccion` | `audit-redactor.spec.ts`, `convocatoria.service.spec.ts` | Implementado/Verificado |
| Meta-auditoría de consultas (`auditoria.consultada`) | `audit.controller.ts` | `GET /audit/events` | `audit-query.spec.ts`, `identity-flow.spec.ts` | Implementado/Verificado |

## CAR-09: Privacidad y protección de datos

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Cifrado AES-256-GCM (documento, dirección, teléfono) | `public.usuario`, `academic.estudiante`, `emisora.realizador` | `POST /academic/students`, `POST /emisora/realizadores` | `cipher.spec.ts`, `identity-ownership-policy.spec.ts` | Implementado/Verificado |
| Índice ciego HMAC-SHA256 para búsqueda exacta | `numero_documento_hash` | `GET /academic/students?numero_documento_hash` | `cipher.spec.ts` | Implementado/Verificado |
| Consentimiento versión/fecha/medio (Ley 1581) | `consentimiento_datos` jsonb | `POST /academic/students`, `POST /emisora/realizadores` | `seedIdentity`, `seedEmisora` | Implementado/Verificado |

## CAR-10: Controles de acceso y roles

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Perfiles base (administrador, educador, estudiante) + 13 Emisora | `public.perfil`, `PROFILE_SEEDS` | 16 perfiles, 285 permisos | `perfiles.spec.ts`, `identity-flow.spec.ts` | Implementado/Verificado |
| Identidades temporales (`valid_until`) | `public.usuario_perfil.valid_until` | `POST /identity/users/{id}/profiles` | `identity.controller.ts`, `test/integration` | Implementado/Verificado |
| `X-Perfil-Activo` desambigua, no concede permisos | `authorization.guard.ts`, `actor_perfil` | `GET /me`, `POST /auth/mfa/verify` | `me.controller.ts`, `authorization-matrix.spec.ts` | Implementado/Verificado |

## CAR-11: Retención y restauración

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Retención auditoría ≥ 5 años (PA-011) | `modelo-auditoria-v1.md` §8, `runbook/respaldo-restauracion.md` | Política de retención, simulacro de restauración | `docs/runbook/respaldo-restauracion.md`, `incidente-seguridad.md` | Implementado/Verificado |
| Respaldo y restauración verificado (PostgreSQL dump, point-in-time) | `docs/runbook/respaldo-restauracion.md` | Procedimiento documentado | `respaldo-restauracion.md`, `migraciones.md` | Implementado/Verificado |

## CAR-12: Trazabilidad de auditoría

| Criterio | Implementación | Operaciones | Prueba | Estado |
|---|---|---|---|---|
| Evento por operación con actor, fecha, recurso, acción | `public.evento_auditoria`, `audit.port.ts` | 101 eventos, 118 operaciones | `audit-query.spec.ts`, `identity-flow.spec.ts`, `db-roles.spec.ts` | Implementado/Verificado |
| Descarga de archivo y consulta PII generan evento antes de responder | `files.controller.ts`, `archivos-emisora` | `GET /files/{id}/download`, `GET /emisora/archivos-emisora` | `archivos.test.tsx`, `e2e/emisora.spec.ts` | Implementado/Verificado |
| Correlación `requestId` ↔ logs ↔ trazas ↔ actor | `requestId` UUIDv7, `traceId`/`spanId` OTEL | `GET /audit/events`, logs Pino | `correlation.spec.ts`, `audit-query.spec.ts` | Implementado/Verificado |

## Módulo Emisora (RF-01…RF-12, E0–E5)

| RF | Implementación | Operaciones contrato | Prueba | Estado |
|---|---|---|---|---|
| RF-01 Programación diaria, franjas, verificación contra rejilla | `programacion_diaria`, `programacion_item`, `emisora-rules.ts` (`haySolape`, `verificarContraRejilla`) | `POST/GET /emisora/programacion-diaria`, `POST /emisora/programacion-diaria/{id}/transitions`, `GET /emisora/rejilla-anual`, `PATCH /emisora/rejilla-anual/{id}/transitions` | `domain/emisora-rules.spec.ts`, `e2e/emisora.spec.ts` (E2) | Implementado/Verificado |
| RF-02 Sesión de grabación, asistencia, audio | `sesion_grabacion`, `asistencia_cabina`, `audio`, `file-policy-emisora.ts` | `POST /emisora/grabaciones`, `POST /emisora/grabaciones/{id}/transitions`, `PUT /emisora/grabaciones/{id}/asistencia-cabina`, `POST /emisora/audios` | `apps/api/src/modules/emisora/domain/emisora-rules.spec.ts`, `apps/web/src/extensions/emisora/emisora.test.tsx` (E2) | Implementado/Verificado |
| RF-03 Convocatoria, proyecto, realizador, comité, rejilla, informe, incentivo, resolución | `convocatoria`, `proyecto_programa`, `realizador`, `comite`, `rejilla_anual`, `informe_realizador`, `incentivo`, `resolucion_incentivo` | `POST/GET /emisora/convocatorias`, `POST /emisora/proyectos`, `PATCH /emisora/realizadores/{id}`, `POST /emisora/comites`, `PATCH /emisora/rejilla-anual/{id}/transitions`, `POST /emisora/informes`, `PATCH /emisora/incentivos/{id}`, `POST /emisora/resoluciones`, `GET /emisora/resoluciones/{id}/pdf` | `e2e/emisora.spec.ts` (E2/E3), `convocatoria.service.spec.ts`, `operacion.service.spec.ts` | Implementado/Verificado |
| RF-04 Patrocinios, orden de emisión, promos, publicaciones | `patrocinio`, `orden_emision`, `promo`, `publicacion` | `POST /emisora/patrocinios`, `PATCH /emisora/patrocinios/{id}/transitions`, `POST /emisora/ordenes-emision`, `PATCH /emisora/ordenes-emision/{id}/transitions`, `POST /emisora/promos`, `PATCH /emisora/promos/{id}/transitions`, `POST /emisora/publicaciones`, `PATCH /emisora/publicaciones/{id}/transitions` | `operacion.service.spec.ts`, `e2e/emisora.spec.ts` (E3) | Implementado/Verificado |
| RF-05 Transmisiones, salidas, mifi, viáticos | `transmision`, `salida_equipo`, `reporte_desplazamiento`, `prestamo_mifi`, `viatico` | `POST /emisora/transmisiones`, `PATCH /emisora/transmisiones/{id}/transitions`, `POST /emisora/salidas-equipo`, `POST /emisora/reportes-desplazamiento`, `POST /emisora/prestamos-mifi`, `PATCH /emisora/prestamos-mifi/{id}/transitions`, `POST /emisora/viaticos` | `operacion.service.spec.ts`, `test/integration/emisora-transitions.spec.ts`, `e2e/emisora.spec.ts` (E3) | Implementado/Verificado |
| RF-06 Turnos, lecturas, bitácora de sede | `turno_operador`, `lectura_transmisor`, `bitacora_sede` | `POST /emisora/turnos`, `PATCH /emisora/turnos/{id}/transitions`, `POST/GET /emisora/lecturas`, `POST /emisora/bitacoras` | `gestion.service.spec.ts`, `test/integration/emisora-e4.spec.ts`, `e2e/emisora.spec.ts` (E4) | Implementado/Verificado |
| RF-07 Obras, reporte, pagos de derechos | `obra`, `reporte_obra`, `pago_derechos`, `parametro_reporte` | `POST/GET /emisora/obras`, `POST /emisora/reportes-obras`, `POST /emisora/pagos-derechos` | `gestion.service.spec.ts`, `e2e/emisora.spec.ts` (E4) | Implementado/Verificado |
| RF-08 Tecnología, inversión, proyección, versión, asignación | `hoja_vida_equipo`, `actualizacion_tecnologica`, `proyeccion_anual`, `inversion_seguimiento`, `version_software`, `asignacion_equipo` | `POST /emisora/equipos`, `PATCH /emisora/equipos/{id}/estado`, `POST /emisora/actualizaciones-tecnologicas`, `PATCH /emisora/actualizaciones-tecnologicas/{id}/transitions`, `POST /emisora/proyecciones`, `PATCH /emisora/proyecciones/{id}/transitions`, `POST /emisora/inversiones`, `PATCH /emisora/inversiones/{id}/transitions`, `POST /emisora/versiones-software`, `POST /emisora/asignaciones-equipo` | `gestion.service.spec.ts`, `test/integration/emisora-e4.spec.ts`, `e2e/emisora.spec.ts` (E4) | Implementado/Verificado |
| RF-09 Actividad cultural, permiso de gobierno | `actividad_cultural`, `permiso_gobierno` | `POST/GET /emisora/actividades`, `POST /emisora/permisos-salida` | `gestion.service.spec.ts`, `e2e/emisora.spec.ts` (E4) | Implementado/Verificado |
| RF-10 Archivo emisora, planilla | `archivo_emisora`, `planilla_emision` | `POST /emisora/archivos-emisora`, `POST /emisora/planillas-emision` | `gestion.service.spec.ts`, `e2e/emisora.spec.ts` (E4) | Implementado/Verificado |
| RF-11 Trámites externos, soportes | `tramite_externo`, `soporte_tramite` | `POST/GET /emisora/tramites`, `POST /emisora/tramites/{id}/soportes`, `PATCH /emisora/tramites/{id}/transitions` | `gestion.service.spec.ts`, `e2e/emisora.spec.ts` (E4) | Implementado/Verificado |
| RNF-01…RNF-06 | Guard, catálogo, puertos, auditoría, adjuntos, redacción, disponibilidad, 200 VUs p95 9,82 ms | 38 eventos emisora, 101 totales; `k6/emisora-programacion.js` | `pnpm contracts:validate` (101 eventos), `pnpm load:emisora` (RNF-06 verificado) | Implementado/Verificado |

> **Nota:** Las filas † dependen de ratificación formal de R-018, R-020, R-029, R-030, R-031, R-032, R-033 y R-034 (compuerta C0). Si una resolución cae, la matriz se recalcula antes de firmar.