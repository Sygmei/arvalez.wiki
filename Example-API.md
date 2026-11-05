# Example API used in the guides

The language guides use the same Widgets API so you can generate and run their examples. Download the specification into a working directory:

```bash
curl -fsSL https://raw.githubusercontent.com/wiki/Sygmei/arvalez/Widgets.openapi.json -o openapi.json
```

The examples were checked with Arvalez 2.4.0. This is a generation fixture, not a hosted service. Replace `https://api.example.com` with your service URL, or use the mock transports in the guides. No API token is included.

## Operations

| Operation ID | HTTP route | Inputs | Success response |
| --- | --- | --- | --- |
| `get_widget` | `GET /widgets/{widget_id}` | Required path ID | `Widget` |
| `list_widgets` | `GET /widgets` | Optional `page` and `limit` query parameters | Array of `Widget` |
| `update_widget` | `PATCH /widgets/{widget_id}` | Required path ID and `WidgetPatch` JSON body | `Widget` |

Each operation declares an optional `Authorization` header and a `404` response with a `Problem` object. Error bodies are not automatically turned into exceptions of that model type; each guide shows the target's actual error interface.

## Models and presence

`Widget` requires `id` and `name`. Its `nickname` is optional and nullable; `active`, `count`, and `tags` are optional and non-nullable. `WidgetPatch` has the same editable fields, all optional. `Problem` requires a string `message`.

For PATCH examples, omission means “leave the field unchanged,” while `nickname: null` means “clear the nickname.” This is an assumed server contract for the example, not behavior implemented by the generator.

The example assumes page numbers start at zero and an empty page ends pagination. Adapt pagination to your API's actual contract, which may instead use tokens or links.

## Configuration

Use the target-specific `arvalez.toml` shown in each guide. Examples initially use `group_by_tag = false`; the tagging sections explain how names change after enabling grouping. `schema` is the default response policy. Enable `always_present` only when your server guarantees that every declared response field is included.

To generate all standard targets at once, combine their target sections in one file:

```bash
arvalez-cli generate --openapi openapi.json --config arvalez.toml --output-directory generated
```

PythonMini is generated separately. [Language guides](Languages) links to setup and usage instructions for each target.
