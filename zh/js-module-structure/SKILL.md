---
name: js-module-structure-zh
description: 决定 JS/TS 项目怎么划分目录和模块、每个模块目录由哪些文件组成、内容放在哪个文件，以及模块之间通过什么入口互相引用。新建、拆分、移动或重组模块和文件，或改变文件职责和模块边界时使用。后端项目不适用。
---

# JS/TS 模块化目录结构

本文回答三个问题：目录和模块怎么划分；模块目录由哪些文件组成、每类内容放在哪里；其他模块从哪里引用它。样式内容怎么写、第三方库如何导入、类型如何建模、组件如何拆分和业务逻辑如何实现，沿用项目约定。

一个目录就是一个模块。工具方法库、组件库，以及应用里的 api、store、hooks、utils、组件和页面共用这套分工。框架只改变主逻辑文件的名字和必要入口，不改变其他文件的职责。团队规范与这里冲突时沿用团队的，这里只给默认值。

## 落位流程

1. 修改已有模块前，查看主逻辑文件和同基名的 `.type.ts`、`.config.ts`、`.mock.ts`、样式及测试文件。已有同名文件就是对应内容的默认目标。
2. 新增内容属于已有兄弟文件时，直接写入该文件并从主逻辑引用；主逻辑里不再保留同名类型、配置或 mock 的副本。
3. 文件不存在时，只有实际出现了对应职责才创建。没有文件职责变化，就不新增、移动或拆分文件。
4. 功能修改也可能触发结构规划：先判断 Props、状态、映射、默认值、mock 等内容是否跨出主逻辑，再开始写实现。
5. 移动内容时同步修正 import/export；外部入口需要稳定时先补模块入口，再移动内部实现。

`xx.type.ts`、`xx.config.ts` 等文件不是待办清单。空文件、仅有一个 re-export 的文件、只为了补齐目录而存在的层级都不要建。

模块内的变量、运行期常量、默认值、映射、配置项和辅助方法一旦被命名或提取，默认放 `xx.config.ts`；主逻辑只保留主流程、渲染、交互、事件处理和编排。只在当前位置读取一次的字面量可以留在原处。

内容形成独立职责，或继续放 config 会混杂无关职责时，再按实际业务创建同级 `xx.<role>.ts`。`<role>` 按文件真正承担的职责命名，例如无状态通用工具或紧贴具体业务流程的辅助逻辑。不要预建文件或做成杂物桶；跨模块复用的工具方法提升为共享工具模块。

## 内容落位与文件职责

目录名和文件名用小驼峰：`userCard/userCard.ts`、`userCard/userCard.tsx`。代码里的组件标识符用大驼峰，否则 JSX 和模板会把它当原生标签。沿用仓库已有命名；同一个目录里不要混用风格。

| 内容 | 默认文件 | 何时使用 |
| --- | --- | --- |
| 实现、交互和模块主流程 | `xx.ts` / `xx.tsx` / `xx.vue` / `xx.js`，基名与目录名一致 | 模块始终先有主逻辑文件 |
| 只做 re-export 的公共入口 | `index.ts` / `index.js` | 模块需要被外部引用时。原生小程序把 `index.ts` 用作页面或组件主逻辑时，沿用框架要求 |
| `interface`、`type`、枚举、`as const` 取值表及派生类型 | `xx.type.ts` | 出现这些声明就放这里，不要求先被多处引用。JS 项目用 JSDoc `@typedef` 或仓库已有约定 |
| 模块内的变量、运行期常量、默认值、映射、配置项，以及辅助方法或纯函数 | `xx.config.ts` / `xx.config.js` | 内容一旦被命名或提取，默认放这里；不执行初始化、注册、IO 等副作用 |
| 具有独立职责的业务代码 | `xx.<role>.ts` / `xx.<role>.js` | 继续放在 config 中会让无关职责混杂时使用；`<role>` 按实际职责确定，只有内容确实存在时才创建 |
| mock 数据及生成函数 | `xx.mock.ts` / `xx.mock.js` | 测试、预览或联调需要 mock 数据时 |
| 纯静态数据 | `xx.json` | 数据要给非 TS 侧消费时。原生小程序不能 import JSON，数据写在 `.ts` 里 |
| 组件私有样式 | `xx.css` / `xx.module.css`，与组件同级同名 | 组件只有一份私有样式时 |
| 组件自身的多个私有样式，或组件库的私有样式 | 组件或模块目录下的 `styles/` | 单个组件有多个样式文件，或组件库需要集中管理私有样式时 |
| 应用共享或全局样式 | 项目源码下的 `styles/` | 样式服务多个模块或整个应用时 |
| 测试 | `xx.test.ts` / `xx.test.js` / JSX 测试 | 项目需要保存对应测试时 |

`.d.ts` 用于声明文件或第三方补充声明，不用它存放普通模块的内部类型。

用于限定合法取值的 `enum`、`as const` 取值表放 `xx.type.ts`；用这些取值生成文案、样式或默认结果的运行期映射放 `xx.config.ts`。

## 常见模块类型

| 模块 | 主逻辑怎么切 | 常见附带文件 |
| --- | --- | --- |
| 工具方法库 | 一个能力一个文件（`formatDate.ts`），目录名即能力名 | `index.ts`、`xx.type.ts`、`xx.test.ts` |
| 组件库 | 一个组件一个目录（`userCard/userCard.tsx`） | `xx.type.ts`（props）、`xx.config.ts`（尺寸 / 变体映射）、`xx.test.tsx` |
| api 模块 | 一个资源一个文件（`userApi.ts`） | `xx.type.ts`（请求 / 响应结构）、`xx.mock.ts`、`index.ts` |
| store 模块 | 一个 store 一个文件（`useUserStore.ts`） | `xx.type.ts`（state / action 类型）、`xx.mock.ts`（初始 state 工厂） |
| hooks / utils 模块 | 一个能力一个文件（`useXx.ts`、`xx.ts`） | `xx.test.ts`、`xx.type.ts` |
| 页面 | 一页一个目录，入口文件名跟框架的路由约定（原生小程序是 `index.ts`） | `xx.config.ts`（页面级常量）、`xx.mock.ts`（预览数据） |

判断依据始终是"这段内容属于哪种职责"，而不是"它像不像前端组件"。

## 规划示例

已有组件只有 `userCard.tsx`，功能修改要求增加一组受约束的状态、状态文案和样式：

- 状态联合类型、`as const` 取值表及 Props 放进新建的 `userCard.type.ts`。
- 状态到文案和样式名的固定映射放进新建的 `userCard.config.ts`。
- `userCard.tsx` 只保留渲染、事件和把映射用到界面上的实现。
- 如果文案格式化或动作派生形成独立职责，创建 `userCard.<role>.ts`，按实际职责选择 `<role>`，无论它承担的是无状态格式化还是卡片动作逻辑；只创建需要的文件。
- 模块要被外部引用时，再补入口文件统一导出组件和公共类型。

如果这些兄弟文件已经存在，就修改对应文件，不在 TSX 里另写一份。

## 导出与引用

- 模块入口只导出，不写实现；TS 项目使用 `index.ts`，JS 项目使用 `index.js`。父入口按需选择要公开的子模块，用 `export * from` 完整转发选中的子模块入口；子模块入口决定自己公开哪些成员。入口与平级文件同层时，按需显式导出公开的具名导出或默认导出，不转发整个文件。两类来源可以同时出现：

```ts
// src/user/index.ts
export * from "./profile";
export * from "./settings";
export { UserAvatar } from "./userAvatar";

// src/user/profile/index.ts
export { ProfileCard } from "./profileCard";
export type { ProfileCardProps } from "./profileCard.type";
```

- 模块内部文件互相引用时用相对路径直连目标文件，不经过入口，避免循环依赖。
- 对外只认模块入口：外部要用的东西都在这里导出，外部也只用它引用（`import { xx } from "@/modules/user"`），不要写 `from "@/modules/user/impl/detail"`。绕过入口深挖内部文件会让依赖跨层成环，对方目录一动还会波及所有调用方。
- 具名导出优先；框架或加载机制要求默认导出时（路由 / 懒加载、页面入口等）才用 `export default`。导出顺序：方法 / 组件 → 类型 → 常量，类型用 `export type { ... }` 单独一行。
- 模块入口是对外契约，库和包的导出面等于兼容性承诺。改变子模块入口导出的成员属于公开 API 变更。重构时先补入口再移动实现，外部 import 路径就不用改。
- 模块下的子目录（`components/`、`hooks/`、`composables/`、`utils/`）沿用同一套文件分工。
- 测试文件默认与实现同级；仓库已有 `__tests__/` 约定时沿用仓库的。

## 需要用户拍板时

- 先读项目里的 `.agents/skill-memory/js-module-structure.md`，命中就照做、不再问。
- 只在这类答案会影响整个仓库时问：目录与文件用哪种命名风格、是否给每个模块补入口、类型文件放模块内还是公共目录。
- 问完把结论和一句理由写进该文件，一行一条「结论 —— 一句理由」，不抄对话。
- 其余按现状定：单个模块叫什么、某个文件放哪、这个模块要不要 `.mock.ts`。

## 继续读

- React 项目（组件、页面、hooks）：读 [references/react.md](references/react.md)
- Vue 项目：读 [references/vue.md](references/vue.md)
- 小程序（原生 / Taro / uni-app）：读 [references/miniprogram.md](references/miniprogram.md)。注意原生小程序的 `index.json` 是框架配置文件，不是数据文件。
- 工具方法库、组件库：读 [references/library.md](references/library.md)
- api、store、hooks、utils 等不带界面的模块：读 [references/non-ui-modules.md](references/non-ui-modules.md)
- 重构、归整目录：读 [references/refactor.md](references/refactor.md)
