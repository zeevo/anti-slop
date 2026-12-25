# oxlint-plugin-anti-slop-extras

The [anti-slop](https://github.com/dmmulroy/anti-slop) Oxlint rules that [`@cloudflare/oxlint-config`](https://github.com/cloudflare/oxlint-config) does not cover. Use the two together.

## Rules

- `no-module-mocking`: rejects Vitest and Jest module mocks.
- `no-runtime-typeof`: rejects `typeof` narrowing, except `"undefined"` checks. Set `{ "allowInTypeGuards": true }` to allow it in type guards.
- `no-shape-in-symbol-names`: rejects `shape` in the names you declare.
- `no-unknown-parameters`: rejects `unknown` parameters, except `cause` and the subject of a type predicate.
- `require-safety-comment-for-type-assertion`: requires a `// SAFETY: <reason>` comment on type assertions, except `as const`. Set `{ "markers": [...] }` to change the marker.

`@cloudflare/oxlint-config` ships two more anti-slop rules but turns them off. The setup below turns them back on.

## Setup

Set up `@cloudflare/oxlint-config` first, then install the plugin:

```sh
pnpm add -D oxlint-plugin-anti-slop-extras
```

```ts
import cloudflare from "@cloudflare/oxlint-config";
import { defineConfig } from "oxlint";

export default defineConfig({
  extends: [cloudflare],
  env: cloudflare.env,
  ignorePatterns: cloudflare.ignorePatterns,
  jsPlugins: [{ name: "anti-slop", specifier: "oxlint-plugin-anti-slop-extras" }],
  rules: {
    "anti-slop/no-module-mocking": "error",
    "anti-slop/no-runtime-typeof": "error",
    "anti-slop/no-shape-in-symbol-names": "error",
    "anti-slop/no-unknown-parameters": "error",
    "anti-slop/require-safety-comment-for-type-assertion": "error",
    "quality/no-known-value-widening": "error",
    "quality/no-object-parameters": "error",
    "unicorn/catch-error-name": ["error", { ignore: ["^cause$"] }],
  },
});
```

Name a caught `unknown` parameter `cause`, as in `.catch((cause: unknown) => ...)`. It is the one name `no-unknown-parameters` accepts, and the `catch-error-name` option lets it through.

## Credit

The rules are by Dillon Mulroy, copied from [`dmmulroy/anti-slop@63dbb09`](https://github.com/dmmulroy/anti-slop/tree/63dbb09f73438e550a6991dc6d778f979ffbf183) under the MIT license.
