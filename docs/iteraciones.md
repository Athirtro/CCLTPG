# Resumen de iteraciones — CCLTPG

- **Fecha:** 22 de noviembre de 2026
- **Responsable:** Rol B (seguridad, identidad y operación) — y en adelante el equipo en conjunto.
- **Alcance:** visión general de las iteraciones del desarrollo, según `docs/diseno-arquitectonico.md` (§18) y `docs/requirements/seguridad.md`.

## 1. Cómo se organiza el trabajo por iteraciones

Cada iteración es una **compuerta de revisión humana obligatoria**. El equipo se detiene, produce un paquete de revisión en `docs/reviews/<compuerta>/rol-b.md` y espera aprobación explícita antes de continuar.

Regla de bloqueo: si un criterio de la compuerta no tiene evidencia, la compuerta **no se aprueba**, aunque el código funcione.

## 2. Resumen de iteraciones

| # | Iteración | Release | Foco / riesgo principal | Compuerta | Estado actual |
| --- | --- | --- | --- | --- | --- |
| 0 | Cierre de especificación | — | Suposiciones sobre reglas y modelo de datos | C0 | Cerrada con 5 condiciones P0 abiertas pendientes de resolver |
| 1 | **Esqueleto caminante** | 1.0 | Errores de herramientas y estructura | C1 | **Completada con límites de evidencia** (ver `docs/reviews/c1/rol-b.md`) |
| 2 | **Identidad, RBAC y auditoría** | 1.0 | Fallos de seguridad | C2 | **Ejecutada con límites de evidencia** (ver `docs/reviews/c2/rol-b.md`) |
| 3 | Archivos, notificaciones y exportaciones | 1.0 | Contratos compartidos inestables | C3 | **Ejecutada con límites de evidencia** (ver `docs/reviews/c3/rol-b.md`) |
| 4 | Académico A: programas, grupos, estudiantes, matrícula | 1.0 | Patrón de módulo equivocado | C4 | **Ejecutada con deuda registrada** (publicada en `a5444c8`; ver `docs/reviews/c4/rol-b.md`) |
| 5 | Académico B: asistencia, evaluación + endurecimiento | 1.0 | Rendimiento, respaldos, regresiones | C5 | **Ejecutada con deuda registrada** (publicada en `iteracion 5 b`; ver `docs/reviews/c5/rol-b.md`) |
| 6 | Reportes, dashboards y notificaciones | 2.0 | KPIs y reportes incorrectos | C6 | **Ejecutada con deuda registrada** (publicada en `0ecbe32` (`iteracion 6 b`); ver `docs/reviews/c6/rol-b.md`) |
| 7 | Accesibilidad y responsividad | 3.0 | Brechas de accesibilidad | C7 | **Rol B ejecutado y commits en `origin/main`; compuerta abierta, sin firmar** (ver `docs/reviews/c7/rol-b.md` y `docs/reviews/c7/rol-c.md`) |
| 8 | Endurecimiento y aceptación final | 3.0 | Brechas no funcionales y de cumplimiento | C8 | **Rol B ejecutado y publicado en `3df23ce`; compuerta abierta, sin firmar** (ver `docs/reviews/c8/rol-b.md`) |
| 9 | Cierre de deuda acumulada y aceptación (extendida) | 3.0 | Deuda C0…C8 y evidencia de aceptación | C9 | **Ejecución documental parcial de Rol B; compuerta abierta, sin firmar** (ver `docs/reviews/c9/rol-b.md`). Iteración no prevista en el diseño §18; D110…D119 sin ratificar |

## 3. Contenido de cada iteración

### Iteración 0 — Cierre de especificación (sin código)

- Catálogo de requisitos con criterios de aceptación verificables (CAR-01…CAR-12).
- Registro de decisiones tecnológicas (ADR-0001…ADR-0004).
- Reglas de repositorio, convenciones y estructura.
- Modelo de permisos unificado, modelo de datos v1, máquinas de estado, reglas de negocio, catálogo de notificaciones/reportes/KPIs, mecanismo de auditoría y solo inserción, traducción de requisitos no funcionales.
- **Compuerta C0:** todo requisito tiene criterio de aceptación o una pregunta abierta con responsable y valor por defecto.

### Iteración 1 — Esqueleto caminante (completada)

- Monorepo, entorno, pipeline CI completo, migraciones por esquema, esqueletos de API y SPA, pruebas de arquitectura.
- Criterio de salida C1: clonar, ejecutar, CI en verde; arquitectura falla con violación deliberada.
- **Cierre parcialmente limitado por:** Docker ausente y CI de GitHub aún no ejecutado en el servicio.

### Iteración 2 — Identidad, RBAC y auditoría (ejecutada)

- Migraciones del núcleo, autenticación con MFA y refresh rotativo, motor de permisos con denegación por defecto, auditoría inmutable, ciclo de vida de identidades temporales, datos semilla e interfaz mínima de administración.
- Compuerta C2: intentos de escalada de privilegios; rutas sin decorador rechazadas por prueba; auditoría inalterable.
- **Decisiones aplicadas:** D41…D48 (Argon2id, JWT, refresh, cookies, CSRF, bloqueo, política de contraseña, MFA, throttling, cifrado y errores), con ratificación formal pendiente.
- **Evidencia:** 129 pruebas unitarias de API, 24 de integración contra PostgreSQL 16 real, 11 de contrato, 3 de arquitectura y 6 del escáner de secretos; `arch:check` sin violaciones.
- **Límites:** Docker/MinIO no ejecutables en esta máquina, CI de GitHub pendiente, acta C0/C1 pendiente y ratificaciones de R-030, dependencias, catálogo y semántica de AC-SEC-01/22 por firmar.

### Iteración 3 — Archivos, notificaciones y exportaciones (ejecutada)

- Carga con lista blanca, límite de 10 MB, verificación por bytes mágicos, nombre saneado, deduplicación por hash, escaneo y cuarentena; descarga siempre por la API, con permiso global o propio y auditoría antes de responder.
- Outbox transaccional, trabajador con `FOR UPDATE SKIP LOCKED`, plantillas versionadas, preferencias, canales `app`/`email` detrás de puertos, bandeja propia y críticas no silenciables.
- Exportaciones con plantillas en código, entrada JSON saneada, salidas PDF/XLSX/CSV, límites de filas y tamaño, registro como archivo y auditoría `reporte.generado`.
- Idempotencia obligatoria en `POST /files` y `POST /exports` con `Idempotency-Key`, conflicto 409 y TTL de 24 h.
- **Decisiones aplicadas:** D49…D58 (almacenamiento por puerto, carga endurecida, antimalware stub, descarga por API, outbox, correo stub, plantillas, idempotencia y contrato), con ratificación formal pendiente.
- **Evidencia:** 245 pruebas unitarias de API, 31 de integración contra PostgreSQL 16 real, 11 de contrato, 3 de arquitectura y 6 del escáner de secretos; contrato con 24 operaciones, 4 rutas públicas y 61 eventos; `arch:check` sin violaciones.
- **Límites:** MinIO no ejecutable (se usa adaptador local), antimalware y correo son stubs, CI de GitHub pendiente, apertura manual de PDF/XLSX pendiente, acta C0/C1 pendiente y ratificaciones de R-009/R-020/R-032/R-033 y dependencias por firmar.

### Iteraciones 4 a 8

- Se suceden por dominios: académico A, académico B + Release 1.0, reportes/dashboards, accesibilidad, endurecimiento/aceptación final.
- **Iteración 4:** académico A (programas, grupos, estudiantes y matrícula) sobre el patrón de módulo ya validado en C3.
- **Iteración 5:** académico B (sesiones, asistencia y evaluación) y Release 1.0; académico B verificado y publicado, con endurecimiento/carga pendientes de entorno.
- **Iteración 6:** reportes, KPIs y notificaciones académicas (Release 2.0), con verificación manual contra datos crudos (`docs/reviews/c6/verificacion-reportes-kpis.md`); cliente Rol C pendiente.

### Iteraciones 7 a 8

- **Iteración 7:** Accesibilidad (Release 3.0). WCAG 2.1 AA. Pruebas `axe`, foco, teclado y puntos de quiebre 360/768/1024/1440. Se añaden recorridos E2E para los flujos críticos.
- **Iteración 8:** Endurecimiento final, aceptación, trazabilidad RF→código→prueba, cierre de preguntas abiertas. Paquete de revisión emisora, regresión completa en verde y aceptación.

## 4. Partes importantes por iteración

| Iteración | Partes importantes | Notas de deriva |
| --- | --- | --- |
| 0 | Requisitos, ADRs, catálogos, modelo de datos/permisos/auditoría. | Condiciones P0 de C0 pendientes. |
| 1 | Infraestructura, CI, migraciones, contratos de salud, observabilidad, seguridad base. | Docker y CI en ejecución pendiente. |
| 2 | Autenticación, RBAC, auditoría, cifrado, tokens, MFA, throttling. | Riesgo alto; congelamiento de contratos de auth/RBAC/auditoría. |
| 3 | Archivos, notificaciones, exportaciones. | Congelar contratos de esos servicios. |
| 4 | Académico A: programas, grupos, estudiantes y matrícula. | Si el patrón falla, se corrige aquí (no se replica). |
| 5 | Académico B + Release 1.0: endurecimiento, backup/restauración, carga. | Etiqueta `release-1.0-rc`. |
| 6 | Reportes, dashboards, notificaciones (Release 2.0). | Verificación manual contra datos crudos (`docs/reviews/c6/verificacion-reportes-kpis.md`); cliente Rol C pendiente. |
| 7 | Accesibilidad. | WCAG 2.1 AA. |
| 8 | Endurecimiento final, aceptación, trazabilidad RF→código→prueba, cierre de preguntas abiertas. | Aceptación final y etiqueta `release-3.0`. |
| 9 | Cierre de la deuda de C0…C8, actas, entorno, cliente y trazabilidad completa. | Aceptación final condicionada a D110…D119. |

## 5. Puntos críticos que aparecen en cada iteración

1. Ninguna iteración se considera aprobada sin evidencia enlazada en `docs/reviews/`.
2. Ningún artefacto congelado se modifica sin solicitud de cambio aprobada.
3. Ninguna garantía nueva se implementa sin test (anti-deriva).
4. Las decisiones pendientes se registran en el plan de la iteración correspondiente.

## 5. Fuentes

- `docs/diseno-arquitectonico.md` (§18, §19).
- `docs/requirements/seguridad.md`.
- `docs/tasks/rol-b/rol-b-it1-plan.md`, `docs/tasks/rol-b/rol-b-it2-plan.md`, `docs/tasks/rol-b/rol-b-it3-plan.md`.
- `docs/tasks/rol-b/rol-b-it2-registro.md`, `docs/tasks/rol-b/rol-b-it3-registro.md`.
- `docs/tasks/rol-b/rol-b-it5-plan.md`, `docs/tasks/rol-b/rol-b-it5-registro.md`, `docs/tasks/rol-b/rol-b-it6-plan.md`, `docs/tasks/rol-b/rol-b-it8-plan.md`, `docs/tasks/rol-b/rol-b-it8-registro.md`, `docs/tasks/rol-b/rol-b-it9-plan.md`, `docs/tasks/rol-b/rol-b-it9-registro.md`.
- `docs/reviews/c1/rol-b.md`, `docs/reviews/c2/rol-b.md`, `docs/reviews/c3/rol-b.md`, `docs/reviews/c5/rol-b.md`, `docs/reviews/c7/rol-b.md`, `docs/reviews/c7/rol-c.md`, `docs/reviews/c8/rol-b.md`, `docs/reviews/c9/rol-b.md`, `docs/reviews/c9/trazabilidad.md`.
- `docs/open-questions.md`, `docs/assumptions.md`.

## 5. Estado consolidado de compuertas

| Compuerta | Criterio esencial | Evidencia | Estado |
| --- | --- | --- | --- |
| C0 | Requisitos con criterios; decisiones cerradas. | `docs/reviews/c0/*` | Con 5 condiciones P0 abiertas |
| C1 | Montaje limpio, CI, arquitectura, contratos de salud, observabilidad, seguridad base. | `docs/reviews/c1/rol-b.md` | **Cerrada en código; pendiente CI en GitHub y Docker** |
| C2 | Seguridad de autenticación/RBAC/auditoría. | `docs/reviews/c2/rol-b.md` | **Ejecutada en código; pendiente firma, Docker/MinIO, CI en GitHub y acta C0/C1** |
| C3 | Contratos de archivos/notificaciones/exportaciones. | `docs/reviews/c3/rol-b.md` | **Ejecutada en código; pendiente firma, MinIO, CI en GitHub, apertura manual de PDF/XLSX y acta C0/C1** |
| C4 | Patrón académico y caso de uso. | `docs/reviews/c4/rol-b.md` | **Ejecutada con deuda registrada** (publicada en `a5444c8`); firma pendiente |
| C5 | Académico B, endurecimiento, carga y backup. | `docs/reviews/c5/rol-b.md` | **Ejecutada con deuda registrada** (publicada en `iteracion 5 b`); firma, entorno y RB1-43 pendientes |
| C6 | Reportes/KPIs y notificaciones. | `docs/reviews/c6/rol-b.md` | **Ejecutada con deuda registrada** (publicada en `0ecbe32` (`iteracion 6 b`)); firma, Rol C y entorno pendientes |
| C7 | Accesibilidad. | `docs/reviews/c7/rol-b.md`, `docs/reviews/c7/rol-c.md` | **Rol B ejecutado; compuerta abierta, sin firmar. Rol C documenta CI en verde; lector, navegadores y demo pendientes** |
| C8 | Aceptación final. | `docs/reviews/c8/rol-b.md` | **Rol B ejecutado y publicado en `3df23ce`; compuerta abierta, sin firmar. Calidad de Rol C corregida en C9** |
| C9 | Cierre de deuda y aceptación (extendida). | `docs/reviews/c9/rol-b.md`, `docs/reviews/c9/trazabilidad.md` | **Ejecución documental parcial de Rol B; matriz, paquete, registro y runbook producidos; sin commit, firma ni etiqueta** |

## 6. Puntos críticos que aparecen en cada iteración

1. Ninguna iteración se considera aprobada sin evidencia enlazada en `docs/reviews/`.
2. Ningún artefacto congelado se modifica sin solicitud de cambio aprobada.
3. Ninguna garantía nueva se implementa sin test (anti-deriva).
4. Las decisiones pendientes se registran en el plan de la iteración correspondiente.

## 7. Fuentes

- `docs/diseno-arquitectonico.md` (§18, §19).
- `docs/requirements/seguridad.md`.
- `docs/tasks/rol-b/rol-b-it1-plan.md`, `docs/tasks/rol-b/rol-b-it2-plan.md`, `docs/tasks/rol-b/rol-b-it3-plan.md`.
- `docs/tasks/rol-b/rol-b-it2-registro.md`, `docs/tasks/rol-b/rol-b-it3-registro.md`.
- `docs/tasks/rol-b/rol-b-it5-plan.md`, `docs/tasks/rol-b/rol-b-it5-registro.md`, `docs/tasks/rol-b/rol-b-it6-plan.md`, `docs/tasks/rol-b/rol-b-it8-plan.md`, `docs/tasks/rol-b/rol-b-it8-registro.md`, `docs/tasks/rol-b/rol-b-it9-plan.md`, `docs/tasks/rol-b/rol-b-it9-registro.md`.
- `docs/reviews/c1/rol-b.md`, `docs/reviews/c2/rol-b.md`, `docs/reviews/c3/rol-b.md`, `docs/reviews/c5/rol-b.md`, `docs/reviews/c7/rol-b.md`, `docs/reviews/c7/rol-c.md`, `docs/reviews/c8/rol-b.md`, `docs/reviews/c9/rol-b.md`, `docs/reviews/c9/trazabilidad.md`.
- `docs/open-questions.md`, `docs/assumptions.md`.

## 8. Matriz de trazabilidad RF → diseño

| RF | Tablas / agregado | Permiso representativo | Evento de auditoría | Fase |
|---|---|---|---|---|
| RF-01.1…01.3 | `programacion_diaria`, `programacion_item`, `rejilla_anual` | `emisora:programacion:manage` | `programacion.creada`, `programacion.aprobada`, `rejilla.verificada` | E2 |
| RF-02.1…02.4 | `sesion_grabacion`, `asistencia_cabina`, `audio`, `archivo_emisora` | `emisora:grabacion:manage`, `emisora:audio:create` | `grabacion.programada`, `grabacion.aprobada`, `audio.archivado` | E2 |
| RF-03.1 | `convocatoria` | `emisora:convocatoria:manage` | `convocatoria.abierta` | E2 |
| RF-03.2 | `proyecto_programa`, `realizador` | `emisora:proyecto:create` | `proyecto.recibido` | E2 |
| RF-03.3 | `comite`, `rejilla_anual`, `rejilla_anual_item` | `emisora:rejilla:update` | `comite.registrado`, `rejilla.aprobada` | E2 |
| RF-03.4 | `realizador`, `proyecto_programa` | `emisora:realizador:update` | `realizador.notificado` | E2 |
| RF-03.5 | `informe_realizador` | `emisora:informe:create/read_own` | `informe.recibido` | E2 |
| RF-03.6 | `incentivo`, `comite` | `emisora:incentivo:update` | `incentivo.asignado` | E2 |
| RF-03.7 | `resolucion_incentivo` | `emisora:resolucion:create/export` | `resolucion.generada` | E3 |
| RF-04.1…04.3 | `patrocinio`, `orden_emision`, `promo` | `emisora:patrocinio:manage` | `patrocinio.aprobado`, `orden.emitida` | E3 |
| RF-05.1…05.3 | `promo`, `publicacion` | `emisora:publicacion:manage` | `promo.producida`, `publicacion.realizada` | E3 |
| RF-06.1…06.6 | `transmision`, `salida_equipo`, `reporte_desplazamiento`, `prestamo_mifi`, `viatico` | `emisora:transmision:manage`, `emisora:viatico:read` | `transmision.autorizada`, `prestamo.autorizado`, `viatico.solicitado` | E3 |
| RF-07.1…07.3 | `turno_operador`, `lectura_transmisor`, `bitacora_sede` | `emisora:lectura:create`, `emisora:bitacora:create` | `lectura.registrada`, `turno.asignado` | E4 |
| RF-08.1…08.3 | `obra`, `reporte_obra`, `pago_derechos` | `emisora:obra:manage`, `emisora:derecho:manage` | `obra.incluida`, `reporte_obra.generado`, `pago.registrado` | E4 |
| RF-09.1…09.4 | `hoja_vida_equipo`, `actualizacion_tecnologica`, `proyeccion_anual`, `inversion_seguimiento`, `version_software`, `asignacion_equipo` | `emisora:equipo:manage`, `emisora:inversion:read` | `equipo.actualizado`, `inversion.registrada` | E4 |
| RF-10.1…10.2 | `actividad_cultural`, `permiso_gobierno` | `emisora:actividad:read`, `emisora:permiso-salida:create` | `actividad.registrada`, `permiso.emitido` | E4 |
| RF-11.1…11.2 | `archivo_emisora`, `planilla_emision` | `emisora:archivo-emisora:manage`, `emisora:planilla:create` | `audio.archivado`, `planilla.registrada` | E4 |
| RF-12.1…12.2 | `tramite_externo`, `soporte_tramite` | `emisora:tramite:manage` | `tramite.radicado` | E4 |
| RNF-01…06 | Guard, catálogo, puertos, auditoría, adjuntos, redacción, disponibilidad, 200 VUs p95 9,82 ms | Permisos `emisora:*` | Eventos del catálogo emisora (§6.1) y reglas de redacción | Todas |