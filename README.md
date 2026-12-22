# VideoBGRemover MCP Server & Agent Skill

Remote Streamable HTTP MCP server and cross-client Agent Skill for [VideoBGRemover](https://videobgremover.pro/).

## Core Online Tools

- [video background remover](https://videobgremover.pro/) — Remove or replace video backgrounds with AI without a green screen (pay-as-you-go credits, 3-second preview first, 7-day 0-credit mask reuse).
- [green screen remover](https://videobgremover.pro/green-screen-video) — 100% free browser-local WebGL2 green & blue screen chroma keyer (0 uploads, 0 login, Transparent WebM / Lossless MOV / PNG ZIP).
- [blur video online](https://videobgremover.pro/blur-video) — AI video privacy blur for faces, license plates, screens, backgrounds, and custom objects with 0-target automatic credit refund.

## Remote MCP Endpoint

```json
{
  "mcpServers": {
    "videobgremover": {
      "type": "http",
      "url": "https://videobgremover.pro/mcp"
    }
  }
}
```

### Read-Only Tools

| Tool | Purpose |
| :--- | :--- |
| `estimate_video_credits` | Exact preview & full-clip credit quotes, USD pack range, and free local tool routing |
| `diagnose_transparent_video_workflow` | Recommends WebM VP9 alpha vs PNG ZIP vs Lossless MOV and generates HTML5 `<video>` embed snippets |
| `plan_video_privacy_redaction` | Recommends the right face/plate/screen/background blur preset, Gaussian vs Box settings, and credit estimate |

## Install Agent Skill

```bash
npx skills add 1sadjlk/videobgremover-mcp
```

## Support

- Website: https://videobgremover.pro
- Contact: support@videobgremover.pro
- License: MIT
