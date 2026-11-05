# PythonMini

PythonMini generates a small synchronous `httpx` client plus Pydantic models. Client methods return decoded JSON; they do not automatically validate response models. This guide uses the [Widgets example API](Example-API). Generated packages require Python 3.11+, Pydantic 2.7+, and httpx 0.27+.

## When to use it

| Capability | PythonMini | Standard [Python](Python) target |
| --- | --- | --- |
| Sync client | Yes | Yes |
| Async client | No | Yes |
| Response models | Explicit `model_validate` | Decoded methods validate automatically |
| Per-call transport options | No dedicated options argument | `request_options` |
| Raw HTTP response methods | No | Generated raw methods |
| HTTP transport ownership | Client creates and closes it | Caller supplies and owns it |
| Aggregate `generate` | Not included | Included by default |

Use the standard target if you need typed decoded returns, async operations, raw status/header access, or richer body handling.

## Generate and install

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

## Create a client and authenticate

```python
import os
from widgets_mini import ApiClient

with ApiClient(
    "https://api.example.com",
    headers={"Authorization": f"Bearer {os.environ['API_TOKEN']}"},
    timeout=15.0,
) as client:
    payload = client.get_widget(widget_id="abc")
    print(payload["name"])
```

Constructor kwargs are forwarded to `httpx.Client`, so transport defaults, authentication, timeout, and event hooks belong here. The SDK owns that client. Use the context manager or call `client.close()` when finished. It does not accept an already-created client in place of the base URL; use the standard Python target for caller-owned transports.

There is no token acquisition or refresh helper. Declared header inputs are also available on individual operation methods; in this example, `authorization="Bearer ..."` can be passed to an operation. Arbitrary per-call transport overrides are not supported by the generated signatures.

## JSON bodies and explicit serialization

Client methods pass bodies to httpx as JSON. Pass JSON-compatible values rather than a Pydantic instance directly:

```python
from widgets_mini import models

patch = models.WidgetPatch(nickname=None, active=False, count=0, tags=[])
body = patch.model_dump(mode="json", by_alias=True, exclude_unset=True)
payload = client.update_widget(widget_id="abc", body=body)
```

Unlike the standard Python client, PythonMini does not call `model_dump` for you. A plain dictionary is also appropriate:

```python
payload = client.update_widget(
    widget_id="abc",
    body={"nickname": None, "active": False, "count": 0, "tags": []},
)
```

Omitting a dictionary key omits that property. A key with `None` becomes JSON null; `False`, `0`, `""`, and empty lists are preserved. For model-based bodies, `exclude_unset=True` preserves the difference between fields you omitted and fields you explicitly set to `None`. Do not use `exclude_none=True` when you need to clear a nullable field.

Generated optional model fields can use `None` as an omission default even when the server property is non-nullable. Only send explicit null where the API permits it.

## Validate responses when needed

```python
from widgets_mini import models
from pydantic import TypeAdapter

widget = models.Widget.model_validate(client.get_widget(widget_id="abc"))
items = TypeAdapter(list[models.Widget]).validate_python(client.list_widgets(page=0, limit=50))
print(widget.name, len(items))
```

The operation result itself is a dictionary, list, or another JSON value. Validation is an explicit boundary you choose. If a response policy splits a shared model, use the generated response variant rather than the request type.

## HTTP and decoding errors

Every operation calls `response.raise_for_status()` and then `response.json()`:

```python
import httpx

try:
    payload = client.get_widget(widget_id="missing")
except httpx.HTTPStatusError as error:
    print(error.response.status_code, error.response.text)
except httpx.RequestError as error:
    print(f"Transport failed: {error}")
```

Pydantic validation errors occur only when you subsequently validate the payload. Non-JSON or empty successful responses can fail JSON decoding: this client does not special-case HTTP 204, plain text, or binary responses. Use the standard Python target or your own transport code for APIs with those response shapes.

There are no generated raw-response methods, configurable error-handler callbacks, multipart serialization helpers, or streaming APIs. Declared error schemas are available as models, but HTTP exceptions do not automatically contain a validated error model.

## Always-present response models

```toml
[target.pythonmini.models]
response_fields = "always_present"
```

For the example, validation of `Widget` now requires `id`, `name`, `nickname`, `active`, `count`, and `tags`. `nickname` accepts `None`; non-nullable fields do not. Affected fields no longer receive generated defaults. `WidgetPatch` keeps its request behavior.

This affects model validation, not the JSON returned by the client. A server response missing `nickname` can still be returned as a dictionary, but `models.Widget.model_validate(payload)` will reject it. See [Response model policies](Response-model-policies) for per-model overrides and shared-type variants.

## Pagination and grouping

For the example's zero-based page contract:

```python
page = 0
while True:
    items = client.list_widgets(page=page, limit=50)
    if not items:
        break
    for item in items:
        print(item["id"])
    page += 1
```

PythonMini emits flat operation methods; its template does not create tag-group subclients. Do not assume the standard Python target's `client.widgets...` calling convention applies. Pagination, retries, and rate-limit handling remain application responsibilities.

## Test using a mock transport

```python
import httpx
from widgets_mini import ApiClient, models

seen = []

def respond(request):
    seen.append(request)
    return httpx.Response(200, json={"id": "abc", "name": "Example"})

with ApiClient("https://api.example.com", transport=httpx.MockTransport(respond)) as client:
    payload = client.get_widget(widget_id="abc")
    assert isinstance(payload, dict)
    assert models.Widget.model_validate(payload).name == "Example"
    assert seen[0].url.path == "/widgets/abc"
```

The payload above uses the default schema policy. Add missing-field and explicit-null cases when validating `always_present` models. The mock runs through the real generated HTTP method without contacting a service.

## Customize the output

```bash
arvalez-cli dump-templates --target python-mini --output-directory templates/pythonmini
arvalez-cli generate-python-mini --openapi openapi.json --config arvalez.toml --template-dir templates/pythonmini
```

Override only files you need. The client template is `root/src/{package_name}/client.py.tera`; models use `partials/model.py.tera`. Your overrides remain responsible for any behavior they replace. See [Template overrides](Templates) and [Configuration](Configuration).
