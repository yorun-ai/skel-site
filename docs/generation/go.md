---
slug: /generation/go
---

# Go Generation

## Existing Module

```bash
skelc gen go \
  --skel-in ./skel \
  --go-out ./skeled
```

This mode writes Go source without creating a `go.mod`. Use it when the output lives inside the current module.

## Standalone Module

```bash
skelc gen go-module \
  --skel-in ./skel \
  --go-out ./skeled/golang \
  --go-module-path example.com/demo/user/skeled
```

Add `--go-pub-out` and `--go-pub-module-path` to produce a public module alongside the regular one. The regular module carries the full contract and server capabilities; the public module exposes clients and listeners for `pub` contracts, servers and emitters for `ext` contracts, and their dependent types.

## Collection Encoding and Validation

Generated Go code uses pointers for nullable collections, and generated modules
need Go 1.27.0 or later. Update the dependencies yourself when generating into an
existing module.

| Skel type | Generated Go type |
| --- | --- |
| `list<T>` | `[]T` |
| `list<T>?` | `*[]T` |
| `map<K, V>` | `map[K]V` |
| `map<K, V>?` | `*map[K]V` |

A nil pointer represents `null`. A non-nil pointer represents a collection,
including when the underlying slice or map is nil. With the v0.15 encoding
contract, nil slices and maps encode as empty arrays and maps in JSON and CBOR.
A non-nullable collection therefore needs no nil check: input `null` is accepted
without a generated validation error and encodes back as an empty collection.
A nullable reference to a type parameter, such as `TValue?`, maps to a pointer to
the instantiated type (`*TValue`).

Regenerate the packages together with the application when the generator or the
runtime changes, and test consumers with both JSON and CBOR where they are used.
Build the generated packages and the runtime that loads them with the same skelc
version.

## In-Process Rpc Value Isolation

A generated package needs no code for in-process isolation: Vine keeps arguments
and results of an in-process call apart from the caller and the handler, covering
the generated scalars, lists, maps, nullable values, and beans a Skel contract can
carry. Application code that needs its own copy of a generated bean uses
[`vbean.DeepClone`](https://pkg.go.dev/go.yorun.ai/vine/util/vbean).

The guarantee covers value isolation only. JSON or CBOR encoding, transport
normalization, custom marshal/unmarshal methods, and codec failures are outside
the in-process contract. Imported generated packages behave the same way, so
regenerate them together to keep their schemas on one compiler version.

## Generated Package Ownership

Generated Go packages are fully managed by skelc. Do not edit generated files
or add handwritten `.go` files to the same package. skelc and Vine compatibility
covers only generated declarations; compilation and runtime behavior are not
guaranteed when unmanaged files add declarations, methods, or custom codec
behavior. Keep business implementations and adapters in separate packages.

## Deprecation Output

`@deprecated` becomes a standard `Deprecated:` paragraph on generated Go declarations, methods, constants, and fields, so Go-aware editors can present the symbol as obsolete. Multiline explanations remain valid Go documentation.

## External Dependencies

```bash
--skel-import demo.account=../account/pub/skel \
--go-import demo.account=example.com/demo/account/skeledpub
```

When a shared naming convention can derive import paths, `--go-module-prefix` saves you from enumerating every mapping. After generation, run `gofmt` and `go test`, then review `go.mod` and any API diffs. The [CLI reference](/docs/cli) documents every flag.

Backend Go output writes `descriptor.go` using `go.yorun.ai/skel/descriptor` and calls `skel.RegisterDomainDescriptor`. It requires Vine v0.33.0 or later and defaults to v0.33.0. `--api` clients are unaffected. See [compatibility](/docs/compatibility#generated-output-contract).

Each method descriptor retains `AuthMode` and `Require` and includes the derived
`EffectiveAuthMode` and `EffectiveRequire`. Authentication inheritance and the
conjunction of service and method permission requirements are already computed.
Consumers can call `descriptor.ValidateEffectivePolicy(domain)` to verify these
stored values against the declarations. This read-only check does not validate
external targets or perform request authorization.

Go output uses native `uuid.UUID` and other extended scalar values from `go.yorun.ai/skel/types`. Generated modules pin the Skel dependency to the compiler version. When generating into an existing module, add that Skel version yourself. Development builds require a local Go workspace or module replacement for Skel.

## web Generation

Ordinary Go generation registers one web spec for each `web` declaration. web
capabilities cannot be `pub`, so a public-contract module has no web output.

The server interface is named `<WebName>Server` and the default implementation
`Default<WebName>Server`. An implementation in another package embeds the default
type and overrides the routes it needs. That default type is only a shell: its
`Routes(*web.Router)` panics until Go code supplies routing.

A declared `mount` reaches the generated web spec and the runtime domain descriptor;
see [Vine Integration](/docs/vine-integration#declared-web-mount-paths). Backend Go
output, including the mounted web surface, requires Vine v0.33.0 or later.

## portal API Clients

```bash
skelc gen go-module --api \
  --skel-in ./skel \
  --go-out ./generated/orderapi \
  --go-module-prefix example.com/gen
```

For domain `shop.order`, this derives module `example.com/gen/shop/orderapi` and package `orderapi`. `--go-module-path` overrides the module path. Use `gen go --api` to generate into an existing module. `--api` and `--pub` are mutually exclusive; default Go generation supplies backend implementations, while `--pub` selects backend public contracts. `--api` accepts repeatable `--actor domain.NameActor` filters that select API services by their `for` audiences; see the [CLI reference](/docs/cli) for the selection and dependency rules.

API clients depend on `go.yorun.ai/vrpc` v0.17.0 or later and default to v0.17.0; `--go-vrpc-version` selects the release and rejects anything older. UUID uses native `uuid.UUID`; other extended scalar types come from `go.yorun.ai/skel/types`. Cross-domain types are imported from the corresponding `xxxapi` package, and API clients never depend on Vine.

Construct a client with `NewOrderApiServiceClient(client)`, passing a `*vrpc.Client` you configure for the portal endpoint. The constructor returns the `OrderApiServiceClient` interface, so you can supply your own implementation or mock in tests. Each method takes `context.Context`, the declared business parameters, and any optional `vrpc.InvokeOption` values, and returns the business result with `error`, or just `error` when the method has no result.

`--api` clients use vRPC and do not require Vine.

For `ext service`, the public package generates Server/ERServer interfaces and default implementations, and the regular package generates clients and aliases the public server types. For `ext event`, the public package generates only the Emitter, and the regular package generates Listener interfaces and default implementations, aliasing the public payload and Emitter types. Full Go output contains both sides of each contract. Ordinary `pub service` output remains client-only in the public package, while the regular package adds the server interfaces and re-exports the public client types. Extension contracts are excluded from Go and TypeScript `--api` output; their generated runtime descriptors carry `Ext: true`.
