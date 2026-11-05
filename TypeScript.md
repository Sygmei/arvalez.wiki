# TypeScript

[Using generated libraries](Using-generated-libraries) · [Generate this library](Generating-TypeScript)

Arvalez generates interfaces, named operation input types, and a `fetch` client. This guide uses the [Widgets example API](Example-API). The SDK performs HTTP and JSON handling; TypeScript interfaces do not validate arbitrary server responses at runtime.

## Install and use

From a TypeScript application, install the local package with a path relative to that application:

```bash
npm install ./generated/typescript-client
```

Use a bundler or runtime that supports TypeScript source. The generated package has no build script and does not point its exports at compiled `dist` files. Running `tsc` alone does not change those exports. If you publish compiled JavaScript, supply the build and package-export configuration yourself, or override the package template.

With TypeScript installed in the consuming project, check the generated sources using:

```bash
npx tsc --noEmit -p generated/typescript-client/tsconfig.json
```

The client uses Fetch APIs including `Headers`, `URL`, `URLSearchParams`, and, for multipart requests, `FormData`. A custom `fetch` implementation does not replace all of these globals.

## Create a client and authenticate

```ts
import { ApiClient } from '@acme/widgets';

const client = new ApiClient({
  baseUrl: 'https://api.example.com',
  headers: { Authorization: `Bearer ${token}` },
});
const widget = await client.getWidget({ widgetId: 'abc' });
```

Here `token` comes from your application's authentication flow. Arvalez does not obtain, refresh, or persist tokens. You can inject `fetch` for testing or transport behavior, and `onError` to replace default HTTP error handling.

In browsers, normal Fetch/CORS and cookie restrictions still apply. An SDK option cannot grant permission to set a browser-controlled header such as `Cookie`. For cookie-based browser authentication, use the appropriate Fetch `credentials` option and server CORS configuration.

## Named inputs and transport options

```ts
const items = await client.listWidgets(
  { page: 0, limit: 50 },
  { headers: { 'X-Trace-ID': 'trace-123' } },
);
```

Path, query, header, cookie, and body inputs belong in the first object. Transport settings go in the second argument. `client.listWidgets()` is valid because all of its inputs are optional; `getWidget` requires `widgetId`. Generated interfaces are exported, so callers can reuse types such as `GetWidgetParams`.

Client default headers are merged with declared header inputs, then per-call headers. `requestOptions.query` overrides generated query values. Per-call options include `headers`, `query`, `cookies`, `onError`, `validateContentEncodings`, and Fetch request-init options other than method and body.

## Cancellation and timeouts

Use a signal in the second argument:

```ts
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 5000);
try {
  const widget = await client.getWidget(
    { widgetId: 'abc' },
    { signal: controller.signal },
  );
  console.log(widget.name);
} finally {
  clearTimeout(timer);
}
```

The generated SDK does not create an automatic timeout, retry policy, or rate-limit queue. Fetch transport failures reject the promise independently of HTTP-status handling.

## PATCH bodies and optional values

```ts
import type { WidgetPatch } from '@acme/widgets';

const patch: WidgetPatch = { nickname: null, active: false, count: 0, tags: [] };
const updated = await client.updateWidget({ widgetId: 'abc', body: patch });
```

| Value in a JSON object | Serialized behavior |
| --- | --- |
| Property omitted or `undefined` | Property omitted |
| `null` | Explicit JSON null |
| `false`, `0`, or `''` | Value preserved |
| `[]` or `{}` | Empty collection preserved |

These are JSON body semantics, not a promise that null query/header parameters behave the same way. Optional inputs should generally be omitted when unused. Request bodies use `body` unless a naming collision caused the generated input interface to choose another name.

## HTTP errors and raw responses

The default `onError` throws a generic `Error` for responses where `response.ok` is false. It does not construct a typed error from the declared `Problem` schema. To inspect status and payload directly:

```ts
const response = await client._getWidgetRaw({ widgetId: 'abc' });
if (response.status === 404) {
  const problem = await response.json();
  console.log(problem.message);
} else if (!response.ok) {
  throw new Error(`HTTP ${response.status}`);
} else {
  const widget = await response.json();
  console.log(widget.name);
}
```

Raw methods return the `Response` without parsing or throwing for HTTP errors. Consume the body once, or clone the response before reading it twice.

For an application-specific exception, set `onError` on the client or a single request:

```ts
const widget = await client.getWidget({ widgetId: 'abc' }, {
  onError: async response => {
    const text = await response.text();
    throw new Error(`Widgets API ${response.status}: ${text}`);
  },
});
```

Throw to stop decoded processing. Returning normally allows response parsing to continue, which is usually inappropriate for an error payload. Decoded methods parse JSON when the content type contains `application/json`, return text otherwise, and return `undefined` for HTTP 204. Use raw methods for binary bodies, streaming, or other parsing requirements.

## Response nullability and runtime validation

Under `schema`, the example `Widget.nickname` is `nickname?: string | null`: it may be absent or explicitly null.

Your library maintainer can select the `always_present` response policy at generation time. The following behavior applies when that policy is enabled.

`Widget.nickname` becomes `nickname: string | null`; `active`, `count`, and `tags` become required without gaining `null`. The request-only `WidgetPatch` remains optional as before. Shared schemas may produce response variants, which are exported with the other models.

Required interfaces do not reject a missing server property at runtime. Add your own validation boundary when runtime checking is needed. The SDK's content-encoding checks are not full JSON schema validation.

## Tag grouping and pagination

For a library generated with tag grouping, call the example operations through `client.widgets.getWidget(...)`. The first tag selects the group; untagged operations stay on the root client.

When the library was generated with pagination configured (Arvalez 2.5.0+), use the generated helpers:

```ts
for await (const page of client.listWidgetsPaginator({ limit: 50 })) {
  for (const widget of page) console.log(widget.id);
}
const items = await client.listWidgetsCollect({ limit: 50 });
```

The paginator manages the configured starting page and termination rule. Page size is optional; the configured default applies when omitted, and exceeding the maximum fails before a request. Single-page methods remain available. See [using pagination](Pagination) for cancellation, errors, and all strategies. Retries and rate-limit handling remain application responsibilities.

## Test with an injected fetch

```ts
const calls: string[] = [];
const mockFetch: typeof fetch = async (input, init) => {
  calls.push(String(input));
  return new Response(JSON.stringify({ id: 'abc', name: 'Example' }), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  });
};
const client = new ApiClient({ baseUrl: 'https://api.example.com', fetch: mockFetch });
const widget = await client.getWidget({ widgetId: 'abc' });
console.assert(widget.name === 'Example');
console.assert(calls[0] === 'https://api.example.com/widgets/abc');
```

This fixture uses the default schema policy. Test HTTP errors, request bodies, and per-call overrides at the same boundary.

## Library generation

For configuration and template customization, see [generating TypeScript libraries](Generating-TypeScript).
