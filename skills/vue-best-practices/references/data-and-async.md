# Data and async work

## Where server data lives

- Server data belongs to the application's request and caching layer when one exists. Pinia or another client store is appropriate for state the application owns, such as a local draft, selection or domain workflow.
- Copying a response into a store creates two versions that can disagree. Do it only when client code edits the response independently, an offline feature needs it, or a store owns a workflow that needs a stable snapshot.
- A request cache handles deduplication, retries, stale data and refetching according to the library already in use. Do not add a second cache in Pinia for the same records.
- A simple one-off request can use an ordinary async function. It still needs a clear owner, error handling and protection from stale results; it does not need a new framework.

## Follow the trigger

- A submit button starts its mutation from that action. A page or route load may start its request when the route or required input becomes active. Do not start unrelated work during every component render.
- When the query is reactive, watch the explicit query value or a getter. A watcher may run immediately for the first load, but only when that matches the route lifecycle and SSR behavior.
- Keep the trigger and query in one place. A route filter should not be copied to a ref, watched to update another ref, then watched again to request.
- Keep a typed input separate from the committed query when they change at different times. Debounce only when waiting is an accepted interaction choice; a submit or selected filter does not need the typing delay.
- When the URL owns filters, update it with the intended history behavior and derive the request from it. Replace transient typing changes when appropriate and push a new view only when back and forward should return to it.
- Preserve input while a request runs when the user needs to continue typing. Whether old results remain visible during a refetch, disappear behind a spinner or become disabled is an interaction decision; make it consistent.

## Represent the result

- Model loading, empty, failure and success explicitly enough that the template cannot show contradictory controls. An empty successful response is not an error, and a failed refresh may still have previous data worth showing.
- Keep the latest valid data separate from the current attempt when both are needed. This lets a failed background refresh preserve what the user was reading.
- Business validation returned by an API is data the form can present. Unexpected exceptions are logged with context and leave a retry or recovery path. Do not turn every failure into a generic toast if the user must act on a field or retry.
- A mutation is pending while it can still be submitted. Prevent duplicate submission because of a disabled button, an in-flight guard or an idempotency key appropriate to the operation; a visual spinner alone does not prevent a second request.

## Races, cancellation and shared requests

- When several requests can finish out of order, only the latest relevant result may update the view. Use `AbortController` when the request supports cancellation and keep a request sequence or token as a fallback.
- Cancel work owned only by the component or watcher that started it. If a shared request cache owns the request for several consumers, let the cache decide when to cancel or retain it.
- A cleanup callback may cancel a watcher run, but it must not accidentally cancel another consumer's shared query. Define request ownership before adding cancellation.
- Compare results with the input that requested them when the cache cannot cancel. A slower response for an old filter must not replace the current rows.
- For a mutation, success may invalidate related queries or update cached data. Optimistic UI must keep enough previous state to roll back a definite failure; an ambiguous network failure needs reconciliation, not blind rollback.

For a component-owned search request, cancellation and ownership stay together:

```ts
import { onScopeDispose, ref } from "vue";

const isStringArray = (value: unknown): value is string[] =>
  Array.isArray(value) && value.every((item) => typeof item === "string");

export const useUsers = () => {
  const rows = ref<string[]>([]);
  const status = ref<"loading" | "success" | "error">("loading");
  let activeController: AbortController | undefined;

  const loadUsers = async (query: string) => {
    activeController?.abort();
    const controller = new AbortController();
    activeController = controller;
    status.value = "loading";

    const url = new URL("/api/users", window.location.origin);
    url.searchParams.set("q", query);

    try {
      const response = await fetch(url, { signal: controller.signal });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const payload: unknown = await response.json();
      if (!isStringArray(payload)) throw new Error("Unexpected users response");
      if (controller.signal.aborted) return;
      rows.value = payload;
      status.value = "success";
    } catch (error) {
      if (!controller.signal.aborted) {
        console.error("Failed to load users", error);
        status.value = "error";
      }
    } finally {
      if (activeController === controller) activeController = undefined;
    }
  };

  onScopeDispose(() => activeController?.abort());
  return { rows, status, loadUsers };
};
```

## Caching and retries

- Use the existing data layer's cache keys and invalidation rules. A key must include every input that changes the server result.
- Retry transient reads only with a bounded policy and a useful delay. Do not automatically retry a non-idempotent mutation unless the server supports idempotency.
- Cache lifetime follows ownership: page data may live with a route, records shared across routes belong in the shared cache, and unsaved form input belongs to the form draft.
- A cache can keep stale data while refreshing. Decide whether the interface marks it as stale or blocks actions that depend on current values.

