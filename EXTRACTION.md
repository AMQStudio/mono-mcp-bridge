# Extraction

- Source: MonoHarness@`292c7435`, path `plugins/mcp-bridge/` → repository root.
- History attribution: `EXTRACTION-HISTORY.txt` (`git log --follow -- plugins/mcp-bridge`; `git-filter-repo` unavailable, no history rewrite in source).
- Package/binary: `body-mcp-bridge` `0.1.0` (+ test-fixture `mock-mcp-server` bin preserved), edition 2024, Apache-2.0. Gateway plugin id stays `mcp-bridge`.
- Manifest changes vs source (only): standalone `[workspace]` root + explicit versions, per-package lints matching MonoHarness, `monoharness-body-kit`/`monoharness-body-sdk` → `{ version = "0.1.0", path = "../Mono-SDK/..." }`, independent `Cargo.lock`. No `.rs` changes.

## Compatibility contract

- Waist-2 `monoharness.body.v1`, protocol `1.0`; compat `(M_msg == M_gw) && (m_msg <= m_gw)` (authority: MonoHarness `crates/protocol`).
- Binary `body-mcp-bridge`, state via `MONOHARNESS_PLUGIN_STATE_DIR`/`MONOHARNESS_BODY_STATE_DIR` (Kit); `--mcp-cmd`/`--mcp-arg`/`--server-id`/`--legacy-2025` and `MONOHARNESS_MCP_*` env unchanged; loopback default unchanged. No migration.

## Gates

1. **SDK publication:** `Mono-SDK` crates unpublished — needs `../Mono-SDK` sibling until crates.io publication.
2. **Conformance:** `monoharness-conformance body --level must` from MonoHarness (`scripts/conformance.sh`).
3. **Cutover:** MonoHarness `plugins/mcp-bridge` stays until owner-approved cutover verified. No remote/push/publication; no live MCP servers contacted during verification.
- OpenSpec: MonoHarness change `extract-remaining-first-party-plugins` (extends `extract-telegram-whatsapp-pilots`).
