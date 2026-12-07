# memory.md

## Project concept
Nukta UI: the Nukta Solutions design system (tokens, React components, ESLint/TS config, Storybook docs, two starter templates). Read `CLAUDE.md` for conventions.

## Tech stack and architecture
pnpm + Turborepo monorepo. `packages/{tokens,ui,config}`, `apps/docs` (Storybook), `templates/{starter,starter-react}`. Releases use Changesets.

## Current state
- Branch `feat/publish-npmjs` (not committed yet): packages renamed `@nukta-solutions/*` → `@nukta/*`, MIT, public on **npmjs** (provenance on), no longer on GitHub Packages.
- Clash Display removed from `@nukta/ui` (license is internal-use only). Headings fall back to Inter via the font stack in `packages/tokens/src/scales.ts`.
- Build, typecheck, lint, test pass. `npm pack --dry-run` shows no font files and a LICENSE in each package.

## Key decisions
- npm org is `nukta` (npmjs.com/settings/nukta). Scope no longer needs to match the GitHub org because GitHub Packages is no longer used.
- CI publish: `release.yml` uses the `NPM_TOKEN` repo secret (npm Automation token) + `id-token: write` for provenance.

## Conventions and gotchas
- Never bundle Clash Display in a published package.
- The old `@nukta-solutions/*` packages on GitHub Packages are abandoned; consumers must switch imports.

## Next steps (user)
1. Confirm npm org `nukta` exists. 2. Add `NPM_TOKEN` secret to the GitHub repo. 3. Review, commit, open PR; merging the "Version Packages" PR publishes.

## Last updated
2026-12-07: moved publishing to npmjs under `@nukta`, removed Clash Display.
