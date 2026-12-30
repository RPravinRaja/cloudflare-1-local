# cloudflare/1-local

**Family:** Cloudflare (Tree 1 of 4)  
**Stack:** Svelte 5 + Tailwind v4 + Vite PWA + Cloudflare Workers Static Assets

## Status

| Layer                                                      | State |
| :--------------------------------------------------------- | :---: |
| Directory Scaffold                                         |  ✅   |
| Dotfiles (`.editorconfig`, `.gitattributes`, `.gitignore`) |  ✅   |
| Toolchain & App Configs                                    |  ✅   |
| Application Source                                         |  ✅   |
| Ops / CI / Deployment                                      |  ✅   |

## Prerequisites

- Bun (or Node.js LTS)
- Wrangler CLI (`wrangler`)

## Environment & Local Config Files

- `.env.example` -> copy to `.env` for local Vite/client variables
- `.dev.vars.example` -> copy to `.dev.vars` if local Worker bindings are added

## Quick Start

```powershell
# 1. Copy this blueprint into a new project folder
Copy-Item -Recurse -Path .\cloudflare\1-local -Destination ..\my-new-app
Set-Location ..\my-new-app
git init

# 2. Configure local environment templates
Copy-Item .env.example .env -ErrorAction SilentlyContinue

# 3. Install, initialize names/domain, and run
bun install
bun run init:template
bun run dev
```

## Architecture Notes

- Pure local-first static PWA served via Cloudflare Workers Static Assets.
- Zero backend database or server runtime overhead.
- Strict CSP (`style-src 'self'`, `/*.svg` isolated under `default-src 'none'; sandbox`) with neutral text-based starter UI (add your own favicon and icons in `public/`).

## Next Phase Upgrade

Upgrade to `cloudflare/2-local-sqlite` to add local SQLite WASM (`opfs-sahpool`), Crypto Worker, Drizzle, and Zod.

## License

[MIT](LICENSE) © 2026 Pravin Raja R
