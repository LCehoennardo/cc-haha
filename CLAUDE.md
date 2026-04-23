# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Project Overview

**claude-code-local** ("haha") — Locally runnable Claude Code. Full TUI (Ink-based terminal), desktop GUI (Tauri 2), and remote control via IM adapters (Telegram, Feishu). Supports any Anthropic-compatible API (MiniMax, OpenRouter, etc.).

## Repository Structure

Monorepo with three separate `package.json` files:

| Path | Purpose |
|---|---|
| Root | Main Bun CLI with Ink TUI |
| `desktop/` | Tauri 2 + React desktop app |
| `adapters/` | IM adapters (Telegram + Feishu) |

Key source directories (`src/`):

| Directory | Purpose |
|---|---|
| `entrypoints/` | CLI startup (`cli.tsx` is main entry) |
| `screens/` + `components/` | Ink TUI React components |
| `commands/` | Slash command implementations |
| `services/` | API/MCP/OAuth/telemetry |
| `tools/` | 57 agent tools (BashTool, FileReadTool, WebFetchTool, etc.) |
| `server/` | WebSocket/HTTP server for desktop integration |
| `state/` | Application state management |
| `skills/` | Skills plugin system |
| `utils/` | 345 utility files |

## Tech Stack

- **Runtime:** Bun
- **Language:** TypeScript (ESM, `jsx: react-jsx`, path alias `src/*`)
- **TUI:** React 19 + Ink 6
- **Desktop:** Tauri 2 + React 18 + Tailwind CSS 4 + Zustand + Vite 6
- **Desktop Testing:** Vitest + Testing Library (jsdom)
- **CLI Parsing:** Commander.js
- **API:** Anthropic SDK, AWS Bedrock
- **IM Adapters:** grammy (Telegram), @larksuiteoapi (Feishu)
- **Docs:** VitePress + Mermaid

## Key Commands

### Root (CLI)

```bash
bun install                      # Install dependencies
bun run start                    # Run CLI with Ink TUI
./bin/claude-haha                # Same as above
./bin/claude-haha -p "prompt"    # Headless mode
SERVER_PORT=3456 bun run src/server/index.ts  # Start WebSocket/HTTP server
bun run docs:dev                 # Preview VitePress docs
bun run docs:build               # Build docs
```

### Desktop

```bash
cd desktop && bun run dev        # Vite dev mode
cd desktop && bun run build      # Type-check + production build
cd desktop && bun run test       # Run Vitest tests
cd desktop && bun run lint       # TypeScript type-check (no emit)
```

### Adapters

```bash
cd adapters && bun test          # Run adapter tests
```

### Release

```bash
bun run scripts/release.ts <version>  # Cut desktop release
```

## Coding Style

- TypeScript with ESM modules
- **No semicolons**
- **2-space indent**
- Path imports use `src/*` alias
- Conventional Commits: `feat:`, `fix:`, `docs:`, `release:`, etc.
- No ESLint — type checking via `tsc --noEmit` only

## Architecture

1. **CLI Layer:** `bin/claude-haha` → `src/entrypoints/cli.tsx` via Bun, renders Ink-based TUI.
2. **Server Layer:** `src/server/` provides WebSocket/HTTP API for desktop app session management.
3. **Desktop Layer:** `desktop/` Tauri 2 app, React frontend, communicates via WebSocket. Zustand for state, Tailwind CSS 4 for styling.
4. **IM Adapter Layer:** `adapters/` provides Telegram (grammy) and Feishu adapters for remote agent control.
5. **Tool System:** 57+ agent tools in `src/tools/` (Bash, file operations, web search, MCP, tasks, etc.).
6. **Services:** `src/services/` handles API, MCP servers, OAuth, session transcripts, memory, rate limiting, telemetry.

## Additional Guidelines

- Full contributor guidelines in `AGENTS.md` — read before making changes
- `.env.example` has template for API key configuration
- `tsconfig.json` targets ESNext with `bundler` moduleResolution
- `bunfig.toml` preloads `preload.ts`
