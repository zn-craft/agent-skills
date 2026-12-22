# 引入方式与产物大小

处理 import 怎么写、哪些形式有利于打包器删除未使用代码，以及产物体积取舍。库的选择见 [objects-and-collections.md](objects-and-collections.md)，运行时热点见 [performance.md](performance.md)。

- 只取实际用到的导出，优先库支持的具名导入或公开功能子路径：`import { groupBy } from "lodash-es"`、`lodash/groupBy`、`date-fns/format`、`@mui/icons-material/Delete`。不要为了方便使用整包默认导入；除非需要整个命名空间或动态枚举成员，也不写 `import * as ns from "..."`。
- 图标、组件、图表这类大库通常提供按组件入口或按需注册方式，例如 `echarts/core`。照库文档选择公开入口，不要只用一个能力却从包根导入整个库。
- 具名导入或子路径只是给静态分析提供条件，不保证未用代码一定被删除。结果取决于包是否提供可分析的 ESM、模块是否有顶层副作用、`exports` 与 `sideEffects` 声明以及打包器配置。CJS 包或带副作用的入口更难删除；产物仍包含整个库时，先检查模块图和库文档，不要只改 import 语法。
- 只能使用包正式导出或文档提供的子路径。不要为了减小体积深入 `src/`、`internal/` 等未公开实现路径。
- 项目内部模块仍按项目入口引用；入口如何设计由项目结构决定。
- 按需引入不等于动态 `import()`：静态导入处理未使用代码，动态 `import()` 或打包配置用于拆分 chunk。按路由和大功能拆，不按函数拆，否则请求变碎、首屏多出多次往返。
