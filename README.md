# Projects

Run a whole project from one DSH conversation: the coordinator splits work into parallel local-subagent threads, you see at a glance what needs you, review/accept/rename/steer any thread in place, and shared project rules and memory keep every thread informed.

Claude Projects style for DeepSeek Harness: **one project = one coordinator conversation + parallel threads + project rules and memory + one progress panel.**

Everything underneath already exists in DSH (sessions, local subagents, the Agent Team task board, AGENTS.md loading, session persistence). This bundle is the product layer on top.

## Install

Plugins → **Add plugin** → pick this directory, or install from GitHub: https://github.com/yaduecho/dsh-claude-projects. The bundle declares `dsh.bundle` in `package.json` and inserts one Host row (`projects`) and its Web panel. No dependencies, no build step.

## Screenshots

![Coordinator session with the project dock and overview panel](assets/screenshots/session.png)

![Thread conversation inside the overview panel](assets/screenshots/threads.png)

![Project page with shared tasks, memory, and rules](assets/screenshots/project.png)

![Overview panel welcome state](assets/screenshots/full.png)

## Use

1. Open **Projects** in the left sidebar.
2. **New project**: title, optional directory (its `AGENTS.md` becomes the project rules), optional project rules.
3. **Open coordinator** and describe the work. The coordinator splits it into threads, starts them, and summarizes.
4. Watch the Overview panel: toggle it with the project chip in the conversation header (it shows an orange dot when any thread needs you, even while the panel is closed). Threads are flat rows grouped into **Waiting on you / Ready for review / Working / Idle / Resolved** (`等你处理 / 待你验收 / 运行中 / 待命 / 已解决`) under a search box. Click a thread to open its full native conversation **inside the panel** (with its own composer, screenshots and plan cards), switch threads from the header dropdown or go back with **All threads**. Hover a row (or use the detail header buttons) for **Accept review / Mark resolved** (`✓`), **Reopen** (`↺`, on resolved threads), **Stop** (with inline confirmation) and **Open in separate tab** (a native `subagentchat` tab in the sidebar tab strip, never a pane split). Resolving or reopening never wakes the thread and never adds a model request. Hover a row or use the detail header pencil to rename a thread inline (Enter saves, Escape cancels); the panel shows the new title immediately. Thread titles should describe the concrete work in plain language without PR/issue numbers, commit hashes or branch codes. Project coordinators carry a small **P** mark in the session list.
5. Add a follow-up in the coordinator conversation; it routes the message to the thread that owns the work instead of opening a new one.

## What the model gets

| Tool | Who | Purpose |
|---|---|---|
| `project_report` | threads | Structured state: `progress`, `waiting`, `ready`, `blocked`, `failed`, `dropped`; `summary`; `human_action` when it cannot continue without you |
| `project_memory_record` | coordinator, threads | Record a `decision`, `convention` or `finding` |
| `project_memory_search` | coordinator, threads | Look up what earlier threads established |
| `project_threads` | coordinator | Every thread's stage, latest report and running state |
| `project_close_thread` | coordinator only | Close/accept (`action: "resolve"`) or reopen (`action: "reopen"`) a thread by session `id` or unique name, with optional `note`. Never wakes the thread |
| `project_rename_thread` | coordinator only | Rename one thread (by session `id` or unique name) with a concrete plain-language title; never needs PR/issue numbers or commit hashes. Panel title is overridden without touching the transcript |

Two system-prompt sections are added to project members only: the coordinator's working rules (route, never wait, report in a fixed shape) and each thread's starting brief (project rules + the newest project memory).

Thread stage is computed from facts on every read, first matching rule wins: an explicit close/accept (`resolution` record) → ended (`reason: "resolved"`), unless a thread closed while idle is running again (`working`); `dropped` → ended (`reason: "dropped"`, panel status `已放弃` / `Dropped`); a `human_action` question → needs you; `ready` → needs you (review); `blocked` → needs you; `failed` → needs you; a running agent, a running background job or a running descendant → working; otherwise idle.

Thread lifecycle vs reports: a thread reports `ready` when its deliverable is finished, which puts it in **Ready for review**. Closing/accepting the thread (panel `✓`, or coordinator `project_close_thread`) writes a resolution record instead of editing the report, so a late trailing `ready` from the just-accepted turn cannot bounce it back to review. A resolution is cleared by **Reopen**, by sending a follow-up from the panel, when the thread reports `progress` / `waiting` again, or (for a thread closed while idle) as soon as a new turn reports from a running agent — after which a new `ready` asks for review again. A thread closed mid-run keeps its resolution against trailing `ready` reports from the run being stopped. Closing a thread is independent of completing an item on the shared task board and never deletes or archives the underlying session.

A coordinator is additionally kept from waiting by a tool guard: `sleep`, a foreground shell timeout above 30 s, and `job_output` with `wait: true` are refused for the coordinator only. Threads are not restricted.

## Configuration

Override in the profile's `cordis.patch.yml` with an entry targeting `id: projects`.

| Key | Default | Meaning |
|---|---|---|
| `memoryMaxEntries` | `200` | Retained memory entries per project |
| `memoryMaxBytes` | `65536` | Retained memory bytes per project |
| `memoryInjectEntries` | `20` | Memory entries injected into a prompt |
| `memoryInjectBytes` | `4000` | Memory bytes injected into a prompt |
| `autoMemory` | `true` | Keep a finished thread's closing message as a finding |
| `stateFile` | `''` | State file path; empty uses `$DSH_HOME/projects/state.json` |

## Limits

- **Threads must use the local subagent backend** (`spawn` / `fork`). External backends (Claude Code, Codex, ACP) have no local session and cannot be continued, which removes "open a thread and steer it". The coordinator's rules say so; the panel marks non-continuable threads.
- **Local only**: closing DSH pauses threads; reopening resumes them.
- **Thread capacity** is the Host's subagent setting (8 by default). The panel shows a banner when a project is at the limit.
- **Shared tasks** are read from the Agent Team board while the coordinator is live; a cold coordinator shows no tasks until its conversation is opened.
- **No built-in preset ships the Agent Team tools** (`standard`, `ptc`, `minimal` and `cordis` omit `@deepseek-ai/dsh-tool-agent-team`), so a coordinator normally has no `team_task_*` tools and the board stays empty. The coordinator's rules treat the board as optional; the panel tracks threads without it. To use it, add that row to the coordinator's preset.
- The panel polls the Host every few seconds; it does not receive pushed events. The composer dock is hidden while a project is idle (no running, waiting or suggested threads), and never renders inside a thread's conversation. Coordinator `project_close_thread` and panel `✓`/`↺` write only `$DSH_HOME/projects/state.json` (plus a `subagents.interrupt` if resolving a running thread) and add zero model requests.

## Data

`$DSH_HOME/projects/state.json` holds projects, per-thread reports and project memory (atomic writes). Conversations themselves stay in DSH's own session storage. Nothing is sent anywhere else.

## Development

```sh
node --test test/core.test.mjs test/client.test.mjs
```

The tests run against a fake Cordis context and a React stub, so they need no DSH runtime.

## Acknowledgements

Thread-lifecycle designs are adapted from `dsh-superagent`, a DeepSeek Harness research prototype by the DeepSeek Harness Team (MIT, Copyright (c) 2026 DeepSeek Harness Team; not an official DeepSeek product).

## License

MIT
