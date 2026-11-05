# Python

Generates Pydantic models and synchronous and asynchronous `httpx` clients. Generated packages require Python 3.11+, Pydantic 2.7+, and httpx 0.27+.

## Generate and configure

```bash
arvalez-cli generate-python --openapi openapi.json --output-directory generated/python-client
python -m pip install -e ./generated/python-client
```

```toml
[target.python]
keyword_only = false

[target.python.package]
name = "acme_client"
version = "1.0.0"
```

Operation parameters are positional by default. Set `keyword_only = true` or pass `--keyword-only` to require named arguments.

## Synchronous client

The generated client accepts an existing `httpx.Client`. For the example operation in [Language guides](Languages):

```python
import httpx
from acme_client import SyncApiClient

with httpx.Client(base_url="https://api.example.com") as transport:
    client = SyncApiClient(transport)
    widget = client.get_widget("abc", page=0)
```

## Asynchronous client

```python
import httpx
from acme_client import AsyncApiClient

async def fetch_widget():
    async with httpx.AsyncClient(base_url="https://api.example.com") as transport:
        client = AsyncApiClient(transport)
        return await client.get_widget("abc", page=0)
```

`ApiClient` is an alias for `AsyncApiClient`. The caller owns the supplied httpx transport; close it directly or use its context manager as above.

## Nullable responses

```toml
[target.python.models]
response_fields = "always_present"
```

Affected Pydantic response fields become required, including fields with source defaults. Nullable fields retain `| None`; explicit `None` is accepted where nullable, while missing required fields fail Pydantic validation. Request models retain their existing requiredness and defaults. Shared models may gain response variants.

For a smaller synchronous client returning decoded JSON, see [PythonMini](PythonMini).


See [Configuration](Configuration), [Response model policies](Response-model-policies), and [Template overrides](Templates) for shared settings and customization.
