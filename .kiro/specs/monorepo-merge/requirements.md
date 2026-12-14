# Requirements Document

## Introduction

This feature merges the existing InvitationAPI repository (an Express and MongoDB API with Docker packaging and an AWS CDK infrastructure package) into the wedding repository (a React single-page invitation site), producing one monorepo. The frontend moves to `apps/web`, the API moves to `apps/api`, and the CDK package moves to `infra`. The InvitationAPI git history is preserved. The root uses Yarn 4 workspaces. Existing build, test, Docker, deployment, and dependency-update automation continue to work from the monorepo.

## Glossary

- **Monorepo**: The wedding repository after the merge, containing the web app, the API, and the infrastructure package.
- **Web_App**: The React frontend currently at the root of the wedding repository, relocated to `apps/web`.
- **API_App**: The Express and MongoDB service currently in the InvitationAPI repository, relocated to `apps/api`.
- **Infra_Package**: The AWS CDK project currently in `InvitationAPI/infra`, relocated to `infra`.
- **Workspace_Root**: The top-level `package.json` of the Monorepo that declares Yarn workspaces.
- **Package_Manager**: Yarn 4, configured at the Workspace_Root with `nodeLinker: node-modules`.
- **History_Import**: The operation that brings InvitationAPI commits into the Monorepo with their original authorship and dates.
- **CI_Workflow**: A GitHub Actions workflow file under `.github/workflows` in the Monorepo.
- **Web_Pipeline**: The CI_Workflow that tests and builds the Web_App and publishes it to GitHub Pages.
- **API_Pipeline**: The CI_Workflow that tests and builds the API_App and pushes its Docker image.
- **Deploy_Pipeline**: The CI_Workflow that pushes the API_App image to Amazon ECR and deploys the Infra_Package.
- **Docker_Image**: The container image built from the API_App Dockerfile.
- **Dependabot_Config**: The `.github/dependabot.yml` file of the Monorepo.
- **Secret_Material**: Credentials, API keys, and `.env` files.

## Requirements

### Requirement 1: Repository layout

**User Story:** As a maintainer, I want one repository with a clear folder structure, so that I can work on the frontend, API, and infrastructure together.

#### Acceptance Criteria

1. THE Monorepo SHALL contain the Web_App under `apps/web`.
2. THE Monorepo SHALL contain the API_App under `apps/api`.
3. THE Monorepo SHALL contain the Infra_Package under `infra`.
4. THE Monorepo SHALL contain no application source files at the repository root other than workspace configuration, shared tooling configuration, and documentation.
5. THE Monorepo SHALL contain one root `README.md` that describes the layout and the commands for each workspace.

### Requirement 2: Git history preservation

**User Story:** As a maintainer, I want the InvitationAPI commit history kept, so that I can still blame and trace changes.

#### Acceptance Criteria

1. WHEN the History_Import completes, THE Monorepo SHALL contain every commit of the InvitationAPI `main` branch with its original author, author date, and message.
2. WHEN the History_Import completes, THE Monorepo SHALL show the history of each file under `apps/api` and `infra` through `git log --follow`.
3. THE Monorepo SHALL retain the existing wedding repository history on `main`.
4. WHEN the Web_App files are relocated, THE Monorepo SHALL record the relocation as renames so that `git log --follow` reaches the earlier history of each moved file.

### Requirement 3: Yarn 4 workspaces

**User Story:** As a maintainer, I want one Yarn 4 install for the whole repo, so that dependencies are managed in one place.

#### Acceptance Criteria

1. THE Workspace_Root SHALL declare `apps/*` as workspaces.
2. THE Workspace_Root SHALL pin the Package_Manager through the `packageManager` field to a Yarn 4 version.
3. THE Monorepo SHALL contain one `yarn.lock` at the Workspace_Root and no `yarn.lock` inside `apps/web` or `apps/api`.
4. WHEN `yarn install --immutable` runs at the Workspace_Root, THE Package_Manager SHALL install dependencies for the Web_App and the API_App without modifying `yarn.lock`.
5. THE Workspace_Root SHALL provide scripts that run build and test for each workspace.
6. WHERE the Infra_Package keeps `npm` as its package manager, THE Monorepo SHALL keep `infra` outside the Yarn workspaces and retain its own `package-lock.json`.
7. THE Web_App SHALL keep the `react-scripts` build and test behavior it has before the merge.
8. IF the Web_App and API_App require different TypeScript major versions, THEN THE Package_Manager SHALL resolve each workspace to its own required version.

### Requirement 4: Web_App behavior preserved

**User Story:** As a maintainer, I want the invitation site to behave as it does today, so that the move does not break the published site.

#### Acceptance Criteria

1. WHEN `yarn workspace` runs the Web_App test script, THE Web_App SHALL pass the same tests that pass before the merge.
2. WHEN the Web_App build script runs, THE Web_App SHALL produce a production build in `apps/web/build`.
3. THE Web_App SHALL read `REACT_APP_MAP_API_KEY` from its environment as it does before the merge.
4. THE Monorepo SHALL keep the Web_App `public` assets, including the music files, inside `apps/web/public`.

### Requirement 5: API_App behavior preserved

**User Story:** As a maintainer, I want the API to build, test, and run as it does today, so that the move does not break the service.

#### Acceptance Criteria

1. WHEN the API_App build script runs, THE API_App SHALL compile to `apps/api/dist` without type errors.
2. WHEN the API_App test script runs against a reachable MongoDB instance, THE API_App SHALL pass the same tests that pass before the merge.
3. WHEN the API_App start script runs, THE API_App SHALL start the server from `apps/api/dist/index.js`.
4. THE API_App SHALL keep its `import` and `import:dev` scripts and the `sample.csv` file.
5. THE API_App SHALL keep its `docker-compose.yml` for local MongoDB use, with paths valid from `apps/api`.

### Requirement 6: Docker image build

**User Story:** As a maintainer, I want the API Docker image to build from the monorepo, so that deployment keeps working.

#### Acceptance Criteria

1. WHEN the Docker_Image build runs, THE Dockerfile SHALL install dependencies using the Workspace_Root `yarn.lock` and `.yarnrc.yml`.
2. WHEN the Docker_Image build runs, THE Dockerfile SHALL build only the API_App and its workspace dependencies.
3. THE Docker_Image SHALL contain the compiled API_App and its production dependencies and no Web_App source files, build output, or Web_App dependencies.
4. THE Docker_Image SHALL run as a non-root user.
5. THE Monorepo SHALL provide a `.dockerignore` that excludes `node_modules`, `.git`, `.env`, and build outputs from the Docker build context.

### Requirement 7: Continuous integration

**User Story:** As a maintainer, I want CI to run for each part of the repo, so that every change is verified.

#### Acceptance Criteria

1. WHEN a push or pull request targets `main`, THE Web_Pipeline SHALL run Web_App tests and build with Node.js 22.x and 24.x.
2. WHEN a push or pull request targets `main`, THE API_Pipeline SHALL run API_App build and tests with Node.js 24.x and 26.x against a MongoDB 8 service container.
3. WHEN a pull request targets `main`, THE API_Pipeline SHALL build the Docker_Image without pushing it.
4. WHEN a pull request targets `main`, THE API_Pipeline SHALL install dependencies and build the Infra_Package.
5. WHEN a push targets `main`, THE API_Pipeline SHALL push the Docker_Image to Docker Hub and GitHub Container Registry after tests pass.
6. WHEN a push targets `main` and the Web_Pipeline succeeds, THE Web_Pipeline SHALL publish `apps/web/build` to GitHub Pages with the CNAME `wedding.berviantoleo.my.id`.
7. WHEN a pull request changes only files outside a workspace's own path and shared configuration, THE CI_Workflow of that workspace SHALL skip its jobs.
8. THE CI_Workflow files SHALL reference secrets by the same names used before the merge.

### Requirement 8: Deployment pipeline

**User Story:** As a maintainer, I want the AWS deployment to keep working, so that the API continues to deploy on merge.

#### Acceptance Criteria

1. WHEN a push targets `main` and API_App, Infra_Package, or Dockerfile files changed, THE Deploy_Pipeline SHALL build and push the Docker_Image to the `invitation-api` Amazon ECR repository.
2. WHEN the Docker_Image push succeeds, THE Deploy_Pipeline SHALL deploy the `IAStack` stack from `infra` with the `imageTag` parameter set to `sha-<commit SHA>`.
3. THE Deploy_Pipeline SHALL run the deploy job in the `production` environment.
4. IF the Docker_Image push fails, THEN THE Deploy_Pipeline SHALL skip the `IAStack` deployment.
5. WHEN a push changes only Web_App files, THE Deploy_Pipeline SHALL not run.

### Requirement 9: Dependency update automation

**User Story:** As a maintainer, I want Dependabot to cover every package, so that updates keep arriving for all workspaces.

#### Acceptance Criteria

1. THE Dependabot_Config SHALL define an `npm` update entry for the Workspace_Root.
2. THE Dependabot_Config SHALL define an `npm` update entry for `infra`.
3. THE Dependabot_Config SHALL define a `docker` update entry for the directory that contains the API_App Dockerfile.
4. THE Dependabot_Config SHALL define a `docker-compose` update entry for `apps/api`.
5. THE Dependabot_Config SHALL define a `github-actions` update entry for `/`.
6. THE Dependabot_Config SHALL keep the weekly Saturday 08:00 Asia/Jakarta schedule and the reviewer and assignee settings of the existing wedding configuration.

### Requirement 10: Secrets and ignored files

**User Story:** As a maintainer, I want no credentials added to the merged history, so that the merge does not leak secrets.

#### Acceptance Criteria

1. THE Monorepo SHALL ignore `.env` files, `node_modules`, `dist`, `build`, `cdk.out`, and `.yarn` cache folders through `.gitignore` entries.
2. THE Monorepo SHALL keep the Yarn 4 release configuration needed for `yarn install --immutable` under version control and SHALL exclude the Yarn cache.
3. IF a `.env` file from either source repository is tracked by git, THEN THE Monorepo SHALL not include it in the merge commit and the maintainer SHALL be informed.
4. THE Monorepo SHALL keep the Web_App Parse credentials out of any new files created by this merge.

### Requirement 11: Migration verification and old repository

**User Story:** As a maintainer, I want to confirm the merge is complete before retiring the old repository, so that nothing is lost.

#### Acceptance Criteria

1. WHEN the merge finishes, THE Monorepo SHALL pass `yarn install --immutable`, the Web_App build, the Web_App tests, and the API_App build from a clean checkout.
2. WHEN the merge finishes, THE Monorepo SHALL contain every tracked file of InvitationAPI `main` under `apps/api` or `infra`, except files excluded by Requirement 10.
3. THE Monorepo SHALL include a root `README.md` section that states the InvitationAPI repository is superseded by the Monorepo.
4. IF a verification step fails, THEN THE migration process SHALL leave the original `wedding` and `InvitationAPI` repositories unchanged.
