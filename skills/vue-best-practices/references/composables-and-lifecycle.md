# Composables and lifecycle

## When to extract a composable

- A composable packages reusable stateful behavior, not every group of functions. Pure formatting and calculations stay in ordinary functions; a component stays when the behavior belongs only to its interface.
- Name composables `useXxx` and call them from setup or another active effect scope. Call them synchronously while that owner is active. Calling one after an arbitrary `await`, event or detached callback loses the intended lifecycle owner.
- Return the refs, computed values and actions callers actually need. Avoid returning a reactive object that consumers must destructure through an extra conversion, and avoid exposing internal fields that only the composable should change.
- A composable may be local to its folder or public within the project. Public composables need a stable contract; local helpers do not need options and abstraction layers they do not use.

## Reactive inputs and outputs

- Accept a ref or getter for input that may change. Read it inside computed, watcher or action at the time it is needed instead of copying its first value during setup.
- Return refs for changing values. Consumers can keep them reactive, pass them onward or unwrap them in a template.
- Keep action names about the outcome, such as `loadNextPage` or `resetDraft`. A returned setter that exposes an internal invariant makes the owner harder to change later.
- When a composable returns several values, keep their relationship clear. A single status value plus explicit actions is often safer than separate loading and success booleans.
- Do not create module-level state by accident. A ref declared outside the composable is shared by every caller. Use it only for an intentional singleton and account for SSR request isolation.

## Watchers

- Use `computed` when a value can be calculated from current sources. A watcher is for an effect that must happen when a source changes: saving, requesting, writing storage or synchronizing an external instance.
- Watch an explicit source or getter when the dependencies are known. `watchEffect` runs immediately and tracks reactive reads made during its synchronous run; reads after an `await` are not tracked, so an async flow with inputs usually needs an explicit watcher.
- Keep the watched source narrow. Watching a large object deeply subscribes to every reachable property and runs when unrelated fields change. Watch the fields or derived value the effect actually needs.
- Use `deep` only for a known nested mutation that must trigger the effect. Prefer replacing the watched value or watching a specific property when that expresses the dependency better.
- Stop a watcher when its owner is no longer active. A watcher created synchronously inside setup normally stops with that component or scope; a watcher created outside it needs an explicit owner or `stop`.
- Do not build chains where watcher A updates state that watcher B observes and writes a third value. Compute the final value, or put the transition in one action that owns the sequence.

## Effects and cleanup

- Setup and cleanup come in pairs for timers, event listeners, observers, subscriptions, WebSockets and third-party instances. Removing the resource is part of creating it, even when the framework stops the watcher automatically.
- Use a watcher's cleanup callback to cancel or invalidate work started by that run. Use `onScopeDispose` for resources owned by a reusable composable so it also cleans up inside an `effectScope`; component lifecycle hooks are appropriate when the behavior is tied directly to one component.
- `onMounted` means the component's DOM is available. `onBeforeUnmount` is the last point to release component-owned resources. Keep-alive components use `onActivated` and `onDeactivated`; a hidden page is not necessarily unmounted.
- `nextTick` waits for Vue to flush pending DOM updates. Use it when code must act on the updated DOM, not as a general delay for data or side effects.

A composable that owns a listener keeps the guard and cleanup next to each other:

```ts
import { onScopeDispose, ref } from "vue";

export const useWindowWidth = () => {
  const width = ref(typeof window === "undefined" ? 0 : window.innerWidth);
  if (typeof window === "undefined") return { width };

  const update = () => {
    width.value = window.innerWidth;
  };

  window.addEventListener("resize", update);
  onScopeDispose(() => window.removeEventListener("resize", update));
  return { width };
};
```

## Template refs and DOM access

- A template ref is available after mount. It can become `null` when `v-if` removes the element, and it changes again when the element is replaced. Handle absence where the element is optional.
- Use the ref API supported by the project version. Do not read DOM refs during setup on the server or assume they survive an asynchronous boundary without checking them again.
- Prefer reactive template bindings to imperative DOM edits. Direct DOM work fits focus management, measurement, media playback and third-party widgets that Vue does not control.
- Keep imperative setup and teardown together. If a third-party widget owns its children, Vue should not also render into the same area.

