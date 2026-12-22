# Vue 组件与 composable 类型

管 `.vue` 文件和 composable 的类型契约。宏在哪个版本可用、运行时行为怎样，按项目 Vue 版本和组件约定处理；这里只管这些契约暴露的类型。

## 类型契约放在哪

- 共享的 Props、emits、model、插槽和公开实例类型写进组件模块的 `xx.type.ts`，沿用项目模块结构。
- 共享类型用 `import type` 引入。基于类型的宏属于编译器语法，使用项目实际 Vue 编译器支持的声明形式。旧编译器无法解析导入的宏类型时，让该声明保持兼容，并把周边领域类型导出。
- 组件库已经公开 Props、事件、model 和插槽类型时直接复用，不凭记忆重新写一份更宽松的类型。
- 路由参数和查询值以字符串或字符串数组进入；先校验，再收窄成领域联合。接口数据仍从 `unknown` 开始，通过项目类型守卫后才成为 Props 值。

## Props 与默认值

Props 是对象契约：用 `interface`，沿用项目的 `I` 前缀。只有确实互斥的模式才用 `type` 联合。

```ts
/* userCard.type.ts */
export interface IUserCardProps {
  title: string;
  compact?: boolean;
  tags?: string[];
}
```

```vue
<script setup lang="ts">
import type { IUserCardProps } from "./userCard.type";

withDefaults(defineProps<IUserCardProps>(), {
  compact: false,
  tags: () => [],
});
</script>
```

- 默认值写进 `withDefaults`。对象和数组默认值使用工厂，避免不同组件实例共享同一个值。
- 不要用可选开关表达不能共存的状态。互斥模式写成判别式联合，或者拆组件。
- 包装其他组件时，只暴露包装组件真正支持的输入，不转发没有约束的类型。

## 事件与 model

逐个声明组件发出的事件和参数：

```ts
/* userCard.type.ts */
export interface IUserCardEmits {
  (event: "select", id: string): void;
  (event: "close"): void;
}
```

```vue
<script setup lang="ts">
import type { IUserCardEmits } from "./userCard.type";

defineEmits<IUserCardEmits>();
</script>
```

- 事件参数属于公开契约。不要把 `emit` 或其参数标成 `Function` 或 `any`。
- 编译器支持时，一个具名值只有简单读取和更新契约，可以用 `defineModel<T>`：

```vue
<script setup lang="ts">
const title = defineModel<string>("title", { required: true });
const open = defineModel<boolean>("open", { default: false });
</script>
```

- 泛型描述 model 的值，必填和默认值规则写进宏选项。需要校验、转换或同时协调多个值时，改用显式 Props 与 emits。
- model 使用具名领域类型时从模块的 `xx.type.ts` 导入；原始值不需要单独建别名。
- 编译器没有 `defineModel` 时，显式声明 `modelValue` Prop 和对应更新事件。

## 插槽

标清插槽向调用方提供的数据，不描述调用方渲染的标记：

```ts
/* userCard.type.ts */
export interface IUserCardSlots {
  default(props: { label: string }): unknown;
  empty?(): unknown;
}
```

```vue
<script setup lang="ts">
import type { IUserCardSlots } from "./userCard.type";

defineSlots<IUserCardSlots>();
</script>
```

- `defineSlots` 描述调用方的插槽契约；可选插槽写成插槽接口的可选成员。
- 返回值用 `unknown`，因为组件不控制调用方渲染的节点。不要借插槽类型把业务规则移进模板。
- 编译器没有 `defineSlots` 时读取 `useSlots`，公开插槽契约留在组件导出类型里。

## 模板 ref 与公开实例

使用准确的 DOM 元素类型，或子组件的公开实例类型：

```vue
<script setup lang="ts">
import { ref } from "vue";
import UserForm from "./userForm.vue";

const inputRef = ref<HTMLInputElement | null>(null);
const formRef = ref<InstanceType<typeof UserForm> | null>(null);
</script>
```

- DOM ref 以 `null` 起步，并写具体元素类型。已知更窄类型时，不要退成 `HTMLElement`。
- `InstanceType<typeof Child>` 描述 `defineExpose` 后的实例。只公开父组件真正需要的方法或值。
- 使用项目 Vue 版本支持的模板 ref API。不要用类型断言把仍可能为 `null` 的值强行写成非空。

## provide 与 inject

`InjectionKey<T>` 把 symbol 与它携带的值类型绑定：

```ts
/* currentUser.type.ts */
import type { InjectionKey, Ref } from "vue";

export type CurrentUserKey = InjectionKey<Ref<string>>;
```

```ts
/* currentUser.ts */
import type { CurrentUserKey } from "./currentUser.type";

export const currentUserKey: CurrentUserKey = Symbol("currentUser");
```

- key 的类型就是传给 `provide` 的值类型，包括它是 ref、只读值还是动作对象。
- 可选 `inject` 可能返回 `undefined`；确认存在，或提供明确默认值后再按必有值使用。
- 不要为了省事把 key 写成 `InjectionKey<any>`，要描述实际提供的契约。

## 泛型组件

调用方传入的一个类型同时约束多个 Props、emits 或插槽时才用泛型：

```ts
/* genericList.type.ts */
export interface IGenericListProps<T extends string | number> {
  items: readonly T[];
  selected: T;
}

export interface IGenericListEmits<T extends string | number> {
  (event: "select", value: T): void;
}
```

```vue
<script setup lang="ts" generic="T extends string | number">
import type {
  IGenericListEmits,
  IGenericListProps,
} from "./genericList.type";

defineProps<IGenericListProps<T>>();
defineEmits<IGenericListEmits<T>>();
</script>
```

- 泛型要连接多个契约才有价值。只有一个具体载荷的组件直接写该类型。
- 约束只描述组件会用到的那部分能力，不把整个领域模型塞进去。
- 编译器不支持泛型组件时，改用具体组件，或用共享类型包装。

## composable 输入与结果

会变化的输入接受值、ref 或 getter，公开 composable 给出具名结果：

```ts
/* userSearch.type.ts */
import type { MaybeRefOrGetter, Ref } from "vue";

export type SearchQuery = MaybeRefOrGetter<string>;

export interface IUserSearchResult {
  rows: Ref<string[]>;
  reload: () => Promise<void>;
}
```

```ts
/* userSearch.ts */
import { ref, toValue } from "vue";
import type {
  IUserSearchResult,
  SearchQuery,
} from "./userSearch.type";

export const useUserSearch = (
  query: SearchQuery,
  load: (query: string) => Promise<string[]>,
): IUserSearchResult => {
  const rows = ref<string[]>([]);

  const reload = async () => {
    rows.value = await load(toValue(query));
  };

  return { rows, reload };
};
```

- 使用项目 Vue 版本支持的响应式输入辅助类型。类型要让调用方知道可以传普通值或响应式源。
- composable 返回多个 ref 和动作时，导出具名结果接口，不把内部实现细节放进去。
- 导出的 composable 函数写返回类型；参数描述可接受的输入，不照抄内部创建的变量。
