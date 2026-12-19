# Labb 4 inkr. 1 — Model layer of a drawing program

> **Do after:** lessons 15–16 (Factory, Adapter), plus lessons 06–08.
> **This is the basis for the oral exam.** You must be able to demo and explain every class here.
> **Docs:** `ISGC08-drawingapi` (wiki + `doc/` javadoc — read it like lesson 07 taught you), lesson 17 (Composite), lesson 18 (Facade), lesson 20.

## First 15 minutes (do this now)

1. **Read the drawing engine's docs** (5–10 min): <https://github.com/karlstad-business-school/ISGC08-drawingapi> — read the README on that page (and `doc/index.html` if you got the engine as a jar). Write down the names it gives you: `DrawingPanel`, `DrawingUtil` (`drawCircle`, `drawRect`, `drawLine`), and the base class `DrawingShape` your figures must extend.
2. **Write 3–5 questions** in `notes/labb4-questions.md` — questions you must answer before designing, not answers. E.g.: what methods does the engine call on my `DrawingShape` subclass? What are the coordinates relative to? What does `null` fill colour mean? Where does an Adapter fit? Where do I get the engine jar (course tree → Labb 4)?
3. **Create the Eclipse project** `labb4` (File ▸ New ▸ Java Project, no module-info) with packages `model` and `app`.
4. **Add the engine jar** (once you've downloaded it from the course tree): right-click project ▸ **Build Path ▸ Configure Build Path ▸ Libraries ▸ Add External JARs…** → the jar → *Apply and Close*. If you don't have the jar yet, that's question #5 for supervision.

**Done when:** `notes/labb4-questions.md` has 3–5 questions, an empty `labb4` project with `model` + `app` exists, and the engine jar is added (or noted as a question). Don't design the element classes yet.


---

## What you build

**Only the Model layer** of a drawing program — the structure behind a simple Visio-like tool. No View, no Controller yet.

Elements you can draw: **line, rectangle, circle**. Each element has:

| Property | Meaning |
|---|---|
| coordinates | position/size on the drawing |
| line thickness | stroke width |
| line colour | colour of the stroke |
| fill colour | colour inside the shape |

The whole drawing must be stored with **Composite**, saved to and loaded from a file, and exposed through a **Facade** that is the only communication between Model and the other layers.

## Requirements (from the kursplan)

| # | Requirement |
|---|---|
| R1 | Implemented per the Modul 1 directives (layers, interfaces, boundary classes). |
| R2 | Drawing built with **Composite** (a drawing/group holds its parts uniformly). |
| R3 | The three element kinds, each with the 4 properties above. |
| R4 | The drawing can be **saved to a file** and **loaded from a file**. |
| R5 | Use the provided **drawing engine** (`ISGC08-drawingapi`); you may adapt the engine if needed. |
| R6 | Use/A**dapt** between your Model and what the engine expects. |
| R7 | Use a **Facade** for communication between Model and the other layers. |

## Build plan (6–10 h)

1. **Read the engine docs** (45 min): wiki page + `doc/index.html`. Write: entry points, what it calls, what you call. What interface does it expect from your elements?
2. **Requirements + questions** (20 min): copy R2–R7 to `REQUIREMENTS.md`. Write down your design questions (from lesson 17 exercise 9).
3. **Element model** (1.5 h): element abstraction + the three leaves with the 4 properties; a composite container holding children; recursion.
4. **Engine seam** (1.5 h): how your model draws through the engine — implement its expected interface directly or add an Adapter (lesson 16). Record the choice + why.
5. **Persistence** (1.5 h): save the whole tree to a file; load it back. Round-trip test.
6. **Facade** (1 h): goal-named methods (add element, remove element, load, save, get drawing) — hide all internals.
7. **Smoke tests** (1 h): save→load round trip; draw to the engine; every element kind.

## Self-check gate

- [ ] Composite: client calls `draw()` on the root and every leaf draws itself.
- [ ] All three elements implement the element abstraction; all 4 properties present.
- [ ] Save/load round-trips a mixed drawing (line + rectangle + circle) exactly.
- [ ] Engine is either implemented directly or behind an Adapter — you can explain which.
- [ ] Facade is the only Model class the other layers would need to know.
- [ ] No Swing imports in the Model packages.

## There is no solution here

The structure (how many classes, how groups relate to elements, file format) is the design work. Lesson 17's toy menu tree and lesson 18's toy theater show the pattern mechanics on unrelated domains.
