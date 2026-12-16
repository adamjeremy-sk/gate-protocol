<!-- Gate Protocol 1.2.0 template. SPDX-License-Identifier: GPL-3.0-or-later. At inception Claude fills it in and deletes this comment (GATE/GATE_PROTOCOL.MD, section 4). -->
# Architecture: <Project name>

**Status**: <date written>; each later change adds its date here in one line.

**How to read the tags.** Every statement belongs to one of these:
- **Decided**: the Owner decided it. It binds every step.
- **Existing**: the code (or a prototype the Owner has used) already works this way. It carries over unless a design talk changes it.
- **Proposed**: Claude's suggestion, not agreed. No step may rest on it until it is Decided.
- **Open**: needs a design talk. All of them are listed in section 11.

Parts of the project are also marked **Planned** or **Built (<gate>)**.

## 1. Purpose and audience  *(Decided)*
<What it is, who it is for, what "done" looks like.>

## 2. Scope and non-goals  *(Decided)*
<What it does. What it will never do. Good ideas out of scope go to `IDEAS.MD`.>

## 3. Platform and stack  *(Decided)*
<Language and standard, engine or framework, libraries with the versions on the Owner's machine. A new dependency needs the Owner's decision.>

## 4. Invariants  *(Decided)*
<The hard rails every step keeps, one line each. The same list is in the Profile of `AGENTS.md`.>

## 5. Architecture
<The parts, the layers, what may talk to what. A table of components: name, path, what it holds, Built or Planned.>

| Component | Path | Holds | State |
|---|---|---|---|

## 6. Data and file formats
<Everything that persists or crosses a boundary: files, saves, settings, network messages. Each with its fields, its version and where it lives. Planned with the Owner before it is built.>

## 7. Verification
<What gets automated tests; what the Owner checks by hand; the repository checks that run as tests.>

## 8. Milestones and versions
<The order of work in one paragraph; the roadmap holds the gates. The dogfood or first-playable points.>

## 9. Do not touch
<Licence files, vendored code, harness config, anything else no step may change.>

## 10. Detailed design, by area
<One subsection per area as it is designed (for example "10.1 Saving as built"). Each starts with its date and who decided. Once this file passes about 30 KB, the subsections move to `FEATURE-DESIGNS.MD` under the same numbers, and this section lists them; a section of that file is read only when a gate or a question touches its area.>

## 11. Open questions
<Each with the gate or talk that settles it.>
