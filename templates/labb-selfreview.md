# Lab self-review checklist (template)

Copy this file into your lab repo as `SELFREVIEW.md` and fill it in before you ask a supervisor or call a lab "done". It is generic — it contains no design of any lab.

Lab: ______  Date: ______  Commit reviewed: ______

---

## 1. Requirements traceability

| Requirement (quoted from spec) | Where it is shown (diagram / class / method) | Status |
|---|---|---|
|  |  | ☐ |
|  |  | ☐ |
|  |  | ☐ |

- [ ] Every requirement sentence in the spec appears above (I re-read the spec line by line, not from memory).
- [ ] Nothing in the repo is *only* "planned" without being marked as such.
- [ ] No deliverable type the spec forbids is present (e.g. source code in a design-only lab).

## 2. Diagram gate (UML deliverable)

- [ ] Every diagram has a file name that says its scenario/use case, a caption with **type** (use-case / class / sequence) and phase (**analysis** / **design**).
- [ ] Diagrams are rendered images **embedded in markdown** and display correctly on the GitHub repo page (checked in a browser / private window, not just locally).
- [ ] `.puml` sources are committed next to the rendered images.
- [ ] Use-case diagram: system boundary; actors outside; plain association lines; includes/extends few and justified; no flow arrows.
- [ ] Class diagram (design): every attribute typed; every method a full signature (visibility + return + typed params); relationship attributes shown; multiplicities at both ends; role labels and navigability where it adds meaning.
- [ ] Class diagram (analysis): domain concepts only; multiplicities; no implementation-specific types.
- [ ] Sequence diagrams (design): lifelines exist in the class diagram with the same names; messages match existing method signatures; activation bars; `alt`/`opt`/`loop` have conditions.
- [ ] Count rule: **at least one design sequence diagram per analysis sequence diagram** (count them and write the numbers here: analysis = ___, design = ___).
- [ ] Cross-model consistency: no class/operation in a sequence diagram is missing from the class diagram, and vice versa where expected.

## 3. Architecture gate (code deliverables)

- [ ] Layer packages exist (`model`, `controller`, `view`, `app` or equivalent) and every class lives in the right one.
- [ ] One boundary interface per layer crossing exists; the other layer imports only the interface/boundary class.
- [ ] Communication matrix built; **only** the designated boundary class in each layer crosses a layer boundary (attach/commit it).
- [ ] Facade methods are named for client goals, return abstractions, and do not leak internal classes.
- [ ] Forbidden dependency check (e.g. `grep -rn "javax.swing" src/model` → empty). Record the command + output in the repo.
- [ ] Patterns used are named in the README with the class that plays each role (Participant → class).
- [ ] Each pattern's "why": one line per pattern, what it protects against / what would break without it.

## 4. Functional gate (run it, don't assume)

| # | Action | Expected | Result |
|---|---|---|---|
| 1 | Launch app | window appears / console menu appears | ☐ |
| 2 | File → New | empty document | ☐ |
| 3 | Type text, Ctrl-X / Ctrl-C / Ctrl-V | text moves/copies/pastes | ☐ |
| 4 | Save, then Save As → new name | old file untouched, new file written | ☐ |
| 5 | Open a previously saved file | content restored exactly (including non-ASCII/unicode) | ☐ |
| 6 | Exit with unsaved changes | prompts / behaves as spec (note what the spec requires) | ☐ |
| 7 | Open with unsaved changes | spec requirement handled | ☐ |
| 8 | Missing file / unreadable file | graceful message, no stack trace on screen | ☐ |
| 9 | … (add every feature your lab spec lists) | | ☐ |

- [ ] Every row actually run in a fresh launch, this commit.
- [ ] Optional "think about" features from the spec: each is either implemented and listed, or explicitly noted as not implemented.

## 5. Build & portability gate

- [ ] Fresh clone into an empty folder → import into Eclipse → runs with no manual fixes beyond documented steps.
- [ ] External JARs and their build-path setup documented in README (name + how added).
- [ ] JDK version documented; no dependency on an IDE-only run configuration that a fresh clone lacks.
- [ ] `.gitignore` excludes build output and local settings noise; committed files are sources and docs only.
- [ ] README has: what it is, how to run, how to use, where the diagrams are, which patterns/roles.

## 6. Git gate

- [ ] History has meaningful commits (no single "initial commit" dump): `git log --oneline` read top to bottom tells the story of the work.
- [ ] Commit messages say what changed.
- [ ] No binary blobs except images/JARs the project needs; no `.DS_Store`; no secrets.
- [ ] Pushed; the remote repo is the thing you will show.

## 7. Open questions for supervision

Write the 3 questions you're genuinely unsure about (design decisions you've made and want challenged), not "is this right?":

1. ______
2. ______
3. ______

---

## Verdict

- Blocking issues (must fix): ______
- Nice-to-have improvements (defer): ______
- Confidence this passes the criteria: ___ / 5
