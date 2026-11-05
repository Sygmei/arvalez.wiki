# Development

[Generating libraries](Generating-libraries)

## Workspace

Arvalez imports OpenAPI into a shared typed IR and prepares it separately for each generator.

- `crates/arvalez-ir`: shared IR and validation
- `crates/arvalez-openapi`: OpenAPI loader and importer
- `crates/arvalez-target-core`: shared generation, policies, and templates
- `crates/arvalez-target-*`: Go, TypeScript, Python, PythonMini, Nushell, and Terraform generators
- `crates/arvalez-cli`: CLI and corpus runner

## Local checks

```bash
cargo build --workspace --locked
cargo test --workspace --locked
```

Generated-language integration checks use the corresponding language tools when available. Set `ARVALEZ_REQUIRE_GO=1` to require Go checks instead of skipping them when Go is unavailable. Set `ARVALEZ_TEST_PYTHON` to a Python executable with Pydantic and httpx installed for response-model runtime checks.

## Inspect IR and timings

```bash
cargo run -p arvalez-cli -- build-ir --openapi openapi.json
cargo run -p arvalez-cli -- inspect-ir
cargo run -p arvalez-cli -- generate --openapi openapi.json --output-directory generated --timings
```

## APIs.guru corpus

Run the APIs.guru corpus as an on-demand generation test:

```bash
cargo run -p arvalez-cli -- test-apis-guru --report-directory reports/apis-guru
```

By default this command clones `APIs-guru/openapi-directory`, discovers every `openapi.json`, `openapi.yaml`, `swagger.json`, and `swagger.yaml`, and runs generation for each spec. Generated outputs go to a temporary directory unless you pass `--output-directory`, so the repository stays slim.
The checkout is cached under `.arvalez/corpus/openapi-directory/` in the current workspace and refreshed on later runs, so you do not pay the full clone cost every time.
Reports are written into the chosen directory only as timestamped JSON files like `apis-guru-1774593522.json`.
The report dashboard is now a SvelteKit app in [web/corpus-dashboard](https://github.com/Sygmei/arvalez/tree/main/web/corpus-dashboard). It serves the report directory through a small local server, watches for new report JSON files, and updates the UI in real time.
For local dashboard development, run `npm install` once in `web/corpus-dashboard/`, then:

```bash
REPORT_DIRECTORY=/absolute/path/to/reports/apis-guru npm run dev
```

If `REPORT_DIRECTORY` is not set, the app defaults to `../../reports/apis-guru` relative to `web/corpus-dashboard/`.
Use `--jobs N` to control spec-level parallelism; by default Arvalez uses the machine's available parallelism.
Pass `--ui` on a local terminal to get a live `ratatui` dashboard with progress, active specs, and recent completions. Press `q` to hide the UI and fall back to plain progress lines while the run continues.

## Releases

Publishing a GitHub release triggers [the release workflow](https://github.com/Sygmei/arvalez/blob/main/.github/workflows/release.yml), which:

- checks that the release tag matches the workspace version in `Cargo.toml`
- uploads prebuilt `arvalez-cli` binaries for Windows, macOS, and Linux on x86 and arm64 targets
- builds and pushes the multi-arch `arvalez/cli` image to Docker Hub
- publishes the Rust crates to crates.io in dependency order

The workflow expects these GitHub repository secrets:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `CARGO_REGISTRY_TOKEN`

Set up `pre-commit` once after cloning:

```bash
pre-commit install
```

The `pre-commit` config keeps internal workspace dependency versions aligned with the workspace version and regenerates `Cargo.lock` whenever Cargo manifests are part of the commit.

## Cross-language pagination checks

`cargo test --workspace --locked` includes generation and runtime checks for pagination. Install Go, Node and TypeScript (`tsc`), Nushell, and Python with HTTPX and Pydantic 2. Set `ARVALEZ_TEST_PYTHON` to that Python executable and `ARVALEZ_REQUIRE_PAGINATION_RUNTIMES=1` to require every runtime instead of skipping unavailable tools. Tests cover flat and grouped clients, all strategies, starting positions, size limits, termination, request propagation, cancellation, and failure cases.
