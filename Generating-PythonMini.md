# Generating PythonMini libraries

[Generating libraries](Generating-libraries) · [Using this library](PythonMini)

Use the [Widgets example API and shared configuration](Example-API) to reproduce the consumer guide. The following target settings can be combined with `[common.pagination]`.

## Target configuration

Create `arvalez.toml`:

```toml
[target.pythonmini.package]
name = "widgets_mini"
version = "1.0.0"
```

```bash
arvalez-cli generate-python-mini --openapi openapi.json --config arvalez.toml --output-directory generated/pythonmini
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ./generated/pythonmini
```

The command and template-dump target are `python-mini`; the configuration key is `pythonmini`. The standalone version flag is `--version`, rather than `--output-version`. Use the appropriate virtual-environment activation command for your shell.

Output consists of `pyproject.toml` and `src/widgets_mini/{__init__,client,models}.py`. The package exports `ApiClient` and the `models` module. PythonMini is not added to aggregate generation merely by adding its config section.


## Response policy

```toml
[target.pythonmini.models]
response_fields = "always_present"
```

Only enable this when every response property is always present. See [response model policies](Response-model-policies).

## Pagination, grouping, and templates

[Configure pagination](Pagination-configuration) once for the service, with per-operation overrides. Generation adds lazy paginator and collect helpers alongside existing single-page methods. See [using pagination](Pagination) for the consumer API.

PythonMini always emits a flat synchronous client.

Use [template overrides](Templates) for output customization. The generated package version belongs to your library; it is independent of the Arvalez release version.

When compatible pagination is configured, the generated runtime also includes `src/widgets_mini/_pagination.py`.
