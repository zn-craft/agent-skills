# 小程序

## 原生微信小程序

```text
pages/userCard/            # 组件放 components/userCard/
├── index.ts               # 页面 / 组件逻辑
├── index.wxml
├── index.wxss
├── index.json             # 框架配置：usingComponents、component: true 等
└── index.config.ts        # 模块变量、业务常量、默认值与辅助方法
```

- **`index.json` 是框架配置文件，不能拿来放数据**。原生小程序不能 import JSON 文件，业务数据写在 `index.ts` 或同名 `.ts` 里，不要放 `xx.data.json`。Taro / uni-app 走构建链，可以正常 import JSON。
- 模块内的变量、运行期常量、默认值和辅助方法默认放 `index.config.ts`。其中某项形成独立职责时，再增加按职责命名的同级文件 `index.<role>.ts`；`<role>` 按实际职责确定，不要提前创建多个变体。
- 目录沿用框架的小驼峰约定（`userCard/`、`orderDetail/`），不要改成大驼峰，否则和 `app.json` 里的路由对不上。
- 组件目录默认用框架要求的多文件结构，不要为了统一而改成 `userCard.ts` 单文件。
- `.mock.ts` / `.type.ts` / `.test.ts` 的规则与 Web 侧一致，按需生成。
- `pages/` 下的目录是路由入口，改目录名要同步 `app.json`。

## Taro

- 用 React 规则：`index.tsx` 主逻辑，`index.config.ts` 是**页面 / 组件编译配置**（`navigationBarTitleText` 等）。
- 因为 `xx.config.ts` 这个位置被框架占用，业务变量、运行期常量和默认值改用 `xx.<role>.ts`，`<role>` 按实际内容确定，避免两者混在一起；类型与 `as const` 取值定义仍放 `xx.type.ts`。辅助方法也按实际职责使用 `xx.<role>.ts`。

## uni-app

- 用 Vue 规则，`pages.json` 管路由与窗口配置，组件目录结构与 Vue 一致。
- 模块内的变量、运行期常量、映射、默认值和辅助方法默认放 `xx.config.ts`。其中某项形成独立职责时，再使用按职责命名的同级文件 `xx.<role>.ts`。
- 平台差异收敛到 `xx.config.ts` 或平台分支文件（`xx.weapp.ts` / `xx.h5.ts`），不要在主逻辑里散落 `#ifdef`。

## 通用

- 页面和组件是两类目录：路由页放在 `pages/`，可复用组件放在 `components/`，不要把组件藏进页面目录。
- 小程序包体积敏感，能进主包的公共代码放 `utils/` / `components/`，只在少数场景用的代码按分包组织。
