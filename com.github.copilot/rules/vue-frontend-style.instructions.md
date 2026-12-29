---
description: "Vue 3, Vite, TypeScript, and Tailwind CSS style guidelines for mainvec frontend repositories."
applyTo: "**/*.{vue,ts,tsx,css}"
---

# Vue 3 + Vite + Tailwind CSS Style Guidelines

- **Vue 3 Composition API:** Use `<script setup lang="ts">` with explicit typed props (`defineProps<...>`) and emits (`defineEmits<...>`). Keep components focused and extract reusable logic into small composables (`use*.ts`).
- **Strict TypeScript:** Avoid `any`; model API and domain payloads with explicit interfaces/types and ensure `npm run type-check` (`vue-tsc --noEmit`) passes cleanly.
- **Tailwind CSS hygiene:** Prefer semantic, readable utility classes and shared design tokens/components over deeply nested custom CSS or duplicated style blocks.
- **Accessible, responsive UI:** Use semantic HTML elements, keyboard-navigable controls, and clear labels; verify layout behavior with Playwright tests where configured.
- **Dependencies & build:** Keep Vite builds clean with zero warnings where practical; ask for explicit user approval before adding any new npm package to `package.json`.
