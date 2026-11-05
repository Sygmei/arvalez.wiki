# Generating Python libraries

[Generating libraries](Generating-libraries) · [Using this library](Python)

Use the [Widgets example API and shared configuration](Example-API) to reproduce the consumer guide. The following target settings can be combined with `[common.pagination]`.

## Target configuration

Create `arvalez.toml`:

```toml
[target.python]
keyword_only = true

[target.python.package]
name = "widgets_client"
version = "1.0.0"

[target.python.output]
group_by_tag = false
```

```bash
arvalez-cli generate-python --openapi openapi.json --config arvalez.toml --output-directory generated/python-client
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ./generated/python-client
```

The activation command above is for POSIX shells; use your environment's activation command on Windows. The generated package uses a `src` layout and includes `pyproject.toml`, `client.py`, `models.py`, `utils.py`, public exports, and a `py.typed` marker.

`name = "widgets_client"` controls the import package; distribution metadata uses a hyphenated name. Without `keyword_only = true`, operation parameters are positional by default. The named calls below work with either setting.


## Response policy

```toml
[target.python.models]
response_fields = "always_present"
```

Only enable this when every response property is always present. See [response model policies](Response-model-policies).

## Pagination, grouping, and templates

[Configure pagination](Pagination-configuration) once for the service, with per-operation overrides. Generation adds lazy paginator and collect helpers alongside existing single-page methods. See [using pagination](Pagination) for the consumer API.

Set `[target.python.output] group_by_tag = true` to group operations by their first tag. Untagged operations stay on the root client/module.

Use [template overrides](Templates) for output customization. The generated package version belongs to your library; it is independent of the Arvalez release version.

When compatible pagination is configured, the generated runtime also includes `src/widgets_client/_pagination.py`.
