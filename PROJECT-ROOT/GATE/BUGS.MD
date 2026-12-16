<!-- Gate Protocol 1.2.0 template. SPDX-License-Identifier: GPL-3.0-or-later. At inception Claude fills it in and deletes this comment (GATE/GATE_PROTOCOL.MD, section 4). -->
# Known bugs: <Project name>

Bugs found outside a step's own work: in a review of something else, a docs audit, an audit that meets older code, or daily use. A defect in a step's own work is not listed here; it is fixed before that step's commit (GATE/GATE_PROTOCOL.MD, section 8). Each bug here is fixed later as an audited step. The Owner decides which bugs block a release. Swept at every gate close: a fixed bug moves to "Fixed" with its commit.

While the repository is public, a security hole that is not fixed yet is listed without its details (GATE_PROTOCOL.MD, section 16).

## Open

| ID | Found | Where found | What happens | How bad | Blocks a release? |
|---|---|---|---|---|---|
| B-1 | <YYYY-MM-DD> | <review, docs audit, audit of <gate>, daily use> | <what the user sees, and how to make it happen> | <crash, hang, data loss, leak of a secret, wrong result, cosmetic> | <yes / no: the Owner's call> |

## Fixed

| ID | Fixed on | Gate and commit | How |
|---|---|---|---|
