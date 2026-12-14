# Requirements Document

## Introduction

The web app in `apps/web` (`@wedding/web`) is a React 19 and TypeScript single-page wedding invitation built with Create React App (`react-scripts` 5.0.1). Create React App is deprecated and no longer maintained. This feature replaces `react-scripts` with Vite for development, production builds, and tests, while keeping the app's behavior, the Yarn workspace scripts, and the GitHub Pages deployment unchanged.

## Glossary

- **Web_App**: The React application in `apps/web`, published as the workspace package `@wedding/web`.
- **Vite**: The frontend build tool and dev server that replaces `react-scripts`.
- **Vitest**: The Vite-native test runner that replaces the Jest runner provided by `react-scripts`.
- **Build_Output**: The directory containing the production bundle produced by the build command.
- **Dev_Server**: The local development server started by the `start` script.
- **Map_API_Key**: The Google Maps API key read by the `WeddingMap` component.
- **Web_CI_Workflow**: The GitHub Actions workflow in `.github/workflows/web.yml`.
- **Root_Scripts**: The scripts `build:web` and `test:web` in the root `package.json`.

## Requirements

### Requirement 1: Replace Create React App tooling with Vite

**User Story:** As a developer, I want the Web_App to use Vite instead of react-scripts, so that I get a maintained toolchain with faster builds.

#### Acceptance Criteria

1. THE Web_App SHALL declare `vite` and `@vitejs/plugin-react` as development dependencies.
2. THE Web_App SHALL NOT declare `react-scripts` as a dependency.
3. THE Web_App SHALL provide a Vite configuration file at `apps/web/vite.config.ts` that enables the React plugin.
4. THE Web_App SHALL provide `start`, `build`, `test`, and `preview` scripts in `apps/web/package.json` that invoke Vite or Vitest.
5. THE Web_App SHALL NOT include an `eject` script.
6. THE Web_App SHALL NOT include the Jest and `eslintConfig` entries that were specific to `react-scripts`.

### Requirement 2: HTML entry point

**User Story:** As a developer, I want the HTML entry point to follow Vite conventions, so that Vite can bundle the app.

#### Acceptance Criteria

1. THE Web_App SHALL provide `index.html` in the `apps/web` root directory.
2. THE Web_App SHALL reference `src/index.tsx` from `index.html` using a `<script type="module">` tag.
3. THE Web_App SHALL reference the favicon, apple touch icon, and manifest in `index.html` without the `%PUBLIC_URL%` placeholder.
4. THE Web_App SHALL NOT keep a duplicate `index.html` in `apps/web/public`.
5. THE Web_App SHALL keep the existing page title, description, theme color, and Google Fonts stylesheet in `index.html`.

### Requirement 3: Environment variables

**User Story:** As a developer, I want the Map_API_Key to load through Vite's environment mechanism, so that the map keeps working in development and in production builds.

#### Acceptance Criteria

1. THE Web_App SHALL read the Map_API_Key from `import.meta.env.VITE_MAP_API_KEY`.
2. THE Web_App SHALL NOT reference `process.env.REACT_APP_MAP_API_KEY`.
3. THE Web_App SHALL declare the type of `VITE_MAP_API_KEY` through a `vite-env.d.ts` file that references `vite/client`.
4. WHEN `VITE_MAP_API_KEY` is not defined, THE Web_App SHALL pass an empty string to the map provider.
5. THE Web_CI_Workflow SHALL supply the Map_API_Key to the build step as `VITE_MAP_API_KEY`.
6. THE Web_App SHALL document `VITE_MAP_API_KEY` in the `apps/web/README.md` file.

### Requirement 4: Development server and production build

**User Story:** As a developer, I want the dev and build commands to work as before, so that my workflow and deployment are not disrupted.

#### Acceptance Criteria

1. WHEN a developer runs the `start` script, THE Dev_Server SHALL serve the Web_App with hot module replacement.
2. WHEN a developer runs the `build` script, THE Web_App SHALL type-check the source with `tsc` before bundling.
3. WHEN a developer runs the `build` script, THE Web_App SHALL write the production bundle to `apps/web/build`.
4. THE Web_App SHALL emit the files from `apps/web/public` (including `music/` and `manifest.json`) into the Build_Output.
5. THE Web_App SHALL load images and CSS imported from `src` in both development and the Build_Output.
6. THE Web_App SHALL serve assets from the root path `/` in the Build_Output.

### Requirement 5: TypeScript configuration

**User Story:** As a developer, I want the TypeScript configuration to match Vite requirements, so that type-checking and bundling agree.

#### Acceptance Criteria

1. THE Web_App SHALL set `moduleResolution` to `bundler` and `target` to `ES2020` or later in `apps/web/tsconfig.json`.
2. THE Web_App SHALL keep `strict` and `isolatedModules` enabled in `apps/web/tsconfig.json`.
3. THE Web_App SHALL include `vite/client` types and the Vitest and `@testing-library/jest-dom` types needed by the tests.
4. WHEN `tsc --noEmit` runs in `apps/web`, THE Web_App SHALL report zero type errors.

### Requirement 6: Test migration

**User Story:** As a developer, I want the existing tests to run on Vitest, so that they work without Jest and `react-scripts`.

#### Acceptance Criteria

1. THE Web_App SHALL configure Vitest with the `jsdom` environment and `src/setupTests.ts` as the setup file.
2. THE Web_App SHALL import `@testing-library/jest-dom/vitest` in `src/setupTests.ts`.
3. WHEN a developer runs the `test` script, THE Web_App SHALL run the tests once and exit instead of starting watch mode.
4. THE Web_App SHALL provide a separate `test:watch` script that starts Vitest in watch mode.
5. WHEN the `test` script runs, THE existing `App.test.tsx` test SHALL pass.
6. THE Web_App SHALL NOT declare `@types/jest` as a dependency.
7. IF the `axios` package is imported by a test, THEN THE Web_App SHALL resolve it without the Jest `transformIgnorePatterns` workaround.

### Requirement 7: Dependency cleanup

**User Story:** As a maintainer, I want dependencies categorized correctly, so that the manifest reflects what the app uses at runtime.

#### Acceptance Criteria

1. THE Web_App SHALL list `react`, `react-dom`, `axios`, and `@vis.gl/react-google-maps` under `dependencies`.
2. THE Web_App SHALL list build, type, and test packages under `devDependencies`.
3. WHEN the `web-vitals` package is no longer used by the source, THE Web_App SHALL remove the package and the `reportWebVitals.ts` file together with its call in `index.tsx`.
4. THE Web_App SHALL regenerate `yarn.lock` so that `yarn install --immutable` succeeds from the repository root.

### Requirement 8: Continuous integration and deployment

**User Story:** As a maintainer, I want CI and GitHub Pages deployment to keep working, so that the site continues to publish on every push to main.

#### Acceptance Criteria

1. THE Root_Scripts SHALL continue to invoke the `build` and `test` scripts of `@wedding/web`.
2. WHEN the Web_CI_Workflow runs, THE Web_CI_Workflow SHALL run the tests, then the build, and upload `apps/web/build/*` as the deployment artifact.
3. THE Web_CI_Workflow SHALL list `apps/web/**` among its trigger paths.
4. WHERE the root `build` script runs `yarn workspaces foreach -A run build`, THE Web_App SHALL complete its build without requiring interactive input.
5. THE Web_CI_Workflow SHALL keep the `cname` value `wedding.berviantoleo.my.id` for GitHub Pages publishing.

### Requirement 9: Secret handling and repository hygiene

**User Story:** As a maintainer, I want the Map_API_Key kept out of version control, so that it is not exposed in the repository.

#### Acceptance Criteria

1. THE Web_App SHALL NOT commit a `.env` file that contains a real Map_API_Key.
2. THE Web_App SHALL provide a `.env.example` file that lists `VITE_MAP_API_KEY` with an empty value.
3. THE repository `.gitignore` SHALL ignore `apps/web/.env` and `apps/web/.env.local`.
4. THE repository `.gitignore` SHALL ignore `apps/web/build`.
5. THE Web_App SHALL NOT include `public/index.html`, `README.old.md`, `logo.svg`, or `react-app-env.d.ts` once they are replaced or unused.

### Requirement 10: Behavior preservation

**User Story:** As a wedding guest, I want the invitation to look and work exactly as before, so that the migration is invisible to me.

#### Acceptance Criteria

1. THE Web_App SHALL render the same components in the same order as before the migration.
2. WHEN the Web_App loads in a browser, THE Web_App SHALL serve the background music files in `public/music`.
3. WHEN the Web_App loads in a browser, THE Web_App SHALL load invitation data through the existing `axios` services without code changes to their request logic.
4. WHEN the Web_App loads in a browser, THE Web_App SHALL show no console errors caused by the migration.
