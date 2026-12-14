# Zao Agent Plugin (`zao`)

Official AI Agent Plugin & Skills bundle for **Zao (造像)** — connecting coding and chat assistants to Zao's **Remote MCP v1.0 Server** (`https://zao.pics/mcp`, OAuth 2.1 + Bearer) and bundled local CLI skill (`@zao-pics/cli`).

[Website](https://zao.pics) · [API Docs](https://zao.pics/docs) · [TypeScript SDK](https://github.com/zao-pics/zao-sdk) · [CLI](https://github.com/zao-pics/zao-cli)

## Capabilities

- **Image generation & multi-reference editing**
- **Video generation** (T2V / I2V / R2V)
- **Audio generation** (TTS with SRT/timestamps, SFX, Music)
- **Persistent Zao Drive material library** (`drive:<id>`)
- **Video X-Ray analysis & calibrated visual QA**
- **Deterministic media sandbox** (`render_overlay`, `remove_background`, `upscale_image`, `concat_videos`, `smart-crop`, `sandbox_exec`)

## Connect Remote MCP Directly

Add the Streamable HTTP endpoint to any MCP-compatible client (Claude Code, Cursor, Antigravity, Codex, etc.):

```json
{
  "mcpServers": {
    "zao": {
      "type": "streamable-http",
      "url": "https://zao.pics/mcp"
    }
  }
}
```

Authentication uses **OAuth 2.1** automatic discovery (or a Bearer API key from `https://zao.pics/developer/keys`).

## Repository Structure

```text
.
├── .claude-plugin/plugin.json   # Claude plugin manifest
├── plugin.json                  # Agent Plugin v1.0 manifest
├── mcp.json                     # Streamable HTTP MCP server config
├── skills/
│   ├── zao/SKILL.md             # Remote MCP workflow & cost-quote SOP
│   └── zao-cli/                 # Fallback CLI skill for headless/CI shells
├── NOTICE                       # Attribution notice
└── LICENSE                      # Apache-2.0
```

## Testing

```bash
node --test zao.test.mjs
```

## License

[Apache-2.0](./LICENSE) (see [NOTICE](./NOTICE) for attribution details).
