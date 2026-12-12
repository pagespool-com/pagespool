---
name: "pagespool"
description: "Connectors for Claude and MCP servers: transcription, citations, audio, video, image and ebook conversion, screenshots, documents to Markdown and PDF. Use it through the Pagespool MCP servers under https://api.pagespool.com/mcp/."
license: "MIT"
compatibility: "Needs network access to https://api.pagespool.com; a tool that needs an account asks for an API key or a sign-in."
---

# Pagespool

Pagespool runs open-source engines as connectors for Claude and as MCP servers for other agents, fifteen in all. They transcribe audio and video, format citations, convert audio, video, images and ebooks and take website screenshots. For documents, MarkItDown and Docling convert to Markdown, WeasyPrint and Gotenberg make PDFs, veraPDF checks PDF/A and PDF/UA, EPUBCheck checks EPUB files and OCRmyPDF makes scans searchable. Every connector has two free runs a day; after them a call costs credits, from a monthly plan or a one-time pack.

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
  - Pagespool for Website Screenshots: https://api.pagespool.com/mcp/websitescreenshots/
  - Pagespool for Image Conversion: https://api.pagespool.com/mcp/imageconversion/
  - Pagespool for Audio Transcription: https://api.pagespool.com/mcp/audiotranscription/
  - Pagespool for Video Transcription: https://api.pagespool.com/mcp/videotranscription/
  - Pagespool for Video Conversion: https://api.pagespool.com/mcp/videoconversion/
  - Pagespool for Calibre: https://api.pagespool.com/mcp/calibre/
  - Pagespool for Audio Conversion: https://api.pagespool.com/mcp/audioconversion/
- A tool that needs an account asks you to sign in; an API key in the `X-API-Key` header works instead. The Claude Code plugin reads it from `PAGESPOOL_API_KEY`.

Maintained by the Pagespool team.
