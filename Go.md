# Go

Arvalez generates a Go module using `net/http`, with typed models, named operation inputs, and separate decoded and raw methods. This guide uses the downloadable [Widgets example API](Example-API). Generated SDKs declare Go 1.22; Terraform adapter modules require Go 1.24+.

## Generate and use the module

Create `arvalez.toml`:

```toml
[target.go]
module_path = "example.com/widgets"

[target.go.package]
name = "widgets"
version = "1.0.0"

[target.go.output]
group_by_tag = false
```

```bash
arvalez-cli generate-go --openapi openapi.json --config arvalez.toml --output-directory generated/go-client
```

The generated files are `go.mod`, `models.go`, `params.go`, `client.go`, `utils.go`, and a README. `params.go` contains operation input structs; `models.go` contains request and response schemas.

For local development, add the SDK and your existing application module to a workspace from their common parent directory:

```bash
go work init ./app ./generated/go-client
```

If a workspace already exists, use `go work use ./generated/go-client`. For a published SDK, configure its real repository module path and add the released version to your application with `go get`. Go modules at major version 2 or later need the matching `/v2`, `/v3`, etc. suffix. The generator's own version does not set your SDK's release version.

## Create a client, authenticate, and set deadlines

In application code, import the configured module as `sdk`:

```go
import (
    "context"
    "net/http"
    "os"
    "time"

    sdk "example.com/widgets"
)
```

Inside your function:

```go
client := sdk.NewClient("https://api.example.com", &sdk.ClientOptions{
    HTTPClient: &http.Client{Timeout: 15 * time.Second},
    Headers: http.Header{
        "Authorization": {"Bearer " + os.Getenv("API_TOKEN")},
    },
})
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

widget, err := client.GetWidget(ctx, &sdk.GetWidgetParams{WidgetID: "abc"})
if err != nil {
    return err
}
_ = widget
```

Use a configured HTTP client for proxies, TLS, connection pooling, or a custom `RoundTripper`. A nil `ClientOptions` uses `http.DefaultClient`, which has no overall request timeout. Context cancellation propagates to the HTTP request. Arvalez does not acquire or refresh OAuth tokens; supply credentials through headers or your transport.

## Inputs and per-call options

Required inputs are plain fields. Optional setters preserve explicit zero values:

```go
params := (&sdk.ListWidgetsParams{}).WithPage(0).WithLimit(50)
items, err := client.ListWidgets(ctx, params,
    sdk.WithRequestOptions(sdk.RequestOptions{
        Headers: http.Header{"X-Trace-ID": {"trace-123"}},
    }),
)
_ = items
_ = err
```

`client.ListWidgets(ctx, nil)` is allowed because it has no required inputs. `client.GetWidget(ctx, nil)` returns an error before making a request. An empty `WidgetID` in a non-nil struct is still a supplied value; there is no additional required-value validator.

`RequestOptions` also exposes query overrides, cookies, `OnError`, and content-encoding validation. Headers merge in this order: client defaults, declared operation header inputs, per-call overrides. Query overrides replace matching generated query values. Transport settings remain separate from schema inputs.

`WithRequestOptions` replaces the entire per-call options struct, so the last one wins if supplied repeatedly. Setters mutate their input struct; avoid sharing a mutable input between concurrent calls.

## PATCH bodies: omitted, null, and zero

```go
patch := (&sdk.WidgetPatch{}).
    WithNicknameNull().
    WithActive(false).
    WithCount(0)
updated, err := client.UpdateWidget(ctx, &sdk.UpdateWidgetParams{
    WidgetID: "abc",
    Body: *patch,
})
_ = updated
_ = err
```

| Operation on an optional nullable field | JSON behavior |
| --- | --- |
| Leave unset or call `WithoutNickname()` | Omit `nickname` |
| `WithNickname("Ada")` | Send `"nickname":"Ada"` |
| `WithNicknameNull()` | Send `"nickname":null` |

Optional scalar setters preserve `false`, `0`, and `""`. Under the default schema policy, optional non-nullable slices and maps use `omitempty`; an empty collection can therefore be omitted even after a setter. Do not assume `WithTags([]string{})` sends an explicit empty array. Whole optional request bodies have their own pointer-based presence handling.

## Errors and raw responses

Decoded methods close the response body and return transport, decoding, or HTTP errors. By default, HTTP statuses of 400 or greater produce `*sdk.APIError`:

```go
var apiErr *sdk.APIError
if errors.As(err, &apiErr) {
    fmt.Printf("HTTP %d: %s\n", apiErr.StatusCode, apiErr.Body)
}
```

Import `errors` and `fmt` for this snippet. `APIError` also exposes `Header`, `Truncated`, and `ReadError`. Error body capture is capped at 1 MiB. A declared `Problem` schema does not automatically become a typed error; decode `apiErr.Body` yourself if needed.

For headers, status-specific logic, or direct body access:

```go
response, err := client.GetWidgetRaw(ctx, &sdk.GetWidgetParams{WidgetID: "abc"})
if err != nil {
    return err
}
defer response.Body.Close()
fmt.Println(response.StatusCode)
```

Raw methods do not convert HTTP error statuses into `APIError`; the caller checks status and closes the body. A custom `OnError` replaces the default handler. Return a non-nil error to stop decoded processing; returning nil lets decoding continue.

## Response nullability

With `schema`, required nullable fields use `Nullable[T]`; optional nullable fields use `*Nullable[T]`. For a populated nullable value, `Valid` indicates a non-null value and `Value` contains it. The three-state request representation does not guarantee that decoding preserves the distinction between an absent optional nullable property and JSON null.

For an API that always includes every response property, add:

```toml
[target.go.models]
response_fields = "always_present"
```

For the example, `Widget.Nickname` becomes `*string`; `Active` and `Count` become plain values, and `Tags` remains `[]string`. Affected fields have no `omitempty` and no `WithoutX()` setter. Nullable scalars, enums, objects, and fixed-size arrays use pointers; slices, maps, binary, and `any` use their native nil-capable types. Recursive objects retain necessary indirection.

`WidgetPatch` stays unchanged because it is request-only. Shared request/response schemas may gain `<Name>Response` variants. Standard JSON decoding still permits missing response properties as zero values or nil; this policy adds no runtime presence validator.

## Tag grouping and pagination

Setting `group_by_tag = true` in `[target.go.output]` moves tagged operations onto services, such as `client.Widgets.GetWidget(...)`. Untagged operations remain on the root client; only the first tag is used.

There is no automatic paginator. For the example's zero-based, empty-page-terminates contract:

```go
for page := int64(0); ; page++ {
    items, err := client.ListWidgets(ctx, (&sdk.ListWidgetsParams{}).WithPage(page).WithLimit(50))
    if err != nil { return err }
    if len(items) == 0 { break }
    // Process items here.
}
```

Retries and rate-limit handling belong in your application or transport. Only retry operations when their server-side semantics make that safe.

## Test without a live API

Use an `httptest.Server` or supply an HTTP client with a custom transport. A minimal test, importing `net/http/httptest` and `testing` alongside `context` and `net/http`:

```go
func TestGetWidget(t *testing.T) {
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.URL.Path != "/widgets/abc" { t.Errorf("unexpected path: %s", r.URL.Path) }
        w.Header().Set("Content-Type", "application/json")
        _, _ = w.Write([]byte(`{"id":"abc","name":"Example"}`))
    }))
    defer server.Close()
    client := sdk.NewClient(server.URL, nil)
    widget, err := client.GetWidget(context.Background(), &sdk.GetWidgetParams{WidgetID: "abc"})
    if err != nil { t.Fatal(err) }
    if widget.Name != "Example" { t.Fatalf("unexpected widget: %+v", widget) }
}
```

This fixture uses the default schema policy. If you enable `always_present`, make fixtures reflect the full server contract even though Go tolerates missing properties.

## Customization and related guides

Use `[target.go].template_dir` or `--template-dir` for selective overrides. For example, `partials/model_struct.go.tera` controls model structs, while `partials/input_setters.go.tera` controls setters. Keep overridden templates aligned with the installed generator version.

See [Template overrides](Templates), [Response model policies](Response-model-policies), and the [Arvalez 2 migration guide](https://github.com/Sygmei/arvalez/blob/main/MIGRATION.md). [Terraform adapters](Terraform-adapters) are a separate module; regenerate SDKs and adapters together after changing model policy. The SDK itself has no Terraform dependency.
