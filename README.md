# Pagespool

**Connectors for Claude and MCP servers: transcription, citations, video, image and ebook conversion, screenshots, documents to Markdown.**

Pagespool runs open-source engines as connectors for Claude and as MCP servers for other agents. Seven connectors transcribe audio and video, format citations, convert videos, images and ebooks and take website screenshots; each has two free runs a day. MarkItDown converts Word, PowerPoint, Excel and HTML files and the text of PDFs to Markdown through a REST API, an MCP server and web tools, with two free conversions a day and more as a pack or a plan. Six more document engines are free beside it: WeasyPrint, Gotenberg, veraPDF, EPUBCheck, Docling and OCRmyPDF.

## Use it from

### MCP servers

One streamable-HTTP endpoint per server. A tool that needs an account
asks you to sign in; an API key in the `X-API-Key` header works instead.

| Server | Endpoint |
|---|---|
| Pagespool for MarkItDown | `https://api.pagespool.com/mcp/markitdown/` |
| Pagespool for WeasyPrint | `https://api.pagespool.com/mcp/weasyprint/` |
| Pagespool for veraPDF | `https://api.pagespool.com/mcp/verapdf/` |
| Pagespool for Gotenberg | `https://api.pagespool.com/mcp/gotenberg/` |
| Pagespool for EPUBCheck | `https://api.pagespool.com/mcp/epubcheck/` |
| Pagespool for Docling | `https://api.pagespool.com/mcp/docling/` |
| Pagespool for OCRmyPDF | `https://api.pagespool.com/mcp/ocrmypdf/` |
| Pagespool for Citations | `https://api.pagespool.com/mcp/citations/` |
| Pagespool for Website Screenshots | `https://api.pagespool.com/mcp/websitescreenshots/` |
| Pagespool for Image Conversion | `https://api.pagespool.com/mcp/imageconversion/` |
| Pagespool for Audio Transcription | `https://api.pagespool.com/mcp/audiotranscription/` |
| Pagespool for Video Transcription | `https://api.pagespool.com/mcp/videotranscription/` |
| Pagespool for Video Conversion | `https://api.pagespool.com/mcp/videoconversion/` |
| Pagespool for Calibre | `https://api.pagespool.com/mcp/calibre/` |

Claude Code, one server:

```sh
claude mcp add --transport http pagespool-markitdown https://api.pagespool.com/mcp/markitdown/
```

Claude Code, every server: `/plugin marketplace add pagespool-com/pagespool` then `/plugin install pagespool@pagespool` (set `PAGESPOOL_API_KEY` for your key).

Cursor / Windsurf / Cline / Claude Desktop:

```json
{
  "mcpServers": {
    "pagespool-markitdown": {
      "url": "https://api.pagespool.com/mcp/markitdown/"
    }
  }
}
```

One-click installs for every client: https://pagespool.com/connect

**Integrations** (Dify, Python SDK and templates): https://github.com/pagespool-com/pagespool-integrations

## Links

- **Website:** https://pagespool.com/go/github
- **API docs:** https://api.pagespool.com/docs · [OpenAPI](https://api.pagespool.com/openapi.json)
- **Pricing:** https://pagespool.com/pricing
- **Convert Word to Markdown free:** https://pagespool.com/tools/word-to-markdown
- **llms.txt:** https://pagespool.com/llms.txt
- **Privacy policy:** https://pagespool.com/privacy
- **Support:** https://pagespool.com/support

## API

Base URL `https://api.pagespool.com/` — authenticate with an `X-API-Key` header;
anonymous calls work at a lower rate limit.

## About the files here

- `.claude-plugin/` — Claude Code plugin, with this repo as its own marketplace.
- `.mcp.json` — the MCP servers the Claude Code plugin connects to.
- `gemini-extension.json` — Gemini CLI extension manifest.
- `glama.json` — Glama server claim (names the maintainer).
- `mcp.json` — Agent Plugins 1.0 MCP server config.
- `plugin.json` — Agent Plugins 1.0 plugin manifest.
- `skills/` — an Agent Skill (agentskills.io SKILL.md) for skill galleries.
