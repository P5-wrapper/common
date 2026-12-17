---
context: search-only
createdAt: 1795841685
id: build-contract
kind: note
summary: The semver-protected build outputs, pinned entry filenames, externals, and the library build pipeline.
tags: build, vite, exports, npm, pipeline
title: Build contract and pipeline
updatedAt: 1797508800
---

# Build contract and pipeline - @p5-wrapper/common

## Build pipeline

- `pnpm build` cleans `dist`, runs `tsc` (type check), then builds the library
  (ESM + CJS via `Vite` library mode, types bundled by `vite-plugin-dts` with
  `bundleTypes`)
- `bundleTypes` requires the `@microsoft/api-extractor` dev dependency. Without
  it installed, `vite-plugin-dts` silently skips type bundling
- `package.json` `exports` maps `types` → `main.d.ts`, `import` → `main.mjs`,
  `require` → `main.cjs`. The `files` field only ships `README.md` and `dist/*`

## Pinned entry filenames

The library entry filenames are pinned in `config/vite/library.ts` (`main.mjs` /
`main.cjs`) to match the `package.json` `exports` map. The `.mjs`/`.cjs`
extensions self-describe the module format, which is required because
`"type": "module"` would otherwise treat a `.js` CJS entry as ESM and break
`require()` for Node CJS consumers (this broke the published `@p5-wrapper/react`
release 5.0.4, a historical example). If you change one side, change both in the
same commit.

## Externals

The library externals are `p5` and `microdiff`. Keep `Rollup` externals,
`TypeScript` expectations, and peer/runtime dependencies in agreement.

## Semver protection

Everything exported from `src/main.ts` is public API and semver-protected. Do
not rename, remove, or change the signature of any export without an explicit
versioning discussion. A breaking change here ripples across every sibling
package at once, so apply stricter discipline than in a single-framework
package.
