<!-- SPDX-FileCopyrightText: 2025 Marcus Baw / Koloki Ltd -->
<!-- SPDX-License-Identifier: GPL-3.0-only -->

# Decision: TypeScript Migration (R48)

## Status

Decided: do not migrate to TypeScript now. Revisit if the codebase or contributor count grows substantially, or if a dependency forces the question.

## Context

The extension is ~10,000 lines of plain ES modules (`shared/`, `popup/`, `options/`, `background.js`), bundled with esbuild (`scripts/bundle.js`) into the `*.bundle.js` files Chrome loads, linted with ESLint's flat config, and tested with Vitest plus `jsdom`. There is no `jsconfig.json`/`tsconfig.json` and no `checkJs` usage today. Public functions in the shared modules (e.g. `shared/payload.js`, `shared/markdown.js`) already carry JSDoc `@param`/`@returns` annotations, which IDEs use for inference and hover help without any build step.

## Options Considered

1. **Full TypeScript migration** - convert all source files to `.ts`, add a `tsconfig.json`, and have esbuild (already capable of transpiling TS) strip types during bundling.
2. **Incremental TypeScript** - new files written in `.ts`, existing `.js` files converted opportunistically.
3. **JSDoc + `checkJs`** - keep `.js` files, add a `jsconfig.json` with `checkJs: true` and `strict`-equivalent flags, and let editors/CI type-check JSDoc annotations without changing the source format.
4. **Status quo** - keep JSDoc as documentation only, no type-checking step.

## Analysis

- **Build pipeline risk**: `scripts/bundle.js` and `scripts/check-versions.js`, the Playwright e2e suite, and the `s/build` pre-commit sequence in `agent-instructions.md` are all tuned for plain JS today. A migration touches every source file at once (large, low-value diff) and adds a new failure mode to a pipeline that currently has none related to types.
- **Extension-specific constraints**: the content script injected via `chrome.scripting.executeScript` and the CSP (`script-src 'self'`) already require careful handling of what ships in `*.bundle.js`. TypeScript doesn't change this boundary, but it does add a compile step between source and the files `s/lint`/`s/test` currently check directly.
- **Project size and team shape**: at ~10k lines with a single maintainer, the main value of TypeScript - catching contract mismatches across many contributors and modules - is limited. The project's actual defect surface (per `AGENTS.md`'s coverage requirement) is extraction, payload building, and Discourse API logic, which already have targeted unit tests and enforced coverage thresholds; type-checking would not have caught the kinds of bugs those tests target (malformed Discourse responses, truncation edge cases, template token handling).
- **Existing JSDoc coverage**: `shared/payload.js` and similar modules already document parameter and return types. Turning on `checkJs` (option 3) captures most of the type-safety benefit - catching wrong argument types and typos in call sites - without a file-format change, a new `tsconfig.json` build step, or touching `scripts/bundle.js`.
- **Cost of reversal**: options 1 and 2 are expensive to reverse (renamed files, changed imports, new tooling); option 3 is cheap to adopt or drop later since it changes no source files.

## Decision

Do not migrate to TypeScript at this time (options 1 and 2 rejected). The codebase is small enough, and its real risk areas are covered well enough by existing unit tests, that a migration's cost (touching every source file, adding a compile step to `s/build`, re-learning esbuild's TS transform behavior) is not justified by the benefit.

Revisit this decision if any of the following change:
- The source tree or contributor count grows significantly beyond its current size.
- A dependency (e.g. a future bundler or test runner major version) drops first-class plain-JS support.
- Cross-module contract bugs (wrong shape passed between `shared/*.js` modules) start showing up in practice, which `checkJs` or tests aren't catching.

Option 3 (JSDoc + `checkJs`) remains open as a lighter-weight follow-up if stricter type-checking is wanted later, since it requires no source-file migration.

## Consequences

- `spec/roadmap.md` records R48 as decided and removes it from the backlog, per this repository's convention of not leaving completed roadmap items checked off.
- No source, build, or lint changes are made as part of this decision.
