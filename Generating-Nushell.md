# Generating Nushell libraries

[Generating libraries](Generating-libraries) · [Using this library](Nushell)

Use the [Widgets example API and shared configuration](Example-API) to reproduce the consumer guide. The following target settings can be combined with `[common.pagination]`.

## Target configuration

Create `arvalez.toml`:

```toml
[target.nushell]
default_base_url = "https://api.example.com"

[target.nushell.package]
name = "widgets_client"
version = "1.0.0"

[target.nushell.output]
group_by_tag = false
```

```bash
arvalez-cli generate-nushell --openapi openapi.json --config arvalez.toml --output-directory generated/nushell-client
```

Output contains:

| File | Purpose |
| --- | --- |
| `mod.nu` | Re-exports commands and constructors |
| `client.nu` | HTTP operation commands |
| `models.nu` | `make-...` model constructors |
| `README.md` | Generated module usage |

In a Nushell session or script started from the project directory:

```nushell
use generated/nushell-client/mod.nu *
help get-widget
help make-widget
```

You can also place the module on `$env.NU_LIB_DIRS`. Paths in `use` must be resolvable when Nushell parses your script; do not rely on creating the generated directory later in that same script. After regenerating signatures, reload the module in a fresh session.


## Response policy

```toml
[target.nushell.models]
response_fields = "always_present"
```

Only enable this when every response property is always present. See [response model policies](Response-model-policies).

## Pagination, grouping, and templates

[Configure pagination](Pagination-configuration) once for the service, with per-operation overrides. Generation adds lazy paginator and collect helpers alongside existing single-page methods. See [using pagination](Pagination) for the consumer API.

Set `[target.nushell.output] group_by_tag = true` to group operations by their first tag. Untagged operations stay on the root client/module.

Use [template overrides](Templates) for output customization. The generated package version belongs to your library; it is independent of the Arvalez release version.
