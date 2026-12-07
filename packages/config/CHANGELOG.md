# @nukta-solutions/config

## 0.2.1

### Patch Changes

- 38a8c34: Add a README to each package so the npm pages show install and usage instructions.

## 0.2.0

### Minor Changes

- 5a5782d: First public release on npmjs under the `@nukta` scope (renamed from `@nukta-solutions`), MIT licensed. `@nukta/ui` no longer bundles the Clash Display font; headings fall back to Inter unless the app self-hosts Clash Display.

## 0.1.1

### Patch Changes

- 8e210ab: `nukta/no-hardcoded-design-values` no longer flags named group/peer variants such as
  `group-data-[collapsible=icon]/sidebar:hidden`. Arbitrary values with an opacity modifier, such as
  `bg-[#123]/50`, are still flagged.

## 0.1.0

### Minor Changes

- 064dad5: Initial release of Nukta UI: semantic design tokens, 18 accessible components and shared config.
