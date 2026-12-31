# Pagespool

**Connectors for Claude and MCP servers: transcription, citations, audio, video, image and ebook conversion, screenshots, documents to Markdown and PDF.**

Pagespool runs open-source engines as connectors for Claude and as MCP servers for other agents, 49 in all. They transcribe audio and video, format citations, convert audio, video, images and ebooks, take website screenshots, design circuit boards and check them with KiCad, turn OpenSCAD code into 3D models and test their moving parts, export SVG drawings with Inkscape, compile LaTeX to PDF, test public web pages in a Playwright browser, find a website's broken links, check its SEO, read its colors, fonts and spacing, make 3D terrain of real places, build Godot games, make 3D websites and browser games with three.js, draw pixel art maps and sprite sheets for 2D games, make themes for WordPress, run sketches for ESP32 and Arduino boards with their displays and buttons, turn real towns into worlds for Minecraft, make CAD parts as STEP files with FreeCAD, and test AutoLISP routines, PLC programs and CNC G-code in simulations. For documents, MarkItDown and Docling convert to Markdown, WeasyPrint and Gotenberg make PDFs, LibreOffice converts between office formats, veraPDF checks PDF/A and PDF/UA, EPUBCheck checks EPUB files and OCRmyPDF makes scans searchable. Fifteen more draw something to print or keep, among them chess reviews with Stockfish, tournament brackets, barcode labels with Zint, crosswords, circuit diagrams, Sankey diagrams, floor plans and technical drawings as DWG and DXF, graphs with gnuplot and Chart.js and Word documents from Markdown with Pandoc. The first 5 runs on each connector are free, then 2 a day, and Pro has unlimited runs for $9 a month.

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
| Pagespool for Calibre | `https://api.pagespool.com/mcp/calibre/` |
| Pagespool for FFmpeg | `https://api.pagespool.com/mcp/ffmpeg/` |
| Pagespool for LibreOffice | `https://api.pagespool.com/mcp/libreoffice/` |
| Pagespool for KiCad | `https://api.pagespool.com/mcp/kicad/` |
| Pagespool for OpenSCAD | `https://api.pagespool.com/mcp/openscad/` |
| Pagespool for Inkscape | `https://api.pagespool.com/mcp/inkscape/` |
| Pagespool for Playwright | `https://api.pagespool.com/mcp/playwright/` |
| Pagespool for LaTeX | `https://api.pagespool.com/mcp/latex/` |
| Pagespool for Broken Links | `https://api.pagespool.com/mcp/brokenlinks/` |
| Pagespool for Stockfish | `https://api.pagespool.com/mcp/stockfish/` |
| Pagespool for Graphviz | `https://api.pagespool.com/mcp/graphviz/` |
| Pagespool for Zint | `https://api.pagespool.com/mcp/zint/` |
| Pagespool for FontForge | `https://api.pagespool.com/mcp/fontforge/` |
| Pagespool for Dikcube | `https://api.pagespool.com/mcp/dikcube/` |
| Pagespool for Litemapy | `https://api.pagespool.com/mcp/litemapy/` |
| Pagespool for genxword | `https://api.pagespool.com/mcp/genxword/` |
| Pagespool for Pandoc | `https://api.pagespool.com/mcp/pandoc/` |
| Pagespool for pastel | `https://api.pagespool.com/mcp/pastel/` |
| Pagespool for Schemdraw | `https://api.pagespool.com/mcp/schemdraw/` |
| Pagespool for D3 | `https://api.pagespool.com/mcp/d3/` |
| Pagespool for gnuplot | `https://api.pagespool.com/mcp/gnuplot/` |
| Pagespool for Chart.js | `https://api.pagespool.com/mcp/chartjs/` |
| Pagespool for CairoSVG | `https://api.pagespool.com/mcp/cairosvg/` |
| Pagespool for SiteOne Crawler | `https://api.pagespool.com/mcp/siteone/` |
| Pagespool for 3D Terrain | `https://api.pagespool.com/mcp/terrain/` |
| Pagespool for Website Styles | `https://api.pagespool.com/mcp/dembrandt/` |
| Pagespool Game Builder for Godot | `https://api.pagespool.com/mcp/godot/` |
| Pagespool for Arnis | `https://api.pagespool.com/mcp/arnis/` |
| Pagespool for FreeCAD | `https://api.pagespool.com/mcp/freecad/` |
| Pagespool CAD Drawing Studio | `https://api.pagespool.com/mcp/cad/` |
| Pagespool 3D Website and Game Maker for three.js | `https://api.pagespool.com/mcp/threejs/` |
| Pagespool Pixel Art for Games | `https://api.pagespool.com/mcp/pixelart/` |
| Pagespool for CAD LISP | `https://api.pagespool.com/mcp/cadlisp/` |
| Pagespool PLC Simulator | `https://api.pagespool.com/mcp/plc/` |
| Pagespool for CNC G-code | `https://api.pagespool.com/mcp/cnc/` |
| Pagespool for WP Themes | `https://api.pagespool.com/mcp/wpthemes/` |
| Pagespool Electronics Simulator | `https://api.pagespool.com/mcp/electronics/` |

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

Install steps for every client, on each connector's page: https://pagespool.com/connectors

## Links

- **Website:** https://pagespool.com/go/github
- **Pricing:** https://pagespool.com/pricing
- **llms.txt:** https://pagespool.com/llms.txt
- **Privacy policy:** https://pagespool.com/privacy
- **Support:** https://pagespool.com/support

## About the files here

- `.claude-plugin/` — Claude Code plugin, with this repo as its own marketplace.
- `.mcp.json` — the MCP servers the Claude Code plugin connects to.
- `gemini-extension.json` — Gemini CLI extension manifest.
- `glama.json` — Glama server claim (names the maintainer).
- `mcp.json` — Agent Plugins 1.0 MCP server config.
- `plugin.json` — Agent Plugins 1.0 plugin manifest.
- `plugins/` — Claude plugins, one folder each: a skill and, for most, the MCP server it uses.
- `skills/` — an Agent Skill (agentskills.io SKILL.md) for skill galleries.
