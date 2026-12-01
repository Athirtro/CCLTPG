# infra/deploy

**Propósito:** definiciones de despliegue, runbooks, reversión, respaldo/restauración y recuperación ante desastres.

- **Estado:** placeholder. No hay despliegue a producción ni tag de release. Se completará en iteraciones de endurecimiento/operación (E5) según el plan.
- **RPO/RTO y disponibilidad:** dependen de la infraestructura disponible y los servicios de alojamiento contratados por el Centro Cultural Lucy Tejada.
- **Sin despliegue productivo:** no existe entorno ni pipeline de despliegue automático. Para entornos reales se deberá implementar CI/CD con scripts de despliegue, reversión y monitorización.

## Sin tag ni etiqueta

- El repositorio `main` no tiene tags de release.
- El historial de cambios (`git log`) documenta la evolución, pero no hay artefactos publicados ni listas de versiones.

## Referencias

- `docs/runbook/` (runbooks de operación).
- `docs/avisos/` (si existe).
- Hardware y políticas de la institución.