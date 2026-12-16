# ISGC08 — Designmönster, Java och UML · Study Plan

A concrete, self-study plan for **ISGC08 Design Patterns, Java, and UML** (Karlstad University, 7.5 hp, grundnivå G2F).

**20 small chapters.** Each chapter has a short reading list, a cheat-sheet section, 5–8 doable exercises, and a "done when" checklist. Total ≈ **56 hours of study**.

> **Scope note:** This repo is *only* a study plan. It contains no solutions, no code, and no UML for the course laborations (Labb 1–4). Exercises use unrelated toy domains on purpose. The labs are where you apply the plan yourself.

---

## How to use this

1. Work top to bottom, one chapter per session. Don't skip the exercises — the course is examined on *doing* (model + code), not on reciting.
2. Keep a **notes repo** (separate from your lab repo), e.g. `isgc08-notes/`, with one markdown file per chapter and one `diagrams/` folder for your own `.puml` files.
3. Per chapter: **read → write 5–10 lines of notes in your own words → do the exercises → tick the checklist**.
4. Anything a chapter asks you to "write" goes in your notes repo as markdown. That doubles as practice for the documentation requirements in the labs.
5. When an exercise says *PlantUML*, produce the `.puml` file **and** a rendered `.svg`/`.png`, and embed the image in markdown. (See Chapter 1 — GitHub does *not* render PlantUML code blocks.)

Suggested pace:

| Pace | Duration | Chapters / week | Hours / week | Good for |
|---|---|---|---|---|
| **A — semester** | 10 weeks | 2 | ~5.5 h | Studying alongside other courses |
| **B — focused** | 6 weeks | 3–4 | ~9 h | One course at a time |
| **C — sprint** | 10 days | 2 / day | ~5.5 h / day | Catching up before the labs or the oral exam |

Suggested weekly rhythm (Pace A): one chapter on a weekday evening (2 h), one on the weekend (3.5 h with a 30 min recap of the previous chapter's checklist). Always re-do one old exercise from memory before starting a new chapter.

---

## Progress tracker

### Part 1 · Foundations & tools (repetition, ~27.5 h)

| # | Chapter | Hours | Course link | Done |
|---|---|---|---|---|
| 1 | [Course map & toolchain bootcamp](chapters/01-course-map-and-toolchain.md) | 2 | Modul 0 Steg 2 (Eclipse, Git/GitHub/Markdown, PlantUML) | [ ] |
| 2 | [OO theory, the Java way](chapters/02-oo-theory-the-java-way.md) | 3 | Modul 0 Steg 1 tutorial 1 | [ ] |
| 3 | [Use-case diagrams & writing the problem textually](chapters/03-use-case-modeling.md) | 2 | Modul 0 Steg 1 tutorial 2 | [ ] |
| 4 | [Class diagrams: analysis vs design](chapters/04-class-diagrams-analysis-vs-design.md) | 3 | Modul 0 Steg 1 tutorial 2 | [ ] |
| 5 | [Sequence diagrams](chapters/05-sequence-diagrams.md) | 2.5 | Modul 0 Steg 1 tutorial 2 | [ ] |
| 6 | [Java interfaces, abstract classes & polymorphism](chapters/06-java-interfaces-and-polymorphism.md) | 3 | Modul 0 Steg 1 tutorial 3 | [ ] |
| 7 | [Packages, Eclipse projects, JARs & javadoc](chapters/07-packages-jars-javadoc.md) | 2 | Modul 0 Steg 1 tutorials 4 & 9 | [ ] |
| 8 | [Collections, generics & the standard library](chapters/08-collections-and-generics.md) | 3 | Modul 0 Steg 1 tutorial 8 | [ ] |
| 9 | [Swing basics](chapters/09-swing-basics.md) | 3 | Modul 0 Steg 1 tutorials 5 & 6 | [ ] |
| 10 | [Event handling, listeners & mouse events](chapters/10-event-handling-and-mouse-events.md) | 3 | Modul 0 Steg 1 tutorial 7 | [ ] |

### Part 2 · Design & GRASP (Modul 1, ~11 h)

| # | Chapter | Hours | Course link | Done |
|---|---|---|---|---|
| 11 | [MVC & layered architecture](chapters/11-mvc-and-layered-architecture.md) | 3 | Genomgång 1–3, Labb 1–2 | [ ] |
| 12 | [Design principles & how to read a pattern](chapters/12-design-principles-and-reading-patterns.md) | 3 | GoF kap. 1, Genomgång 4 | [ ] |
| 13 | [GRASP part 1](chapters/13-grasp-part-1.md) | 2.5 | Genomgång 4 (särtryck) | [ ] |
| 14 | [GRASP part 2](chapters/14-grasp-part-2.md) | 2.5 | Genomgång 4 (särtryck) | [ ] |

### Part 3 · GoF patterns in focus (Modul 2, ~11.5 h)

| # | Chapter | Hours | Course link | Done |
|---|---|---|---|---|
| 15 | [GoF catalogue & Factory](chapters/15-gof-and-factory.md) | 3 | Modul 2 Steg 1, `example_factory` | [ ] |
| 16 | [Adapter](chapters/16-adapter.md) | 2 | Modul 2 Steg 2, `example_adapter` | [ ] |
| 17 | [Composite](chapters/17-composite.md) | 2 | Modul 2 Steg 3, `example_composite` | [ ] |
| 18 | [Facade](chapters/18-facade.md) | 2 | Modul 2 Steg 4, `example_MVC_Skier_GUI` | [ ] |
| 19 | [Chain of Responsibility](chapters/19-chain-of-responsibility.md) | 2.5 | Modul 2 Steg 5, `example_chain_of_responsibility` | [ ] |

### Part 4 · Laboration track (~6 h planning/self-review + lab work itself)

| # | Chapter | Hours | Course link | Done |
|---|---|---|---|---|
| 20 | [Lab track, VG criteria & oral exam](chapters/20-labs-and-oral-exam.md) | 6 | Labb 1–4, muntlig examination | [ ] |

---

## What the course actually examines (keep this visible)

Learning outcomes, and where the plan covers each:

| LÖ | Outcome | Chapters |
|---|---|---|
| 1 | Explain what design patterns are and how they are used | 12, 15–19 |
| 2 | Identify, analyse, model and document OO design problems textually and in UML | 2–5, 11, 13–14, 20 |
| 3 | Use design patterns in modelling work and in Java development | 15–19, 20 |
| 4 | Solve OO design problems by applying patterns in Java | 6–10, 15–19, 20 |

Course modules and what they demand from you:

- **Modul 0 (repetition)**: tutorials on OO theory, UML, Java interfaces, packages, Swing, events, collections, JARs. Ends with **Labb 1** — a *design-only* lab (UML for a Swing text editor: use cases, class diagrams, sequence diagrams for analysis + design, in a GitHub repo as markdown). No code in Labb 1.
- **Modul 1 (design)**: MVC, GRASP. **Labb 2** builds the designed app (MVC, one boundary class per layer, optional save-guard features). **Labb 3** clones it, adds a console view and picks the view with a Factory.
- **Modul 2 (GoF)**: Factory, Adapter, Composite, Facade, Chain of Responsibility. **Labb 4** = increments 1 and 2 (Model with Composite + Facade + file persistence; then Controller + Swing View). Labb 4 is the **basis for the oral examination**; the VG-level features (move / delete / resize any element) require a Chain of Responsibility.
- **Tools**: Eclipse (mandatory at the oral exam), git + GitHub, markdown `readme.md` as wiki, PlantUML or UMLet for UML, JUnit optional but useful for your own testing.

---

## Companion files

- [`resources.md`](resources.md) — every book chapter, tutorial and link used in the plan, in one place.
- [`templates/labb-selfreview.md`](templates/labb-selfreview.md) — generic self-review checklist for a UML model / MVC lab submission (use before supervision sessions).
- [`oral-exam-simulator.md`](oral-exam-simulator.md) — 30 oral-exam questions with answer skeletons, escalations and weak-answer traps, a 25-drill rapid-fire bank, a 25-minute mock exam script, and a scoring tracker. Use from Chapter 12 onward; final timed run in the week before the *muntlig examination*.

---

## Ground rules that save marks

- **Diagrams must be readable directly in the markdown wiki on GitHub.** PlantUML blocks are not rendered by GitHub — commit the rendered image and embed it. Label every diagram with a name *and* whether it is **analysis** or **design**.
- **Every analysis sequence diagram needs at least one design sequence diagram.** Labb 1 requires *at least one* design sequence diagram per analysis one.
- **One class per layer may talk in or out of that layer.** Draw the cycle/sequence to prove it, not just the class boxes.
- **Attributes carry datatypes; methods carry full signatures; relationship attributes are shown.** A class box with just names is not a design class diagram.
- **Eclipse at the oral exam**, even if you code elsewhere.

*Reading links verified 2026-12-16. The course tree (Canvas / kursträd) is always authoritative for screencasts, tutorials and the Larman GRASP excerpt.*
