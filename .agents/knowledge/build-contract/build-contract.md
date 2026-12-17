---
context: search-only
createdAt: 1796034411
id: build-contract
kind: note
summary: The semver-protected build outputs, pinned entry filenames, externals, and the library build pipeline.
tags: build, vite, exports, npm, pipeline
title: Build contract and pipeline
updatedAt: 1797508800
---

# Build contract and pipeline - @p5-wrapper/next

## Build pipeline

- `pnpm build` cleans `dist`, runs `tsc` (type check), then builds the library
  (`dist`, ESM + CJS via `Vite` library mode, types bundled by `vite-plugin-dts`
  with `bundleTypes`)
- `package.json` `exports` maps `types` → `main.d.ts`, `import` → ESM, `require`
  → CJS. The `files` field only ships `README.md` and `dist/*`

## Pinned entry filenames

The library entry filenames are pinned in `vite.config.ts` (`main.mjs` /
`main.cjs`) to match the `package.json` `exports` map. The `.mjs`/`.cjs`
extensions self-describe the module format, which is required because
`"type": "module"` would otherwise treat a `.js` CJS entry as ESM and break
`require()` for Node CJS consumers (this was broken in the published
`@p5-wrapper/react` and its predecessors). If you change one side, change both
in the same commit.

## Externals

The library externals are `react`, `react-dom`, `next`, `next/dynamic`, and
`@p5-wrapper/react`. Keep `Rollup` externals, `TypeScript` expectations, and
peer dependencies in agreement.

## Semver protection

Everything exported from `src/main.tsx` is public API and semver-protected. The
protected surface is the `NextReactP5Wrapper` component. Do not rename, remove,
or change its signature without an explicit versioning discussion.
