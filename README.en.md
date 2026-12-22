[中文](README.md) | [English](README.en.md)

# Agent Skills

[![skills.sh installs](https://skills.sh/b/zn-craft/agent-skills)](https://skills.sh/zn-craft/agent-skills) [![Validate skills](https://github.com/zn-craft/agent-skills/actions/workflows/validate-skills.yml/badge.svg)](https://github.com/zn-craft/agent-skills/actions/workflows/validate-skills.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A collection of reusable Agent Skills, installable one at a time instead of cloning the whole repository.

The repository holds two mirrored trees: `skills/<name>/` is the English version and the one this project promotes, while `zh/<name>/` keeps the Chinese version as the source used for writing and proofreading. Both trees have the same directory and file names, and a change to one is expected in the same commit as the other.

Installers and skill directories index the English tree by default. The Chinese tree lives outside `skills/`, so it never takes a promotion slot, but it installs on request and lands as `<name>-zh`.

## Install

Install one skill (Node 18+ required):

```bash
npx skills add zn-craft/agent-skills --skill js-module-structure
```

Leaving out `--skill` lists every English version so you can pick one. Add `-g` to install at the user level so every project on the machine can use it; without it the skill goes into the current project only.

The Chinese tree is not in the default listing; install it by path:

```bash
npx skills add zn-craft/agent-skills/zh/js-module-structure
```

No Node, or need to choose the destination directory yourself? Use the install script:

```bash
curl -fsSL https://raw.githubusercontent.com/zn-craft/agent-skills/main/scripts/install-skill.sh | bash -s -- js-module-structure --agent claude
```

`--agent` picks the target, and `codex`, `claude`, and `cursor` all work; the default destination is that agent’s user-level directory. Add `--lang zh` for the Chinese version. Add `--project` to install into the current project, `--dest` for an explicit directory, or `--force` to replace an existing install. With neither `--agent` nor `--dest` the script exits with an error; there is no default agent.

On Windows, `scripts/install-skill.ps1` takes the same flags:

```powershell
iwr https://raw.githubusercontent.com/zn-craft/agent-skills/main/scripts/install-skill.ps1 -OutFile $env:TEMP\install-skill.ps1
powershell -ExecutionPolicy Bypass -File $env:TEMP\install-skill.ps1 js-module-structure -Agent claude
```

A downloaded `.ps1` carries the mark-of-the-web and execution policies such as RemoteSigned block it; `-ExecutionPolicy Bypass` applies to that run only, or run `Unblock-File` once.

From a clone, run `bash scripts/install-skill.sh js-module-structure --agent claude`; add `--lang zh` for the Chinese version.

## Available skills

Register new skills here: the description column copies the English `description`, and this table and [README.md](README.md) change together. Skills that have no English version yet are only listed in [README.md](README.md).

| Skill | Description | Install |
| --- | --- | --- |
| [code-comments](skills/code-comments) | What a comment should say, when one is required, when to delete it, and how to handle stale ones. Use when writing or changing code or config files, or when cleaning up legacy comments. Does not cover lint rules, formatting or commit messages. | `npx skills add zn-craft/agent-skills --skill code-comments` |
| [frontend-project-baseline](skills/frontend-project-baseline) | Engineering baseline for a frontend project, covering the package manager, TypeScript, ESLint, Prettier, tsconfig, stylelint, husky and CI. Use when setting up a project or retrofitting lint, format, type check, git hooks or CI into an existing one. Framework agnostic; works for single packages and monorepos. Does not cover business layout or release versioning. | `npx skills add zn-craft/agent-skills --skill frontend-project-baseline` |
| [js-best-practices](skills/js-best-practices) | Use when writing, changing or reviewing JS/TS code. Covers language-level implementation choices, runtime tradeoffs, error handling, and import syntax and selective imports in relation to bundle size. Does not cover type modeling, module structure, framework behavior, styling or tool configuration. | `npx skills add zn-craft/agent-skills --skill js-best-practices` |
| [js-module-structure](skills/js-module-structure) | Decide how a JS/TS project is divided into directories and modules, which files make up each module directory, which file owns each piece of content, and which entry modules use to import each other. Use when creating, splitting, moving or reorganizing modules and files, or when changing file responsibilities or module boundaries. Not for backend projects. | `npx skills add zn-craft/agent-skills --skill js-module-structure` |
| [react-best-practices](skills/react-best-practices) | Set React implementation choices when work touches any behavior powered by React or a library in its ecosystem, whether inside a component or outside one. This skill is not for bundler configuration, stylesheets, test setup or language-level JS/TS decisions. | `npx skills add zn-craft/agent-skills --skill react-best-practices` |
| [style-conventions](skills/style-conventions) | Style conventions, covering class names and scoping, variables and tokens, selector specificity, layout and breakpoints, themes and states, inline styles, global CSS boundaries and file organization. Use when changing component styles, writing CSS Modules, Tailwind or mini program wxss, or tracing overriding values. Does not cover style linter config or visual design review. | `npx skills add zn-craft/agent-skills --skill style-conventions` |
| [typescript-best-practices](skills/typescript-best-practices) | TypeScript type modeling. Use when writing, changing, reviewing or refactoring TS code. Covers declaring types, narrowing boundary data from unknown, retiring any and assertions, expressing errors and domain concepts in types, choosing strictness, and typing component contracts in `.tsx` and `.vue`. It does not set JavaScript style, file layout, rendering behavior or tool configuration. | `npx skills add zn-craft/agent-skills --skill typescript-best-practices` |
| [vue-best-practices](skills/vue-best-practices) | Engineering guidance for Vue 3 applications, including template, component and other runtime behavior across the Vue ecosystem. Apply it when a task creates, changes or reviews that code. It is not for build configuration, CSS writing, test configuration or language-level JS/TS rules. | `npx skills add zn-craft/agent-skills --skill vue-best-practices` |

## Adding a skill

```bash
node scripts/new-skill.mjs my-skill --resources references
node scripts/validate-skills.mjs
node scripts/score-skills.mjs skills/my-skill
```

The scaffold creates `skills/my-skill/` and `zh/my-skill/` together. Fill in the TODOs in both `SKILL.md` files, get validation to zero errors and the score to at least 8.5, then register the skill in both README tables. The two copies are maintained in step; the full conventions live in [CONTRIBUTING.en.md](CONTRIBUTING.en.md).

## License

[MIT](LICENSE)
