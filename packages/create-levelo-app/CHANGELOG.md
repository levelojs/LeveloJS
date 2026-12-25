# Changelog

## [2.2.2] - 2026-12-25

### Fixed
- Added `_gitignore` files to all templates (`vite-tsx`, `vite-jsx`, `levelo-cli-tsx`, `levelo-cli-jsx`) alongside `.gitignore` so npm/pnpm no longer strips ignore rules during publishing.
- Newly scaffolded projects now properly include a `.gitignore` file.

## 2.2.1 - 2026-11-28

### Fixed

- Update vite-plugin-levelojs to 1.1.1, fixes h is not defined in jsx templates
- Fix pnpm v12 warning, use pnpm-workspace.yaml instead of pnpm field

---

## 2.2.0 - 2026-11-28

### Added

- Add 4 templates: vite-tsx, vite-jsx, levelo-tsx, levelo-jsx
- Add Levelo CLI early preview warning
- Auto-detect package manager: npm, pnpm, yarn, bun

### Fixed

- Fix build folders (dist, output) copying into new project

---

## [2.1.4] - 2026-08-13

### Changed

- Current published template generator release (earlier historical versions prior to this release are omitted).
