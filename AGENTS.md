# AGENTS.md

Canonical guide for AI coding agents exploring or editing **HeWhoShallNotBeNamed-Code**.

## Project Purpose & Snapshot Nature

This repository is a standalone TypeScript/React (Ink) source-tree snapshot (1,902 `.ts`, `.tsx`, and `.js` files) of an agentic terminal coding CLI (`Claude Code`), placed directly at the repository root (corresponding to `src/` in its original build environment).

**Important Constraint:**
- There is **no** `package.json`, `tsconfig.json`, `bunfig.toml`, lockfile, CI workflow, or test suite in this repository.
- Do **not** assume `npm test`, `npm run build`, `bun test`, or `tsc` work out of the box unless a manifest and toolchain are explicitly added first.

## Module & Path Conventions

- **Root Alias (`src/*`)**: Imports beginning with `src/...` (e.g., `import { getCwd } from 'src/utils/cwd.js'`) map directly to the repository root (`./utils/cwd.ts`). Relative imports also use `.js` extensions for `.ts` and `.tsx` source files (NodeNext / bundler ESM convention).
- **Compile-Time Feature Gates (`bun:bundle`)**:
  - `import { feature } from 'bun:bundle'` gates optional/experimental subsystems (`COORDINATOR_MODE`, `KAIROS`, `BRIDGE_MODE`, `DAEMON`, `BG_SESSIONS`, `UDS_INBOX`, `VOICE_MODE`, `WORKFLOW_SCRIPTS`, etc.) and relies on inline `feature('FLAG') ? require(...) : null` calls for dead-code elimination and circular-dependency avoidance.
  - `MACRO.VERSION` and similar `MACRO.*` identifiers are build-time injected globals.
- **Import Ordering & Side-Effect Guards**:
  - In `entrypoints/cli.tsx` and `main.tsx`, top-of-file startup profiler checkpoints (`profileCheckpoint`), MDM raw reads (`startMdmRawRead`), and Keychain prefetches (`startKeychainPrefetch`) intentionally execute before heavy module imports. Do not reorder imports in files marked with `biome-ignore-all assist/source/organizeImports` or `custom-rules/no-top-level-side-effects`.

## High-Signal Directory Map

- **Bootstrap & CLI**:
  - `entrypoints/cli.tsx` — Fast-path CLI router (zero-import `--version`, MCP modes, daemon, bridge, background sessions, tmux worktrees) delegating to `main.tsx`.
  - `main.tsx` — Commander CLI definition, settings/auth/MCP/plugin initialization, and session dispatch.
  - `setup.ts` — Node >=18 check, UDS messaging startup, terminal backup recovery, hook config snapshot, and `--worktree` setup.
  - `replLauncher.tsx` & `screens/REPL.tsx` — Interactive Ink TUI session launcher and main REPL screen.
- **Core Agent Loop**:
  - `QueryEngine.ts` & `query.ts` (plus `query/`) — Streaming Anthropic Messages API turn loop, compaction, stop hooks, and SDK message mapping.
  - `context.ts` & `constants/prompts.ts` — System and user context assembly (git state, `CLAUDE.md` memory files via `utils/claudemd.ts`).
  - `Tool.ts` & `tools.ts` — Base `Tool` contract and active tool list builder; individual tools live under `tools/<ToolName>/`.
  - `Task.ts`, `tasks.ts`, `tasks/` — Background shell, subagent, and remote task lifecycle management.
  - `commands.ts` & `commands/<name>/` — Slash command definitions and handlers.
- **Subsystems & Services**:
  - `services/api/` — Anthropic SDK client, bootstrap, OAuth, retry/error classification, and usage logging.
  - `services/mcp/` — MCP stdio/SSE/HTTP client, server discovery, OAuth/XAA auth, and resource/tool bridging.
  - `services/lsp/` — Language Server Protocol manager used by `tools/LSPTool/`.
  - `ink/` & `components/` — Custom Ink React renderer (`ink/`) and 389 TUI components (`components/`).
  - `utils/permissions/` — Permission modes (`default`, `acceptEdits`, `plan`, `auto`, `bypassPermissions`), rule matching, and filesystem/shell safety validators.
  - `utils/shell/` & `utils/sandbox/` — Bash and PowerShell execution providers, command prefix/read-only analysis, and OS sandbox integration.
  - `utils/swarm/` & `coordinator/` — Multi-agent swarm backends (`TmuxBackend`, `ITermBackend`, `InProcessBackend`), teammate mailboxes, and coordinator mode.
  - `bridge/` & `remote/` — Remote session control and teleportation.

## Navigation Commands

Use `git grep` or `rg` for fast inspection across the 1,902 files:

```bash
git ls-files
git grep "<symbol>"
```

## Safety Notes

- Never hardcode or commit API keys, OAuth tokens, cookies, or private endpoint secrets.
- Preserve lazy `require(...)` patterns where comments note circular dependencies (e.g., `main.tsx` <-> `teammate.ts` <-> `AppState.tsx`, `tools.ts` <-> `TeamCreateTool`).
