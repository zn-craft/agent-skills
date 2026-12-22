# Components and communication

## Responsibility and boundaries

- Organize a component around one UI responsibility or business flow. It may contain several closely related areas and state values when they change for the same reason.
- Split when a responsibility has its own state, interaction or failure recovery, or when separating it makes the caller clearer. Line count, template depth and the number of Props are signals to inspect, not automatic thresholds.
- Reusable stateful behavior goes in a composable. Pure formatting and computation stay in ordinary functions. Reusable markup without its own behavior may be a component, but repeated markup is not enough reason by itself.
- In a single-file component, keep script, template and style concerns clear. New components use `<script setup>`; local child components may stay in the same file when only that file uses them. Existing Options API components keep their structure.
- Component-only styles live in `foo.module.css` beside `foo.vue` and are imported by the script. The examples below keep only script and template so component communication stays independent of styling.
- File names use lowerCamelCase and component identifiers use UpperCamelCase: `searchField.vue` exports `SearchField`, and templates render `<SearchField />`.

## Internal order

- A new `.vue` file places `<script setup>` before `<template>`. Styles stay in the separate CSS Module imported by the script. An existing project with a different block order keeps it.
- Start the script with imports, followed by the component contract: `defineOptions`, `defineProps`, `defineEmits`, `defineModel` and `defineSlots` where the component uses them.
- Continue with local state, derived `computed` values, actions and event handlers, then watchers and lifecycle hooks. Put `defineExpose` last because it exposes values defined above.
- Keep related work together when a component has several business concerns. The default phase order fits small components; a complex component groups the state, derived values and actions of each concern instead of scattering one feature through several distant sections.
- Actions come before watchers and lifecycle hooks that call them. This follows the dependency between code and avoids relying on declaration hoisting.
- Keep the template declarative. Complex filtering, formatting and state transitions belong in computed values or actions; simple display conditions can stay inline.
- Blank lines separate sections. Add section comments only when a boundary is not clear from the names.

The skeleton follows that order:

```vue
<!-- orderSummary.vue -->
<script setup lang="ts">
import { computed, ref } from "vue";
import styles from "./orderSummary.module.css";

const props = defineProps<{ title: string }>();
const emit = defineEmits<{
  (event: "close"): void;
}>();

const isExpanded = ref(false);
const normalizedTitle = computed(() => props.title.trim());
const toggleLabel = computed(() => (isExpanded.value ? "Collapse" : "Expand"));

const toggleExpanded = () => {
  isExpanded.value = !isExpanded.value;
};
const close = () => emit("close");
</script>

<template>
  <section :class="styles.orderSummary">
    <h2 v-text="normalizedTitle"></h2>
    <button type="button" v-text="toggleLabel" @click="toggleExpanded"></button>
    <button type="button" @click="close">Close</button>
  </section>
</template>
```

## Props, events and v-model

- Props describe the input the component genuinely needs. Pass domain values rather than raw `style` or `class` as a substitute for an API, while still allowing normal attribute fallthrough on wrappers.
- Give Props types and explicit defaults. Object and array defaults are created by a factory so separate instances do not share one object.
- A child requests a change through a declared event. Do not mutate Props or nested objects the parent still owns. An event name describes what happened, while the parent decides how to update its state.
- Use `v-model` when one named value has a clear read-and-change contract, such as an input, checked state or visible panel. Define the update behavior explicitly and avoid a second internal value that silently diverges from the prop.
- For several coordinated values or commands with different meanings, use named Props and events or a composable contract. Do not force everything through one model object with boolean flags.
- A form submit event and a field update event are different actions. Keep validation and submission outcomes visible to the owner instead of hiding a request inside an input component.

The field below updates one named value and leaves the committed query to the form owner:

```vue
<!-- searchField.vue -->
<script setup lang="ts">
defineProps<{ modelValue: string }>();
const emit = defineEmits<{
  (event: "update:modelValue", value: string): void;
}>();

const update = (event: Event) => {
  const input = event.currentTarget;
  if (!(input instanceof HTMLInputElement)) return;
  emit("update:modelValue", input.value);
};
</script>

<template>
  <label>
    Keyword
    <input :value="modelValue" type="search" @input="update" />
  </label>
</template>
```

```vue
<!-- searchForm.vue -->
<script setup lang="ts">
import { ref } from "vue";
import SearchField from "./searchField.vue";

const keyword = ref("");
const committedKeyword = ref("");
</script>

<template>
  <form @submit.prevent="committedKeyword = keyword.trim()">
    <SearchField v-model="keyword" />
    <button type="submit">Search</button>
  </form>
</template>
```

## Slots and composition

- Slots carry structured content and layout decisions. Scoped slots pass the data that the caller needs to render each item; they are not a reason to move business logic into the template.
- Use a fallback slot for an optional empty area when the component owns that placement. Do not build a large configuration object when callers mainly need to supply markup.
- Abstract behavior that has a stable meaning. Looking similar is not enough if the two areas change for different business reasons. A wrapper around a third-party component earns its place by isolating its API or adding domain meaning.
- Keep the owner of shared state above both the content and the component that displays it. Slots do not transfer ownership of the state passed through them.

## Provide and inject

- Use provide/inject when a subtree shares a capability and passing Props through every intermediate layer would add no meaning. Forms, table controllers and layout context are common examples.
- Provide a typed symbol key and a focused value: refs for readable state, functions for actions. Consumers should not depend on unrelated internals of the provider.
- A provided value can change while descendants remain mounted. Provide reactive state when consumers must follow changes, and document whether the capability is required or optional.
- Do not use injection as a hidden global store. If unrelated routes and components need the value, state ownership belongs in a store or request layer.

## Attributes and component roots

- With one root, attributes fall through to that root. With multiple roots or a deliberate wrapper, decide where attributes and listeners belong; use `inheritAttrs` and `$attrs` only to make that destination explicit.
- Do not forward every listener and attribute blindly when a component has a narrower contract. An attribute that changes visual behavior should usually become a named Prop.
- A key on a component controls whether Vue preserves its instance. Changing the key resets local state and subscriptions, so use it when that reset has a business meaning.

