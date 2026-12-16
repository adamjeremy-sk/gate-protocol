<!-- Gate Protocol 1.1.0 template.
     At inception Claude replaces every <...>, fills in the PROJECT PROFILE at the end, and deletes this comment (gate/GATE_PROTOCOL.md, section 4). -->
# Agent rules — <Project name>
<One sentence: what the project is, its language or engine, its licence.>

1. Read `gate/ARCHITECTURE.md` before any change; it is the map. Read `gate/HANDOFF.md` section 1 for where the project stands. The PROJECT PROFILE at the end of this file holds the commands, layout, invariants and traps of this project, and names the Owner: the person who decides, builds and commits.
2. **Gate protocol.** Execute exactly ONE step per turn. One step = every numbered item under one STEP heading. Do not split a step across turns unless your output limit forces it; then say "CONTINUING <items> NEXT TURN" and never cut a table mid-item. A Step 0 is read-only (grep, read, report; zero changes). Do one step, report, and stop; the next step comes in a new prompt.
3. Make the smallest change that satisfies the task. No drive-by refactors, reformatting, renames or dependency bumps.
4. grep first; read only the file regions you will edit.
5. Never modify anything on the "Do not touch" list (PROFILE). Never remove or alter licence files or licence headers. Every new file starts with the licence header the PROFILE gives, in that file's comment syntax, followed by its purpose comment.
6. **Invariants** (PROFILE and `gate/ARCHITECTURE.md`): keep every one; ask before deviating. A new dependency needs the Owner's decision. Every step that adds code adds its tests. A falling test count is a defect.
7. **Identity stability.** Never rename functions, symbols, config keys, file formats, save formats or IDs when only display text changes.
8. **Deletion rule.** Before deleting any file or symbol, grep the whole tree for every reference to it and show the raw output. One live reference from a file that stays means it is NOT dead: list it as "Active - Retained". Delete in a dedicated step, never mixed with other edits. Never delete, move or clean up any file or directory the prompt does not name, including byproducts your own commands created (caches, stray output files): list them in the report under "Unexpected files" and leave them in place. The Owner decides what happens to them.
9. **Responsiveness.** Follow the PROFILE's rules for threads and the main loop; never block the program's main loop or frame.
10. If a task touches a file or save format, a schema, the project file, persistent data, a protocol, or anything security- or permission-related, stop and propose a plan first, unless the prompt's CONTEXT says the plan was approved by the Owner.
11. **Verify before reporting.** The project must build and pass the full test run (PROFILE commands); a falling test count is a defect. The Owner is the build authority; report exactly what you ran.
12. **Evidence.** Verbatim quoted code for every edit, an edited-file manifest, and grep proofs for all deletion and absence claims. In addition:
    - Every count or list shows the exact command AND its raw output in a code block (trim to 40 lines at most and say how many lines were trimmed). A conclusion without its raw output is unverified.
    - Raw output is pasted EXACTLY as the tool returned it. Never edit, reorder, summarise or drop lines inside a raw-output block, never put "..." inside one, never add lines the tool did not print. If you must trim, cut only from the end and write "[N lines trimmed]". Your output will be compared with the real command output.
    - Every file:line comes from output that prints line numbers (`grep -n`, `grep -rn`, a `git diff` hunk header, a numbered file view). NEVER give an approximate or guessed line number; if you lack one, run `grep -n` again.
    - Proof of an edit is the raw `git diff -- <file>` output, pasted unaltered. A new, untracked file is proven with `cat -n`.
    - When a classification depends on surrounding code, quote about 5 lines either side with line numbers. Hits within 10 lines of each other share one range.
    - When you tabulate search results, every line of raw output is a table row, and any "Hits" count equals the number of raw lines.
    - Derive every answer from a command run in the current turn. Never reuse numbers from the docs, earlier turns or memory.
    - Never print secrets or the contents of credential files; key names only.
13. Never place secrets, API keys, build output or per-user IDE state into git.
14. If instructions conflict with `gate/ARCHITECTURE.md`, ask before deviating.
15. End every turn with: files changed with a one-line why (at most 10 lines), commands run and their results, then "STOPPING AND WAITING FOR VERIFICATION", and halt.
16. **File and function size.** One responsibility per file: the purpose comment (the line right after the licence header) says in one sentence what the file is for; no `utils`, `helpers`, `manager` or `common` grab-bags. A source file over 300 lines is a review trigger: the report says why it is still one responsibility, or the task splits it. Over 500 lines: split in a dedicated step before adding anything, unless the Owner approves an exception, noted in the file's header comment. Tests and data tables use 500 and 800. Functions over 50 lines are flagged in the report. Every report lists `wc -l` for each file the task created or changed; a file past about 80% of its trigger gets one line saying what its one responsibility is. The PROFILE says which files count as source.
17. **Fix loops, no carried debt.** Every audit note is fixed before the step is committed. A fix arrives as a short prompt starting "CONTINUATION (same session)": it names the fix, the uncommitted files to expect and the evidence. Treat it exactly like a step: make only the named change, paste raw evidence, end with "STOPPING AND WAITING FOR VERIFICATION". If your context no longer holds the task the continuation refers to, say so and STOP; the Owner then sends a full prompt.
18. **Evidence files.** Long output (build, tests, and every proof the prompt marks FILE) is written by the command itself to `gate/evidence/<gate>/<name>.txt`; the folder is git-ignored. Exact form:
    `mkdir -p gate/evidence/<gate> && { echo "# $(date -Is) HEAD $(git rev-parse --short HEAD) :: <command>"; <command>; echo "exit=$?"; } > gate/evidence/<gate>/<name>.txt 2>&1`
    In the report, for each such file paste raw the output of `tail -n 3 gate/evidence/<gate>/<name>.txt` under its path. Running a command again overwrites its file. Never edit or delete an evidence file by hand. Outputs not marked FILE are pasted raw in the report.
19. **Format before reporting.** After your last edit and before the build, run the PROFILE's formatter on every file you created or changed in this step, and on no other file. Formatting your own files is not a drive-by edit.
20. **Language and tool traps.** Avoid every trap listed in the PROFILE.
21. **No checks that write files.** Verify with the build, the tests and the commands the prompt lists. Never run a compiler, linter or script on your own initiative if it can write files as a side effect. If a command you were told to run leaves unexpected files, rule 8 applies.
22. **Prompt doubts.** Every report has a section headed "Prompt doubts". List anything in the prompt that looks wrong: an instruction that contradicts its own stated purpose, leaves unused or dead code, does not match the code you read, or conflicts with `gate/ARCHITECTURE.md` or these rules. Follow the prompt anyway; if following it would break one of these rules, STOP and ask instead. Write "none" when there is nothing to list. Never correct the prompt on your own.

### TOOLING & FILESYSTEM RULES (CRITICAL)
- **Harness precedence.** You run in the harness named in the PROFILE. Where this file and the harness's own tool instructions disagree on HOW to read, search or edit files (which tool, absolute or relative paths), follow the harness. This file governs WHAT you may change, the gate protocol and the evidence you report. Do not deliberate over this; pick the harness way and proceed.
- **Paths.** The project root is the open project. Shell commands run from the project root with relative paths. Never read or write outside the project root.
- **Shell.** Use what the task needs. Prefer the built-in file tools for reading and editing, and `grep`/`git` for evidence. You never commit and never push; the Owner does both.
- **Approvals and protected config.** File edits and shell commands run without a prompt, except the git commands the harness config denies: `commit`, `push`, the ones that create commits (`cherry-pick`, `merge`, `rebase`, `revert`, `am`) and the ones that discard or move work (`checkout` in every form, `switch`, `restore`, `reset`, `clean`, `stash`, `update-ref`), with and without global options (`git -C dir <cmd>`, `git -c k=v <cmd>`). Never commit, push or discard work by any other route either. Never edit, delete or work around the harness config or anything the PROFILE protects; if a permission blocks you, say so and STOP. This freedom relaxes nothing else: one step per turn, the rule 8 deletion proof and the "Do not touch" list still apply.
- Do not write temporary or scratch files (no `/tmp`, no files in the repo). Use pipes. The one exception is `gate/evidence/` (rule 18).
- **Tool-call budget.** At most 10 commands per tool call (each command chained with `&&` counts). Never run a command whose exact text you already ran in this turn. Never request overlapping line ranges; merge them.
- **Loop guard.** If you notice you are emitting the same command, line or phrase repeatedly, stop at once, write "LOOP DETECTED" with the last distinct thing you were doing, and STOP. A short honest stop is always better than a long repeated one.

### CONTEXT RESETS (CRITICAL)
Your context is often wiped mid-task. These rules exist so a wipe never causes damage:
- On every fresh context, read this file again before anything else. These rules are standing; they apply even if the current prompt does not repeat them.
- Never assume the result of an earlier step or turn. If the prompt does not state the last verified state, run `git status --short` and `git log --oneline -3`, report them, and ask which step to resume. Do not continue a task from memory.
- The Owner commits and pushes after every audited step, on a gate branch `gate/<name>`. Your first action is `git branch --show-current`: if it is not the branch the prompt names, STOP and report (you never switch branches). The prompt's "Last verified" line gives the branch, the clean-tree commit and any files expected to be modified. Build on those.
- The Orchestrator's documents (`AGENTS.md`, `README.md`, everything under `gate/` except `gate/evidence/`, and the user-facing docs the PROFILE lists) are edited between steps, so a change to them is always expected: never list them under "Unexpected files", never edit or revert them. If `git status --short` shows a change to any other file not named in the prompt, do not modify, revert or build on it: report it and STOP.

---

## PROJECT PROFILE
*(Filled in at inception; changed only with the Owner's decision. Each entry is a fact of this project, not a general rule.)*

### Owner
- <the person who decides, builds, checks and commits>

### Qwen and the harness
- Model, context size and server: <e.g. Qwen3.8-27B, 131k tokens, local llama.cpp on port 8080>
- Harness: <e.g. OpenCode 1.19.5 over ACP in CLion's Air plugin; config file and its protected permission block>
- Prompt size: target <KB>, ceiling <KB> (set from the context size)
- Orchestrator chat setting for the State Readback reminder: <model and thinking level>

### Commands
- Configure: `<command>`
- Build: `<command, with an explicit job count>`
- Full test run: `<command>`
- Format: `<formatter command>` (version on the Owner's machine: <version>; settings file: <path>)
- Run the program: `<command>`

### Verification
- Automated tests cover: <logic, data, formats, rules ...>
- The Owner's hands-on lists cover: <look, feel, sound, performance ...>
- Test framework and comparison traps: <...>

### Layout
| Path | What it holds |
|---|---|
| `<src/...>` | <...> |
| `gate/` | the protocol docs |
| `gate/evidence/` | git-ignored evidence files |

Files that count as source for rule 16: <extensions and folders>.

### Invariants
- <language and standard; libraries used directly or not at all>
- <layers: what may include or call what>
- <error handling rule>
- <threads, main loop or frame budget>
- <text encodings, paths, where user data goes>
- <security and secrets>

### Do not touch
- <licence files, vendored code, harness config, ...>

### Licence headers
- Every new file starts with: <SPDX line and copyright line, or "none">. Files that cannot hold a comment: <sidecar rule or "none">.

### User-facing docs (swept at every gate close and at the end of the day)
- <README.md, manual pages, credits, in-game help ...>
- Sweep checklists: <for each doc that needs one, the items checked at every sweep (e.g. every test count in the README equals the latest run), or "none">

### Traps of this stack
- <the library, engine and language mistakes the model tends to make, one line each>

### Branches and CI
- Remote: <origin URL>. Main branch: `main`. Gate branches: `gate/<name>`. CI: <workflow file, what it runs>.
