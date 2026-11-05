# Generating Go libraries

[Generating libraries](Generating-libraries) · [Using this library](Go)

Use the [Widgets example API and shared configuration](Example-API) to reproduce the consumer guide. The following target settings can be combined with `[common.pagination]`.

## Target configuration

Create `arvalez.toml`:

```toml
[target.go]
module_path = "example.com/widgets"

[target.go.package]
name = "widgets"
version = "1.0.0"

[target.go.output]
group_by_tag = false
```

```bash
arvalez-cli generate-go --openapi openapi.json --config arvalez.toml --output-directory generated/go-client
```

The generated files are `go.mod`, `models.go`, `params.go`, `client.go`, `utils.go`, and a README. `params.go` contains operation input structs; `models.go` contains request and response schemas.

For local development, add the SDK and your existing application module to a workspace from their common parent directory:

```bash
go work init ./app ./generated/go-client
```

If a workspace already exists, use `go work use ./generated/go-client`. For a published SDK, configure its real repository module path and add the released version to your application with `go get`. Go modules at major version 2 or later need the matching `/v2`, `/v3`, etc. suffix. The generator's own version does not set your SDK's release version.


## Response policy

```toml
[target.go.models]
response_fields = "always_present"
```

Only enable this when every response property is always present. See [response model policies](Response-model-policies).

## Pagination, grouping, and templates

[Configure pagination](Pagination-configuration) once for the service, with per-operation overrides. Generation adds lazy paginator and collect helpers alongside existing single-page methods. See [using pagination](Pagination) for the consumer API.

Set `[target.go.output] group_by_tag = true` to group operations by their first tag. Untagged operations stay on the root client/module.

Use [template overrides](Templates) for output customization. The generated package version belongs to your library; it is independent of the Arvalez release version.

When compatible pagination is configured, the generated runtime also includes `pagination.go`.
