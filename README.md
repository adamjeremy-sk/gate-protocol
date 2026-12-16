# Gate Protocol (master)

**Master version 1.1.0.** The Gate Protocol is a way of building software in small, audited steps, with one person in charge and two AI roles. The Orchestrator (Claude) plans the work with the Owner, writes one self-contained prompt per step and audits each result against the disk; the Implementer (Qwen, a local model) carries out exactly one step and stops. Every step ends with raw evidence and a verdict before the next begins, nothing is carried forward as debt, and the Owner builds, checks and commits everything. It suits any kind of project, from a game to an engineering tool, from the first day.

## What is here

Everything a project needs is in `project-root/`, laid out exactly as it goes into a project's root folder. This README stays in the master.

```
project-root/
  AGENTS.md                Qwen's rules, plus the Project Profile to fill in (the root: Qwen's harness loads it from there)
  gate/
    GATE_PROTOCOL.md       the protocol, for Claude
    GP-CHANGELOG.md        the master's versions, and each project's changes to the protocol files
    .gitignore             keeps gate/evidence/ out of git
    ARCHITECTURE.md        starter layouts, filled in at inception
    HANDOFF.md
    handoff-archive.md
    roadmap.md
    gate-details.md
    ideas.md
    milestones/
      M-review-template.md
```

## Starting a new project

1. Open a terminal in the project's root folder (create it and run `git init` first if it is new) and copy the files in. `-n` keeps any file that already exists:

```
cp -rn /path/to/gate-protocol/project-root/. .
```

2. Link the Claude chat to this computer with the project folder, and say:

```
Read gate/GATE_PROTOCOL.md and initialize the project.
```

Claude checks the files, marks its copy of the protocol with the master version and the date, and starts the inception talk (`GATE_PROTOCOL.md`, section 4).

## Keeping copies and the master in step

Each project changes its own copy freely and logs every change to a protocol file in its `gate/GP-CHANGELOG.md` (date, file and section, what, why, project-only or possibly universal). From time to time, a chat with this master and a project open goes through that log and the Owner decides, row by row, what to carry back (`GATE_PROTOCOL.md`, section 15). Every file of the master carries the same version: here, at the top of `GATE_PROTOCOL.md`, and in the comment or first line of every other file. When the documents change, the version is bumped in all of them together and the change is listed under Master versions in `gate/GP-CHANGELOG.md`.
