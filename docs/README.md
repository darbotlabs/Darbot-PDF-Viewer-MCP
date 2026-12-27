# Darbot PDF Viewer MCP documentation

This repository currently has no documentation framework or renderer. This directory is the
**Markdown fallback**: GitHub and VS Code render the pages directly. A dependency-free
[`index.html`](index.html) preview is provided for local and browser review; it is not a generated
site and does not claim to be a Pages deployment.

Evidence below is based on revision `d8d186cd2319280ed5ee340b3515ee0e10c8e8c8`. For every
substantive statement, `[source: ...]` points to a repository path and line range. Claims marked
**Inferred** are architectural explanations derived from those files rather than explicit public
contracts.

## Quick start

### Use the extension

1. Use VS Code `^1.104.0` (the extension manifest requirement).
2. Install the `darbotlabs.darbot-pdf-viewer-mcp` extension from the marketplace, or run:
   ```bash
   code --install-extension darbotlabs.darbot-pdf-viewer-mcp
   ```
3. Open a `.pdf` in VS Code. The custom editor selector associates PDF files with the extension.
4. Use **Darbot PDF Viewer** commands from the Command Palette for text, image, summary, search,
   page, analysis, table, and export workflows.

The root README currently advertises VS Code 1.85.0+, but the manifest is authoritative for this
revision and requires `^1.104.0`. [source: `/package.json:7-10`, `/package.json:41-132`,
`/README.md:221-230`]

### Develop locally

Prerequisites: Git, Node.js, npm, and the native libraries required by the `canvas` package.

```bash
git clone https://github.com/darbotlabs/Darbot-PDF-Viewer-MCP.git
cd Darbot-PDF-Viewer-MCP
npm install
npm run compile
npm run lint
npm run test:validation
```

`npm test` launches the VS Code extension test runner and can download a VS Code build; the runner
allows known network/download failures to be skipped. [source: `/package.json:134-146`,
`/src/test/runTest.ts:1-42`]

Ubuntu/Debian native packages and the macOS/Windows alternatives are listed in
[`/DOCKER.md`](../DOCKER.md). The repository also provides a Docker workflow:

```bash
docker-compose up dev
docker-compose run build
docker-compose run package
```

[source: `/Dockerfile:1-49`, `/docker-compose.yml:1-50`, `/DOCKER.md:1-91`]

## Architecture

**Inferred:** activation flows through four cooperating layers:

1. [`/src/extension.ts`](../src/extension.ts) initializes the MCP provider, registers the custom PDF
   editor, injects the provider into command handlers, and registers disposables.
2. [`/src/providers/PdfProvider.ts`](../src/providers/PdfProvider.ts) resolves the readonly custom
   editor, embeds the selected PDF, and connects the webview to resources under `resources/`.
3. [`/src/commands/index.ts`](../src/commands/index.ts) provides the 13 manifest commands. Most
   processing commands prompt for a PDF and delegate work to the MCP provider.
4. [`/src/providers/McpProvider.ts`](../src/providers/McpProvider.ts) owns an in-extension registry
   of 14 processing tools. [`/src/utils/pdf-processor.ts`](../src/utils/pdf-processor.ts) performs
   text, metadata, image, conversion, search, structure, and table operations.

[source: `/src/extension.ts:7-46`, `/src/providers/PdfProvider.ts:7-94`,
`/src/commands/index.ts:8-98`, `/src/providers/McpProvider.ts:9-275`,
`/src/utils/pdf-processor.ts:14-536`]

The current `McpProvider` is a tool registry used inside the extension. It does **not** expose an MCP
transport/server endpoint. Treat `MCP` references as extension-internal APIs until transport wiring
is implemented. [source: `/src/providers/McpProvider.ts:153-275`]

## Main workflows and APIs

### VS Code commands

The extension contributes 13 commands:

- Open PDF, zoom in/out, and fit to page.
- Extract all text, extract a page's text, extract images, extract a page as an image.
- Search text, summarize, analyze structure, and extract tables.
- Export the first PDF page to SVG, JPEG, or PNG, or convert document text and metadata to Markdown.

The zoom command handlers currently display "will be implemented" notifications; the toolbar's
browser-side controls are implemented independently in the viewer resources.
[source: `/package.json:41-132`, `/src/commands/index.ts:102-697`,
`/resources/webview/js/pdf-viewer.js:1-172`]

### Internal tool API

`McpProvider.executeMcpTool(toolName, ...args)` executes a registered function:

| Tool | Arguments | Result |
| --- | --- | --- |
| `extract_pdf_text` | `pdfPath` | extracted text |
| `extract_pdf_metadata` | `pdfPath` | metadata object |
| `extract_pdf_images` | `pdfPath`, optional `outputDir` | output paths (first 10 pages) |
| `convert_pdf_to_svg` | `pdfPath`, optional `outputPath` | output path; first page |
| `convert_pdf_to_jpeg` | `pdfPath`, optional `outputPath` | output path; first page |
| `convert_pdf_to_png` | `pdfPath`, optional `outputPath` | output path; first page |
| `convert_pdf_to_markdown` | `pdfPath`, optional `outputPath` | output path |
| `get_pdf_summary` | `pdfPath` | metadata plus a 500-character text sample |
| `get_pdf_page_count` | `pdfPath` | page count |
| `extract_pdf_page_text` | `pdfPath`, `pageNumber` | page text |
| `extract_pdf_page_image` | `pdfPath`, `pageNumber`, optional `outputPath` | output path |
| `search_pdf_text` | `pdfPath`, `searchTerm` | page, context, and position matches |
| `analyze_pdf_structure` | `pdfPath` | basic counts and heuristic analysis |
| `extract_pdf_tables` | `pdfPath` | heuristically detected table rows |

Page boundaries, searches, and tables fall back to estimations when explicit form-feed boundaries
are unavailable; these are heuristic APIs, not layout-preserving PDF parsers.
[source: `/src/providers/McpProvider.ts:153-267`, `/src/utils/pdf-processor.ts:57-80`,
`/src/utils/pdf-processor.ts:285-406`, `/src/utils/pdf-processor.ts:477-536`]

### REST/connector documentation

[`/swagger/swagger.json`](../swagger/swagger.json) and
[`/swagger/README.md`](../swagger/README.md) describe a proposed REST connector surface for Copilot
Studio. The TypeScript repository does not implement or host those HTTP endpoints; an adapter or
service is required before using them. [source: `/swagger/swagger.json:1-40`,
`/src/providers/McpProvider.ts:153-267`]

## Configuration

- The extension manifest contributes no `configuration` keys, so end users currently have no
  extension settings. Work is controlled through command dialogs and extension storage.
  [source: `/package.json:41-132`]
- Generated images and exports without explicit output paths go under the extension's global
  storage URI. [source: `/src/providers/McpProvider.ts:69-139`]
- TypeScript is strict, targets ES2020, uses CommonJS modules, and emits from `src/` to `out/`.
  [source: `/tsconfig.json:1-22`]
- ESLint validates TypeScript in `src/`. [source: `/eslint.config.js:1-29`]
- CI runs lint, compilation, extension tests, validation, packaging, and security audit jobs.
  [source: `/.github/workflows/ci.yml:1-103`]

## Validation

Run the documented repository checks:

```bash
npm run compile
npm run lint
npm run test:validation
npm run validate:production
```

`test:validation` is a compile/lint smoke check, while `validate:production` inspects package
metadata, assets, commands, build output, and documentation. `npm test` is the Electron/VS Code
integration suite. [source: `/package.json:134-146`, `/validate-production.js:1-240`]

## Troubleshooting

- **Native module build/install fails:** use the Docker workflow or install the platform-specific
  Cairo/Pango/PNG/JPEG/GIF libraries documented in [`/DOCKER.md`](../DOCKER.md).
- **Docker cannot access the socket:** ensure the current user belongs to the `docker` group, then
  start a new login session.
- **Extension dependencies appear missing:** rebuild with `npm ci` and rerun `npm run compile`.
  The repository uses `package-lock.json`, while the Docker image uses `npm install`.
- **VS Code test download fails:** inspect the `VSCODE_VERSION` environment variable and network
  access. The test runner skips known download errors by design.
- **Image or conversion output is incomplete:** conversions generate only the first page; image
  extraction is capped at 10 pages. Use page-image extraction for a specific page.
- **Search/table/page text looks approximate:** the processor falls back to character-based page
  estimates and whitespace heuristics. Re-check results against the rendered PDF.

[source: `/DOCKER.md:179-236`, `/src/test/runTest.ts:14-42`,
`/src/utils/pdf-processor.ts:57-80`, `/src/utils/pdf-processor.ts:285-406`,
`/src/utils/pdf-processor.ts:477-536`]

## Existing guides

- [`/README.md`](../README.md) — user-facing overview and marketplace information
- [`/CONTRIBUTING.md`](../CONTRIBUTING.md) — contribution workflow
- [`/DOCKER.md`](../DOCKER.md) — containerized development
- [`/swagger/README.md`](../swagger/README.md) — connector schema
- [`/PRODUCTION-READINESS.md`](../PRODUCTION-READINESS.md) — release checks

## Documentation preview and publication boundary

Open [`index.html`](index.html) directly in a browser for the static landing-page preview. To avoid
publishing private material or changing repository visibility, this change neither enables GitHub
Pages nor includes a publishing workflow. A repository-authorized Pages action may refresh the
repository card's GitHub.io preview separately after review.
