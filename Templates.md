# Template overrides

[Generating libraries](Generating-libraries)

Templates are bundled in the CLI. Override individual files without copying a complete target. To inspect the defaults:

```bash
arvalez-cli dump-templates --target typescript --output-directory templates/typescript
```

The dump command supports `typescript`, `python-mini`, and `terraform`. For those targets, the dumped directory is the authoritative list for your installed version. For Go, Python, and Nushell, inspect the `templates` directory of the corresponding crate in the repository.

## Go

The Go backend also supports bundled default Tera templates with selective overrides:

```bash
cargo run -p arvalez-cli -- generate-go --openapi openapi.json --template-dir ./templates/go
```

Supported override names are:

- `root/go.mod.tera`
- `root/README.md.tera`
- `root/models.go.tera`
- `root/params.go.tera`
- `root/client.go.tera`
- `root/utils.go.tera`
- `partials/input_setters.go.tera`
- `partials/model_struct.go.tera`
- `partials/service.go.tera`
- `partials/client_method.go.tera`
- `partials/array_parameter.go.tera`

## Python and TypeScript

Override only selected Python templates:

```bash
cargo run -p arvalez-cli -- generate-python --openapi openapi.json --template-dir ./templates/python
```

The Python backend ships with bundled default Tera templates inside the binary. Override files are optional and can be provided selectively. Supported override names are:

- `partials/client_class.py.tera`
- `partials/client_method.py.tera`
- `partials/model.py.tera`
- `partials/tag_client_class.py.tera`
- `root/README.md.tera`
- `root/pyproject.toml.tera`
- `root/src/{package_name}/__init__.py.tera`
- `root/src/{package_name}/client.py.tera`
- `root/src/{package_name}/models.py.tera`
- `root/src/{package_name}/py.typed.tera`
- `root/src/{package_name}/utils.py.tera`

To **suppress** a default output file entirely, place an empty file whose name starts with `~` in the same directory as the template it targets. For example, placing `root/~pyproject.toml.tera` in your template directory will prevent `pyproject.toml` from being generated at all.

Override only selected TypeScript templates:

```bash
cargo run -p arvalez-cli -- generate-typescript --openapi openapi.json --template-dir ./templates/typescript
```

The TypeScript backend also ships with bundled default Tera templates inside the binary. Supported override names are:

- `root/package.json.tera`
- `root/tsconfig.json.tera`
- `root/README.md.tera`
- `root/src/models.ts.tera`
- `root/src/params.ts.tera`
- `root/src/client.ts.tera`
- `root/src/utils.ts.tera`
- `root/src/index.ts.tera`
- `partials/model_interface.ts.tera`
- `partials/client_method.ts.tera`
- `partials/tag_group.ts.tera`

Response policies are prepared before rendering. Existing template contexts expose the prepared models; `model_policies` also exposes the effective policy metadata. Review customized model and setter templates when enabling [response model policies](Response-model-policies).
