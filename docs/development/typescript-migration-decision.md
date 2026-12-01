<!-- SPDX-FileCopyrightText: 2025 Marcus Baw / Koloki Ltd -->
<!-- SPDX-License-Identifier: GPL-3.0-only -->

# Decision: Keep JavaScript (R48)

Keep the extension on JavaScript ES modules. Use JSDoc to describe shared interfaces where it helps callers. Do not add a type-checking step for now.

## Rationale

esbuild can bundle TypeScript, but it does not check types. To enforce types in CI we would still need TypeScript, a project configuration, and a check such as `tsc --noEmit`. A full migration would also require changes across the source tree and to the lint configuration. An incremental migration would avoid a large initial diff but leave two source formats to maintain until it is complete.

Static checking could catch mismatched arguments or return values between modules. It would not validate JSON from a Discourse server or replace tests for extraction, templates, and truncation. For the current codebase, the benefit does not justify a source migration.

## When to revisit

Revisit if interface mismatches recur, growth makes shared interfaces harder to maintain, or the tooling no longer supports plain JavaScript well.

If static checking would help, try [`// @ts-check`](https://www.typescriptlang.org/tsconfig/#checkJs) on one shared module first. A broader `checkJs` check could run in CI without renaming `.js` files, but would still need TypeScript and a separate check command.
