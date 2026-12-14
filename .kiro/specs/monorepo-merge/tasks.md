# Implementation Plan: Monorepo Merge

## Overview

Work happens on a new branch `chore/monorepo` in the wedding repository. The InvitationAPI repository is only cloned, never modified. Property-based tests do not apply to this feature, so verification uses smoke and integration checks.

## Tasks

- [x] 1. Prepare the branch and the InvitationAPI history
  - [x] 1.1 Create the `chore/monorepo` branch in `wedding` and confirm the working tree is clean
    - Check `git status` and confirm that the untracked `.env` is ignored and not staged
    - _Requirements: 10.3, 11.4_
  - [x] 1.2 Clone InvitationAPI to a temporary folder and rewrite its paths with `git filter-repo`
    - Install `git-filter-repo` if missing
    - Run `--path-rename :apps/api/` and then `--path-rename apps/api/infra/:infra/`
    - Record the original commit count of InvitationAPI `main` for later comparison
    - _Requirements: 1.2, 1.3, 2.1, 2.2, 11.4_

- [x] 2. Relocate the web app
  - [x] 2.1 Move web files into `apps/web` with `git mv` and commit
    - Move `src`, `public`, `tsconfig.json`, `package.json`, and `README.old.md`
    - Move the current `README.md` to `apps/web/README.md`
    - Keep `.github`, `.gitignore`, `.gitattributes`, and `LICENSE` at the root
    - Delete the Yarn 1 `yarn.lock`
    - Move the untracked `.env` to `apps/web/.env` without staging it
    - _Requirements: 1.1, 1.4, 2.4, 4.4, 10.3_

- [x] 3. Import the API history and clean up
  - [x] 3.1 Add the filtered clone as a remote, fetch it, and merge with `--allow-unrelated-histories`
    - Resolve conflicts on `.gitignore`, `.gitattributes`, and `LICENSE`, keeping the union of rules
    - _Requirements: 2.1, 2.3_
  - [x] 3.2 Remove duplicated root-level files that arrived under `apps/api`
    - Remove `apps/api/.github`, `apps/api/LICENSE`, `apps/api/.yarnrc.yml`, `apps/api/yarn.lock`, and `apps/api/.gitattributes`
    - First copy `.github/workflows/test.yml` and `deploy.yml` content into place for tasks 6 and 7
    - Confirm no `.env` file is tracked
    - _Requirements: 1.4, 3.3, 10.3_

- [x] 4. Configure Yarn 4 workspaces
  - [x] 4.1 Create the root `package.json` and `.yarnrc.yml`
    - Declare `apps/*` workspaces, the `packageManager` pin, and the build and test scripts from the design
    - Set `nodeLinker: node-modules`
    - _Requirements: 3.1, 3.2, 3.5_
  - [x] 4.2 Update the workspace manifests
    - Name them `@wedding/web` and `@wedding/api`, mark them private, and remove their `packageManager` fields
    - Remove `"infra"` from the API `tsconfig.json` `exclude`
    - Add `"packageManager": "npm@<current>"` to `infra/package.json`
    - _Requirements: 3.6, 3.8, 5.1_
  - [x] 4.3 Generate the Yarn 4 lockfile and verify installation
    - Run `yarn install`, then `yarn install --immutable`
    - Confirm that `yarn.lock` is unchanged and that no nested `yarn.lock` exists
    - If `react-scripts` resolves wrong tool versions, set `nmHoistingLimits: workspaces`
    - _Requirements: 3.3, 3.4, 3.7_

- [x] 5. Verify application behavior in the new layout
  - [x] 5.1 Verify the web app
    - Run `CI=true yarn test:web` and `yarn build:web`
    - Confirm `apps/web/build` exists and includes the music files
    - _Requirements: 4.1, 4.2, 4.3, 4.4_
  - [x] 5.2 Verify the API
    - Run `yarn build:api` and confirm `apps/api/dist/index.js` exists
    - Start MongoDB with `docker compose up mongo` from `apps/api` and run `yarn test:api`
    - Confirm the `import` and `import:dev` scripts and `sample.csv` are still present
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_
  - [x] 5.3 Verify the infra package
    - Run `npm ci`, `npm run build`, and `npm test` in `infra`
    - _Requirements: 3.6, 7.4_

- [x] 6. Docker packaging
  - [x] 6.1 Move the Dockerfile to `apps/api/Dockerfile` and rewrite it for the workspace
    - Use the two-stage file from the design with `yarn workspaces focus`
    - Run as the non-root `ia` user and start with `node dist/index.js`
    - _Requirements: 6.1, 6.2, 6.3, 6.4_
  - [x] 6.2 Add the root `.dockerignore`
    - Exclude `node_modules`, `.git`, `.env`, `dist`, `apps/web/build`, `infra`, and `.yarn/cache`
    - _Requirements: 6.5_
  - [x] 6.3 Build and inspect the image
    - Run `docker build -f apps/api/Dockerfile .`
    - Confirm the user is not root and the image holds no web sources or React dependencies
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [x] 7. Checkpoint: local build, test, and image checks pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 8. CI and deployment workflows
  - [x] 8.1 Create `web.yml` from the wedding `node.yml`
    - Add path filters, `corepack enable`, `yarn install --immutable`, and `CI=true`
    - Change the artifact path to `apps/web/build/*`
    - Keep the Node 22.x and 24.x matrix, the Pages publish job, the CNAME, and the secret names
    - _Requirements: 7.1, 7.6, 7.7, 7.8_
  - [x] 8.2 Create `api.yml` from the InvitationAPI `test.yml`
    - Add path filters, use the root install and the `build:api` and `test:api` scripts
    - Set the infra job to `working-directory: infra`
    - Point the Docker test and push jobs at `apps/api/Dockerfile` with the root context
    - Keep the Mongo 8 service, the Node 24.x and 26.x matrix, and the secret names
    - _Requirements: 7.2, 7.3, 7.4, 7.5, 7.7, 7.8_
  - [x] 8.3 Create `deploy.yml` from the InvitationAPI `deploy.yml`
    - Add path filters and point the image build at `apps/api/Dockerfile` with the root context
    - Keep `needs: deploy-image`, the `production` environment, the `IAStack` parameters, and the secret names
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5_
  - [x] 8.4 Delete the old `node.yml` and run `actionlint` on all three workflows
    - _Requirements: 7.1, 7.2, 8.1_

- [x] 9. Dependabot, ignore rules, and documentation
  - [x] 9.1 Rewrite `.github/dependabot.yml`
    - Add entries for `npm` at `/` and `/infra`, `docker` and `docker-compose` at `/apps/api`, and `github-actions` at `/`
    - Keep the Saturday 08:00 Asia/Jakarta schedule, reviewers, and assignees
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5, 9.6_
  - [x] 9.2 Merge the root `.gitignore`
    - Include `.env` variants, `node_modules`, `dist`, `build`, `cdk.out`, and the Yarn cache entries
    - Confirm the Yarn release configuration stays tracked
    - _Requirements: 10.1, 10.2_
  - [x] 9.3 Write the root `README.md`
    - Describe the layout, root commands, per-workspace `.env` files, the Docker build command, and the note that InvitationAPI is superseded
    - _Requirements: 1.5, 11.3_

- [x] 10. Final verification
  - [x] 10.1 Check history preservation
    - Compare imported commit counts and the author and date of first and last commits
    - Run `git log --follow` on one file in each of `apps/api/src`, `infra/lib`, and `apps/web/src`
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 11.2_
  - [x] 10.2 Check secrets
    - Confirm `git ls-files` lists no `.env` file
    - Confirm that new files contain no Parse keys
    - _Requirements: 10.3, 10.4_
  - [x] 10.3 Run the clean-checkout verification
    - From a fresh clone of the branch run `yarn install --immutable`, the web build, the web tests, and the API build
    - Compare the file list of InvitationAPI `main` with `apps/api` and `infra`
    - _Requirements: 11.1, 11.2_

- [x] 11. Final checkpoint: open the pull request
  - Ensure all tests pass, ask the user if questions arise.
  - Push the branch and open a pull request. Tell the user that branch protection checks may need updating because the workflows are path-filtered, and that the InvitationAPI repository can be archived only after the merge succeeds.
  - _Requirements: 7.7, 11.3, 11.4_

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["1.2", "2.1"] },
    { "id": 2, "tasks": ["3.1"] },
    { "id": 3, "tasks": ["3.2"] },
    { "id": 4, "tasks": ["4.1", "4.2"] },
    { "id": 5, "tasks": ["4.3"] },
    { "id": 6, "tasks": ["5.1", "5.2", "5.3", "6.1", "6.2"] },
    { "id": 7, "tasks": ["6.3"] },
    { "id": 8, "tasks": ["7"] },
    { "id": 9, "tasks": ["8.1", "8.2", "8.3", "9.1", "9.2", "9.3"] },
    { "id": 10, "tasks": ["8.4"] },
    { "id": 11, "tasks": ["10.1", "10.2", "10.3"] },
    { "id": 12, "tasks": ["11"] }
  ]
}
```
