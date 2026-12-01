# Documento de Diseño Arquitectónico — Plataforma CCLTPG

*Archivo: `docs/diseno-arquitectonico.md` — Versión 1.0*

---

## 1. Propósito y alcance del documento

Este documento describe la arquitectura de software propuesta para la **Plataforma de Gestión del Centro Cultural Lucy Tejada (CCLTPG)** y la planificación estructurada de su desarrollo. Está dirigido a las personas que participan en el proyecto: equipo de desarrollo, líder de proyecto, representantes del personal administrativo, educadores, estudiantes y la dirección del centro.

El documento parte exclusivamente del **Documento de Visión y Alcance v1.0**, que define el problema de negocio (ON-1 a ON-4), las características del sistema (CAR-01 a CAR-12), el alcance por releases y las limitaciones del proyecto. Cualquier afirmación aquí contenida debe poder rastrearse hasta ese documento o hasta una decisión arquitectónica registrada en el capítulo 5.

**Qué contiene:** el estilo arquitectónico, las decisiones tecnológicas, los módulos y sus reglas de dependencia, el modelo de datos, el modelo de permisos, las máquinas de estado, los contratos transversales, los requisitos no funcionales, la estrategia de pruebas, el pipeline de CI/CD, el plan de iteraciones con compuertas de revisión y los criterios de terminado.

**Qué no contiene:** el detalle de los requisitos funcionales (CAR-01…CAR-12), que se documentan en `docs/vision-alcance.md`; el detalle de los criterios de aceptación de seguridad y auditoría (CAR-07, CAR-12), que se documentan en `docs/requirements/seguridad.md`; ni el detalle de la integración del módulo Emisora R.A.C., que se documenta en `docs/diseno-emisora.md`.

**Vigencia:** este documento es la línea base v1.0 (congelada). El estado construido y verificado se documenta en `docs/estado-actual.md` y en el anexo *as-built* al final de este documento. Las decisiones posteriores (Emisora R.A.C., E0–E5) se registran en `docs/diseno-emisora.md` y `docs/adr/ADR-0005…ADR-0006`.

---

## 2. Contexto y estilo arquitectónico

### 2.1 Contexto

El sistema se despliega como una aplicación web accesible desde navegadores modernos. El backend expone una API REST bajo `/api/v1` y sirve métricas Prometheus en `/metrics` (fuera del prefijo de negocio). El frontend es una SPA que consume la API. La infraestructura de desarrollo incluye PostgreSQL 16, Redis 7 y MinIO (compatible S3).

### 2.2 Estilo

**Monolito modular** con contextos delimitados. Cada contexto es dueño de sus datos y expone interfaces públicas (puertos) para el resto. La comunicación entre contextos es síncrona por puertos en proceso; no hay mensajería entre contextos en v1.0. La base de datos se segmenta por esquemas (`public`, `academic`, `emisora`) sin claves foráneas cruzadas.

---

## 3. Módulos y reglas de dependencia

### 3.1 Contextos

| Contexto | Esquema | Responsabilidad |
| --- | --- | --- |
| `identity` | `public` | Usuarios, perfiles, permisos, autenticación, MFA, sesiones |
| `audit` | `public` | Auditoría inmutable, consulta de eventos |
| `files` | `public` | Archivos, cuarentena, descargas |
| `notifications` | `public` | Notificaciones, plantillas, preferencias |
| `exports` | `public` | Reportes PDF/XLSX/CSV |
| `analytics` | `public` (vistas) | KPIs, dashboards |
| `academic` | `academic` | Programas, grupos, estudiantes, matrícula, asistencia, evaluación |
| `emisora` | `emisora` | Emisora R.A.C. (RF-01…RF-12, E0–E5) |

### 3.2 Reglas

- Un contexto no importa código interno de otro contexto.
- Un contexto no escribe SQL contra el esquema de otro contexto.
- Las referencias cruzadas son `uuid` lógicos validados por el contexto dueño.
- `domain` no importa frameworks (NestJS, Kysely, pg, Redis).
- `application` define puertos; `infrastructure` los implementa.
- `api` depende de `application` y `domain`; nunca al revés.
- La verificación es automática: `pnpm arch:check` (dependency-cruiser) y `pnpm test:architecture`.

---

## 4. Modelo de datos

### 4.1 Esquemas

- `public`: núcleo compartido (identidad, auditoría, archivos, notificaciones, exportaciones, analítica).
- `academic`: negocio académico.
- `emisora`: contexto Emisora R.A.C.

### 4.2 Tablas (66)

| Esquema | Tablas |
| --- | --- |
| `public` (14) | `usuario`, `perfil`, `permiso`, `perfil_permiso`, `usuario_perfil`, `refresh_token`, `evento_auditoria`, `evento_outbox`, `idempotency_key`, `archivo`, `notificacion`, `plantilla_notificacion`, `preferencia_notificacion`, `codigo_recuperacion_mfa` |
| `academic` (9) | `programa_formativo`, `grupo`, `horario_grupo`, `estudiante`, `matricula`, `sesion_clase`, `asistencia`, `indicador_evaluacion`, `evaluacion_cualitativa` |
| `emisora` (43) | `convocatoria`, `realizador`, `proyecto_programa`, `comite`, `rejilla_anual`, `rejilla_anual_item`, `programacion_diaria`, `programacion_item`, `sesion_grabacion`, `audio`, `asistencia_cabina`, `informe_realizador`, `incentivo`, `resolucion_incentivo`, `patrocinio`, `orden_emision`, `promo`, `publicacion`, `transmision`, `salida_equipo`, `reporte_desplazamiento`, `prestamo_mifi`, `viatico`, `turno_operador`, `lectura_transmisor`, `bitacora_sede`, `obra`, `reporte_obra`, `pago_derechos`, `parametro_reporte`, `hoja_vida_equipo`, `actualizacion_tecnologica`, `proyeccion_anual`, `inversion_seguimiento`, `version_software`, `asignacion_equipo`, `actividad_cultural`, `permiso_gobierno`, `tramite_externo`, `soporte_tramite`, `planilla_emision`, `archivo_emisora`, `transmisor` |

### 4.3 Migraciones

- `public` 0001–0009
- `academic` 0007–0010
- `emisora` 0001–0004

Detalle en `docs/diccionario-datos.md` y `apps/api/src/database/migrations/emisora/README.md`.

---

## 5. Decisiones arquitectónicas

Ver `docs/adr/README.md` y los ADR-0001…ADR-0006.

| ADR | Título |
| --- | --- |
| ADR-0001 | Autorización con denegación por defecto, ámbito y matriz ejecutable |
| ADR-0002 | Sesión con access token corto, refresh rotativo y revocación |
| ADR-0003 | Cifrado de columnas sensibles e índice ciego |
| ADR-0004 | Auditoría de solo inserción, transaccional y minimizada |
| ADR-0005 | Contexto delimitado del módulo Emisora R.A.C. |
| ADR-0006 | Decisiones y supuestos del módulo Emisora R.A.C. |

---

## 6. Modelo de permisos

- Gramática `contexto:recurso:acción`.
- Catálogo cerrado: 37 permisos base + 31 recursos × 8 acciones = 285 permisos.
- 16 perfiles (3 base + 13 Emisora).
- Expansión determinista: `manage` implica acciones existentes; `read` implica `read_own`; `update` implica `update_own`; `*` solo en recurso.
- Guard global con denegación por defecto; `/me` devuelve permisos expandidos sin `*` ni `manage`.

Detalle en `docs/contratos/gramatica-y-catalogo-permisos-v1.md`, `matriz-autorizacion-v1.md` y `matriz-autorizacion-emisora-v1.md`.

---

## 7. Contratos transversales

- **API:** OpenAPI code-first en `packages/contracts/openapi.json` (101 paths, 118 operaciones).
- **Eventos:** `packages/contracts/events.json` (101 eventos).
- **Rutas públicas:** `packages/contracts/public-routes.json` (4 rutas).
- **Errores:** Problem Details (RFC 9457) con `code`, `instance`, `requestId`.
- **Idempotencia:** `Idempotency-Key` en creaciones con efecto secundario; 409 `IDEMPOTENCY_KEY_REUSED`.
- **Paginación:** `page`/`pageSize` ≤ 100, `sort`, filtros tipados.

---

## 8. Requisitos no funcionales

| RNF | Meta |
| --- | --- |
| Seguridad | TLS 1.2+, HSTS, CSP, Argon2id, MFA, CSRF, bloqueo, cifrado AES-256-GCM |
| Auditoría | Inmutable, transaccional, minimizada, retención ≥ 5 años |
| Disponibilidad | Objetivos dependientes de infraestructura (SUP-004) |
| Rendimiento | p95 < 4 s en consulta crítica (RNF-06, k6) |
| Accesibilidad | WCAG 2.1 AA |
| Observabilidad | Logs Pino, métricas Prometheus, trazas OTel opcionales |

---

## 9. Estrategia de pruebas

| Nivel | Herramienta |
| --- | --- |
| Unitaria | Vitest |
| Integración | Testcontainers + PostgreSQL 16 real |
| API | Supertest |
| Contrato | `contracts:validate`, `client-contract.test.mjs`, Spectral |
| Arquitectura | dependency-cruiser + `test:architecture` |
| E2E | Playwright + Chromium |
| Carga | k6 (manual, RNF-06) |
| Seguridad | Escáner de secretos (`test:security`) |

---

## 10. Pipeline de CI/CD

Cinco jobs en `.github/workflows/ci.yml`:

1. `quality` — format, typecheck, lint, test, build, arch:check, test:architecture, test:security.
2. `contracts` — generate, validate, lint, test:contracts.
3. `integration` — PostgreSQL real.
4. `e2e` — Playwright con Chromium y datos sembrados.
5. `security` — gitleaks, audit.

---

## 11. Plan de iteraciones

Ver `docs/iteraciones.md`.

| # | Iteración | Release | Compuerta |
| --- | --- | --- | --- |
| 0 | Cierre de especificación | — | C0 |
| 1 | Esqueleto caminante | 1.0 | C1 |
| 2 | Identidad, RBAC y auditoría | 1.0 | C2 |
| 3 | Archivos, notificaciones y exportaciones | 1.0 | C3 |
| 4 | Académico A | 1.0 | C4 |
| 5 | Académico B + endurecimiento | 1.0 | C5 |
| 6 | Reportes, dashboards y notificaciones | 2.0 | C6 |
| 7 | Accesibilidad y responsividad | 3.0 | C7 |
| 8 | Endurecimiento y aceptación final | 3.0 | C8 |
| 9 | Cierre de deuda acumulada (extendida) | 3.0 | C9 |

Módulo Emisora: E0–E5 (ver `docs/diseno-emisora.md`).

---

## 12. Criterios de terminado

- Todo requisito tiene criterio de aceptación o pregunta abierta con responsable.
- Toda operación declara `x-access`, `x-permission`, `x-scope`, `x-audit-event`.
- Toda migración implementa `up`/`down` y se prueba `up → down → up`.
- Ninguna prueba se desactiva, relaja o simula.
- Ningún artefacto congelado se modifica sin solicitud de cambio aprobada.

---

## Anexo *as-built* (estado construido y verificado)

- **Fecha:** 2026-12-01
- **Commit:** `587066d` (rama `main`, árbol limpio)
- **Estado:** ver `docs/estado-actual.md`.

Diferencias principales frente a la línea base v1.0:

1. Se añadió el contexto `emisora` con esquema `emisora` (43 tablas, 4 migraciones) y 13 perfiles adicionales (ADR-0005/0006, E0–E5).
2. El contrato creció a 101 paths / 118 operaciones / 101 eventos / 4 rutas públicas.
3. El catálogo de permisos pasó a 285 (37 base + 31×8 Emisora).
4. Se añadieron suites E2E (8 specs) y k6 manual (RNF-06).
5. No hay despliegue a producción ni tag de release; `infra/deploy` es placeholder.

El resto de decisiones de la v1.0 se mantienen. Las desviaciones se documentan en `docs/diseno-emisora.md`, `docs/emisora-trazabilidad.md` y `docs/iteraciones.md`.