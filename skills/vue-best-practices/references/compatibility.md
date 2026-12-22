# Vue 3 version differences

Check the installed `vue` package and the compiler used by the build before choosing a syntax. A range in `package.json` is not proof that every developer and CI runner resolved the same version. The project's existing compiler plugin and framework wrapper can also lag behind Vue itself.

## Features used in this skill

| Capability | Available in | Use in an older project |
|---|---|---|
| Stable `<script setup>` | Vue 3.2 and later | Use the project's supported setup form or Composition API in `setup()`. |
| Generic components, `defineOptions`, `defineSlots` | Vue 3.3 and later | Use runtime declarations, wrapper components or the existing type pattern. |
| Stable `defineModel` | Vue 3.4 and later | Declare the model Prop and its update event explicitly. |
| Stable reactive Props destructuring | Vue 3.5 and later | Read `props.field`, or use `toRefs`/`toRef` where appropriate. |
| `useId` and `useTemplateRef` | Vue 3.5 and later | Use deterministic application ids and a matching template ref variable or function ref. |

This table covers features that change everyday Vue code. It is not a complete release history. Check the official release notes before using an API outside these rows.

On Vue 3.4 or later, the model contract stays in one macro:

```vue
<script setup lang="ts">
const model = defineModel<string>({ required: true });
</script>
```

## How to choose

- Write the simplest form supported by the project's minimum Vue version. A developer machine with a newer package can compile code that another supported environment cannot.
- Do not add compatibility branches for versions the project does not support. Set the minimum version in the project's dependency policy and write for that baseline.
- New projects may use the current stable Vue 3 version when the router, store, component library and build tools support it. Existing projects keep their version until an upgrade is a deliberate task.
- Options API remains supported in Vue 3. Use Composition API for new shared logic and components when that is the project's direction, but do not rewrite working Options API components during an unrelated change.
- TypeScript support in macros is also a compiler concern. If an imported type or complex generic works in one editor but fails in the build, follow the compiler version and type-checking setup already configured by the project.

## Upgrade boundaries

A Vue upgrade can change compiler output, reactivity behavior, TypeScript support and ecosystem compatibility together. Treat the Vue version, compiler, router, store and component library as one supported set. Do not raise only one package to gain a macro that the rest of the stack cannot support.
