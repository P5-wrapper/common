---
context: search-only
createdAt: 1795841685
id: architecture
kind: note
summary: The rules that keep this package framework agnostic, plus its contract, utility, and constant layering.
tags: architecture, contracts, framework-agnostic, layering, p5
title: Framework-agnostic layering and code philosophy
updatedAt: 1797508800
---

# Framework-agnostic layering and code philosophy - @p5-wrapper/common

## Framework agnosticism

This library exists so that every P5-wrapper implementation (`React`, `Next`,
custom elements, `Angular`, `Vue`, `Stencil`, `Svelte`, or anything else) shares
one set of contracts and lifecycle utilities. The rules that protect this:

- **No framework imports, ever.** Nothing in `src/`, `tests/`, `config/`, or the
  dependency list may import or depend on `React`, `Vue`, `Angular`, `Stencil`,
  `Svelte`, `Next.js`, or any other UI framework. Violating this breaks the
  entire organisation, not just this package
- **`OutputNode` is the only renderer-bound concept.** The
  `P5CanvasProps<Props, OutputNode>` contract leaves rendering to the host:
  `React` binds `ReactNode`, `Vue` binds `VNode`, `Angular` binds its embedded
  view node types, and so on. Do not add new contract members tied to a specific
  renderer. Parameterise them through `OutputNode` or keep them structural
- **Input props are universal.** The wrapper-owned inputs (`sketch`, `updater`,
  `fallback`, `loading`, `error`, `children`) must never differ across
  implementations. If a new input prop is needed, it is added here first, and
  every wrapper adopts it through the shared contract
- **Keep types structural.** Ref contracts use plain `{ current: T | null }`
  shapes rather than host-library generics so any framework's ref type satisfies
  them without importing it

## Code philosophy

- **Functional and declarative:** the codebase is small, pure, and composable by
  design. There are no components here, only contracts and pure functions that
  take arguments and return values. Utilities never reach for globals or hidden
  state
- **Types as the public contract:** the `src/contracts/` directory is the type
  contract between this library and every wrapper in the organisation. Every
  exported type is public API via `src/main.ts`
- **One contract per file, one export per file:** contracts live in
  `src/contracts/`, one file per contract, named after the export. Utilities
  live in `src/utils/`, one file per function, named after the function.
  Constants live in `src/constants/`, one per file. Follow this pattern for
  anything new
- **No hidden dependencies:** layering is deliberate. Contracts never import
  utils. Utils import contracts only. The barrel (`src/main.ts`) imports both
  and nothing else does. Do not introduce cross-imports that muddle this
- **Imperative `p5`, declarative hosts:** `p5` instances are imperative and
  mutable by nature. The lifecycle utilities (`createP5CanvasInstance`,
  `updateP5CanvasInstance`, `removeP5CanvasInstance`) own that imperative bridge
  so no host framework ever has to touch `new p5()` directly. Keep the
  imperative patterns contained here and out of host implementations
- **No heavy dependencies:** there is no lazy-loading story here. Everything
  this package exports is in the consumer's bundle the moment it is imported.
  Any new runtime dependency must be justified against that cost
