# Chapter 1 — Course map & toolchain bootcamp

**Part:** Foundations · **Est. time:** 2 h · **Course link:** Modul 0 Steg 2 (Eclipse, Git/GitHub/Markdown, PlantUML)

## Goals

- Know exactly what the five deliverables are (Labb 1–4 + oral exam) and what each demands.
- Have a working loop: **write `.puml` → render → embed in markdown → commit → push**.
- Have Eclipse configured for a Java project with a working JDK.

## Reading

- The kursplan (learning outcomes 1–4) and the course tree: skum through every module heading once. 20 min.
- Eclipse download page + the course's Eclipse intro video: <https://www.eclipse.org/downloads/packages/> (choose *Eclipse IDE for Java Developers*). 15 min.
- PlantUML getting-started: <https://plantuml.com/> and the Eclipse integration page <https://plantuml.com/eclipse>. 20 min.
- Git basics (course's "E-kurs" + local git blog post in the course tree), skim: `init`, `status`, `add`, `commit`, `log`, `push`, `pull`. 20 min.
- Markdown: <https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax>. 10 min.
- Your own copy of README.md in this repo — the "Ground rules" section. 5 min.

## Cheat sheet

**The deliverables**

| # | What | Examined? | Type |
|---|---|---|---|
| Labb 1 | UML model of a Swing text editor: use-case, class, sequence diagrams, analysis + design, in a GitHub repo (markdown wiki). **Design only, no code.** | no submission/redovisning — practice, but feeds everything after | design |
| Labb 2 | Build the designed text editor: MVC, defined interfaces, text-file save/load, menus, minimal per-layer boundary | no submission — practice | code |
| Labb 3 | Clone Labb 2 → add console View, choose View via a **Factory** at startup | no submission — practice | code |
| Labb 4 inkr. 1 | **Model** layer of a drawing program: Composite tree of line/rect/circle elements with coordinates, line thickness, line colour, fill colour; save/load to file; Facade toward other layers; drawing API or Adapter | **yes — basis for oral exam** | code |
| Labb 4 inkr. 2 | Full GUI drawing program: Controller + Swing View, buttons/mouse to choose figure, thickness, colour, placement, size; auto load at start / save at exit; Facade between layers | **yes** | code |
| VG features | Move any element, delete any element, resize any element → requires **Chain of Responsibility** | **yes**, oral exam | code |
| Muntlig examination | You demo/explain in **Eclipse** | **yes** | oral |

**The habits that pay off later**

- One GitHub repo for all labs (`labb1/`…`labb4/` subfolders or separate repos; the course text suggests one repo containing all labs, used as the Eclipse workspace).
- Commit small and often; commit message says *what changed*, e.g. `labb1: add analysis sequence diagram for Open file`.
- Diagrams live as `.puml` sources **and** rendered `.svg` next to them.
- Eclipse workspace: `~/eclipse-workspace`. Your JDK is Temurin 25 — point Eclipse at it.

## Exercises

**1.1 — Deliverable map.** In your notes repo, copy the deliverables table above into `notes/course-map.md` and add two columns: *Deadline/tillfälle* and *Confidence (1–5)*. Fill it from the course tree/schedule. Deliverable: `notes/course-map.md`.

**1.2 — Toolchain smoke test.** Install/launch Eclipse, confirm *Window > Preferences > Java > Installed JREs* shows a JDK, create a throwaway Java project `HelloToolchain`, print your name, run it. Then run the same class from the terminal with `java`/`javac`. Deliverable: a successful run output pasted into your notes.

**1.3 — Render a diagram from the CLI.** Download `plantuml.jar` into `~/tools/`. Create `diagrams/hello.puml`:

```plantuml
@startuml
Alice -> Bob : hello toolchain
@enduml
```

Run `java -jar ~/tools/plantuml.jar -tsvg diagrams/hello.puml`. Confirm `hello.svg` appears. Deliverable: `hello.svg` committed.

**1.4 — Embed in the wiki.** Create a `README.md` in your notes repo with an `## Diagrams` heading, embed `hello.svg` with `![Hello](diagrams/hello.svg)`, add a caption line `*Demo · sequence diagram · smoke test*`, push, and view the repo page on GitHub. Confirm the image shows (if it doesn't, check the relative path and that the file was committed).

**1.5 — Install the Eclipse PlantUML plugin (optional but recommended).** *Help > Install New Software…* → update site <https://plantuml.github.io/plantuml-eclipse/> → install *PlantUML Feature* + *PlantUML Library Feature* → restart → *Window > Show View > PlantUML*. Open `hello.puml` and confirm the preview renders. If install fails offline, note that you'll use the CLI instead and move on.

**1.6 — Note the diagram-in-markdown trap.** Write three sentences in your notes explaining why `plantuml` fenced blocks won't show on GitHub and what you must commit instead. Keep this note; it will be your rule for Labb 1.

**1.7 — Repo layout decision.** Decide and write down the folder layout for (a) your notes repo and (b) your labb repo. Include where `.puml` sources, rendered images, and Eclipse workspace go. Check that the labb layout is compatible with "use the repo folder as the Eclipse workspace".

## Done when

- [ ] I can name all five deliverables and which ones are examined.
- [ ] Eclipse runs a Java 25 project on this machine.
- [ ] `java -jar plantuml.jar -tsvg x.puml` produces `x.svg`.
- [ ] An embedded `.svg` in a pushed README renders on GitHub.
- [ ] `notes/course-map.md` exists with confidence scores.
