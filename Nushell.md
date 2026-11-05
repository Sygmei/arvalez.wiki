# Nushell

Arvalez generates Nushell commands for HTTP operations and constructors for model records. There is no separate client object: import the module, call commands, and work with returned records and tables in pipelines. This guide uses the [Widgets example API](Example-API).

## Generate and load the module

Create `arvalez.toml`:

```toml
[target.nushell]
default_base_url = "https://api.example.com"

[target.nushell.package]
name = "widgets_client"
version = "1.0.0"

[target.nushell.output]
group_by_tag = false
```

```bash
arvalez-cli generate-nushell --openapi openapi.json --config arvalez.toml --output-directory generated/nushell-client
```

Output contains:

| File | Purpose |
| --- | --- |
| `mod.nu` | Re-exports commands and constructors |
| `client.nu` | HTTP operation commands |
| `models.nu` | `make-...` model constructors |
| `README.md` | Generated module usage |

In a Nushell session or script started from the project directory:

```nushell
use generated/nushell-client/mod.nu *
help get-widget
help make-widget
```

You can also place the module on `$env.NU_LIB_DIRS`. Paths in `use` must be resolvable when Nushell parses your script; do not rely on creating the generated directory later in that same script. After regenerating signatures, reload the module in a fresh session.

## Inputs, base URLs, and authentication

```nushell
get-widget "abc" --base-url "https://api.example.com"
list-widgets --page 0 --limit 50
```

Path parameters are positional arguments; query and header parameters are flags. A request body is passed with `--body`. Every API command has `--base-url`, defaulting to `[target.nushell].default_base_url`. Set a usable default or pass the flag explicitly.

The example declares an `Authorization` header, so it has a matching flag:

```nushell
get-widget "abc" --authorization $"Bearer ($env.API_TOKEN)"
```

Arvalez does not manage tokens or provide a general client-wide header map for this target. A generated header flag requires a declared header input. For credentials not represented as an operation parameter, customize the command template or call Nushell's HTTP commands from application code. A security-scheme declaration alone is not a generated login flow.

Use `help <command>` to inspect the exact generated names. Identifiers are sanitized; an API header such as `X-Trace-ID` becomes a command flag rather than a verbatim HTTP header name in the call.

## Work with records and tables

```nushell
get-widget "abc" | get name
list-widgets --page 0 --limit 50 | select id name
list-widgets --page 0 --limit 50 | where name =~ "Example"
```

The generated commands delegate HTTP and content decoding to Nushell's `http` commands. They do not construct Pydantic-style model instances or validate the entire OpenAPI schema. Generated type annotations and the underlying HTTP command still affect what values are accepted and returned.

## PATCH bodies and omission

For a partial update, use a record containing exactly the fields you intend to send:

```nushell
update-widget "abc" --body {nickname: null, active: false, count: 0, tags: []}
```

For the example server contract, `nickname: null` clears the nickname; omitting the key leaves it unchanged. `false`, `0`, and an empty list are explicit body values. Generated JSON operations pass the body to the HTTP command with the JSON content type.

Record constructors are conveniences, not an omission-tracking mechanism. They include every declared field in the returned record, including optional fields whose argument was not supplied. Their default-policy annotations may also be narrower than a nullable value. For PATCH requests, hand-written records make the desired key set explicit.

For a fully populated object under the default policy:

```nushell
let widget = (make-widget "abc" "Example"
    --nickname "Ada"
    --active true
    --count 1
    --tags ["demo"])
$widget | get name
```

Enum constructors, when present, validate against their declared choices. Inspect `models.nu` before relying on a constructor for unusual enum or nullable shapes.

## Nullable response constructors

```toml
[target.nushell.models]
response_fields = "always_present"
```

After regenerating, the example `Widget` constructor requires every property as a positional argument. Its signature follows the generated field order:

```nushell
make-widget "abc" "Example" null false 0 []
```

`nickname` accepts null; fields that are not nullable retain their declared type. Nullable-compatible argument and record annotations use `any` when Nushell cannot express the nullable type more narrowly. Request-only `WidgetPatch` remains unchanged; shared models may gain response variants.

This policy changes generated constructor signatures and annotations. It does not add a separate runtime validator checking that every HTTP response property exists. See [Response model policies](Response-model-policies) before opting in.

## Errors and HTTP details

Wrap calls in `try` / `catch` for failures raised by the underlying HTTP commands:

```nushell
try {
    get-widget "missing"
} catch {|err|
    print --stderr $"Request failed: ($err.msg)"
}
```

The target has no generated raw-response sibling, custom error-handler callback, shared HTTP-client object, or per-call options structure. A declared `Problem` model does not automatically become a structured exception. If you need detailed status/header handling, a timeout flag not exposed by the wrapper, or streaming behavior, use Nushell's HTTP command directly or add the required handling through templates. Check `help http get` in your installed Nushell for its options.

There is no automatic retry or rate-limit handling. Avoid retrying writes without understanding the server's idempotency contract.

## Tag grouping

With `group_by_tag = true` in `[target.nushell.output]`, the example's first tag becomes a multiword command prefix:

```nushell
widgets get-widget "abc"
widgets list-widgets --page 0 --limit 50
```

Untagged operations remain unprefixed. Existing scripts using flat command names must be updated after enabling grouping.

## Pagination

For the example API's zero-based pages and empty-page termination:

```nushell
mut page = 0
loop {
    let items = (list-widgets --page $page --limit 50)
    if ($items | is-empty) { break }
    $items | each {|item| print $item.id }
    $page = $page + 1
}
```

Adapt this to cursor or link pagination if your API uses it. Generated commands serialize parameters; they do not interpret a service's pagination protocol.

## Check scripts and customize output

Load the generated module and inspect command signatures before running requests. Constructor checks can run without an API connection:

```nushell
use generated/nushell-client/mod.nu *
let widget = (make-widget "abc" "Example" --nickname "Ada" --active true --count 1 --tags ["demo"])
if $widget.name != "Example" { error make {msg: "Unexpected widget name"} }
```

This example assumes the default policy; use the positional nullable example above after enabling `always_present`. For HTTP behavior, point `--base-url` at a local test server and verify the resulting records and error handling.

Use `[target.nushell].template_dir` or `--template-dir` for selective customization. `partials/command.nu.tera` controls request commands, `partials/model_record.nu.tera` controls constructors, and `root/mod.nu.tera` controls exports. The current `dump-templates` command does not expose Nushell; inspect the bundled templates in `crates/arvalez-target-nushell/templates` instead. See [Template overrides](Templates).
