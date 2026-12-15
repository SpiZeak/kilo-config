# sketch-mcp-server tool reference

All 20 tools of sketch-mcp-server v2.1.2
(https://github.com/SpiZeak/sketch-mcp-server). Tool names are exposed as
`mcp__sketch__<name>` in Claude Code. Parameters are camelCase; all are
optional unless marked **required**. Numbers may be passed as strings.
Results are compact JSON (whole numbers as integers) and are capped at
`SKETCH_MCP_MAX_RESPONSE_BYTES` (default 262144).

Source of truth: `src/server.rs` in the checkout. If a parameter here
disagrees with the live tool schema, trust the schema and fix this file.

## Loading

### loadSketchByPath
Load a `.sketch` file, an unzipped Sketch folder, or a Sketch JSON file.
Must be called before any other tool. Returns `document`, `pages`,
`layers`, `pageList` (`id`, `name`, `layerCount`) and `designTokens`
counts (`swatches`, `textStyles`, `layerStyles`).

| Param | Type | Default | Notes |
|---|---|---|---|
| `path` | string | **required** | `~` expanded. Archives are read in memory; nothing is extracted to disk. |

### loadSketchByConfig
Load a document from JSON in the call: `{"document": {"name": "...", "pages": [<page layer>, ...]}}`.
For tests or generated documents; prefer `loadSketchByPath`.

| Param | Type | Default |
|---|---|---|
| `cfg` | object | **required** |

## Overview

### listPages
Pages with IDs and layer counts, in `document.json` order. No params.

### getNodesSummary
Counts and samples grouped by a property. The cheapest way to understand
a document or page.

| Param | Type | Default | Notes |
|---|---|---|---|
| `groupBy` | `type` \| `style` \| `position` \| `size` | `type` | `type` counts frames, graphics, variant sets and sections apart from groups. |
| `pageId` | string | all pages | A page or any node; summarises its descendants. |
| `maxSamples` | int | 5 | Sample nodes per group. |
| `includeStats` | bool | true | Largest group and distribution stats. |

## Structure

### getDocumentStructure
Hierarchy of every page.

| Param | Type | Default | Notes |
|---|---|---|---|
| `maxDepth` | int | 3 | Levels below each page. `0` is honoured. Cut-off nodes report `childCount`. |
| `maxNodesPerPage` | int | 200 | Breadth-first, so every top-level layer comes before deeper ones. Truncated pages report `truncated`, `nodesReturned`, `nodesWithinMaxDepth`. |
| `includeDetails` | bool | false | Position, size, visibility. |
| `fields` | string[] | all | Keep only these, e.g. `["id","name","type","children"]`. Include `children` to keep the tree. |
| `excludeFields` | string[] | none | Drop these, e.g. `["position","size"]`. |
| `summaryMode` | bool | false | Per-page counts by type plus top-level layers, no tree. |
| `groupSimilar` | bool | false | Collapse adjacent leaf siblings with the same type and name into one entry with `count`. |

### getPageStructure
Hierarchy below one page or node.

| Param | Type | Default | Notes |
|---|---|---|---|
| `pageId` | string | **required** | A page or any node. |
| `maxDepth` | int | 10 | Use 1–2 on big pages. |
| `includeDetails` | bool | true | Position, size, visibility. Set `false` to halve the output. |

## Finding nodes

### findNodesByName
Case-insensitive substring search over layer names; each result has its
layer path.

| Param | Type | Default | Notes |
|---|---|---|---|
| `name` | string | **required** | |
| `exact` | bool | false | Whole name, case-sensitive. |
| `limit` | int | 10 | |

### listNodes
All nodes in document order, filtered. Paginated; `total` is the true
number of matches.

| Param | Type | Default | Notes |
|---|---|---|---|
| `type` | string | any | A Sketch `_class` (`text`, `rectangle`, `symbolInstance`, `symbolMaster`, `bitmap`, `shapePath`, …) or a kind: `frame`, `graphic`, `variantSet`, `section`. |
| `nameContains` | string | none | Case-insensitive. |
| `limit` | int | 50 | |
| `offset` | int | 0 | |

### listNodesByPage
As `listNodes`, limited to the descendants of one page or container.

| Param | Type | Default |
|---|---|---|
| `pageId` | string | **required** |
| `type`, `nameContains`, `limit` (50), `offset` (0) | | as `listNodes` |

## Node details

### getNodeInfo
Full details of one node: frame, opacity, fills (incl. gradients and image
fills), borders (position, dashes, per-side `sides`), shadows, blur, text
content with runs, fonts, alignment, line height and letter spacing,
per-corner radii, symbol data, child IDs. For Sketch 2025+: `kind`,
`layout` (stack `direction`, `gap`, `justify`, `align`, `padding`),
`sizing`, `minSize`, `maxSize`, `layoutItem`, `clipsContent`,
`sharedStyle`, variant set and properties, `swatch` on colours, `tint` on
fills. Opacity or border thickness of 0 is reported as 0.

| Param | Type | Default |
|---|---|---|
| `nodeId` | string | **required** (the `do_objectID`) |

### getMultipleNodeInfo
`getNodeInfo` for up to 100 nodes. Unknown IDs are listed in `notFound`.

| Param | Type | Default |
|---|---|---|
| `nodeIds` | string[] | **required**, max 100 |

### getNodePosition
Position relative to the parent, size, and absolute position on the page.

| Param | Type | Default |
|---|---|---|
| `nodeId` | string | **required** |

## Symbols and components

### getSymbolMasters
Symbol masters, local and from libraries, with child layer IDs and, for
variants, the variant set and property values. Paginated.

| Param | Type | Default |
|---|---|---|
| `limit` | int | 100 |
| `offset` | int | 0 |

### getSymbolMasterBySymbolID
One master (local or library) with full node details.

| Param | Type | Default |
|---|---|---|
| `symbolID` | string | **required** (shared by master and instances; not the layer ID) |

### getSymbolInstances
Instances with their override values. Paginated.

| Param | Type | Default | Notes |
|---|---|---|---|
| `symbolID` | string | all | Only instances of this master. |
| `limit` | int | 100 | |
| `offset` | int | 0 | |

### getSymbolInstanceStyles
An instance's own style, its overrides and its master's style.

| Param | Type | Default |
|---|---|---|
| `instanceId` | string | **required** (the instance's layer ID) |

### getComponentSpec
A variant set as a spec: `properties` (each with its values), `shared`
CSS common to every variant keyed by layer path (`(root)`, `Label`, …),
and `variants[]` with `name`, `symbolID`, `properties`, `size` and only
the CSS that `differences` from shared. Give either param.

| Param | Type | Default | Notes |
|---|---|---|---|
| `name` | string | — | The variant set's name, e.g. `"Button"`. |
| `symbolID` | string | — | Any variant's symbolID. |
| `maxDepth` | int | 3 | Layer levels compared inside each variant. Start with 1 on large sets. |

## Tokens and CSS

### getDesignTokens
Colour variables (swatches) and shared text and layer styles of the
document and its libraries.

| Param | Type | Default | Notes |
|---|---|---|---|
| `type` | `swatches` \| `textStyles` \| `layerStyles` | all | |
| `nameContains` | string | none | Case-insensitive, e.g. `"Brand/"`. |
| `format` | `json` \| `css` | `json` | `css`: swatches as custom properties on `:root` (`Brand/Primary` → `--brand-primary`), text styles as `.text-*` classes, layer styles as `.style-*` classes, colours as `var(--…)`. |

### getNodeCss
CSS for a node and its descendants: stacks as flexbox, sizing as widths or
flex, fills, borders, radii, shadows, text styles, colour variables as
`var(--name)`. Instances are not expanded (use `getComponentSpec`). A
starting point, not pixel-exact.

| Param | Type | Default | Notes |
|---|---|---|---|
| `nodeId` | string | **required** | |
| `maxDepth` | int | 2 | `0` = the node only. |
| `maxNodes` | int | 200 | Maximum rules. |

## Rendering

### renderNodeAsBase64
Render a frame, artboard, group, symbol, layer or whole page. PNG returns
an MCP image block plus metadata (`width`, `height`, `pixelWidth`,
`pixelHeight`, `scale`, and `warnings` for approximations such as missing
fonts).

| Param | Type | Default | Notes |
|---|---|---|---|
| `nodeId` | string | **required** | A page renders all its visible content. |
| `format` | `png` \| `svg` | `png` | SVG returns markup as text; images become placeholders. |
| `maxSize` | int | 1568 | Longest PNG side in px; scale is reduced to fit. |
| `scale` | number | 1 | Pixel density, e.g. 2 for retina detail. Still limited by `maxSize`. |

Renders: frames, rotation, flips, opacity, bezier paths, per-corner and
smooth corners, combined shapes, solid/linear/radial/image fills,
inside/centre/outside and dashed borders, drop shadows, gaussian blur,
masks, bitmaps, styled and wrapped text (incl. CJK), symbol instances with
overrides and resizing, stack re-layout inside instances. Not yet: text on
paths, angular gradients (drawn linear), background blur, inner shadows.

## Recipes

**Map a new file**
1. `loadSketchByPath`
2. `getNodesSummary` → `listPages`
3. `getPageStructure {pageId, maxDepth: 1, includeDetails: false}` per page

**Export tokens**
1. `getDesignTokens {format: "css"}`
2. `getDesignTokens {type: "textStyles"}` (JSON) to check weights and font families the CSS lost
3. Render the foundations frames (spacing, radius, layout) for values that are not tokens

**Implement a component**
1. `findNodesByName {name: "<Component>"}` or `getSymbolMasters`
2. `getComponentSpec {name: "<Component>", maxDepth: 1}`, deeper if needed
3. `renderNodeAsBase64` on the section that shows the variants

**Implement a screen**
1. `listNodes {type: "frame", nameContains: "<screen>"}`
2. `renderNodeAsBase64 {nodeId}`
3. `getNodeCss {nodeId, maxDepth: 2}`; `getComponentSpec` for each instance type it uses
4. `getMultipleNodeInfo` for exact text and spacing where the CSS is unclear
