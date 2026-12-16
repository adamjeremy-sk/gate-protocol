<!-- Gate Protocol 1.2.0 template. SPDX-License-Identifier: GPL-3.0-or-later. At inception Claude fills it in and deletes this comment (GATE/GATE_PROTOCOL.MD, section 4). -->
# Roadmap: <Project name>

**Status**: <date written>. Architecture: `ARCHITECTURE.MD`. Process: `GATE_PROTOCOL.MD` and `AGENTS.md`.

**Line rule**: no line of this file has more than 60 words. A gate's row stays short; longer detail and the notes go in `GATE-DETAILS.MD`. Check: `awk 'NF > 60' GATE/ROADMAP.MD` prints nothing.

## How this plan works

- **Gates.** Each gate is one row and has its own branch `gate/<name>`. The Owner approves its plan before anything is built; it runs as steps, each with evidence and an audit verdict. A gate that adds code adds its tests.
- **Marks.** **Plan first**: the gate needs a design talk before its plan. **High-stakes**: the gate gets an independent review before its commit (GATE_PROTOCOL.MD, section 16). **◆**: a dogfood point, where the Owner starts using the thing for real.
- **Milestone reviews.** Every milestone ends with a review with the Owner. The next milestone is planned at its own planning stage. Conclusions go to `MILESTONES/M<n>-REVIEW.MD`.
- **The Done column.** ☐ means not done. ☑ means done, followed by the date (YYYY/MM/DD). A note mark (\*, †, ‡, ¶, §, ‖, \#, then doubled) points to the notes of that milestone in `GATE-DETAILS.MD`; marks start again in each milestone.

## Milestones at a glance

| Milestone | What it gives the Owner |
|---|---|
| M0 Foundation | <a skeleton that builds and runs, with tests and repository checks> |
| M1 <name> | <...> |

## Progress  *(optional; delete this section if the project does not keep it)*

Keep one of the two ways, and delete the other:
- **By milestone weights.** Each milestone has a fixed weight; the weights sum to 100 and change only by the Owner's decision. A milestone's weight is split equally among its gates. Progress = the sum over milestones of weight × (gates ☑ ÷ gates in the milestone). **Weights**: <M0 n · M1 n · ...>
- **By gate sizes.** Every gate has a size from Tiny to Giant (1 to 14 points), from the lines it changes: measured with git for finished gates, estimated for the rest. Each gate's size is in its row. Progress = the points of the gates ☑ ÷ all points.
  - **Size key**: <Tiny 1: up to <n> lines · ... · Giant 14: over <n> lines>

The bar has 20 cells of 5%; bar and percentage round down.

**Progress**: `░░░░░░░░░░░░░░░░░░░░` 0%

## Versions
| Version | Contents | Milestones |
|---|---|---|
| <0.1.0> | <...> | <M0 to Mn> |

## M0: Foundation
**Status**: ☐

| Gate | Work | Done when | Marks | Done |
|---|---|---|---|---|
| M0.1 | Skeleton that builds and runs; the test setup with one trivial test | Builds; runs; one test passes | | ☐ |
| M0.2 | Repository checks as tests: licence header and purpose comment on every source file; file-size report (review 300, fail 500; tests 500 and 800); the "Do not touch" sums where the Profile asks for them | The checks pass on the tree | | ☐ |
| M0.3 | Format check as a test (the Profile's formatter, dry run) | The check passes | | ☐ |
| M0.4 | Continuous integration as the Profile names it (delete this row when the Profile says none) | The first run is green | | ☐ |

## M1: <name>
**Status**: ☐

| Gate | Work | Done when | Marks | Done |
|---|---|---|---|---|
| M1.1 | <...> (see gate-details) | <...> | <Plan first / High-stakes / ◆> | ☐ |
