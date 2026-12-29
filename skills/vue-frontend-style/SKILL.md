---
name: vue-frontend-style
description: "Use when writing, refactoring, or reviewing Vue 3, Vite, TypeScript, or Tailwind CSS frontend code in mainvec repositories: enforces <script setup lang=\"ts\">, strict TypeScript, small composables, Tailwind utility hygiene, and layout verification."
---

# Vue 3 + Vite + Tailwind CSS Style Guidelines

Apply these conventions whenever writing or reviewing `.vue`, `.ts`, `.tsx`, or `.css` frontend files:

- **Vue 3 Composition API:** Use `<script setup lang="ts">` with typed `defineProps<...>()` and `defineEmits<...>()`. Keep components focused and extract shared state/logic into small `use*.ts` composables.
- **Strict TypeScript:** Avoid `any`; type API/domain contracts explicitly and verify `npm run type-check` passes cleanly.
- **Tailwind CSS hygiene:** Prefer clear utility classes and shared components/tokens over ad-hoc CSS overrides or duplicated class blobs.
- **Accessible, responsive UI:** Use semantic HTML, proper ARIA/labels, and keyboard accessibility; run unit tests and Playwright layout tests where configured.
- **Dependencies:** Obtain explicit user approval before adding any new package to `package.json`.
