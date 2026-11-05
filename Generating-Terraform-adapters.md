# Generating Terraform adapters

[Generating libraries](Generating-libraries) · [Using adapters](Terraform-adapters)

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


See [using Terraform adapters](Terraform-adapters) for conversions and provider integration. Pagination belongs to the generated Go SDK; adapters do not send HTTP requests.
