# Design Document

## Overview

The merge turns the `wedding` repository into a monorepo with three parts:

| Path | Origin | Package manager |
|------|--------|-----------------|
| `apps/web` | Current `wedding` root (React, `react-scripts`) | Yarn 4 workspace |
| `apps/api` | InvitationAPI root (Express, Mongoose, Docker) | Yarn 4 workspace |
| `infra` | InvitationAPI `infra` (AWS CDK) | npm, outside the workspaces |

Key decisions:

1. **History import with `git filter-repo` on a throwaway clone.** InvitationAPI is cloned to a temporary directory, its paths are rewritten (`infra/` stays `infra/`, everything else moves under `apps/api/`), and the result is merged into `wedding` with `--allow-unrelated-histories`. The original repositories are never modified (Requirement 11.4). Commit hashes of imported commits change; author, date, and message are kept (Requirement 2.1). Fallback if `git filter-repo` is not installed: `git subtree add` for `apps/api`, then a second `git subtree`-style move for `infra`.
2. **Web files move with `git mv`** in one commit, separate from the merge commit, so rename detection keeps `git log --follow` working (Requirement 2.4).
3. **Yarn 4 workspaces with `nodeLinker: node-modules`.** The API already uses this linker, and `react-scripts` 5 does not work with Plug'n'Play. Workspace names are `@wedding/web` and `@wedding/api`.
4. **`infra` stays on npm and outside `workspaces`.** The CDK package has a `package-lock.json` and its CI and deploy steps use `npm`. Moving it into Yarn is not required. To stop Corepack from applying the root `yarn` pin to it, `infra/package.json` gets `"packageManager": "npm@<current>"`.
5. **One Dockerfile at `apps/api/Dockerfile`, built with the repository root as context.** It needs the root `yarn.lock`. It uses `yarn workspaces focus` so only API dependencies are installed.
6. **Path-filtered workflows.** One workflow per component, plus the deploy workflow, so a web-only change does not build the image or deploy to AWS.

## Architecture

```mermaid
flowchart TD
  subgraph Repo[wedding monorepo]
    R[package.json + yarn.lock + .yarnrc.yml]
    W[apps/web]
    A[apps/api]
    I[infra - npm]
    GH[.github/workflows]
  end
  R --> W
  R --> A
  GH -->|web.yml| W
  GH -->|api.yml| A
  GH -->|api.yml PR only| I
  GH -->|deploy.yml| A
  GH -->|deploy.yml| I
  W -->|build| Pages[GitHub Pages]
  A -->|Docker image| Reg[Docker Hub / GHCR / ECR]
  I -->|cdk deploy IAStack| AWS[AWS ECS]
```

### Target layout

```text
.github/
  dependabot.yml
  workflows/
    web.yml        (from node.yml)
    api.yml        (from InvitationAPI test.yml)
    deploy.yml     (from InvitationAPI deploy.yml)
apps/
  web/             (src, public, tsconfig.json, package.json, .env untracked)
  api/             (src, test, Dockerfile, docker-compose.yml, sample.csv,
                    babel.config.js, tsconfig.json, package.json, README.md)
infra/             (CDK app, package-lock.json)
.dockerignore
.editorconfig
.gitattributes
.gitignore
.yarnrc.yml
LICENSE
package.json
README.md
yarn.lock
```

## Components and Interfaces

### 1. Migration procedure (Requirements 1, 2, 10, 11)

Run on a new branch `chore/monorepo` in `wedding`; `main` is untouched until the pull request merges.

1. Clone InvitationAPI into a temporary folder. Run `git filter-repo --path-rename :apps/api/ --path-rename apps/api/infra/:infra/`. The InvitationAPI root files (`.github`, `LICENSE`, `.yarnrc.yml`, `yarn.lock`, `.gitattributes`) then sit under `apps/api/` and are cleaned up in step 5.
2. In `wedding`, `git mv` all application files (`src`, `public`, `tsconfig.json`, `package.json`, `README.old.md`, and similar) into `apps/web`. Keep `.github`, `.gitignore`, `.gitattributes`, `LICENSE`, and `README.md` at the root. Delete the Yarn 1 `yarn.lock`. Commit.
3. `git remote add invitation-api <tmp clone>`, `git fetch`, and `git merge --allow-unrelated-histories invitation-api/main`.
4. Add the root `package.json`, `.yarnrc.yml`, `.dockerignore`, merged `.gitignore`, and root `README.md`.
5. Remove duplicated root-level files that arrived under `apps/api` (`.github`, `LICENSE`, `.yarnrc.yml`, `yarn.lock`, `.gitattributes`), after merging their useful content into the root versions.
6. Run `yarn install` to generate the Yarn 4 `yarn.lock`, then run the verification commands.
7. Move the untracked `.env` of the wedding repo to `apps/web/.env` by hand. It is git-ignored and is not committed. Neither source repository tracks a `.env` file, so Requirement 10.3 is met by checking `git ls-files` for `.env` before the merge commit.

### 2. Workspace root `package.json` (Requirement 3)

```json
{
  "name": "wedding-monorepo",
  "private": true,
  "packageManager": "yarn@4.1.1",
  "workspaces": ["apps/*"],
  "scripts": {
    "build": "yarn workspaces foreach -A run build",
    "test": "yarn workspaces foreach -A run test",
    "build:web": "yarn workspace @wedding/web build",
    "build:api": "yarn workspace @wedding/api build",
    "test:web": "yarn workspace @wedding/web test",
    "test:api": "yarn workspace @wedding/api test"
  }
}
```

The Yarn version stays at the API's current pin (`4.1.1`) unless a newer 4.x is chosen during implementation. `.yarnrc.yml` contains `nodeLinker: node-modules` only.

The two workspace manifests are the old `package.json` files with `"name"` set to `@wedding/web` and `@wedding/api`, `"private": true`, and `packageManager` removed. Everything else stays, including the web `jest.transformIgnorePatterns` block. TypeScript stays `^6` in web and `^5` in api; Yarn resolves each separately (Requirement 3.8).

`apps/web` tests run through `react-scripts test`, which starts watch mode when not in CI. Scripts that run non-interactively set `CI=true` (see CI section).

### 3. Web_App (Requirement 4)

No source changes. `react-scripts` finds `public` and `src` relative to its working directory, so moving the folder is enough. Hoisting under Yarn 4 can change which Jest or Babel versions `react-scripts` resolves. If a test or build fails after install, the fix is a `resolutions` entry or `nmHoistingLimits: workspaces` in `.yarnrc.yml`. The latter isolates each workspace's `node_modules` and is the first fallback.

### 4. API_App (Requirement 5)

- `tsconfig.json`: remove the now-meaningless `"infra"` entry from `exclude`; keep `outDir: ./dist`. `tsc` runs from `apps/api`, so `dist/index.js` keeps its path.
- `babel.config.js`, `test/`, `sample.csv`, `docker-compose.yml`: moved unchanged. `docker-compose.yml` has no relative paths, so it stays valid.
- Environment: `dotenv` reads `.env` from the process working directory, which is `apps/api` for workspace scripts. Local `.env` moves to `apps/api/.env`.

### 5. Dockerfile (Requirement 6)

Location `apps/api/Dockerfile`, built with `docker build -f apps/api/Dockerfile .` from the root.

```dockerfile
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json yarn.lock .yarnrc.yml ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
RUN apk add --no-cache git && corepack enable \
 && yarn workspaces focus @wedding/api
COPY apps/api apps/api
RUN yarn workspace @wedding/api build

FROM node:24-alpine AS runner
WORKDIR /app
COPY package.json yarn.lock .yarnrc.yml ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
RUN corepack enable \
 && yarn workspaces focus --production @wedding/api \
 && yarn cache clean
COPY --from=build /app/apps/api/dist apps/api/dist
RUN adduser -D ia && chown -R ia /app
USER ia
WORKDIR /app/apps/api
CMD ["node", "dist/index.js"]
```

`apps/web/package.json` is copied only so Yarn can validate the lockfile against every workspace. No web sources, build output, or web dependencies enter the image (Requirement 6.3).

`.dockerignore` at the root excludes `**/node_modules`, `.git`, `**/.env`, `**/dist`, `apps/web/build`, `infra`, and `.yarn/cache`.

### 6. CI workflows (Requirement 7)

All three workflows keep the triggers and job bodies of their sources, with these changes.

**`web.yml`** (renamed from `node.yml`)
- `paths`: `apps/web/**`, `package.json`, `yarn.lock`, `.yarnrc.yml`, `.github/workflows/web.yml`.
- Steps: `corepack enable`, `yarn install --immutable`, `CI=true yarn test:web`, `yarn build:web` with `REACT_APP_MAP_API_KEY: ${{ secrets.MAP_API_KEY }}`.
- Matrix Node `22.x`, `24.x`. `setup-node` uses `cache: yarn`.
- Artifact path `apps/web/build/*`. The `publish` job is unchanged apart from that path.

**`api.yml`** (from InvitationAPI `test.yml`)
- `paths`: `apps/api/**`, `infra/**`, `package.json`, `yarn.lock`, `.yarnrc.yml`, `.dockerignore`, `.github/workflows/api.yml`.
- `build` job: Mongo 8 service, Node `24.x` and `26.x`, `yarn install --immutable`, `yarn build:api`, `yarn test:api` with `MONGO_CONNECTION_STRING`.
- `test-infra` job (PRs): `working-directory: infra`, `npm i`, `npm run build`.
- `docker-test` job (PRs): `docker build -f apps/api/Dockerfile .`.
- `docker-push` job (push): same login and metadata steps, with `file: apps/api/Dockerfile` and `context: .`.
- Secret names are unchanged: `DOCKER_USERNAME`, `DOCKER_TOKEN`, `GITHUB_TOKEN`, `MAP_API_KEY`.

**`deploy.yml`** (from InvitationAPI `deploy.yml`)
- `paths`: `apps/api/**`, `infra/**`, `package.json`, `yarn.lock`, `.yarnrc.yml`, `.dockerignore`, `.github/workflows/deploy.yml`.
- `deploy-image`: `docker/build-push-action` with `context: .` and `file: apps/api/Dockerfile`; ECR repository `invitation-api`; tags unchanged.
- `deploy-ecs`: `environment: production`, `needs: deploy-image` (so a failed push skips the stack deploy), `working-directory: infra`, `cdk deploy IAStack --parameters "imageTag=sha-${{ github.sha }}" --require-approval never`. Secrets `AWS_ROLE_TO_ASSUME` and `AWS_ROLE_SESSION_NAME` are unchanged.

Path filtering means a skipped workflow reports no status. If branch protection requires these checks, the repository settings need adjusting after the merge. This is a settings change outside the codebase, and the final report must mention it.

### 7. Dependabot (Requirement 9)

`.github/dependabot.yml` keeps the wedding schedule, reviewers, and assignees, and defines these ecosystems:

| Ecosystem | Directory |
|-----------|-----------|
| `npm` | `/` (Yarn workspaces cover `apps/*`) |
| `npm` | `/infra` |
| `docker` | `/apps/api` |
| `docker-compose` | `/apps/api` |
| `github-actions` | `/` |

### 8. Ignore files and Yarn config (Requirement 10)

Root `.gitignore` is the wedding file plus entries for `dist`, `cdk.out`, `.yarn/cache`, `.yarn/unplugged`, `.yarn/build-state.yml`, `.yarn/install-state.gz`, and `.env*` local variants. `infra/.gitignore` is kept as it is. No new file contains Parse credentials; the existing `apps/web/src/services/parse.ts` is moved without change. Moving that file's committed keys to environment variables is a separate cleanup and is out of scope here.

### 9. Documentation (Requirements 1.5, 11.3)

Root `README.md` describes the layout, the root commands, per-workspace environment files, the Docker build command, and a note that InvitationAPI is superseded by this repository. The old wedding `README.md` content moves to `apps/web/README.md`. The InvitationAPI `README.md` stays at `apps/api/README.md` and `infra/README.md` stays in place.

## Data Models

This change adds no runtime data models. The configuration artifacts are the root `package.json`, `.yarnrc.yml`, `dependabot.yml`, three workflow files, `.dockerignore`, and the Dockerfile described above.

## Error Handling

| Failure | Handling |
|---------|----------|
| `git filter-repo` unavailable | Install it (`pip install git-filter-repo`) or use the `git subtree` fallback. |
| Merge conflict on shared root files (`.gitignore`, `.gitattributes`, `LICENSE`) | Resolve by hand, keeping the union of ignore rules; both `LICENSE` files are the same author. |
| `yarn install --immutable` fails after the Yarn 1 to 4 lockfile conversion | Run `yarn install` once without `--immutable`, commit the resulting `yarn.lock`, then rerun with `--immutable`. |
| `react-scripts` resolves a wrong Jest or Babel version after hoisting | Apply `nmHoistingLimits: workspaces`, then re-verify. |
| Verification fails | Discard the `chore/monorepo` branch and the temporary clone. The original `wedding` `main` and the InvitationAPI repository are unchanged (Requirement 11.4). |
| A `.env` file appears in `git ls-files` | Remove it from the index before the merge commit and tell the user. |

## Testing Strategy

This feature is repository restructuring, CI configuration, and Docker and IaC packaging. Property-based testing does not apply: there is no input space to generate over, and the behavior is a fixed set of file moves and commands. Correctness is checked with example, smoke, and integration checks, run locally before the pull request and again in CI.

| Check | Command or method | Requirements |
|-------|-------------------|--------------|
| Layout | `git ls-files` shows only expected root files; `apps/web`, `apps/api`, `infra` exist | 1.1 to 1.4 |
| History | `git log --oneline invitation-api/main` count equals the original `git rev-list --count main`; `git log --follow apps/api/src/app.ts` and `apps/web/src/App.tsx` reach pre-move commits; compare author and date of the first and last imported commits | 2.1 to 2.4 |
| Workspaces | `yarn install --immutable` from a clean clone; `git status` shows `yarn.lock` unchanged; no nested `yarn.lock` | 3.1 to 3.5, 3.8 |
| Infra isolation | `npm ci && npm run build` and `npm test` in `infra` | 3.6, 7.4 |
| Web | `CI=true yarn test:web`; `yarn build:web` creates `apps/web/build` with the music files in it | 3.7, 4.1 to 4.4 |
| API | `yarn build:api` creates `apps/api/dist/index.js`; `yarn test:api` against `docker compose up mongo` | 5.1 to 5.5 |
| Docker | `docker build -f apps/api/Dockerfile .`; `docker run --rm <image> id -u` is not `0`; `docker run --rm <image> ls /app/apps` shows only `api` with sources, and the image has no `react` in `node_modules` | 6.1 to 6.5 |
| Workflows | `actionlint` on the three workflows; open a draft PR touching only `apps/web` and confirm `api.yml` and `deploy.yml` are skipped; open one touching `apps/api` and confirm `web.yml` is skipped | 7.1 to 7.8, 8.5 |
| Deploy | Review of `deploy.yml` for `needs`, environment, and parameters; the first real run happens on merge to `main` and is watched by the maintainer | 8.1 to 8.4 |
| Dependabot | Schema check by GitHub when the file is pushed; manual review of the five entries | 9.1 to 9.6 |
| Secrets | `git ls-files \| Select-String "\.env"` is empty; `git diff` of new files contains no Parse keys | 10.1 to 10.4 |
| Completion | Full clean-checkout run of install, web build, web tests, and API build; root `README.md` contains the superseded note | 11.1 to 11.4 |

Correctness properties are omitted for the reasons above.
