# web

Co-governed monorepo for `animated-gradient-text-starter` and `r3f-portfolio`.

## Structure

```text
web/
├── .eslintrc.json          # Root-level lint rules
├── .gitattributes          # Line endings and binary handling
├── .gitignore              # Global ignore patterns
├── .prettierrc             # Optional shared formatting
├── .editorconfig           # Optional editor consistency
├── package.json            # Workspace root scripts and dev tools
├── pnpm-workspace.yaml     # pnpm monorepo declaration
├── turbo.json              # Unified build / lint / dev pipeline
│
├── packages/
│   ├── config/             # Shared toolchain configs
│   │   ├── tsconfig.base.json
│   │   ├── eslint.base.js
│   │   └── tailwind.base.js
│   │
│   └── content/            # Shared cross-app content
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── index.ts
│           ├── types/
│           │   └── index.ts
│           └── data/
│               └── portfolio.ts
│
└── apps/
    ├── animated-gradient-text-starter/   # Next.js app
    └── r3f-portfolio/                    # Vite + R3F app
```

## Governance rules

- **Shared at root**: `.eslintrc.json`, `.gitattributes`, `.gitignore`, `.prettierrc`, `.editorconfig`.
- **Shared via `packages/config`**: `tsconfig.base.json`, `eslint.base.js`, optional `tailwind.base.js`.
- **Shared via `packages/content`**: Nav links, services, technologies, experiences, projects, testimonials.
- **Kept per app**: `package.json`, lock files, runtime configs (`next.config.js`, `vite.config.js`), app-specific styles, components, assets, and 3D/canvas logic.

## Tech stack

| Concern | Next app | R3F app |
|---|---|---|
| Framework | Next.js 15 (Pages Router) | Vite 8 + React Router |
| Language | TypeScript | JavaScript (JSX) |
| React | 18.x | 18.x |
| Tailwind | 3.x | 3.x (aligned) |
| Bundler | Next.js / webpack | Vite |
| 3D | — | React Three Fiber + Three.js |

## Scripts

Run from repository root:

```bash
# Install dependencies for all apps and packages
pnpm install

# Start Next.js app
pnpm dev:next

# Start R3F app
pnpm dev:r3f

# Build everything
pnpm build

# Lint everything
pnpm lint

# Clean generated files
pnpm clean
```

## Adding a shared package

1. Create a new directory under `packages/`.
2. Add a `package.json` with `"name": "@web/<package-name>"`.
3. Add `"@web/<package-name>": "workspace:*"` to the consuming app `package.json`.
4. Re-run `pnpm install`.

## Adding an app

1. Create a new directory under `apps/`.
2. Add its own `package.json`, entry files, and runtime config.
3. Extend `@web/config/tsconfig.base.json` for TypeScript apps.
4. Register its scripts in root `package.json` and `turbo.json`.

## Notes

- UI and CSS are intentionally **not** shared between apps. Each app keeps its own visual layer.
- `pnpm-lock.yaml` lives per app or at root depending on pnpm configuration; do not manually merge lock files.
- See [DEVNOTES.md](DEVNOTES.md) for migration history and task log.
