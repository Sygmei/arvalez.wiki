# Language guides

Choose your target for generation commands, configuration, and client usage.

| Target | Client | Guide |
| --- | --- | --- |
| Go | Typed models, named input structs, and `net/http` | [Go](Go) |
| TypeScript | Typed models, named input objects, and `fetch` | [TypeScript](TypeScript) |
| Python | Pydantic models and sync/async `httpx` clients | [Python](Python) |
| PythonMini | Pydantic models and a compact synchronous `httpx` client returning JSON | [PythonMini](PythonMini) |
| Nushell | API commands and record constructors | [Nushell](Nushell) |

## Go integrations

[Terraform adapters](Terraform-adapters) generate a separate provider-facing module that imports your Go SDK. They inherit the effective Go response policy.

## Shared behavior

`generate` includes Go, TypeScript, Python, and Nushell by default. Terraform is opt-in; PythonMini uses `generate-python-mini` separately.

All language targets support [configuration inheritance](Configuration), [response model policies](Response-model-policies), and [template overrides](Templates).

## Run the examples

Download the [Widgets example API](Example-API), then follow a language guide from generation through authentication, requests, errors, nullability, pagination, and testing. Each guide documents the target's actual limitations as well as its supported features. Examples start with tag grouping disabled and the default `schema` response policy; the relevant sections explain how opting in changes the generated API.

The [example specification](https://raw.githubusercontent.com/wiki/Sygmei/arvalez/Widgets.openapi.json) is a fixture, not a hosted API. Mock-transport examples run without a live service.
