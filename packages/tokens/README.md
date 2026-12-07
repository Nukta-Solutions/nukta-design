# @nukta/tokens

Design tokens for the Nukta Solutions design system: semantic colors (light and dark), radius, type,
shadow, z-index and motion scales. Ships as a Tailwind CSS v4 theme, CSS variables and plain JSON.

Part of [Nukta UI](https://github.com/Nukta-Solutions/nukta-design). If you build React apps, you
probably want [`@nukta/ui`](https://www.npmjs.com/package/@nukta/ui), which already includes these
tokens.

## Install

```bash
pnpm add @nukta/tokens
```

`tailwindcss` v4 is needed only if you use the Tailwind theme.

## Use with Tailwind CSS v4

```css
@import "tailwindcss";
@import "@nukta/tokens/theme.css";
```

`theme.css` replaces Tailwind's default palette (`--color-*: initial`) with semantic tokens, so use
utilities such as `bg-background`, `text-foreground`, `bg-primary text-primary-foreground`,
`border-border`, `rounded-md` and `shadow-sm`. Dark mode follows the OS by default. Put `dark` or
`light` on `<html>` to force a mode.

## Use the raw values

```ts
import tokens from "@nukta/tokens/tokens.json";
```

The package also exports the palette, semantic maps and scales from `@nukta/tokens` for tooling and
tests.

## What's inside

| Kind    | Examples                                                                                             |
| ------- | ---------------------------------------------------------------------------------------------------- |
| Color   | `background` `foreground` `surface` `muted` `border` `primary` `accent` `success` `warning` `danger` |
| Radius  | `rounded-xs` … `rounded-2xl`, `rounded-full`                                                         |
| Type    | `text-xs` … `text-5xl`, `font-sans`, `font-display`, `font-mono`                                     |
| Shadow  | `shadow-xs` … `shadow-xl`                                                                            |
| Z-index | `z-(--z-dropdown)`, `z-(--z-modal)`, `z-(--z-toast)`                                                 |
| Motion  | `duration-(--duration-fast)`, `ease-standard`, `ease-emphasized`                                     |

Every text and background pair is tested against WCAG AA contrast in both modes.

## Fonts

The `font-sans` stack uses Inter. `font-display` prefers **Clash Display** and falls back to Inter.
Clash Display is not included in any Nukta package, because its license does not allow
redistribution. Apps with their own license can self-host it with an `@font-face` rule.

## License

MIT. See [LICENSE](./LICENSE).
