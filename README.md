# Hermes Interactive Interface

Local desktop-first interface for Hermes Agent.

This project is not just a chat transcript viewer. The goal is a complete interactive Hermes UI with a better experience than the terminal CLI while preserving Hermes behavior.

## Goal

Build a local ChatGPT/Claude-style Hermes interface with:

- live Hermes runtime chat
- existing session history
- workspace/project context
- slash commands such as `/reasoning`, `/model`, `/skill`, `/tools`, `/status`, `/stop`, `/retry`, `/undo`
- Hermes skills support
- tool call visibility
- message/session search
- touched file navigation
- read-only workspace file browsing
- diagnostics/debug inspection

## Core Architecture

The app is designed around deep modules and stable seams.

High-level shape:

```text
Desktop/Web UI
  -> Local Backend API
     -> Hermes Runtime Adapter
     -> Chat Repository
     -> Workspace Repository
     -> Command Registry
     -> Skill Catalog
     -> App Cache
```

Important rules:

- UI does not read raw Hermes JSON/SQLite directly.
- UI does not talk directly to Hermes runtime transport.
- Workspace filesystem access stays behind `WorkspaceRepository`.
- Hermes command/skill/model/tool semantics stay owned by Hermes.
- App cache is rebuildable and not source of truth.

## Hermes Integration

Primary runtime integration target:

```bash
hermes dashboard --tui
```

The app should use Hermes Dashboard/TUI Gateway as the preferred runtime adapter.

Fallback adapter order:

1. Dashboard/TUI Gateway Runtime Adapter
2. PTY/TUI adapter
3. raw CLI adapter
4. ACP/API adapter if stable and suitable
5. embedded Python adapter only if Hermes exposes stable runtime SDK semantics

## Hermes Data Sources

Persisted chat data comes from local Hermes storage:

```text
~/.hermes/sessions/session_<session_id>.json
~/.hermes/state.db
```

Current decision:

- JSON transcript files are primary for session list and transcript reconstruction.
- SQLite state DB enriches metadata and powers search.
- Live runtime events are pending/live overlay until persisted data is available.

## Workspace Context

New sessions start from a selected local cwd.

Resumed sessions use inferred original cwd when possible.

No folder upload. No eager full workspace ingestion.

Workspace file browsing/search is local, lazy, sandboxed, and read-only for MVP.

## Current Status

Planning/spec phase.

No app implementation exists yet.

Implemented docs:

```text
CONTEXT.md
docs/runtime-adapter-spec.md
docs/data-contract.md
docs/command-and-skills-spec.md
docs/workspace-context-spec.md
docs/product-spec.md
docs/navigation-spec.md
docs/interface-design.md
docs/future-steps.md
docs/plans/interactive-hermes-interface-implementation.md
docs/adr/0001-complete-interactive-hermes-interface.md
docs/adr/0002-use-dashboard-tui-gateway-runtime-adapter.md
docs/adr/0003-normalized-chat-model.md
docs/adr/0004-workspace-context-without-folder-upload.md
```

## Planned Tech Stack

Initial implementation plan assumes:

```text
Next.js / React
TypeScript
Node local backend
pnpm
Vitest
SQLite app cache later
Desktop wrapper later
```

Desktop wrapper technology is not chosen yet.

## First Milestone

Build:

- Dashboard/TUI Gateway protocol discovery
- app scaffold
- local backend API boundary
- fake runtime adapter
- persisted session list/transcript
- live runtime chat through Hermes
- basic command pass-through
- selected workspace cwd start flow

See:

```text
docs/plans/interactive-hermes-interface-implementation.md
```

## Development

After scaffold exists, expected commands will be:

```bash
pnpm install
pnpm dev
pnpm test
pnpm build
```

These commands do not work until the app scaffold is created.

## Design References

Read these before implementing:

```text
CONTEXT.md
docs/interface-design.md
docs/runtime-adapter-spec.md
docs/data-contract.md
docs/product-spec.md
```

## Non-Goals for MVP

- cloud sync
- multi-user hosting
- folder upload
- file editing in app
- skill install/update/uninstall
- full Hermes config/API-key UI
- Hermes profile switching
- voice/image commands
- full export system
- git diff/commit operations

See future roadmap:

```text
docs/future-steps.md
```
