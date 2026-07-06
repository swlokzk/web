# DEVNOTES — web monorepo

## Task 1 — Establish co-governance structure

### Plan

- Move workspace bootstrap files out of repo root and into `apps/`.
- Keep UI and CSS local to each app.
- Centralize only project-wide tooling and shared content.
- Make `r3f-portfolio` deployable as a public static site on Cloudflare Pages.
- Store shared dotfiles inside `apps/` so they apply to both app subtrees.

### Todo

- [1] Create workspace bootstrap under `apps/`
  - [1] `apps/package.json`
  - [1] `apps/pnpm-workspace.yaml`
  - [1] `apps/turbo.json`
- [1] Add shared dotfiles under `apps/`
  - [1] `apps/.gitignore`
  - [1] `apps/.gitattributes`
  - [1] `apps/.eslintrc.json`
- [1] Remove repo-root bootstrap files
  - [1] `package.json`
  - [1] `pnpm-workspace.yaml`
  - [1] `turbo.json`
- [1] Update root project files
  - [ ] `.prettierrc` (optional)
  - [ ] `.editorconfig` (optional)
- [ ] Update Next app
  - [ ] `apps/animated-gradient-text-starter/package.json`
  - [ ] `apps/animated-gradient-text-starter/tsconfig.json`
  - [ ] `apps/animated-gradient-text-starter/next.config.js`
  - [ ] `apps/animated-gradient-text-starter/tailwind.config.ts`
- [ ] Update R3F app
  - [ ] `apps/r3f-portfolio/package.json`
  - [ ] `apps/r3f-portfolio/tsconfig.json`
  - [ ] `apps/r3f-portfolio/vite.config.js`
  - [ ] `apps/r3f-portfolio/tailwind.config.cjs`
  - [ ] `apps/r3f-portfolio/src/constants/index.js`
- [ ] Cloudflare Pages readiness
  - [ ] Confirm `apps/r3f-portfolio/public/` contains all directly browsable files
  - [ ] Add SPA fallback for `BrowserRouter`
  - [ ] Verify build output is published from `apps/r3f-portfolio/dist`
- [ ] Verify
  - [ ] `pnpm install` succeeds
  - [ ] `pnpm dev:next` runs
  - [ ] `pnpm dev:r3f` runs
  - [ ] `pnpm build` succeeds for both apps

### Result

- Root documentation now reflects a non-visual shared scope.
- Cloudflare Pages deployment requirements are documented for `r3f-portfolio`.
- Shared dotfiles now live under `apps/` instead of repo root.
- Workspace bootstrap files now live under `apps/` instead of repo root.

### Impact

- Shared governance is limited to tooling and content.
- UI/CSS remain app-specific, which reduces accidental coupling.
- `r3f-portfolio` can be published as a static site with externally reachable public files.
- Shared repo rules now apply from `apps/` downward.
- The repo root is now reserved for top-level docs and system-visible files.

---

## Notes

- `pnpm-lock.yaml` is not unified; pnpm handles workspace locking automatically.
- For Cloudflare Pages, files that need stable URLs should live in `apps/r3f-portfolio/public/`.
- `BrowserRouter` needs a fallback rewrite or a switch to `HashRouter` for direct deep links.
- Workspace commands should be run from `apps/`.
