# Arvalez documentation

Arvalez generates clients from OpenAPI using a shared typed intermediate representation. It supports Go, TypeScript, Python, PythonMini, and Nushell, plus opt-in Terraform adapters for Go SDKs.

- [Getting started](Getting-started): installation, client generation, named inputs, and Docker.
- [Configuration](Configuration): shared defaults, target overrides, package versions, and enabled targets.
- [Response model policies](Response-model-policies): always-present nullable responses, model overrides, and response variants.
- [Template overrides](Templates): customize or suppress generated files.
- [Terraform adapters](Terraform-adapters): framework model/value conversion, nulls, unknowns, and provider integration.
- [Development](Development): workspace structure, tests, corpus dashboard, and releases.
- [Arvalez 2 migration guide](https://github.com/Sygmei/arvalez/blob/main/MIGRATION.md): update existing generated Go and TypeScript call sites.

[Repository](https://github.com/Sygmei/arvalez) · [Releases](https://github.com/Sygmei/arvalez/releases)
