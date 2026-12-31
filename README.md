# android-pr-checker

An Antigravity plugin packaging an independent, zero-context Android PR reviewer skill together with an always-on verification loop rule (no shell script required).

## Structure

```text
.
├── plugin.json                         # Antigravity plugin manifest
├── rules/
│   └── AGENTS.md                       # Always-on two-agent verification loop rule
└── skills/
    └── android-pr-checker/
        └── SKILL.md                    # PR reviewer checklist (single source of truth)
```

## What It Checks

`skills/android-pr-checker/SKILL.md` enforces:

1. **appFramework** — Project structure, naming, `@Keep` / R8 safety, `StateFlow` exposure, coroutine/logging/error/build hygiene
2. **Jetpack Compose** — State hoisting, `<Feature>Action` (> 3 callbacks), lifecycle-aware collection, single-thing-per-file screens & components with `@Preview`, string/color/badge/dimension tokens, component reuse, edge-to-edge insets
3. **REST API** — Environment URLs, `ApiService` contract, `RetrofitManager` setup, `ApiResult` & `safeApiCall`, no extra wrapper interfaces, DTO isolation, no unrequested test/build churn

## How the Verification Loop Works

When enabled as a plugin, `rules/AGENTS.md` is loaded automatically on every turn:

1. **Agent A** (main implementation agent) records `BASE_REF` and implements the requested Android changes.
2. After edits, Agent A collects the full diff (tracked changes since `BASE_REF` plus untracked new files) across `*.kt`, `*.java`, `*.xml`, `*.kts`, `*.gradle`, `*.pro`, and `*.properties`.
3. Agent A spawns a fresh, isolated subagent (**Agent B**) with **only** `skills/android-pr-checker/SKILL.md` and the diff, instructing it not to inspect workspace files, load coding skills, or spawn subagents.
4. On `FAIL`, Agent A fixes the root causes (no excuse comments or unexplained `@Suppress`) and re-runs with a **new** isolated subagent — up to **3 passes**. If violations remain after pass 3, it stops and reports them to the user.

> **Isolation note:** IDE subagent isolation is prompt-enforced (fresh conversation history + explicit instructions not to inspect workspace files or load coding skills). Because `rules/AGENTS.md` is active everywhere when the plugin is enabled, it includes a role guard so Agent B never triggers a recursive loop.

## Installation

### Antigravity Plugin (Recommended — Automatic Loop)

Clone or copy this repository into one of Antigravity's plugin discovery locations:

- **Workspace-level (team-shared):** `.agents/plugins/android-pr-checker/`
- **Global (machine-local):** `~/.gemini/config/plugins/android-pr-checker/`

Alternatively, keep the repo elsewhere and register its parent directory in `.agents/plugins.json` (or `~/.gemini/config/plugins.json`):

```json
{
  "entries": [
    {
      "path": "/path/to/plugins-parent-dir",
      "include_only": ["android-pr-skill"]
    }
  ]
}
```

### Other Agents / Manual Setup

Copy both files separately into your agent's customization locations:

- **Reviewer checklist:** `skills/android-pr-checker/SKILL.md`
- **Orchestrator rule:** `rules/AGENTS.md` (append or include in your project's `AGENTS.md`, `GEMINI.md`, or rules directory)
