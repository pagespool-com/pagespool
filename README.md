# Pagespool

**Hosted MarkItDown: Word, PowerPoint, Excel, HTML and PDF text to Markdown, by API or MCP. Free: WeasyPrint, Gotenberg, veraPDF, EPUBCheck, Docling, OCRmyPDF.**

Pagespool hosts MarkItDown, the open-source converter from documents to Markdown. It takes Word, PowerPoint, Excel and HTML files and the text of PDFs, through a REST API, an MCP server and web tools. Six more open-source engines are hosted beside it as free tools: WeasyPrint for HTML to PDF, Gotenberg for Office files and HTML to PDF, veraPDF for PDF/A and PDF/UA checks, EPUBCheck for EPUB checks, Docling for PDF, Office files and images to Markdown and JSON with OCR, and OCRmyPDF for searchable PDFs from scans. Each engine has its own REST API and MCP server, and one API key works for all seven.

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
