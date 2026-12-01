<!-- SPDX-FileCopyrightText: 2025 Marcus Baw / Koloki Ltd -->
<!-- SPDX-License-Identifier: GPL-3.0-only -->

# Developer Documentation

These guides describe the extension as it is implemented. Start with the architecture before changing behavior, then use the focused guides for common maintenance work.

- [Architecture](development/architecture.md) - runtime entry points, clipping pipeline, storage, permissions, and trust boundaries.
- [Extending Clip Styles](development/extending-clip-styles.md) - the complete change checklist for a new clipping mode.
- [Troubleshooting](development/troubleshooting.md) - local development, browser, connection, extraction, and test diagnostics.
- [Releasing](development/releasing.md) - cutting a version, the tag-triggered pipeline, and Chrome Web Store publication.
- [TypeScript Migration Decision](development/typescript-migration-decision.md) - why the project stays on plain JS with JSDoc for now, and what would prompt revisiting it.

For product decisions and outstanding work, see [spec/README.md](../spec/README.md) and [spec/roadmap.md](../spec/roadmap.md).
