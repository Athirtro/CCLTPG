# Contratos — CCLTPG

- **Estado:** vigente (C0–C9, E0–E5).
- **Fuentes canónicas:** `packages/contracts/openapi.json` (generado desde controladores/DTOs de `apps/api` con `@nestjs/swagger`), `packages/contracts/events.json` (generado desde `docs/contratos/modelo-auditoria-v1.md` §3), `packages/contracts/public-routes.json` (lista blanca manual).
- **Regla:** los JSON son artefactos derivados; no se editan a mano. Regeneración con `pnpm contracts:generate`.

## Contenido

| Archivo | Origen | Estado |
| --- | --- | --- |
| `openapi.json` | Controladores/DTOs de `apps/api` | Sí, generado. 101 paths, 118 operaciones |
| `events.json` | `docs/contratos/modelo-auditoria-v1.md` §3 + enmiendas | Sí, generado. 101 eventos |
| `public-routes.json` | Lista blanca manual (`x-access=public`) | Sí, revisión obligatoria. 4 rutas |
| `spectral.yaml` | Reglas de lint | Sí, manual |

## Enmiendas

| Enmienda | Propósito | Estado |
| --- | --- | --- |
| `cambio-eventos-c6.md` | Amplía catálogo a 64 eventos (62 + 1 enmienda D85) | Vigente |
| `cambio-emisora-eventos.md` | Añade eventos del catálogo de la emisora | Vigente |
| `cambio-emisora-contexto.md` | Enmienda de gramática: contexto `emisora` | Vigente |
| `cambio-integridad-auditoria-c8.md` | Integridad de auditoría (retención, sellado) | Vigente |
| `cambio-retencion-c8.md` | Retención (PA-011) | Vigente |
| `seguimiento-auth-cliente-c7.md`, `seguimiento-csp-cliente-c7.md` | Seguimiento de cliente OpenAPI/CSP | Vigente |

## Reglas del contrato

| Extensión | Valores | Regla |
| --- | --- | --- |
| `x-access` | `public`, `partial`, `partial_or_session`, `authenticated`, `permission` | Obligatoria |
| `x-permission` | Arreglo de permisos | Obligatorio; vacío salvo `x-access=permission` |
| `x-scope` | `global`, `own`, `group`, `mixed` | Obligatoria |
| `x-audit-event` | Evento del catálogo o `-` | Obligatoria |
| `x-partial-scope` | `mfa_verify`, `mfa_enroll`, `pwd_change` | Obligatoria si acceso parcial |
| `x-error-codes` | Arreglo de códigos | Obligatorio |
| `x-audit-exempt` | Justificación | Obligatoria en operaciones mutantes con `x-audit-event: "-"` |

Validador comprueba:
1. `operationId` único.
2. `x-audit-event` existe en catálogo (R-031).
3. Toda operación pública en `public-routes.json` y viceversa (C-14).
4. `events.json` no deriva del catálogo documental (R-031).
5. Operación no pública declara esquema de seguridad.

## Comandos

```bash
pnpm contracts:generate   # regenera openapi.json y events.json
pnpm contracts:validate   # R-028, R-031 y allowlist pública
pnpm contracts:lint       # reglas Spectral
pnpm test:contracts        # validador y paridad cliente ↔ contrato
```

## Estado actual

- 101 paths, 118 operaciones documentadas; 80 declaran `requestBody`, 15 parámetros `query`.
- Núcleo Rol B: 45 rutas y 54 operaciones; extensión Emisora: 56 rutas y 64 operaciones.
- 4 operaciones públicas, todas en `public-routes.json`.
- 101 eventos en el catálogo de auditoría.
- `/metrics` no forma parte del contrato ni de la allowlist pública.

## Referencias

- `packages/contracts/openapi.json`, `events.json`, `public-routes.json`
- `docs/contratos/modelo-auditoria-v1.md`, `matriz-autorizacion-v1.md`, `matriz-autorizacion-emisora-v1.md`, `controles-seguridad-v1.md`
- `docs/emisora-trazabilidad.md`, `docs/requirements/seguridad.md`
