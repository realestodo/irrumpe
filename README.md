# Irrumpe OS

Connect Claude Code, Codex or Google Antigravity to Irrumpe using the canonical remote MCP endpoint
`https://mcp.realestodo.com/mcp`. Sign in with your Irrumpe account. Its brand permissions apply to every operation.

## Claude Code

Use Claude Code 2.1.331 or later with the Irrumpe HTTP connector. In an interactive session that supports MCP skills,
open the slash menu for `irrumpe:irrumpe-operator` and `irrumpe:brand-onboarding`. The first guide operates content,
designs, campaigns and project work. The second guides the brand interview, saves answers and requests confirmation
before submission. Both load their supporting files from the server.

To install the connector and its onboarding command from the public marketplace:

```
/plugin marketplace add realestodo/irrumpe
/plugin install irrumpe-os@irrumpe-os
```

The plugin's `/onboarding` command opens the server's onboarding skill. Claude Code also supports connecting the
same endpoint directly. Use the same endpoint path when configuring either connection.

## Codex and Google Antigravity

The standalone manifests point to the packaged operating guides in `.codex-skills/`, generated from the MCP source.
For a Codex install with an existing connected marketplace, use its plugin installation flow. To register the server
in Codex when needed:

```
codex mcp add irrumpe --url https://mcp.realestodo.com/mcp
codex mcp login irrumpe
```

For Antigravity, install with `agy plugin install https://github.com/realestodo/irrumpe` and authenticate the
Irrumpe server. Ask to operate the platform or start brand onboarding in natural language.

## Saving a design

Resolve the brand and its capabilities, read the dimension's write contract, and call `design_document_validate`
with the proposed flat save arguments. Correct errors at the returned paths and review warnings. Pass the successful
`upsert_arguments` to `brand_center_item_upsert` and read the saved item to confirm its revision.

See [Support](SUPPORT.md) for connection help.
