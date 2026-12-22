# Imports and bundle size

Covers how imports are written, which forms help a bundler remove unused code, and the bundle-size tradeoffs. Library choice is in [objects-and-collections.md](objects-and-collections.md), and runtime hot spots in [performance.md](performance.md).

- Import only the exports that are used, preferring named imports or the package's public feature subpaths: `import { groupBy } from "lodash-es"`, `lodash/groupBy`, `date-fns/format`, `@mui/icons-material/Delete`. Avoid a whole-package default import for convenience. Unless the whole namespace is needed or members are enumerated dynamically, avoid `import * as ns from "..."` as well.
- Large libraries of icons, components or charts usually publish per-component entry points or an on-demand registration API such as `echarts/core`. Use the public entry the documentation provides instead of importing the whole package for one capability.
- A named import or subpath only gives static analysis a better chance; it does not guarantee removal of unused code. The result depends on analyzable ESM, top-level side effects, `exports` and `sideEffects` declarations, and the bundler configuration. CJS packages and side-effectful entries are harder to remove. When the whole library still appears in the bundle, inspect the module graph and package documentation instead of changing import syntax alone.
- Use only subpaths that the package exports or documents. Do not reach into unpublished implementation paths such as `src/` or `internal/` to reduce size.
- Modules inside the project still import through the project entry; how that entry is designed follows the project structure.
- Importing on demand is not dynamic `import()`. Static imports affect unused code; dynamic `import()` or bundler configuration splits chunks. Split by route and by large feature rather than by function, or requests fragment and the first screen pays extra round trips.
