# Using automatic pagination

[Using generated libraries](Using-generated-libraries)

Available in libraries generated with pagination configured using Arvalez 2.5.0 or later. Your SDK maintainer chooses the strategy, first page/offset, item location, default and maximum size, and completion rule. You supply filters and optionally page size; the helper manages position. If helpers are absent, the maintainer can [enable pagination](Pagination-configuration).

Use a paginator to process pages lazily and stop early. Use collect for a single flat list of all items in memory. A failed collection raises or returns an error instead of a partial result. Existing single-page methods remain available.

The examples below use an operation called `GetAllWidgets`; actual names and params follow your library. The [Widgets example](Example-API) uses `list_widgets`, shown in each language guide.

## Generated Go API

For an existing `GetAllWidgets` operation:

```go
// Fetch all items. On failure, items is nil and err explains the failure.
items, err := client.GetAllWidgetsCollect(ctx, nil)

// Fetch one page at a time and stop early if desired.
size := int64(50)
p := client.GetAllWidgetsPaginator(ctx, &GetAllWidgetsParams{
    PageSize: &size, // optional query parameters are pointers
})
for p.Next() {
    for _, widget := range p.Items() {
        process(widget)
    }
}
if err := p.Err(); err != nil {
    return err
}
```

The concrete params type and fields depend on the operation. Tag-grouped clients
expose the helpers on the same service as the existing method, for example
`client.Widgets.GetAllWidgetsCollect(...)`.

The existing single-page and `Raw` methods remain available. Paginators start at
the configured first page/offset or with no cursor; they manage position inputs
internally, including any position supplied through `RequestOptions.Query`.
Page size is selected from the params, then overridden by a request-option query
value if present, otherwise using the configured default. An unset optional size
uses the default; explicit zero is invalid. For required integer size fields,
zero means use the default, allowing a zero-value params struct.

Filters and request options are retained, and caller-owned pagination inputs
and option maps are not mutated. Request-option functions run once when the
paginator is constructed. No HTTP requests occur until `Next`. Responses are
closed after each page. Paginators use the existing client transport and error
handler and honor context cancellation. They are sequential and not safe for
concurrent use; no new retry behavior is introduced.

`Items()` exposes the current page. After `Next()` returns false, check `Err()`;
errors remain available on subsequent calls. `Collect` keeps all items in memory
and returns nil with the error on failure, never a partial list presented as
complete. Use a context deadline for APIs whose termination signal cannot be
trusted to eventually finish.

Generation rejects helper-name collisions rather than producing invalid Go.
`Paginator` is reserved as the generic generated paginator type when pagination
helpers are emitted. Built-in pagination templates can be overridden using the
usual template mechanism.

## Python and PythonMini

For `GetAllWidgets`, both Python targets generate `get_all_widgets_paginator`
and `get_all_widgets_collect`. Helpers use keyword arguments, preserve required
filters and path parameters, and omit the managed page/offset/cursor argument.
The page-size argument is optional even if the single-page operation requires it.

```python
# SyncApiClient and PythonMini ApiClient:
for page in client.get_all_widgets_paginator(page_size=50):
    for widget in page:
        process(widget)
items = client.get_all_widgets_collect(page_size=50)

# AsyncApiClient (also exported as ApiClient by the full Python target):
async for page in client.get_all_widgets_paginator(page_size=50):
    for widget in page:
        process(widget)
items = await client.get_all_widgets_collect(page_size=50)
```

Pages contain validated, typed items, including Pydantic model instances. The
full Python target retains per-call `request_options`, error handlers, and
HTTPX timeout/cancellation behavior. PythonMini uses its existing HTTPX client
configuration and status-error handling. Closing an iterator stops further
requests; async task cancellation interrupts in-flight requests. A failed page
raises an exception, and collection never returns a partial result.

With tag grouping enabled, the full Python helpers live on the same service as
the single-page method. PythonMini retains its compact flat client layout.

## TypeScript

```typescript
for await (const page of client.GetAllWidgetsPaginator({pageSize: 50}, {signal})) {
  for (const widget of page) process(widget);
}
const items = await client.GetAllWidgetsCollect({pageSize: 50}, {signal});
```

Helper names follow the existing operation name with `Paginator` or `Collect`
appended. Paginators return typed async generators of item arrays. The params
object omits the managed position field and makes page size optional, while
retaining required filters and path parameters. Request options, error handlers,
and abort signals are preserved. Breaking the loop stops additional requests;
collection rejects on any failure. Tag groups expose the helpers alongside
single-page methods. Pagination counters and numeric metadata must be safe
JavaScript integers; unsupported values fail instead of silently losing precision.

## Nushell

```nu
# Stream one record per page, with an `items` list; stop after the first page.
get-all-widgets-paginator --base-url https://api.example.com --page-size 50 | first

# Materialize a flat list of all items; any failed page aborts the command.
get-all-widgets-collect --base-url https://api.example.com --page-size 50
```

Helpers preserve path arguments, filter/header flags, and `--base-url`. The
managed page/offset/cursor flag is omitted. With tag grouping, command names
include the same tag prefix as single-page commands. Lazy streams stop issuing
requests when downstream consumption stops; normal Nushell interruption also
applies. Scalar query values, including opaque cursors, are URL encoded.

