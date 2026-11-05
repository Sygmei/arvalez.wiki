# Python

[Using generated libraries](Using-generated-libraries) · [Generate this library](Generating-Python)

Arvalez generates Pydantic models and synchronous and asynchronous `httpx` clients. Decoded methods validate responses against their generated types. This guide uses the [Widgets example API](Example-API). Generated packages require Python 3.11+, Pydantic 2.7+, and httpx 0.27+.

## Install and use

Install the package supplied by your library maintainer. For a local generated checkout:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ./generated/python-client
```

Use the activation command appropriate to your shell. The examples import `widgets_client`; use your library’s actual package name.

## Synchronous client and transport ownership

```python
import os
import httpx
from widgets_client import SyncApiClient

with httpx.Client(
    base_url="https://api.example.com",
    headers={"Authorization": f"Bearer {os.environ['API_TOKEN']}"},
    timeout=15.0,
) as transport:
    client = SyncApiClient(transport)
    widget = client.get_widget(widget_id="abc")
    print(widget.name)
```

The generated client accepts an existing `httpx.Client`. Your application owns it and must close it. The generated client's `close()` does not close a caller-owned transport. Reuse the transport for connection pooling; configure authentication, proxies, TLS, event hooks, and other HTTP behavior on it.

Arvalez does not acquire or refresh tokens. An httpx authentication implementation or application code can handle that separately.

## Asynchronous client

```python
import asyncio
import httpx
from widgets_client import AsyncApiClient

async def main():
    async with httpx.AsyncClient(base_url="https://api.example.com", timeout=15.0) as transport:
        client = AsyncApiClient(transport)
        widgets = await asyncio.gather(
            client.get_widget(widget_id="abc"),
            client.get_widget(widget_id="def"),
        )
        print([widget.name for widget in widgets])

asyncio.run(main())
```

`ApiClient` is an alias for `AsyncApiClient`. Use `SyncApiClient` explicitly for synchronous calls. Keep the transport open until all tasks complete. The generated client adds no retry loop, concurrency limit, or background worker.

## Per-call request options

Schema inputs are ordinary operation arguments. Transport overrides use `request_options`:

```python
items = client.list_widgets(
    page=0,
    limit=50,
    request_options={
        "headers": {"X-Trace-ID": "trace-123"},
        "timeout": 5.0,
    },
)
```

`RequestOptions` is exported for typing reusable option dictionaries. Its keys include `params`, `headers`, `cookies`, `auth`, `timeout`, `follow_redirects`, `extensions`, `extra`, `on_error`, and `validate_content_encodings`.

Per-call `params` and `headers` override matching declared operation values. Transport defaults are then combined by httpx. `extra` supplies additional kwargs to the transport request; use it only for options your installed httpx supports. A per-call timeout overrides the transport default. Cancellation of an async task follows the transport's normal async behavior.

## PATCH bodies and Pydantic field presence

```python
from widgets_client import WidgetPatch

patch = WidgetPatch(nickname=None, active=False, count=0, tags=[])
updated = client.update_widget(widget_id="abc", body=patch)
```

The serializer calls `model_dump(mode="json", by_alias=True, exclude_unset=True)` for Pydantic JSON bodies. That preserves explicitly supplied null and zero values while omitting fields that were never set:

```python
assert WidgetPatch().model_dump(exclude_unset=True) == {}
assert WidgetPatch(nickname=None).model_dump(exclude_unset=True) == {"nickname": None}
assert WidgetPatch(active=False, count=0).model_dump(exclude_unset=True) == {
    "active": False, "count": 0,
}
```

Avoid `exclude_none=True` when a nullable field must explicitly clear a server value. Generated models accept Python field names and their wire aliases; serialization by alias emits the API's names. Extra input keys are ignored by the generated models.

Under the default schema policy, optional fields can also have `None` as their omission default even when the OpenAPI property itself is non-nullable. This is not a guarantee that the server accepts explicit null. Omit unused fields and send `None` only when the API contract permits it.

Required JSON bodies accept their generated model type. Other media types follow the generated operation signature: multipart handling converts model/dictionary fields to parts, while non-JSON bodies use httpx's data path. Inspect the generated method when working with files or an unusual content type.

## Errors, validation, and raw responses

Decoded methods distinguish HTTP failures from model-validation failures:

```python
import httpx
from pydantic import ValidationError

try:
    widget = client.get_widget(widget_id="abc")
except httpx.HTTPStatusError as error:
    print(error.response.status_code, error.response.text)
except httpx.RequestError as error:
    print(f"Transport failed: {error}")
except ValidationError as error:
    print(f"Response did not match the model: {error}")
```

A declared `Problem` response does not automatically become a typed exception. If its body matches your contract, validate `error.response.json()` with the generated `Problem` model yourself.

Raw methods skip HTTP-error conversion and response parsing:

```python
response = client._get_widget_raw(widget_id="abc")
if response.status_code == 404:
    print(response.json()["message"])
else:
    response.raise_for_status()
    print(response.headers.get("content-type"))
```

The async version requires `await`. Raw methods return a normally buffered httpx response; they are not streaming APIs. Use your transport directly for streaming requirements.

You can replace HTTP error handling via the constructor's `on_error` or per-call `request_options["on_error"]`. The callback is synchronous, including for the async client. Raise an exception to stop processing; returning normally lets response parsing continue. Successful JSON payloads are checked through Pydantic `TypeAdapter`; empty responses and HTTP 204 return `None`.

## Required nullable responses



Your library maintainer can select the `always_present` response policy at generation time. The following behavior applies when that policy is enabled.

In the example, `Widget.nickname` becomes required `str | None`; `active`, `count`, and `tags` become required non-nullable fields. Source defaults are suppressed on affected response fields. Explicit `nickname=None` is valid; omitting `nickname` fails validation. A declared default does not satisfy the new requiredness.

`WidgetPatch` retains its request shape. Shared models may receive response variants. This policy is enforced when decoded methods validate models; raw methods return the HTTP response directly. See [Response model policies](Response-model-policies) for model overrides and naming rules.

## Tags and pagination

For a library generated with tag grouping, call the example through `client.widgets.get_widget(widget_id="abc")`. The first tag is used; untagged operations stay on the root client.

When the library was generated with pagination configured (Arvalez 2.5.0+), use the generated helpers:

```python
# SyncApiClient
for page in client.list_widgets_paginator(limit=50):
    for widget in page:
        print(widget.id)
items = client.list_widgets_collect(limit=50)

# AsyncApiClient / ApiClient
async for page in client.list_widgets_paginator(limit=50):
    for widget in page:
        print(widget.id)
items = await client.list_widgets_collect(limit=50)
```

The paginator manages the configured starting page and termination rule. Page size is optional; the configured default applies when omitted, and exceeding the maximum fails before a request. Single-page methods remain available. See [using pagination](Pagination) for cancellation, errors, and all strategies. Retries and rate-limit handling remain application responsibilities.

## Test without network access

```python
import httpx
from widgets_client import SyncApiClient

seen = []

def respond(request):
    seen.append(request)
    return httpx.Response(200, json={"id": "abc", "name": "Example"})

with httpx.Client(base_url="https://api.example.com", transport=httpx.MockTransport(respond)) as transport:
    client = SyncApiClient(transport)
    widget = client.get_widget(widget_id="abc")
    assert widget.name == "Example"
    assert seen[0].url.path == "/widgets/abc"
```

Use the same mock transport with `httpx.AsyncClient` to test async operations. This payload assumes `schema`; when opting into `always_present`, supply every declared response property in valid fixtures and test that missing fields raise `ValidationError`.

## Library generation

For configuration and template customization, see [generating Python libraries](Generating-Python).
