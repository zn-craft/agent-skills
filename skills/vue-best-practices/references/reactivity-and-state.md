# Reactivity and state

## Decide who owns the value

- Local interaction such as an expanded panel, active tab or unfinished input belongs in the component that uses it.
- Siblings that share state look for their nearest common owner first. A store is not justified merely because several components read the value.
- Filters, pagination and the identifier of a detail view are shareable and restorable through the URL. Derive the request and displayed rows from the route unless the user is editing a separate draft.
- A store owns domain state shared across routes or distant components. Server data remains with the request cache unless client code changes it, stores an offline copy or needs a domain workflow that the request layer cannot express.
- `provide` and `inject` fit a capability shared by a subtree, such as a form context or table controller. A symbol key avoids collisions. Provide refs or explicit actions rather than a mutable bag that every consumer edits.
- Lists usually store stable ids for selection and derive selected objects from current rows. A select-all control states whether it means visible rows, the current page or every matching server record. An editing draft stores a snapshot, so its behavior during refresh and pagination is explicit.
- Mutually exclusive flows may use one status value such as `idle | loading | success | error` instead of several booleans that can contradict each other.
- Do not copy Props into local state just to rename them. A draft, initial-value snapshot or intentionally uncontrolled component should say that it holds an independent copy.

## Choose the reactive shape

- `ref` is the default for local state. It works for primitives, arrays, objects and values that are reassigned as a whole.
- `reactive` fits an object whose properties form one unit and are normally updated by property. Return the whole object or use `toRefs` when a consumer needs independent reactive bindings.
- Destructuring a reactive object or a Pinia store can disconnect the local binding from the source. Use the project's supported reactive destructuring or the dedicated helper, such as `toRefs` and `storeToRefs`. Compiler behavior for Props destructuring depends on the Vue version.
- Props are owned by the caller. Passing a nested object does not make it safe for the child to edit. Ask the owner through an event or action instead.
- Vue state can be updated directly. Create a new object when replacement is the intended operation; do not copy every nested object to imitate React.
- `readonly` communicates that consumers must not edit a reactive source. It does not replace ownership rules, and it is not a security boundary.

## Derived state and updates

- `computed` holds a pure calculation from reactive sources. Reading it does not create another source to synchronize, and the result is cached until a dependency changes.
- Do not keep a second ref or reactive field equal to a computed result. If filtering, formatting or combining inputs can produce the value, compute it where it is displayed.
- Keep side effects out of computed getters. A calculation that writes state, starts a request or mutates a list is an action or watcher, not derived state.
- A computed result should not be mutated by callers. Copy it before an intentional local sort, edit or append, or keep the editable data in its own source.
- Use actions for explicit transitions and invariants. A Pinia action may update several fields and coordinate async work; a component event handler is enough for local state that no other module owns.

The visible list is derived from its inputs:

```vue
<script setup lang="ts">
import { computed, ref } from "vue";

const users = ref([{ name: "Ada" }]);
const keyword = ref("");

const visibleUsers = computed(() =>
  users.value.filter((user) => user.name.includes(keyword.value)),
);
</script>
```

## Stores, routes and lifetimes

- Pinia getters stay derived and actions own changes. Components read through the store or `storeToRefs`, and async actions leave the UI in a defined success or failure state.
- Keep route-derived values tied to the route. Updating a filter should change the URL or route state, then let the view derive its query from it. Copy into local state only for a draft with different lifetime.
- A store or reactive module is shared for the life of the JavaScript context. That is useful for an intentional application singleton and unsafe for per-user data during SSR. Create request-scoped state on each server request.
- Do not clear a store only because a component unmounts if another route still needs the data. Define the data's lifetime and owner before deciding when it resets.

## A check before adding state

Ask what event changes the value, who must read it, how long it must live and whether it can be computed or represented by the URL. If those answers are clear, the smallest owner usually follows.
