# 20 — Extra exercises

**Allowed concepts:** lessons 01–20 — everything, plus the lab track, self-review gates and oral exam preparation. Toy/lab support only — **no lab designs**.

## Exercise 1 — Requirement traceability table for Labb 1

**Goal:** Every requirement sentence has a home before you design anything.

**Build:**
1. Copy the Labb 1 requirements (see `../labs/labb1-design-model.md`) into a table: `ID | requirement (quoted) | diagram/class that satisfies it | done`.
2. Add 3 rows for the optional "think about" features — mark them "optional" so they don't slip in as mandatory.
3. Write 3 supervisor questions, each tied to a specific decision (e.g. whether the save-guard is a use case or an extend).
4. Commit `REQUIREMENTS.md` **before** any design commit.

**Rules:** one row per sentence; no "it's in the docs somewhere".

## Exercise 2 — Diagram gate, run live

**Goal:** Audit Labb 1 from the GitHub page, not from memory.

**Build:**
1. Open your Labb 1 repo in a browser.
2. Run the diagram gate from lesson 20 (`templates/labb-selfreview.md`) and write every failed box with: diagram file, what's missing, fix.
3. Fix the first 3 failures and re-open the page. Count the checks that pass.
4. If you have a design sequence diagram without a design twin — add it or note the count mismatch (`#design = _, #analysis = _`).

**Rules:** only browser-verified facts; a check box is not ticked because "I think I did that".

## Exercise 3 — The five-minute Eclipse demo, timed

**Goal:** Rehearse the oral-exam demo until 5 minutes without notes.

**Build:**
1. Write the 8-step demo script for your Labb 4: launch → draw line/rect/circle → choose thickness/colour → save → close → reopen (reloaded) → move/delete/resize → step-debug the Chain of Responsibility.
2. Run it in Eclipse with a timer, once per day, and pause on any step where you needed notes. For each, turn that step into one flashcard.
3. Record a voice memo of your spoken narration for 2 steps (architecture walk, CoR explanation), then check against the oral-exam simulator's answer skeleton for Q6 and Q21.

**Rules:** inside Eclipse, no terminal fallback. Two runs on different days required.

## Solutions

### Exercise 1

`REQUIREMENTS.md` example rows:

| ID | Requirement | Where | Done |
|---|---|---|---|
| R2 | Use-case diagram | `diagrams/analysis-use-case-editor.puml` | [ ] |
| R4 | Sequence diagrams for MVC layers | `diagrams/analysis-sequence-*.puml`, `diagrams/design-sequence-*.puml` | [ ] |
| R6 | ≥ 1 design sequence diag per analysis | captured in traceability table | [ ] |
| R7 | Diagrams visible in markdown wiki | every `![...](diagrams/*.svg)` on README | [ ] |
| R9 | MVC with defined interfaces | `design-class-model.puml` | [ ] |

**Why it works:** the traceability table turns a long spec into a checklist you can tick with the browser open, and it's the same table you'd show a supervisor. Optional features flagged "optional" stop scope creep.

### Exercise 2

Example finding:

```
FAIL — design-class-model.puml: attribute 'name' has no datatype (3×)
Fix  — name : String, colour : String, ...
FAIL — design-sequence-save.puml: message saveDoc() not in class diagram
Fix  — add saveDoc() to the class diagram or change the message to saveFile()
```

**Why it works:** "every attribute typed, every message in the class diagram" are the two checks examiners use most; the browser check catches the other classic — a diagram that was never rendered or embedded.

### Exercise 3

Demo card (one per line, memorise):

```
1. Eclipse: run Labb4 → window opens, saved drawing loaded
2. Draw: line, rectangle, circle (different colours + thickness)
3. Save, close, relaunch → drawing returns
4. Drag one element (move) — creates a chain request
5. Click-select + delete key / button
6. Grab a corner — resize
7. Breakpoint in the first handler → step through chain order
8. Say: "handled here; unhandled returns false and the controller reports it"
```

**Why it works:** a fixed order means no dead air while thinking; the step-debug makes the Chain of Responsibility visible in 20 seconds. If a step needed notes, you didn't know your own code yet — exactly what the examiner tests.
