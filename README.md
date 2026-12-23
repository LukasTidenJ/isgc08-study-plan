# ISGC08 — Designmönster, Java och UML: a 20-lesson course

This is a self-study course for **ISGC08 Designmönster, Java och UML** (7.5 hp, Karlstad University). It works the way you already study C#/WinForms: **one small idea per lesson**, a tiny thing you type or draw, one exercise, then the solution to compare against, then two check-yourself questions.

**The rule:** you do the work before you look at the solution. The solution is for comparison, not copying. If you cannot explain a box or a line, it is not yours yet.

> This repo contains **no lab design and no lab code.** Labb 1–4 are yours to build — that is what the oral exam tests. The lessons and exercises use small, unrelated toy domains on purpose.

---

## Start here

1. **JDK** — Java 25 is already on this machine (`java -version`). Any JDK 17+ works.
2. **Eclipse IDE for Java Developers** — <https://www.eclipse.org/downloads/packages/>. **All the Java in lessons 02–19 is written and run in Eclipse** (right-click ▸ Run As ▸ Java Application — no `javac`/`java` in a terminal). Eclipse is also **required** at the oral exam, so you're using it from day 1.
3. **git + GitHub** — installed (`git 2.54`, `gh` signed in as `LukasTidenJ`).
4. **Diagrams** — **SproutStudio** (already installed and the default app for `.puml`): open the `.puml` and use **menu ▸ Export ▸ SVG** — the `.svg` lands next to it. (The PlantUML engine is also at `~/tools/plantuml.jar`; optional Eclipse plugin: <https://plantuml.github.io/plantuml-eclipse/>.)
5. **Clone this repo** (already at `~/Documents/Skola/ISGC08 java och UML/isgc08-study-plan`):
   ```bash
   git clone git@github.com:LukasTidenJ/isgc08-study-plan.git
   cd isgc08-study-plan
   ```

### Your working folders on this machine

These are the exact paths the lessons use. The folder name contains a **space**, so quote every path in the terminal:

| What | Path |
|---|---|
| **Notes repo** (root: `README.md`, `notes/`) | `~/Documents/Skola/ISGC08 java och UML` |
| **Diagrams** (every `.puml` + rendered `.svg`) | `~/Documents/Skola/ISGC08 java och UML/diagrams` |
| **`plantuml.jar`** | `~/tools/plantuml.jar` |
| **Eclipse project `playground`** (all lesson Java; one package per lesson) | `~/eclipse-workspace/playground` |
| This study plan (own repo, ignored by your notes repo) | `~/Documents/Skola/ISGC08 java och UML/isgc08-study-plan` |

Render a diagram: open the `.puml` in SproutStudio ▸ menu ▸ **Export ▸ SVG** — the `.svg` lands next to the `.puml`. (The same thing from a terminal, if you ever want it: `java -jar ~/tools/plantuml.jar -tsvg "$HOME/Documents/Skola/ISGC08 java och UML/diagrams/hello.puml"`.)

6. **Barely know Java?** You need no Java at all before lesson 02 — it starts with a 5-line `Hello` program and adds **one thing per step**; the Java lessons 06–19 are the same kind of build-along. Keep [`java-primer.md`](java-primer.md) open in a tab and read a section when a lesson links to it (arrays, `List`, lambdas, `toString`/`equals`, reading compiler errors). Eclipse clicks are in [`eclipse-basics.md`](eclipse-basics.md); error messages are in [`troubleshooting.md`](troubleshooting.md).
7. **Never drawn a UML diagram before? Start with [`lessons/00-uml-from-zero.md`](lessons/00-uml-from-zero.md).** It's 25 minutes of just *looking* at three pictures — no software, no syntax. Then open **`lessons/01-setup-and-first-diagram.md`** and follow it. Do not read ahead.

If setup fails, the troubleshooting list at the bottom of lesson 01 covers the usual suspects. Do not install anything else yet.

---

## How a lesson works

Every lesson has the same shape:

| Part | What you do |
|---|---|
| **Start in 2 minutes** | One tiny concrete action at the top of each lesson — do it before you read anything. It removes the "where do I even begin" step. |
| **The idea** | Read 3–5 short paragraphs. One new concept only. |
| **Type it** | Make the small example yourself — a `.puml` diagram or a Java class. Render it in SproutStudio (Export ▸ SVG) or run it in Eclipse (right-click ▸ Run As ▸ Java Application). Change one thing. |
| **Exercise** | Build one slightly bigger thing using only what you have learned. |
| **Solution** | Compare after you finish. Read the **Why it works** bullets. |
| **Check yourself** | Two quick questions with answers. |
| **You can now…** | 3–4 capabilities from the lesson. Say each one out loud without notes; if one won't come, re-read the section it came from. |

A lesson takes **20–60 minutes** (a few pattern lessons take ~60–75). If a lesson feels long, stop after **Type it** and come back — the exercise will still be there.

Don't skip **Type it**. Reading UML and reading Java feel like learning; drawing it and typing it is learning.

---

## Need more reps?

Every lesson has **3 extra exercises** in [`exercises/`](exercises/README.md), with complete solutions at the bottom of each page. Same rule as the lessons: an exercise for lesson 12 uses only lessons 01–12, never anything later.

Use them when the lesson exercise felt short, or when you want one more rep before a lab. Optional, no deadlines.

---

## The 21 lessons (00–20)

### Part 1 — Tools and foundations (lessons 00–05)

> **Go slow here.** Lessons 00–05 assume you have never seen a UML diagram. Lesson 00 is reading only; lesson 01 is just getting one picture onto GitHub; lessons 03–05 each build **one diagram type, one small step at a time**. If a lesson feels like too much, stop after *Type it* and come back tomorrow.
>
> **And the Java lessons assume no Java.** Lesson 02 starts with a 5-line program and adds one OO word per step; lessons 06–10 each start with the smallest file that runs and grow it step by step; 11–19 keep the same rhythm. Every `Type it` block is meant to be typed into Eclipse and run (right-click ▸ Run As ▸ Java Application) **before** you read the next step. There are no terminal compile/run commands anywhere in the Java lessons: each lesson uses its own package (`lesson02`, `lesson06`, …) inside the Eclipse project `playground` — see [eclipse-basics.md](eclipse-basics.md).

| # | Lesson | You make | Done |
|---:|---|---|---|
| 00 | [UML from zero](lessons/00-uml-from-zero.md) | Read three diagram types (no software) | [ ] |
| 01 | [Setup and first diagram](lessons/01-setup-and-first-diagram.md) | One `.puml` → `.svg` picture shown in a GitHub README | [ ] |
| 02 | [OO theory, the Java way](lessons/02-oo-theory-the-java-way.md) | `Hello` → `Dog` → `AnimalDemo` → an `Account` hierarchy, one word at a time | [ ] |
| 03 | [Use-case diagrams](lessons/03-use-cases-and-writing-the-problem.md) | Your first use-case diagram, built line by line + one written use case | [ ] |
| 04 | [Class diagrams: analysis vs design](lessons/04-class-diagrams-analysis-vs-design.md) | One class box → attributes → methods → a line: pet clinic, analysis + design | [ ] |
| 05 | [Sequence diagrams](lessons/05-sequence-diagrams.md) | Two columns → answer arrow → `alt`: ATM withdrawal, analysis + design pair | [ ] |

**Checkpoint:** Labb 1 is a design lab — start it after lesson 05 (see [`labs/labb1-design-model.md`](labs/labb1-design-model.md)).

### Part 2 — Java you need for the labs (lessons 06–10)

| # | Lesson | You make | Done |
|---:|---|---|---|
| 06 | [Interfaces, abstract classes, polymorphism](lessons/06-interfaces-abstract-polymorphism.md) | `Payable` interface + polymorphic total | [ ] |
| 07 | [Packages, JARs & javadoc](lessons/07-packages-jars-javadoc.md) | A runnable JAR + your own javadoc HTML (Eclipse export dialogs) | [ ] |
| 08 | [Collections and generics](lessons/08-collections-and-generics.md) | Sort, dedupe, look up, dispatch | [ ] |
| 09 | [Swing basics](lessons/09-swing-basics.md) | A window with menu, text area, status bar | [ ] |
| 10 | [Events, listeners and mouse](lessons/10-events-and-mouse.md) | Drag a rectangle on a canvas | [ ] |

**Checkpoint:** [Labb 2 — text editor implementation](labs/labb2-text-editor.md) after lesson 10.

### Part 3 — Design, MVC and GRASP (lessons 11–14)

| # | Lesson | You make | Done |
|---:|---|---|---|
| 11 | [MVC and layered architecture](lessons/11-mvc-and-layers.md) | A 3-layer counter app + role diagram | [ ] |
| 12 | [Design principles and how to read a pattern](lessons/12-design-principles-and-reading-patterns.md) | SOLID fixes + your pattern worksheet | [ ] |
| 13 | [GRASP part 1](lessons/13-grasp-part-1.md) | Parking garage responsibilities | [ ] |
| 14 | [GRASP part 2](lessons/14-grasp-part-2.md) | Vending machine, protected variations | [ ] |

**Checkpoint:** [Labb 3 — console view + Factory](labs/labb3-console-view-factory.md) after lesson 14.

### Part 4 — The five GoF patterns (lessons 15–19)

| # | Lesson | You make | Done |
|---:|---|---|---|
| 15 | [GoF catalogue and Factory](lessons/15-gof-and-factory.md) | Simple Factory → Factory Method card payments | [ ] |
| 16 | [Adapter](lessons/16-adapter.md) | Legacy logger adapter, units translated correctly | [ ] |
| 17 | [Composite](lessons/17-composite.md) | Nested menu tree with a recursion guard | [ ] |
| 18 | [Facade](lessons/18-facade.md) | `TheaterFacade` with three goal methods | [ ] |
| 19 | [Chain of Responsibility](lessons/19-chain-of-responsibility.md) | Expense approval chain + step-debug trace | [ ] |

**Checkpoints:** [Labb 4 inkr. 1 — Model](labs/labb4-inkr1-model.md) after lesson 15–16 and [Labb 4 inkr. 2 + VG — GUI and VG features](labs/labb4-inkr2-gui-vg.md) after lesson 19.

### Part 5 — The exam

| # | Lesson | You make | Done |
|---:|---|---|---|
| 20 | [Lab track, self-review and oral exam](lessons/20-lab-track-and-oral-exam.md) | Checklists, a 5-minute Eclipse demo, oral answers | [ ] |

---

## Checkpoints (labs)

The four course laborationer, written the way the labs are written in your C# course: **what you build, the requirements, a build plan, and a self-check gate.** No solutions — the designs and code are yours.

| Lab | What | When | Page |
|---|---|---|---|
| Labb 1 | UML model of a text editor (design only, no code) | after lesson 05 | [labb1-design-model.md](labs/labb1-design-model.md) |
| Labb 2 | Implement the text editor (MVC, files, shortcuts) | after lesson 10 | [labb2-text-editor.md](labs/labb2-text-editor.md) |
| Labb 3 | Clone Labb 2, add console View + Factory choice | after lesson 14 | [labb3-console-view-factory.md](labs/labb3-console-view-factory.md) |
| Labb 4 inkr. 1 | Model layer of a drawing program (Composite, Facade, persistence) | after lesson 15–16 | [labb4-inkr1-model.md](labs/labb4-inkr1-model.md) |
| Labb 4 inkr. 2 | Controller + Swing View + VG features (Chain of Responsibility) | after lesson 19 | [labb4-inkr2-gui-vg.md](labs/labb4-inkr2-gui-vg.md) |

---

## Course examples you'll need (from lesson 11 on)

Lessons 11 and 15–19 read the official course example repo. Clone it once into your course folder now (it sits next to this repo, and is git-ignored in your notes repo):

```bash
cd "$HOME/Documents/Skola/ISGC08 java och UML"
git clone https://github.com/karlstad-business-school/ISGC08-examples.git
```

## Companion files

- [`java-primer.md`](java-primer.md) — **"Java you need"**: the extra Java syntax the lessons use (arrays, `List`, lambdas, `record`, `switch`, reading a compiler error). Keep it open in a tab while doing lessons 02–10.
- [`eclipse-basics.md`](eclipse-basics.md) — the 10 minutes of Eclipse you need: create project/package/class, **run with Run As ▸ Java Application**, export JAR/javadoc, add a JAR, debug.
- [`troubleshooting.md`](troubleshooting.md) — "when it doesn't work": every common error message (Eclipse, PlantUML, GitHub, terminal) and its fix.
- [`quiz.html`](quiz.html) — **60-question self-test** (4 parts, instant score, weak-spot list, best score remembered). Open the file in your browser — works offline. Good after lesson 19, and again the week before the oral exam.
- [`diagrams/`](diagrams) — every diagram shown in the lessons, pre-rendered to `.svg` (with its `.puml` source next to it) so the pictures show on GitHub. (This is *this* repo's pictures; your own work goes in your notes repo's `diagrams/` folder.)
- [`exercises/README.md`](exercises/README.md) — the extra exercises (3 per lesson), with the "only lessons 00–NN" rule.
- [`resources.md`](resources.md) — every book chapter, tutorial and link in one place.
- [`oral-exam-simulator.md`](oral-exam-simulator.md) — 30 oral-exam questions with answer skeletons + a rapid-fire bank + a 25-minute mock exam script.
- [`templates/labb-selfreview.md`](templates/labb-selfreview.md) — generic requirement-traceability + UML + code review gate to copy into your lab repo.

---

## Six rules the examiner checks

1. **Diagrams must be visible in the GitHub markdown.** GitHub does not render `plantuml` blocks — commit a rendered `.svg`/`.png` and embed it with `![...](diagrams/x.svg)`.
2. **Every diagram has a caption** naming its type (use-case / class / sequence) and whether it is **analysis** or **design**.
3. **One design sequence diagram per analysis sequence diagram** (or more).
4. **One class per MVC layer may communicate across that layer's boundary.** Draw it, don't just say it.
5. **Design class diagrams:** every attribute has a datatype, every method a full signature, every relationship has multiplicities or a reason not to.
6. **Eclipse at the oral exam**, even if you code somewhere else.

*The course tree (Canvas) is always authoritative for the screencasts, tutorials and the Larman GRASP excerpt. This plan links them by name.*
