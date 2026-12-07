# @nukta/ui

Accessible React components for Nukta Solutions products, built on Radix UI, Tailwind CSS v4 and the
[`@nukta/tokens`](https://www.npmjs.com/package/@nukta/tokens) design tokens. It includes form
controls, overlays, navigation, data display, an app shell (sidebar, header, product switcher) and
billing building blocks.

Part of [Nukta UI](https://github.com/Nukta-Solutions/nukta-design).

## Install

```bash
pnpm add @nukta/ui
pnpm add -D tailwindcss @tailwindcss/postcss
```

Peer dependencies: `react` and `react-dom` 19, `tailwindcss` 4. If you use `Chart`, also run
`pnpm add recharts react-is`.

## Set up

**1. Global CSS.** Import after `tailwindcss`, and tell Tailwind where to find the component classes:

```css
/* app/globals.css */
@import "tailwindcss";
@import "@nukta/ui/styles.css";

@source "../node_modules/@nukta/ui/dist";
```

The `@source` path is relative to the CSS file. If your CSS is in `src/app/`, use
`../../node_modules/@nukta/ui/dist`.

**2. Fonts and providers.**

```tsx
// app/layout.tsx
import "@nukta/ui/fonts.css"; // Inter, self-hosted
import "./globals.css";
import { Toaster, TooltipProvider } from "@nukta/ui";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <TooltipProvider>
          {children}
          <Toaster />
        </TooltipProvider>
      </body>
    </html>
  );
}
```

**3. Use components.**

```tsx
import { Button, Card, CardContent, CardHeader, CardTitle, toast } from "@nukta/ui";

<Card>
  <CardHeader>
    <CardTitle>Welcome</CardTitle>
  </CardHeader>
  <CardContent>
    <Button onClick={() => toast.success("Saved")}>Save</Button>
  </CardContent>
</Card>;
```

## Good to know

- The package is one ESM bundle with a `"use client"` banner. In Next.js server components, don't
  import constants from it. Import components inside client components or layouts instead.
- Style with **semantic token utilities only** (`bg-primary`, `text-muted-foreground`,
  `border-border`). Tailwind's default palette is disabled. Lint with
  [`@nukta/config`](https://www.npmjs.com/package/@nukta/config) to catch hardcoded values.
- Dark mode follows the OS. Put `dark` or `light` on `<html>` to force it
  ([`next-themes`](https://github.com/pacocoursey/next-themes) with `attribute="class"` works).
- Components pass `className` and `...props` through, use `data-slot` for styling hooks and expose
  their `cva` variants. In React 19, `ref` is a normal prop.
- **Fonts:** Clash Display is not included, because its license forbids redistribution. Headings use
  Inter unless your app self-hosts Clash Display with its own `@font-face`.

## License

MIT. See [LICENSE](./LICENSE).
