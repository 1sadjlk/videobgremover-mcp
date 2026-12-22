# VideoBGRemover MCP Plugin

Connect your AI coding or video workflow agent to [VideoBGRemover](https://videobgremover.pro/) via Streamable HTTP (`https://videobgremover.pro/mcp`) with zero API keys or local binaries.

## Tools Included

1. **`estimate_video_credits`** — Computes exact preview and full-clip credit quotes (1 credit/sec standard cutout & single blur, 2 credits/sec dual face + plate blur, flat 1 credit screen blur, 0 credits for browser-local green/blue screen chroma key).
2. **`diagnose_transparent_video_workflow`** — Recommends the right alpha export format (Transparent WebM VP9 alpha, RGBA PNG Sequence ZIP, or local Lossless MOV) and generates copy-ready HTML5 `<video>` embed snippets.
3. **`plan_video_privacy_redaction`** — Selects the right AI blur preset (faces, license plates, screens, background, or custom objects) with Gaussian/Box tuning advice and zero-target auto-refund notes.
