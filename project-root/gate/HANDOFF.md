<!-- Gate Protocol 1.1.0 template. At inception Claude fills it in and deletes this comment (gate/GATE_PROTOCOL.md, section 4). -->
# HANDOFF.md — Orchestrator continuity log
Maintained by the Orchestrator (GATE_PROTOCOL.md, section 11). Read after GATE_PROTOCOL.md and ARCHITECTURE.md. **Size: 15 KB target, never above 25 KB; check `wc -c` before every handoff. Older content goes to `handoff-archive.md`, which is searched, not read at start.**

## 1. Current State  *(overwrite every update)*
| Field | Value |
|---|---|
| Updated | <date> (<which chat>). <One or two sentences: where the active gate stands.> |
| FIRST ACTION on every new chat | Read `claude/GATE_PROTOCOL.md`, `claude/ARCHITECTURE.md` and this file with the Projects tool. Then `get_device_info`; if the project folder is not connected, call `device_request_folder_access` once for `<path>`. Work through `device_bash` (read-only git with `git --no-optional-locks`). |
| Project | <one line> |
| Repo state | Branch `<gate/name>` at `<hash>`; `main` at `<hash>`; uncommitted: <files or "none"> |
| Version / tests | <milestones done; current test count; progress if kept> |
| Active task | <gate, step, the plan file that wins> |
| Awaiting | **Owner:** <...>. **Orchestrator:** <...>. |
| Last prompt issued | <file name, size, verdict; the previous two in one line each> |
| Agent / runtime | <Qwen model, server, harness; who commits> |

### Next action
(0) <the next thing to do, with the files to read first>
(1) <follow-ups>

**Standing process facts**: <facts about the tools and the machine that every chat needs and that live nowhere else>

**Cloud workspace setup** (GATE_PROTOCOL.md, section 13): <the exact commands that install the compilers, libraries and tools for building and testing in the cloud, in one block>

## 2. Decisions
**Where decisions live.** Product, stack, rails: ARCHITECTURE.md. Qwen's rules: AGENTS.md. Process: GATE_PROTOCOL.md. Gates: roadmap.md and gate-details.md. Ideas: ideas.md. Older decisions: the archive.

**Standing decisions**
- <date, who: the decision, in one line; only decisions written nowhere else>

**Active gate decisions**
- <date, who: the decision; moved to the archive at the gate close once ARCHITECTURE.md or the roadmap hold them>

## 3. Backlog and known debt
- <items with the gate or review that takes them; debt is fixed now, not listed here, unless it waits for code not yet written>

## 4. Session log  *(newest first, keep 3)*

### <date> (<which chat>) - <title>
- <what happened, verdicts with commit hashes, lessons>
