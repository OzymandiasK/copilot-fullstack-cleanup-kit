# Frontend Guidelines (`frontend/AGENTS.md`)

Applies to Vue 3, TypeScript, Vite, Tailwind CSS, Pinia, and ECharts.

## Code Quality & Structure Standards
- **Vue 3 `<script setup lang="ts">`:** Prefer Composition API with strict TypeScript types (`defineProps<...>()`, `defineEmits<...>()`). Avoid `any` and untyped API payloads.
- **Component size & clarity:** Split oversized views into focused presentational components + pure composables (`composables/use*.ts`). Keep business formatting and calculation helpers pure and unit-testable outside `.vue` files.
- **Pinia hygiene:** Keep stores focused on state and API orchestration; avoid duplicating derived state that belongs in `computed` getters.
- **ECharts bundle hygiene:** Prefer tree-shaken `echarts/core` imports over importing the full `echarts` bundle when cleaning up charts, while preserving identical chart visuals and tooltips.
- **Preserve UI/UX:** Do not alter layout, colors, copy, table columns, filters, or interaction flows unless explicitly requested.

## Dynamic References to Protect During Dead-Code Cleanup
Never mark the following as dead without verifying runtime usage:
- `<component :is="...">` dynamic components and lazy `() => import(...)` router views.
- Global `app.component(...)` / `app.directive(...)` registrations in `src/main.ts`.
- Pinia actions/state accessed via `storeToRefs(...)` or `$patch(...)`.
- Dynamically constructed Tailwind CSS class names.
- ECharts registered renderer/component modules and Keycloak OIDC callback/silent-refresh routes.

## Required Verification Commands
```bash
npx vue-tsc --noEmit
npx eslint .
npx knip --reporter compact
npm run build
```
*(Note: Keep `eslint-plugin-vue` active — fast JS/TS linters like Oxlint do not cross-analyze Vue `<template>` bindings.)*
