# 数据与异步

## 服务端数据放在哪里

- 应用已有请求与缓存层时，服务端数据归它管理。Pinia 或其他客户端 store 适合应用自己拥有的状态，例如本地草稿、选择和业务流程。
- 把响应复制进 store 会产生两份可能不一致的数据。只有客户端会独立编辑响应、离线功能需要副本，或 store 负责需要稳定快照的流程时才复制。
- 请求缓存按现有库的能力处理去重、重试、过期数据和重新获取。不要再在 Pinia 中为同一批记录维护第二套缓存。
- 简单的一次性请求可以直接用普通异步函数，但仍要明确所有者、处理失败并防止过期结果覆盖。它不需要为此增加一个新框架。

## 跟随触发动作

- 提交按钮从对应动作启动写请求。页面或路由加载可以在路由或所需输入激活时发起读取。不要在每次组件渲染时启动无关工作。
- 查询条件具有响应性时，监听明确的查询值或 getter。首次加载可以通过监听器立即执行，但前提是这符合路由生命周期和 SSR 行为。
- 触发条件和查询值放在一处。不要先把路由筛选复制到 ref，监听后写进第二个 ref，再监听第二个 ref 发请求。
- 输入内容和已提交查询在不同时间变化时，把它们分开保存。只有等待符合交互选择时才给输入防抖；提交搜索或选择筛选项不需要输入延迟。
- 筛选由 URL 管理时，按预期的历史行为更新 URL，再从它派生请求。短暂变化的输入适合替换当前记录，只有前进后退应返回该视图时才新增历史记录。
- 请求进行时，如果用户还需要继续输入，就保留输入。重新获取期间旧结果继续显示、换成加载状态还是禁用操作，属于交互决定，应保持一致。

## 表达请求结果

- 把加载、空结果、失败和成功表达清楚，让模板无法同时展示相互矛盾的操作。成功但没有数据不是错误；刷新失败时仍可能有值得继续展示的旧数据。
- 最新有效数据与当前请求同时有用时，将它们分开保存。这样后台刷新失败后，用户正在阅读的内容不会消失。
- API 返回的业务校验是表单可以展示的数据。意外异常记录上下文，并留下重试或恢复路径。用户需要修改某个字段或重试时，不要只弹一个通用提示。
- 写请求在仍可再次提交期间属于进行中。根据业务使用禁用按钮、进行中保护或幂等键防止重复提交；只显示加载图标不能阻止第二次请求。

## 竞争、取消与共享请求

- 多个请求可能乱序返回时，只有最新且仍相关的结果可以更新视图。请求支持取消时使用 `AbortController`，并用请求序号或令牌作为后备。
- 只取消归发起组件或监听器单独所有的请求。共享请求缓存为多个消费者持有时，由缓存决定何时取消或保留。
- 清理回调可以取消本次监听执行启动的工作，但不能误取消其他消费者共享的查询。加取消逻辑前先明确请求归谁。
- 缓存无法取消时，把结果与发起它的输入比较。旧筛选条件返回较慢时，不能覆盖当前行。

组件自己拥有的搜索请求，把取消和所有权放在同一处：

```ts
import { onScopeDispose, ref } from "vue";

const isStringArray = (value: unknown): value is string[] =>
  Array.isArray(value) && value.every((item) => typeof item === "string");

export const useUsers = () => {
  const rows = ref<string[]>([]);
  const status = ref<"loading" | "success" | "error">("loading");
  let activeController: AbortController | undefined;

  const loadUsers = async (query: string) => {
    activeController?.abort();
    const controller = new AbortController();
    activeController = controller;
    status.value = "loading";

    const url = new URL("/api/users", window.location.origin);
    url.searchParams.set("q", query);

    try {
      const response = await fetch(url, { signal: controller.signal });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const payload: unknown = await response.json();
      if (!isStringArray(payload)) throw new Error("Unexpected users response");
      if (controller.signal.aborted) return;
      rows.value = payload;
      status.value = "success";
    } catch (error) {
      if (!controller.signal.aborted) {
        console.error("Failed to load users", error);
        status.value = "error";
      }
    } finally {
      if (activeController === controller) activeController = undefined;
    }
  };

  onScopeDispose(() => activeController?.abort());
  return { rows, status, loadUsers };
};
```

## 缓存与重试

- 沿用数据层已有的缓存 key 和失效规则。所有会改变服务端结果的输入都必须进入 key。
- 只对有界次数的临时读取失败重试，并设置有用的等待时间。非幂等写操作除非服务端支持幂等，否则不要自动重试。
- 缓存生命周期跟随所有者：页面数据可以随路由存在，跨路由共享的记录进入共享缓存，尚未保存的表单输入属于表单草稿。
- 缓存可以在刷新时保留旧数据。界面要说明数据是否过期，或者阻止依赖当前值的操作。

