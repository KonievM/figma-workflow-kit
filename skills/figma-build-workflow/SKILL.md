---
name: figma-build-workflow
description: Use for any Figma create/edit/design task built through the community claude-talk-to-figma-mcp connector (join_channel + mcp__ClaudeTalkToFigma__* tools) — not the official Figma MCP plugin (use_figma, generate_figma_design, mcp__plugin_figma_figma__*), which is a different connection this kit does not target. Builds designs as a small system (variables, styles, components, auto-layout) instead of flat one-off rectangles/text, so fixes and consistency happen once, not per frame. Trigger phrases — "design this in Figma", "build a Figma frame", "iterate on the mockup", "add a screen to the Figma file", or any message that hands you a Figma channel ID.
---

# Figma build workflow (claude-talk-to-figma-mcp connector)

## Which connector this targets

This skill is for the **unofficial** `claude-talk-to-figma-mcp` connector
(`mcp__ClaudeTalkToFigma__*` tools, channel-based via `join_channel`) — not Figma's official MCP
plugin. If the user hands you a channel ID (a short code shown inside the Figma plugin panel)
rather than a `figma.com` file URL, that's the confirming signal you're on this connector. Don't
reach for `use_figma`, `figma:figma-use`, `figma:figma-generate-design`,
`figma:figma-generate-library`, or any `mcp__plugin_figma_figma__*` tool in this context — those
target the official plugin, which is a separate connection this connector does not provide.

**Companion skill**: `figma-visual-review` covers the read/compare-against-code direction —
exporting and looking at rendered frames before implementing or judging them. Use both together:
this skill for building/editing, that one for reading a frame back before writing code against it.

## Hard rules — non-negotiable

Everything below is elaborated in detail further down this file, but each of these three gets
skipped often enough in practice that they're restated here, up front, as blocking requirements —
not stylistic preferences you can weigh against convenience in the moment.

1. **A Figma tool always outranks a manual action, especially for anything touching visual
   layout.** If a tool exists that can set a color, position, size, spacing, or repeat an element,
   use it — every single time, even when hand-typing a number or coordinate feels faster in the
   moment. This is not a close call and it is not "usually" — manual layout math is a last resort
   for the narrow, documented exceptions in "Known connector gotchas" below, nothing else. If you
   do fall back to it, say so explicitly in your report; never ship it silently as if it were the
   default path. See "Why tool-driven beats manual math" below.
2. **Anything reused is one component, instanced — never copy-pasted.** The instant an element
   exists, or will exist, more than once — in the same frame *or* a different one — it must become
   a component (`create_component_from_node`) with every other occurrence a
   `create_component_instance` of that same component. Duplicating a node (`clone_node`) or
   redrawing a bespoke copy to get a second occurrence is the exact anti-pattern this rule
   forbids, including for "just one more" occurrence, or when the copies are on different frames.
   A fix made later must land once, on the source component, and reach every instance automatically
   — if it doesn't, the thing was copy-pasted, not reused, and needs to be fixed. See "Components
   for anything that repeats" below.
3. **No task is finished until it has been exported, critiqued, and fixed — not just built.**
   Before reporting any frame as done: export it (`export_node_as_image`), critique the actual
   rendered image yourself and — for anything beyond a trivial change — also via a sub-agent
   working from that same exported image, then implement fixes for whatever the critique surfaces,
   and re-export to confirm the fix landed. Be thorough about this: don't stop at the first pass if
   the re-export still shows a problem, and don't treat "I built it" as equivalent to "I looked at
   the result and it's right" — only the second is a finished task. See "Screenshot-review loop,
   then validate against three axes" below for the full gate.

## Setup (once per machine)

This connector needs a local relay the Figma desktop plugin connects to — the MCP server alone
does not start it. See this repo's README for the one-time install; day to day it's:

1. Start the socket relay (`bun run socket` / `npm run socket` inside the connector's install
   folder, or `docker run` if using the Docker variant) — verify with
   `curl -s http://localhost:3055/status`.
2. Open the plugin from Figma's recent-plugins list and copy the channel ID it shows.
3. `join_channel({ channel })` with that ID before any other Figma tool call.

## Why tool-driven beats manual math

Every category of work below has a proper-tool way and a manual-math way, and the proper-tool way
is **not a style preference — it's the default, every time**, without needing to be told. Manual
computation (typed x/y coordinates, hand-derived hex values, hand-cascaded position updates after
a resize) is a fallback for the rare case where no existing tool can express what's needed — and
when you do fall back to it, say so explicitly rather than shipping it as if it were the preferred
path.

| Need | Tool-driven (default) | Manual (fallback only) |
|---|---|---|
| A color that represents a design token | `apply_variable_to_node` bound to an existing (or newly created) variable | Typing a literal hex value |
| Children that stack/center/resize predictably | `set_auto_layout` at every level that needs it (see step 4) | Hand-placed `x`/`y` per child |
| Reflow after a resize (e.g. text now wraps to 2 lines) | Auto-layout absorbing the new height itself (`layoutSizing`/hug or fill on the resized axis) | Manually recomputing and cascading every downstream sibling's new position |
| An element that repeats across frames | `create_component_instance` of an existing component | Redrawing it from scratch each time |
| Positioning a new frame relative to existing ones on canvas | Read the neighbors' real bounding boxes first (`get_node_info`/`get_nodes_info`), then place/group with that data (`group_nodes`/`create_section`) | Guessing/rounding an offset and hoping it clears |
| A recurring type/paint treatment | `create_text_style`/`create_paint_style` + the matching `set_*_style_id` | Re-setting font/size/color by hand on every node |

Before reaching for a manual approach, check: is there already a variable, style, component, or
auto-layout setting that does this? `get_variables()` and `get_local_components()` (below) exist
precisely so that check is fast, not skippable. If a manual approach is genuinely unavoidable (see
"Known connector gotchas" for the documented exceptions), do it, but call out in your report that
you fell back to manual work and why — a visible, reviewable decision, not a silent default.

## Before you start

1. `join_channel({ channel })` with the channel the user gave you. A long burst of sequential (or
   same-message parallel) Figma calls right after a join tends to keep working without rejoining
   every single time — but state can still drop across a longer gap or after an error. If any call
   fails with "Must join a channel before sending commands," just re-join and retry; when in doubt
   (start of a new turn, after an idle stretch), pair a `join_channel` with your next action rather
   than assuming the old join still holds.
2. If you're designing against an existing codebase, read the real current implementation of
   whatever you're designing (the component, its style tokens, its actual copy/strings) **before**
   opening Figma. Frames should reflect real fields, real copy, real conditional logic — not
   invented placeholders. This includes *which states are even reachable* — e.g. a control that
   only renders once some prior condition is met — so the mock doesn't show a state combination
   the real UI never produces. An *existing* Figma frame is not itself a source of truth here — it
   can already be stale relative to the code; verify against the code even when a prior mock
   exists to copy from.
   For a brand/logo/icon with no importable SVG in this connector, a small colored-circle badge
   with a bold single letter or a plain Unicode glyph is an acceptable stand-in — closer to the
   real mark than a generic flat-color placeholder, and cheap to build as a tiny 2-node
   (`rectangle` + `text`) badge.
3. `get_variables()` to see what token collections already exist. Don't create a second, parallel
   set of color/spacing values if a matching one already exists.
4. `get_local_components()` to see what's already been built **anywhere in the file**, not just on
   the frame/page you're about to touch. Component reuse is cross-frame by design — a component
   built for one screen (e.g. a step-timeline built for one flow) is very often the right building
   block for a *different* screen that needs the same kind of element, even if nothing about the
   two frames' names suggests a connection. Before building a new component for something that
   looks like a list/timeline/card/header pattern, scan the existing component list for a name
   that already describes that shape and ask whether it should be reused (possibly via
   `create_component_from_node` promoting an existing one-off frame to a proper component first)
   rather than built again from scratch. Building the same kind of element twice — once per frame,
   as a bespoke one-off each time — is the exact anti-pattern this skill exists to prevent; it
   applies across frames just as much as within one frame. When in doubt, ask the user which
   existing component a new element should be built from before drawing anything new.

## Build sequence — follow this order for every new frame or screen

### 1. Variables first
Create/extend a variable collection mirroring the codebase's real design tokens (colors, spacing,
radii, font sizes) — check the actual theme values in the codebase, don't invent parallel ones.
Use `set_variable` to define them, `apply_variable_to_node` to bind fills/values on nodes. **Never
type a literal hex/RGB value that's meant to represent an existing token** — bind the variable
instead, so one edit retints everywhere it's used.

If you need a genuinely new token the codebase doesn't have yet, name the variable the way it will
eventually be named in code (`color/accent/warning`, `space/4`) so implementation is a lookup, not
a guess.

### 2. Styles for recurring type/paint combos
For a text or paint treatment that recurs but isn't a full component (an eyebrow label style, a
muted-caption color), use `create_text_style` / `create_paint_style` once and apply the style ID
(`set_text_style_id`, `set_effect_style_id`) rather than re-setting font/size/color by hand on
every node that uses it.

### 3. Components for anything that repeats
The moment an element appears (or will appear) more than once — a pill, a card, a tile, a button —
stop and build it as a component:
- `create_component_from_node` on the first instance you build.
- `create_component_instance` everywhere else it repeats — do not redraw it.
- For state variations of the *same* object (default/hover/disabled/loading), use
  `create_component_set` + `set_instance_variant` — one component set per object, not separate
  unrelated components per state, and never bundle visually-unrelated shapes into one set just
  because they happen to share a state axis.

This is the single highest-leverage step: a fix made once on the source component reaches every
placed instance, instead of needing a fresh manual pass across every frame that has a copy.

**Copy-paste is not reuse, even when it's fast.** `clone_node`, or manually re-drawing the same
group of nodes a second time, produces two independent objects that happen to look alike right
now — the moment either one changes, they drift, and nothing about the connector will warn you.
If you catch yourself about to `clone_node` something for a second occurrence, that's the signal
to stop and promote it to a component instead: `create_component_from_node` on the original, then
`create_component_instance` for the copy you were about to make. This applies just as much across
frames as within one — check `get_local_components()` (see "Before you start") before building
anything that might already exist elsewhere in the file, and reuse a matching existing component
rather than cloning or rebuilding it, even if the reuse means adjusting the existing component
first (adding a variant, exposing a property) so it fits the new spot.

### 4. Auto-layout instead of manual x/y
Apply `set_auto_layout` to any group whose children should stack, center, or resize predictably —
an icon+label pair, a card's padding, a column's vertical rhythm. This removes an entire class of
bug where a manually-computed position (e.g. `pillY + pillHeight/2 - elementHeight/2`) is correct
in the frame it was built in but wrong the moment the same pattern is copied into a frame with
different dimensions. Reserve absolute positioning for genuinely fixed page-level layout (column
widths at a breakpoint), not for anything with internal alignment.

This applies at **every** level, not just a frame's immediate children — nest auto-layout frames
inside auto-layout frames (a card row inside a card inside the outer column) rather than switching
to manual coordinates once you're a few levels deep. Two levels this gets skipped at in practice:

- **Reflow after a resize.** If narrowing a frame causes a text node to wrap to an extra line, the
  right fix is auto-layout on that node's row/column absorbing the new height on its own
  (`layoutSizing`/hug on the resized axis, `resize_node` on any fixed-size sibling that needs to
  stay put — see the sizing-mode gotcha below), so every sibling below it shifts automatically.
  Manually computing the new height and cascading updated positions to every element below the
  wrap point is the fallback of last resort, not the first move — if you find yourself doing that,
  stop and check whether the row should be auto-layout instead.
- **Frame-to-frame placement on canvas.** The same principle applies to positioning a new frame
  relative to existing neighbors, not just to a frame's own children: read the neighbors' actual
  bounding boxes (`get_node_info`/`get_nodes_info`) before choosing coordinates, and prefer
  grouping (`group_nodes`, or `create_section` if the file already uses sections) over a
  hand-picked offset. A guessed/rounded gap is exactly how two frames end up overlapping.

**Gotcha — `set_auto_layout` silently switches sizing to hug.** Figma's plugin API resets both
`primaryAxisSizingMode` and `counterAxisSizingMode` to `AUTO` (hug-content) the moment `layoutMode`
is applied to a frame, even if you passed an explicit `width`/`height` to `create_frame` right
before. This connector's `set_auto_layout` doesn't expose those sizing-mode fields to override it
directly. Symptom: a row you sized to match its siblings (e.g. a 560px-wide field) instead shrinks
to hug its content the moment auto-layout is turned on, breaking alignment with everything else in
the column. **Fix:** immediately follow every `set_auto_layout` call that needs a fixed size with
`resize_node(nodeId, width, height)` — calling `resize()` on an auto-layout frame forces that axis
back to fixed sizing. Do this for every frame in the tree that must stay a specific size (rows,
tiles, the outer column), not just the outermost one — the hug behavior applies per-frame, so a
fixed-width parent full of hug-width children still looks broken. Rule of thumb: create → apply
auto-layout → resize to the intended fixed dimensions, in that order, every time.

### 5. Group and name semantically
`group_nodes` for anything that reads as one visual unit. `rename_node` (and `rename_page` for new
pages) so every layer has an intent-driven name — `LocaleSwitcher/Pill`, `WalletTile/Default`,
`GuideCard/Primary` — never left as `Rectangle 14` / `Frame 213`. For component sets, use a
`Component/Element/State` pattern (`Button/Primary/Hover`) so the set stays navigable as it grows.
This also makes future `get_node_info`/`get_nodes_info` reads (yours or a future session's)
legible without re-deriving structure from raw coordinates.

### 6. Screenshot-review loop, then validate against three axes
After every meaningful batch of changes, `export_node_as_image({ nodeId, format: "PNG" })` and
actually look at the result before continuing — variables/components/auto-layout get the
*structure* right, but rendered-pixel review is still what catches composition-level issues
(grouping, hierarchy, spacing rhythm) that structural JSON hides. Get explicit user sign-off via
screenshots before treating a frame as final — expect several review rounds on a genuinely new
frame, not one-shot approval.

**This step is a blocking gate, not an optional nicety — a frame is not "done" until it has
passed through it.** Concretely, before you report any frame as finished:
1. Export it.
2. Critique the actual rendered image — not the structural JSON, not your memory of what you
   built — against the three axes below, plus general composition (grouping, spacing rhythm,
   alignment, whether it matches the source-of-truth code/copy from step 2 of "Before you start").
3. For anything beyond a trivial, single-property tweak, get a second, independent look: spawn a
   sub-agent, hand it the exported image (or have it export the same node itself) and the same
   critique criteria, and treat its findings as real input, not a formality to route around.
4. Implement fixes for everything the critique — yours or the sub-agent's — surfaces.
5. Re-export and re-check. If the fix didn't land, or fixing one thing revealed another, repeat
   from step 2. Don't stop at the first pass; be thorough rather than declaring victory on the
   first re-export that looks "close enough."

Only once a round of critique comes back clean does the frame get reported as finished.

**Before calling a themed/multi-variant frame done, explicitly check all three of these — don't
stop at "does it look plausible."** A frame that passes a first screenshot glance can still have
independent, easy-to-miss failures on closer inspection:

1. **Contrast, computed, not eyeballed.** For every text node, walk up to its nearest ancestor
   with a real opaque fill (skip `opacity:0` containers) and compute the actual WCAG ratio:
   `L = 0.2126*R + 0.7152*G + 0.0722*B` per channel linearized as
   `c <= 0.03928 ? c/12.92 : ((c+0.055)/1.055)^2.4`, then `ratio = (L1+0.05)/(L2+0.05)`. Target
   4.5:1 for normal text, 3:1 only for genuinely large text (≥18px regular or ≥14px/18.66px bold —
   check `style.fontSize`/`fontWeight`, don't assume bold-at-any-size qualifies). Do the same
   check for non-text surfaces that need to read as a distinct box (rows/tiles/chips) against
   their own parent — a fill with no stroke and a weak ratio to its parent will visually
   disappear, especially near white.
   **A hardcoded semantic-status color (e.g. a fixed warning amber) left unbound to any theme
   variable is not exempt from this check** — it still needs its own light/dark "-on-surface"
   variant if it's ever rendered against a variable surface, exactly like an accent color would.
2. **Brand-identity fidelity**, when the frame is meant to evoke a specific brand: does the accent
   read as that brand's actual hue wherever it's a *background fill*, and — separately — does it
   still read as that brand's color family wherever it's *text*? These are not the same check: a
   saturated brand color (e.g. a pure yellow) frequently cannot simultaneously (a) look like the
   brand's real color and (b) hit 4.5:1 as text on a light surface — darkening it enough for
   contrast measurably shifts its perceived hue (yellow reads as brown/olive once darkened enough
   for AA). This is a real, physically-unavoidable tradeoff, not a mistake to keep iterating away —
   document it as a known tradeoff once you've picked the best available point on that curve,
   rather than silently shipping a color that quietly stopped looking like the brand.
3. **Light/dark surface-separation, recalibrated per mode, not hue-copied from the other mode.**
   A naive "invert the dark theme's values" pass reliably under-separates surfaces in a light
   theme: a page/card/card-alt triplet that reads with clear tiers near black (small absolute
   deltas near 0 are perceptually and mathematically more separated, since `(L+0.05)` denominators
   are tiny there) collapses to near-invisible separation when the same small deltas are placed
   near white (large `(L+0.05)` denominators swallow the same absolute gap). Concretely: check
   every "surface pair" — page vs. card, page vs. card-alt, card vs. card-alt — with the same
   contrast formula, not just text. If a light-mode surface pair reads below ~3:1, either widen
   the gap explicitly (don't just proportionally scale the dark theme's deltas) or add a real
   `strokes` entry as a border — and apply that same boundary treatment consistently across every
   surface of that role. The muted/secondary text tiers need the identical recalibration: a value
   that was "the least emphasized readable color" against a near-black page is very unlikely to
   still be readable at all against a near-white one at the same relative lightness — recompute
   its actual ratio, don't carry the dark theme's relative position over by feel.

### 7. Known connector gotchas
Check for these proactively rather than rediscovering them by trial and error:
- **Z-order**: a later-created rectangle can silently cover earlier siblings — if something
  "disappears," check layer order (`reorder_node`) before assuming it wasn't created.
- **Stroke-only "ghost" shapes**: can render with a default opaque fill unless explicitly cleared
  — don't assume no-fill-specified means transparent; set it explicitly.
- **Emoji + adjacent character in one text run**: e.g. a flag emoji next to a caret in the same
  text node can render the two glyphs at inconsistent relative size/baseline. Use two separate
  text nodes.
- **`set_auto_layout` resets sizing to hug** — see the callout in step 4. Always `resize_node`
  right after applying auto-layout to any frame that needs to stay a fixed size.
- **Bulk-deleting a legacy flat region**: don't call `delete_node` once per node. `group_nodes`
  all the doomed nodes into one throwaway group, then a single `delete_node` on the group removes
  everything at once — this turns a 30-call cleanup into 2 calls. Do this whenever you're
  replacing an old raw-rectangle section with a rebuilt auto-layout version.
- **This connector holds one live channel connection, not a pool.** It can silently drop
  mid-session (not just "after an error" — a long gap with no calls is enough) with every
  subsequent call failing `Must join a channel before sending commands`, and — worse —
  `join_channel` itself can then fail with `Failed to verify connection... the Figma plugin may
  not be connected` until the user re-opens/reconnects the plugin panel on the Figma side (a
  rejoin from this side alone won't fix that variant; say so plainly and wait for a fresh channel
  ID or confirmation rather than retrying blindly more than once or two). Concretely: **do not fan
  out parallel sub-agents that each independently `join_channel` the same channel ID** — they will
  race and fail. If a task genuinely needs multiple perspectives on the same file, either have one
  agent do all the Figma reads and hand structured data to the others, or run the Figma-touching
  steps sequentially, one join per step.
- **`set_variable` cannot create a new Mode on an existing collection** — its `modeId` param only
  accepts a mode that already exists (`get_variables()` lists current modes per collection);
  passing a new id errors `Invalid mode id`, and there is no `create_mode`-equivalent tool exposed
  by this connector. If a task calls for "the same variables, a second set of values, switchable
  per frame" (e.g. a second brand theme) and the collection only has one Mode, the practical
  workaround is a **second, parallel collection** with the same variable names, with each frame's
  nodes explicitly rebound to the corresponding variable in whichever collection applies — same
  end result (100% variable-driven, zero literal values), but it is not literally Figma's native
  per-frame Mode-switching (`switch_variable_mode`), and should be described accurately as such
  rather than implied to be the native feature.
- **Restructuring an existing flat frame in place, instead of rebuilding from a blank canvas**:
  `insert_child(parentId, childId[, index])` reparents an existing node — reuse it to pull a node
  that already has the right content (e.g. a footer link, a button) into a new auto-layout frame
  instead of deleting and recreating it, and pass `index` to reorder existing children of a frame
  without touching their content. A bare `RECTANGLE` (not a `FRAME`) can't take auto-layout or
  children directly — run `convert_to_frame(nodeId)` on it first (it preserves position/size/
  fills), then `set_auto_layout` and `insert_child` as normal.

## Quick reference: relevant tools

- `join_channel({ channel })` — required before every other call, every turn
- `get_variables()` / `set_variable(...)` / `apply_variable_to_node(...)` / `switch_variable_mode(...)`
- `create_paint_style(...)` / `create_text_style(...)` / `create_effect_style(...)` /
  `set_text_style_id(...)` / `set_effect_style_id(...)`
- `create_component_from_node(...)` / `create_component_instance(...)` /
  `create_component_set(...)` / `set_instance_variant(...)` / `detach_instance(...)`
- `set_auto_layout(...)` / `group_nodes(...)` / `ungroup_nodes(...)`
- `rename_node(...)` / `rename_page(...)` / `reorder_node(...)`
- `export_node_as_image({ nodeId, format: "PNG", scale })` — the review-loop tool; see
  `figma-visual-review` for the full read-back workflow
- `get_node_info(...)` / `get_nodes_info(...)` — structural JSON, used to verify exact values
  after the image has confirmed structure
