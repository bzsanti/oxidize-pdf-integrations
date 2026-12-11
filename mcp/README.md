# MCP Server Manifest

This directory holds the canonical `server.json` manifest for the oxidize-pdf MCP server registered at the [Model Context Protocol Registry](https://registry.modelcontextprotocol.io) under `io.github.bzsanti/oxidize-pdf-mcp`.

The server itself ships as part of the [`oxidize-pdf`](https://pypi.org/project/oxidize-pdf/) PyPI package (entry point `oxidize-mcp`); this directory only owns the registry manifest.

## How to publish a new version

1. Publish the corresponding `oxidize-pdf` PyPI release first (handled by `oxidize-python/.github/workflows/release.yml`).
2. Update `version`, `packages[0].version`, and the pinned `runtimeArguments` `--from` value in `mcp/server.json` and record the release in `CHANGELOG.md`. Merge those changes after the compatibility checks pass so the canonical manifest matches the release.
3. From the GitHub Actions UI of `oxidize-pdf-integrations` (or via `gh` CLI), trigger the **Publish MCP Server** workflow:

   ```bash
   gh workflow run publish-mcp.yml -R bzsanti/oxidize-pdf-integrations -f version=0.25.0
   ```

The workflow changes only its temporary checkout; it does not commit version updates back to this repository.

Changing `mcp/server.json` triggers the LangChain, LlamaIndex and Haystack test
matrices on Python 3.10–3.13. Each installs the exact bridge version declared in
the manifest, so the corresponding PyPI package must exist before CI can pass.

The workflow patches the `version` field in this `server.json` for both the server and the package descriptor, validates the manifest against the registry schema, then publishes via `mcp-publisher` authenticated with GitHub OIDC (no secrets required).

## Authentication model

`mcp-publisher login github-oidc` consumes the OIDC token GitHub Actions provides automatically when `id-token: write` is granted to the job. The MCP Registry validates the token against the `bzsanti` GitHub identity, which owns the `io.github.bzsanti/*` namespace.

No PAT, no client secret, no manual token rotation.

## Local command and candidate validation

```sh
uvx --from "oxidize-pdf[mcp]==0.25.0" oxidize-mcp
pytest tests/ -q
```

The runtime arguments explicitly select the MCP extra; package arguments select
`oxidize-mcp`. Before PyPI publication, test against the candidate wheel using
`oxidize-python/scripts/check_mcp_install.py WHEEL --integrations-dir .`.
The `Test MCP packaging` workflow can build a specified bridge ref for this
check. Adapter jobs install exactly the bridge version declared in the manifest,
so that version must already exist on PyPI before those matrices can pass.

## Version fields

`server.json` states the version three times and all three must match: `version`,
`packages[0].version`, and the `oxidize-pdf[mcp]==X` pin inside
`packages[0].runtimeArguments`. They track the **PyPI bridge release**, not the
MCP server implementation: the `initialize` handshake reports
`serverInfo.version = 1.0.0` from `oxidize_pdf/mcp/server.py`, and
`oxidize-python/tests/mcp_tests/test_stdio.py` asserts that value. Anything
correlating a registry entry with a running server should read the
`oxidize://version` resource, which returns both numbers.

`.github/workflows/mcp-registry-drift.yml` checks this on a schedule and on
manifest changes. It fails when the tracked manifest is behind the version the
registry marks `isLatest`, when the three fields disagree, when the published
record is internally inconsistent, or when the declared version is absent from
PyPI. A manifest ahead of the registry is a warning, because publishing is the
step that follows merging the manifest.

This manifest describes local stdio execution. It does not publish a hosted
ChatGPT integration; that requires a separate remote connection/deployment.
