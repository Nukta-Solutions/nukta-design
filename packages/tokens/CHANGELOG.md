# @nukta-solutions/tokens

## 0.3.1

### Patch Changes

- 38a8c34: Add a README to each package so the npm pages show install and usage instructions.

## 0.3.0

### Minor Changes

- 5a5782d: First public release on npmjs under the `@nukta` scope (renamed from `@nukta-solutions`), MIT licensed. `@nukta/ui` no longer bundles the Clash Display font; headings fall back to Inter unless the app self-hosts Clash Display.

## 0.2.0

### Minor Changes

- 8e210ab: Add `chart-1` … `chart-5` color tokens for data series (`fill-chart-1`, `var(--color-chart-1)`),
  with distinct hues in both modes. Each is contrast-tested at 3:1 or more against backgrounds and
  surfaces (WCAG 1.4.11).
- c9d892d: Add the `warning-emphasis` color token (`text-warning-emphasis`) for warning-colored text and
  icons on light surfaces, where plain amber is too light. Also contrast-test `success` and `info`
  as text on surfaces. Both modes pass WCAG AA.

## 0.1.0

### Minor Changes

- 064dad5: Initial release of Nukta UI: semantic design tokens, 18 accessible components and shared config.
