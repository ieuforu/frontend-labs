**English** | [简体中文](README.zh-CN.md)

# Frontend Labs

Four standalone browser experiments covering cooperative scheduling, multi-threaded computation, variable-height virtual scrolling, and an infinite canvas.
Start from the [lab overview](https://labs.selena.ink/) and switch between experiments from the sidebar.
Each lab focuses on implementation internals, observable browser behavior, and explicit trade-offs.

![Frontend Labs overview](docs/screenshot.png)

| Lab                                               | Question explored                                                   | Start command      |
| ------------------------------------------------- | ------------------------------------------------------------------- | ------------------ |
| [Task Slicer](labs/task-slicer/README.md)         | How to slice long tasks with priority scheduling and cancellation   | `pnpm dev:task`    |
| [Thread Pool](labs/thread-pool/README.md)         | How to dispatch CPU work across Web Workers and `SharedArrayBuffer` | `pnpm dev:threads` |
| [Virtual List](labs/virtual-list/README.md)       | Full DOM vs. variable-height virtual list on identical datasets     | `pnpm dev:list`    |
| [Infinite Canvas](labs/infinite-canvas/README.md) | Spatial indexing, viewport culling, rendering, and box selection    | `pnpm dev:canvas`  |

## Getting Started

Requires Node.js 24+ and pnpm 11.25.0.

```sh
git clone https://github.com/ieuforu/frontend-labs.git
cd frontend-labs
pnpm install --frozen-lockfile
pnpm dev:task
```

Open the Vite URL printed in the terminal. Each lab keeps its own HTML entry, source code, build output, and dev script.
Run `pnpm dev:home` to work on the landing page by itself; individual dev servers only serve their own page, while cross-lab navigation requires the combined build.
You can also target any lab by its original package name:

```sh
pnpm --filter thread-pool-lab dev
pnpm --filter virtual-list-lab build
pnpm --filter task-slicer-lab preview
```

## Verification

```sh
pnpm check
```

Runs formatting checks, TypeScript checks across the home app and all four labs, regression tests, and production builds.
Build artifacts are written under `labs/*/dist`. Shared dependencies, lockfile, and base configs live at the repository root.

Tests use the built-in Node.js test runner. Thread Pool tests run real Worker threads and the actual compute code through a thin message adapter; Virtual List tests use controllable DOM / `ResizeObserver` doubles to verify state and lifecycle rather than real browser layout performance.

Virtual List also includes an in-viewport benchmark comparing a plain list against the virtualized list with bounded sizes, warmup runs, alternating passes, raw timings, and JSON environment export. The 100k-row mode stays available for virtual-list exploration. See [Virtual List notes](labs/virtual-list/README.md) for the full protocol and code guide.

## How to Measure

1. Record the browser, OS, CPU, display refresh rate, dataset size, and test mode.
2. Warm up first, run multiple passes, keep raw numbers, and compare medians plus variance.
3. Pair the numbers with Chrome DevTools Performance traces to inspect long tasks, frame times, and memory.
4. Vary input size, row heights, and viewport size, confirming correctness before comparing timings.

FPS and timing readouts shown in the UI are live observations from the current environment. This repo makes no claims of locked frame rates, zero GC, or production browser support, and intentionally omits unreproducible benchmark numbers from earlier standalone READMEs.

## Deployment

Run `pnpm build:site` to assemble the landing page and all four labs under the root `dist/` directory with unified navigation.
Thread Pool requires a secure context with Cross-Origin Isolation (`COOP` / `COEP`); Vite dev and preview set these headers automatically, and production hosts must configure them as well.

Live endpoints: [Overview](https://labs.selena.ink/),
[Virtual List](https://labs.selena.ink/virtual-list/),
[Task Slicer](https://labs.selena.ink/task-slicer/),
[Thread Pool](https://labs.selena.ink/thread-pool/).
Infinite Canvas is served at `/infinite-canvas/` in the combined site build.
See [static deployment notes](deploy/README.md) for base paths, Caddy configuration, and rollback steps.

## History

This repository consolidated four standalone repos while preserving original commit SHAs, authors, and timestamps via merge commits onto `main`. Source files were moved under `labs/`, unified under shared tooling, covered with boundary tests, and patched for known issues. See [migration notes](docs/migration.md) for original commits and verification steps.

On 2026-11-02, `infinite-canvas-core` was merged into `labs/infinite-canvas` with all 5 original commits intact, updated for container-scoped layout and input handling, and covered with regression tests for scene bounds, spatial queries, and coordinate transforms.

## License

MIT — see [LICENSE](LICENSE).
