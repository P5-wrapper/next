---
context: auto
createdAt: 1796034411
id: repo-overview
kind: note
summary: How the next adapter repository is organised, what it exports, and its build pipeline.
tags: overview, next, adapter, p5, library
title: Repo overview - @p5-wrapper/next
updatedAt: 1797508800
---

# Repo overview - @p5-wrapper/next

## What this is

A `Next.js` specific wrapper, published to `npm` as `@p5-wrapper/next`. The
entire library is one file, `src/main.tsx`, which re-exports `P5Canvas` from
`@p5-wrapper/react` via `next/dynamic` with `ssr: false`. Nothing more. The
public API is `NextReactP5Wrapper`, kept name-compatible with the v2 era.

The component skips server-side rendering because `p5` manipulates the DOM
directly and cannot run during SSR. This is what `Next.js` recommends for
browser-only libraries. All props, types, and behaviours are defined by the
`@p5-wrapper/react` peer dependency (the minimum major is declared in
`package.json`), which must be present on the consumer's side.

## Layout

- `src/main.tsx`, the library, using `next/dynamic(P5Canvas, { ssr: false })`
  forwarding all props
- `src/vite-env.d.ts` - `Vite` client types reference
- `tests/` - `Vitest` tests (`tests/components/NextReactP5Wrapper.test.tsx`,
  `tests/exports.test.tsx`) plus the `setup.ts` bootstrap
- `vite.config.ts` - library build and `Vitest` config
- `dist/` - build output, gitignored

## Build pipeline

`pnpm build` cleans `dist`, runs `tsc` (type check), then builds the library
(`dist`, ESM + CJS via `Vite` library mode, types bundled by `vite-plugin-dts`
with `bundleTypes`). The `exports` map in `package.json` points `types` at
`main.d.ts`, `import` at ESM, and `require` at CJS. The `files` field ships only
`README.md` and `dist/*`. The library externals are `react`, `react-dom`,
`next`, `next/dynamic`, and `@p5-wrapper/react`.

## Commands

- `pnpm dev` - run the `Vite` dev tooling
- `pnpm format` - `Biome` check with write
- `pnpm lint` - `Biome` check (formatting plus lint), the gate
- `pnpm test` / `pnpm test:coverage` / `pnpm test:watch` - `Vitest`
- `pnpm build` - clean, type check, and build the library
- `pnpm integrate` - lint, test, build in one command (the CI mirror)

## CI/CD

CI (`continuous-integration.yml`) runs on all pull requests to `main` and on
manual dispatch. It lints, tests with coverage (delta commented on the PR),
build, and an `npm` dry run. CI cancels in-progress runs. CD
(`continuous-deployment.yml`) runs on pushes to `main` and manual dispatch and
never cancels in-progress runs. It publishes the package to `npm` with
provenance through the `production` GitHub environment plus a matching GitHub
release. `CODEQL.yml` runs security analysis on PRs and pushes to `main`.
`pullfrog.yml` runs on manual dispatch only and hands a prompt to the `Pullfrog`
agent via OIDC. `Dependabot` runs monthly for `npm` and GitHub Actions, one
grouped pull request each, ignoring semver-major updates.
