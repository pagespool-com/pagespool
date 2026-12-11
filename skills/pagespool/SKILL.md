---
name: "pagespool"
description: "Hosted MarkItDown: Word, PowerPoint, Excel, HTML and PDF text to Markdown, by API or MCP. Free: WeasyPrint, Gotenberg, veraPDF, EPUBCheck, Docling, OCRmyPDF. Use it through the Pagespool MCP servers under https://api.pagespool.com/mcp/."
license: "MIT"
compatibility: "Needs network access to https://api.pagespool.com; a tool that needs an account asks for an API key or a sign-in."
---

# Pagespool

Pagespool hosts MarkItDown, the open-source converter from documents to Markdown. It takes Word, PowerPoint, Excel and HTML files and the text of PDFs, through a REST API, an MCP server and web tools. Six more open-source engines are hosted beside it as free tools: WeasyPrint for HTML to PDF, Gotenberg for Office files and HTML to PDF, veraPDF for PDF/A and PDF/UA checks, EPUBCheck for EPUB checks, Docling for PDF, Office files and images to Markdown and JSON with OCR, and OCRmyPDF for searchable PDFs from scans. Each engine has its own REST API and MCP server, and one API key works for all seven.

## Connect

- MCP endpoints (streamable HTTP), one per server:
  - Pagespool for MarkItDown: https://api.pagespool.com/mcp/markitdown/
  - Pagespool for WeasyPrint: https://api.pagespool.com/mcp/weasyprint/
  - Pagespool for veraPDF: https://api.pagespool.com/mcp/verapdf/
  - Pagespool for Gotenberg: https://api.pagespool.com/mcp/gotenberg/
  - Pagespool for EPUBCheck: https://api.pagespool.com/mcp/epubcheck/
  - Pagespool for Docling: https://api.pagespool.com/mcp/docling/
  - Pagespool for OCRmyPDF: https://api.pagespool.com/mcp/ocrmypdf/
  - Pagespool for Citations: https://api.pagespool.com/mcp/citations/
- A tool that needs an account asks you to sign in; an API key in the `X-API-Key` header works instead. The Claude Code plugin reads it from `PAGESPOOL_API_KEY`.
- API reference: https://api.pagespool.com/docs

Maintained by the Pagespool team.
