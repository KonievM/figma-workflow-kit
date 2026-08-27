# figma-workflow-kit

A Claude Code plugin with two skills for disciplined Figma work through the community
[`claude-talk-to-figma-mcp`](https://github.com/arinspunk/claude-talk-to-figma-mcp) connector
(itself based on [`cursor-talk-to-figma-mcp`](https://github.com/sonnylazuardi/cursor-talk-to-figma-mcp)):

- **`figma-build-workflow`** — build/edit frames as a real system (variables, styles, components,
  auto-layout) instead of one-off rectangles with hand-typed coordinates and hex values.
- **`figma-visual-review`** — before implementing or judging a design against code, export and
  actually look at a rendered image of the frame; structural JSON alone hides composition-level
  facts (grouping, backgrounds, hierarchy) that are obvious on sight.

Both skills assume the community connector, not Figma's official Dev Mode MCP plugin — the two
are different connections with different tool names, and this kit only targets the former. That's
also the appeal: the community connector works with any Figma account, no Dev Mode seat required.

## Why package this

`claude-talk-to-figma-mcp` gives an agent a big, low-level surface (rectangles, auto-layout,
variables, components, exports, ~90 tools total) with no opinion on *how* to use it well. Used
naively, that surface produces exactly the failure modes these two skills exist to prevent:
frames built as flat one-off shapes with hand-computed positions (which break the moment anything
is copied or resized), and code-vs-design reviews done from raw coordinate JSON that miss how a
frame actually reads as a composition. The skills encode the tool-driven defaults and the
gotchas learned from using this connector in practice, so a fresh session doesn't have to
rediscover them by trial and error.

## Install

In any Claude Code project:

```
/plugin marketplace add <this-repo-url-or-local-path>
/plugin install figma-workflow-kit
```

Installing the plugin also registers the `ClaudeTalkToFigma` MCP server (bundled in this repo's
`.mcp.json`) — you don't need to configure that separately.

## One-time setup (per machine)

The MCP server only handles the Claude↔MCP side of the connection. It does **not** start the
relay that the Figma desktop plugin talks to — that's a separate process.

1. **Install Node.js** and **Figma Desktop** if you don't have them.
2. **Start the relay once** to install everything:
   ```bash
   npx claude-talk-to-figma-mcp
   ```
   This clones the connector, installs its dependencies, and starts the relay server. Verify with:
   ```bash
   curl -s http://localhost:3055/status
   ```
   On later days you can just re-run `bun run socket` (or `npm run socket`) inside the folder it
   created, instead of the full `npx` command again. A Docker variant is also available if you'd
   rather not install Bun/Node locally — see the connector's own
   [installation guide](https://github.com/arinspunk/claude-talk-to-figma-mcp/blob/main/INSTALLATION.md#alternative-using-docker).
3. **Import the Figma plugin**: in Figma Desktop, *Menu → Plugins → Development → Import plugin
   from manifest…*, then select `src/claude_mcp_plugin/manifest.json` inside the folder from step 2.
4. **Connect**: open the plugin from Figma's recent-plugins list, copy the channel ID it shows,
   and tell Claude to join that channel. Both skills start every Figma tool sequence with
   `join_channel({ channel })`.

## Notes on the connector itself

- **One live channel at a time, not a pool.** The connection can silently drop after an idle gap.
  Don't fan out parallel sub-agents that each try to `join_channel` the same channel ID — they
  race and fail. Run Figma-touching steps sequentially, one join per step.
- **Full command reference**: see the connector's own
  [`COMMANDS.md`](https://github.com/arinspunk/claude-talk-to-figma-mcp/blob/main/COMMANDS.md).
- **Troubleshooting the relay/plugin itself** (not covered by these skills): see the connector's
  [`TROUBLESHOOTING.md`](https://github.com/arinspunk/claude-talk-to-figma-mcp/blob/main/TROUBLESHOOTING.md).

## Credits

Built on top of [`claude-talk-to-figma-mcp`](https://github.com/arinspunk/claude-talk-to-figma-mcp)
by Xúlio Zé (arinspunk), itself adapted from
[`cursor-talk-to-figma-mcp`](https://github.com/sonnylazuardi/cursor-talk-to-figma-mcp) by Sonny
Lazuardi. This repo only adds the two Claude Code skills and the plugin/marketplace packaging
around that connector — all Figma automation happens through their MCP server.
