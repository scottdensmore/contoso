# Web App

Next.js web application for Contoso Outdoors.

## Paths

- App routes: `apps/web/src/app/`
- Components: `apps/web/src/components/`
- Shared web lib: `apps/web/src/lib/`

## Local development

From repository root:

```bash
make bootstrap
make setup
make dev-web
npm run setup:web
npm run dev:web
make -C apps/web setup
make -C apps/web dev
```

Run web with dependencies (db + chat) in Docker:

```bash
make dev
```

## Checks

From repository root:

```bash
make lint
make typecheck
make test-web
make quick-ci-web
make build
make prisma-generate
npm run quick-ci:web
npm run ci:web
make -C apps/web quick-ci
make -C apps/web ci
```

## Prisma

The web app schema and migrations live in `apps/web/prisma/`.

## TypeScript & ESLint Compatibility Tracking (#90)

- `apps/web/package.json` runs TypeScript 6 and 7 side-by-side (matching `travel-app`):
  - `typescript` aliases `@typescript/typescript6@^6.0.2` so `eslint-config-next@16.5.3` and its bundled `typescript-eslint` (`peerDependencies.typescript: ">=4.8.4 <6.1.0"`) continue to install and run cleanly.
  - `@typescript/native` aliases `typescript@^7.1.2` for the native Go-based TypeScript 7 compiler.
- `apps/web/tsconfig.json` targets `es2022` (TypeScript 6 deprecates and TypeScript 7 removes `es5`).
- Upstream support for TypeScript 7+ in `typescript-eslint` is tracked at `typescript-eslint#10940`. Once both `typescript-eslint` and `eslint-config-next` accept TypeScript >= 7.1, the `@typescript/typescript6` alias can be dropped.

