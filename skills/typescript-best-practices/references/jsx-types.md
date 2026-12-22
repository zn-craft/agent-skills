# JSX and component types

Covers how Props, events, refs and generic components are typed in `.tsx`. How components are split, where state lives and how rendering behaves follow the React conventions in the project; this file is types only.

Component contracts belong in the component module's `xx.type.ts` by default. The examples separate that file from the `.tsx` implementation, which imports the contract with `import type`.

## Props and component types

- Props are object contracts and follow the other object type rules: `interface`, named `I` + component name + `Props` (`IUserCardProps`). Only mutually exclusive states turn into a `type` union.
- Declare `children` only when the component genuinely takes content, typed `React.ReactNode`.
- When wrapping a component library, reuse the Props, event and ref types the component publishes. When the library exports no Props type of its own, take it from `React.ComponentProps<typeof Button>` and expose only the attributes the wrapper actually supports.
- When wrapping a native element, take the type from the tag: `React.ComponentPropsWithoutRef<"button">` without ref forwarding, `React.ComponentPropsWithRef<"button">` with it.
- Mutually exclusive modes are expressed as a discriminated union rather than an assortment of optional Props that can spell an illegal state.
- Function parameters are typed as Props. Exported components state their return type; `React.FC` is not a broken API, so existing code is not rewritten in bulk for style preference.

```ts
/* alert.type.ts */
import type { ReactNode } from "react";

export interface IAlertProps {
  children: ReactNode;
  kind: "text" | "action";
  text?: string;
  onConfirm?: () => void;
}

// Mutually exclusive states become a discriminated union, so a caller cannot
// pass text and onConfirm at the same time. This one is a type alias over a
// union, so it takes no I prefix.
export type StrictAlertProps = { children: ReactNode } & (
  | { kind: "text"; text: string }
  | { kind: "action"; onConfirm: () => void }
);
```

```tsx
import type { IAlertProps, StrictAlertProps } from "./alert.type";
```

## Events

- Callback Props state their signature, such as `(id: string) => void`, never `Function` or `any`.
- Event types follow the actual callback. When a component library hands the selected value straight to the callback, keep its signature; only a native input's change uses `React.ChangeEvent<HTMLInputElement>`.
- When the component library declares its own event type, use it instead of writing an approximate one.

```ts
/* search.type.ts */
import type { ChangeEvent } from "react";

export interface ISearchProps {
  onKeywordChange: (keyword: string) => void;
  onInputChange: (event: ChangeEvent<HTMLInputElement>) => void;
}
```

```tsx
import type { ISearchProps } from "./search.type";
```

## refs

- A DOM ref uses the exact element type and a `null` initial value: `React.useRef<HTMLInputElement>(null)`, never `any`.
- A component library may expose a DOM node or a custom handle such as `focus` or `scrollTo`; the published declaration decides.
- Confirm the React version in use before forwarding refs or using Fragment refs, since the typing differs between versions.

```tsx
import { useRef } from "react";

const inputRef = useRef<HTMLInputElement>(null);

const focusInput = (): void => {
  inputRef.current?.focus();
};
```

## Generic Props

Reach for generics when the caller's data type has to constrain several Props at once. A list component whose `items` and `onSelect` share one element type is the typical case; a single concrete type is written as that concrete type.

```ts
/* select.type.ts */
export interface ISelectProps<T> {
  items: readonly T[];
  getKey: (item: T) => string;
  onSelect: (item: T) => void;
  renderLabel: (item: T) => string;
}
```

```tsx
import type { ReactElement } from "react";
import type { ISelectProps } from "./select.type";

const Select = <T,>({
  items,
  getKey,
  onSelect,
  renderLabel,
}: ISelectProps<T>): ReactElement => {
  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>
          <button type="button" onClick={() => onSelect(item)}>
            {renderLabel(item)}
          </button>
        </li>
      ))}
    </ul>
  );
};

export { Select };
```
