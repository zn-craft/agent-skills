# Vue component and composable types

Covers type contracts in `.vue` files and composables. Macro availability and runtime behavior follow the Vue version and component conventions; this file covers the types those contracts expose.

## Where contracts live

- Shared Props, emits, models, slots and public instance types belong in the component module's `xx.type.ts`, following the project's module structure.
- Import shared types with `import type`. Type-based macros are compiler syntax, so use the declaration form supported by the installed Vue compiler. When an older compiler cannot resolve an imported macro type, keep that declaration compatible and export the surrounding domain types.
- Reuse the Props, event, model and slot types a component library publishes. Do not recreate a looser copy from memory.
- Route params and queries arrive as strings or string arrays; validate them before narrowing to a domain union. API data still starts as `unknown` and passes through the project's type guard before it becomes a Props value.

## Props and defaults

Props are object contracts: use `interface` with the project's `I` prefix. Use a `type` union only for genuinely exclusive modes.

```ts
/* userCard.type.ts */
export interface IUserCardProps {
  title: string;
  compact?: boolean;
  tags?: string[];
}
```

```vue
<script setup lang="ts">
import type { IUserCardProps } from "./userCard.type";

withDefaults(defineProps<IUserCardProps>(), {
  compact: false,
  tags: () => [],
});
</script>
```

- Put defaults in `withDefaults`. Object and array defaults use a factory so component instances do not share one value.
- Do not add optional flags for states that cannot coexist. Express exclusive modes as a discriminated union or split the component.
- When wrapping another component, expose the inputs the wrapper actually supports instead of forwarding an unrestricted type.

## Events and models

Declare each emitted event and its arguments explicitly:

```ts
/* userCard.type.ts */
export interface IUserCardEmits {
  (event: "select", id: string): void;
  (event: "close"): void;
}
```

```vue
<script setup lang="ts">
import type { IUserCardEmits } from "./userCard.type";

defineEmits<IUserCardEmits>();
</script>
```

- An event payload is part of the public contract. Do not type `emit` or its arguments as `Function` or `any`.
- Use `defineModel<T>` when the compiler supports it and one named value has a simple read-and-update contract:

```vue
<script setup lang="ts">
const title = defineModel<string>("title", { required: true });
const open = defineModel<boolean>("open", { default: false });
</script>
```

- The generic describes the model value. Required and default rules belong in the macro options. A model with validation, transformation or several coordinated values uses explicit Props and emits instead.
- A named domain type used by a model comes from the module's `xx.type.ts`; a primitive value does not need a separate alias.
- On a compiler without `defineModel`, declare the `modelValue` Prop and its update event explicitly.

## Slots

Type the data each slot provides, not the markup it renders:

```ts
/* userCard.type.ts */
export interface IUserCardSlots {
  default(props: { label: string }): unknown;
  empty?(): unknown;
}
```

```vue
<script setup lang="ts">
import type { IUserCardSlots } from "./userCard.type";

defineSlots<IUserCardSlots>();
</script>
```

- `defineSlots` describes the caller's slot contract. Optional slots are optional members of the slot interface.
- Use `unknown` for the slot return because the component does not control the caller's rendered nodes. Do not use the slot type to move business rules into the template.
- When the compiler has no `defineSlots`, read `useSlots`; keep the public slot contract in the component's exported type.

## Template refs and exposed instances

Use the exact DOM element type, or the public instance type of a child component:

```vue
<script setup lang="ts">
import { ref } from "vue";
import UserForm from "./userForm.vue";

const inputRef = ref<HTMLInputElement | null>(null);
const formRef = ref<InstanceType<typeof UserForm> | null>(null);
</script>
```

- A DOM ref starts as `null` and uses the matching element type. Do not replace it with `HTMLElement` when the narrower type is known.
- `InstanceType<typeof Child>` describes the instance after `defineExpose`. Expose only the methods or values the parent needs.
- Use the template-ref API supported by the installed Vue version. Do not add a type assertion to force a value that may still be `null`.

## Provide and inject

`InjectionKey<T>` ties a symbol to the value type it carries:

```ts
/* currentUser.type.ts */
import type { InjectionKey, Ref } from "vue";

export type CurrentUserKey = InjectionKey<Ref<string>>;
```

```ts
/* currentUser.ts */
import type { CurrentUserKey } from "./currentUser.type";

export const currentUserKey: CurrentUserKey = Symbol("currentUser");
```

- The key's type is the value passed to `provide`, including whether it is a ref, readonly value or action object.
- An optional `inject` can return `undefined`; check it or provide an explicit default before treating it as present.
- Do not type a key as `InjectionKey<any>` to avoid describing the provided contract.

## Generic components

Use a generic when one caller-owned type constrains several Props, emits or slots:

```ts
/* genericList.type.ts */
export interface IGenericListProps<T extends string | number> {
  items: readonly T[];
  selected: T;
}

export interface IGenericListEmits<T extends string | number> {
  (event: "select", value: T): void;
}
```

```vue
<script setup lang="ts" generic="T extends string | number">
import type {
  IGenericListEmits,
  IGenericListProps,
} from "./genericList.type";

defineProps<IGenericListProps<T>>();
defineEmits<IGenericListEmits<T>>();
</script>
```

- A generic earns its place by connecting multiple contracts. A component with one concrete payload uses that concrete type.
- Keep the constraint on the generic narrow enough to describe what the component does, not the entire domain model.
- When the compiler does not support generic components, use a concrete component or a wrapper with the shared type.

## Composable inputs and results

Accept changing inputs as a value, ref or getter, and give a public composable a named result:

```ts
/* userSearch.type.ts */
import type { MaybeRefOrGetter, Ref } from "vue";

export type SearchQuery = MaybeRefOrGetter<string>;

export interface IUserSearchResult {
  rows: Ref<string[]>;
  reload: () => Promise<void>;
}
```

```ts
/* userSearch.ts */
import { ref, toValue } from "vue";
import type {
  IUserSearchResult,
  SearchQuery,
} from "./userSearch.type";

export const useUserSearch = (
  query: SearchQuery,
  load: (query: string) => Promise<string[]>,
): IUserSearchResult => {
  const rows = ref<string[]>([]);

  const reload = async () => {
    rows.value = await load(toValue(query));
  };

  return { rows, reload };
};
```

- Use the reactive-input helper supported by the installed Vue version. The type must show that callers may pass a plain value or reactive source.
- Export a named result interface when a composable returns several refs and actions. Keep private implementation details out of it.
- The exported composable function states its return type. Its parameters describe accepted inputs, not the internal variables it happens to create.
