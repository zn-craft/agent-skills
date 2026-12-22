---
name: vue-best-practices-zh
description: 面向 Vue 3 应用的工程指导，覆盖模板、组件及 Vue 生态中的其他运行时代码。创建、修改或评审这些代码时使用。不适用于构建配置、CSS 写法、测试配置或语言层 JS/TS 规则。
---

# Vue 最佳实践

先看要改的组件和它的调用方，确认项目使用的 Vue 3 版本、既有 API 风格、数据层、路由和状态管理，以及代码是否会在服务端运行。项目现有写法适合当前版本时沿用，改动只覆盖任务需要的内容。

## 写法

- 新代码使用 `<script setup lang="ts">` 和组合式 API。已有 Options API 组件保留原结构，迁移单独处理。
- 新组件把只属于该组件的样式放在 `foo.vue` 旁的独立 `foo.module.css` 文件里，由脚本引入。新组件不添加 `<style>` 块。已有样式块保留，迁移单独处理。
- 模板描述界面。派生值用纯 `computed` 计算，用户动作写在对应事件处理函数里，响应式状态需要引起外部副作用时才用监听器。不要用一个监听器维持两份相等的状态。
- Props 向下传，事件向上报。`v-model` 明确双向契约，插槽承载结构化内容，provide/inject 向子树提供能力。不要修改 Props，也不要修改父组件仍持有的对象。
- 本 skill 决定 Props、emits、model、插槽与泛型组件的运行时契约，以及项目使用的 Vue 编译器是否支持对应宏。类型建模遵循项目 TypeScript 约定。
- 先确定状态归谁，再选 API。局部交互状态留在组件里，可分享、可恢复的视图状态放进 URL，真正跨路由的状态才进 store。服务端数据由请求层管理，除非界面确实需要单独维护一份客户端副本。
- 局部状态优先用 `ref`；属性总是一起变化的对象可以用 `reactive`。消费者需要独立的响应式绑定时，使用 `toRefs`、`storeToRefs` 或版本支持的 Props 解构。Vue 的响应式状态可以直接更新，不必照搬 React 的不可变更新。
- 可复用的有状态行为写进 `useXxx` composable，在 setup 或其他活跃作用域中调用。它负责清理自己创建的资源；输入会变化时，用 ref 或 getter 接收；向调用方明确返回所需的 ref 和动作。
- 请求跟随触发它的动作、路由变化或其他响应式输入。处理加载、空结果、失败以及取消或过期响应。沿用项目已有的请求和缓存层，不另加一套。
- 使用 Vue 的手工性能控制前先测量。先检查 key 是否稳定、监听是否过宽、响应式深度是否不必要。只有负载和性能记录说明值得时，才使用 `v-memo`、`shallowRef` 或 `markRaw`。
- 按场景补齐键盘、焦点、加载、空状态和失败行为。

修改时沿着相关交互走一遍。顺手去掉重复状态、监听链和没有清理的资源，保持改动之外的行为不变。

## 按需阅读

日常客户端改动先按上面的规则写，遇到具体问题时再打开对应文档。

### 日常工作

| 问题 | 文件 |
|---|---|
| 响应式、状态归属、store、路由和派生值 | [响应式与状态](references/reactivity-and-state.md) |
| 组件职责、内部顺序、Props、事件、`v-model`、插槽和 provide/inject | [组件与通信](references/components.md) |
| 复用有状态行为、生命周期、监听器、模板引用和清理 | [composables 与生命周期](references/composables-and-lifecycle.md) |
| 请求、加载和失败状态、竞争、缓存与服务端数据 | [数据与异步](references/data-and-async.md) |
| 渲染开销、大集合、懒加载和手工性能控制 | [渲染与性能](references/performance.md) |
| 表单、弹窗、焦点、键盘、过渡和 Teleport | [Web 交互](references/web-ui.md) |

### 环境与版本

| 问题 | 文件 |
|---|---|
| 代码会在服务端渲染或在浏览器中 hydration | [SSR 与 hydration](references/ssr-and-hydration.md) |
| 编译器宏或组合式 API 可能因 Vue 3 版本而不同 | [版本差异](references/compatibility.md) |

## 需要确认的业务行为

动笔前先读目标项目的 `.agents/skill-memory/vue-best-practices.md`，命中且仍符合代码的记录直接照做。只有需求、实现和记录都没有答案，并且不同选择会改变用户看到的行为时再提问，例如翻页后是否保留勾选、关闭弹窗后是否保留草稿。

只记录长期成立的决定，每条写一个结论和一句理由。文件不存在时新建，决定变化时在原处更新。
