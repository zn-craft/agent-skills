# SSR and hydration

## Separate server and browser work

- Component setup can run on the server. Do not read `window`, `document`, storage, viewport size or browser-only libraries while rendering unless the project's SSR mechanism provides a server-safe path.
- Browser setup belongs in `onMounted` or in code explicitly guarded for the client. A click handler also runs only after the interface exists, but state that determines the initial markup must be available on both sides.
- Imports can execute browser-only code during module evaluation. Lazy-load a client-only library after mount when it is needed only for interaction.
- Use the server-rendering and data-loading mechanism already provided by the framework. Vue itself does not define application-wide route prefetching or serialization rules.

Browser measurements start from a stable server value and update after mount:

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const viewportWidth = ref(0);

onMounted(() => {
  viewportWidth.value = window.innerWidth;
});
</script>
```

## Keep request state isolated

- Never store user-specific reactive data in a module-level variable. On a server, that module can be shared by concurrent requests, leaking one user's data into another response.
- Create Pinia or another request store per request when the framework uses it. Dispose request-scoped resources when the response finishes.
- A request cache must be server-aware. Shared caching is valid only when its key and lifetime prevent user or authorization data from crossing requests.
- Watchers and timers created during server rendering must not keep request work alive after the response. Start subscriptions only where they belong on the client.

## Produce matching markup

- Server and client must render the same initial structure, attributes and text from the same state. `Date.now()`, random ids, locale differences and direct storage reads commonly create different first renders.
- Use ids supplied by the framework when available, or derive deterministic ids from stable data. A new id on the client causes attribute mismatches and can break labels or ARIA relationships.
- Use the same serialized initial data on both sides. Normalize values that the transport changes, such as dates becoming strings, before rendering them.
- Invalid HTML can be corrected differently by the browser before hydration. Check table nesting, paragraphs and interactive elements nested inside other interactive elements.
- A client-only branch still needs a stable server placeholder. Rendering nothing on the server and immediately rendering content on the client may replace the subtree; plan that cost instead of hiding the mismatch behind a guard.

## Reuse server data

- Transfer the data used by the server render to the browser and initialize the client from it. Requesting the same records again in `onMounted` can duplicate work and flash a loading state.
- If fresh data is required after mount, make that an explicit refresh. Preserve the hydrated value while the refresh runs unless the product requires blocking on current data.
- Client-only state such as an open dialog, measured viewport or locally selected tab starts after hydration unless the server can render the same initial value. Product behavior should define which values survive a reload.

## Check the real boundary

Test a direct server response and a hydrated page. Look for duplicate requests, hydration warnings, lost focus and content that changes immediately after load. Disable JavaScript only long enough to inspect what the server produced; full interactivity still requires the client.
