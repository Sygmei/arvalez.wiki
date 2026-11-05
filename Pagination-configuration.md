# Pagination configuration

Arvalez can generate lazy paginators and collection helpers for GET collection
operations. Configure the microservice's convention once under
`common.pagination`, then override individual operations using their OpenAPI
`operationId` (before language-specific name conversion).

Pagination configuration and schema validation are shared by **Go, TypeScript,
Python (sync and async), PythonMini, and Nushell**. Each client target generates
lazy pagination and collection helpers. Terraform adapters use the generated Go
SDK for requests, including its pagination helpers; the adapters themselves
convert models and do not perform requests.

## Page numbers

```toml
[common.pagination]
strategy = "page"
page_param = "query.page"
page_size_param = "query.page_size"
start_page = 1
default_page_size = 100
max_page_size = 500
items_path = "/items"
total_pages_path = "/pagination/total_pages"

[common.pagination.operations.GetAllEvents]
start_page = 0
default_page_size = 50
max_page_size = 100

[common.pagination.operations.GetAllCountries]
disabled = true
```

- `start_page` is the first page index, defaulting to `1`; `0` is supported.
- `default_page_size` is required and must be positive.
- `max_page_size` is optional. When supplied, it must be positive and at least
  `default_page_size`. Callers requesting more receive an error before any HTTP
  request is sent; sizes are never silently clamped.
- Request selectors use `query.<wire_name>`. Page, offset, and size parameters
  must have integer schemas; cursors must have optional string schemas.
- `items_path` is a JSON Pointer to the result array: `/items`, `/data/widgets`,
  or `""` for a top-level array. Escape `/` in field names as `~1` and `~` as `~0`.
- Response paths use JSON field names, independently of generated model names.

Service defaults apply to compatible GET operations: pagination parameters,
result arrays, and termination metadata must match their schemas. Incompatible
operations are skipped. An explicit operation entry, including an empty table,
requires a compatible schema and fails generation on a mismatch. Unknown
operation names, malformed settings, and conflicting termination rules are
errors. No helpers are generated merely because a method is named `GetAllX`.

An explicit `disabled = true` skips that operation. Set `disabled = false` in an
override to enable it when the service default is disabled. Defaults may also be
omitted entirely, with complete settings supplied for each operation.

## Termination rules

Configure exactly one rule per operation:

| Setting | Meaning | Strategies |
| --- | --- | --- |
| `total_pages_path` | Number of pages, independent of the starting page index | Page |
| `last_page_path` | Inclusive last page index, in the API's numbering system | Page |
| `total_items_path` | Total item count; includes items before `start_offset` | Page, offset |
| `has_more_path` | Boolean indicating whether another page exists | Page, offset |
| `stop_on = "empty_page"` | Stop after receiving an empty array | Page, offset |
| `stop_on = "short_page"` | Stop when fewer items than requested are returned | Page, offset |
| `next_cursor_path` | Next string cursor; missing, null, or empty means finished | Cursor |

For example, with `start_page = 0` and a page count of `3`, the paginator requests
pages `0`, `1`, and `2`. A `last_page_path` value of `3` instead includes page `3`.
Numeric metadata must be nonnegative integers; `has_more` must be a boolean.
Missing or null metadata is an error except for next cursors.

Use `short_page` only when that is the API's documented completion rule. Servers
that cap or variably fill pages can return fewer items even when more exist.
An empty page with metadata saying to continue causes an error for page/offset
pagination, since it indicates no progress. Cursor pagination permits empty
pages when the cursor advances, but detects repeated cursors and cursor cycles.

## Offset and cursor overrides

```toml
[common.pagination.operations.GetAllLogs]
strategy = "offset"
offset_param = "query.offset"
start_offset = 0
total_items_path = "/pagination/total"

[common.pagination.operations.GetAllChanges]
strategy = "cursor"
cursor_param = "query.cursor"
items_path = "/data/changes"
next_cursor_path = "/meta/next_cursor"
```

These examples inherit page-size settings from the service default. Changing
strategy clears inherited page/offset/cursor selectors, starting positions, and
termination rules. Other settings remain inherited. Supplying a new termination
rule replaces the inherited rule even when the strategy remains unchanged.

Offsets default to `0` and advance by the number of returned items. The first
cursor request omits the cursor; subsequent requests send it unchanged, with
normal query encoding.


## Use the generated helpers

See [pagination usage](Pagination) and the [language guides](Languages). Helpers are opt-in and do not change existing single-page methods.
