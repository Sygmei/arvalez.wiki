# Configuration

[Generating libraries](Generating-libraries)

Generators read optional settings from `arvalez.toml`. Use `--config PATH` to choose a different file.

```toml
[common.output]
directory = "generated"
group_by_tag = true
skip_deprecated_operations = false

[common.package]
name = "arvalez-client"
version = "1.0.0"

[target.go]
module_path = "github.com/acme/client"

[target.go.package]
name = "client"
version = "1.0.0"

[target.python]
template_dir = "./templates/python"
# Keep operation parameters positional unless explicitly enabled.
keyword_only = false

[target.python.package]
name = "arvalez_client"
version = "1.0.1"

[target.python.output]
skip_deprecated_operations = true

[target.typescript]
template_dir = "./templates/typescript"

[target.typescript.package]
name = "@arvalez/client"
version = "1.0.2"
```

## Inheritance and CLI overrides

Settings in `[common.output]` and `[common.package]` provide defaults. Each target can override them through `[target.<language>.output]` and `[target.<language>.package]`. CLI flags override config values. Output settings include `group_by_tag`, `skip_deprecated_operations`, and directories; package settings include names and versions.

Python operation parameters are positional by default. Set `keyword_only = true` in `[target.python]`, or pass `--keyword-only` to `generate-python`, to require keyword arguments.

When `group_by_tag = true`, tagged operations are grouped under subclients: for example, `client.ingredients.create_ingredient(...)` in Python and `client.ingredients.createIngredient(...)` in TypeScript. Untagged operations remain on the root client; multi-tag operations use their first tag.

## Output versions

Override the configured output version from the CLI:

```bash
cargo run -p arvalez-cli -- generate-python --openapi openapi.json --output-directory generated/python-client --output-version 2.3.4
```

PythonMini uses `--version` for the same package-version override. Generated SDK versions are independent of the Arvalez CLI version.

## Enable and disable targets

Disable a backend from the CLI:

```bash
cargo run -p arvalez-cli -- generate --openapi openapi.json --output-directory generated --no-typescript
```

Disable a backend from config:

```toml
[target.typescript]
disabled = true

[target.typescript.package]
name = "@arvalez/client"
```

The aggregate command includes Go, Python, TypeScript, and Nushell by default. Terraform is included only when configured and enabled. PythonMini is available through its standalone command.

## Model policies

See [Response model policies](Response-model-policies) for `response_fields`, per-model overrides, and request/response type splitting. Terraform adapter settings are documented in [Terraform adapters](Terraform-adapters).

## Pagination

Use `[common.pagination]` for page, offset, or cursor defaults and `[common.pagination.operations.<operationId>]` for route overrides. Starting positions, default and maximum page sizes, JSON Pointer item paths, and completion rules are shared by every client target. See [pagination configuration](Pagination-configuration).
