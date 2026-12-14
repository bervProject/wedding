# Design Document

## Overview

This design replaces `react-scripts` (Create React App) in `apps/web` with Vite and Vitest. Application code stays the same except for the env var access in `WeddingMap.tsx` and the removal of `reportWebVitals`. Tooling files, `index.html`, `tsconfig.json`, scripts, and the CI environment variable change.

Key decisions:

- **Output directory stays `build`.** Vite defaults to `dist`. Setting `build.outDir: 'build'` keeps `web.yml` artifact paths and the existing `.gitignore` entries valid (Requirements 4.3, 8.2).
- **Vitest instead of Jest.** It reuses `vite.config.ts`, handles ESM packages such as `axios` without `transformIgnorePatterns`, and keeps the Testing Library tests unchanged (Requirement 6).
- **Drop `web-vitals`.** It is only used by the CRA boilerplate `reportWebVitals()` call, which has no consumer (Requirement 7.3).
- **Env prefix `VITE_`.** Vite only exposes `VITE_*` variables through `import.meta.env`.
- **Base path `/`.** The site is served from a custom domain (CNAME), so no `base` setting is needed (Requirement 4.6).
- **No property-based tests.** This is build tooling and configuration, so verification uses build, type-check, and example tests.

## Architecture

```mermaid
flowchart LR
  A[index.html] -->|script module| B[src/index.tsx]
  B --> C[App.tsx and components]
  C --> D[WeddingMap: import.meta.env.VITE_MAP_API_KEY]
  V[vite.config.ts] --> E[vite dev server]
  V --> F[vite build -> apps/web/build]
  V --> G[vitest, jsdom]
  H[public/] -->|copied as-is| F
  CI[web.yml] -->|yarn test:web, yarn build:web| V
```

## Components and Interfaces

### `apps/web/package.json`

- `dependencies`: `react`, `react-dom`, `axios`, `@vis.gl/react-google-maps`.
- `devDependencies`: `vite`, `@vitejs/plugin-react`, `vitest`, `jsdom`, `typescript`, `@types/react`, `@types/react-dom`, `@types/node`, `@testing-library/react`, `@testing-library/dom`, `@testing-library/jest-dom`, `@testing-library/user-event`.
- Removed: `react-scripts`, `web-vitals`, `@types/jest`, `eslintConfig`, `jest`, `browserslist` (Vite uses `build.target`).
- Scripts:

```json
{
  "start": "vite",
  "build": "tsc --noEmit && vite build",
  "preview": "vite preview",
  "test": "vitest run",
  "test:watch": "vitest"
}
```

Vite and plugin versions are resolved at install time with `yarn workspace @wedding/web add -D`, choosing the latest versions that support the installed Node (24+) and React 19.

### `apps/web/vite.config.ts`

```ts
/// <reference types="vitest/config" />
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: { port: 3000 },
  build: { outDir: 'build' },
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: './src/setupTests.ts',
  },
});
```

`globals: true` keeps `test`, `expect` in `App.test.tsx` working without edits. Port 3000 matches the previous CRA default.

### `apps/web/index.html`

Moved from `public/index.html` to the app root. Changes: remove `%PUBLIC_URL%` (use `/favicon.ico`, `/logo192.png`, `/manifest.json`), remove CRA explanatory comments, add `<script type="module" src="/src/index.tsx"></script>` at the end of `<body>`. Title, description, theme color, and font link stay.

### Source changes

- `src/components/WeddingMap.tsx`: `process.env.REACT_APP_MAP_API_KEY ?? ''` becomes `import.meta.env.VITE_MAP_API_KEY ?? ''`.
- `src/vite-env.d.ts`: `/// <reference types="vite/client" />`, plus an `ImportMetaEnv` interface declaring `readonly VITE_MAP_API_KEY?: string`. Replaces `react-app-env.d.ts`.
- `src/setupTests.ts`: import `@testing-library/jest-dom/vitest`.
- `src/index.tsx`: remove the `reportWebVitals` import and call.
- Delete: `src/reportWebVitals.ts`, `src/react-app-env.d.ts`, `src/logo.svg` (unused), `README.old.md`, `public/index.html`.

### `apps/web/tsconfig.json`

Set `target: ES2020`, `moduleResolution: bundler`, `module: ESNext`, `types: ["vite/client", "vitest/globals", "@testing-library/jest-dom"]`, keep `strict`, `isolatedModules`, `noEmit`, `jsx: react-jsx`, `skipLibCheck`. Drop `allowJs` only if no JS source exists; `include` stays `["src"]` plus `vite.config.ts` through a small `tsconfig.node.json` if `tsc` complains about it.

### Environment and secrets

- `apps/web/.env` is removed from the repository and replaced by `.env.example` containing `VITE_MAP_API_KEY=`.
- `.gitignore` gets `apps/web/.env`, `apps/web/.env.local`, `apps/web/build`.
- The committed key is already public in git history. It should be rotated or restricted by HTTP referrer in Google Cloud. This is a manual step outside the code change and is noted in the README.
- Developers copy `.env.example` to `.env.local` and fill in the key.

### CI (`.github/workflows/web.yml`)

Only the env name changes: `REACT_APP_MAP_API_KEY` becomes `VITE_MAP_API_KEY` on the build step. `yarn test:web` already runs once through `vitest run`, so the `CI: true` env stays harmless. Artifact path `apps/web/build/*` and the Pages publish step stay as they are.

## Data Models

No data model changes. `ImportMetaEnv` gains one optional string field, `VITE_MAP_API_KEY`.

## Error Handling

- Missing `VITE_MAP_API_KEY`: the app passes `''` to `APIProvider`, which behaves as before (map fails to load, rest of the page renders).
- Type errors: `build` runs `tsc --noEmit` first, so the build fails before bundling.
- Stale lockfile: `yarn install --immutable` in CI fails if `yarn.lock` is not regenerated, which catches a forgotten lockfile commit.
- Tests that import ESM-only packages: handled by Vitest's Vite pipeline.

## Testing Strategy

Property-based testing does not apply. The change is tooling and configuration with no new logic. Verification:

| Requirement | Check |
| --- | --- |
| 1, 5, 7 | `yarn install`, then `yarn workspace @wedding/web exec tsc --noEmit` returns zero errors |
| 2, 3, 4, 9 | `yarn build:web`, then inspect `apps/web/build` for `index.html`, hashed JS and CSS, `music/`, `manifest.json`; grep the bundle for `process.env` and `REACT_APP` |
| 3.4, 3.5 | Build with and without `VITE_MAP_API_KEY` set; confirm build succeeds both ways |
| 4.1 | Manual smoke test of `yarn workspace @wedding/web start` |
| 6 | `yarn test:web` runs once and passes `App.test.tsx` |
| 8 | Push to a branch and confirm Web CI is green; root `yarn build` and `yarn test` succeed |
| 10 | `yarn workspace @wedding/web preview` and manually check page sections, music, map, and message services |

The existing `App.test.tsx` is the regression test for rendering. No new test files are required.
