# Generating TypeScript libraries

[Generating libraries](Generating-libraries) · [Using this library](TypeScript)

Use the [Widgets example API and shared configuration](Example-API) to reproduce the consumer guide. The following target settings can be combined with `[common.pagination]`.

## Target configuration

Create `arvalez.toml`:

```toml
[target.typescript.package]
name = "@acme/widgets"
version = "1.0.0"

[target.typescript.output]
group_by_tag = false
```

```bash
arvalez-cli generate-typescript --openapi openapi.json --config arvalez.toml --output-directory generated/typescript-client
```

The generated package exports TypeScript source from `src/index.ts`. Models live in `src/models.ts`, operation inputs in `src/params.ts`, the client in `src/client.ts`, and HTTP helpers in `src/utils.ts`.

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


## Response policy

```toml
[target.typescript.models]
response_fields = "always_present"
```

Only enable this when every response property is always present. See [response model policies](Response-model-policies).

## Pagination, grouping, and templates

[Configure pagination](Pagination-configuration) once for the service, with per-operation overrides. Generation adds lazy paginator and collect helpers alongside existing single-page methods. See [using pagination](Pagination) for the consumer API.

Set `[target.typescript.output] group_by_tag = true` to group operations by their first tag. Untagged operations stay on the root client/module.

Use [template overrides](Templates) for output customization. The generated package version belongs to your library; it is independent of the Arvalez release version.

When compatible pagination is configured, the generated runtime also includes `src/pagination.ts`.
