# Getting started

## Install

Install the CLI from crates.io:

```bash
cargo install arvalez-cli --locked
```

Prebuilt binaries are available on the [releases page](https://github.com/Sygmei/arvalez/releases). Rename the downloaded binary to `arvalez-cli` (or `arvalez-cli.exe`) and place it on your PATH. On macOS and Linux, make it executable with `chmod +x`.

## Generate clients

```bash
arvalez-cli generate --openapi openapi.json --output-directory generated
```

This generates Go, TypeScript, Python, and Nushell clients. Terraform is opt-in; PythonMini has a standalone command. Generate a single target with:

```bash
arvalez-cli generate-go --openapi openapi.json --output-directory generated/go-client
arvalez-cli generate-typescript --openapi openapi.json --output-directory generated/typescript-client
arvalez-cli generate-python --openapi openapi.json --output-directory generated/python-client
arvalez-cli generate-nushell --openapi openapi.json --output-directory generated/nushell-client
arvalez-cli generate-python-mini --openapi openapi.json --output-directory generated/python-mini-client
```

See [Configuration](Configuration) for package names, Go module paths, grouping, output versions, and target defaults. See [Terraform adapters](Terraform-adapters) to generate a separate provider-facing Go module.

To run from a source checkout, replace `arvalez-cli` with `cargo run -p arvalez-cli --`.

## Named operation inputs

TypeScript operations accept named input objects; Go operations accept input structs:

```ts
await client.getWidget({ widgetId: 'abc', page: 0 });
```

```go
params := (&sdk.GetWidgetParams{WidgetID: "abc"}).WithPage(0)
widget, err := client.GetWidget(ctx, params)
```

Go optional setters preserve explicit zero values. Transport settings remain separate from API inputs. With the default schema policy, nullable model fields support `WithXNull()` and optional fields support `WithoutX()`. [Response model policies](Response-model-policies) can simplify always-present response fields. Python calling conventions are unchanged.

When upgrading older generated clients, follow the [Arvalez 2 migration guide](https://github.com/Sygmei/arvalez/blob/main/MIGRATION.md).

## Docker

Run the published image with your project directory mounted:

```bash
docker run --rm -v "$PWD:/work" -w /work arvalez/cli:2.4.0 generate --openapi openapi.json --output-directory generated
```

Use a version tag for reproducible generation, or `latest` to use the latest release. To build the image locally:

```bash
docker build -t arvalez .
docker run --rm -v "$PWD:/work" -w /work arvalez build-ir --openapi openapi.json
```

The repository's `Dockerfile.apiclient` validates `OPENAPI_DOCUMENT` with Redocly CLI's `spec` ruleset before SDK generation.
