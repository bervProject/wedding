# Wedding monorepo

Yarn 4 workspaces monorepo (`packageManager: yarn@4.1.1`) with two apps under `apps/`. Deploy infra is referenced as `infra/` in CI but is not present in this checkout.

## Layout
- `apps/api` (`@wedding/api`): invitation API. Node, Express 5, TypeScript, MongoDB via Mongoose, Winston logging, Jest + supertest (Babel preset for TS). Source in `src/` (`app.ts`, `index.ts`, `invitation/`, `name/`, `models/`, `helper/name-loader.ts`), tests in `test/*.spec.ts`. Has a Dockerfile, docker-compose.yml, `.env`, and a CSV name importer (`sample.csv`).
- `apps/web` (`@wedding/web`): wedding site. React 19, Vite, TypeScript, Vitest + Testing Library (jsdom), Google Maps (`@vis.gl/react-google-maps`), axios. Components in `src/components/`, API clients in `src/services/`. Env template: `.env.example`.
- `.github/workflows`: `api.yml`, `web.yml`, `deploy.yml` (builds API image, pushes to ECR, deploys CDK stack on changes to main).
- `.kiro/specs`: specs for `monorepo-merge` and `web-vite-migration`.

## Commands
Run from the repo root:
- `yarn build` / `yarn test`: all workspaces.
- `yarn build:api`, `yarn test:api`, `yarn build:web`, `yarn test:web`: per app.
- API: `yarn workspace @wedding/api dev` (nodemon), `start`, `import` / `import:dev` (CSV loader).
- Web: `yarn workspace @wedding/web start` (Vite dev server), `preview`, `test:watch`. Build runs `tsc --noEmit` before `vite build`.

## Conventions
- Do not edit or commit generated output: `apps/api/dist`, `apps/web/build`.
- Never commit secrets; `apps/api/.env` is local config.
- Use yarn, not npm. Keep dependency changes in the owning workspace's `package.json`.
- Add tests alongside changes: `apps/api/test/*.spec.ts`, `apps/web/src/*.test.tsx`.
