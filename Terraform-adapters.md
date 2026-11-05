# Terraform adapters

The opt-in Terraform target generates a separate Go module importing an existing
Arvalez Go SDK. Microservice authors maintain their normal OpenAPI contract and
SDK; provider builders own the Terraform configuration and adapter module. The
SDK has no Terraform dependency and requires no Terraform-specific annotations.

## Configuration

```toml
[common.package]
version = "2.0.0"

[target.terraform]
module_path = "github.com/acme/orchestrator-tfmodels"
sdk_module_path = "github.com/acme/orchestrator-client/v2"
# sdk_version = "current" # default; uses the Go SDK's configured version
# sdk_import_path defaults to sdk_module_path; set it for an SDK subpackage.

[target.terraform.package]
name = "tfmodels"

# Provider authors can optionally force JSON for an otherwise typed field.
[target.terraform.models.Widget.fields.child]
representation = "json"

[target.terraform.models.Widget.fields.displayName]
name = "display_name"
null_behavior = "explicit_null" # optional nullable SDK field; see response policies below
```

```sh
cargo run -p arvalez-cli -- generate-terraform --openapi openapi.json
cargo run -p arvalez-cli -- dump-templates --target terraform
```

Output defaults to `generated/terraform`. The aggregate `generate` command only
includes this target when `[target.terraform]` exists and is enabled;
`--no-terraform` disables it. The dedicated command also accepts
`--module-path`, `--sdk-module-path`, `--sdk-version`, `--sdk-import-path`,
`--package-name`, `--output-directory`, and `--template-dir` overrides.
Module paths are required. `sdk_version` defaults to `"current"`, resolving from
`--output-version`, then `[target.go.package].version`, then
`[common.package].version`, then `0.1.0`. A missing `v` prefix is added, and the
generated `go.mod` contains a concrete version. The adapter's own
`[target.terraform.package].version` does not change this SDK dependency.
Set `sdk_version = "v2.0.0"` (or `--sdk-version v2.0.0`) to pin a different SDK
release. `current` does not query a registry or select an unpublished local SDK;
use `go work` for local development. Generate adapters from the
same specification and Arvalez version as the standard Go SDK.

## Model and Value conversions

For each object `Widget`, the module provides `WidgetModel` and two conversion
pairs: `WidgetModelFromAPI` / `WidgetModelToAPI` for tagged structs, and
`WidgetValueFromAPI` / `WidgetValueToAPI` for native `types.Object` values.
Named enums have both pairs using their scalar framework types. Both pairs
return diagnostics and share conversion rules. Nil SDK pointers become nil
models or typed null values; typed null values convert back to nil SDK pointers.
The old `WidgetFromAPI` / `WidgetToAPI` names are replaced by the `Model` pair.

Objects also provide `WidgetAttributeTypes`, `WidgetResourceAttributes`, and
`WidgetDataSourceAttributes`. Schema helpers default every field to Computed; provider authors
configure input roles and nested field options in Go through `SchemaOptions`.
They can add their own validators and plan modifiers to the returned schemas.

Adapters preserve zero values and handle nullable SDK wrappers explicitly.
Unknown outbound values produce path-specific diagnostics. Optional API fields
are omitted on Terraform null unless an optional nullable field opts into
explicit JSON null. API omission and API null both become Terraform null, so
conversion does not promise lossless preservation of that distinction.

## JSON fallback and supported types

Unions, free-form values, tuples, and fields participating in recursive model
cycles automatically use JSON strings. Collections containing unsupported types
use JSON for the whole field; ordinary objects retain typed nested attributes.
The generated README lists JSON fields and the reason for each choice. Provider
authors can still force `representation = "json"` on another field; microservice
authors do not need Terraform representation annotations. Invalid overrides and
naming collisions are rejected before Terraform files are written. Other arrays
map to lists; binary data uses base64 strings. Generation does not install dependencies.

## Provider integration

Generated modules require Go 1.24+ and pin Plugin Framework v1.18.0. Run
`go mod tidy` after generation. Use a parent `go.work` to develop alongside an
unpublished SDK without putting local replacements in the generated module.
The generated README contains schema, state, and request conversion examples.
Provider authors retain ownership of CRUD, identity/imports, replacement rules,
and reconciliation when API responses normalize configured values.

## Schema nullability

Nullability follows the shared IR and the SDK representation. Both OpenAPI 3.0
`type: string` with `nullable: true` and OpenAPI 3.1 `type: ["string", "null"]`
produce nullable SDK fields and Terraform conversions. In OpenAPI 3.0, declare
`nullable` alongside an explicit `type`; for a `$ref`, put it on the referenced
schema. With the default `schema` response policy, required nullable fields use
`Nullable[T]`; optional nullable fields use
`*Nullable[T]` to distinguish omission from explicit null. Regenerate both the
SDK and adapters when adopting nullable declarations.

## Response policies

Adapters inherit the effective Go [response model policy](Response-model-policies), including common and Go model overrides, even when Go generation is disabled. With `always_present`, affected nullable fields use native Go representations and adapters follow those types. Source-model adapter overrides also apply to response variants; an explicit variant override takes precedence per field. An inherited `explicit_null` setting is redundant and accepted for newly required nullable response fields. Regenerate SDKs and adapters together.
