# Resources

One place for every reading referenced by the lessons. The course tree (Canvas) remains authoritative — it has the screencasts and the linked tutorials the course means.

## Course material (authoritative)

| Item | Where | Used in |
|---|---|---|
| Course plan (kursplan ISGC08) | Canvas | all |
| Course tree — Modul 0 tutorials & Steg 2 tooling | Canvas, `Moduler` | 1–10 |
| Screencasts `Genomgång 1–6`, Modul 2 screencasts | Canvas, `Moduler > Screencasts` | 11–19 |
| GRASP excerpt from *Applying UML and Patterns* (Larman) | Canvas, `Filer` | 13, 14 |
| Course example repo | <https://github.com/karlstad-business-school/ISGC08-examples> — clone: `cd "$HOME/Documents/Skola/ISGC08 java och UML" && git clone https://github.com/karlstad-business-school/ISGC08-examples.git` | 11, 15–19, 20 |
| Drawing API (for Labb 4 inkrement 1) | <https://github.com/karlstad-business-school/ISGC08-drawingapi> | 20 |

Folders/branches in `ISGC08-examples` mentioned in the course text: `Example_MVC_Skier`, `Example_MVC_Skier_GUI`, `example_factory`, `example_adapter`, `example_composite`, `example_chain_of_responsibility` (branch), plus the design-model example referenced by Labb 1's specification.

## Books

| Book | Where you get it | Use |
|---|---|---|
| **GoF**: Gamma, Helm, Johnson, Vlissides — *Design Patterns: Elements of Reusable Object-Oriented Software* | You have the EPUB in your course folder | Ch. 1 in lesson 12; individual patterns in lessons 15–19; Ch. 2 (Lexi case study) as optional depth |
| **Larman** — *Applying UML and Patterns* | GRASP excerpt on Canvas (särtryck) | Lessons 13–14; UML chapters as optional reference for lessons 3–5 |
| **Head First Design Patterns** (optional) | Library / second-hand | A friendlier second pass for Factory, Adapter, Composite, Facade, Chain of Responsibility |

GoF chapters, mapped to the lesson that reads them:

- Ch. 1 *Introduction* — what a pattern is, how to describe/select/use one (§1.1–1.6).
- Ch. 2 *A Case Study: Designing a Document Editor* — optional, good for seeing patterns interact (Widgets/Factories, Composition).
- Ch. 3 *Creational Patterns* — Factory Method, Abstract Factory.
- Ch. 4 *Structural Patterns* — Adapter, Composite, Facade.
- Ch. 5 *Behavioral Patterns* — Chain of Responsibility.
- Each pattern chapter: **Intent, Motivation, Applicability, Structure, Participants, Collaborations, Consequences, Implementation, Sample Code, Known Uses, Related Patterns**. Lessons 15–19 make you read all of these sections, not just Structure.

## Java tutorials (Oracle)

Start from the root pages below; the course links specific lessons from them.

- Learning the Java Language — <https://docs.oracle.com/javase/tutorial/java/index.html>
  - Classes and Objects — <https://docs.oracle.com/javase/tutorial/java/javaOO/index.html>
  - Interfaces and Inheritance — <https://docs.oracle.com/javase/tutorial/java/IandI/index.html>
  - Packages — <https://docs.oracle.com/javase/tutorial/java/package/index.html>
  - Generics — <https://docs.oracle.com/javase/tutorial/extra/generics/index.html>
- Collections — <https://docs.oracle.com/javase/tutorial/collections/index.html>
- Packaging Programs in JAR Files — <https://docs.oracle.com/javase/tutorial/deployment/jar/index.html>
- Creating a GUI With Swing — <https://docs.oracle.com/javase/tutorial/uiswing/index.html>
  - Writing Event Listeners — <https://docs.oracle.com/javase/tutorial/uiswing/events/index.html>
  - General Information about Writing Event Listeners — <https://docs.oracle.com/javase/tutorial/uiswing/events/generalrules.html>
  - Low-Level Events: Mouse Events — <https://docs.oracle.com/javase/tutorial/uiswing/events/mouselistener.html>

Note on the course's "grund vs fördjupning" marking: grund is what you must be able to use, fördjupning is extra understanding. For tutorial 9 (JAR files), the "applets" part of the fördjupning is legacy Java — you can skip applets; JARs as *applications* (manifest, `java -jar`, classpath) is the part you need.

## Tools

| Tool | Link / install | Notes |
|---|---|---|
| JDK | `java -version` already works on this machine (Temurin 25) | Eclipse needs a JRE/JDK configured in *Window > Preferences > Java > Installed JREs* |
| Eclipse IDE for Java Developers | <https://www.eclipse.org/downloads/packages/> | **Where all lesson Java is written and run** (lessons 02–19), and required at the oral exam. Workspace here: `~/eclipse-workspace`. Clicks: [eclipse-basics.md](eclipse-basics.md) |
| PlantUML Eclipse plugin | Update site: <https://plantuml.github.io/plantuml-eclipse/> via *Help > Install New Software…* (also on Marketplace as "PlantUML plugin") | Lets you edit `.puml` and preview in the *PlantUML* view |
| SproutStudio | Already installed; default app for `.puml` | **Diagram editor + renderer.** Open the `.puml`, then menu ▸ **Export ▸ SVG** — the `.svg` lands next to it. |
| PlantUML CLI (`plantuml.jar`) | Already at `~/tools/plantuml.jar` — <https://plantuml.com/download> | Optional terminal route: `java -jar ~/tools/plantuml.jar -tsvg "$HOME/Documents/Skola/ISGC08 java och UML/diagrams/NAME.puml"` |
| PlantUML docs | <https://plantuml.com/class-diagram>, <https://plantuml.com/sequence-diagram>, <https://plantuml.com/use-case-diagram>, <https://plantuml.com/eclipse> | Syntax reference for lessons 3–5 |
| UMLet / UMLetino | <https://www.umletino.com/umletino.html> | Alternative the course recommends; drag-and-drop instead of text |
| Git + GitHub | installed (`git 2.54`, `gh` logged in as `LukasTidenJ`) | Lessons 1 & 11 use it for every deliverable |
| Markdown guide | <https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax> | The `readme.md` doubles as the wiki |

## Optional but high-yield extras

- **refactoring.guru/design-patterns** — short, illustrated pattern summaries with Java examples; great for the "Intent / Applicability / Consequences" recall checks in lessons 15–19.
- **JUnit 5** — not required by the course, but a quick way to test your own Model layer in Labb 4 (persistence round-trip tests, Composite tree tests). Even a handful of tests will save you `System.out.println` debugging hours.
- **Git branching** — the course has a branch-based example (`example_chain_of_responsibility`), so know `git switch -c`, `git log --oneline --graph`, `git diff`.

## Diagram-in-markdown cheat sheet (the thing that bites people)

GitHub renders Mermaid fenced blocks, **not** `plantuml` fenced blocks. So for a wiki page:

```markdown
## Design — Class diagram (editor document)

![Design class diagram: document model](diagrams/design-class-document.svg)

*Design · class diagram · regenerated 2026-12-16*
```

Workflow:

1. Edit `$D/diagrams/<name>.puml` in SproutStudio.
2. Render: SproutStudio ▸ menu ▸ **Export ▸ SVG** → writes `<name>.svg` next to the `.puml`.
3. Commit both from the notes repo root:

```bash
D="$HOME/Documents/Skola/ISGC08 java och UML"
cd "$D" && git add diagrams && git commit -m "diagrams: design class model (v1)" && git push
```

*(Terminal alternative for step 2: `java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/<name>.puml"`.)*

Keep file names prefixed by purpose, e.g. `analysis-use-case-editor.puml`, `analysis-sequence-open-file.puml`, `design-responsive-class-editor.puml`, and always add a caption line under the image naming the diagram type and whether it is *analysis* or *design*.
