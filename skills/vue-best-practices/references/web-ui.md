# Web interaction

## Start with native behavior

- Use a button for an action, a link for navigation and the native input that matches the data. A clickable `div` must recreate keyboard activation, focus and semantics that the platform already provides.
- Give controls an accessible name and connect visible labels to their fields. An icon button needs a label even when its meaning is visually obvious.
- Use the same DOM order for reading and focus. CSS reordering and positive tab indices can make the visible sequence differ from the keyboard sequence.
- Use ARIA to supply missing meaning to a custom widget, not to override incorrect native behavior. A native dialog or an accessible component library is usually safer than assembling modal behavior from generic elements.

## Forms and actions

- A field's value, validation message and pending state should have clear owners. Derive whether a field is invalid from its value, rules and touched state instead of keeping unrelated flags that can disagree.
- Validate on an event that matches the interaction. Do not show an error before the user has had a chance to act when the product expects validation on blur or submit.
- Keep an editable draft separate from the saved record when cancel or reset must discard changes. Saving creates a new baseline; cancelling restores the old value or an explicitly preserved draft.
- Async validation needs cancellation or a latest-result check. A response for an old value must not mark the new value valid or invalid.
- Keep the user's input after a failed submit. Move focus to the first field that needs attention and connect its message with the field when an error summary is used.
- A button that starts an async action must not allow the same action to run twice accidentally. Keep it disabled or guarded until the operation can be submitted again, and announce completion when the result is not otherwise apparent.
- Enter submits an ordinary form and Space activates a button. Do not intercept keys globally when the focused control or browser already handles them.

## Dialogs and overlays

- The component that decides whether a dialog is open owns that state. The dialog component owns focus inside the overlay, Escape behavior and restoration when it closes.
- A modal makes the rest of the page unavailable to keyboard and assistive technology while open. Prefer native modal behavior or a library that implements focus trapping, inert background content and an accessible name.
- Teleport moves the rendered DOM, not the component's logical parent or state ownership. Events and Props still follow the component relationship.
- If closing is allowed during an async action, define cancellation or reconciliation. A response for a previous record must not close, reopen or update the dialog now showing another record.
- Restore focus to the control that opened the dialog, or to the next meaningful location if that control no longer exists. Do not return focus after the page has navigated elsewhere.
- Clean up document listeners, scroll locks and observers when the overlay closes. A component that remains mounted while merely hidden must not keep modal behavior active.

## Conditional rendering and transitions

- Choose `v-if` or `v-show` by lifetime and state. Replacing one with the other can remount an input, restart a request or keep a hidden dialog in the accessibility tree.
- A transition should express a state change and end in the correct DOM state. Do not make critical actions wait for an animation that can be interrupted or disabled.
- Honor a user's reduced-motion preference when movement is decorative or can be removed. Focus, error messages and state changes must still be clear without the animation.
- Conditional rendering and transitions change when DOM nodes appear and disappear. Focus code should run after the relevant update and check that the target still exists.

When an action replaces a button with a field, move focus after Vue updates the DOM:

```vue
<script setup lang="ts">
import { nextTick, ref } from "vue";

const isEditing = ref(false);
const name = ref("");
const nameInput = ref<HTMLInputElement | null>(null);

const startEditing = async () => {
  isEditing.value = true;
  await nextTick();
  nameInput.value?.focus();
};
</script>

<template>
  <button v-if="!isEditing" type="button" @click="startEditing">
    Edit name
  </button>
  <label v-else>
    Name
    <input ref="nameInput" v-model="name" />
  </label>
</template>
```

## Dynamic content

- Interpolation escapes text. `v-html` inserts trusted markup directly and can create an injection path. Use it only with content from a trusted source or a proven sanitizer, and never concatenate user input into the markup.
- A URL bound to `href` or `src` still needs a safe scheme. A user-provided link is not made safe merely because it came through a component Prop.
- Loading indicators reserve the space needed for content so the layout does not move. Skeletons describe structure but still need a text status when assistive technology would otherwise receive no update.
- Empty and failure states say what happened and what the user can do next. A blank panel leaves the user unable to distinguish no data from a failed request.
