---
slug: /generation/typescript
---

# TypeScript Output

```bash
skelc gen ts --api \
  --skel-in ./skel \
  --ts-out ./generated/typescript
```

`--api` is required; omitting it or passing `--pub` is an error. skelc generates API service clients, their data dependencies, and explicitly public data and enums.

`gen ts --api`, `gen ts-package --api` and the Go API generators accept repeatable `--actor domain.NameActor` filters that select API services by their `for` audiences; see the [CLI reference](/docs/cli) for the selection and dependency rules.

## Deprecation Output

Generated declarations, fields, services, methods, and parameters use the `@deprecated` JSDoc tag. A Skel enum is generated as a string union, so an enum item's explanation remains beside its union branch but cannot produce an item-level TypeScript warning.

## Description Comments

A single-line description renders as an inline `/** ... */` comment above the declaration. A longer description keeps the multi-line comment block.

## vRPC Binary and CBOR

When methods contain `binary`, the TypeScript service client emits sparse vRPC wire schemas so `@yorun-ai/vrpc` can select CBOR automatically:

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

Generated wire schemas support nested data, nullable values, lists, every legal
map key, generics, and recursive references. UUID and enum keys use the
string-key wire shape. The business-facing type of `binary` stays `Uint8Array`,
and map types stay `Record`.

A Binary method carries its wire metadata automatically, so you never pass it
yourself; normal methods pass `options` straight through. The application supplies
the CBOR codec when creating its vRPC client -- neither generated code nor skelc
bundles one.

## Shared Types

A domain without API services can still generate a types-only API package. Local data dependencies are included without requiring `pub`. When generating TypeScript source, map cross-domain imports to the other domain’s API package with `--ts-import domain=package`.

## Generate a TypeScript Source Package

`skelc gen ts-package --api` writes the TypeScript sources and a `package.json`
that exports `./index.ts`. A TypeScript-aware build imports the service factory
by package name; the application supplies its own vRPC client.

Set the package name with `--ts-package-name`, or derive it from the domain with
an npm scope, a literal prefix, or both. For `demo.user`,
`--ts-package-scope @acme` yields `@acme/demo-userapi`; adding
`--ts-package-prefix skeled-` yields `@acme/skeled-demo-userapi`, and a prefix
alone yields an unscoped name. Names use lowercase letters, digits, dots,
underscores, and hyphens; the literal prefix accepts the same characters but not
`@` or `/`.

Supply external Skel contracts with `--skel-import domain=PATH` and their npm
imports with `--ts-import domain=package`, optionally appending `@version`, or
derive those imports from the same scope and prefix. Install the generated peer
dependencies, including `@yorun-ai/vrpc`, in the consuming project.

The output directory should be exclusively owned by skelc. Run the consuming project's typecheck, tests, and package build after generation.
