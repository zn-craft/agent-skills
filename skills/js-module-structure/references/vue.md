# Vue

## Directory example

```text
userCard/
├── index.ts              # export { default as UserCard } from "./userCard.vue";
│                         # export type { IUserCardProps } from "./userCard.type";
├── userCard.vue          # <script setup lang="ts"> and template, importing component styles
├── userCard.module.css   # component-only styles
├── userCard.config.ts    # module variables, runtime mappings, defaults and supporting methods
├── userCard.type.ts      # props, emits, enums and value definitions
├── userCard.mock.ts
└── userCard.test.ts
```

When reactive logic goes into its own file, use a sibling `useXx.ts` or `composables/useXx.ts`. Whether to extract the file follows the project rules.

## Points that matter

- File names are lowerCamelCase and component names UpperCamelCase: the template in `userCard.vue` writes `<UserCard />`.
- A `.vue` file is default-exported by the framework, and `index.ts` can turn it into a named export: `export { default as UserCard } from "./userCard.vue"`.
- Import `defineProps` and `defineEmits` types from `xx.type.ts`; types live there by default rather than inside the SFC.
- A composable that is already in its own file uses the `useXx.ts` name and lives beside the module or under `composables/`.
- Keep module variables, constants, mappings, defaults and supporting methods in `xx.config.ts`; add `xx.<role>.ts` only for an independent responsibility. Type and `as const` value definitions go into `xx.type.ts`.
- Component-only styles live in `xx.module.css` beside `xx.vue` and are imported by the component script. A new component does not add a `<style>` block; existing blocks follow the project until a separate migration.
- Put mocks in `xx.mock.ts` and tests in `xx.test.ts`, following the project's testing convention.
- Stores for state management (pinia, vuex) live in the module-level `store/`, not inside a component directory.
