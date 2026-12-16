<!-- Gate Protocol 1.1.0 template. At inception Claude fills it in and deletes this comment (gate/GATE_PROTOCOL.md, section 4). -->
# Roadmap: <Project name>

**Status**: <date written>. Architecture: `ARCHITECTURE.md`. Process: `GATE_PROTOCOL.md` and `AGENTS.md`.

**Line rule**: no line of this file has more than 60 words. A gate's row stays short; longer detail and the notes go in `gate-details.md`. Check: `awk 'NF > 60' gate/roadmap.md` prints nothing.

## How this plan works

- **Gates.** Each gate is one row and has its own branch `gate/<name>`. It runs as steps; each step has evidence, an audit verdict and its own commit. A gate that adds code adds its tests.
- **Plan first.** A gate marked "Plan first" has a design talk and a plan before any prompt.
- **Milestone reviews.** Every milestone ends with a review with the Owner before the next starts. Conclusions go to `milestones/M<n>-review.md`.
- **The Done column.** ☐ means not done. ☑ means done, followed by the date (YYYY/MM/DD). A note mark (\*, †, ‡, ¶, §, ‖, \#, then doubled) points to the notes of that milestone in `gate-details.md`; marks start again in each milestone.

## Progress  *(optional; delete this section if the project does not keep it)*

- Each milestone has a fixed weight; the weights sum to 100 and change only by the Owner's decision. A milestone's weight is split equally among its gates.
- Progress = the sum over milestones of weight × (gates ☑ ÷ gates in the milestone). The bar has 20 cells of 5%; bar and percentage round down.
- **Weights**: <M0 n · M1 n · ...>

**Progress**: `░░░░░░░░░░░░░░░░░░░░` 0%

## Versions
| Version | Contents | Milestones |
|---|---|---|
| <0.1.0> | <...> | <M0 to Mn> |

- **Dogfood markers (◆)**: <the gates where the Owner starts using it for real>

## M0: Foundation
**Status**: ☐

| Gate | Work | Done when | Who | Done |
|---|---|---|---|---|
| M0.1 | Skeleton that builds and runs; the test setup with one trivial test | Builds; runs; one test passes | Qwen | ☐ |
| M0.2 | Repository checks as tests: licence header and purpose comment on every source file; file-size report (review 300, fail 500; tests 500 and 800) | The check passes on the tree | Qwen | ☐ |
| M0.3 | Format check as a test (the Profile's formatter, dry run) | The check passes | Qwen | ☐ |
| M0.4 | Continuous integration on every push to `main` and `gate/**` | The first run is green | Qwen | ☐ |

## M1: <name>
**Status**: ☐

| Gate | Work | Done when | Who | Done |
|---|---|---|---|---|
| M1.1 | <...> (see gate-details) | <...> | <Qwen / Plan first> | ☐ |
