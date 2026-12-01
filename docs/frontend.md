# Frontend — CCLTPG (React + Vite + MUI)

## 1. Stack y estructura

- **Stack:** React 19 + Vite + TypeScript + MUI (v5)
- **Construcción:** Vite, HMR, Oxlint (react + typeaware), Prettier (2 espacios, comillas simples, 100 columnas, LF)
- **Cliente API:** generado desde `packages/contracts/openapi.json`, `apps/web/src/api/client.ts`
- **Arquitectura:** SPA con rutas anidadas, layout fijo (`MainLayout`), sidebar con `SideDrawer`, tema global.

## 2. Rutas y navegación

### 2.1 Rutas públicas (sin layout ni sidebar)

- `/login` → `Login`
- `/mfa-verify` → `MfaVerify`
- `/mfa-enroll` → `MfaEnroll`
- `/password-change` → `PasswordChange`
- `/auth-redirect` → `AuthRedirect` (redirección según estado de auth)

### 2.2 Rutas privadas (con layout y sidebar)

- **Rutas públicas dentro del layout:**
  - `/` → `Home`
  - `/estudiantes` → `Estudiantes`
  - `/programas` → `Programas`
  - `/grupos` → `Grupos`
  - `/matriculas` → `Matriculas`
  - `/admin` → `Admin`
  - `/archivos` → `Archivos`
  - `/notificaciones` → `Notificaciones`
  - `/preferencias` → `Preferencias`
  - `/exportaciones` → `Exportaciones`
  - `/mi-horario` → `MiHorario`
  - `/mis-evaluaciones` → `MisEvaluaciones`
  - `/vista-educador` → `VistaEducador`
  - `/kpis` → `Kpis`
  - `/reportes` → `Reportes`
  - `/auditoria` → `Auditoria`
  - `/seguridad` → `Seguridad`
  - `/estado` → `Health`

### 2.3 Rutas de Emisora (solo en shell autenticado)

- `<Route path="/emisora/*" element={<EmisoraShell/>}>` dentro del `<RequireAuth><MainLayout/>`
- Subrutas:
  - `/emisora` → `EmisoraHome`
  - `/emisora/operacion` → `EmisoraOperacion`
  - `/emisora/operacion-e3` → `EmisoraOperacionE3`
  - `/emisora/operacion-e4` → `EmisoraOperacionE4`

### 2.3 Navegación (SideDrawer)

- Secciones:
  - General (Inicio)
  - Estudiantil (Estudiantes, Programas, Grupos, Matrículas)
  - Vista educador (Vista educador, Mi horario, Mis evaluaciones)
  - Indicadores (KPIs, Catálogo de reportes, Exportaciones, Aplicaciones)
  - Auditoría (Auditoría, Seguridad)
  - Emisora (Emisora R.A.C.)
- Filtro: `hasPermission('emisora:...:read')` oculta la sección si no se tiene permiso.

## 3. Autenticación y restauración de sesión

- **AuthContext:** provee `user`, `isRestoring`, `isAuthenticated`.
- **AuthRedirect:** componente que redirige `/login` o `/mfa-verify` si no hay sesión.
- **MFA:** flujos `MfaEnroll` → `MfaVerify` → `Login` → `MfaEnroll` (reentrada).
- **Restauración:** al cargar la SPA, `AuthContext` verifica `isRestoring` → muestra spinner → espera a que el usuario esté autenticado.

## 4. Cliente API

- **client.ts:** `src/api/client.ts` con tipos generados, manejo de errores, idempotencia, descargas autenticadas.
- **Idempotency:** cabecera `Idempotency-Key` en `POST /files`, `POST /exports`, `POST /convocatorias`, `POST /proyectos`, `POST /transmisiones`, `POST /ordenes-emision`, `POST /resoluciones`, `POST /reportes-desplazamiento`, `POST /prestamos-mifi`, `POST /tramites`, `POST /planillas-emision`, `POST /archivos-emisora`.
- **Errores:** Problem Details (`application/problem+json`) con `code`, `instance`, `requestId`.

## 5. Componentes y layout

- **Layout:** `MainLayout` (header, sidebar, main content). `AuthRedirect` envuelve el layout para rutas privadas.
- **Common:** `components/common/` (PageHeader, SectionCard, DataTable, SearchToolbar, StatusChip, LoadingState, EmptyState, ErrorState, ConfirmDialog).
- **Emisora:** solo componentes específicos en `extensions/emisora/components/`; reutiliza `common/`.

## 5.1. Extensión Emisora

- **routes.tsx:** subrouter montado bajo `/emisora/*` dentro del shell autenticado.
- **pages/:** una página por agrupación funcional (Programación, Grabación, Rejilla, Realizadores, Patrocinios, Promos, Transmisiones, Transmisores, Derechos, Tecnología, Archivo, Trámites).
- **api/:** adaptadores delgados sobre `@ccltpg/client`.
- **emisora.test.tsx:** pruebas de rutas, permisos y accesibilidad.

## 5.2. Accesibilidad y responsive

- Pruebas `axe`, foco, teclado, puntos de quiebre 360/768/1024/1440.
- Sin estilos propios de tema; solo `sx` local cuando es estrictamente necesario.
- Traducción de códigos de error con el mismo mecanismo del shell.

## 6. Pruebas

- **Web:** 15 archivos de pruebas, 150+ casos de prueba (unitarias, integración, accesibilidad).
- **E2E:** 8 specs (Playwright) con Chromium, cubren flujos críticos (programación diaria, convocatoria→rejilla, grabación→audio, patrocinio→promo→orden, transmisión→mifi→viático, reporte de obras).

## 7. Limitaciones conocidas

- Bundle web >500 kB, se resuelve en C5.
- Sin Docker en desarrollo; `pnpm dev` levanta API y SPA en localhost.
- El cliente API no tiene guard de autorización; depende de `@Public()` y la allowlist de contrato para C2.
- Los tests de accesibilidad no cubren todos los flujos de Emisora.