# Nukta Starter

A Next.js (App Router) app pre-wired with [Nukta UI](https://github.com/Nukta-Solutions/nukta-design):
layout shell, light/dark theme, toasts and example pages.

## Getting started

1. Install and run:

   ```bash
   pnpm install
   pnpm dev
   ```

2. Make it yours:
   - Rename the product in `lib/site.ts` and `package.json`.
   - Replace `components/logo.tsx`.
   - Delete the example pages under `app/(app)/` you don't need.

## How Nukta UI is wired

| File               | What it does                                                             |
| ------------------ | ------------------------------------------------------------------------ |
| `app/globals.css`  | Imports Tailwind, then `@nukta/ui/styles.css`, plus `@source`  |
| `app/layout.tsx`   | Imports `@nukta/ui/fonts.css`, adds Theme, Tooltip and Toaster |
| `eslint.config.js` | Uses `@nukta/config`, which flags hardcoded colors             |

Use semantic tokens only (`bg-primary`, `text-muted-foreground`, `border-border`...). Tailwind's
default palette is disabled on purpose.
