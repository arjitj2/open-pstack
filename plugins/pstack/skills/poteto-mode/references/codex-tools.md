# Codex tool mapping for pstack

pstack skills retain Claude Code tool language (`Skill`, `Agent`, `AskUserQuestion`) in shared prose. On Codex the files are the same; only those tool names resolve differently. Model execution is not translated here. Read [`provider-dispatch.md`](provider-dispatch.md) for the parent-owned Claude/Codex/Grok route table and provider-qualified descriptors.

## Tool actions

| pstack / Claude action | Codex equivalent |
|------------------------|------------------|
| Read a file | `shell` (`cat`, `head`, `tail`) |
| Create / edit / delete a file | `apply_patch` |
| Run a shell command | `shell` |
| Search file contents / find files | `shell` (`rg`, `grep`, `find`, `ls`) |
| Fetch a URL | `shell` with `curl` / `wget` |
| Search the web | `web_search` |
| Invoke a skill (the `Skill` tool, `/command`) | Skills load natively. Follow the instructions presented. |
| `paths` frontmatter scopes automatic loading | Claude Code only. On Codex, invoke `pstack:typescript-best-practices` by name. |
| Dispatch a subagent (the `Agent`/`Task` tool) | `spawn_agent` |
| Dispatch N parallel subagents in one turn | N `spawn_agent` calls in one response |
| Wait for a subagent result | `wait_agent` |
| Free a finished subagent slot | `close_agent` |
| Track tasks (the todolist / `TodoWrite`) | `update_plan` |
| Ask the human a fixed-choice question (`AskUserQuestion`) | Ask in plain text and let the user answer. Codex has no structured-choice tool. |

Subagent dispatch needs `multi_agent` enabled. Add to `~/.codex/config.toml`:

```toml
[features]
multi_agent = true
```

Without it, record the unavailable native route from explicit host metadata and consult the same saved fallback policy. If no approved continuation is available, the lane is a named dropout. Independent external lanes still run, and the parent records the reduced provider count. Never collapse a panel into a sequential single-model pass, and never substitute a lane outside the saved chain and `# fallback` policy in `provider-dispatch.md`.

Before every native `spawn_agent`, run `pstack-worker-contract prepare --parent codex --provider codex --route native --mode <read-only|isolated-write> --contract legacy` and prepend its `instructions` to the task prompt, followed by the full text of `poteto-mode/worker.md` and then the task. This supplies the same parent-owned Git and handoff rule as the external runner. It is guidance only; native full-access tools are not confined by it. A strict capability request returns unsupported and stops the assignment.

## Subagent policy

poteto-mode's Subagents section sets Claude-specific defaults (`subagent_type: "poteto-agent"`, `run_in_background: true`). On Codex:

- There is no `poteto-agent` subagent type. Route an ad-hoc subagent through poteto-mode's style by dispatching a `spawn_agent` whose instructions supply the absolute installed `poteto-mode/SKILL.md` path and require it to read that exact file in full first. Bundled leaf skills live at `../<leaf-name>/SKILL.md` relative to that skill directory.
- `spawn_agent` calls already run concurrently with your turn, so `run_in_background: true` has no separate flag. Issue the dispatch and continue.
- There is no `comment-sicko` subagent type either. The **no-comments** skill spawns it on Claude Code; on Codex dispatch a `spawn_agent` whose instructions tell it to read `agents/comment-sicko.md` in full first.
- Claude Code runs every subagent on this machine, so the **swarm** skill's workers and the fan-out playbooks (`orchestrate`, `autopilot-full`, `autopilot-stack`) isolate writers with worktrees. The same holds on Codex.
- Keep the rest of the policy unchanged. Pass file pointers not inlined context (the copied `worker.md` brief is the one exception), give each worker its own worktree or branch when they write, review every subagent's diff yourself.

## Models and providers

Do not replace every configured entry with a Codex model. `/setup-pstack` writes portable descriptors such as `claude:opus@max`, `codex:gpt-5.6-sol@max`, and `grok:grok-4.7@xhigh`. In a Codex parent, only `codex:*` is native. Route Claude, Grok, and optional Devin, Cursor, and OpenCode descriptors through the external launcher exactly as `provider-dispatch.md` specifies. The current default panel intentionally keeps three-provider frontier diversity and contains no older GPT or Claude substitute.

## Claude built-in skills pstack references

Some triggers name skills that ship with Claude Code, not pstack. They do not exist on Codex. Substitute the behavior:

| Claude built-in named in pstack | On Codex |
|---------------------------------|----------|
| `run` (drive a CLI/TUI to see a change work) | Run the app yourself via `shell` and observe the real output. |
| `verify` (drive a UI to confirm a fix) | Drive the UI with whatever automation you have, or hand the user a concrete manual check. Do not claim done without observing the artifact. |
| `plugin-dev:skill-development` (Claude's SKILL.md authoring guidance) | Follow your platform's skill-authoring guidance; the `writing-skills` skill if present. Keep `name` + `description` frontmatter and progressive disclosure. |
| `loop` (recurring/self-paced re-invocation, used by `babysit`) | Codex has no `loop` skill. Re-run the step yourself on a cadence, or use a Codex scheduled task if available. |

## Vendored scripts

`skills/poteto-mode/scripts/` ships the `watch-pr` PR watcher, the `orch` store CLI, `worktree-audit.sh`, and `runner/pstack-runner`. They are plain bun and bash, so they run the same on Codex; invoke them through `shell`. The external runner additionally needs the assigned `claude`, `codex`, `grok`, `devin`, `cursor-agent`, or `opencode` executable already authenticated. It rejects a Codex provider when Codex is the parent because that lane belongs on native `spawn_agent`. The other scripts need `bun`, `gh`, and (for `worktree-audit.sh`) `jq` and `rg`. `worktree-audit.sh` reads Claude Code transcripts under `~/.claude/projects/`; point it at your runtime's transcript directory instead when you run it elsewhere.

## Active conversation and evidence

For current-chat workflows such as Reflect and Ketchup, identify the active conversation from host metadata before reading history. Never search unrelated chats to fill a gap.

- Claude Code keeps per-project JSONL transcripts under `~/.claude/projects/<encoded-cwd>/`, including flat `<id>.jsonl` and nested `<id>/<id>.jsonl` layouts. Use the confirmed session ID; `<parent>/subagents/<child>.jsonl` is a child transcript. Read user and assistant text from the record's `message` fields, and check event provenance rather than treating every user-role record as human-authored.
- Codex can expose a current-thread reader or a confirmed session path under `~/.codex/sessions/`. Prefer the thread reader when available. With a confirmed JSONL session, use its session metadata and event type to select the active thread, then read message content and provenance from each record's payload. Do not assume Claude's `message.content[0].text` schema or scan the entire sessions directory. When identity or history is unavailable, use a labeled digest of confirmed current-chat context and state the gap.
- Skill-use evidence can come from either host's skill load event, a file read, or a native subagent prompt naming the skill. Resolve the path actually shown in the active transcript, including project or user `.agents/skills/`, `.codex/skills/`, `.claude/skills/`, and installed plugin paths. A catalog listing alone proves visibility, not use.
- For Why and Reflect, discover tools from the active host's live catalog and exposed tool-search or MCP discovery methods. Use resource discovery only where that host supports it. A configured server or source-playbook example does not prove availability. Keep MCP-dependent lanes native with their assigned live tools and a no-write prompt posture.

## Instructions file

Where a pstack skill says "your instructions file", on Codex that is `AGENTS.md` (project root, plus `~/.codex/AGENTS.md` global). On Claude Code it is `CLAUDE.md`.

Cursor descriptors (`cursor:<exact-model-slug>@default`) always use the external runner through `cursor-agent`. Follow the optional Cursor contract in `provider-dispatch.md`; keep MCP-dependent roles native.

OpenCode descriptors (`opencode:<provider>/<model>@default`) always use the external runner. Require explicit API-spend approval. Follow the optional OpenCode contract in `provider-dispatch.md`. Read-only workers have file inspection tools; writers require a Git worktree root and have scoped edits. Neither mode permits shell commands, so the parent runs builds and tests.
