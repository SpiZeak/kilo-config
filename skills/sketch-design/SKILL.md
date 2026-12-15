---
name: sketch-design
description: Use when reading Sketch design files (.sketch) through the sketch MCP server (mcp__sketch__* tools) — loading a file from ~/Designs, getting an overview, finding screens and components, extracting design tokens (colours, text and layer styles) or CSS, rendering frames to PNG, or turning a design into styling or components.
---

# Sketch designs via sketch-mcp-server

The `sketch` MCP server reads `.sketch` files directly: structure, styles,
text, design tokens, CSS and rendered PNGs. It does not need Sketch
installed and works on Linux.

- **Repo:** https://github.com/SpiZeak/sketch-mcp-server (fork of
  `mater1996/sketch-mcp-server`; v2 is a Rust rewrite of the TS 1.x server)
- **Releases:** https://github.com/SpiZeak/sketch-mcp-server/releases
- **Issues:** https://github.com/SpiZeak/sketch-mcp-server/issues
- **Local checkout:** `~/Projects/rust/sketch-mcp-server` (`README.md`,
  `CHANGELOG.md`; tool definitions in `src/server.rs`)
- **Full tool reference:** `references/tools.md` next to this file — every
  tool, its parameters and defaults. Read it before using a tool you have
  not used in this session.

## 1. Setup

Claude Code (`~/.claude.json`) runs the local release build:

```json
"sketch": {
  "type": "stdio",
  "command": "/home/max/Projects/rust/sketch-mcp-server/target/release/sketch-mcp-server"
}
```

Other ways to run it (from the README):

- `cargo install --path .` in the checkout, or
  `cargo install --git https://github.com/SpiZeak/sketch-mcp-server`
  (Rust 1.89+), then `claude mcp add sketch -- sketch-mcp-server`.
- Prebuilt static binary per platform on the releases page
  (`sketch-mcp-server-x86_64-unknown-linux-musl` on Linux).
- Streamable HTTP: `sketch-mcp-server --http 127.0.0.1:3000`
  (endpoint `/mcp`; only localhost Host headers unless `--allow-host`).
  Never expose it beyond localhost: `loadSketchByPath` reads any file the
  process can read.

If the `mcp__sketch__*` tools are missing, the binary is probably not
built: `cargo build --release` in the checkout (confirm with the user
first; it is outside the current worktree). Do not swap in the
unmaintained 1.x npm package.

| Environment variable | Effect |
|---|---|
| `SKETCH_MCP_MAX_RESPONSE_BYTES` | Largest JSON result (default 262144; `0` = no limit). Larger results return an error saying how to narrow. |
| `SKETCH_MCP_FONT_DIRS` | Extra font folders for rendering, `PATH`-style. |
| `RUST_LOG` | stderr log filter, e.g. `sketch_mcp_server=debug`. |

## 2. Where the files are

- Design files live in `~/Designs/<project>/`, never in the repo.
  `ls ~/Designs/<project>` first; names often contain an en dash
  (`Malmbergs – Design System.sketch`), so pass the path exactly as listed.
- A project usually has a **library** (design system) file next to a
  **screens** file. Keep them side by side: the server resolves library
  symbols, swatches, shared styles and embedded fonts from a sibling
  `.sketch` named like the library.
- Tokens, foundations and component specs come from the library file;
  page layouts and real content from the screens file.
- Do not unzip `.sketch` files, copy them into a repo, or extract their
  images unless asked.

## 3. Workflow: broad first, then narrow

1. **Load** — `loadSketchByPath` (`~` expanded). Required before any other
   tool. It returns pages, layer counts and token counts. One document is
   loaded per session (stdio); loading another replaces it, and node IDs
   from the previous file stop resolving.
2. **Overview** — `listPages`, then `getNodesSummary` (`groupBy: "type"`,
   optionally `pageId`). The cheapest call.
3. **Structure** — `getPageStructure` with `maxDepth: 1` and
   `includeDetails: false` to see a page's frames/sections; go one level
   deeper only where needed. `getDocumentStructure` with
   `summaryMode: true` or `fields: ["id","name","type","children"]` for
   the whole file. Nodes cut off by depth report `childCount`.
4. **Locate** — `findNodesByName` (substring, returns the layer path) or
   `listNodes` / `listNodesByPage` with `type` and `nameContains`.
5. **Details** — `getMultipleNodeInfo` (up to 100 IDs) instead of many
   `getNodeInfo` calls.
6. **Look** — `renderNodeAsBase64` on frames and components. Documentation
   frames in a design system are often the fastest way to read
   foundations (spacing, radii, breakpoints) that are not stored as tokens.

Positions are relative to the parent layer; `getNodePosition` adds page
coordinates.

## 4. Sketch 2025+ files

Sketch 2025 replaced artboards with frames:

- Screens are `group`s with `kind: "frame"`. Other kinds: `graphic`,
  `group`, `variantSet`, `section`. `listNodes` / `listNodesByPage` accept a
  kind as `type` (`"type": "frame"`).
- Stacks report `layout` (`direction`, `gap`, `justify`, `align`,
  `padding`); layers report `sizing` per axis (`fixed`, `fit`, `fill`,
  `relative`), `minSize`, `maxSize`, `clipsContent`.
- Colours name their colour variable (`"swatch": "Brand/Primary"`); layers
  name their shared style (`sharedStyle`); tint fills have `"tint": true`.
- Variants report `{"set": "Button", "properties": {"Type": "Primary"}}`.
- Borders may report per-side thickness in `sides`.

## 5. Design to code

| Need | Tool |
|---|---|
| Colours, type scale, shared styles | `getDesignTokens` (filter with `type`, `nameContains`) |
| A starting stylesheet | `getDesignTokens` with `format: "css"`: swatches as `:root` custom properties, text styles as `.text-*`, layer styles as `.style-*` |
| Components in the library | `getSymbolMasters` (paginated) |
| A component and its variants | `getComponentSpec` (`name` or `symbolID`): properties, shared CSS, per-variant differences |
| How a screen uses a component | `getSymbolInstances` (`symbolID`), `getSymbolInstanceStyles` for overrides |
| A screen's layout | `getNodeCss` on the frame (`maxDepth` 2–3); stacks become flexbox; instances are not expanded |
| Exact values for one layer | `getNodeInfo` |

Rules:

- **Tokens first.** Build custom properties from swatches and text styles,
  then express components and screens in terms of them. Keep the Sketch
  names 1:1 where the project allows, so designers and code agree; record
  the library version the tokens came from.
- **Generated CSS is a starting point.** Strip absolute positions, fixed
  widths/heights from the artboard size, and `overflow: hidden` added by
  clipping. Keep spacing, radii, colours, type. Map variant `State`s
  (Hover, Pressed, Focus, Disabled) to pseudo-classes, not classes.
- **Drift is a finding, not a token.** Hard-coded colours or sizes that
  match no swatch or text style go on a list for the designer.
- **Confirm visually.** Render the component before claiming the build
  matches, and compare against the built page (`ui-e2e` skill).

## 6. Gotchas

- **Response cap.** A result over ~256 KB is an error that says how to
  narrow. Lower `maxDepth`/`limit`, add `pageId`/`nameContains`, use
  `fields`. Even under the cap, `getComponentSpec` on a big variant set
  (e.g. Button: 5 types × 3 sizes × 5 states) returns tens of KB: use
  `maxDepth: 1` first.
- **Variable fonts in token CSS.** A variable font can come out under its
  instance name (`"Open Sans Roman"` instead of `"Open Sans"`), and a weight
  set through the variable axis (e.g. Medium 500) can be missing from the
  `.text-*` class. Cross-check weights against the typography documentation
  frame or `getNodeInfo` on a text layer.
- **Foundations that are not tokens.** Spacing, radii, breakpoints, grids
  and container widths are often only documentation frames. Render them
  and transcribe; say so when values were transcribed, not exported.
- **Missing fonts.** Renders fall back to a system font when a font is not
  installed or embedded; the render metadata lists `warnings`. Layout
  measurements are then approximate. Add font folders via
  `SKETCH_MCP_FONT_DIRS` if accuracy matters.
- **Large frames.** PNGs are capped at 1568 px on the long edge (`maxSize`),
  so a 1440×3000 frame renders at ~0.5×. Render sub-frames or sections for
  legible detail; `scale: 2` only on small nodes.
- **Renderer limits.** Not drawn yet: text on paths, angular gradients
  (drawn as linear), background blur, inner shadows. Read `getNodeInfo`
  instead of trusting the image in those areas.
- **Library linkage.** Library symbols, swatches and fonts are read from a
  sibling `.sketch` file named like the library. If they show as missing,
  check the library file sits next to the document under that name.
