# Lucide Repo Map

## Root

- `package.json`: root pnpm scripts and engine/package manager pins.
- `pnpm-workspace.yaml`: workspace membership for `packages/*`, `tools/*`, and `docs`.
- `icons/`: source SVG icons and icon metadata JSON.
- `categories/`: category metadata JSON.
- `icon.schema.json`: required shape for icon metadata.
- `category.schema.json`: required shape for category metadata.
- `scripts/`: maintenance scripts for SVG optimization, metadata checks, changelog, contributors, aliases, and renames.

## Internal Tools

- `tools/build-icons`: generates framework/package icon modules from SVGs and metadata.
- `tools/build-helpers`: shared file, naming, SVG, metadata, and utility helpers.
- `tools/build-font`: builds icon font artifacts for static distribution.
- `tools/rollup-plugins`: shared Rollup plugin setup for packages.

## Package Groups

- `packages/lucide`: vanilla browser DOM package. Replaces elements with SVG icons.
- `packages/lucide-react`: React package. Has dynamic imports and Next-compatible `"use client"` handling.
- `packages/vue`: Vue package.
- `packages/svelte`: Svelte package.
- `packages/lucide-preact`: Preact package.
- `packages/lucide-solid`: Solid package.
- `packages/lucide-react-native`: React Native package.
- `packages/angular`: Angular package.
- `packages/astro`: Astro package.
- `packages/lucide-static`: static SVG/font package.
- `packages/icons`: lower-level icon utilities/data package.
- `packages/shared`: shared runtime utilities such as class merging, casing, and accessibility checks.

## Icon Generation Flow

1. `tools/build-icons/cli.ts` reads `icons/*.svg`.
2. SVGs are parsed into icon node data.
3. `icons/*.json` metadata is loaded.
4. A package-specific template renders each icon module.
5. `generateIconFiles.ts` writes per-icon files into the package source/build area.
6. `generateExportsFile.ts` writes the package icon export index.
7. Optional alias and dynamic-import files are generated depending on package flags.
8. Rollup or package-specific build tooling emits distribution files.

## Typical File Targets

- Add/edit an icon: `icons/<name>.svg` and `icons/<name>.json`.
- Fix icon metadata: `icons/<name>.json`, `icon.schema.json` only if the schema itself must change.
- Add/edit category: `categories/<name>.json`, and possibly `icon.schema.json` enum list.
- Change React icon behavior: `packages/lucide-react/src/Icon.ts` or `createLucideIcon.ts`.
- Change vanilla DOM replacement behavior: `packages/lucide/src/lucide.ts` or `replaceElement.ts`.
- Change generated React icon file shape: `packages/lucide-react/scripts/exportTemplate.mts`.
- Change all package generation behavior: `tools/build-icons`.
- Change docs pages: `docs/*.md`, `docs/guide/`, `docs/contribute/`, or `docs/.vitepress/`.

## Pitfalls

- Generated icon modules can be overwritten by build scripts.
- Metadata category names must match existing categories.
- Alias and deprecation fields must satisfy `icon.schema.json`.
- Package versions in source manifests may be placeholders; release workflows set publish versions.
- Broad generator changes can affect every framework package even when a local diff looks small.
