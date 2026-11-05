# Go

Generates a Go module with typed models, operation input structs, and a `net/http` client. Generated SDKs declare Go 1.22; Terraform adapter modules require Go 1.24+.

## Generate and configure

```bash
arvalez-cli generate-go --openapi openapi.json --output-directory generated/go-client
```

```toml
[target.go]
module_path = "github.com/acme/client"

[target.go.package]
name = "client"
version = "1.0.0"
```

Use a module path with `/v2` (or the corresponding suffix) when publishing a Go module at major version 2 or later.

## Call an operation

Import your generated module as `sdk`. For the example operation described in [Language guides](Languages):

```go
client := sdk.NewClient("https://api.example.com", nil)
params := (&sdk.GetWidgetParams{WidgetID: "abc"}).WithPage(0)
widget, err := client.GetWidget(ctx, params)
```

Supply required inputs in the struct literal. Optional `WithX(value)` setters preserve explicit zero values; `WithoutX()` restores omission. Setters mutate their receiver. Pass `nil` params only when the operation has no required inputs.

Client defaults use `ClientOptions`. Per-call transport settings use `sdk.WithRequestOptions(sdk.RequestOptions{...})`. Raw methods return the HTTP response without decoding it. Operation inputs are in `params.go`; models are in `models.go`.

## Nullable responses

The default `schema` policy preserves nullable wrappers: `Nullable[T]` for required nullable model fields and `*Nullable[T]` for optional nullable fields. `WithXNull()` sets an explicit JSON null.

For APIs that always include response properties:

```toml
[target.go.models]
response_fields = "always_present"
```

Affected non-nullable fields use values; nullable scalars, enums, objects, and fixed-size arrays use pointers. Slices, maps, binary, and `any` use native nil-capable representations. Affected fields omit neither zero values nor nulls during JSON serialization, and do not have `WithoutX()` setters. Recursive object fields retain necessary pointer indirection.

Requests retain their original shapes. Shared models may gain response variants. Standard JSON decoding still accepts unexpectedly missing properties as zero values or nil.

## Terraform integration

Generate [Terraform adapters](Terraform-adapters) separately from the SDK. Regenerate both together when changing response policies. The SDK itself has no Terraform dependency.

For older generated clients, see the [Arvalez 2 migration guide](https://github.com/Sygmei/arvalez/blob/main/MIGRATION.md).


See [Configuration](Configuration), [Response model policies](Response-model-policies), and [Template overrides](Templates) for shared settings and customization.
