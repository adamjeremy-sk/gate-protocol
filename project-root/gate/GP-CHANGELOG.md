<!-- Gate Protocol 1.1.0. -->
# Gate Protocol changelog

How the Gate Protocol changes: the versions of the master, and the changes a project makes to its own copy. Kept by the Orchestrator; the rules are in `GATE_PROTOCOL.md`, section 15.

## Master versions
*(In a project: as copied from the master, never edited here.)*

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
