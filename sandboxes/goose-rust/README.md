# Goose + Rust Sandbox

OpenShell sandbox image with [Goose](https://github.com/aaif-goose/goose) and the
Rust toolchain for agent-driven Rust development.

Requires OpenShell host **≥ 0.0.72** (same as the [goose sandbox](../goose/README.md)).

## What's Included

- Everything from the [goose sandbox](../goose/README.md) (Goose CLI, épinettes
  skill, hints, MCP policy, minimal config)
- **Rust toolchain** (`1.96.0`) with `rustfmt` and `clippy`
- **Native build deps** — `pkg-config`, `libssl-dev` (`build-essential` from base)
- Writable Cargo home at `/sandbox/.cargo` (toolchain in `/usr/local/rustup`)
- **`.goosehints`** — Rust-specific hints appended to the goose global hints at
  `/sandbox/.config/goose/.goosehints`

## Build

```bash
docker build -t openshell-goose-rust .
```

To build against a locally built goose image:

```bash
docker build -t openshell-goose-rust \
  --build-arg BASE_IMAGE=openshell-goose:latest \
  sandboxes/goose-rust
```

## Usage

### Create a sandbox

```bash
openshell sandbox create --from goose-rust
```

See the [goose sandbox](../goose/README.md) for provider configuration.

### Verify Rust

```bash
rustc --version
cargo new hello && cd hello && cargo build
```

### Run Goose

```bash
goose configure
goose session
```
