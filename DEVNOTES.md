# DEVNOTES — web monorepo

## Task 1 — Establish co-governance structure

### Plan

- Convert `web/` from a flat `apps/` folder into a pnpm workspace monorepo.
- Move shared toolchain configs into `packages/config/`.
- Move shared cross-app content into `packages/content/`.
- Keep UI and CSS per app; do not share visual components.
- Unify root-level project files: `.eslintrc.json`, `.gitattributes`, `.gitignore`, optional `.prettierrc` / `.editorconfig`.

### Todo

- [ ] Create root workspace files
  - [ ] `package.json`
  - [ ] `pnpm-workspace.yaml`
  - [ ] `turbo.json`
- [ ] Create `packages/config/`
  - [ ] `packages/config/package.json`
  - [ ] `packages/config/tsconfig.base.json`
  - [ ] `packages/config/eslint.base.js`
  - [ ] `packages/config/tailwind.base.js` (optional)
- [ ] Create `packages/content/`
  - [ ] `packages/content/package.json`
  - [ ] `packages/content/tsconfig.json`
  - [ ] `packages/content/src/types/index.ts`
  - [ ] `packages/content/src/data/portfolio.ts`
  - [ ] `packages/content/src/index.ts`
- [ ] Update root project files
  - [ ] `.eslintrc.json`
  - [ ] `.gitattributes`
  - [ ] `.gitignore`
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
- [ ] Verify
  - [ ] `pnpm install` succeeds
  - [ ] `pnpm dev:next` runs
  - [ ] `pnpm dev:r3f` runs
  - [ ] `pnpm build` succeeds for both apps

### Result

- Pending.

### Impact

- Single source of truth for project-level config and shared content.
- Each app keeps its own framework, bundler, and visual layer.
- Future content updates only need to change `packages/content/`.

---

## Notes

- UI/CSS are intentionally kept per app per user request.
- `pnpm-lock.yaml` is not unified; pnpm handles workspace locking automatically.
- R3F app currently uses JavaScript; TypeScript migration is out of scope for this task.
