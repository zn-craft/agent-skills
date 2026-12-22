# 组件与通信

## 职责与边界

- 一个组件围绕一项界面职责或业务流程组织。多个紧密相关区域和状态值如果因为同一个原因变化，可以留在一起。
- 某项职责有自己的状态、交互或失败恢复方式，或者拆出后调用方更清楚时再拆。行数、模板层级和 Props 数量只是需要检查的信号，不是自动阈值。
- 可复用的有状态行为写进 composable，纯格式化和计算留在普通函数里。没有独立行为的复用标记可以成为组件，但仅凭标记重复不足以决定抽象。
- 单文件组件里把脚本、模板和样式职责分清。新组件用 `<script setup>`；只被当前文件使用的局部子组件可以留在同一文件。已有 Options API 组件保留原结构。
- 只属于该组件的样式放在 `foo.vue` 旁的 `foo.module.css` 中，由脚本引入。下面示例只保留脚本和模板，使组件通信不依赖具体样式。
- 文件名用小驼峰，组件标识符用大驼峰：`searchField.vue` 导出 `SearchField`，模板渲染 `<SearchField />`。

## 内部顺序

- 新 `.vue` 文件把 `<script setup>` 放在 `<template>` 前。样式留在由脚本引入的独立 CSS Module 中。现有项目已有不同块顺序时沿用。
- 脚本先写 import，再写组件契约：组件使用到 `defineOptions`、`defineProps`、`defineEmits`、`defineModel` 和 `defineSlots` 时放在这里。
- 接着写局部状态、由 `computed` 得到的派生值、动作与事件处理函数，最后写监听器和生命周期钩子。`defineExpose` 放在末尾，因为它暴露前面定义的值。
- 组件包含多项业务时，把相关工作放在一起。默认阶段顺序适合小组件；复杂组件按每项业务组织状态、派生值和动作，不要把同一功能散落在多个相隔很远的位置。
- 动作放在会调用它的监听器和生命周期钩子之前。这符合代码之间的依赖，也不需要依赖声明提升。
- 模板保持声明式。复杂筛选、格式化和状态转换放在 computed 或动作里；简单展示条件可以留在模板中。
- 用空行区分阶段。只有名称本身看不出边界时，才加分区注释。

下面的骨架按这个顺序组织：

```vue
<!-- orderSummary.vue -->
<script setup lang="ts">
import { computed, ref } from "vue";
import styles from "./orderSummary.module.css";

const props = defineProps<{ title: string }>();
const emit = defineEmits<{
  (event: "close"): void;
}>();

const isExpanded = ref(false);
const normalizedTitle = computed(() => props.title.trim());
const toggleLabel = computed(() => (isExpanded.value ? "收起" : "展开"));

const toggleExpanded = () => {
  isExpanded.value = !isExpanded.value;
};
const close = () => emit("close");
</script>

<template>
  <section :class="styles.orderSummary">
    <h2 v-text="normalizedTitle"></h2>
    <button type="button" v-text="toggleLabel" @click="toggleExpanded"></button>
    <button type="button" @click="close">关闭</button>
  </section>
</template>
```

## Props、事件与 v-model

- Props 描述组件真正需要的输入。传业务值，不要把原始 `style` 或 `class` 当成语义 API，同时保留包装组件正常的属性透传。
- 为 Props 声明类型和明确默认值。对象和数组默认值使用工厂创建，避免不同实例共享同一个对象。
- 子组件通过已声明的事件请求修改。不要修改 Props 或父组件仍持有的嵌套对象。事件名说明发生了什么，由父组件决定怎样更新自己的状态。
- 一个具名值有清晰的读取和修改契约时使用 `v-model`，例如输入值、勾选状态或面板是否可见。明确更新行为，不要再维护一个会与 Prop 悄悄分叉的内部值。
- 多个需要协同的值或含义不同的命令，使用具名 Props、事件或 composable 契约。不要用一个带很多布尔开关的对象模型承载所有情况。
- 表单提交和字段更新是不同动作。让所有者能看到校验与提交结果，不要把请求藏在输入组件内部。

下面的字段只更新一个具名值，已提交查询仍归表单所有者：

```vue
<!-- searchField.vue -->
<script setup lang="ts">
defineProps<{ modelValue: string }>();
const emit = defineEmits<{
  (event: "update:modelValue", value: string): void;
}>();

const update = (event: Event) => {
  const input = event.currentTarget;
  if (!(input instanceof HTMLInputElement)) return;
  emit("update:modelValue", input.value);
};
</script>

<template>
  <label>
    关键词
    <input :value="modelValue" type="search" @input="update" />
  </label>
</template>
```

```vue
<!-- searchForm.vue -->
<script setup lang="ts">
import { ref } from "vue";
import SearchField from "./searchField.vue";

const keyword = ref("");
const committedKeyword = ref("");
</script>

<template>
  <form @submit.prevent="committedKeyword = keyword.trim()">
    <SearchField v-model="keyword" />
    <button type="submit">搜索</button>
  </form>
</template>
```

## 插槽与组合

- 插槽承载结构化内容和布局决定。作用域插槽把调用方渲染每一项所需的数据传出去，但不应成为把业务逻辑移进模板的理由。
- 组件负责某个可选区域的摆放时，可以提供后备插槽。调用方主要需要提供标记时，不要改成一个庞大的配置对象。
- 抽象具有稳定含义的行为。两个区域看起来相似，但会因不同业务原因变化时，不必合并。包装第三方组件只有在隔离其 API 或增加业务含义时才值得。
- 共享状态的所有者要位于内容和展示组件之上。经过插槽传递不会改变状态归谁所有。

## provide 与 inject

- 子树共享一项能力，而逐层传 Props 只会增加中间层负担时，使用 provide/inject。表单、表格控制器和布局上下文都是常见例子。
- 用有类型的 symbol key 提供聚焦的能力：可读状态用 ref，动作提供函数。消费者不应依赖提供方无关的内部细节。
- 后代保持挂载时，提供的值也可能变化。消费者需要跟随变化时提供响应式状态，并说明这项能力是必需还是可选。
- 不要把注入当成隐藏的全局 store。互不相关的路由和组件需要同一个值时，应把状态交给 store 或请求层。

## 属性与组件根节点

- 单根组件会让属性自动透传到根节点。多根组件或刻意添加包装层时，要明确属性与监听器应该落到哪里；只有为了让目标位置明确时才使用 `inheritAttrs` 和 `$attrs`。
- 组件契约较窄时，不要盲目转发所有监听器和属性。会改变视觉行为的属性通常应成为具名 Prop。
- 组件上的 key 决定 Vue 是否保留实例。改变 key 会重置局部状态和订阅，只有这次重置具有业务含义时才这样做。

