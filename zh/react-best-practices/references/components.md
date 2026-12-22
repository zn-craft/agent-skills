# 组件设计

## 职责与边界

- 新组件默认写成函数组件，需要状态或订阅时用 Hooks。维护已有类组件时沿用现有结构，迁移单独安排。
- 组件围绕内聚的 UI 职责或业务流程组织；一个组件可以包含多个紧密相关的状态和子区域。
- 按业务职责、状态所有权、变化原因和独立测试 / 错误恢复边界拆分，不按行数、JSX 层级或 State 数量机械拆分。
- 函数长度、嵌套深度、Props 数量和布尔 Props 数量只是复杂度预警，不是自动重构阈值；这一条只管组件，普通函数与工具函数的拆分按项目语言层规范判断。
- 独立 UI 可提组件；可复用状态逻辑可提 Hook；纯计算和格式化用普通函数。
- 要拆子组件时，提到父组件函数外。只在本文件使用时可以留在同一文件，按项目约定决定是否单独建文件。在父组件内重新定义子组件会让子树重新挂载，丢掉局部状态。

## 内部顺序

- 先写组件签名与 Props，再写局部 ref、state 和自定义 Hook。所有 Hook 都在组件顶层无条件调用。
- 接着写派生值、动作与事件处理函数，再写 Effect，最后返回 JSX。动作放在 Effect 前，因为 Effect 可能调用某个动作，或把它放进依赖数组；箭头函数在声明前不可用。
- `useMemo` 跟着它服务的派生值，`useCallback` 跟着它稳定的动作。只有项目已经测量出需要，或现有 API 契约要求稳定引用时才加入。
- 复杂组件先保持 Hook 调用顺序固定，再把非 Hook 的状态计算和处理函数按业务关注点分组。不要为了按类型排版，把同一功能散落在多个相隔很远的位置。
- JSX 保持声明式。格式化、筛选和状态转换放在派生值或处理函数里；简单展示条件可以留在 JSX 中。
- 用空行区分阶段。只有名称本身看不出边界时，才加分区注释。

下面的骨架按这个顺序组织：

```tsx
import { useEffect, useState } from "react";
import type { ReactElement } from "react";

interface IOrderSummaryProps {
  title: string;
  onClose: () => void;
}

const OrderSummary = ({
  title,
  onClose,
}: IOrderSummaryProps): ReactElement => {
  const [isExpanded, setIsExpanded] = useState(false);

  const normalizedTitle = title.trim();
  const toggleLabel = isExpanded ? "收起" : "展开";

  const handleToggle = () => {
    setIsExpanded((expanded) => !expanded);
  };

  useEffect(() => {
    document.title = normalizedTitle;
  }, [normalizedTitle]);

  return (
    <section>
      <h2>{normalizedTitle}</h2>
      <button type="button" onClick={handleToggle}>
        {toggleLabel}
      </button>
      <button type="button" onClick={onClose}>
        关闭
      </button>
    </section>
  );
};

export { OrderSummary };
```

## Props 与受控模式

搜索栏和表格共用筛选条件时，页面持有条件，搜索栏负责触发修改。表格收到筛选后的行即可。下面以本地过滤为例。

```tsx
const [keyword, setKeyword] = useState("");
const visibleUsers = users.filter((user) => user.name.includes(keyword));

return (
  <>
    <UserSearch value={keyword} onChange={setKeyword} />
    <UserTable rows={visibleUsers} />
  </>
);
```

- Props 表达调用方真实需求；事件 Props 用 `onXxx`，内部处理函数可用 `handleXxx`。Prop 名用 camelCase，值是组件类型时用 PascalCase，如 `Component={Row}`。
- 不要把 `style`、`className` 这类 DOM 名当业务语义用，例如用 `style="dark"` 传主题，改用语义化名称。组件包裹根元素时透传 `className` 是常规做法，不在此列。
- 受控组件由调用方提供 `value` / `checked` 与回调；非受控组件使用 `defaultValue` / `defaultChecked`。避免维护与外部值同步的镜像 State。
- 若多个 Props 组合会形成互相矛盾的状态，评估判别式联合、组合 API 或拆分组件。
- Props 多不必然设计差；先检查重复职责、配置爆炸和业务耦合。

## 组合与复用

- 复杂内容优先考虑 `children` 或具名组合，而不是持续增加配置 Props。
- 相同外观不等于相同业务语义。抽象稳定行为与规则，不把差异转移到大量 `variant` / 布尔开关。
- 不必等到第三次重复才抽象；两个场景已共享稳定规则就可能值得抽。反之，多次相似也不代表应该合并。
- 包装第三方组件的价值在于统一 API、隔离供应商或增加业务语义，不是无条件多包一层。

## 组件通信

- 父子通信优先 Props 下传、回调上抛；子组件不直接修改父级传入对象。
- 兄弟组件共享状态时先找共同所有者；只有深层消费者确有共享需求时再评估 Context / Store。
- Context 反映真实共享范围，不为减少几层 Props 透传而引入；高频更新时关注消费者范围和订阅粒度。

## 决策检查

拆分前问：职责是否独立？是否有自己的状态 / 交互 / 错误恢复？是否有独立变化原因？拆分是否让调用方更清楚？如果答案是否定的，先保持简单。
