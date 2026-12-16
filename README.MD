<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Gate Protocol (master)

**Master version 1.2.0.** The Gate Protocol builds software in small, audited steps, with one person in charge and two AI roles: the Orchestrator (Claude) plans each gate with the Owner, writes one self-contained prompt per step and audits every result itself, and the Implementer, either a local model the Owner operates or a Claude subagent the Orchestrator starts, carries out exactly one step and stops. Each step ends with evidence and a verdict before the next begins, nothing is carried forward as debt, and the Owner's own build is the final verification. It suits any project, from a game to an engineering tool, started from nothing or introduced into existing code.

## What is here

Everything a project needs is in `PROJECT-ROOT/`, arranged exactly as it goes into the project's root folder; this README and the licence stay in the master.

```
PROJECT-ROOT/
  AGENTS.md                the Implementer's rules and the Project Profile
  GATE/
    GATE_PROTOCOL.MD       the protocol, read by Claude
    GP-CHANGELOG.MD        the master's versions and each project's changes
    ARCHITECTURE.MD        starter layouts, filled in at inception
    HANDOFF.MD             where things stand, read at every chat's start
    HANDOFF-ARCHIVE.MD     older handoff content
    ROADMAP.MD
    GATE-DETAILS.MD
    IDEAS.MD
    BUGS.MD                known bugs, kept apart from debt
    .gitignore             keeps GATE/EVIDENCE/ out of git
    MILESTONES/
      M-REVIEW-TEMPLATE.MD
    READABILITY/
      FI.MD                the readability rule for external documents
      gate-ai-tells/       a skill that removes AI-sounding wording
      gate-ai-tells.skill  the same skill, packaged
```

File and folder names are uppercase, extension included, except the ones a tool requires verbatim: `AGENTS.md`, `.gitignore` and the skill.

## Starting a new project

1. Open a terminal in the project's root folder (creating it and running `git init` first if it is new) and copy the files in; `-n` preserves any existing file:

```
cp -rn /path/to/gate-protocol/PROJECT-ROOT/. .
```

If the copy stops halfway because the new folders arrive read-only, as can happen when Claude copies through the desktop application, `chmod -R u+rwX GATE` restores the permissions.

2. Connect the Claude chat to this computer with the project folder, and say:

```
Read GATE/GATE_PROTOCOL.MD and initialize the project.
```

Claude verifies the files, records the master version and the date in its copy, and begins the inception discussion, whose topics include the operating mode, a local model or Claude subagents, with the choices that follow from it (`GATE_PROTOCOL.MD`, section 4); the same section explains introducing the protocol into a project that already has code.

## Keeping copies and the master in step

Each project modifies its own copy freely and records every change to a protocol file in its `GATE/GP-CHANGELOG.MD`; periodically, a chat with this master and a project open reviews that log, and the Owner decides, row by row, what to carry back (`GATE_PROTOCOL.MD`, section 15). Every file of the master carries the same version, which is increased in all of them together whenever the documents change, with the change listed in `GP-CHANGELOG.MD`.

## Licence

The Gate Protocol is free software under the GNU General Public License, version 3 or any later version (`GPL-3.0-or-later`), whose full text is in `LICENSE`; the skill in `PROJECT-ROOT/GATE/READABILITY/gate-ai-tells/`, avoid-ai-writing by Conor Bronsdon, keeps its own MIT licence.
