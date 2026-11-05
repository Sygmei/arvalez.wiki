# Nushell

Generates a Nushell module with API commands and model record constructors. The output consists of `mod.nu`, `client.nu`, `models.nu`, and a README.

## Generate and configure

```bash
arvalez-cli generate-nushell --openapi openapi.json --output-directory generated/nushell-client
```

```toml
[target.nushell]
default_base_url = "https://api.example.com"

[target.nushell.package]
name = "acme_client"
version = "1.0.0"
```

## Call an operation

Load the generated module in Nushell. For the example operation in [Language guides](Languages):

```nushell
use generated/nushell-client/mod.nu *
get-widget "abc" --page 1 --base-url "https://api.example.com"
```

Path parameters are positional arguments; query and header parameters are flags. Request bodies use `--body`. Every API command accepts `--base-url` to override the configured default. With tag grouping enabled, commands use the first tag as a prefix, such as `widgets get-widget`.

Model constructors are exported from `models.nu` as `make-<model-name>`. Inspect the generated signature for its required arguments and optional flags. Enum constructors check their values against the declared choices.

## Nullable responses

```toml
[target.nushell.models]
response_fields = "always_present"
```

Affected response constructors require all declared fields. Nullable fields accept `null`; argument and record annotations use `any` where Nushell cannot express the nullable type. Requests keep their schema behavior, and shared models may gain response variants.


See [Configuration](Configuration), [Response model policies](Response-model-policies), and [Template overrides](Templates) for shared settings and customization.
