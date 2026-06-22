# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a collection of standalone HTML prototypes and demos. Each file is self-contained with embedded CSS and vanilla JavaScript — no build step, no package manager, no framework.

## Development Server

```
npx serve -p 3000 .
```

## Architecture

All files are single-file HTML apps with inlined CSS and JS. No external build tools or transpilation.

### Files

- **gps-merge/index.html** — "TrailMerge" GPX track merger; forest/green color scheme; Leaflet.js map with drag-and-drop GPX upload, client-side XML parsing, track merging; test GPX fixtures in `gps-merge/test-track-{a,b,c}.gpx`
### External Dependencies (CDN only)

- **Leaflet.js v1.9.4** — used in gps-merge/index.html for interactive maps
- **Figma MCP capture script** (`mcp.figma.com`) — included in gps-merge/index.html for sending elements to Figma designs

## Assets

Icons and illustrations must always be embedded as inline SVG whenever possible. Never use `<img src="...svg">` or PNG/JPG for icons — inline SVG avoids network requests, broken-asset failures, and scales losslessly. When Figma exports contain background rects or page-context wrappers, strip them and keep only the meaningful path(s).

## No Tests or CI

There are no tests, linters, or CI pipelines configured in this project.
