# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.

## Frontend — Emisora R.A.C. extension

### 2.1 Routing

Subrouter mounted under `/emisora/*` inside the authenticated shell:

```tsx
export default function EmisoraRoutes() {
  return (
    <Routes>
      <Route index element={<EmisoraHome />} />
      <Route path="operacion" element={<EmisoraOperacion />} />
      <Route path="operacion-e3" element={<EmisoraOperacionE3 />} />
      <Route path="operacion-e4" element={<EmisoraOperacionE4 />} />
      <Route path="*" element={<EmisoraHome />} />
    </Routes>
  );
}
```

### 2.2 Pages (one per functional grouping)

- `EmisoraHome`, `EmisoraOperacion`, `EmisoraOperacionE3`, `EmisoraOperacionE4`
- `pages/EmisoraHome.tsx`, `EmisoraOperacion.tsx`, etc.
- Adaptadores delgados sobre `@ccltpg/client`.

### 2.3 Navigation (SideDrawer)

Section "Emisora R.A.C." filtered by permission (`hasPermission('emisora:...:read')`), no visible without emisora role.

### 2.4 Authentication flow

- `AuthProvider` + `useAuth` → `RequireAuth` wrapper redirects to `/login` or `/mfa-verify` when unauthenticated.
- Restore session shows spinner until user logs in.

## 3. Client API

`src/api/client.ts` with generated types, error handling, idempotency key header on mutating calls, and downloads authenticated.

## 5. Components & layout

- Layout: `MainLayout` (header, sidebar, main content). `AuthRedirect` wraps layout for private routes.
- Common: `components/common/` (PageHeader, SectionCard, DataTable, SearchToolbar, StatusChip, LoadingState, EmptyState, ErrorState, ConfirmDialog).
- Emisora: only components specific to emisora; reuses common/.

## 5.1 Emisora extension

- `extensions/emisora/routes.tsx`: subrouter under `/emisora/*`.
- `pages/`: one page per grouping (programación, grabación, rejilla, realizadores, patrocinios, promos, transmisiones, transmisores, derechos, tecnología, archivo y trámites).
- `api/`: adaptadores light over @ccltpg/client.
- `emisora.test.tsx`: route, permissions, accessibility tests.

## 6. Testing

- Web: 15 archivos de pruebas, ~150+ casos (unitarias, integración, accesibilidad).
- E2E: 8 specs (Playwright) covering critical flows.

## 7. Limitations

- Bundle >500 kB, resolves C5.
- No Docker in dev machine; `pnpm dev` raises API + SPA locally.
- Client API lacks auth guard; relies on `@Public()` and contract allowlist for C2.
- Accessibility tests don't cover all Emisora flows.
