---
slug: /generation/typescript
---

# TypeScript 输出

```bash
skelc gen ts --api \
  --skel-in ./skel \
  --ts-out ./generated/typescript
```

必须传 `--api`；省略或传 `--pub` 都会报错。输出包含 API 服务客户端、所需数据依赖，以及显式公开的 data、enum。

`gen ts --api`、`gen ts-package --api` 与 Go 的 API 生成命令支持可重复的 `--actor domain.NameActor`，按服务的 `for` 受众筛选；筛选与依赖规则见 [CLI 参考](/docs/cli)。

## 弃用输出

生成的声明、字段、service、method 和参数会使用 `@deprecated` JSDoc tag。Skel enum 会生成字符串联合类型，因此 enum item 的解释会保留在对应联合分支旁边，但无法触发 item 级 TypeScript 弃用警告。

## 说明注释

单行说明会以行内 `/** ... */` 注释渲染在声明上方；更长的说明仍使用多行注释块。

## vRPC Binary 与 CBOR

TypeScript service client 会为包含 `binary` 的 method 生成稀疏的 vRPC wire schema，方便 `@yorun-ai/vrpc` 自动选择 CBOR：

```ts
import type { VrpcWireSchema } from '@yorun-ai/vrpc';

function createFileResultWireSchema(): VrpcWireSchema {
  return {
    kind: 'object',
    fields: () => ({
      content: { kind: 'binary' },
    }),
  };
}

export const FileApiServiceSpec = {
  serviceName: 'demo.file.FileApiService',
  methods: {
    ping: 'ping',
    upload: 'upload',
    download: 'download',
  },
  wire: {
    upload: {
      arguments: {
        kind: 'object',
        fields: () => ({
          content: { kind: 'binary' },
        }),
      } satisfies VrpcWireSchema,
    },
    download: {
      result: createFileResultWireSchema() satisfies VrpcWireSchema,
    },
  },
} as const;
```

生成的 wire schema 支持嵌套 data、nullable、list、所有合法 map key、泛型和递归引用，UUID 与 enum key 使用 string-key wire shape；`binary` 的业务类型仍然是 `Uint8Array`，map 的业务类型仍然是 `Record`。

Binary method 会自动携带 wire metadata，调用方无需自己传入；普通 method 直接透传 `options`。CBOR codec 由应用在创建 vRPC client 时提供，生成代码和 skelc 都不会内置。

## 共享类型

没有 API 服务的领域也可以生成纯类型 API 包。本领域的数据依赖会自动收集，无需声明 `pub`。生成 TypeScript 源码时，用 `--ts-import domain=package` 将跨领域导入映射到对应领域的 API 包。

## 生成 TypeScript 源码包

`skelc gen ts-package --api` 生成 TypeScript 源码和导出 `./index.ts` 的 `package.json`。TypeScript 构建按包名导入服务工厂，vRPC 客户端由应用自行提供。

用 `--ts-package-name` 指定包名，或由 domain 加 npm scope、字面前缀或两者推导。对 `demo.user`，`--ts-package-scope @acme` 得到 `@acme/demo-userapi`；再加 `--ts-package-prefix skeled-` 得到 `@acme/skeled-demo-userapi`；只给前缀则得到无 scope 的名称。名称使用小写字母、数字、点、下划线和连字符；字面前缀可包含同样字符，但不能包含 `@` 或 `/`。

外部 Skel 契约通过 `--skel-import domain=PATH` 提供，npm 导入用 `--ts-import domain=package` 映射（可追加 `@version`），也可用相同的 scope 和前缀推导。使用方需安装生成包声明的 peer 依赖，包括 `@yorun-ai/vrpc`。

生成目录建议由 skelc 独占。生成完后，运行项目自己的 typecheck、测试和打包流程。
