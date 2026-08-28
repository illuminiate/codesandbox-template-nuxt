# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A Nuxt 2 (Vue 2) project bootstrapped from `create-nuxt-app`, configured as a CodeSandbox Projects template (`target: 'static'` in `nuxt.config.js`). It uses the classic Nuxt directory-based structure with TypeScript support enabled via `@nuxt/typescript-build`, though components/pages are plain `.vue` files with optional `lang="ts"` script blocks.

## Commands

Package manager: `yarn` (has `yarn.lock`).

- `yarn dev` — start the Nuxt dev server
- `yarn build` — production build
- `yarn start` — run the production build
- `yarn generate` — static site generation
- `yarn test` — run Jest test suite
- `npx jest test/NuxtLogo.spec.js` — run a single test file
- `yarn lint:js` — ESLint on `.js`/`.ts`/`.vue` files
- `yarn lint:prettier` — Prettier check (no writes)
- `yarn lint` — runs both lint:js and lint:prettier
- `yarn lintfix` — auto-fixes Prettier formatting and ESLint issues

## Architecture

Nuxt's file-based conventions drive routing and structure — there is no central router or app entry file to read:

- `pages/` — file-based routing; `pages/index.vue` currently just renders the `<Tutorial />` component.
- `components/` — auto-imported (via `components: true` in `nuxt.config.js`), so components are used in templates without explicit `import` statements.
- `store/` — Vuex store directory. Currently empty (only a README); adding any file here auto-activates the Vuex store module per Nuxt convention.
- `static/` — served as-is at the site root.
- `nuxt.config.js` — central config: modules (`@nuxtjs/axios`), buildModules (`@nuxt/typescript-build`), head/meta defaults, and axios `baseURL: '/'` (deliberately relative to avoid hardcoding `localhost:3000`, per an axios-module workaround noted inline).

### Testing

Jest is configured (`jest.config.js`) with `@vue/test-utils` for component tests:
- Test environment: `jsdom`
- Path aliases `@/` and `~/` map to the repo root (matching `tsconfig.json`)
- Coverage is collected from `components/**/*.vue` and `pages/**/*.vue`
- `.vue` files transform via `vue-jest`, `.ts` via `ts-jest`, `.js` via `babel-jest`
- Tests live in `test/`, e.g. `test/NuxtLogo.spec.js` mounts `components/NuxtLogo.vue` with `mount()` from `@vue/test-utils`

### TypeScript

TypeScript is enabled for build tooling and type-checking (`tsconfig.json`, strict mode) but is not required per-file — plain `.js`/`.vue` is fine. `@nuxt/types` and `@nuxtjs/axios` types are included globally.
