# PythonMini

Generates Pydantic models and a compact synchronous `httpx` client. Unlike the [Python target](Python), operation methods return decoded JSON rather than validated response model instances. The package requires Python 3.11+, Pydantic 2.7+, and httpx 0.27+.

## Generate and configure

PythonMini has a standalone command and is not included in aggregate `generate`:

```bash
arvalez-cli generate-python-mini --openapi openapi.json --config arvalez.toml --output-directory generated/python-mini-client
python -m pip install -e ./generated/python-mini-client
```

```toml
[target.pythonmini.package]
name = "acme_client_mini"
version = "1.0.0"
```

The config key is `pythonmini`; the command and template-dump target use `python-mini`. The standalone package-version override is `--version`.

## Call an operation

For the example operation in [Language guides](Languages):

```python
from acme_client_mini import ApiClient

with ApiClient("https://api.example.com") as client:
    payload = client.get_widget("abc", page=0)
```

`ApiClient` creates and owns its `httpx.Client`; the context manager closes it. Additional constructor keyword arguments are forwarded to httpx. Operations call `raise_for_status()` and return `response.json()`.

## Validate models and nullable responses

Use the generated Pydantic models when you want model validation. For example, if your response model is named `Widget`:

```python
from acme_client_mini import models

widget = models.Widget.model_validate(payload)
```

```toml
[target.pythonmini.models]
response_fields = "always_present"
```

Affected model fields become required with no generated defaults. Fields retain `| None` only where nullable. Explicit `None` is accepted where declared; missing fields fail when you validate a model. Client calls themselves still return JSON. Use the generated response variant (such as `WidgetResponse`) if the schema is shared with requests and the response policy splits it.


See [Configuration](Configuration), [Response model policies](Response-model-policies), and [Template overrides](Templates) for shared settings and customization.
