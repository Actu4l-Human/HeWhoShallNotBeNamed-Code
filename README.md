# HeWhoShallNotBeNamed-Code

Unbundled TypeScript and React (Ink) source-tree snapshot (1,902 `.ts`, `.tsx`, and `.js` files) of an agentic terminal coding assistant CLI (`Claude Code`).

> **Snapshot Notice:** This repository contains the extracted application source tree (`src/` contents placed at the repository root) for reference, architectural study, and code exploration. Build manifests (`package.json`, `tsconfig.json`, `bunfig.toml`), lockfiles, and test suites are **not** included in this repository.

## Architecture Overview

The codebase implements an interactive and headless terminal coding agent powered by the Anthropic Messages API, custom React/Ink terminal rendering, a typed tool execution harness, Model Context Protocol (MCP) client/server support, LSP integration, extensible slash commands/skills/plugins, and multi-agent swarm/coordinator modes.

### Core Lifecycle & Entrypoints

1. **Fast-Path CLI Bootstrap (`entrypoints/cli.tsx`)**:
   - Intercepts zero-overhead flags (`--version`, `--dump-system-prompt`), MCP server modes (`--claude-in-chrome-mcp`, `--chrome-native-host`, `--computer-use-mcp`), background session commands (`ps`, `logs`, `attach`, `kill`, `--bg`), remote bridge (`remote-control` / `bridge`), daemon supervisor (`daemon`), headless runners, and `--worktree --tmux` handoffs before dynamically importing `main.tsx`.
2. **Main CLI & Session Initialization (`main.tsx`, `setup.ts`, `entrypoints/init.ts`)**:
   - Starts parallel MDM policy reads and macOS Keychain prefetches before heavy module evaluation.
   - Parses CLI flags via `@commander-js/extra-typings`, loads layered user/project/policy settings, initializes MCP servers, plugins, skills, and git worktrees, and launches either headless query execution or the interactive Ink REPL (`replLauncher.tsx`).
3. **Query & Tool Execution Engine (`QueryEngine.ts`, `query.ts`, `Tool.ts`, `tools.ts`, `Task.ts`)**:
   - Manages conversation state, system prompt assembly (`context.ts`), token/cost accounting (`cost-tracker.ts`), auto-compaction, streaming tool calls, permission checks (`hooks/useCanUseTool.ts`, `utils/permissions/`), and background/subagent tasks.

## Repository Layout

| Path | Files | Purpose |
|---|---:|---|
| `entrypoints/` | 8 | CLI bootstrap (`cli.tsx`), runtime init (`init.ts`), MCP entrypoint (`mcp.ts`), and Agent SDK schemas/types (`sdk/`, `agentSdkTypes.ts`) |
| `main.tsx`, `setup.ts`, `replLauncher.tsx` | 3 | Primary CLI flag wiring, environment/worktree setup, and interactive REPL startup |
| `QueryEngine.ts`, `query.ts`, `query/` | 6 | Conversation turn loop, streaming API orchestration, stop hooks, and token budget management |
| `Tool.ts`, `tools.ts`, `tools/` | 186 | Typed tool interface, registry, and built-in tools (`BashTool`, `PowerShellTool`, `FileReadTool`, `FileEditTool`, `FileWriteTool`, `GlobTool`, `GrepTool`, `AgentTool`, `SkillTool`, `WebFetchTool`, `WebSearchTool`, `LSPTool`, `NotebookEditTool`, MCP tools, task/team/worktree/plan tools) |
| `commands.ts`, `commands/` | 208 | Slash command registry and implementations (`/compact`, `/review`, `/mcp`, `/agents`, `/doctor`, `/memory`, `/config`, `/permissions`, `/resume`, `/vim`, etc.) |
| `cli/` | 19 | Non-interactive subcommand handlers, background session registry (`bg.ts`), and transport/IO helpers |
| `ink.ts`, `ink/` | 97 | Custom Ink React terminal renderer, layout engine, ANSI/DEC terminal I/O, and focus/input management |
| `components/` | 389 | Interactive TUI components, permission dialogs, diff viewers, agent creation wizards, onboarding, and status bars |
| `screens/`, `dialogLaunchers.tsx`, `interactiveHelpers.tsx` | 5 | Full-screen TUI views (`REPL.tsx`, `Doctor.tsx`, resume/session choosers) |
| `hooks/` | 104 | React hooks for terminal input, tool permissions, MCP state, notifications, IDE sync, and swarm coordination |
| `services/` | 130 | Anthropic API client (`api/`), MCP client & registry (`mcp/`), LSP manager (`lsp/`), OAuth, GrowthBook/analytics, compaction, session memory, MagicDocs, plugins, and policy limits |
| `utils/` | 564 | Settings loader/validator, shell providers (`bash` / `powershell`), sandbox adapter, git/worktree helpers, `CLAUDE.md` loader (`claudemd.ts`), keychain/secure storage, telemetry, and swarm backends (`tmux`, `iTerm2`, in-process) |
| `bridge/`, `remote/`, `server/`, `upstreamproxy/` | 40 | Remote session bridge, direct-connect server, teleportation, and upstream proxy transport |
| `coordinator/`, `assistant/`, `tasks/`, `Task.ts`, `tasks.ts` | 16 | Multi-agent coordinator mode, assistant/Kairos mode, and background task framework |
| `skills/`, `plugins/` | 22 | Bundled skill definitions and built-in plugin loaders |
| `state/`, `context/`, `context.ts`, `bootstrap/` | 18 | Global `AppState` store, React contexts, system/user prompt context gatherers, and early bootstrap state |
| `memdir/`, `history.ts`, `migrations/` | 20 | Persistent memory directory prompts, command history, and settings migrations |
| `keybindings/`, `vim/`, `voice/`, `buddy/`, `outputStyles/` | 27 | Keybinding parser, Vim input mode, voice mode gate, companion UI, and output style presets |
| `constants/`, `schemas/`, `types/`, `native-ts/`, `moreright/` | 38 | Model/product constants, Zod schemas, protocol/message TypeScript types, and native TypeScript helpers |

## Build-Time Conventions Visible in Source

- **Compile-Time Feature Flags (`bun:bundle`)**: Conditional subsystems import `{ feature } from 'bun:bundle'` (e.g., `feature('COORDINATOR_MODE')`, `feature('BRIDGE_MODE')`, `feature('DAEMON')`, `feature('KAIROS')`, `feature('BG_SESSIONS')`, `feature('UDS_INBOX')`) for dead-code elimination during bundling, alongside `MACRO.VERSION` compile-time constants.
- **Module Resolution**: Files use ESM `.js` import specifiers (resolving to sibling `.ts`/`.tsx` modules) plus `src/*` absolute-style imports mapped to the repository root (`./`).

## Usage & Exploration

Because this repository is a standalone source-only snapshot without a `package.json` or bundler configuration, there are no runnable build, lint, or test scripts out of the box. Use standard code search tools (`rg` / `git grep`) or an IDE to navigate symbols across the tree:

```bash
# List all built-in tool directories
ls tools/

# Search for a slash command or tool implementation
git grep "export const BashTool"
```
