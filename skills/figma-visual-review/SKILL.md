---
name: figma-visual-review
description: Use whenever implementing, reviewing, or fixing UI to match a Figma design via the community claude-talk-to-figma-mcp connector. Exports and visually inspects real rendered images of Figma frames — not just structural node/coordinate data — before writing or judging any code, and closes the loop with a live screenshot comparison of the running app. Trigger phrases — "match Figma", "implement this design", "review against Figma", "fix to match the mockup", "does this look right vs Figma".
---

# Figma visual review

## Why this exists

Reading a Figma frame via `get_node_info` (structural JSON: node names, `absoluteBoundingBox`
coordinates, fill hex values) tells you *what exists and where*, but not *how it reads as a
composition*. Coordinate proximity does not reliably imply visual grouping, and JSON-only reading
reliably produces a specific class of wrong conclusion:

- **Assuming a shared container exists** because several elements sit at similar `x`/`y` —
  when in fact they're independent inline content that only *looks* grouped by coordinate,
  with no shared background/frame node behind them at all (checkable by the literal absence
  of a background rectangle/frame in the node tree, which is easy to miss scanning JSON but
  obvious on sight).
- **Assuming a decorative treatment (pill, icon, badge) exists** because a similarly-styled
  element elsewhere on the same screen has one — when the actual node is just plain text, no
  background, no icon.
- **Assuming a background/card treatment spans a wider region than it does** — e.g. one column
  of a multi-column layout has an explicit background fill and the others sit directly on the
  page background, a distinction that can be visually near-invisible in a flat color comparison
  (two very similar near-black or near-white hex values) but is structurally real and worth
  getting right.

None of these are visible in a coordinate list. All of them are obvious in a rendered PNG.

**Rule: for any frame you are implementing against, export and look at an actual image before
writing layout code — coordinate JSON is a cross-check for exact values, not a substitute for
seeing the thing.**

## Workflow

1. **Join the Figma channel** the user gave you:
   `mcp__ClaudeTalkToFigma__join_channel({ channel })`. Re-join immediately before every
   subsequent Figma tool call in this session — channel state does not reliably persist across
   calls, and batching/parallel Figma calls fail with "Must join a channel before sending
   commands". One join + one action per turn, every time.

2. **Get the frame list**: `mcp__ClaudeTalkToFigma__get_document_info()` to enumerate top-level
   frames (id, name) on the current page.

3. **For every frame you're about to implement or review, export a real image first**:
   ```
   join_channel({ channel })
   export_node_as_image({ nodeId, format: "PNG", scale: 1 })
   ```
   Look at the returned image directly. Note, in order:
   - **Grouping**: what visually reads as one unit vs. separate elements (a header row vs. a
     column's own inline content; a merged panel vs. two independent cards)
   - **What has its own background/card treatment** vs. what sits on the plain page background
   - **Typography weight and hierarchy** — is something a heavy pill/badge, or plain text with
     just color for emphasis?
   - **Spacing rhythm** — tight clusters (elements meant to read as one group) vs. deliberate
     gaps (separate sections)
   - **Dividers** — where do they actually appear, and where are they conspicuously absent
     (e.g. between two columns that are visually merged)

4. **Then pull `get_node_info`** (`depth: 3` or `4`) for the same node to get exact hex colors,
   font sizes/weights, corner radii, and pixel spacing — use this to nail precise values once
   the image has told you the right structure to build.

5. **If a frame covers a state/breakpoint you don't have a corresponding Figma frame for**, don't
   guess blind: either (a) generate a new frame so there's a real design to build against, or (b)
   if generating a new frame is out of scope for the task, extend the *nearest sibling frame's
   already-implemented pattern* (same tokens, same component language) and say so explicitly in
   your summary — never silently invent a new visual language for an uncovered case.

6. **Close the loop with a live comparison.** After implementing, load the actual running page at
   the same viewport width as the Figma frame you exported (resize the browser window to match,
   e.g. 1440 for a desktop frame, 768–1000 for tablet, ~390 for mobile) and take a screenshot. Put
   the Figma export and the live screenshot side by side (mentally or literally) and check the
   same things from step 3 — grouping, backgrounds, typography weight, spacing, dividers — not
   just "does the general vibe match."

   **This comparison is a blocking gate, not a courtesy pass.** A mismatch found here isn't a note
   for later — implement the fix, re-screenshot the live page, and re-compare before calling the
   work done. For anything beyond a trivial visual diff, don't rely solely on your own read: spawn
   a sub-agent with both images and the same checklist and treat what it finds as real input. Be
   thorough — repeat the fix/re-screenshot/re-compare cycle until a pass comes back clean, not just
   once. (`figma-build-workflow`'s "Hard rules" section states this same gate from the build side —
   the two are one requirement, not two separate ones.)

7. **When delegating this work to sub-agents** (e.g. a multi-page fix pass split across parallel
   agents), don't just paste `get_node_info` JSON into the agent's prompt and call it a spec.
   Either export the image yourself first and describe the structural findings in prose within the
   prompt (as this file's "Why this exists" section demonstrates), or explicitly instruct the agent
   to export and view the image itself before writing code. A prompt built purely from coordinate
   JSON will reproduce the same class of structural mistakes described above.

## Quick reference: relevant tools

- `mcp__ClaudeTalkToFigma__join_channel({ channel })` — required before every other call below
- `mcp__ClaudeTalkToFigma__get_document_info()` — list frames on the current page
- `mcp__ClaudeTalkToFigma__export_node_as_image({ nodeId, format: "PNG", scale })` — **the
  primary tool this skill is about**; renders the actual frame as an image
- `mcp__ClaudeTalkToFigma__get_node_info({ nodeId, depth })` — structural JSON for exact
  values, used *after* the image has established the right structure
- `mcp__ClaudeTalkToFigma__get_image_from_node({ nodeId })` — only extracts an image *fill*
  from a node (e.g. a placed photo); does **not** render/export the node itself — don't confuse
  this with `export_node_as_image`
- Your browser-automation tool of choice (resize window / navigate / screenshot) for the live-app
  comparison side of the loop
