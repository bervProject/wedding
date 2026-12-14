# Implementation Plan: Web Vite Migration

## Overview

Replace `react-scripts` in `apps/web` with Vite and Vitest, keeping the `build` output directory, root scripts, and GitHub Pages deployment unchanged. Implementation language is TypeScript.

## Tasks

- [x] 1. Switch dependencies and scripts to Vite
  - [x] 1.1 Update `apps/web/package.json`
    - Remove `react-scripts`, `web-vitals`, `@types/jest`, `eslintConfig`, `jest`, `browserslist`, and the `eject` script
    - Move build, type, and test packages to `devDependencies` and add `vite`, `@vitejs/plugin-react`, `vitest`, `jsdom`
    - Add scripts `start`, `build` (`tsc --noEmit && vite build`), `preview`, `test` (`vitest run`), `test:watch`
    - _Requirements: 1.1, 1.2, 1.4, 1.5, 1.6, 6.3, 6.4, 6.6, 7.1, 7.2_
  - [x] 1.2 Run `yarn install` from the repository root and commit the regenerated `yarn.lock`
    - _Requirements: 7.4_

- [x] 2. Add Vite configuration and HTML entry
  - [x] 2.1 Create `apps/web/vite.config.ts` with the React plugin, port 3000, `build.outDir` set to `build`, and Vitest `jsdom`, globals, and setup file
    - _Requirements: 1.3, 4.1, 4.3, 4.6, 6.1_
  - [x] 2.2 Move `public/index.html` to `apps/web/index.html`
    - Remove `%PUBLIC_URL%` and CRA comments, add the module script for `/src/index.tsx`, keep title, description, theme color, and font link
    - Delete `public/index.html`
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 4.4_

- [x] 3. Update TypeScript configuration and source
  - [x] 3.1 Update `apps/web/tsconfig.json` (`target` ES2020, `moduleResolution` bundler, `types` for vite/client, vitest/globals, jest-dom) and add `tsconfig.node.json` if `vite.config.ts` needs it
    - _Requirements: 5.1, 5.2, 5.3_
  - [x] 3.2 Add `src/vite-env.d.ts` declaring `VITE_MAP_API_KEY`, and delete `src/react-app-env.d.ts`
    - _Requirements: 3.3, 9.5_
  - [x] 3.3 Update `WeddingMap.tsx` to use `import.meta.env.VITE_MAP_API_KEY ?? ''`
    - _Requirements: 3.1, 3.2, 3.4_
  - [x] 3.4 Remove `reportWebVitals` from `index.tsx` and delete `src/reportWebVitals.ts`, `src/logo.svg`, and `README.old.md`
    - _Requirements: 7.3, 9.5_
  - [x] 3.5 Update `src/setupTests.ts` to import `@testing-library/jest-dom/vitest`
    - _Requirements: 6.2_

- [x] 4. Checkpoint: type-check and tests
  - Run `yarn workspace @wedding/web exec tsc --noEmit` and `yarn test:web`; confirm zero type errors and that `App.test.tsx` passes. Ask the user if questions arise.
  - _Requirements: 5.4, 6.5, 6.7_

- [x] 5. Secrets, ignore rules, and documentation
  - [x] 5.1 Remove `apps/web/.env` from the repository (`git rm --cached` and delete) and add `apps/web/.env.example` with `VITE_MAP_API_KEY=`
    - _Requirements: 9.1, 9.2_
  - [x] 5.2 Add `apps/web/.env`, `apps/web/.env.local`, and `apps/web/build` to the root `.gitignore`
    - _Requirements: 9.3, 9.4_
  - [x] 5.3 Update `apps/web/README.md` with the Vite commands, `VITE_MAP_API_KEY` setup, and a note to rotate or referrer-restrict the previously committed key
    - _Requirements: 3.6_

- [x] 6. Update CI
  - [x] 6.1 In `.github/workflows/web.yml`, rename `REACT_APP_MAP_API_KEY` to `VITE_MAP_API_KEY` on the build step; keep the artifact path, trigger paths, and `cname`
    - _Requirements: 3.5, 8.2, 8.3, 8.5_
  - [x] 6.2 Confirm root `build:web`, `test:web`, `build`, and `test` scripts still work without prompts
    - _Requirements: 8.1, 8.4_

- [x] 7. Verify the production build
  - [x] 7.1 Run `yarn build:web` with and without `VITE_MAP_API_KEY`; check `apps/web/build` contains `index.html`, hashed assets, `music/`, `manifest.json`, and no `process.env` or `REACT_APP` references
    - _Requirements: 3.4, 4.2, 4.3, 4.4, 4.5, 4.6_
  - [x] 7.2 Run `yarn workspace @wedding/web preview` and manually check sections, music, map, and message services
    - _Requirements: 4.1, 10.1, 10.2, 10.3, 10.4_

- [x] 8. Final checkpoint
  - Ensure `yarn install --immutable`, `yarn test:web`, and `yarn build:web` all pass. Ask the user if questions arise.

## Task Dependency Graph

```json
{
"waves": [
  { "id": 0, "tasks": ["1.1"] },
  { "id": 1, "tasks": ["1.2"] },
  { "id": 2, "tasks": ["2.1", "2.2", "3.1", "3.2", "3.3", "3.4", "3.5", "5.1", "5.2", "6.1"] },
  { "id": 3, "tasks": ["4", "5.3", "6.2"] },
  { "id": 4, "tasks": ["7.1", "7.2"] },
  { "id": 5, "tasks": ["8"] }
]
}
```
