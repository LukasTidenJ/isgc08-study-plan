# Chapter 20 — Lab track, VG criteria & oral exam

**Part:** Lab track · **Est. time:** 6 h planning/self-review (+ lab work) · **Course link:** Labb 1–4, muntlig examination

> This chapter is the **meta layer**: how to run the four labs, what each one demands, how to self-review your UML/models, and how to prepare for the oral exam. It contains **no lab solutions and no lab designs** — the thinking is yours. Use it as a companion while you work.

## Goals

- A concrete, ordered plan for each lab with checkpoints and self-review gates.
- Know the exact requirements that get marks in Labb 1 (UML) and Labb 4 (MVC + Facade + Composite + CoR at VG level), and the general Labb 2/3 requirements.
- A rehearsal plan for the **oral exam in Eclipse**: what they'll ask, what you'll demo, what to have on the tip of your tongue.

## The lab map

| Lab | What you produce | Type | Requirements sink (from the kursplan) |
|---|---|---|---|
| **Labb 1** | Complete UML model of a Swing text editor (notepad-like) — analysis + design — in a GitHub repo, diagrams readable in markdown | design only, **no code** | Based on the course's design-model example: use-case diagram; class diagrams (all attributes with datatype, methods with signatures, all relationship attributes); sequence diagrams (interfaces between objects and MVC layers); each diagram labelled with a name and analysis/design; **at least one design sequence diagram per analysis sequence diagram**; repo with `readme.md` wiki |
| **Labb 2** | Implement Labb 1: Swing text editor, MVC with **defined interfaces**, text-file storage (unicode), File menu New/Open/Save/Save As/Exit, working CTRL-X/C/V, minimal layer communication (one class per layer boundary). "Think about": save-guard on Exit and on Open, Cut/Copy/Paste selectable in the menu | code | Built per Modul 1 directives; feature list from Labb 2 spec |
| **Labb 3** | Clone Labb 2 as new Eclipse project; add a **console View** (read/show a saved file + save a new file only); startup **chooses the View** (GUI or console) and a **Factory** produces it | code | Per Modul 1 directives; example console dialogue in the spec |
| **Labb 4 inkr. 1** | **Model layer only** of a drawing program: elements are **line, rectangle, circle**; each has coordinates, line thickness, line colour, fill colour; **Composite** stores the drawing; save/load to file; **Facade** for communication Model↔other layers; use/adapt the **drawing engine** (`ISGC08-drawingapi`) with documentation/javadoc | code | Per Modul 1 directives; may adapt the engine or use **Adapters**; Model must meet what the engine expects |
| **Labb 4 inkr. 2** | Complete GUI drawing program: **Controller** + **View** in AWT/Swing; buttons + mouse to choose figure, line thickness, colour; choose *placement* and *size*; render; save on exit; auto-load a saved drawing and show at start; **Facade** between MVC layers | code | Same + "anpassa eller Adapters" |
| **VG features** | Any element: **move** (mousePressed + hold + drag), **delete** (select with pointer + a delete function — button or key), **resize** (grab a corner + drag; mousePressed) — *"need to introduce a Chain of Responsibility"* | code, checked orally | To pass VG criteria you must introduce a CoR |
| **Muntlig examination** | Demonstrate/explain in **Eclipse**; Labb 4 both increments are the basis | oral | Eclipse usage required; labb 4 is the basis for the exam |

## How to run each lab (workflow, not answers)

**Universal loop** (you already built every piece of it in Chapters 1–19):
1. **Read the whole spec** once; copy the requirement sentences into a checklist file in your repo (`labbN/REQUIREMENTS.md`) with `- [ ]` boxes.
2. **Write down your open questions** before you design (you did this for the labs in Ch. 16, 17, 19 — continue). Bring them to supervision/tillfälle.
3. **Design small, review early**: produce the smallest diagram that answers one requirement, commit `.puml` + `.svg`, then expand. Get review from a peer or supervisor on v1 before polishing.
4. **Commit per meaningful step** with messages that say *what changed* (`labb1: design sequence for Save As; fixed boundary class`). Push.
5. **Self-review** against the checklist below before you call it done.

**Labb 1 (design-only) — order of work**
- Read the design-model example referenced from `ISGC08-examples` **fully** (the "one design sequence diagram, you need at least one per analysis" note refers to it). Then, without copying its content, note *its level of detail and naming style* — that's the target quality bar.
- Requirements checklist first; then use-case diagram (actor(s), the File menu actions + editing features).
- Class diagrams: analysis and design, each a separate diagram file, each captioned. Design must carry types, signatures, relationship attributes.
- Sequence diagrams: choose the scenarios (covering each use case/failure case that matters), draw the analysis versions, then the matching **design** versions. Count: #design ≥ #analysis.
- Write the README as the wiki: diagram captions, a sentence of explanation per diagram, definition-of-done against the spec, and a note for each requirement where it is shown.
- Self-review gate: diagram checklist below. **Remember: no source code at all.**

**Labb 2 (implement Labb 1)**
- Build from the design: layer packages (`model`/`controller`/`view` + `app`), **boundary interfaces** between layers, one boundary class per layer crossing (Ch. 11's rule and matrix).
- Implement the *spec features* against the screenshot/reference "notepad" behaviour: type text, cut/copy/paste (shortcuts must work; menu entries optional per spec), File menu New/Open/Save/Save As/Exit, unicode text files, and decide the optional extras (save-guard on Exit and Open, menu-selectable clip actions) — put each optional in your checklist as you finish it.
- Test by hand through the checklist of behaviours: each menu item, each shortcut, save→reopen, read-only file, unsaved-changes paths. Keep a `MANUAL-TEST.md` (click-walk script) — you'll re-run it on Labb 3 and 4.
- Commit early and often; tag/commit at a working state.

**Labb 3 (Factory + console View)**
- Clone Labb 2 into a **new Eclipse project** (git clone / new branch). Keep the Model untouched — if you have to touch the Model to add a console View, your boundary was leaky: that's the design lesson; note it.
- Implement the console View against the *same view boundary interface* (reading/showing a saved file + saving a new file are enough per spec; match the example dialogue in the spec).
- Put the startup view choice behind a **Factory** (Ch. 15: pick the flavour deliberately — what does the spec's "factory generates the View based on the choice" call for?). Keep the selection point in `app` only; the client code above must not know concrete views.
- Re-run the Labb 2 manual test script on both views where applicable; note the cases that are view-specific.

**Labb 4 inkr. 1 (Model only)**
- Requirements checklist: element kinds (line/rect/circle) and their 4 properties; Composite for the whole drawing; file save/load; Facade; engine adaptation; javadoc reading (Ch. 7).
- Decide the Model↔engine seam: can your elements implement/adapt to what the engine expects? Adapter (Ch. 16) vs making the Model match the engine — trade-offs, note your choice and why.
- Composite (Ch. 17): drawing = root composite; groups may or may not be required — decide from the spec and consequences. Persistence: what format? How is a composite tree serialised and rebuilt (per element attributes; tree structure)? Round-trip test with your own saved file.
- Facade (Ch. 18): the single Model doorway for Controller/View; goal-named methods; all internal classes hidden behind it.
- **Write a small test driver or JUnit smoke tests** for save→load round trip and drawing to the engine — that's the cheapest bug net for inkr. 2. Advance increment 1 is the **basis for the exam**.

**Labb 4 inkr. 2 (Controller + Swing View)**
- Build the View on your Chapters 9–10 knowledge: buttons/shape selection, thickness, colours, canvas, status; mouse to place and size elements (press/drag/release); auto-load at startup, save at exit.
- Controller: translates UI intents into Model Facade calls (no Model internals), decides what the View shows.
- Reuse your manual test script; add cases for each toolbar control + drawing interaction + start-with-saved-file + exit-save.
- Keep the **communication matrix** (Ch. 11, 18) for the final architecture and update it: one class per layer crosses a boundary.

**VG features (Chain of Responsibility)**
- Re-read your `notes/ch19-vg-questions.md` (criteria + 7 questions) and answer them in writing *before* code. Which handler objects, what's a "handled" result, chain order/topmost-first, how gestures (press→drag→release) become requests, where drag state lives, how a group/composite node participates, what unhandled does.
- Implement the three actions **on top of** the Composite structure (Ch. 19's structural idea: a chain over a tree of elements routing point/gesture requests to the first that can handle it) and the already-facaded Model. Use the CoR deliberately so you can *show* it (step-debug, like `CheckAuthority`).
- Delete and resize need to work on "any element" — including elements in groups if groups exist. Update the Model Facade API, and re-run the round-trip tests (save/load after moves).
- Prepare a 2-minute demo script for the oral exam: move, delete, resize; and the debug trace of the chain.

## Self-review gates

**Diagram gate (Labb 1 and any design work)**

- [ ] Every diagram: has a name, a caption saying its **type** (use-case/class/sequence) and **analysis or design**.
- [ ] Use-case: boundary, actors outside, use cases inside, associations plain lines, includes/extends justified (few), no flow arrows.
- [ ] Class (design): every attribute has a **datatype**; every method a **full signature** (visibility, return, typed params); relationship attributes shown; multiplicities at every association end; role labels where ambiguous; `>` navigability where it matters.
- [ ] Class (analysis): domain concepts only; multiplicities; no implementation types (or clearly "conceptual" ones).
- [ ] Sequence (design): lifelines are **real classes from the class diagram** (same names); messages match methods with matching signatures; activation bars; `alt/opt/loop` only with conditions; **one class per layer crosses** any boundary; **#design ≥ #analysis** and each analysis diagram has a matching design diagram.
- [ ] Cross-model consistency: every class in a sequence diagram appears in the class diagram; every called signature exists; every object `create`d is created by a message.
- [ ] Requirement traceability: each requirement sentence maps to at least one diagram/box; add a traceability table to README if useful.
- [ ] Literally check: **diagrams visible and readable in the GitHub markdown wiki** (rendered image embedded; `.puml` committed next to it; test the repo page in a private/incognito window to confirm the images load).
- [ ] **No code** in Labb 1's repo (spec is explicit).

**Code gate (Labb 2/3/4)**

- [ ] Layer packages exist; the boundary interface per layer crossing exists and is the only thing the other layer imports; grep for forbidden imports (`javax.swing` in `model/`, etc.).
- [ ] One class per layer crosses a boundary (communication matrix attached).
- [ ] All spec features demonstrated against your manual test list, including save/load round-trips.
- [ ] Facade methods are goal-named, return abstractions, and don't re-export internals.
- [ ] Adapter (if used) translates semantics, not just names; documented in README/javadoc.
- [ ] Composite tree: guard self/ancestor, children list unmodifiable, deterministic draw order, persistence preserves the tree.
- [ ] CoR (VG): unhandled semantics defined; order documented and tested; you can show the chain in a step-debug trace; each of move/delete/resize demonstrated.
- [ ] README shows how to run: JDK version, Eclipse run config, external jars (`Painter.jar`/drawingapi) on the build path; how to run from CLI if applicable.
- [ ] Git: history has meaningful commits (not one "init"), `.gitignore` excludes build output (`bin/`, `*.class`), no secrets; repo is accessible from a fresh clone (clone into a new folder and run — really).

**Exam rehearsal gate**

- [ ] You can open the project in Eclipse, run it, and show the lab 4 features without notes.
- [ ] You can explain the architecture from your class diagram: name the boundary Facade, the Composite, the Adapter, the VG Chain of Responsibility, what each protects you from.
- [ ] You can step-debug the chain and narrate handler order.
- [ ] You can answer the 10 oral questions below out loud in under ~3 min total.

## Oral examination prep

> Drill companion: **[oral-exam-simulator.md](../oral-exam-simulator.md)** — 30 questions with answer skeletons + escalations + weak-answer traps, a rapid-fire bank, a 25-minute mock exam script with examiner rules, and a scoring tracker. The 13 questions below are the *format* rehearsal; the simulator is the *substance* rehearsal. Start it in Round 1 (after Ch. 12–19), re-answer *Your code* questions after Labb 4 inkr. 1 and again after inkr. 2.

**Format**: muntlig examination on Labb 4 (both increments) with **Eclipse** mandatory. Expect: show/run the app; walk through the architecture; trace a click through the layers; change/trace something live; explain design choices; ask pattern theory and trade-offs; ask the VG features.

**What to prepare in Eclipse**

- A clean workspace: the project open, the class diagram open in a tab (rendered image or PlantUML view), README open, debug launch configuration ready with a breakpoint in a CoR handler.
- Working run of: startup with an existing saved drawing, drawing each element, changing thickness/colour, moving/deleting/resizing an element, exit-save.
- A quick *walk-through path*: `Main` → startup choice → Facade → Controller → View; and a mouse gesture: listener → Controller → Facade → CoR chain → Model → repaint.

**High-probability questions (answer these from memory — your notes have the material)**

1. What is a design pattern, and what is it *not*? (Ch. 12)
2. Why are there three pattern families, and which patterns did you use and where? (Ch. 15)
3. What does *this* class do? Where is the boundary class per layer? (Ch. 11/18)
4. Which class would you change if the View became a console view? Why doesn't anything else change? (Ch. 11, Labb 3)
5. Explain your Factory's trade-offs; which factory flavour did you pick and why? (Ch. 15)
6. Where is the Adapter, what are Target/Adaptee/Adapter, and what would happen without it? (Ch. 16)
7. How does your Composite draw the whole picture? Where's the recursion? What happens with overlapping elements/groups? (Ch. 17)
8. What is your Facade protecting the client from — and why isn't it a god class? (Ch. 18)
9. Why was Chain of Responsibility the right pattern for the VG features? What happens if nothing handles a request? Show me in a debug trace. (Ch. 19)
10. Name the trade-offs/liabilities of patterns you used. If you had to remove one pattern, which and what would break/improve? (Ch. 12, 15–19)
11. Which GRASP principles led to this responsibility assignment? (Ch. 13/14)
12. Show me a consistency path: class diagram box → code → method called from the sequence diagram. (Ch. 5)
13. Test/demo question: "Can you show that save and load round-trip?" / "What happens if the file is missing/corrupt?" (Ch. 20 code gate)

**Answer structure that scores**: *Intent one-liner → named participants with role labels → what would happen without it (naïve design) → one concrete benefit + one liability from your code → point at the class in Eclipse.* That mirrors GoF's own section order (Ch. 12).

**If they ask why not a simpler design**: agree, name the simpler alternative, say what changes if requirements grow — that's the "consequences" answer. And if you don't know: say what you'd check, don't bluff — the exam's aim is to see your reasoning.

## Exercises

**20.1 — Requirements extraction.** For each lab, copy the spec's requirement sentences into `labbN/REQUIREMENTS.md` as tick-boxes, plus a table `requirement → diagram/class` (traceability). Do this *before* designing. Include the VG criteria separately for Labb 4.

**20.2 — Read the reference example like an examiner.** Open the `ISGC08-examples` design-model example referenced by Labb 1. Make a checklist of what it shows that you must show too (diagram names/captions, analysis vs design labelling, attribute types, signatures, multiplicity, design-per-analysis count, README structure), and one thing it *doesn't* show that the spec still demands (e.g. their design count vs your required count). Deliverable: `notes/ch20-reference-checklist.md`. **No content copied into your own model.**

**20.3 — Diagram gate applied to your Labb 1.** Use the diagram gate checklist against your own repo: list each failed box, the diagram/file it fails in, and the fix. Commit URL + list in `notes/ch20-labb1-review.md`. Iterate until all boxes pass. Do this fresh (not from memory of "I think it's fine") by opening the GitHub repo page.

**20.4 — Communication matrix for the real architecture.** For your Labb 4 architecture (or Labb 2 if you're there), produce the class × class matrix, circle all cross-layer arrows, and verify the only ones are through the Facade. Record any leakage found and the fix as a commit message. Deliverable: `notes/ch20-comm-matrix.md`.

**20.5 — The 13 questions, out loud.** Write 2–4 sentence answers to the 13 oral questions using *your own* project's classes as the examples. Record yourself answering (phone voice memo is fine), listen back, cut filler and vague words. Deliverable: `notes/ch20-oral-answers.md` + one recording you'd be happy to have an examiner hear.

**20.6 — Eclipse demo rehearsal.** Time yourself: fresh Eclipse launch, run Labb 4, demo every feature (both increments + VG), step-debug the CoR chain, open the class diagram, point at the Facade boundary. Target under **5 minutes** without notes. Repeat twice on different days. Note anything that needed peeking at notes → turn it into a flashcard.

**20.7 — Failure-mode pre-mortem.** List the 8 most likely ways your lab 4 could fail in the exam/demo (crash on missing saved file, wrong window focus, accelerator not firing in the text area, CoR order surprises on overlapping elements, unicode file not loading, JAR not on build path in a fresh clone, ...). For each write: prevention, and a 30-second recovery you can do live. This is your "deploy-day" checklist.

**20.8 — What went wrong; what I'd tell myself.** After each lab: 5 lines in notes — the one design mistake, the one process win, the one thing you'd look up sooner in GoF/särtryck. At the end this is your personal study cheat sheet; it's also what you'll say when an examiner asks "what would you do differently?".

## Done when

- [ ] Each lab has `REQUIREMENTS.md` with tick-boxes and a traceability table.
- [ ] `notes/ch20-reference-checklist.md` lists what the example shows + what the spec still demands.
- [ ] My Labb 1 repo passes every diagram-gate box when *re-opened in the browser* (images load, captions present, #design ≥ #analysis).
- [ ] My lab code passes the code gate; a fresh clone runs in Eclipse.
- [ ] Communication matrix shows only the Facade crossing each layer boundary.
- [ ] I answered the 13 oral questions using my own classes, and rehearsed the Eclipse demo under 5 minutes twice.
- [ ] Failure-mode pre-mortem written and recovery moves rehearsed.
- [ ] Per-lab 5-line retro notes completed.
