# Labb 1 — UML model of a text editor (design only)

> **Do after:** lessons 00–05 (repos + markdown, OO theory, use cases, class diagrams, sequence diagrams).
> **No submission.** This lab is for your own learning — but it is the rehearsal for the UML the oral exam asks you about.
> **Docs:** the `ISGC08-examples` repo (read the design-model example referenced by the spec), `resources.md`.

## First 15 minutes (do this now)

Start the lab by doing only this. Stop after it; the design work starts next session.

1. **Make the lab folder** inside your course folder:
   ```bash
   D="$HOME/Documents/Skola/ISGC08 java och UML"
   mkdir -p "$D/labb1/diagrams" "$D/labb1/notes"
   cd "$D/labb1" && git init -b main
   ```
   (Reusing one repo for all labs? Skip `git init` and just add a `labb1/` folder to it.)
2. **Copy the requirements** from the table below into `REQUIREMENTS.md` in the lab folder — one `- [ ]` line per row (R1–R9). That's your map for the whole lab.
3. **Look at the teacher's example** for 5 minutes: open the cloned `ISGC08-examples/example_MVC_Skier/src/use-case-analysis.pu` in SproutStudio. Don't copy it — just notice it is plain PlantUML text with a file name that says what it is.
4. **Write 3 questions** you want answered at supervision in `notes/questions.md` (about the spec — e.g. whether a save-guard is its own use case).

**Done when:** the folder exists, `REQUIREMENTS.md` has 9 checkboxes, `notes/questions.md` has 3 questions. Nothing is designed yet — that's next session, starting with the use-case diagram.


---

## What you produce

A GitHub repo containing **a complete UML model** of a notepad-like Swing text editor — **analysis and design** — written as markdown with diagrams that render on the repo page.

**No source code.** Design only.

## Requirements (from the kursplan)

| # | Requirement |
|---|---|
| R1 | Base it on the course's design-model example in `ISGC08-examples`. Read that example fully first. |
| R2 | **Use-case diagram**: actors, use cases, boundary, `<<include>>`/`<<extend>>` where justified. |
| R3 | **Class diagrams**: all attributes with datatype, all methods with full signatures, all relationship attributes. |
| R4 | **Sequence diagrams** showing the interface between the objects and the MVC layers. |
| R5 | **Analysis and design** versions; every diagram labelled with a **name** and whether it belongs to **analysis** or **design**. |
| R6 | **At least one design sequence diagram for every analysis sequence diagram.** |
| R7 | Diagrams are **visible and readable directly in the markdown wiki** (`readme.md` on GitHub is enough — no need to enable wiki). |
| R8 | The editor's features to model (from the spec): write text; cut/copy/paste via **Ctrl-X / Ctrl-C / Ctrl-V**; **File** menu: New, Open, Save, Save As, Exit; save/load text files (unicode). |
| R9 | Design must follow **MVC** with **defined interfaces** — one class per layer boundary may communicate in/out. |

Optional (from the spec's "think about" list): prompt to save on Exit / Open when there are unsaved changes; Cut/Copy/Paste selectable in the menu.

## Build plan (5–8 h)

1. **Requirements** (20 min): copy R2–R9 into `REQUIREMENTS.md` as checkboxes. Write any questions for the supervisor.
2. **Use cases** (45 min): one use-case diagram; one written use-case description for a main flow (Open/Save/Edit).
3. **Analysis pass** (1.5 h): analysis class diagram (concepts, multiplicities, relationship attributes only); then **analysis sequence diagram per main scenario**.
4. **Design pass** (2 h): design class diagram (visibility, Java types, full signatures, boundary interfaces); then a **design sequence diagram for each analysis one** — with real class names, real method signatures, the MVC layer crossings.
5. **Repo + wiki** (45 min): README as the wiki page; every diagram embedded as a `.svg`/`.png` with a caption that names its type and analysis/design; `.puml` sources committed next to them.
6. **Self-review** (45 min): run the diagram gate in `templates/labb-selfreview.md` against the live GitHub page.

## Self-check gate

- [ ] Every diagram: name + type + **analysis/design** in the caption, and renders on GitHub.
- [ ] `#design sequence ≥ #analysis sequence` — counted, not assumed.
- [ ] Design class diagram: every attribute typed, every method a full signature, every relationship has multiplicities.
- [ ] Only **one class per layer** crosses a layer boundary in the design diagrams.
- [ ] Every class in a sequence diagram exists with the same name in the class diagram, and every message matches a real signature.
- [ ] No code anywhere.

## There is no solution in this repo

Deliberately. The design is the exam-basis for later labs and the oral exam. If you want feedback, take your README link to supervision/tillfällen with 3 specific questions (see lesson 20).
