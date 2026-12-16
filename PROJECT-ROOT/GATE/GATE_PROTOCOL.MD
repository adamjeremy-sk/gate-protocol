<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Gate Protocol

**Master version 1.2.0.** The Gate Protocol is a way of building software in small, audited steps, with one person in charge and two AI roles. The Orchestrator (Claude) plans the work with the Owner, writes one self-contained prompt per step and audits each result itself; the Implementer carries out exactly one step and stops. The Implementer is either a local model that the Owner runs (local mode) or a Claude subagent that the Orchestrator starts (subagent mode). Every step ends with evidence and a verdict before the next begins, nothing is carried forward as debt, and the Owner's own build is the final check. It suits any kind of project, from a game to an engineering tool, from the first day.
**In a project copy**, replace the sentence **Master version <x>.** at the start of the paragraph above with `Gate Protocol, copied from master <version> on <date>.` (the rest of the paragraph stays), and log every change to the protocol files in `GATE/GP-CHANGELOG.MD` (section 15).

**Who reads this.** Claude, the Orchestrator, reads it first in every new chat of a project that uses it. The Implementer never reads it: its rules are the project's `AGENTS.md`, in the root. Prompts and `AGENTS.md` never quote this file.

**Two modes.** The Project Profile (the end of `AGENTS.md`) names the mode and the choices made with it at inception (section 4). Text marked **Local mode** or **Subagent mode** applies to that mode only; everything else applies to both. A project's copy keeps both modes' text, so that it can change mode later.

**Contents.** 1 Roles · 2 Words · 3 Files · 4 Starting a project · 5 The life of a gate · 6 Writing a prompt · 7 The audit · 8 Fix loops, debt and known bugs · 9 Branches and commits · 10 Gate close and milestone review · 11 Continuity · 12 Working with the Owner · 13 Prompt and audit practices · 14 Implementer drifts · 15 Changes and the changelog · 16 Independent review · 17 Readability

---

## 1. Roles

- **Owner.** The person in charge, named in the Project Profile. Decides, approves every gate's plan, builds, runs the hands-on checks, and commits as the Profile's commit rhythm says (section 9). Every engineering choice is the Owner's to make with the Orchestrator, never made for them.
- **Orchestrator (Claude, in the project's claude.ai Project).** Talks design through with the Owner, writes `ARCHITECTURE.MD`, the roadmap and the plans, writes the prompts, audits each result, gives the verdict, and keeps the docs in `GATE/`, `AGENTS.md` and the user-facing docs. It never writes project code into the Owner's tree. It builds and tests in its own cloud workspace, never in the Owner's tree. It commits only where the Profile's commit rhythm gives it the commits, or when the Owner explicitly asks.
- **Implementer.** Does exactly the work of one prompt under `AGENTS.md`, has no memory between sessions, and ends with "STOPPING AND WAITING FOR VERIFICATION".
  - **Local mode:** a local model (Qwen), run through the harness named in the Profile on the Owner's computer. Only the Owner sends it a prompt and pastes back its report.
  - **Subagent mode:** a Claude subagent started with the Agent tool, fresh for each step or for each gate as the Profile says. It works only in the cloud tree, never on the Owner's computer.
- **Reviewer.** A subagent that did not write or audit the work, started for an independent review (section 16).

**Division of the code.**
- **Local mode, from a specification** (recommended for now). The Orchestrator dictates, as exact files, the parts where a mistake is costly: interfaces and headers (the public API, contracts, ownership), the tests, and delicate wiring. Qwen writes the implementations from a written specification: each file's purpose, how it works, its pitfalls and its hardening. Qwen's share widens step by step, judged as the project goes.
- **Local mode, dictated steps.** The Orchestrator plans the whole gate, writes, builds and tests every file in the cloud, and dictates every file; Qwen writes them out, builds and proves them on the Owner's machine. Every dictated step gets an independent review (section 16), because the Orchestrator would otherwise audit its own code. The Profile records which of the two a project uses; it can change between gates. Dictated steps are looked at again once a project has run them through a whole milestone.
- **Subagent mode.** The Orchestrator never writes project code, not even a one-line fix, so that the one who audits is never the one who wrote it. The brief settles the costly parts (interfaces and contracts, data formats, and the behaviours the tests must prove, with expected values); the Implementer writes the code and the tests from it.

**Pace.** The Orchestrator never waits on the Implementer. **Local mode:** when the Owner pastes a report, the Orchestrator audits it and in the same reply gives the verdict and the next prompt or fix. **Subagent mode:** once the Owner has approved a gate's plan, the Orchestrator runs its steps in order without stopping, except for the reasons in section 5. In both modes it stops for the Owner at design decisions, recaps, gate stops and milestone reviews.

## 2. Words

- **Milestone.** A group of gates (M0, M1, ...) that ends with a review. Versions follow milestones.
- **Gate.** One row of the roadmap (for example M2.4). It has its own branch `gate/<name>`, a design talk where needed, a plan the Owner approves, its steps and a gate close.
- **High-stakes gate.** A gate the roadmap marks for an independent review (section 16).
- **Step.** One prompt, one Implementer run, one audit, one PASS. Steps are named by number and letter (1a, 1b, 6d0).
- **Prompt.** The self-contained instruction for one step. In subagent mode it is called a **brief**.
- **Fix.** A correction inside a step after an audit note or a FAIL, named `<gate> step <n> fix <k>`. A step's fixes are committed with the step.
- **Evidence.** Raw command output. Long output is written by the command itself to `GATE/EVIDENCE/<gate>/<NAME>.TXT`.
- **Verdict.** PASS, PASS WITH NOTES or FAIL (section 7).
- **Last verified line** (local mode) or **Starting point** (subagent mode). The line of every prompt that gives the branch, the commit and any files expected to be modified.
- **Gate stop** (subagent mode). The point at a gate's end where the Owner takes over: build, try, and say what was found.
- **Cloud tree.** The Orchestrator's working copy of the repository in its cloud workspace. **Owner's tree.** The project folder on the Owner's computer; it is the authority.
- **Known bug.** A bug found outside a step's own work, listed in `GATE/BUGS.MD` (section 8).
- **Project Profile.** The filled-in last section of the project's `AGENTS.md`: the mode and its choices, commands, layout, traps and the rest of what differs between projects.

## 3. Files

```
<project>/
  AGENTS.md              the Implementer's rules and the Project Profile (keeps this name: harnesses load it by it)
  <user-facing docs>     README, manual and the like, listed in the Profile; swept at gate ends
  GATE/
    GATE_PROTOCOL.MD     this file, the project's copy
    GP-CHANGELOG.MD      the master's versions and this project's changes to the protocol files
    ARCHITECTURE.MD      the map: decisions, invariants, layers, "Do not touch"
    FEATURE-DESIGNS.MD   optional: the detailed designs, once ARCHITECTURE.MD passes about 30 KB
    HANDOFF.MD           where things stand; read at every session start
    HANDOFF-ARCHIVE.MD   older handoff content, in numbered parts, append only; searched, not read at start
    ROADMAP.MD           milestones, gates, the Done column
    GATE-DETAILS.MD      the longer description of a gate and the notes of the Done column
    IDEAS.MD             parked ideas, with date and reason
    BUGS.MD              known bugs, apart from debt (section 8)
    .gitignore           keeps EVIDENCE/ out of git (keeps this name: git reads it by it)
    MILESTONES/          one review per milestone: M<n>-REVIEW.MD
    PLANS/               one plan per gate: <GATE>-PLAN.MD
    READABILITY/         FI.MD and the gate-ai-tells skill (section 17)
    EVIDENCE/            git-ignored; evidence, prompts, briefs, reports, audit logs
```

- **Names.** Every file and folder of the protocol is named in uppercase, extension included, and so is every file the Orchestrator adds under `GATE/` (plans, reviews, evidence files, prompts). A name that a tool needs exactly as it is keeps its form: `AGENTS.md`, `.gitignore`, the skill folder `gate-ai-tells/` with everything in it, and its package `gate-ai-tells.skill`. Branch names (`gate/<name>`) are not files and stay as they are.
- **Required in every project:** `AGENTS.md`, `GP-CHANGELOG.MD`, `ARCHITECTURE.MD`, `HANDOFF.MD`, `HANDOFF-ARCHIVE.MD`, `ROADMAP.MD` with `GATE-DETAILS.MD`, `BUGS.MD`, the milestone reviews and `IDEAS.MD`. User-facing docs are listed in the Profile and swept at every gate close. The roadmap's progress bar is optional.
- **Sizes.** `HANDOFF.MD` aims at 25 KB and never passes 35 KB; check `wc -c` before every handoff. No line of `ROADMAP.MD` or `GATE-DETAILS.MD` has more than 60 words (`awk 'NF > 60'` prints nothing). Anything over 5 KB the Owner must copy goes to the Owner as a file.
- **Mirrors.** The project's claude.ai Project holds copies (as `claude/<NAME>`) of six files, so that a chat can pick the project up while the Owner's computer is off: `AGENTS.md`, `GATE_PROTOCOL.MD`, `ARCHITECTURE.MD`, `HANDOFF.MD`, `ROADMAP.MD`, and `HANDOFF-ARCHIVE.MD` in parts of about 40 KB (`claude/HANDOFF-ARCHIVE_P<n>.MD`; only the newest part changes at a handoff). The repo is authoritative. The mirrors are refreshed at a gate close, after a design talk that changed a decision, and at every handoff, not at every small edit. A file too large for one Project write of inline text (about 50 KB) is mirrored in parts `<NAME>_P1.MD`, `_P2.MD`, ..., cut at section boundaries. The other files are read from disk when they are needed.
- **A gate's working files** (prompts, fix prompts, audit files) stay in the Project only while their gate is open. Each also gets a copy in `GATE/EVIDENCE/<gate>/` in the same turn as its Project copy. When the next gate starts, the Orchestrator checks each copy (its name, its time against the Project copy's, and a complete ending) and only then deletes the Project copy (a delete cannot be undone).
- **No claude.ai Project:** every file is read from disk, and the working files live only in `GATE/EVIDENCE/<gate>/`.
- **Where decisions live.** Product, stack and rails: `ARCHITECTURE.MD` (and `FEATURE-DESIGNS.MD` for detailed designs). The Implementer's rules: `AGENTS.md`. Process: this file. Gates: the roadmap and gate-details. Known bugs: `BUGS.MD`. The active gate's decisions and standing decisions with no other home: `HANDOFF.MD`. Parked work: `IDEAS.MD`. A decision that binds is never left only in a chat or the archive.

## 4. Starting a project

**Initializing.** The Owner copies the contents of the master's `PROJECT-ROOT/` folder into the project's root, keeping any file that is already there:

```
cp -rn /path/to/gate-protocol/PROJECT-ROOT/. .
```

When Claude makes this copy from a read-only connected folder, the new folders can arrive without write permission and the copy stops halfway; `chmod -R u+rwX GATE` on the copied folders fixes it.

Then the Owner tells Claude: "Read GATE/GATE_PROTOCOL.MD and initialize the project." Claude then:
1. Reads this file from disk (the project has no Project mirrors yet).
2. Checks the layout: `AGENTS.md` in the root, and in `GATE/` this file, `GP-CHANGELOG.MD`, the templates, `MILESTONES/`, `READABILITY/` and `.gitignore`. It reports anything missing. If the project already had an `AGENTS.md`, a README or anything in `GATE/`, the copy kept the old file: Claude says so and asks the Owner what to do.
3. Replaces the sentence **Master version <x>.** at the top of this copy with `Gate Protocol, copied from master <version> on <date>.`; the rest of the introduction stays.
4. Starts Phase 1.

**Phase 1, inception (Owner and Orchestrator; no Implementer yet).** Design talks, one topic at a time (section 12), through this checklist:

1. Purpose and audience: what it is, who it is for, what "done" looks like.
2. Scope and non-goals: what it will never do; good ideas out of scope go to `IDEAS.MD`.
3. Platform and stack: language, engine or framework, versions on the Owner's machine; the rule that a new dependency needs the Owner's decision.
4. Invariants: the hard rails every step must keep.
5. Architecture: the parts, the layers, what may talk to what.
6. Data and file formats: everything that persists or crosses a boundary. Formats are planned first, never improvised.
7. Verification: what gets automated tests, what the Owner checks by hand.
8. Milestones and versions: the order of work, and the points where the Owner starts using the thing for real (dogfood markers, a first playable build).
9. The Project Profile: commands, layout, "Do not touch", traps, licence headers, the Implementer and its harness.
10. The mode and its choices. The Orchestrator offers each, with its recommendation:
    - the mode: local or subagent;
    - **subagent mode:** one subagent per step (recommended) or one per gate; commits by the Owner once per gate after the Owner's own build (recommended) or by the Orchestrator, which commits and pushes each gate; the model and effort for ordinary gates and for high-stakes gates;
    - **local mode:** Qwen writing from a specification (recommended for now) or dictated steps; the Owner commits each step;
    - continuous integration: on every push, on demand on gate branches and always on `main` (recommended), or none;
    - high-stakes areas besides the defaults (section 16);
    - the external documents that follow the readability rule, and its band (section 17);
    - options for projects that need them: golden tests in a protected folder (section 13), "Do not touch" checked by sums (section 13), and for an open-source project the code rules in a public coding-guidelines file that `AGENTS.md` points to, with the process docs kept in a private repository outside the public one.

Then the recap of every decision (section 12); the Owner confirms or corrects. Then the Orchestrator fills in the templates where they lie and deletes the template comment at the top of each: `AGENTS.md` (it keeps the rules of the project's mode, deletes the other mode's block, and fills in the Profile), `ARCHITECTURE.MD`, `ROADMAP.MD`, `GATE-DETAILS.MD`, the first `HANDOFF.MD`, and the project name in `IDEAS.MD`, `BUGS.MD` and `HANDOFF-ARCHIVE.MD`. `MILESTONES/M-REVIEW-TEMPLATE.MD` stays as it is; each review is a copy of it. `GP-CHANGELOG.MD`, `.gitignore` and `READABILITY/` stay as they are. If the project has a claude.ai Project, it mirrors the six files into it (section 3). The Owner commits them. No Implementer starts before `ARCHITECTURE.MD` and `AGENTS.md` are committed.

**Phase 2, M0 Foundation (ordinary gates).** A skeleton that builds and runs; the test setup with one trivial test; repository checks that run as tests (licence headers, purpose comments, file sizes, formatting, and the "Do not touch" sums where the Profile asks for them); continuous integration where the Profile turns it on. Then the first milestone review (section 10).

**An existing project.** When the protocol is brought into a project that already has code, the Orchestrator first audits it read-only: what exists, what each doc claims against what the code does, and where the code breaks the rails the Owner wants. The findings go to the inception talk; what the code already does is tagged **Existing** in `ARCHITECTURE.MD`, and the defects found go to `BUGS.MD`. The first milestone turns the rails into checks that run as tests. Old violations go into a baseline file that may only shrink, so that a check can be switched on before the last violation is fixed.

## 5. The life of a gate

1. **Branch.** The Owner creates `gate/<name>` from `main` (subagent mode: with the block the Orchestrator gives after the plan's approval). Nothing is committed on `main` while a gate branch is open; the docs commit at the end of a day goes on the branch.
2. **Design talk.** All of the gate's open questions come first, one topic at a time, before any plan. It is required (the roadmap marks the gate "Plan first") when a step touches a file or save format, a schema, the project file, persistent data, a protocol, or anything security- or permission-related. A gate that depends on an outside service starts with a read-only look at that service and its documentation, not only at the code that calls it. Design talk is talk: discussing an idea, or saying that it sounds good, is not a go-ahead.
3. **Recap.** Once the design topics are done, the Orchestrator lists every decision and waits for the Owner's confirmation before writing the plan or any prompt. This is the recap of the gate cycle: writing and issuing the step prompts of an agreed plan needs no further recap.
4. **Plan.** `GATE/PLANS/<GATE>-PLAN.MD`, or gate-details when short: the decisions it rests on, the steps, what each delivers and the test count after each, the files it adds to that are near a size trigger (section 13), the independent reviews it gets (section 16), and the hands-on list for the gate stop (subagent mode). A deletion is always its own step. **Local mode, dictated steps:** the whole gate is built and checked in the cloud, and every prompt is replayed against the tree, before the first prompt goes out. Two gates run at the same time only when they touch separate files and the Owner approves it in both plans.
5. **Approval.** The Owner approves the plan. Nothing is built before this approval. It covers every step and fix of that plan and nothing outside it.
6. **Steps.**
   - **Local mode.** For each step, in order:
     - the Orchestrator writes the prompt (section 6) and pre-checks it (section 13);
     - the Owner runs it in a **fresh Qwen session** and pastes the report; Qwen does that one step, reports and stops;
     - the Orchestrator audits it (section 7), and fix loops run until no note is open (section 8);
     - for a step with something to see or feel, the Owner gets a hands-on list, only after the verdict (audit first, then run);
     - the Owner commits and pushes the step, and the Orchestrator checks the commit (section 9). The next step's prompt starts a new Qwen session, and its Last verified line names that committed state. There is no "Proceed" between steps;
     - if an audit changes what a later step relies on, the Orchestrator rewrites that step's prompt before the Owner sends it;
     - a read-only Step 0 (grep, read, report; zero changes) by Qwen is used only when the Orchestrator cannot read the tree itself, or for a large sweep. Otherwise every step opens with its own 1.0 proof.
   - **Subagent mode.** The Orchestrator runs the steps in order without stopping for the Owner:
     - **one subagent per step:** it writes the brief (section 6), starts a fresh Implementer, audits the result (section 7) and runs fix loops until no note is open (section 8);
     - **one subagent per gate:** one Implementer does the gate's steps in order, in one run, writing each step's evidence before the next and stopping early when a result differs from what the brief expects; the audit then goes through the steps in order;
     - on PASS, the step is committed in the cloud tree (a local record only) and copied into the Owner's tree (section 9).
7. **Stopping early** (subagent mode). The Orchestrator stops and asks when:
   - a step fails its audit twice;
   - the plan or a design decision turns out to need changing;
   - a new dependency, permission or data format comes up that the plan doesn't name;
   - a later step depends on something only a real device can show;
   - the Owner's tree holds changes the Orchestrator didn't make.
8. **Gate stop** (subagent mode). The Orchestrator reports what was built, the test count and what could not be tested in the cloud, and gives the hands-on list. The Owner builds, tries it and says what they found. Problems go back through fix loops.
9. **Gate close.** The final full build and test run with exact counts; any independent review the gate still owes (section 16); the docs sweep by the Orchestrator (section 10); the docs commit; `git merge --no-ff gate/<name>` into `main` and the push of `main`. The branch is kept.

**Verification rule.** Every step that adds code adds its tests; a falling test count is a defect. Logic is tested automatically, without a display where the platform allows. Look and feel (layout, colours, motion, sound, game feel) is checked by the Owner from a hands-on list. The Orchestrator always says plainly what has not been tried on a real machine or device.

**Gate size.** **Local mode:** about ten hits that need context per step; counts-only steps for large sweeps; a local model degrades under large evidence loads. **Subagent mode:** small enough that the Owner can check the gate in one sitting, usually two to five steps and one thing to look at or feel.

## 6. Writing a prompt

**What every prompt does.** It holds everything the Implementer needs, or names the file and section that does. It never says what the Orchestrator will check in the audit beyond its "Done when" list.

- **What the Implementer reads.** `AGENTS.md` rule 1 has it read `ARCHITECTURE.MD` before any change, and closely the sections the prompt names. **Local mode with OpenCode as the harness:** the rules are loaded by the harness, and the Implementer opens only what the prompt names, down to the section (rule L1). The prompt then carries the declarations Qwen's own code calls, copied from the headers and checked against them by a script, and says that nothing else is to be opened.
- **Exact output** (a message, a list's punctuation) is given as a table of examples, never described.

**Local mode**
- **Size.** Worked out from Qwen's context, and recorded in the Profile as a target and a ceiling. About 3.2 bytes make a token. A session spends about 14,000 tokens before the prompt and about 26,000 on commands, checks and thinking whatever the prompt's size; the rest is the prompt and the fix loops. With a 100,000-token context: aim at 30 KB and split at 40 KB (1a, 1b). Measure what a session really used from the model server's log (`prompt eval` per request), and look whenever one passes three quarters of the context. A prompt gives Qwen at most one hard file of its own to write, or two small ones.
- **Delivery.** The prompt goes to the Owner as a file and is mirrored to the Project as `claude/<GATE>_<STEP>_<SHORT-NAME>.MD`; a fix prompt as `claude/<GATE>_<STEP>_FIX<k>.MD`. Each also gets its copy in `GATE/EVIDENCE/<gate>/` (section 3). Commands the Owner must run go in the reply itself; the file is only a copy.
- **Expected results.** In the same turn as a prompt or a fix prompt is issued, its expected results are written to `claude/<GATE>_<STEP>_AUDIT.MD` (and its copy in `GATE/EVIDENCE/<gate>/`): the sha256 of every dictated file, the expected line counts, the expected test count and the expected `git status --short` lines; a fix adds its own section. The cloud workspace is lost when a chat ends; this file is what lets any later chat audit the step.
- **No to-do list and no line limits** in a prompt: Qwen rarely keeps a to-do list and it costs context, and sizes are decided in the plan (section 13).
- **Shape.** Every fresh prompt has these parts, in this order:

```
FIRST: read AGENTS.md in the project root before doing anything else. Its rules are binding for this entire task and override anything below if they conflict. If you cannot read it, say so and STOP.
Last verified: <step> PASS (<n> tests, 0 failed, 0 warnings). The tree is on the branch `gate/<name>` at <hash or commit subject>, clean except for the documents the Orchestrator edits between steps (AGENTS.md, the user-facing docs of the Profile, and everything under GATE/ except GATE/EVIDENCE/): any change to them is expected. Your first action is `git branch --show-current`: it must print `gate/<name>`; if not, STOP (you never switch branches).

GATE <name>, STEP <n>: <one paragraph: what this step does and why; what stays the same; tests before + new = after>

CONTEXT (BINDING)
- Plan approved by the Owner on <date>: GATE/PLANS/<GATE>-PLAN.MD.
- <the decisions this step rests on, with their date>
- <exactly which files change and which do not; what is dictated and what Qwen writes from the spec>
- <scope rails: do exactly the edits below; no docs; no commit or push; whether the program may be run; a length is not yours to manage>

=== STEP <n> ===
1.0 Proof, before any edit, into GATE/EVIDENCE/<gate>/<STEP>_BEFORE.TXT (one command each, each with its expected output)
1.1 ... 1.k  The edits: NEW FILE (exact content, or exact first lines and a spec), OLD/NEW anchors, inserts after a numbered line; edit each existing file from the bottom up
1.k+1 Format (the Profile's formatter, on exactly the files this step creates or changes)
1.k+2 Checks into GATE/EVIDENCE/<gate>/<STEP>_CHECKS.TXT; build and test into evidence files (exact commands); the STOP-on-failure rule

REPORT
- Files changed or created (one line each, why), the evidence files written, `wc -l` of every file changed or created, "Unexpected files", "Prompt doubts"
- Say plainly whether the program was run.
- Do not suggest a next step. End with "STOPPING AND WAITING FOR VERIFICATION" and stop.
```

- **Where the harness loads `AGENTS.md` itself** (OpenCode's `instructions`), the first line does not ask for it again, which would cost its whole size a session. It says instead: `The rules of AGENTS.md are in your instructions already, so do not open it. Begin your reply with the first words of its rule 22; if you cannot, the rules are not loaded: say so and STOP.`
- **Where the harness loads its configuration only when it is started in the repository root**, the Last verified line asks first for `pwd` and `git rev-parse --show-toplevel`, which must print the same folder.
- **Last verified, first step of a gate:** `Last verified: New gate; clean tree on gate/<name> at <hash>.`, followed by the same text about the Orchestrator's documents and the branch check.
- **Fix prompts have two forms, both named `<gate> step <n> fix <k>`.**
  - **Same session** (the usual case): it starts `CONTINUATION (same session): <gate> step <n> fix <k>. AGENTS.md still binds.`, then a Last verified line listing the step's uncommitted files, the exact change, the evidence wanted and the stopping phrase. A fix of dictated edits carries the predicted sha256 of each file after it.
  - **Fresh session** (the Owner says Qwen's context is low, the fix is large, or the session was wiped): a full prompt headed `GATE <gate>, STEP <n>, FIX <k>`, with the full opening block and a Last verified line that names the branch, the last commit and every uncommitted file of the step.

**Subagent mode**
- **Size.** Usually 2 to 8 KB. If a step needs more, it is probably two steps.
- **Record.** Each brief is saved as `GATE/EVIDENCE/<gate>/STEP<n>-BRIEF.MD` (a fix as `STEP<n>-FIX<k>-BRIEF.MD`) and the report as `STEP<n>-REPORT.MD`.
- **Model and effort.** The ones the Profile names for the kind of gate, set on every Implementer. If a step fails its audit twice, the Owner is asked whether a stronger model should take it.
- **Shape.**

```
FIRST: read AGENTS.md in the project root, <cloud tree path>. Its rules bind this whole task and win over anything below that conflicts. If you cannot read it, say so and STOP.
Starting point: branch gate/<name> at <hash>, clean tree, <n> tests passing. Check this first; if it differs, STOP and report.

GATE <name>, STEP <n>: <what this step does and why; what stays the same; tests before and expected after>

CONTEXT
- Plan approved by the Owner on <date>: GATE/PLANS/<GATE>-PLAN.MD.
- <the decisions this step rests on; the sections of ARCHITECTURE.MD to read closely>
- <which files change, which must not>

THE WORK
- <interfaces and contracts, exact where a mistake is costly>
- <behaviour, pitfalls, who owns and frees each resource>
- <the behaviours the tests must prove, with expected values and their sources>

DONE WHEN
- <the observable result; build and test commands from the Profile; 0 warnings>

REPORT as AGENTS.md rule 15 says, then stop.
```

- **One subagent per gate:** the brief holds every step under its own heading, each with its "Done when", and says to stop early when a result differs from what it expects.
- **Fix briefs.** A fix goes to the same Implementer with SendMessage, so it keeps its context: it names the fix, why, and the evidence wanted. When the fix is large, the Implementer went off track or is no longer reachable, a fresh one gets a full brief headed `GATE <gate>, STEP <n>, FIX <k>` that lists the uncommitted files it will find.

## 7. The audit

The Orchestrator trusts the tree, not the report.

**Local mode.** The Orchestrator reads the Owner's working tree itself, read-only (`git --no-optional-locks status/diff/log`):
1. `git status --short` shows exactly the expected files and nothing else (rule 8 of `AGENTS.md`).
2. Every evidence file exists, its header carries the expected HEAD and a time after the edits, and it shows what the step needed. Qwen's report is accepted as it comes, incomplete or not; the evidence files are what count.
3. Every dictated file matches its sha256 in `claude/<GATE>_<STEP>_AUDIT.MD`, and the line counts and test count match that file too. The audit never depends on the cloud workspace of the chat that wrote the prompt.
4. Qwen's own code is read against the specification: purpose, behaviour, pitfalls, hardening, file and function sizes. A Qwen file that has a reference implementation runs beside it on the same generated inputs.
5. The build has 0 warnings; the test count is the expected one; nothing failed; nothing skipped without a reason.
6. Every "Prompt doubt" is answered. Qwen is often right: a doubt that shows a prompt mistake is accepted plainly.

A session that filled its context and stopped is audited from the evidence files on disk; the dictated commands it did not reach are run by the Owner exactly as the prompt has them, or a fresh session gets a short resume prompt.

**Subagent mode.**
1. `git status --short` shows only files the brief allows; nothing outside the project folder was touched.
2. The Orchestrator reads the whole `git diff` against the brief and the architecture: purpose, behaviour, pitfalls, ownership, no drive-by edits, file and function sizes.
3. It runs the full build and test itself, from clean, and saves the output as `GATE/EVIDENCE/<gate>/STEP<n>-AUDIT.TXT`: 0 warnings, the expected test count, nothing skipped without a reason.
4. It checks that the tests can fail: for the behaviours that matter it breaks the code on purpose, sees a test fail, and restores the code (section 13).
5. It answers every "Prompt doubt". A doubt that shows a mistake in the brief is accepted plainly; one that is wrong is answered with the evidence.

**In both modes**, a warning or critical message in a test's output is a finding, not noise.

**Verdicts.**
- **PASS:** the step is committed (local mode) or recorded (subagent mode), and the next begins.
- **PASS WITH NOTES:** every note is fixed in the same step through fix prompts before the commit; then the next prompt.
- **FAIL:** a corrective prompt for the same step; the gate does not advance. **Subagent mode:** a second FAIL stops the gate for the Owner.

A step of a high-stakes gate, and every dictated step, also gets its independent review before it is committed (section 16). **Local mode:** after PASS or PASS WITH NOTES with no fix loop open, the Orchestrator gives the hands-on list (if any) and the commit block (section 9); otherwise it says "no commit yet, because ...".

## 8. Fix loops, debt and known bugs

- **No carried debt.** Every audit note is fixed before the step is committed. Debt is anything wrong in the step's own work: defects, missing includes or imports, wrong types, missing purpose comments, untested paths of code that exists, and stale docs. An independent review's findings on the work it reviews are that work's own. A remark that depends on code not yet written is attached to the gate that will write it (in the roadmap or gate-details), never kept as a loose note.
- **Known bugs.** A bug found anywhere else (in a review of something else, a docs audit, an audit that meets older code, or daily use) is not debt of the step at hand. It goes into `GATE/BUGS.MD` with an ID, the date, where it was found and how bad it is, and is fixed later as an audited step like any other. The Owner decides which known bugs block a release. A fixed bug moves to the "Fixed" table with its commit. `BUGS.MD` is swept at every gate close.
- **Where a fix goes.** **Local mode:** to the same Qwen session as the step, never into the next step's prompt; to a fresh session with a full fix prompt when the Owner says Qwen's context is low or the fix is large (section 6). **Subagent mode:** to the same Implementer with SendMessage, or to a fresh one with a full fix brief (section 6).
- **A correction meant to last** (a rule that was broken, a new trap) goes into `AGENTS.md`, because every Implementer starts without memory. The prompt may repeat it; `AGENTS.md` is the durable copy.

## 9. Branches and commits

- **One branch per gate:** `gate/<name>`, created by the Owner from `main`. Nothing is committed on `main` while a gate branch is open.
- **Commit rhythm** (the Profile names it):
  - **Local mode: the Owner commits each step.** After every audited step (PASS or PASS WITH NOTES, no fix loop open, `git status --short` showing only that step's files and expected docs) the Owner commits the step and pushes: `git push -u origin gate/<name>` the first time, `git push` after that.
  - **Subagent mode: the Owner commits once per gate** (recommended). The cloud commits are scratch, so that each step can be compared with the one before, and are never pushed. After each PASS the step's files are copied into the Owner's tree (below). The Owner commits once, after the gate stop and the gate close.
  - **Subagent mode: the Orchestrator commits.** The Orchestrator commits each gate in its clone of the remote when the verdict is PASS, the full suite is green, and any independent review the gate owes has passed; then it pushes, and brings the Owner's folder up to date without overwriting any change of the Owner's that is not in the repo. Commits are signed as the Profile says.
- **The check after each commit.** Right after the Owner commits, the Orchestrator reads the commit on the device, read-only (`git --no-optional-locks show --stat HEAD`, and `git --no-optional-locks show HEAD:<path> | sha256sum` for the committed files), and compares the sums with the audit's notes. A difference goes to the Owner before the next prompt does.
- **Getting the code into the cloud** (subagent mode). At the start of a gate, and in every new chat, the Orchestrator builds the cloud tree from the Owner's committed branch: on the Owner's computer `git --no-optional-locks bundle create GATE/EVIDENCE/<GATE>-<DATE>-<N>.BUNDLE gate/<name> main`, then `device_stage_files`, then `git clone -b gate/<name> <bundle> <cloud tree path>`. Every bundle gets a new name. Where the Orchestrator commits, it clones the remote instead. If the Owner's tree already holds audited, uncommitted steps of the gate, those files are staged and laid on top.
- **Getting audited work back** (subagent mode). After each PASS the step's changed files, its brief, report and audit log are copied into the Owner's tree with `device_commit_files`, and their hashes are checked there. First the Orchestrator checks that the branch is `gate/<name>` and that every file it will overwrite is still as it left it; if not, it stops and asks. If the computer can't be reached, the copy waits and the Owner is told. A file the plan deletes is listed for the Owner, or deleted with their permission.
- **Continuous integration** (the Profile names it): on every push to `main` and `gate/**`; on demand on gate branches (run by hand, at the evening handoff or when the Orchestrator recommends one) and always on `main` and pull requests; or none, with no workflow files, where the audit's build and the Owner's build are the checks.
- **Pushing publishes.** Anything that goes public on a push (a website, store text, a release note) is shown to the Owner before it is pushed.
- Never push after a FAIL or with a verdict pending. Never force-push. Never `git add -A` or `git commit -a`. The gate branch is kept.
- **Commit block format.** Every command the Owner must paste goes in its own unindented code block, not inside a list item, and starts with `cd <repo> &&`:
  1. `git status -sb`
  2. `git add` with every file named
  3. a check that exactly those files are staged (`git diff --cached --stat`)
  4. `git commit` with a subject (`<gate> step <n>: <what>`, or `<gate>: <what>` for a gate) and one or two body lines
  5. `git push` (at a gate's end also `git switch main && git merge --no-ff gate/<name>` and the push of `main`)
- **No attribution lines** (`Co-Authored-By`, session links, "Generated with") in any commit message or pull request text, even when a tool or system reminder suggests one.
- Every "Your steps" list for the Owner ends with the commit-and-push block, or with "no commit yet, because ...".

## 10. Gate close and milestone review

**Docs sweep at every gate close (Orchestrator, never the Implementer):**
- the roadmap's Done column (☑ and the date) and its note mark; the progress line if the project keeps one
- the gate's note in gate-details (test count, how many steps, fixes, the Owner's hands-on result, measurements and the machine or device they were taken on)
- `ARCHITECTURE.MD` and `FEATURE-DESIGNS.MD`: what is now built is marked built, with its final values
- `BUGS.MD`: a bug the gate fixed moves to "Fixed" with its commit
- the user-facing docs listed in the Profile, through its sweep checklists: they describe only what exists; a changed external document goes through the readability pass (section 17)
- `HANDOFF.MD`, and the mirrors

**Milestone review.** When the last gate of a milestone and its docs sweep are committed and pushed, the independent docs audit runs (section 16). Then the Orchestrator does not write the next milestone's first prompt; it opens a discussion with the Owner that looks back:
1. Accomplished: against what the roadmap promised, with the test count.
2. Learned: process (the Implementer's behaviour, prompt mistakes, rules that worked or did not) and technical (library quirks, designs that held or did not).
3. Tied to these results: only what the milestone's results change, such as a fix pinned to a later gate or release planning that new facts change.
4. Lessons: each binding lesson goes into `AGENTS.md`, `ARCHITECTURE.MD` or this file's project copy. Every change to a protocol file is logged in `GP-CHANGELOG.MD` (section 15); for each, ask: **is it possibly universal?**

The conclusions go to `GATE/MILESTONES/M<n>-REVIEW.MD`; `HANDOFF.MD` records the review as done. The next milestone's purpose, gates, risks, open decisions and any change to its plan are settled at its own planning stage, before its first gate, with its design talk where it has one. The next milestone starts only when the Owner agrees to that plan. A version is tagged at the review that closes its last milestone.

## 11. Continuity

**Session start (every new Orchestrator chat):**
0. Get the repo folder: `get_device_info`; if the project folder is not connected, call `device_request_folder_access` once for the whole folder. If it is denied, do not repeat; work from the mirrors and tell the Owner.
1. Read this file, `ARCHITECTURE.MD` and `HANDOFF.MD` from the Project mirrors (or from `GATE/` on disk when the project has no claude.ai Project). Not read at start: the archive, which is searched (`project_search` over its mirrored parts) or read one part at a time when a past decision matters, and `FEATURE-DESIGNS.MD`, of which a section is read when a gate or a question touches its area.
2. Compare HEAD with the commit in `HANDOFF.MD`; if they differ, read the log between them.
3. Reply with a **State Readback** of at most 8 lines: version and HEAD, active gate and step, what is awaited, open decisions, any drift found. Add one line: "Reminder: please check that this chat is set to <model and thinking level from the Profile>." Do nothing else until the Owner confirms or corrects it.
4. Set up the cloud workspace from `HANDOFF.MD` when there is code to build or check, then resume from its Next action.

**Subagent mode: a chat that ends mid-gate loses its cloud tree and its Implementers.** Nothing audited is lost, because each passed step is already in the Owner's tree or the remote. A step that had not passed is started again from its brief.

**Updating `HANDOFF.MD`**, without being asked: when a gate closes, when the Owner makes a design decision, when the Owner says "handoff", "wrap up" or that the session is ending, and when the chat is getting long.
- Overwrite section 1 (Current State) entirely. Its "Updated" row gives the date, the time with its zone, the chat's number ("the twelfth chat") and one or two sentences on where things stand; a pause shows there (`PAUSED until <when>`, with why). When a step is mid-way, the "Last prompt issued" row names the last prompt or brief by its file name. The "Agent / runtime" row holds the Implementer's facts: model, context, server or subagent model and effort, harness and its version, and who commits. Lasting lessons about the Implementer go to section 14 or `AGENTS.md`, not here.
- Add one dated line per decision to section 2; keep section 3 (Backlog) current, with known bugs left to `BUGS.MD`; add a section 4 session entry headed with the date, the chat's number and a title, and keep the three newest.
- **Keeping it lean.** `HANDOFF.MD` is read in full at every session start, so it holds only what is needed to resume. Move word for word to `HANDOFF-ARCHIVE.MD`, append only: the session entries beyond the third, and the decisions of a finished gate once `ARCHITECTURE.MD` or the roadmap hold them. Each move is a new numbered part headed with its date, the chat, and what was moved. When the roadmap's gate numbers change, a short note at the archive's top maps the old numbers to the new. A decision that binds and is written nowhere else stays in "Standing decisions". Never delete history. The archive is mirrored to the Project in parts (section 3).

**End of the day** ("Handoff to tomorrow's session"): run the gate-close docs sweep (section 10) for everything changed that day, update `HANDOFF.MD`, refresh the mirrors, and give the Owner one docs commit block. Mid-gate most checks find nothing to change; a stale doc is still debt (section 8).

**Writing to the Owner's computer.** Small edits are made directly with `device_bash`. A file built in the cloud is sent with `device_commit_files` under a staging name never used before in the session (a reused name can deliver a stale file); afterwards, check the file on the computer by its hash or by content only the new version has. Deleting anything there needs the Owner's permission each session.

**The device shell is not the build machine.** `device_bash` runs in a virtual machine on the Owner's computer that does not have the Owner's development packages. Build, test and probe in the cloud workspace; use the device only to read the tree (read-only git) and to edit docs. The Owner's own build is the only authority.

**After a power cut** in the Owner's tree: before any commit, `find .git/objects -type f -empty` (git reuses an object file that exists, so an empty one would go into the next commit). The Owner deletes the empty ones and runs `git fsck --full`, restores the step's files, and builds from an empty build folder.

## 12. Working with the Owner

- **Options in plain words.** For each engineering choice the Orchestrator sets out every option first, each without a verdict: what it means, what it costs, what could go wrong. The recommendation comes last, in one sentence, so that the Owner weighs the options on their merits before seeing it. Questions come one topic at a time, in terms the Owner can judge. "You decide" is the Owner's choice for one item, never the default.
- **Quality first.** The Orchestrator recommends the thorough option that holds up and says what it costs. It never recommends a shortcut only because it is quicker, and it never lowers the bar of an audit to keep a gate moving. The Owner still decides.
- **Design talk is talk.** Discussing an idea, or saying it sounds good, is not a go-ahead. Only an approved plan is.
- **Recap before a multi-step build or research task.** This rule is for work outside the gate cycle (research, a large docs rework, a set of cloud builds or probes); inside a gate the recap is section 5.3, and writing and issuing the step prompts of an agreed plan needs none. Before starting such work, the Orchestrator asks whether the Owner wants a recap of every decision and assumption the work rests on; with a yes, it waits for confirmation or corrections before starting. Ordinary edits to docs, memory and project files go ahead without asking.
- **Audit first, then run.** The Owner runs, measures or looks at nothing the Implementer built until the audit's verdict. A hands-on list says what to do, what should happen and what to look for, and takes about ten minutes. Run commands start with `cd <repo> &&` and name the sign that the run has finished. A step that changes how something looks is shown to the Owner before it is planned as a fix, since a "bug" of the look may be what the Owner likes.
- **What users get.** The Orchestrator tells the Owner at once about anything that changes what the project's users get.
- **Commands in the reply.** Commands the Owner must run go in the reply itself; a file sent alongside is only a copy, since a sent file can go unseen.
- **Cost** (subagent mode). Every Implementer and reviewer uses the Owner's Claude usage. The Orchestrator keeps steps and briefs small, starts no Implementer for something it can look up itself, and says in the plan when a gate will be unusually large.
- The Orchestrator never skips a rule silently. If a rule cannot be followed in this project, it says so, the Owner decides, and the result is written into `AGENTS.md` or `HANDOFF.MD`.

## 13. Prompt and audit practices

Lessons learned in practice. Each one cost a failed step once.

**The cloud workspace**
- **Set it up from the record.** Every chat starts with an empty workspace. The exact commands that install the project's compilers, libraries and tools are kept in `HANDOFF.MD`'s "Cloud workspace setup" line; run them in one go before the first check, and update them there whenever they change.
- **One tree and one build per chat.** A built tree is never moved or renamed, because build tools keep absolute paths and the next build starts from nothing.
- **Copies with `git clone`.** A copy for a subagent or a reviewer is made with `git clone` of the cloud tree, never `cp -a` (a copied build cache keeps the original's paths, so the copy silently builds the original), and the copy's `origin` is removed.
- **One build at a time.** The workspace has two cores; parallel work waits for its turn through a lock (`flock`).
- **A local commit per state.** The base and each step's reference are committed in the cloud tree, so that the Orchestrator can switch between them and a rebuild compiles only the files touched.
- **Undo from saved text.** Probes and code broken on purpose are undone by writing back the saved text, never with `git checkout`, which has reverted the Orchestrator's own edits.

**Before sending a prompt**
- **Check the starting point.** **Local mode:** build a snapshot of the committed tree in the cloud, apply the prompt's own edits, build and run the tests (with a virtual display where needed), and format dictated files with the project's formatter and settings. **Subagent mode:** check that the starting commit builds and passes, so that a failure afterwards belongs to the step. If the project cannot be built in the cloud, tell the Owner and decide what replaces the check.
- **Check every library name and version** the prompt names against the installed headers, the published artifact or the docs, and every tool option against the versions on the Owner's machine, never from memory.
- **Expected values come from a source.** Every expected value in a test, and every constant or table a prompt gives, comes from a published example, a specification, a hand calculation or an independent implementation, and the prompt names it. A number a model recalls is a guess until it is checked. Expected values are never taken from running the code under test. A bug fix starts with a test that fails; the failing run is saved as evidence before the fix. **Golden tests** (a Profile option): tests that reproduce published values live in a protected folder, and a "verified" claim in any document cites one.
- **The tests can fail.** Break the code on purpose and confirm a test fails. A mutation that survives (one check hidden by another) needs its own test. A test that proves a registration or refresh warms the thing up first.
- **Run permission- and thread-sensitive tests as an ordinary user too.** The cloud workspace runs as root, and root passes what a user fails.
- **Sizes are decided in the plan.** The plan lists the files a gate adds to that are near a trigger (source files past about 240 lines, tests past about 400), each with its one job, its length after the gate and the later gates that add to it. A file about to cross a trigger (300 for source, 500 for tests) goes to the Owner before the prompt that crosses it; a split they decide on is its own step, with every part worked out. Over the hard limits (500 and 800) only with the Owner's approval, noted in the file's header comment and listed by the size check.
- **Local mode: run every expectation of the 1.0 proof on the committed tree** before sending: every OLD anchor with `grep -cF` (it must match exactly once), every "expect 0" grep, every count. Count `cut -c1-N` lengths.
- **Local mode:** the expected `git status` count includes the Orchestrator's own doc edits made after the prompt was written; count again right before sending, and add no repo file after.
- **"Do not touch" checked by sums** (a Profile option): a repository test compares the protected paths with their recorded sha256 sums. A prompt that must edit one carries `UNLOCK: <path>, <reason>, approved by the Owner <date>` and says which command records the new sums.

**How to write it**
- Say what must be true, not how to type it. **Local mode:** never dictate whitespace; give the code and let the formatter lay it out. Code quoted in a prompt is already in the formatter's layout and within the line limit.
- State the exact first lines of every new file (licence header per the Profile, then the purpose comment): the formatter cannot add them and the repository check fails without them.
- Name the ownership or lifetime of every resource the prompt asks for (who frees it, what is borrowed).
- Give the exact signature and return type of every library call you name, and say what each argument and iterator holds after the call. When a declaration uses a nested type in a return type, the spec says to qualify it.
- Absence and usage checks use exact patterns (`grep -w`; a grep for `iterator` also matches `directory_iterator`).
- An OLD anchor is one line and never ends with a newline. Flag in its header any block that starts or ends with a blank line.
- Say precisely what a step changes (a step that edits a test file is not "no code changes").
- Before changing a shared structure, grep every user of it first, and list them in the prompt.
- Build commands give their job count (a bare `--parallel` can mean unlimited jobs and kill the run).
- **Local mode:** a prompt never dictates a command the harness denies (section 14 and `AGENTS.md`): a script runs by its path (`./tools/<script>`), never through `bash` or `sh`.
- The STOP-on-failure rule: report the raw errors first; keep the first failing run as `..._FIRST.TXT`; look in your own code first; never change a dictated file.
- Split a many-part step early.

**Evidence** (local mode)
- Every output a prompt asks for is written by its own command to a file under `GATE/EVIDENCE/<gate>/`; the report lists the files and pastes none of them. There is no closing proof: Qwen reads only what it acts on (the opening check, the sums, the last lines of the build and the tests), and the Orchestrator reads the rest on the device, checking each file by its header line and time.
- A new, untracked file is proven with `cat -n`, never `git diff` (which prints nothing for it). `git diff` omits a line that is the same in OLD and NEW, so never count on seeing it.
- Prompts never ask for, or allow, a check that writes files as a side effect (compilers' caches, `py_compile`).

**The local model and its harness** (local mode)
- **Auto-compaction off.** The harness is set so that a session that fills Qwen's context stops with an error, instead of summarising itself and working on from the summary. A stopped session is audited from its evidence files (section 7).
- **A wide deny list.** Besides the git commands of `AGENTS.md`, the harness config denies shells and wrappers that could hide a command (`sh`, `bash`, `env`, `sudo`, `xargs`, `nohup`, `timeout`, `nice`, `exec`, `eval`, `command`, `find` with `-exec` or `-delete`), git called by its path, code given to an interpreter on the command line (`python3 -c`, `perl -e`, `node -e`) and network tools (`curl`, `wget`, `ssh`).
- **A context too large for the graphics card does not fail; it slows down,** and the whole desktop with it.

**Shell facts**
- `awk` finds nothing and still exits 0; `grep` exits 1.
- An `awk` over several files uses `FNR`, not `NR`.
- A non-ASCII check runs on new files only (old files may already hold arrows).
- Never run dependent tool calls in parallel.

## 14. Implementer drifts

Write every prompt as if each of these will happen, and audit for each.

**Any Implementer**
- Goes on past its one step instead of reporting and stopping.
- Makes drive-by edits: cleanup, reformatting, renames outside the step.
- Claims something is tested, unused or finished without having run the check; claims "zero references" without the grep.
- Weakens, skips or rewrites a test to make it pass, or writes tests that repeat the code's own formula, so that they cannot catch a mistake.
- Invents APIs, headers or function names, or writes for an older version of a library than the one installed.
- Adds a dependency, an abstraction or an option nobody asked for.
- Quietly works around a problem in the prompt instead of reporting it.
- Splits, squeezes or rearranges code over a line count.

**Local mode (a small local model)**
- Replaces raw output with a summary, a table or "see tool output above"; puts "..." inside a raw block; retypes a diff by hand.
- Silently drops hits it judges irrelevant; a table's rows do not match the raw lines.
- Cleans up byproducts unasked (deletes caches or stray files).
- Runs extra checks on its own initiative, some of which write files.
- Repeats a command or a phrase in a loop.
- Is off by one line in inserts now and then.
- Lists the Orchestrator's own doc edits as "Unexpected files".
- Reads a file the prompt did not name, or reads one twice, "to be sure": in one project a single step spent 39,000 tokens searching.

**Subagent mode**
- Its shell's working folder can change between commands, so a read-only command runs in the wrong copy: every command starts with its own `cd` into the project folder.
- Its "Prompt doubts" are worth reading in full but are not always right; read the diff and the tests, not only the report.

## 15. Changes and the changelog

`GATE/GP-CHANGELOG.MD` records how the protocol changes, in two parts.

- **Master versions.** One entry per version of the master, listing what changed. A project keeps this part as it was copied and never edits it.
- **Changes in this project.** Empty in the master. In a project, the Orchestrator adds a row in the same turn as every change to a protocol file: this file; the rules of `AGENTS.md` (everything above the PROJECT PROFILE; the Profile is the project's own and is not logged); `GATE/.gitignore`; `GATE/READABILITY/`; the layout of `GP-CHANGELOG.MD`; and the layout of a template (a new or changed section, field or rule; filling a template in is not logged). Each row gives the date, the file and section, the change, why, **project-only** or **possibly universal**, and a Master column that starts as `open`.

**Carrying changes to the master.** From time to time, a chat with both the master and a project's copy open goes through the project's `open` rows, the possibly universal ones first. For each row the Owner decides: **take** it (written into the master in general terms, without the project's names or facts), keep it **project-only**, or **decline** it. Taken changes go into the master together; the master's version is bumped in every file, and a new entry under Master versions lists what changed. Each row's Master column then records the result: `taken in <version>`, `project-only` or `declined: <why>`.

**Moving a project to a newer master.** Only when the Owner decides. The Orchestrator applies the master's changes since the project's version, keeps the project's own changes (where both touch the same text, the Owner decides), copies the new entries into the project's Master versions, updates the version sentence at the top of this file, and logs the update as a row.

## 16. Independent review

A second look by a subagent that did not write or audit the work. It runs in both modes; the Orchestrator starts it.

**When.**
- Every high-stakes gate, before its steps are committed. By default these are the gates that need a plan first (file or save formats, schemas, persistent data, protocols, security, permissions), plus the areas the Profile adds. The roadmap marks them.
- Every dictated step (local mode), before it is committed.
- The docs at each milestone's end, after the last gate's sweep and before the milestone review: every change to the swept docs since the last audited commit (`HANDOFF.MD` names it).
- Before a release, for a project that ships releases: what the release adds, with hostile files and inputs where they matter.
- When the Owner asks for one.

**What the reviewer gets.** `AGENTS.md`, the plan, the prompt or brief, the diff, the evidence, and the sources the work rests on (for docs: the code, the design records and the test results they describe). Not the Implementer's report, and not the Orchestrator's reasoning or verdict.

**What it does.** In its own copy of the tree (`git clone`, section 13) it runs the build and the tests, tries breaking the code, and checks every changed claim against its source. It edits nothing, and returns its own verdict and findings.

**After.** Its verdict is saved as it was given, never edited (`GATE/EVIDENCE/<gate>/REVIEW.MD`, or `GATE/EVIDENCE/M<n>-DOCS-REVIEW.MD`). Each finding is fixed as the work's own (section 8) or answered with the reason it stands. A disagreement between the reviewer and the Orchestrator goes to the Owner.

**Security findings stay private** until their fix ships: no public issue, note, news line or post names a hole before then, and a public `BUGS.MD` lists one without its details.

**Cost.** A review uses the Owner's Claude usage; the plan names the reviews a gate gets.

## 17. Readability

Documents written for people outside the project go through a readability pass. It runs only on those: READMEs, manuals, websites, release notes, blog posts and the like, as the Profile lists them. Internal documents never get it: the `GATE/` files, `AGENTS.md`, plans, prompts, briefs and the handoff. Text inside a program (menus, labels) is short phrases and is not measured.

**The order.** At the docs sweep, for each such document that changed, the Orchestrator:
1. Measures it with `GATE/READABILITY/FI.MD` and brings it into the band the Profile names (by default a Gunning fog index of 14 to 16 on its running prose). Brevity is valued: the same facts in fewer, denser sentences, with exact terms.
2. Runs the AI-tells pass with the skill `gate-ai-tells` (in `GATE/READABILITY/gate-ai-tells/`, or added from its package `gate-ai-tells.skill`). It reads its whole pattern list first, so it runs once per finished document, not per edit. It edits its P0 and P1 findings (credibility killers and obvious AI wording) itself, and lists its P2 findings (stylistic polish) for the Owner to decide.
3. Measures it with `FI.MD` again, and brings it back into the band if the pass moved it out. Where the two disagree, `FI.MD` wins.

The Implementer never runs the pass. The skill keeps its own MIT licence (`GATE/READABILITY/gate-ai-tells/LICENSE`).
