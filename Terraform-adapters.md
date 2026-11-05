# Terraform adapters

The opt-in Terraform target generates a separate Go module importing an existing
Arvalez Go SDK. Microservice authors maintain their normal OpenAPI contract and
SDK; provider builders own the Terraform configuration and adapter module. The
SDK has no Terraform dependency and requires no Terraform-specific annotations.

[Using generated libraries](Using-generated-libraries) · [Generate adapters](Generating-Terraform-adapters)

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

## Pagination

Use the generated Go SDK’s [pagination helpers](Pagination) in provider request code. Adapter modules convert models and do not send requests.
