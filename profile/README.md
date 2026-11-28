## JsonCut

Create images and videos with AI or by hand, keep every layer editable, and turn one design into every version you need.

- **[JsonCut Studio](https://jsoncut.com)**: browser editor for images and videos with an AI Director that builds the first cut for you
- **Templates and bulk**: publish a design with editable fields and render it for many products, languages or formats
- **API**: render projects and templates from your own code or automation

### Use JsonCut from Claude, ChatGPT and other agents

JsonCut runs a hosted MCP server. Your agent can create a project, render frames to check its work, fix what looks off and
export the final file, all inside your JsonCut workspace.

```
https://mcp.jsoncut.com/mcp
```

Sign-in is OAuth, no API key needed.

- **Claude**: install [JsonCut Studio – Image & Video Editing](https://claude.ai/directory/jsoncut-image-video-editor) from the Claude directory
- **Claude Code**: `claude mcp add --transport http --scope user jsoncut https://mcp.jsoncut.com/mcp`
- **ChatGPT, Codex, Cursor, Gemini CLI**: see the [setup guide](https://jsoncut.com/docs/mcp/)

### Links

[Website](https://jsoncut.com) · [Docs](https://jsoncut.com/docs/) · [MCP setup](https://jsoncut.com/docs/mcp/) · [Pricing](https://jsoncut.com/pricing/)
