---
name: "pagespool"
description: "Seven open-source document engines behind one API key: Docling, MarkItDown, WeasyPrint, veraPDF, Gotenberg, OCRmyPDF, EPUBCheck. Use it through the Pagespool MCP servers under https://api.pagespool.com/mcp/."
license: "MIT"
compatibility: "Needs network access to https://api.pagespool.com; a tool that needs an account asks for an API key or a sign-in."
---

# Pagespool

Pagespool hosts seven open-source document engines under their own names: Docling, MarkItDown, WeasyPrint, veraPDF, Gotenberg, OCRmyPDF and EPUBCheck. Each engine has its own REST API, MCP server and web tool, and one API key works for all seven. Docling, veraPDF and Gotenberg answer on their own routes, so their clients work with a new base URL. The servers are in Germany.

## Connect

- MCP endpoints (streamable HTTP), one per server:
  - Pagespool for Docling: https://api.pagespool.com/mcp/docling/
  - Pagespool for MarkItDown: https://api.pagespool.com/mcp/markitdown/
  - Pagespool for WeasyPrint: https://api.pagespool.com/mcp/weasyprint/
  - Pagespool for veraPDF: https://api.pagespool.com/mcp/verapdf/
  - Pagespool for Gotenberg: https://api.pagespool.com/mcp/gotenberg/
  - Pagespool for OCRmyPDF: https://api.pagespool.com/mcp/ocrmypdf/
  - Pagespool for EPUBCheck: https://api.pagespool.com/mcp/epubcheck/
- A tool that needs an account asks you to sign in; an API key in the `X-API-Key` header works instead. The Claude Code plugin reads it from `PAGESPOOL_API_KEY`.
- API reference: https://api.pagespool.com/docs

Maintained by the Pagespool team.
