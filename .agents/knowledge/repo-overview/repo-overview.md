---
context: auto
createdAt: 1795841685
id: repo-overview
kind: note
summary: How the common package repository is organised, its contract and utility layering, and its build pipeline.
tags: overview, shared, contracts, utilities, p5, library
title: Repo overview - @p5-wrapper/common
updatedAt: 1797508800
---

# Repo overview - @p5-wrapper/common

## What this is

Shared contracts and utilities for the P5-wrapper organisation, published to
`npm` as `@p5-wrapper/common`. It is the framework-agnostic source of truth from
which every wrapper library draws its `p5` instance types, props contracts,
lifecycle utilities, and shared constants. The library is library-only. No demo
application, no dev server, the build produces the `npm` package alone.

Everything assumes `p5` instance mode (not global mode). The lifecycle utilities
own the imperative `p5` instance lifecycle, so no host framework ever touches
`new p5()` directly.

## Layout

- `src/main.ts` - public API barrel, the library entry point
- `src/contracts/` - public-facing types, one contract per file, framework
  agnostic
- `src/utils/` - pure functions, one function per file
- `src/constants/` - exported constants, one per file
- `tests/` - `Vitest` tests mirroring the `src/` structure (`tests/constants/`,
  `tests/utils/`), plus the `setup.ts` bootstrap
- `config/vite/` - `Vite` config composing common settings with the library
  build and `Vitest` config
- `dist/` - build output, gitignored

## Layering

```
src/main.ts (public API barrel)
  ├── contracts/  types, one per file, framework agnostic
  │     p5 → SketchProps → Sketch → P5CanvasInstance → Updater
  │       → P5CanvasProps<Props, OutputNode>
  │     CanvasContainer → CanvasContainerRef (structural refs)
  │     P5CanvasInstanceRef (structural ref)
  └── utils/      pure functions, one per file
        createP5CanvasInstance → updateP5CanvasInstance
        → removeP5CanvasInstance, propsAreEqual, logErrorBoundaryError
```

Contracts are consumed by host wrappers at the type level and compile away
entirely. Utils are the imperative `p5` bridge, pure functions a host calls from
its own lifecycle hooks. Constants are shared values host wrappers must keep in
agreement (currently the canvas container CSS class). Contracts never import
utils. Utils import contracts only. The barrel imports both and nothing else
does.

## Public API

Everything exported from `src/main.ts` is public API and semver-protected:

- `CanvasContainerClassName` - CSS class of the container div
  (`"canvas-container"`)
- Types: `p5`, `CanvasContainer`, `CanvasContainerRef`, `P5CanvasInstance`,
  `P5CanvasInstanceRef`, `P5CanvasProps`, `Sketch`, `SketchProps`, `Updater`
- Utils: `createP5CanvasInstance`, `logErrorBoundaryError`, `propsAreEqual`,
  `removeP5CanvasInstance`, `updateP5CanvasInstance`

Generic defaults flow through `SketchProps` - the chain is `Sketch<Props>` →
`P5CanvasInstance<Props>` → `Updater<Props>` →
`P5CanvasProps<Props, OutputNode>`.

## Build pipeline

`pnpm build` cleans `dist`, runs `tsc` (type check), then builds the library
(ESM + CJS via `Vite` library mode, types bundled by `vite-plugin-dts` with
`bundleTypes`, which requires the `@microsoft/api-extractor` dev dependency.
Without it installed, `vite-plugin-dts` silently skips type bundling). The
`exports` map in `package.json` points `types` at `main.d.ts`, `import` at
`main.mjs`, and `require` at `main.cjs`. The `files` field ships only
`README.md` and `dist/*`. The library externals are `p5` and `microdiff`.

## Commands

- `pnpm format` - `Biome` check with write
- `pnpm lint` - `Biome` check (formatting plus lint), the gate
- `pnpm test` / `pnpm test:coverage` / `pnpm test:watch` - `Vitest`
- `pnpm build:library` - type check plus library build
- `pnpm build` - clean and build the library
- `pnpm integrate` - lint, test, build in one command (the CI mirror)

## CI/CD

CI (`continuous-integration.yml`) runs on all pull requests to `main` and on
manual dispatch: lint, test with coverage (delta commented on the PR), build,
and an `npm` dry run. CI cancels in-progress runs. CD
(`continuous-deployment.yml`) runs on pushes to `main` and manual dispatch and
never cancels in-progress runs. It publishes the package to `npm` with
provenance plus a matching GitHub release. `CODEQL.yml` runs security analysis
on PRs and pushes to `main`. `pullfrog.yml` runs on manual dispatch only and
hands a prompt to the `Pullfrog` agent via OIDC. `Dependabot` runs monthly for
`npm` and GitHub Actions, one grouped pull request each, ignoring semver-major
updates.
