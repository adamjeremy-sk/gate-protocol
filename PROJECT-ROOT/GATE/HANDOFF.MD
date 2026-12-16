<!-- Gate Protocol 1.2.0 template. SPDX-License-Identifier: GPL-3.0-or-later. At inception Claude fills it in and deletes this comment (GATE/GATE_PROTOCOL.MD, section 4). -->
# HANDOFF.MD: the Orchestrator's continuity log
Maintained by the Orchestrator (GATE/GATE_PROTOCOL.MD, section 11). Read after GATE_PROTOCOL.MD and ARCHITECTURE.MD at every chat's start. **Size: this file aims at 25 KB; 35 KB is the cap; check `wc -c` before every handoff. Older content moves word for word to `HANDOFF-ARCHIVE.MD`, which is searched, not read at start.**

## 1. Current State  *(overwrite every update)*
| Field | Value |
|---|---|
| Updated | <date>, <time and zone>, the <number> chat. <One or two sentences: where the active gate stands. A pause shows here: **PAUSED until <when>** (<why>).> |
| FIRST ACTION on every new chat | Read `claude/GATE_PROTOCOL.MD`, `claude/ARCHITECTURE.MD` and this file with the Projects tool (not on disk); `FEATURE-DESIGNS.MD` only when a gate needs a section, and the archive only by search. Then `get_device_info`; if the project folder is not connected, call `device_request_folder_access` once for `<path>`. Work through `device_bash` (read-only git with `git --no-optional-locks`). |
| Project | <one line> |
| Repo state | Branch `<gate/name>` at `<hash>`; `main` at `<hash>`; uncommitted: <files or "none"> |
| Version / tests | <milestones done; current test count; progress if kept> |
| Active task | <gate, step, the plan file that wins> |
| Awaiting | **Owner:** <...>. **Orchestrator:** <...>. |
| Last prompt issued | <file name, size, verdict, commit; the previous two in one line each> |
| Agent / runtime | <the Implementer: local model, context and server, or subagent model and effort; the harness and its version; who commits; the machine facts that matter> |

### Next action
(0) <the next thing to do, with the files to read first>
(1) <follow-ups>

**Standing process facts**: <facts about the tools and the machine that every chat needs and that live nowhere else>

**Cloud workspace setup** (GATE_PROTOCOL.MD, section 13): <the exact commands that install the compilers, libraries and tools for building and testing in the cloud, in one block>

## 2. Decisions
**Where decisions live.** Product, stack, rails: ARCHITECTURE.MD (detailed designs: FEATURE-DESIGNS.MD). The Implementer's rules: AGENTS.md. Process: GATE_PROTOCOL.MD. Gates: ROADMAP.MD and GATE-DETAILS.MD. Known bugs: BUGS.MD. Ideas: IDEAS.MD. Older decisions: the archive.

**Standing decisions**
- <date, who: the decision, in one line; only decisions written nowhere else>

**Active gate decisions**
- <date, who: the decision; moved to the archive at the gate's docs sweep once ARCHITECTURE.MD or the roadmap hold them>

## 3. Backlog and known debt
- <items with the gate or review that takes them; debt is fixed now, not listed here, unless it waits for code not yet written; known bugs live in BUGS.MD, not here>

## 4. Session log  *(newest first, keep 3)*

### <date> (the <number> chat) - <title>
- <what happened, verdicts with commit hashes, lessons>
