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

- **Bundling is not the bottleneck**: esbuild already transpiles its input during the existing `scripts/bundle.js` step, so switching source files to `.ts` would not add a separate compile stage there - esbuild strips types as part of the same bundle it runs today. The genuinely new piece of tooling is a dedicated *type-checking* command (e.g. `tsc --noEmit`) plus a `tsconfig.json`, since esbuild transpiles but does not type-check.
- **Linting today already targets source, not bundles**: `eslint.config.js` ignores `**/*.bundle.js`, so `s/lint` already runs against the source files directly rather than emitted output. Moving to `.ts` would mean swapping ESLint's JS parser for `@typescript-eslint/parser` on those same source files - not inserting a new step between source and what's linted.
- **Full migration (option 1) touches every file at once**: converting all ~10k lines to `.ts` in one pass is a large, low-value diff, and it's the option that genuinely costs a full-repo rename-and-retest pass across `shared/`, `popup/`, `options/`, and `background.js`.
- **Incremental migration (option 2) avoids that cost but adds ongoing friction**: leaving existing `.js` files untouched means no big-bang diff, but it leaves two source extensions, two ESLint parser configs, and `.js` modules importing from `.ts` ones (or vice versa) indefinitely, with no fixed end date for when the migration is "done". For a single-maintainer project, that permanent split is harder to justify than either finishing the migration or not starting it.
- **Extension-specific constraints**: the content script injected via `chrome.scripting.executeScript` and the CSP (`script-src 'self'`) already require careful handling of what ships in `*.bundle.js`. Neither option changes that boundary - esbuild still produces the same bundles either way.
- **Project size and team shape**: at ~10k lines with a single maintainer, the main value of TypeScript - catching contract mismatches across many contributors and modules - is limited. The project's actual defect surface (per `AGENTS.md`'s coverage requirement) is extraction, payload building, and Discourse API logic, which already have targeted unit tests and enforced coverage thresholds; type-checking would not have caught the kinds of bugs those tests target (malformed Discourse responses, truncation edge cases, template token handling).
- **Existing JSDoc coverage**: `shared/payload.js` and similar modules already document parameter and return types. Turning on `checkJs` (option 3) captures most of the type-safety benefit - catching wrong argument types and typos in call sites - without a file-format change, a new `tsconfig.json`, or a separate type-check command.
- **Cost of reversal**: options 1 and 2 both leave `.ts` files and TypeScript-aware tooling in the repo that would need to be undone; option 3 is cheap to adopt or drop later since it changes no source files.

## Decision

Do not migrate to TypeScript at this time (options 1 and 2 rejected), for different reasons: full migration (option 1) is a large, low-value diff with no corresponding gain in defect coverage given the project's size and existing tests; incremental migration (option 2) avoids that diff but trades it for an indefinite split between two source formats and parser configs, which isn't worth it for a single-maintainer codebase this size. Its real risk areas are covered well enough by existing unit tests that adding either flavor of TypeScript, plus the new `tsconfig.json` and type-check command that would make it worth doing, is not justified by the benefit.

Revisit this decision if any of the following change:
- The source tree or contributor count grows significantly beyond its current size.
- A dependency (e.g. a future bundler or test runner major version) drops first-class plain-JS support.
- Cross-module contract bugs (wrong shape passed between `shared/*.js` modules) start showing up in practice, which `checkJs` or tests aren't catching.

Option 3 (JSDoc + `checkJs`) remains open as a lighter-weight follow-up if stricter type-checking is wanted later, since it requires no source-file migration.

## Consequences

- `spec/roadmap.md` records R48 as decided and removes it from the backlog, per this repository's convention of not leaving completed roadmap items checked off.
- No source, build, or lint changes are made as part of this decision.
