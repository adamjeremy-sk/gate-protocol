<!-- Gate Protocol 1.2.0. SPDX-License-Identifier: GPL-3.0-or-later -->
# Gate Protocol changelog

How the Gate Protocol changes: the versions of the master, and the changes a project makes to its own copy. Kept by the Orchestrator; the rules are in `GATE_PROTOCOL.MD`, section 15.

## Master versions
*(In a project: as copied from the master, never edited here.)*

### 1.2.0 (2026-12-16)
From a comparison with three projects that use the protocol: one copied from 1.1.0, and two older ones that adapted it on their own.
- **Two modes.** The Implementer is a local model the Owner runs (local mode) or a Claude subagent the Orchestrator starts (subagent mode); the Profile names the mode and its choices, offered at inception with recommendations (section 4). `GATE_PROTOCOL.MD` keeps both modes' text; `AGENTS.md` has a block per mode, and the unused one is deleted at inception.
- **Subagent mode:** one subagent per step (recommended) or per gate; the Owner commits once per gate after the Owner's own build (recommended), or the Orchestrator commits and pushes; briefs, the audit that builds, tests and breaks the code itself, the cloud tree made from the Owner's branch, audited work copied back and checked by hash, reasons to stop early, the gate stop, model and effort by kind of gate, and the cost (sections 1, 5, 6, 7, 9, 12).
- **Local mode:** dictated steps as an option beside writing from a specification; prompt size worked out from the context; the rules loaded once by the harness and proved by a quote; evidence on disk with short reports; auto-compaction off; a wider deny list; the `pwd` check; no to-do lists or line limits in prompts (sections 1, 6, 7, 13, `AGENTS.md`).
- **Independent review** by a subagent that did not do the work: high-stakes gates, dictated steps, the docs at each milestone's end, and releases (new section 16).
- **Readability** for external documents only: `READABILITY/FI.MD`, then the `gate-ai-tells` skill, then `FI.MD` again (new section 17).
- **Known bugs** in a new `BUGS.MD`, apart from debt; the Owner decides what blocks a release (section 8).
- **Quality first**, "design talk is talk", options before the recommendation, telling the Owner at once about what changes for users, commands in the reply (section 12); `AGENTS.md` rule 3 asks to finish the step properly.
- **Tests are honest** (`AGENTS.md` rule 23): expected values come from a source, never from the code; a bug fix starts with a failing test; golden tests as an option (section 13).
- **File sizes** are the Orchestrator's and the Owner's call, planned ahead; the Implementer flags and never splits (`AGENTS.md` rule 16, section 13).
- **The cloud workspace:** one tree and one build per chat, copies with `git clone`, one build at a time, a local commit per state, undo from saved text (section 13).
- **Commits:** the check after each commit the Owner makes; continuous integration on every push, on demand (recommended) or none; pushing publishes, so public text is shown to the Owner first (section 9).
- **Mirrors:** six files only, refreshed at gate closes, decisions and handoffs; a gate's working files leave the Project when the next gate starts (section 3).
- **Handoff:** `HANDOFF.MD` aims at 25 KB with a 35 KB cap; the archive in numbered parts, mirrored; the Updated row and session entries name the chat by its number; the Implementer's facts in "Agent / runtime" (section 11).
- **Reading:** `ARCHITECTURE.MD` before any change, except under OpenCode, where only what the prompt names is read (`AGENTS.md` rule 1 and L1).
- **Templates:** tags Decided, Existing, Proposed and Open in `ARCHITECTURE.MD`, and detailed designs in `FEATURE-DESIGNS.MD` once it passes about 30 KB; "Milestones at a glance", the High-stakes mark, progress by gate size as an option and the CI row optional in the roadmap; the milestone review looks back only, and the next milestone is planned at its own stage (section 10).
- **Other:** checking the live source of an outside service; bringing the protocol into an existing project (section 4); "Do not touch" checked by sums as an option; after a power cut, the empty-object check (section 11); security findings kept private until fixed (section 16); the drift lists by mode (section 14).
- **Names and licence:** every file and folder name in uppercase, extension included, except the names tools need (`AGENTS.md`, `.gitignore`, the skill); the master is GPL-3.0-or-later, and the skill keeps its own MIT licence.

### 1.1.0 (2026-11-25)
From a project's review of 1.0.0 after running the protocol through two milestones.
- Expected results (sha256 of dictated files, line counts, test count, `git status` lines) go to `claude/<gate>_<step>_audit.md` when a prompt is issued, and the audit checks against that file (sections 6 and 7).
- The cloud workspace setup commands are kept in `HANDOFF.md` (new "Cloud workspace setup" line) and run at the start of every chat that pre-checks (section 13).
- The device shell is not the build machine: build and probe in the cloud, use the device to read and edit docs (section 11).
- The project copy replaces only the sentence "Master version <x>.", not the whole introduction (top of the file, sections 4 and 15).
- The section 12 recap is for work outside the gate cycle; inside a gate the recap is section 5.3 (sections 5 and 12).
- The end-of-day sweep covers the same docs as the gate-close sweep (section 11).
- Prompts state "Plan approved by the Owner on <date>" in CONTEXT; `AGENTS.md` rule 10 no longer stops Qwen on an approved plan.
- "Last verified" form for the first step of a gate; fix prompt files named `claude/<gate>_<step>_fix<k>.md` (section 6).
- The Project Profile has a slot for sweep checklists of the user-facing docs.

### 1.0.0 (2026-11-25)
- First version of the master: `GATE_PROTOCOL.md` (sections 1 to 15), the `AGENTS.md` template (22 rules, tooling rules, context-reset rules and the Project Profile), the templates in `gate/` (`ARCHITECTURE.md`, `HANDOFF.md`, `handoff-archive.md`, `roadmap.md`, `gate-details.md`, `ideas.md`, `milestones/M-review-template.md`), `gate/.gitignore` and this changelog.

## Changes in this project
*(Empty in the master. In a project: one row per change to a protocol file, added in the same turn as the change.)*

Scope: **project-only** or **possibly universal**. Master: `open` until a comparison chat decides, then `taken in <version>`, `project-only` or `declined: <why>`.

| Date | File and section | Change | Why | Scope | Master |
|---|---|---|---|---|---|
