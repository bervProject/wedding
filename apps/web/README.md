# Wedding

My special event!

Access to: https://wedding.berviantoleo.my.id

## Development

This app uses [Vite](https://vite.dev) and [Vitest](https://vitest.dev). Run these from `apps/web`, or with `yarn workspace @wedding/web <script>` from the repository root.

| Command             | Description                                          |
| ------------------- | ---------------------------------------------------- |
| `yarn start`        | Start the dev server on http://localhost:3000        |
| `yarn build`        | Type-check, then build to the `build` directory      |
| `yarn preview`      | Serve the production build locally                   |
| `yarn test`         | Run the tests once                                   |
| `yarn test:watch`   | Run the tests in watch mode                          |

## Configuration

The map needs a Google Maps API key, read from `VITE_MAP_API_KEY`.

1. Copy `.env.example` to `.env.local`.
2. Set `VITE_MAP_API_KEY=<your key>` in `.env.local`.

`.env` and `.env.local` are git-ignored. Do not commit real keys. In CI, set `VITE_MAP_API_KEY` as an environment variable on the build step.

### Security note

A Google Maps key was previously committed to this repository in `apps/web/.env`. Treat it as exposed: rotate it in the Google Cloud Console, or at least restrict it by HTTP referrer (for example `https://wedding.berviantoleo.my.id/*` and `http://localhost:3000/*`). Keys embedded in a browser bundle are public, so referrer restriction is always required.

## License

Mozilla Public License Version 2.0

---

Created with Love by Bervianto Leo Pratama
