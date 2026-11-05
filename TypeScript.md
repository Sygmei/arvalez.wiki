# TypeScript

Generates typed models, named operation input interfaces, and an `ApiClient` using `fetch`. The generated package exports TypeScript source; use a TypeScript-capable build tool or runtime.

## Generate and configure

```bash
arvalez-cli generate-typescript --openapi openapi.json --output-directory generated/typescript-client
```

```toml
[target.typescript.package]
name = "@acme/client"
version = "1.0.0"
```

## Call an operation

Once the generated package is available to your project, the example operation in [Language guides](Languages) looks like:

```ts
import { ApiClient } from '@acme/client';

const client = new ApiClient({ baseUrl: 'https://api.example.com' });
const widget = await client.getWidget({ widgetId: 'abc', page: 0 });
```

Path, query, header, cookie, and body inputs are named properties of the exported `<Operation>Params` interface. When every input is optional, the input object defaults to `{}`. Explicit `false`, `0`, and `''` are preserved.

Transport settings belong in the second `requestOptions` argument. Client defaults, including a custom `fetch` implementation and headers, are passed to `ApiClient`. Raw and tag-grouped operations use the same input objects.

Models live in `src/models.ts`, inputs in `src/params.ts`, and public exports in `src/index.ts`.

## Nullable responses

With the default `schema` policy, optional properties use `?` and nullable properties retain `| null`.

```toml
[target.typescript.models]
response_fields = "always_present"
```

This removes `?` from affected response properties and retains `| null` only where declared nullable. Requests keep their schema behavior. Shared request/response models may gain response variants. These are TypeScript type guarantees; no runtime presence validator is added.

For older generated clients, see the [Arvalez 2 migration guide](https://github.com/Sygmei/arvalez/blob/main/MIGRATION.md).


See [Configuration](Configuration), [Response model policies](Response-model-policies), and [Template overrides](Templates) for shared settings and customization.
