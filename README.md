# GameToaster for Claude

Take a puzzle break while Claude works. GameToaster offers six daily logic games with hints and undo. Play Cat Paws, Route, Sudoku, Nonogram, Bridges and Color Sort. New puzzles arrive at 00:00 UTC. If your Claude app offers the side panel, leave it open next to the conversation while a task runs.

## Use GameToaster

- Open GameToaster’s daily puzzles.
- Open today’s Sudoku in GameToaster.
- Open today’s Nonogram in GameToaster.
- What are the rules of Cat Paws in GameToaster?

In Claude Code, use `/gametoaster:open` or `/gametoaster:open Sudoku`. Interactive views depend on your Claude surface. The terminal can call the tools and return text.

## How it works

The package declares one HTTPS connection to `https://gametoaster-claude.vercel.app/mcp/claude` and provides an optional command for opening the catalog or a named game. Claude sends the chosen tool name and optional game ID. Board state, undo and preferences stay in tab storage when available or in the open view’s memory. The connector has no GameToaster sign-in, payment, or player analytics. GameToaster does not access your files, chat history, memory, or the technical task Claude is performing.

Read the [setup and troubleshooting guide](https://gametoaster-claude.vercel.app/), [privacy policy](https://gametoaster-claude.vercel.app/privacy), and [terms](https://gametoaster-claude.vercel.app/terms). For help or to report a security concern, see [Support](https://gametoaster-claude.vercel.app/support) or email gametoasterinfo@gmail.com. GameToaster is independently published by Olena Agoshkova.
