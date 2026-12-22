# Rendering and interaction performance

## Find the cost first

Reproduce the slow interaction, then use the browser Performance panel to separate scripting, layout and paint. Use the Network panel for wait time and the project's Vue inspection tools to find components that update repeatedly. A slow request is not fixed by a rendering optimization.

Vue already tracks the dependencies of each reactive read and updates affected bindings. The compiler also hoists stable static content and records patch intent. Manual controls should reduce work that remains after those mechanisms are understood.

## Start with state and data shape

- Put interaction state close to the components that read it. A value held by a large page can make unrelated siblings participate in the same update even when their Props did not change.
- Keep large collections as lists of stable records. Updating one row by replacing only that record limits which references change; copying the entire collection and every nested object is unnecessary with Vue reactivity.
- Use `computed` for repeated derived work. A method called from the template runs whenever the template renders, while a computed value can reuse a result until a dependency changes.
- Separate heavy derived data from every keystroke when the input and result have different urgency. Debounce is an interaction decision; it is not required for every input.
- Keep expensive configuration that does not depend on reactive state at module scope. Work needed only by a click or export stays in that action rather than running during rendering.

## Lists and component instances

- Give list items a stable, unique key derived from identity. Index keys cause the wrong DOM node or component instance to be reused when items are inserted, removed or reordered.
- A key on a component controls instance identity. Preserve it when drafts and subscriptions should survive; change it deliberately when the business operation means reset the component.
- Pagination, filtering on the server and deliberate windowing reduce rendered work before a virtual list is needed. A virtual list changes accessibility, focus, measurement and draft preservation, so verify those behaviors when adopting one.
- Do not wrap every row in a memoization boundary. First find whether the list is too large, the row renderer is expensive or unrelated state triggers it.

## Reactivity depth and external objects

- `ref` and `reactive` are deep by default. Deep conversion is convenient for ordinary application data and expensive for a large immutable payload or an object with a large internal graph.
- `shallowRef` tracks assignment to `.value`, not nested mutation. Use it for a large immutable value that is replaced as a whole or for a third-party instance whose internals Vue should not proxy. Changing a nested field without replacing the ref will not update the interface.
- `shallowReactive` tracks only root properties. Use it when consumers observe top-level fields and nested values are intentionally stable.
- `markRaw` permanently opts an object out of reactive conversion. It fits a value Vue never needs to observe. A mutable third-party instance often fits `shallowRef` better because assignment still updates the binding.
- Do not wrap every external class or large response in these APIs by habit. They remove updates when nested data really is observed, and they change object identity seen by third-party code.

A large immutable collection that is replaced as a whole needs only shallow tracking:

```ts
import { shallowRef } from "vue";

const rows = shallowRef<string[]>([]);
const replaceRows = (next: string[]) => {
  rows.value = next;
};
```

## Manual render controls

- `v-memo` skips a subtree when every listed dependency is unchanged. Use it only on a measured hot path with a complete dependency list. A missing dependency leaves stale output; adding it everywhere duplicates Vue's normal tracking.
- `v-once` renders a subtree once. It is appropriate only when the subtree can never change for the component's lifetime, including locale, permissions and external state.
- `v-show` keeps a component mounted and changes display; `v-if` creates and destroys it. Choose by whether component state and subscriptions should survive, then measure. A hidden-but-mounted heavy subtree can cost memory and watcher time.
- `KeepAlive` preserves component instances. It trades memory and background activity for restored state. Limit cached views when many routes can accumulate, and account for deactivated timers or subscriptions.

## Work at the right time

- Scroll, resize and pointer handlers often need only the latest position for a frame. Coalesce writes with `requestAnimationFrame` when each event does not need its own layout update.
- Batch DOM reads before writes. Reading layout after each style or size change can force repeated layout.
- `nextTick` runs after Vue updates the DOM; it does not make expensive work faster. Use it for correctness after an update, not as throttling.
- Route components and rarely opened panels can load on demand with the router or `defineAsyncComponent`. Provide loading and failure behavior and verify the first-open delay. Bundle configuration belongs to the project baseline.
- Clean up observers, timers and subscriptions when their owner leaves. A leak can look like a rendering problem because every later interaction still wakes old work.

## Record what changed

For a real optimization, note the scenario, data size, change and before/after measurement. Re-measure with the same action and conditions. Keep general judgment in this document and business-specific evidence with the code or its change description.
