<!-- Gate Protocol 1.1.0 template. At inception Claude fills it in and deletes this comment (gate/GATE_PROTOCOL.md, section 4). -->
# Architecture: <Project name>

**Status**: <date written>; each later change adds its date here in one line. Sections marked *(Decided)* bind every step; *(Open)* items are settled in a design talk first. Parts not yet made are tagged **Planned**, made ones **Built (<gate>)**.

## 1. Purpose and audience  *(Decided)*
<What it is, who it is for, what "done" looks like.>

## 2. Scope and non-goals  *(Decided)*
<What it does. What it will never do. Good ideas out of scope go to `ideas.md`.>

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
<One subsection per area as it is designed (for example "10.1 Saving as built"). Each starts with its date and who decided.>

## 11. Open questions
<Each with the gate or talk that settles it.>
