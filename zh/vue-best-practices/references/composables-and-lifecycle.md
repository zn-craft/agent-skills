# composables 与生命周期

## 什么时候提取 composable

- composable 封装可复用的有状态行为，不负责收纳每一组函数。纯格式化和计算留在普通函数里；行为只属于当前界面时留在组件里。
- composable 以 `useXxx` 命名，在 setup 或其他活跃作用域中调用，并在所有者仍活跃时同步调用。在任意 `await` 之后、事件中或脱离所有者的回调里调用，会失去预期的生命周期归属。
- 只返回调用方真正需要的 ref、computed 和动作。不要返回必须再次转换才能安全解构的响应式对象，也不要暴露只应由 composable 自己修改的内部字段。
- composable 可以只服务当前目录，也可以在项目内公开。公开后需要稳定契约；局部实现不需要没有用途的选项和抽象层。

## 响应式输入与输出

- 输入会变化时接收 ref 或 getter。在 computed、监听器或动作实际需要值时再读取，不要在 setup 时复制第一次读到的结果。
- 变化的值用 ref 返回，调用方可以继续保留响应性、向下传递或在模板中自动解包。
- 动作名说明结果，例如 `loadNextPage` 或 `resetDraft`。返回一个会暴露内部不变量的 setter，会让所有者以后更难修改。
- composable 返回多个值时，要看清它们的关系。一个状态值配合明确动作，通常比相互独立的加载和成功布尔值更安全。
- 不要意外创建模块级状态。在 composable 外声明的 ref 会被所有调用方共享。只有刻意设计成应用单例时才这样写，并处理 SSR 的请求隔离。

## 监听器

- 当前数据源可以直接算出结果时用 `computed`。监听器处理源变化后必须发生的外部效果，例如保存、请求、写存储或同步外部实例。
- 依赖明确时监听显式数据源或 getter。`watchEffect` 会立即运行，并追踪同步执行期间读取的响应式值；`await` 之后读取的值不会被追踪，所以依赖输入的异步流程通常使用显式监听。
- 监听范围要窄。深度监听一个大对象会订阅所有可达属性，无关字段变化也会执行。只监听效果真正需要的字段或派生值。
- 只有已知的嵌套修改确实应触发效果时才使用 `deep`。能通过替换被监听值或监听具体属性表达依赖时，优先这样做。
- 所有者不再活跃时停止监听。setup 中同步创建的监听器通常会随组件或作用域停止；在外部创建的监听器需要有明确所有者或使用 `stop`。
- 不要形成监听链：监听器 A 修改状态，B 观察到后再写第三个值。直接计算最终值，或者把整个转换交给一个负责先后顺序的动作。

## 效果与清理

- 定时器、事件监听、观察器、订阅、WebSocket 和第三方实例都要成对创建与清理。框架可以自动停止监听器，但不会替调用方移除这些资源。
- 每次监听执行启动的工作，在清理回调里取消或作废。可复用 composable 创建的资源用 `onScopeDispose`，这样放在 `effectScope` 中也能清理；行为直接绑定某个组件时可以使用组件生命周期钩子。
- `onMounted` 表示组件 DOM 已经可用。`onBeforeUnmount` 是释放组件自有资源的最后时机。keep-alive 组件使用 `onActivated` 和 `onDeactivated`；页面隐藏不一定代表已经卸载。
- `nextTick` 等待 Vue 完成待处理的 DOM 更新。只有代码需要操作更新后的 DOM 时才用它，不要把它当成数据或副作用的通用延迟。

composable 创建监听器时，把环境判断和清理放在同一处：

```ts
import { onScopeDispose, ref } from "vue";

export const useWindowWidth = () => {
  const width = ref(typeof window === "undefined" ? 0 : window.innerWidth);
  if (typeof window === "undefined") return { width };

  const update = () => {
    width.value = window.innerWidth;
  };

  window.addEventListener("resize", update);
  onScopeDispose(() => window.removeEventListener("resize", update));
  return { width };
};
```

## 模板引用与 DOM

- 模板引用在挂载后才有值。`v-if` 移除元素时它会变成 `null`，元素替换后也会重新赋值。元素可能不存在时，要处理引用为空的情况。
- 使用项目版本支持的模板引用 API。不要在服务端 setup 中读取 DOM，也不要在跨过异步边界后不检查就继续使用引用。
- 能用响应式模板绑定表达时，不要直接改 DOM。直接操作适合焦点管理、测量、媒体播放，以及 Vue 不控制内部结构的第三方组件。
- 把命令式初始化和清理放在一起。第三方组件接管某个区域后，Vue 不应再向同一区域渲染子节点。

