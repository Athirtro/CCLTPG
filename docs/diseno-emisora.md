# Plan de integración — Módulo Emisora R.A.C. en CCLTPG

- **Versión:** 0.2 (revisada e integrada tras revisión arquitectónica independiente)
- **Fecha:** 2026-11-27
- **Fuente funcional:** Manual de Procedimientos Secretaría de Cultura, Emisora Cultural (Pereira), abril 2023 — RF-01…RF-12, RNF-01…RNF-06, actores e integraciones del levantamiento.
- **Estado del sistema receptor:** CCLTPG en funcionamiento, `main` alineado con `origin/main` (`116d414`), contratos code-first vigentes (`packages/contracts/openapi.json`, `events.json`, `public-routes.json`). Sin despliegue a producción aún.
- **Regla de oro:** **todo cambio es aditivo**. Ninguna tabla, endpoint, permiso, componente, prueba ni documento congelado del módulo general se modifica en su semántica; solo se añaden artefactos nuevos y se extienden listas cerradas de forma controlada.
- **Aclaración de "aditivo" tras la revisión:** añadir una entrada a una lista cerrada o una fila a una tabla de catálogo **sí es aditivo** y, cuando una prueba existente verifica un recuento/set exacto, esa expectativa debe ampliarse en el mismo PR. Se identifican **siete** expectativas exactas que hay que ampliar deliberadamente (EL-1…EL-7, §3); cualquier otra modificación de un archivo existente debe limitarse a una línea nueva y quedar registrada en §3.
- **Destino acordado para el registro (decisión del usuario 2026-11-27):** copiar este plan a `docs/diseno-emisora.md` dentro del repo y hacer **un commit con solo el plan** (sin código ni documentos de gobernanza E0), seguido de `push` a `origin/main`. El archivo actual en `~/.opencode/plan/` es el borrador de trabajo; `.opencode/` está ignorado por `.gitignore:26`.

## 1. Principios de integración

| # | Principio | Consecuencia concreta |
|---|---|---|
| P1 | Contexto delimitado propio | `Emisora R.A.C.` es un contexto nuevo con esquema `emisora`, paralelo a `academic`. Dueño único de sus datos. |
| P2 | Aditividad estricta | Las extensiones a listas/catalogos se hacen **añadiendo** entradas; nunca cambiando las existentes. Las únicas excepciones son actualizaciones de listas de prueba que verifican conjuntos exactos (ver §3). |
| P3 | Comunicación solo por puertos públicos | Emisora → núcleo compartido (Archivos, Exportaciones, Notificaciones, Auditoría, Identidad) e → interfaces públicas de Académico. **Prohibido** importar código interno de otro contexto o SQL contra esquema ajeno. |
| P4 | Contratos congelados intactos | No se editan `docs/diseno-arquitectonico.md`, `docs/contratos/modelo-auditoria-v1.md` ni contratos C0–C9. Los cambios van en ADR/enmiendas nuevas bajo `docs/contratos/cambios/`. |
| P5 | Misma gramática, mismo RBAC | Permisos `contexto:recurso:acción`, vocabulario fijo, denegación por defecto, guard global, matriz ejecutable. No se crea un sistema de permisos paralelo. |
| P6 | Misma estética y gramática de UI | Se consumen tema MUI, componentes `common/`, layout `MainLayout` y cliente generado desde OpenAPI. La emisora no define paleta, tipografía ni contratos de API propios. |
| P7 | Sin lógica financiera | Los viáticos, incentivos, pagos de derechos e inversiones se registran como **trazabilidad y estado de trámite**; nunca ejecutan pagos, asientos ni compromisos (coherente con SUP-002 y principio 8 del diseño). |
| P8 | Trazabilidad documental | Todo acta, formato, oficio, resolución, conclusión y registro fotográfico se adjunta o referencia mediante `archivo_id` lógico del contexto Archivos. |
| P8 | Regresión primero | Cada fase termina con la suite completa en verde; ninguna prueba se desactiva, relaja o simula. |