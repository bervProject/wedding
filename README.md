# Wedding

My special event!
Access to: https://wedding.berviantoleo.my.id

## Repository layout

This is a Yarn workspaces monorepo.

| Path | Description |
| --- | --- |
| `apps/web` | React web app (`@wedding/web`), the wedding invitation site. |
| `apps/api` | Express + MongoDB invitation API (`@wedding/api`). |
| `infra` | AWS CDK infrastructure. It is a standalone npm project and is not a Yarn workspace. |

## Getting started

Yarn 4 is managed through corepack:

```sh
corepack enable
yarn install
```

### Root commands

```sh
yarn build        # build all workspaces
yarn test         # test all workspaces
yarn build:web    # build apps/web only
yarn build:api    # build apps/api only
yarn test:web     # test apps/web only
yarn test:api     # test apps/api only
```

## Environment files

Each workspace reads its own `.env` file. Do not commit these files or put real values in the README.

- `apps/web/.env`: `REACT_APP_MAP_API_KEY` (map API key used by the web app), plus any other `REACT_APP_*` settings the web app needs.
- `apps/api/.env`: `MONGO_CONNECTION_STRING` (MongoDB connection string), `PORT` (optional, defaults to 3000), `IMPORT_FILE` (optional CSV path for the name import, defaults to `sample.csv`).

## Docker (API)

Build the API image from the repository root, so the Yarn workspace files are in the build context:

```sh
docker build -f apps/api/Dockerfile .
```

## Infrastructure

`infra` uses npm, not Yarn. Run these from the `infra` directory:

```sh
cd infra
npm install
npm run build    # compile TypeScript
npm test         # run Jest tests
npx cdk diff     # preview changes (also: npm run cdk -- <command>)
npx cdk deploy   # deploy the stack
```

## InvitationAPI

The separate InvitationAPI repository is superseded by this repository. The API now lives in `apps/api`, and new development happens here.

## License

Mozilla Public License Version 2.0

---
Created with Love by Bervianto Leo Pratama
