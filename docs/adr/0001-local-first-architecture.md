# 0001: Local-First Static PWA Architecture

- **Status:** Accepted
- **Date:** 2026-12-26

## Context

This repository (`cloudflare/1-local`, Tree 1 of 4) serves as a reusable blueprint for lightweight web apps that require offline reliability, instant startup, minimal hosting cost, and strict privacy guarantees without running a backend server or cloud database.

## Decision

1. **Static Asset Delivery:** Deploy as a Svelte 5 Single Page Application on Cloudflare Workers Static Assets (`not_found_handling: "single-page-application"`) with zero Worker runtime compute by default.
2. **Local-Only Persistence:** Store all user preferences, custom design tokens, quick-navigation layouts, scroll offsets, and workspace notes exclusively in `localStorage` under an explicit 6-key allowlist managed by `src/client/shared/storage/backup.ts` with atomic JSON export, validation, and restore.
3. **Strict Content Security Policy:** Serve HTML under `style-src 'self'` (zero `'unsafe-inline'`), `worker-src 'self'`, and `manifest-src 'self'`, isolate `/*.svg` under `default-src 'none'; sandbox`, and avoid `{@html}`, `innerHTML`, `eval`, or runtime `<style>` injection in favor of CSSOM.
4. **Minimal Motion:** Keep resting UI free of idle animations, using minimal reduced-motion-safe shell transitions in `src/client/app.css`.
5. **Privacy-First Diagnostics & Analytics:** Store diagnostic errors strictly in an in-memory 50-event ring buffer, load optional cookie-free Cloudflare Web Analytics only in production, and disable both automatically when Global Privacy Control or Do Not Track is enabled.
6. **Modern Baseline:** Target Chrome 123+, Edge 123+, Firefox 121+, and Safari 17.5+ (enforced in `vite.config.ts`) so CSS `light-dark()`, `color-mix()`, and `:has()` work natively with zero polyfill overhead.

## Consequences

- **Positive:** Near-zero hosting cost, instant offline-ready PWA startup, minimal attack surface, and straightforward upgrade path to `cloudflare/2-local-sqlite` when local relational storage or encryption is needed.
- **Trade-offs:** Browser `localStorage` is subject to per-origin quotas (~5 MB) and device-local clearing, which is mitigated through live storage usage warnings and portable JSON backup export/import in Settings.
