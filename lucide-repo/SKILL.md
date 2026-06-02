---
name: lucide-repo
description: Use when working in or advising on the lucide-icons/lucide repository, especially tasks involving Lucide icon SVGs, icon metadata, generated package code, framework packages, build scripts, tests, docs, releases, or contribution workflows.
---

# Lucide Repo

## Overview

Use this skill to work safely in `lucide-icons/lucide`, a pnpm monorepo that generates framework icon packages from a single SVG and metadata source.

## First Checks

1. Confirm the repo root contains `pnpm-workspace.yaml`, `icons/`, `packages/`, `tools/`, and `docs/`.
2. Read `package.json` and the relevant package `package.json` before choosing commands.
3. Check for existing user changes with `git status --short` before editing.
4. If the task is about icon data, treat `icons/*.svg` and `icons/*.json` as the source of truth.

## Source Of Truth

Do not hand-edit generated per-icon package files unless the task is specifically about generation output. Icons are generated from:

- `icons/*.svg`: source SVGs.
- `icons/*.json`: metadata for contributors, tags, categories, aliases, and deprecations.
- `categories/*.json`: category metadata.
- `icon.schema.json` and `category.schema.json`: validation contracts.

For icon changes, keep SVG and JSON filenames paired. Run repository validation scripts when available.

## Common Workflows

### Adding Or Updating Icons

1. Edit the source SVG in `icons/`.
2. Add or update the matching metadata JSON in `icons/`.
3. Confirm category names exist in `categories/`.
4. Run `pnpm optimize` if SVG formatting/normalization is needed.
5. Run `pnpm checkIcons`.
6. Run the smallest relevant package test if generated output or runtime behavior is affected.

### Framework Runtime Changes

Runtime behavior lives in package `src/` files, not generated icon files. Representative locations:

- React: `packages/lucide-react/src/Icon.ts`, `createLucideIcon.ts`, `context.ts`.
- Vue: `packages/vue/src/Icon.ts`, `createLucideIcon.ts`.
- Svelte: `packages/svelte/src/Icon.svelte`.
- Preact: `packages/lucide-preact/src/`.
- Solid: `packages/lucide-solid/src/`.
- React Native: `packages/lucide-react-native/src/`.
- Angular: `packages/angular/src/`.
- Astro: `packages/astro/src/`.
- Vanilla DOM: `packages/lucide/src/lucide.ts`, `replaceElement.ts`, `createElement.ts`.

For package-specific work, prefer the root shortcut command when it exists, for example `pnpm lucide-react test` or `pnpm lucide-vue build`.

### Generator Changes

Use generator files when changing how icons are emitted across packages:

- `tools/build-icons/cli.ts`: main icon generation entrypoint.
- `tools/build-icons/building/generateIconFiles.ts`: per-icon file generation.
- `tools/build-icons/building/generateExportsFile.ts`: index/export generation.
- Package templates such as `packages/lucide-react/scripts/exportTemplate.mts`.
- `tools/build-helpers/`: shared filesystem, SVG, naming, and metadata helpers.

After generator changes, run at least one affected package `build:icons` or `test`, and broaden verification if the generator is shared.

### Docs Changes

Docs live in `docs/` and use VitePress/Nitro. For docs work, inspect `docs/package.json` and relevant scripts before running commands.

## Commands

Use commands from `package.json` and package manifests. Common commands:

- `pnpm install`
- `pnpm build`
- `pnpm test`
- `pnpm lint`
- `pnpm checkIcons`
- `pnpm optimize`
- `pnpm lucide-react build`
- `pnpm lucide-react test`
- `pnpm lucide-vue test`
- `pnpm test:font`

Prefer targeted package commands for small changes. Use root `pnpm build` or `pnpm test` only when the change has broad impact.

## Validation Expectations

Choose validation based on changed surface:

- SVG or metadata: `pnpm checkIcons`; schema validation via `pnpm lint:json` if metadata shape changed.
- SVG normalization: `pnpm optimize`, then inspect the diff.
- Runtime package code: relevant package tests, for example `pnpm lucide-react test`.
- Shared generator/helper code: at least one generated package test, plus any direct helper tests.
- Docs: docs build or dev script from `docs/package.json` when feasible.

If dependencies are unavailable, state which command should be run and why.

## Reference

For a compact map of important files and package responsibilities, read `references/repo-map.md` only when deeper orientation is needed.
