# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-31

### Added

- Initial public MIT-licensed release of the `cloudflare/1-local` Svelte 5 + Tailwind CSS v4 + Vite 8 + `vite-plugin-pwa` starter template.
- Neutral, text-based responsive shell (`SideNav`, auto-hiding top header with `OverflowPillBar`, `CommandPalette`, `ConfirmDialog`, `ShortcutsDialog`, `Toaster`, and `PwaStatusBadge`) with keyboard shortcuts and skip-to-content accessibility.
- Theme and design-token system (`theme-boot.js`, `theme-init.ts`, `color-tokens.ts`, `ThemeToggle`, `ColorCustomizer`) with 11 editable tokens, light/dark/system sync, APCA/WCAG contrast checks, and print styles.
- Local-first `localStorage` workspace scratchpad, scroll-position memory (50-entry LRU), and allowlisted 6-key JSON export/import/reset with atomic validation and rollback (`backup.ts`).
- Strict CSP (`style-src 'self'`, `worker-src 'self'`, `manifest-src 'self'`, isolated `/*.svg` sandbox), 1-year HSTS (`max-age=31536000`), and CORP headers in `public/_headers` and `sandbox-demos/example-app/_headers` for Cloudflare Workers Static Assets (`wrangler.jsonc`).
- Interactive template initializer (`scripts/init-template.ts`) with name, slug, domain, email, license copyright, and sidebar monogram updates.
- Unit tests (Vitest), Playwright E2E specs, Biome, `svelte-check`, Knip, `markdownlint-cli2`, Git hooks, Dependabot, and GitHub Actions CI/CD workflows.
