# Migraciones — esquema `emisora`

## 1. Propósito

Migraciones para el esquema `emisora` (E0–E5). Cada migración es reversible, pertenece a un único esquema y se ejecuta exclusivamente con el rol `ccltpg_migrator` (usando `DATABASE_MIGRATOR_URL`).

## 2. Migraciones existentes

| Archivo | Contenido | Comentario |
|---|---|---|
| `0001_create_emisora_core.ts` | Tipos enum y tablas de convocatoria, realizador, proyecto, comité y rejilla | Base de la emisora |
| `0002_create_emisora_operation.ts` | Programación, grabación, audio, patrocinios, promos, transmisiones | Operaciones de RF-01…RF-06 |
| `0003_create_emisora_reporting.ts` | Transmisores, derechos, tecnología, archivo, trámites | RF-07…RF-12, RNF-01…RNF-06 |
| `0004_emisora_indexes.ts` | Índices, restricciones de exclusión, btree_gist | Índices y integridad de la emisora |

## 3. Migración aditiva

- **Archivo:** `0009_emisora_notification_templates.ts` (en `public/`)
- **Contenido:** inserta filas nuevas en `public.plantilla_notificacion` y las borra en `down` por `codigo`.
- **Ventaja:** mantiene el código de notificaciones sin cambios y permite añadir plantillas de forma aditiva.

## 4. Reglas de uso

- **Esquema único:** la migración se aplica a `emisora` solo.
- **Reversión:** `down` elimina tipos, tablas, índices y filas creadas por esa migración.
- **Validación:** `up → down → up` sobre base vacía; `migrate:status emisora` muestra el estado.
- **Pruebas:** `apps/api/test/integration/emisora-migrator.spec.ts` verifica `up → down → up` en esquema `emisora`.
- **Prerrequisitos:** `DATABASE_MIGRATOR_URL` debe estar definido y apunta al rol `ccltpg_migrator`.

## 5. Comandos

```bash
pnpm --filter @ccltpg/api migrate:up emisora      # aplica migraciones de emisora
pnpm --filter @ccltpg/api migrate:down emisora    # revierte migraciones de emisora
pnpm --filter @ccltpg/api migrate:status emisora  # verifica estado
```

## 6. Notas

- Los esquemas `public` y `academic` no se ven afectados por migraciones de `emisora`.
- Los roles `ccltpg_app` y `ccltpg_readonly` no pueden ejecutar DDL; solo `ccltpg_migrator` lo puede hacer.
- Las migraciones de `emisora` no deben tocar tablas de `public` ni `academic`.