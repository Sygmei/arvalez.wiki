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

All language targets support [configuration inheritance](Configuration), [response model policies](Response-model-policies), and [template overrides](Templates). Examples in the language guides assume an ungrouped `get_widget` operation with a required `widget_id` path parameter and an optional `page` query parameter. Use your generated operation and field names; tag grouping can change where operations are exposed.
