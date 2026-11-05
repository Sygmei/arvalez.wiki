# Arvalez documentation

Arvalez generates clients from OpenAPI using a shared typed intermediate representation. It supports Go, TypeScript, Python, PythonMini, and Nushell, plus opt-in Terraform adapters for Go SDKs.

## Start here

- [Getting started](Getting-started): installation, generation, and Docker.
- [Language guides](Languages): setup, authentication, requests, errors, models, and testing.
- [Example API](Example-API): download the specification used throughout the guides.

## By language

- [Go](Go)
- [TypeScript](TypeScript)
- [Python](Python)
- [PythonMini](PythonMini)
- [Nushell](Nushell)

## Integrations

- [Terraform adapters](Terraform-adapters): framework model/value conversion for Go SDKs.

## Shared reference

- [Configuration](Configuration): shared defaults, target overrides, package versions, and enabled targets.
- [Response model policies](Response-model-policies): always-present nullable responses, model overrides, and response variants.
- [Template overrides](Templates): customize or suppress generated files.
- [Development](Development): workspace structure, tests, corpus dashboard, and releases.
- [Arvalez 2 migration guide](https://github.com/Sygmei/arvalez/blob/main/MIGRATION.md): update existing generated Go and TypeScript call sites.

[Repository](https://github.com/Sygmei/arvalez) · [Releases](https://github.com/Sygmei/arvalez/releases)
