# Type-check with tsc and the Astro content mapper

**Replace `astro check` with `tsc` (TypeScript 7.1) using `@astrojs/ts-content-mapper`, keeping TypeScript 6 available under the `typescript` name for tooling that needs the old compiler API.**

- Date: 2026-12-07
- Alternatives Considered: Keep TypeScript 6 and `astro check`; force-install TypeScript 7 alongside `@astrojs/check` (`--legacy-peer-deps`)
- Decision Made By: [Selwyn](https://github.com/Siilwyn)

## Decision

Type-check the project with `tsc --noEmit --runExternalCode` (TypeScript 7.1, the Go-native compiler) instead of `astro check`. Register Astro's content mapper (`@astrojs/ts-content-mapper`) in `tsconfig.json` so `tsc` parses and checks `.astro` files directly. Keep two TypeScript versions side by side using the alias pair recommended in the [TypeScript 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/):

- `@typescript/native` → `npm:typescript@^7.1.1-rc`: the native compiler, provides the `tsc` binary.
- `typescript` → `npm:@typescript/typescript6@^6.0.2`: the TypeScript 6 compiler API, for tooling that loads `require('typescript')` — today that is typescript-eslint (supported range `>=4.8.4 <6.1.0`, it cannot run on TypeScript 7 yet).

## Why

- `astro check` runs `@astrojs/check` on the Volar language server, which needs the TypeScript JavaScript API. TypeScript 7 is native and does not ship that API, so `@astrojs/check` peer-depends on `typescript ^5 || ^6` and cannot be installed with TypeScript 7 (the npm `ERESOLVE` failure that kept the typescript group bump in #584 red).
- Astro itself deprecates `astro check` and points TypeScript 7.1+ users at `@astrojs/ts-content-mapper` (Astro 7.3.4+ prints this when it detects TypeScript 7).
- `tsc` 7 is 8–12× faster than TypeScript 6, so the full-project check now runs in seconds.

## What changed

- `lint:astro` (`astro check`) → `lint:types` (`astro sync && tsc --noEmit --runExternalCode`). `astro check` ran `astro sync` internally before checking; `tsc` knows nothing about Astro, so the script chains it.
- `@astrojs/check` removed (dependencies); `@astrojs/ts-content-mapper` and `@typescript/native` added (devDependencies).
- `tsconfig.json`: `contentMappers` registered for `.astro`; `baseUrl` removed (a hard error in TypeScript 7 — `paths` now resolve from the project root); `types: ["node"]` added (TypeScript 7 defaults `types` to `[]`, which drops the Node globals used in `src/middleware` and `scripts/`).
- CI runs `npm run lint:types`; the `--minimumSeverity warning` flag was `astro check`-specific.
- `@astrojs/ts-plugin` stays in `tsconfig.json` for editors on the classic TypeScript language server. VS Code's dedicated TypeScript 7 extension supports content mappers natively (requires workspace trust and content-mapper permissions, see the [TypeScript 7.1 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/)).
- TypeScript 7.1 is a release candidate at the time of writing; the `^7.1.1-rc` range picks up the stable release automatically once published.
