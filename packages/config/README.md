# @nukta/config

Shared TypeScript, ESLint and Prettier configuration for Nukta projects, including the
`nukta/no-hardcoded-design-values` lint rule that keeps apps on semantic design tokens.

Part of [Nukta UI](https://github.com/Nukta-Solutions/nukta-design).

## Install

```bash
pnpm add -D @nukta/config eslint prettier typescript
```

Peer dependencies: `eslint` 9, `prettier` 3 and `typescript` (>=5.5 <6.1).

## ESLint (flat config)

```js
// eslint.config.js
import next from "@nukta/config/eslint/next"; // or /eslint/react, /eslint/base
export default next;
```

| Entry                         | For                                                           |
| ----------------------------- | ------------------------------------------------------------- |
| `@nukta/config/eslint/base`   | Any TypeScript or JavaScript project                          |
| `@nukta/config/eslint/react`  | React code. Adds hooks, a11y and the Nukta design-system rule |
| `@nukta/config/eslint/next`   | Next.js apps. Builds on the React config                      |
| `@nukta/config/eslint/plugin` | The `nukta` plugin alone, if you compose your own config      |

### `nukta/no-hardcoded-design-values`

Warns about hex, `rgb()` and `oklch()` colors and arbitrary Tailwind values such as `bg-[#123456]`
or `p-[13px]`. Use semantic token utilities from `@nukta/tokens` instead.

## TypeScript

```json
{
  "extends": "@nukta/config/tsconfig/nextjs.json"
}
```

Available presets: `tsconfig/base.json`, `tsconfig/react-library.json` and `tsconfig/nextjs.json`.

## Prettier

```js
// prettier.config.js
export { default } from "@nukta/config/prettier";
```

It uses 100 columns, double quotes and trailing commas, and sorts Tailwind classes (including inside
`cn()` and `cva()`). `prettier-plugin-tailwindcss` is installed with this package.

## License

MIT. See [LICENSE](./LICENSE).
