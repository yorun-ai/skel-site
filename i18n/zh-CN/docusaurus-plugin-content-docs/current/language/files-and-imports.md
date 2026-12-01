---
slug: /files-and-imports
---

# 文件与导入

skelc 的输入接受单个 `.skel` 文件，或代表一个 domain 的目录。实际项目用目录：声明按职责拆开，但仍然属于同一个契约。

## 每个文件都先声明 Domain

```skel
domain commerce.order
```

同一次输入加载的所有文件必须声明同一个 domain。目录模式下必须包含 `domain.skel`，而且这个文件只能放 domain 声明、可选的 `@desc` 和 import：

```skel title="skel/domain.skel"
@desc("订单领域契约")
domain commerce.order
```

其余声明放到其他文件：

```text
skel/
├── domain.skel
├── model.skel
├── permissions.skel
└── service.skel
```

skelc 按文件名顺序读取可见的 `.skel` 文件，隐藏文件、子目录和其他扩展名会被忽略。文件顺序只影响诊断与输出的稳定顺序，不影响声明之间的可见性。

## 导入其他 Domain

`import` 写在 domain 之后、顶层声明之前：

```skel
domain commerce.order

import identity.user
import commerce.catalog as catalog

data Order {
    buyer: identity.user.UserSummary
    items: list<catalog.ProductRef>
}
```

没有 `as` 时，引用使用完整 domain 名，例如 `identity.user.UserSummary`；声明 `import identity.user as user` 后，引用使用显式别名，例如 `user.UserSummary`。别名是可选的：末段同名的两个 domain 也可以不带别名直接导入并引用。

别名不能与当前 domain 的完整名称或其他导入 domain 的完整名称相同，即使另一个导入也声明了别名。不同导入 domain 不能共用同一个引用限定名。这些规则在整个输入的所有文件之间统一检查，不受 import 顺序影响，也不需要加载依赖。只保留完整 domain 名：`identity.user` 不会占用 `user`。跨文件重复导入同一 domain 并使用同一别名是允许的。原名被保留以避免冲突，不代表声明别名后仍可通过原名引用。

`import` 表达的是逻辑依赖，不包含文件系统路径。`skelc check` 和语言服务器只校验当前输入，跨 domain 符号保持未解析，因此检查时只需提供源文件：

```bash
skelc check --skel-in ./order/skel
```

生成阶段会校验完整的 import 图。按下面的示例，通过可重复的 `--skel-import` 提供物理路径。每个映射指向的契约，其声明的 domain 必须与映射键一致；你需要提供完整的传递依赖图，domain 之间的循环导入会被拒绝。

## 分开管理语言包路径

Skel 路径用于解析契约类型，生成的 Go 或 TypeScript 还需要自己的包映射：

```bash
skelc gen go-module \
  --skel-in ./order/skel \
  --skel-import identity.user=./user/pub/skel \
  --go-import identity.user=example.com/contracts/user \
  --go-out ./order/skeled \
  --go-module-path example.com/contracts/order
```

| 名称 | 示例 | 用途 |
| --- | --- | --- |
| Domain | `identity.user` | Skel 身份与兼容性 |
| 源码映射 | `identity.user=./user/pub/skel` | skelc 输入加载 |
| 包映射 | `identity.user=example.com/contracts/user` | 生成代码的 import |

仓库目录结构不要写进 domain 名。文件移动或构建环境变化时，domain 应该保持稳定。

## 依赖公共契约

消费方应该读取生产方生成的公共 Skel，而不是完整的内部源码。跨 domain 引用会受到公共边界约束，私有声明不会意外漏到另一个 domain 里去。

接下来阅读[类型与数据](/docs/types-and-data)，生成可导入契约的话参考[公共契约](/docs/generation/public-contracts)。
