# Mono-MCPBridge

MCP bridge Waist-2 (`monoagens.body.v1`) body binary `body-mcp-bridge` — extracted from MonoHarness `plugins/mcp-bridge`. Gateway plugin id remains `mcp-bridge`; binary name, state dir (Kit env chain), and wire format are unchanged. A `mock-mcp-server` fixture binary (test-only) is preserved under `tests/fixtures/`.

## Build / test

Requires sibling `Mono-SDK` (unpublished gate, see `EXTRACTION.md`):

```sh
cargo test
cargo build --release   # produces body-mcp-bridge
```

Offline smoke: feed a `body/discover` JSON-RPC line on stdin — with no `--mcp-cmd`, the bridge uses its loopback transport. Live MCP server: `--mcp-cmd <cmd> --mcp-arg <arg>` or `MONOAGENS_MCP_CMD`/`MONOAGENS_MCP_ARGS`/`MONOAGENS_MCP_SERVER_ID`. License: Apache-2.0.
