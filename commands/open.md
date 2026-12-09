---
description: Open GameToaster daily puzzles or a named GameToaster game.
argument-hint: "[Cat Paws | Route | Sudoku | Nonogram | Bridges | Color Sort]"
---

Open the GameToaster interactive panel using the connected GameToaster MCP tool `open_gametoaster`. Use its discovered namespace; do not guess another provider's tool name.

If the user names one game, map it to `cat-paws`, `route`, `sudoku`, `nonogram`, `bridges`, or `sorting` and pass the `game` argument. With no named game, call the tool with no arguments to open the catalog.

For a rules question, use `get_puzzle_rules` with the named game instead. Requests unrelated to the games do not require GameToaster tools.

The games refresh at 00:00 UTC. Moves and undo happen in the panel. GameToaster does not read files, other conversations, working-task content or agent status; it does not buy subscriptions. Do not inspect the filesystem, run shell commands or invoke a development workflow just to open the games.

After a successful call, briefly say the game is open. If the connector is unavailable, report that it needs to be connected. A successful tool call without a visible panel is not proof of an interactive view; explain the surface limitation instead of claiming the game opened. Graphical MCP Apps support in terminal/IDE Code is not assumed.
