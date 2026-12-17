# Kling AI CN (可灵 AI 国内版) for Hermes Agent

Portable Agent Plugins v1 package connecting Hermes Agent to Kling AI's official China remote MCP server (`https://klingai.com/mcp/plugin`, Streamable HTTP + OAuth 2.1), alongside Kling AI's multimodal creative workflow skills.

> Looking for the Global service (`https://kling.ai/mcp/plugin`)? Use [kling-ai](https://github.com/klingai-developer/kling-ai-hermes-plugin) (`hermes plugins install kling-ai`). China (`klingai.com`) and Global (`kling.ai`) accounts, credits, and tasks are separate.

## What is included

- **Remote MCP Server (`mcp.json`)**: `https://klingai.com/mcp/plugin` (Streamable HTTP, browser OAuth sign-in with a Kling China account, no API key in config).
- **Bundled Skills (`skills/`)**:
  - `kling-ai`: Core routing, OAuth/billing confirmation rules, Elements, saved voices, motion library, uploads, task tracking (`query_tasks`), and audio stem downloads.
  - `kling-ai-generate-image`: Image prompt construction, generation, and editing workflows.
  - `kling-ai-generate-video`: Video prompts, storyboards, HDR settings, text-to-video, image-to-video, 480p-to-1080p draft upgrade (`draft_to_final_video`), omni-reference, keyframe, and motion-control workflows.
  - `kling-ai-generate-audio`: Text-to-audio and audio-edit workflows (Kling Audio 1.0).

## Installation in Hermes Agent

```bash
hermes plugins install kling-ai-cn
hermes plugins enable kling-ai-cn
```

Or connect the remote China MCP directly:

```bash
hermes mcp add kling-ai-cn --url https://klingai.com/mcp/plugin --auth oauth
```

## Official Resources

- **Official Kling AI China MCP Guide**: https://klingai.com/app/mcp/guide
- **Official Kling AI China Plugin Repo**: https://github.com/klingai-tech/claude-plugin-cn
- **Publisher**: KLING AI Pte Ltd (`https://klingai.com/`)

## Security & Billing Disclosure

- **Hosted-only connector**: No local executable code is shipped; every MCP tool call communicates with `https://klingai.com/mcp/plugin` using OAuth credentials authorized by the user's China account.
- **Credit-consuming operations**: Generation tools (`text_to_image`, `image_to_image`, `text_to_video`, `image_to_video`, `omni_ref_video`, `motion_control`, `text_to_audio`, `audio_edit`, etc.) consume Kling China account credits (`灵感值`) when executed. This package declares `"trust": "untrusted"` under `com.nousresearch.hermes` so Hermes gates write-capable calls for explicit user approval.

## License

MIT — see [LICENSE](LICENSE).
