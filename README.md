[中文](README.md) | [English](README.en.md)

# Agent Skills

[![skills.sh installs](https://skills.sh/b/zn-craft/agent-skills)](https://skills.sh/zn-craft/agent-skills) [![Validate skills](https://github.com/zn-craft/agent-skills/actions/workflows/validate-skills.yml/badge.svg)](https://github.com/zn-craft/agent-skills/actions/workflows/validate-skills.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

可复用的 Agent Skill 集合，按单条安装，不用克隆整个仓库。

仓库里是两棵一一对应的树：`skills/<name>/` 是英文版，也是对外的默认版本；`zh/<name>/` 是中文版，作为开发和校对源保留。两边目录结构和文件名完全一致，改一边就要同步另一边。

英文版会被安装器和目录站默认收录；中文版不在 `skills/` 下，不会占用推广位，但可以按路径单独安装，装出来是 `<name>-zh`。

## 安装

装指定的一条，需要 Node 18+：

```bash
npx skills add zn-craft/agent-skills --skill js-module-structure
```

不写 `--skill` 会列出全部英文版让你挑。加 `-g` 装到用户级目录，这台机器上的所有项目都能用；不加则只装进当前项目。

中文版不在默认列表里，要按路径装：

```bash
npx skills add zn-craft/agent-skills/zh/js-module-structure
```

不想装 Node，或者要自己指定落点目录，用安装脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/zn-craft/agent-skills/main/scripts/install-skill.sh | bash -s -- js-module-structure --agent claude
```

`--agent` 指定装给哪个 agent，`codex`、`claude`、`cursor` 都行，默认落点是该 agent 的用户级目录；装中文版加 `--lang zh`；加 `--project` 装进当前项目，`--dest` 直接指定目录，`--force` 覆盖已装的版本。`--agent` 和 `--dest` 都不给会报错退出，脚本没有默认 agent。

Windows 用 `scripts/install-skill.ps1`，参数一样：

```powershell
iwr https://raw.githubusercontent.com/zn-craft/agent-skills/main/scripts/install-skill.ps1 -OutFile $env:TEMP\install-skill.ps1
powershell -ExecutionPolicy Bypass -File $env:TEMP\install-skill.ps1 js-module-structure -Agent claude
```

下载来的 `.ps1` 带网络标记，会被 RemoteSigned 之类的执行策略挡下；`-ExecutionPolicy Bypass` 只对这一次运行生效，或者先跑一次 `Unblock-File`。

克隆过仓库的话，直接跑 `bash scripts/install-skill.sh js-module-structure --agent claude`，装中文版加 `--lang zh`。

## 已收录的 skill

新增 skill 后在这里登记一行，说明列抄中文版的 `description`；`description` 改了，本表和 [README.en.md](README.en.md) 要一起改。英文版还没有的 skill，安装列给的是中文版路径。

| Skill | 说明 | 安装 |
| --- | --- | --- |
| [code-comments](skills/code-comments) | 规定注释该写什么、什么时候必须写、什么时候删掉，以及旧注释怎么处置。写或改代码、配置文件时使用，也用于整理遗留注释。不管 lint 规则、注释格式化、API 文档生成和提交信息。 | `npx skills add zn-craft/agent-skills --skill code-comments` |
| [frontend-project-baseline](skills/frontend-project-baseline) | 给前端项目建立或修改工程化基线：包管理器与运行时约束、TypeScript、格式化与静态检查、环境变量、提交门禁、CI 必过项。新建项目定约束、存量项目接入 lint / 格式化 / 类型检查 / git hooks / CI、评审是否达标，或改 ESLint / Prettier / tsconfig / stylelint / husky / CI 配置时使用。与框架无关，单包与 monorepo 都适用，附探测脚本与可复制模板。不负责业务目录划分、产物优化与版本发布。 | `npx skills add zn-craft/agent-skills --skill frontend-project-baseline` |
| [js-best-practices](skills/js-best-practices) | 写、改或评审 JS/TS 代码时使用，规定语言层实现选择、运行时取舍、错误处理，以及导入语法和按需引入对产物体积的影响。不负责类型建模、模块结构、框架行为、样式写法或工具配置。 | `npx skills add zn-craft/agent-skills --skill js-best-practices` |
| [js-module-structure](skills/js-module-structure) | 决定 JS/TS 项目怎么划分目录和模块、每个模块目录由哪些文件组成、内容放在哪个文件，以及模块之间通过什么入口互相引用。新建、拆分、移动或重组模块和文件，或改变文件职责和模块边界时使用。后端项目不适用。 | `npx skills add zn-craft/agent-skills --skill js-module-structure` |
| [react-best-practices](skills/react-best-practices) | 任务涉及由 React 或生态库驱动的任何行为时使用，以判断并落实 React 实现选择，不论行为位于组件内还是组件外。不负责打包器配置、样式表、测试配置或语言层 JS/TS 决策。 | `npx skills add zn-craft/agent-skills --skill react-best-practices` |
| [style-conventions](skills/style-conventions) | 规定组件样式怎么写，覆盖作用域、变量、选择器、布局、主题、响应式与文件组织。新增或修改 CSS、CSS Modules、Tailwind 或小程序样式时使用。不负责样式检查工具配置、产物优化和视觉设计评审。 | `npx skills add zn-craft/agent-skills --skill style-conventions` |
| [typescript-best-practices](skills/typescript-best-practices) | TypeScript 的类型建模与写法决策。新建、修改、评审或重构 TS 代码时使用：类型怎么建（interface / type / 联合 / 枚举 / as const）、unknown 怎么收窄、any 与断言怎么过渡、错误与领域概念怎么用类型表达、严格度怎么取舍，以及 `.tsx` 和 `.vue` 的组件契约类型。不负责 JavaScript 风格、文件布局、渲染行为或工具配置。 | `npx skills add zn-craft/agent-skills --skill typescript-best-practices` |
| [vue-best-practices](skills/vue-best-practices) | 面向 Vue 3 应用的工程指导，覆盖模板、组件及 Vue 生态中的其他运行时代码。创建、修改或评审这些代码时使用。不适用于构建配置、CSS 写法、测试配置或语言层 JS/TS 规则。 | `npx skills add zn-craft/agent-skills --skill vue-best-practices` |

## 新增一个 skill

```bash
node scripts/new-skill.mjs my-skill --resources references
node scripts/validate-skills.mjs
node scripts/score-skills.mjs skills/my-skill
```

脚手架会同时建好 `skills/my-skill/` 和 `zh/my-skill/`。补全两份 `SKILL.md` 里留的 TODO，校验零错误、评分不低于 8.5，然后在两份 README 的表格里登记。两份内容要同步维护，完整约定见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

[MIT](LICENSE)
