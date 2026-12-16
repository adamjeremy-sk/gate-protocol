# Gate Protocol

**Master version 1.1.0.** The Gate Protocol is a way of building software in small, audited steps, with one person in charge and two AI roles. The Orchestrator (Claude) plans the work with the Owner, writes one self-contained prompt per step and audits each result against the disk; the Implementer (Qwen, a local model) carries out exactly one step and stops. Every step ends with raw evidence and a verdict before the next begins, nothing is carried forward as debt, and the Owner builds, checks and commits everything. It suits any kind of project, from a game to an engineering tool, from the first day.
**In a project copy**, replace the sentence **Master version <x>.** at the start of the paragraph above with `Gate Protocol, copied from master <version> on <date>.` (the rest of the paragraph stays), and log every change to the protocol files in `gate/GP-CHANGELOG.md` (section 15).

**Who reads this.** Claude, the Orchestrator, reads it first in every new chat of a project that uses it. Qwen never reads it: Qwen's rules are the project's `AGENTS.md`, in the root. Prompts and `AGENTS.md` never quote this file.

**Contents.** 1 Roles · 2 Words · 3 Files · 4 Starting a project · 5 The life of a gate · 6 Writing a step prompt · 7 The audit · 8 Fix loops and debt · 9 Branches and commits · 10 Gate close and milestone review · 11 Continuity · 12 Working with the Owner · 13 Prompt and audit practices · 14 Qwen's known drifts · 15 Changes and the changelog

---

## 1. Roles

- **Owner.** The person in charge, named in the Project Profile. Decides, builds, runs the tests and the hands-on checks, commits and pushes. Only the Owner sends a prompt to Qwen. Every engineering choice is the Owner's to make with the Orchestrator, never made for them.
- **Orchestrator (Claude, in the project's claude.ai Project).** Talks design through with the Owner, writes `ARCHITECTURE.md`, the roadmap and the plans, writes one self-contained prompt per step, audits Qwen's report against the disk, gives the verdict, and keeps the docs in `gate/`, `AGENTS.md` and the user-facing docs. It never writes project code into the working tree. It may build and test copies in its own cloud workspace to check dictated code; it never builds or tests in the Owner's tree. It commits only when the Owner explicitly asks, and then only docs.
- **Implementer (Qwen).** A local model, run through the harness named in the Project Profile. Qwen is the only coding agent. It does exactly one step per turn under `AGENTS.md`, has no memory between sessions, and ends every turn with "STOPPING AND WAITING FOR VERIFICATION".

**Division of the code.** The Orchestrator dictates, as exact files, the parts where a mistake is costly: interfaces and headers (the public API, contracts, ownership), the tests, and delicate wiring. Qwen writes the implementations from a written specification: each file's purpose, how it works, its pitfalls and its hardening. The audit is then a code review against the specification, the tests and the Owner's build. Qwen's share widens step by step, judged as the project goes.

**Pace.** The Orchestrator never waits on Qwen. When the Owner pastes a report, the Orchestrator audits it and in the same reply gives the verdict and the next prompt or fix. It stops for the Owner only at design decisions, recaps and milestone reviews.

## 2. Words

- **Milestone.** A group of gates (M0, M1, ...) that ends with a review. Versions follow milestones.
- **Gate.** One row of the roadmap (for example M2.4). It has its own branch `gate/<name>`, a design talk where needed, a plan, its steps and a gate close.
- **Step.** One prompt, one Qwen turn, one audit, one commit. Steps are named by number and letter (1a, 1b, 6d0).
- **Fix.** A correction inside a step after an audit note or a FAIL, named `<gate> step <n> fix <k>`. A step's fixes are committed with the step.
- **Evidence.** Raw command output. Long output is written by the command itself to `gate/evidence/<gate>/<name>.txt`.
- **Verdict.** PASS, PASS WITH NOTES or FAIL (section 7).
- **Last verified line.** The second line of every prompt: the branch, the clean-tree commit and any files expected to be modified.
- **Project Profile.** The filled-in last section of the project's `AGENTS.md`: commands, layout, traps and the rest of what differs between projects.

## 3. Files

```
<project>/
  AGENTS.md              Qwen's rules and the Project Profile (stays in the root: the harness loads it from there)
  README.md              user-facing; swept at gate ends
  gate/
    GATE_PROTOCOL.md     this file, the project's copy
    GP-CHANGELOG.md      the master's versions and this project's changes to the protocol files
    ARCHITECTURE.md      the map: decisions, invariants, layers, "Do not touch"
    HANDOFF.md           where things stand; read at every session start
    handoff-archive.md   older handoff content, append only; searched, not read at start
    roadmap.md           milestones, gates, the Done column
    gate-details.md      the longer description of a gate and the notes of the Done column
    ideas.md             parked ideas, with date and reason
    .gitignore           keeps evidence/ out of git
    milestones/          one review per milestone: M<n>-review.md
    plans/               a gate's plan and design notes, when it needs them
    evidence/            git-ignored (by gate/.gitignore); written only by commands
```

- **Required in every project:** `AGENTS.md`, `GP-CHANGELOG.md`, `ARCHITECTURE.md`, `HANDOFF.md`, `handoff-archive.md`, `roadmap.md` with `gate-details.md`, the milestone reviews and `ideas.md`. User-facing docs (README, manual, credits, reference pages) are listed in the Profile and swept at every gate close. The weighted progress bar of the roadmap is optional.
- **Sizes.** `HANDOFF.md` aims at 15 KB and never passes 25 KB; check `wc -c` before every handoff. No line of `roadmap.md` or `gate-details.md` has more than 60 words (`awk 'NF > 60'` prints nothing). Anything over 5 KB the Owner must copy goes to the Owner as a file.
- **Mirrors.** The project's claude.ai Project holds a copy of every file in `gate/` and of `AGENTS.md` (as `claude/<name>`), so every new chat can read them. The repo is authoritative. Whenever the Orchestrator changes one of these files it overwrites the mirror in the same turn. A file too large for one Project write (about 50 KB) is mirrored in parts `<name>_P1.md`, `_P2.md`, ..., cut at section boundaries; a part nearing 40 KB gives a section to a new part. Superseded drafts are deleted from the Project.
- **Where decisions live.** Product, stack and rails: `ARCHITECTURE.md`. Qwen's rules: `AGENTS.md`. Process: this file. Gates: the roadmap and gate-details. The active gate's decisions and standing decisions with no other home: `HANDOFF.md`. Parked work: `ideas.md`. A decision that binds is never left only in a chat or the archive.

## 4. Starting a project

**Initializing.** The Owner copies the contents of the master's `project-root/` folder into the project's root, keeping any file that is already there:

```
cp -rn /path/to/gate-protocol/project-root/. .
```

Then the Owner tells Claude: "Read gate/GATE_PROTOCOL.md and initialize the project." Claude then:
1. Reads this file from disk (the project has no Project mirrors yet).
2. Checks the layout: `AGENTS.md` in the root, and in `gate/` this file, `GP-CHANGELOG.md`, the templates, `milestones/` and `.gitignore`. It reports anything missing. If the project already had an `AGENTS.md`, a `README.md` or anything in `gate/`, the copy kept the old file: Claude says so and asks the Owner what to do.
3. Replaces the sentence **Master version <x>.** at the top of this copy with `Gate Protocol, copied from master <version> on <date>.`; the rest of the introduction stays.
4. Starts Phase 1.

**Phase 1, inception (Owner and Orchestrator; no Qwen yet).** Design talks, one topic at a time (section 12), through this checklist:

1. Purpose and audience: what it is, who it is for, what "done" looks like.
2. Scope and non-goals: what it will never do; good ideas out of scope go to `ideas.md`.
3. Platform and stack: language, engine or framework, versions on the Owner's machine; the rule that a new dependency needs the Owner's decision.
4. Invariants: the hard rails every step must keep.
5. Architecture: the parts, the layers, what may talk to what.
6. Data and file formats: everything that persists or crosses a boundary. Formats are planned first, never improvised.
7. Verification: what gets automated tests, what the Owner checks by hand.
8. Milestones and versions: the order of work, and the points where the Owner starts using the thing for real (dogfood markers, a first playable build).
9. The Project Profile: commands, layout, "Do not touch", traps, licence headers, Qwen's model and context size, the harness.

Then the recap of every decision (section 12); the Owner confirms or corrects. Then the Orchestrator fills in the templates where they lie and deletes the template comment at the top of each: `AGENTS.md` and its Profile, `ARCHITECTURE.md`, `roadmap.md`, `gate-details.md`, the first `HANDOFF.md`, and the project name in `ideas.md` and `handoff-archive.md`. `milestones/M-review-template.md` stays as it is; each review is a copy of it. `GP-CHANGELOG.md` and `.gitignore` stay as they are. If the project has a claude.ai Project, it mirrors the `gate/` files and `AGENTS.md` into it (section 3). The Owner commits them. No prompt goes to Qwen before `ARCHITECTURE.md` and `AGENTS.md` are committed.

**Phase 2, M0 Foundation (ordinary gates with Qwen).** A skeleton that builds and runs; the test setup with one trivial test; repository checks that run as tests (licence headers, purpose comments, file sizes, formatting); continuous integration on every push to `main` and `gate/**`. Then the first milestone review (section 10).

## 5. The life of a gate

1. **Branch.** The Owner creates `gate/<name>` from `main`. Nothing is committed on `main` while a gate branch is open; the docs commit at the end of a day goes on the branch.
2. **Design talk.** Any open design question is talked through first, one topic at a time. It is required (the roadmap marks the gate "Plan first") when a step touches a file format, a schema, the project file, persistent data, a protocol, or anything security- or permission-related.
3. **Recap.** Once the design topics are done, the Orchestrator lists every decision and waits for the Owner's confirmation before writing the plan or any prompt. This is the recap of the gate cycle: writing and issuing the step prompts of an agreed plan needs no further recap.
4. **Plan.** The steps, what each delivers and the test count after each, in `gate/plans/<gate>-plan.md` or in gate-details when short. A deletion is always its own step.
5. **Steps.** For each step, in order:
   - The Orchestrator writes the prompt (section 6) and pre-checks it (section 13).
   - The Owner runs it in a **fresh Qwen session** and pastes the report. Qwen does that one step, reports and stops.
   - The Orchestrator audits against the disk and gives the verdict (section 7).
   - Fix loops run until no note is open (section 8).
   - For a step with something to see or feel, the Owner gets a hands-on list, only after the verdict (audit first, then run).
   - The Owner commits and pushes the step (section 9). The next step's prompt starts a new Qwen session, and its Last verified line names that committed state. There is no "Proceed" between steps.
   - If an audit changes what a later step relies on, the Orchestrator rewrites that step's prompt before the Owner sends it.
   - A read-only Step 0 (grep, read, report; zero changes) by Qwen is used only when the Orchestrator cannot read the tree itself, or for a large sweep. Otherwise every step opens with its own 1.0 proof.
6. **Gate close.** The final full build and test run with exact counts; the docs sweep by the Orchestrator (section 10); the docs commit; `git merge --no-ff gate/<name>` into `main` and the push of `main`. The branch is kept.

**Verification rule.** Every step that adds code adds its tests; a falling test count is a defect. Logic is tested automatically, without a display where the platform allows. Look and feel (layout, colours, motion, sound, game feel) is checked by the Owner from a hands-on list.

**Gate size.** Keep gates and steps small: about ten hits that need context per step; counts-only steps for large sweeps. A local model degrades under large evidence loads.

## 6. Writing a step prompt

- **Size.** The Profile gives a target and a ceiling, set from Qwen's context size (for example 25 KB and 35 KB with a 131k-token context). A step that would pass the ceiling is split (1a, 1b). A prompt may pass the ceiling only when the step cannot be split sensibly; say so to the Owner.
- **Delivery.** The prompt goes to the Owner as a file and is mirrored to the Project as `claude/<gate>_<step>_<short-name>.md`; a fix prompt as `claude/<gate>_<step>_fix<k>.md`.
- **Expected results.** In the same turn as a prompt or a fix prompt is issued, its expected results are written to `claude/<gate>_<step>_audit.md` (in `gate/plans/` when the project has no claude.ai Project): the sha256 of every dictated file, the expected line counts, the expected test count and the expected `git status --short` lines; a fix adds its own section. The cloud workspace, with its trees and scripts, is lost when a chat ends; this file is what lets any later chat audit the step.
- **Shape.** Every fresh prompt has these parts, in this order:

```
FIRST: read AGENTS.md in the project root before doing anything else. Its rules are binding for this entire task and override anything below if they conflict. If you cannot read it, say so and STOP.
Last verified: <step> PASS (<n> tests, 0 failed, 0 warnings). The tree is on the branch `gate/<name>` at <hash or commit subject>, clean except for the documents the Orchestrator edits between steps (AGENTS.md, README.md, everything under gate/ except gate/evidence/, and the user-facing docs of the Profile): any change to them is expected. Your first action is `git branch --show-current`: it must print `gate/<name>`; if not, STOP (you never switch branches).

GATE <name>, STEP <n>: <one paragraph: what this step does and why; what stays the same; tests before + new = after>

CONTEXT (BINDING)
- Plan approved by the Owner on <date>: <plan file or gate-details>.
- <the decisions this step rests on, with their date>
- <exactly which files change and which do not; what is dictated and what Qwen writes from the spec>
- <scope rails: do exactly the edits below; no docs; no commit or push; whether the program may be run>

=== STEP <n> ===
1.0 Proof, before any edit (raw output; one command each, each with its expected output)
1.1 ... 1.k  The edits: NEW FILE (exact content, or exact first lines and a spec), OLD/NEW anchors, inserts after a numbered line; edit each existing file from the bottom up
1.k+1 Format (the Profile's formatter, on exactly the files this step creates or changes)
1.k+2 Build and test into evidence files (exact commands); the STOP-on-failure rule
1.k+3 The proof (a FILE): one dictated command

STEP <n> EVIDENCE
- E1 (FILE) ..., E2 (raw) every command of 1.0 with its output, E3 (raw) `git status --short` with the expected lines, `tail -n 3` of each evidence file, the test summary and warning count, E4 (raw) hashes of the dictated files

REPORT
- Files changed or created (one line each, why), commands run with results, the evidence, `wc -l` of every file changed or created, "Unexpected files", "Prompt doubts"
- Say plainly whether the program was run.
- Do not suggest a next step. End with "STOPPING AND WAITING FOR VERIFICATION" and stop.
```

- **Last verified, first step of a gate:** `Last verified: New gate; clean tree on gate/<name> at <hash>.`, followed by the same text about the Orchestrator's documents and the branch check.
- **Fix prompts have two forms, both named `<gate> step <n> fix <k>`.**
  - **Same session** (the usual case): it starts `CONTINUATION (same session): <gate> step <n> fix <k>. AGENTS.md still binds.`, then a Last verified line listing the step's uncommitted files, the exact change, the raw evidence wanted and the stopping phrase.
  - **Fresh session** (the Owner says Qwen's context is low, the fix is large, or the session was wiped): a full prompt headed `GATE <gate>, STEP <n>, FIX <k>`, with the full opening block and a Last verified line that names the branch, the last commit and every uncommitted file of the step.
- **Never** say in a prompt what the Orchestrator will check in the audit.

## 7. The audit

The Orchestrator reads the working tree itself, read-only (`git --no-optional-locks status/diff/log`), and trusts the disk over the report.

1. `git status --short` shows exactly the expected files and nothing else (rule 8 of `AGENTS.md`).
2. Every evidence file exists, its header carries the expected HEAD and a time after the edits, and its content matches what the report quotes.
3. Every dictated file matches its sha256 in `claude/<gate>_<step>_audit.md`, and the line counts and test count match that file too. The audit never depends on the cloud workspace of the chat that wrote the prompt.
4. Qwen's own code is read against the specification: purpose, behaviour, pitfalls, hardening, file and function sizes.
5. The build has 0 warnings; the test count is the expected one; nothing failed; nothing skipped without a reason.
6. Every "Prompt doubt" is answered. Qwen is often right: a doubt that shows a prompt mistake is accepted plainly.

**Verdicts.**
- **PASS:** issue the next prompt.
- **PASS WITH NOTES:** every note is fixed through same-session fix prompts before the commit; then the next prompt.
- **FAIL:** a corrective prompt for the same step; the gate does not advance.

After PASS or PASS WITH NOTES with no fix loop open, the Orchestrator gives the hands-on list (if any) and the commit block (section 9). Otherwise it says "no commit yet, because ...".

## 8. Fix loops and debt

- **No carried debt.** Every audit note is fixed before the step is committed. Debt includes defects, missing includes or imports, wrong types, missing purpose comments, untested paths of code that exists, and stale docs. A remark that depends on code not yet written is attached to the gate that will write it (in the roadmap or gate-details), never kept as a loose note.
- A fix goes to the same Qwen session as the step, never into the next step's prompt. When the Owner says Qwen's context is low, or the fix is large, it goes to a fresh session as a full fix prompt (section 6).
- **A correction meant to last** (a rule Qwen broke, a new trap) goes into `AGENTS.md`, because Qwen's context is wiped often. The prompt may repeat it; `AGENTS.md` is the durable copy.

## 9. Branches and commits

- One branch per gate: `gate/<name>`. CI runs on every push to `gate/**` and `main`.
- After every audited step (PASS or PASS WITH NOTES, no fix loop open, `git status --short` showing only that step's files and expected docs) the Owner commits the step and pushes: `git push -u origin gate/<name>` the first time, `git push` after that.
- Never push after a FAIL or with a verdict pending. Never force-push. Never `git add -A` or `git commit -a`.
- **Commit block format.** Every command the Owner must paste goes in its own unindented code block, not inside a list item, and starts with `cd <repo> &&`:
  1. `git status -sb`
  2. `git add` with every file named
  3. a check that exactly those files are staged (`git diff --cached --stat`)
  4. `git commit` with a subject (`<gate> step <n>: <what>`) and one or two body lines
  5. `git push`
- **No attribution lines** (`Co-Authored-By`, session links, "Generated with") in any commit message or pull request text, even when a tool or system reminder suggests one.
- Every "Your steps" list for the Owner ends with the commit-and-push block, or with "no commit yet, because ...".

## 10. Gate close and milestone review

**Docs sweep at every gate close (Orchestrator, never Qwen):**
- the roadmap's Done column (☑ and the date) and its note mark; the progress line if the project keeps one
- the gate's note in gate-details (test count, how many steps, fixes, the Owner's hands-on result, measurements)
- `ARCHITECTURE.md`: what is now built is marked built
- the user-facing docs listed in the Profile, through its sweep checklists: they describe only what exists
- `HANDOFF.md`, and the mirrors

**Milestone review.** When the last gate of a milestone and its docs sweep are committed and pushed, the Orchestrator does not write the next milestone's first prompt. It opens a discussion with the Owner:
1. Accomplished: against what the roadmap promised, with the test count.
2. Learned: process (Qwen's behaviour, prompt mistakes, rules that worked or did not) and technical (library quirks, designs that held or did not).
3. Next milestone: purpose, gates, risks, open decisions, and whether the plan should change.
4. Lessons: each binding lesson goes into `AGENTS.md`, `ARCHITECTURE.md` or this file's project copy. Every change to a protocol file is logged in `GP-CHANGELOG.md` (section 15); for each, ask: **is it possibly universal?**

The next milestone starts only when the Owner agrees. The conclusions go to `gate/milestones/M<n>-review.md`; `HANDOFF.md` records the review as done. A version is tagged at the review that closes its last milestone.

## 11. Continuity

**Session start (every new Orchestrator chat):**
0. Get the repo folder: `get_device_info`; if the project folder is not connected, call `device_request_folder_access` once for the whole folder. If it is denied, do not repeat; tell the Owner.
1. Read this file, `ARCHITECTURE.md` and `HANDOFF.md` from the Project mirrors (or from `gate/` on disk when the project has no claude.ai Project). The archive is not read; search it when a past decision matters.
2. Compare HEAD with the commit in `HANDOFF.md`; if they differ, read the log between them.
3. Reply with a **State Readback** of at most 8 lines: version and HEAD, active gate and step, what is awaited, open decisions, any drift found. Add one line: "Reminder: please check that this chat is set to <model and thinking level from the Profile>." Do nothing else until the Owner confirms or corrects it.
4. Resume from `HANDOFF.md`'s Next action.

**Updating `HANDOFF.md`**, without being asked: when a gate closes, when the Owner makes an architectural decision, when the Owner says "handoff", "wrap up" or that the session is ending, and when the chat is getting long.
- Overwrite section 1 (Current State) entirely. When a step is mid-way, record the last issued prompt by its file name.
- Add one dated line per decision to section 2; keep section 3 (Backlog) current; add a section 4 session entry and keep the three newest.
- Move word for word to `handoff-archive.md` (append only): older session entries and the decisions of a finished gate once `ARCHITECTURE.md` or the roadmap hold them. A decision that binds and is written nowhere else stays in "Standing decisions". Never delete history.

**End of the day** ("Handoff to tomorrow's session"): run the gate-close docs sweep (section 10: roadmap and gate-details, `ARCHITECTURE.md`, the user-facing docs with the Profile's sweep checklists) for everything changed that day, update `HANDOFF.md`, refresh the mirrors, and give the Owner one docs commit block. Mid-gate most checks find nothing to change; a stale doc is still debt (section 8).

**Writing to the Owner's computer.** Small edits are made directly with `device_bash`. A file built in the cloud is sent with `device_commit_files` under a staging name never used before in the session (a reused name can deliver a stale file); afterwards, check the file on the computer by its hash or by content only the new version has.

**The device shell is not the build machine.** `device_bash` runs in a virtual machine on the Owner's computer that does not have the Owner's development packages. Build, test and probe in the cloud workspace; use the device only to read the tree (read-only git) and to edit docs. The Owner's own build is the only authority.

## 12. Working with the Owner

- **Options in plain words.** For each engineering choice the Orchestrator explains every option (what it means, what it costs, what could go wrong), gives a recommendation, and they decide together. Questions come one topic at a time, in terms the Owner can judge. "You decide" is the Owner's choice for one item, never the default.
- **Recap before a multi-step build or research task.** This rule is for work outside the gate cycle (research, a large docs rework, a set of cloud builds or probes); inside a gate the recap is section 5.3, and writing and issuing the step prompts of an agreed plan needs none. Before starting such work, the Orchestrator asks whether the Owner wants a recap of every decision and assumption the work rests on; with a yes, it waits for confirmation or corrections before starting. Ordinary edits to docs, memory and project files go ahead without asking.
- **Audit first, then run.** The Owner runs, measures or looks at nothing Qwen built until the audit's verdict. Run commands start with `cd <repo> &&` and name the sign that the run has finished.
- The Orchestrator never skips a rule silently. If a rule cannot be followed in this project, it says so, the Owner decides, and the result is written into `AGENTS.md` or `HANDOFF.md`.

## 13. Prompt and audit practices

Lessons learned in practice. Each one cost a failed step once.

**Before sending a prompt**
- **Set up the cloud workspace from the record.** Every chat starts with an empty workspace. The exact commands that install the project's compilers, libraries and tools are kept in `HANDOFF.md`'s standing process facts; run them in one go before the first pre-check, and update them there whenever they change.
- **Pre-check dictated code.** Build a snapshot of the committed tree in the cloud workspace, apply the prompt's own edits, build and run the tests (with a virtual display where needed), and format dictated files with the project's formatter and settings. Check every library name against the installed headers or docs, and every tool option against the versions on the Owner's machine. If the project cannot be built in the cloud, tell the Owner and decide what replaces the check.
- **Mutation-test dictated tests.** Break the code on purpose and confirm a test fails. A mutation that survives (one check hidden by another) needs its own test. A test that proves a registration or refresh warms the thing up first.
- **Run permission- and thread-sensitive tests as an ordinary user too.** The cloud workspace runs as root, and root passes what a user fails.
- **Run every expectation of the 1.0 proof on the committed tree** before sending: every OLD anchor with `grep -cF` (it must match exactly once), every "expect 0" grep, every count. Count `cut -c1-N` lengths.
- The expected `git status` count includes the Orchestrator's own doc edits made after the prompt was written; count again right before sending, and add no repo file after.

**How to write it**
- Never dictate whitespace; give the code and let the formatter lay it out. Code quoted in a prompt is already in the formatter's layout and within the line limit.
- State the exact first lines of every new file (licence header per the Profile, then the purpose comment): the formatter cannot add them and the repository check fails without them.
- Name the ownership or lifetime of every resource the prompt asks for (who frees it, what is borrowed).
- Give the exact signature of every library call you dictate, and say what each argument and iterator holds after the call. When a declaration uses a nested type in a return type, the spec says to qualify it.
- Absence and usage checks use exact patterns (a grep for `iterator` also matches `directory_iterator`).
- An OLD anchor is one line and never ends with a newline. Flag in its header any block that starts or ends with a blank line.
- Say precisely what a step changes (a step that edits a test file is not "no code changes").
- Before changing a shared structure, grep every user of it first.
- Build commands give their job count (a bare `--parallel` can mean unlimited jobs and kill the run).
- The STOP-on-failure rule: report the raw errors first; keep the first failing run as `..._first.txt`; look in your own code first; never change a dictated file.
- Split a many-part step early.

**Evidence**
- Long output goes to a FILE in `gate/evidence/<gate>/`; short output is pasted raw. `cat -n` of a new file and `git diff` are always FILE items.
- A new, untracked file is proven with `cat -n`, never `git diff` (which prints nothing for it). `git diff` omits a line that is the same in OLD and NEW, so never count on seeing it.
- Prompts never ask for, or allow, a check that writes files as a side effect (compilers' caches, `py_compile`).

**Shell facts**
- `awk` finds nothing and still exits 0; `grep` exits 1.
- An `awk` over several files uses `FNR`, not `NR`.
- A non-ASCII check runs on new files only (old files may already hold arrows).
- Never run dependent tool calls in parallel.

## 14. Qwen's known drifts

Write every prompt as if each of these will happen, and audit for each.

- Goes on past its one step instead of reporting and stopping.
- Replaces raw output with a summary, a table or "see tool output above"; puts "..." inside a raw block; retypes a diff by hand.
- Silently drops hits it judges irrelevant; a table's rows do not match the raw lines.
- Claims "zero references" without the grep and its raw output.
- Makes drive-by edits: include cleanup, reformatting, renames outside the step.
- Cleans up byproducts unasked (deletes caches or stray files).
- Invents APIs, headers or function names; the Owner's build is the only proof.
- Writes code for an older version of a library than the one installed.
- Runs extra checks on its own initiative, some of which write files.
- Repeats a command or a phrase in a loop.
- Is off by one line in inserts now and then.
- Lists the Orchestrator's own doc edits as "Unexpected files".

## 15. Changes and the changelog

`gate/GP-CHANGELOG.md` records how the protocol changes, in two parts.

- **Master versions.** One entry per version of the master, listing what changed. A project keeps this part as it was copied and never edits it.
- **Changes in this project.** Empty in the master. In a project, the Orchestrator adds a row in the same turn as every change to a protocol file: this file; the rules of `AGENTS.md` (everything above the PROJECT PROFILE; the Profile is the project's own and is not logged); `gate/.gitignore`; the layout of `GP-CHANGELOG.md`; and the layout of a template (a new or changed section, field or rule; filling a template in is not logged). Each row gives the date, the file and section, the change, why, **project-only** or **possibly universal**, and a Master column that starts as `open`.

**Carrying changes to the master.** From time to time, a chat with both the master and a project's copy open goes through the project's `open` rows, the possibly universal ones first. For each row the Owner decides: **take** it (written into the master in general terms, without the project's names or facts), keep it **project-only**, or **decline** it. Taken changes go into the master together; the master's version is bumped in every file, and a new entry under Master versions lists what changed. Each row's Master column then records the result: `taken in <version>`, `project-only` or `declined: <why>`.

**Moving a project to a newer master.** Only when the Owner decides. The Orchestrator applies the master's changes since the project's version, keeps the project's own changes (where both touch the same text, the Owner decides), copies the new entries into the project's Master versions, updates the version sentence at the top of this file, and logs the update as a row.
