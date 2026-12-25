---
name: js-module-structure
description: Decide how a JS/TS project is divided into directories and modules, which files make up each module directory, which file owns each piece of content, and which entry modules use to import each other. Use when creating, splitting, moving or reorganizing modules and files, or when changing file responsibilities or module boundaries. Not for backend projects.
---

# JS/TS module structure

This skill answers three questions: how directories and modules are divided, which files make up each module directory and where each kind of content goes, and which entry other modules use to import it. How styles are written, how third-party packages are imported, how types are modeled, how components are split, and how business behavior is implemented follow the project's own conventions.

One directory is one module. Utility libraries, component libraries, and an app's api, store, hooks, utils, component and page modules share this division. A framework only changes the main logic filename and required entries, not the other file roles. A conflicting team convention wins; this skill provides defaults.

## Placement workflow

1. Before editing an existing module, inspect the main logic file and same-basename `.type.ts`, `.config.ts`, `.mock.ts`, style and test files. An existing file is the default destination for its role.
2. When new content belongs to an existing sibling, write it there and import it from the main logic. Do not keep a duplicate declaration or configuration in the main file.
3. Create a file only when its content actually appears. If file responsibilities do not change, do not add, move or split files.
4. A feature change can still require structural planning: decide whether props, state, mappings, defaults or mocks cross a file boundary before implementing the feature.
5. Moving content updates imports and exports with it. When an external entry must remain stable, add the module entry before moving internal implementation.

Files such as `xx.type.ts` and `xx.config.ts` are not a checklist. Do not create empty files, files with one re-export, or directory levels that exist only to complete the structure.

Once a module-local variable, runtime constant, default, mapping, configuration value or supporting method is named or extracted, its default home is `xx.config.ts`. The main logic keeps the primary flow, rendering, interaction, event handlers and orchestration; a literal read only at its point of use may stay inline.

When that content gains an independent responsibility, or keeping it in config would mix unrelated concerns, create a role-named sibling `xx.<role>.ts` from the actual business need. Choose `<role>` from what the file owns, such as a stateless utility or a helper tied to a concrete business flow. Do not pre-create these files or turn them into catch-all buckets. Utility functions reused across modules become a shared utility module.

## Content placement and file roles

Directory and file names are lowerCamelCase: `userCard/userCard.ts`, `userCard/userCard.tsx`. A component identifier in code is UpperCamelCase, or JSX and templates treat it as a native tag. Follow existing repository naming and do not mix styles inside one directory.

| Content | Default file | When to use it |
| --- | --- | --- |
| Implementation, interaction and the module's main flow | `xx.ts` / `xx.tsx` / `xx.vue` / `xx.js`, with the basename matching the directory | Always start with the main logic file |
| Public entry that only re-exports | `index.ts` / `index.js` | When the module is imported from outside. A native mini program follows the framework when `index.ts` is the page or component main logic |
| `interface`, `type`, enums, `as const` value tables and derived types | `xx.type.ts` | As soon as those declarations appear, with no reuse threshold. A JS project uses JSDoc `@typedef` or its existing convention |
| Module-local variables, runtime constants, defaults, mappings, configuration values, and supporting methods or pure functions | `xx.config.ts` / `xx.config.js` | Default destination once the content is named or extracted; it does not run initialization, registration, I/O or other side effects |
| Role-specific code with a distinct responsibility | `xx.<role>.ts` / `xx.<role>.js` | When config would mix unrelated responsibilities; choose `<role>` from the actual responsibility and create the file only when its content exists |
| Mock data and factories | `xx.mock.ts` / `xx.mock.js` | When tests, previews or integration work need mock data |
| Pure static data | `xx.json` | When non-TS consumers need the data. A native mini program cannot import JSON, so the data goes into a `.ts` file instead |
| Component-private styles | `xx.css` / `xx.module.css`, beside the component and under the same name | When the component has one private style file |
| Multiple private style files for one component, or private styles for a component library | `styles/` inside the component or module directory | When one component has several style files or a component library groups private styles |
| Shared application or global styles | `styles/` under the project source root | When styles serve several modules or the whole application |
| Tests | `xx.test.ts` / `xx.test.js` / JSX tests | When the project needs to keep matching tests |

`.d.ts` is for declaration files and third-party augmentations, not ordinary internal module types.

Enums and `as const` tables that define valid values go into `xx.type.ts`. Runtime mappings that turn those values into labels, styles or defaults go into `xx.config.ts`.

## Common module types

| Module | How the main logic splits | Files that usually come with it |
| --- | --- | --- |
| Utility library | One capability per file (`formatDate.ts`), with the directory named after the capability | `index.ts`, `xx.type.ts`, `xx.test.ts` |
| Component library | One component per directory (`userCard/userCard.tsx`) | `xx.type.ts` for props, `xx.config.ts` for size and variant maps, `xx.test.tsx` |
| api module | One resource per file (`userApi.ts`) | `xx.type.ts` for request and response shapes, `xx.mock.ts`, `index.ts` |
| store module | One store per file (`useUserStore.ts`) | `xx.type.ts` for state and action types, `xx.mock.ts` for the initial-state factory |
| hooks / utils module | One capability per file (`useXx.ts`, `xx.ts`) | `xx.test.ts`, `xx.type.ts` |
| Page | One page per directory, with the entry named after the framework's routing convention (`index.ts` in a native mini program) | `xx.config.ts` for page-level constants, `xx.mock.ts` for preview data |

The test is always which responsibility the content carries, never whether it looks like a frontend component.

## Planning example

An existing module has only `userCard.tsx`, and a feature adds a constrained set of states, state labels and styles:

- Put the state union, `as const` table and props in a new `userCard.type.ts`.
- Put the fixed state-to-label and state-to-style mappings in a new `userCard.config.ts`.
- Keep `userCard.tsx` for rendering, events and applying those mappings.
- If label formatting or action derivation gains an independent responsibility, create `userCard.<role>.ts` and choose `<role>` from the actual responsibility, whether it is a stateless formatter or card-specific action logic; create only the needed file.
- Add the module entry only when outside code needs a stable import, then export the component and public types.

If those siblings already exist, update them instead of adding a second declaration or mapping inside the TSX.

## Exports and imports

- The module entry exports and does nothing else; use `index.ts` in TypeScript projects and `index.js` in JavaScript projects. A parent entry selects the child modules to expose and forwards each selected child entry in full with `export * from`; each child entry decides which of its own members are public. When an entry sits beside sibling files, explicitly export the public named or default exports it needs instead of forwarding the whole file. Both sources can appear in one entry:

```ts
// src/user/index.ts
export * from "./profile";
export * from "./settings";
export { UserAvatar } from "./userAvatar";

// src/user/profile/index.ts
export { ProfileCard } from "./profileCard";
export type { ProfileCardProps } from "./profileCard.type";
```

- Files inside the module import each other by relative path straight to the target, never back through an entry, which keeps cycles out.
- The outside only knows the module entry: it exports what outside code may use, and outside code imports only through it (`import { xx } from "@/modules/user"`), never `from "@/modules/user/impl/detail"`. Reaching past the entry drags dependencies across layers and breaks every caller when that directory moves.
- Named exports come first; `export default` is for a framework or loader that requires it, such as routing, lazy loading or a page entry. Export order: methods and components, then types, then constants, with types on their own `export type { ... }` line.
- The module entry is the outward contract, and for a published library the export surface is a compatibility promise. Changing which members a child entry exposes is a public API change. When refactoring, add to the entry first and move the implementation after, so external import paths stay put.
- Subdirectories of a module (`components/`, `hooks/`, `composables/`, `utils/`) follow the same file roles.
- A test file sits beside its implementation by default, and follows a repository that already keeps them in `__tests__/`.

## When the user has to decide

- Read the project's `.agents/skill-memory/js-module-structure.md` first; a recorded answer is followed without asking again.
- Ask only when the answer affects the whole repository: which naming style directories and files use, whether every module gets an entry, and whether type files live in the module or in a shared directory.
- Afterwards write the conclusion and one line of reasoning into that file, one "decision — reason" per line, not the conversation.
- Everything else follows the current state: what a single module is called, where one file goes, whether this module needs a `.mock.ts`.

## Read next

- React projects (components, pages, hooks): [references/react.md](references/react.md)
- Vue projects: [references/vue.md](references/vue.md)
- Mini programs (native, Taro, uni-app): [references/miniprogram.md](references/miniprogram.md). Note that a native mini program's `index.json` is a framework configuration file, not a data file.
- Utility and component libraries: [references/library.md](references/library.md)
- Modules without a UI, such as api, store, hooks and utils: [references/non-ui-modules.md](references/non-ui-modules.md)
- Refactoring and reorganizing directories: [references/refactor.md](references/refactor.md)
