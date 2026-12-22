---
name: vue-best-practices
description: Engineering guidance for Vue 3 applications, including template, component and other runtime behavior across the Vue ecosystem. Apply it when a task creates, changes or reviews that code. It is not for build configuration, CSS writing, test configuration or language-level JS/TS rules.
---

# Vue best practices

Start with the component in question and its callers. Confirm the Vue 3 version, the API style already in use, the data layer, router and state management, and whether the code runs on a server. Follow the project's own idioms where they fit the current version, and keep the change inside what the task needs.

## How to write

- New code uses `<script setup lang="ts">` and the Composition API. Existing Options API components keep their structure; migrating them is separate work.
- New components keep component-only styles in a separate `foo.module.css` file beside `foo.vue` and import it from the script. Do not add a `<style>` block to the new component. Existing style blocks stay until a separate migration.
- Templates describe the interface. Derive values with a pure `computed`, run an explicit user action in its event handler, and use a watcher when reactive state must cause an external effect. Do not use a watcher to keep one piece of state equal to another.
- Props flow down and events flow up. `v-model` states a two-way contract, slots carry structured content, and provide/inject supplies a capability to a subtree. Do not mutate Props or an object the parent still owns.
- This skill decides the runtime contract of Props, emits, models, slots and generic components, and whether the installed Vue compiler supports their macros. Type modeling follows the project's TypeScript conventions.
- Decide who owns state before choosing an API. Keep local interaction close to its component, use the URL for shareable and restorable view state, and use a store for state that genuinely spans routes. Server data stays with the request layer unless the application needs a separate client copy.
- Prefer `ref` for local state and `reactive` for a cohesive object whose properties belong together. Use `toRefs`, `storeToRefs` or version-supported Props destructuring when a consumer needs separate reactive bindings. Update Vue reactive state directly; copying React's immutable updates is unnecessary.
- Reusable stateful behavior belongs in a `useXxx` composable called from setup or another active effect scope. It owns cleanup for resources it creates, accepts reactive input through a ref or getter when the input changes, and returns the refs and actions its callers need.
- Requests follow the trigger that caused them: an explicit action, a route change or another reactive input. Handle loading, empty results, failure and cancellation or stale responses. Use the project's request and caching layer instead of adding another one.
- Measure before using Vue's manual performance controls. Start with stable keys, narrow watchers and less reactive depth. Reach for `v-memo`, `shallowRef` or `markRaw` only where the workload and profile justify them.
- Handle the keyboard, focus, loading, empty and failure behavior the scenario needs.

While changing code, walk through the interaction it belongs to. Remove duplicated state, watcher chains and resources without cleanup along the way, and preserve behavior outside the change.

## Read on demand

Everyday client changes start with the rules above. Open the matching document when a specific question comes up.

### Everyday work

| Task | File |
|---|---|
| Reactivity, state ownership, stores, routes and derived values | [reactivity-and-state.md](references/reactivity-and-state.md) |
| Component responsibility, internal order, Props, events, `v-model`, slots and provide/inject | [components.md](references/components.md) |
| Reusing stateful behavior, lifecycle, watchers, template refs and cleanup | [composables-and-lifecycle.md](references/composables-and-lifecycle.md) |
| Requests, loading and failure states, races, caching and server data | [data-and-async.md](references/data-and-async.md) |
| Rendering cost, large collections, lazy loading and manual performance controls | [performance.md](references/performance.md) |
| Forms, dialogs, focus, keyboard use, transitions and Teleport | [web-ui.md](references/web-ui.md) |

### Environment and version

| Task | File |
|---|---|
| Code is rendered on a server or hydrated in a browser | [ssr-and-hydration.md](references/ssr-and-hydration.md) |
| A compiler macro or Composition API may differ between Vue 3 versions | [compatibility.md](references/compatibility.md) |

## Business behavior to confirm

Before writing, read `.agents/skill-memory/vue-best-practices.md` in the target project and follow any record that still matches the code. Ask only when the requirement, implementation and record all leave the answer open and it changes what the user sees, such as whether selection survives pagination or whether a dialog keeps its draft.

Record only long-lived decisions, one conclusion and one line of reasoning per entry. Create the file when it is missing and update an entry in place when the decision changes.
