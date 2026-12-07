# @p5-wrapper/common

Common types and utilities for use across `p5` wrapper libraries.

This package is the **source of truth** for the shared contracts and `p5`
instance lifecycle utilities used by every wrapper library in the
[p5-wrapper](https://github.com/p5-wrapper) organisation.

## Features

- Framework-agnostic contracts (`Sketch`, `SketchProps`, `P5CanvasInstance`,
  `Updater`, `P5CanvasProps<Props, OutputNode>`, structural ref types) that
  compile away and cost nothing at runtime
- Pure lifecycle utilities (`createP5CanvasInstance`, `updateP5CanvasInstance`,
  `removeP5CanvasInstance`) that own the imperative `p5` instance bridge, so no
  host framework ever touches `new p5()` directly
- Shared helpers (`propsAreEqual`, `logErrorBoundaryError`) and the
  `CanvasContainerClassName` constant, keeping every wrapper in agreement
- A minimal dependency surface, keeping the install small for every consumer
- ESM and CJS builds with bundled types, published to `npm` with provenance

## Installation

```bash
pnpm add @p5-wrapper/common p5
```

See [`package.json`](package.json) for the peer dependency contract, which the
consumer owns.

## Usage

Import the contracts and utilities you need from the package barrel.

```ts
import {
  createP5CanvasInstance,
  removeP5CanvasInstance,
  updateP5CanvasInstance,
  type CanvasContainerRef,
  type P5CanvasInstanceRef,
  type Sketch,
  type SketchProps
} from "@p5-wrapper/common";

const container = document.createElement("div");
const canvasContainerRef: CanvasContainerRef = { current: container };
const p5CanvasInstanceRef: P5CanvasInstanceRef<SketchProps> = { current: null };

const sketch: Sketch = (p5) => {
  p5.setup = () => p5.createCanvas(600, 400, p5.WEBGL);
  p5.draw = () => p5.background(250);
};

p5CanvasInstanceRef.current = createP5CanvasInstance(
  sketch,
  canvasContainerRef.current
);
updateP5CanvasInstance(p5CanvasInstanceRef, canvasContainerRef, sketch);
removeP5CanvasInstance(p5CanvasInstanceRef);
```

Host wrappers call the lifecycle utilities from their own lifecycle hooks. They
create on mount or when the sketch changes, call `updateWithProps` plus the
updater on props change, and remove on unmount.

## Repository layout

```
./                         # repository root
├── .agents/               # agent configuration (DotAgents protocol)
├── .github/               # CI, CD, CodeQL, Pullfrog workflows and the setup action
├── config/                # Vite library build and Vitest configuration
├── src/                   # contracts, utils, constants, and the public barrel
├── tests/                 # Vitest tests mirroring src/
├── .gitattributes         # git attributes
├── .gitignore             # git ignore rules
├── AGENTS.md              # agent-facing documentation
├── biome.json             # Biome configuration
├── CLAUDE.md              # symlink to AGENTS.md
├── LICENSE                # MIT licence
├── package.json           # pnpm manifest and scripts
├── pnpm-lock.yaml         # pnpm lockfile
├── pnpm-workspace.yaml    # pnpm workspace settings
├── README.md              # this file
└── tsconfig.json          # strict TypeScript config and path aliases
```

## Development

| Command              | Description                                    |
| -------------------- | ---------------------------------------------- |
| `pnpm format`        | Format and lint-fix all files with `Biome`     |
| `pnpm lint`          | Check formatting and lint with `Biome`         |
| `pnpm test`          | Run the `Vitest` suite                         |
| `pnpm test:coverage` | Run tests with coverage                        |
| `pnpm test:watch`    | Watch mode                                     |
| `pnpm build:library` | Type check and build the `npm` library         |
| `pnpm build`         | Clean, type check, and build the `npm` library |
| `pnpm integrate`     | `lint`, `test`, and `build` in one command     |

The usual flow is to edit, run `pnpm format`, and check with `pnpm lint`. Run
`pnpm integrate` as the final check at the end of a changeset, before opening a
pull request, to catch any CI failures early. CI runs these checks
automatically. You will need [Node.js](https://nodejs.org) and
[pnpm](https://pnpm.io). The exact versions are pinned in
[`package.json`](package.json), so run `pnpm install` first.

## Contributing

Before opening a pull request, make sure your changes pass every quality gate.

```sh
pnpm integrate
```

Pull requests are reviewed against the
[pull request template](.github/PULL_REQUEST_TEMPLATE.md) and must keep the
public API in `src/main.ts` backwards compatible. Commits follow the
[conventional commit](https://www.conventionalcommits.org) style (`feat:`,
`fix:`, `chore:`, etc.). Emoji prefixes are only used by automated pull
requests.

The `typescript` dependency pin in [`package.json`](package.json) is deliberate.
The next major (Go-based) is not yet feature compatible with the
JavaScript-based current API that the build toolchain builds on. Please do not
bump past the pinned major or widen the pin in pull requests. We wait for full
feature parity before migrating to the next major, no half measures.

### AI-assisted contributions

Contributions developed with the assistance of an AI agent are welcome, but you,
the developer, are always the ultimately responsible individual for your
contributions. AI agents cannot author or certify them. When AI assistance is
used:

- Commit with `--signoff` (`git commit -s`) so that you certify the
  [Developer Certificate of Origin](https://developercertificate.org/) for the
  work yourself
- Optionally credit the agent with an `Assisted-by: LLM` trailer in the commit
  message
- Ensure all work adheres to the [MIT licence](LICENSE)

## Documentation

Agent-facing docs for this repo live in [`AGENTS.md`](AGENTS.md) and
[`.agents/`](.agents/). The library source is in `src/` and the tests in
`tests/`.

## Licence

This repository is licensed under the [MIT licence](./LICENSE).
