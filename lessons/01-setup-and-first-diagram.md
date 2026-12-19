# 01 — Setup and first diagram

**Goal:** Get one working loop going: write a `.puml` file, render it to `.svg`, see it in a GitHub README, commit, push.

**Before this:** nothing.

**Time:** 45–75 min.

---

## The idea

Four tools run this whole course.

**Eclipse** is your Java IDE. You must use it at the oral exam even if you write code elsewhere, so use it from today — your workspace is already at `~/eclipse-workspace`. **git + GitHub** versions everything: your notes, your diagrams, and the labs. **Markdown** is what GitHub shows when you open a `README.md` — in this course, that markdown page *is* the "wiki" the labs require.

**PlantUML** turns text into UML diagrams. You write lines like `A --> B` and it draws the boxes and arrows. That makes diagrams diffable and editable like code.

One trap catches almost everyone: **GitHub does not render PlantUML code blocks.** A fenced ```plantuml block shows up as plain text in the README. So every diagram lives **twice** in your repo:

```
diagrams/
  hello.puml    <- the source you edit
  hello.svg     <- the rendered picture you commit and embed
```

```markdown
![Sequence: hello toolchain](diagrams/hello.svg)

*Demo · sequence diagram · smoke test*
```

That's it. Source + rendered image + an embed line. Do this from day one and Labb 1's "diagrams visible in the wiki" requirement is already handled.

## Type it

1. Download `plantuml.jar` into `~/tools/` (any folder that doesn't move).
2. Make a scratch folder and create `diagrams/hello.puml`:

```plantuml
@startuml
Alice -> Bob : hello toolchain
@enduml
```

3. Render it from the terminal:

```bash
java -jar ~/tools/plantuml.jar -tsvg diagrams/hello.puml
ls diagrams/
```

You should see `hello.puml` and `hello.svg`. Open `hello.svg` in a browser.

4. Put this in `README.md`:

```markdown
# My ISGC08 notes

## Diagrams

![Sequence: hello toolchain](diagrams/hello.svg)

*Demo · sequence diagram · smoke test*
```

5. Commit and push:

```bash
git init -b main
git add -A
git commit -m "setup: first rendered PlantUML diagram"
gh repo create isgc08-notes --public --source=. --remote=origin --push
```

6. Open the repo page on GitHub. Refresh. The image should be there.

> Don't want to touch the terminal for every render? Install the PlantUML plugin in Eclipse: **Help → Install New Software…** → update site `https://plantuml.github.io/plantuml-eclipse/` → install *PlantUML Feature* + *PlantUML Library Feature* → **Window → Show View → PlantUML**. You still need `plantuml.jar` for the CLI render.

## Exercise — build it yourself

Create your **notes repo** (`isgc08-notes`) with this diagram in it.

1. Create the repo on GitHub (public) and clone it, or `gh repo create --source=. --push` as above.
2. Create `diagrams/basics-notation-class.puml`: a class diagram with **two** classes, `Library` and `Book`, joined by a `"1" -- "0..*"` association with role label `holds >`.
3. Render it to `.svg` and open the SVG.
4. Embed it in `README.md` with a **caption line** underneath:

```markdown
*Analysis · class diagram · library and books*
```

5. Commit with a message saying what changed (`diagrams: library class box + multiplicity`), push, and confirm on the GitHub page that the image renders and the caption is visible.

**Rules:** commit both the `.puml` and the `.svg`. No diagram pasted as text only.

## Solution — compare after you finish

`diagrams/basics-notation-class.puml`:

```plantuml
@startuml
class Library {
  - name : String
}
class Book {
  - title : String
  - author : String
}
Library "1" -- "0..*" Book : holds >
@enduml
```

README section:

```markdown
## Diagrams

![Analysis class diagram: library and books](diagrams/basics-notation-class.svg)

*Analysis · class diagram · library holds books*
```

Commands that must all work from the repo root:

```bash
java -jar ~/tools/plantuml.jar -tsvg diagrams/basics-notation-class.puml
git add diagrams/ README.md
git commit -m "diagrams: library class box + multiplicity"
git push
```

**Why it works:**

- **The SVG is a file in the repo**, so GitHub serves it as an image — no PlantUML renderer needed on GitHub.
- **The caption names the type and the phase.** The labs require every diagram to say what kind it is and whether it's analysis or design; you make that a habit now, not on deadline.
- **The `.puml` stays next to the image** so the diagram is editable and diffable.
- **`Library "1" -- "0..*" Book`** means one library holds zero or more books; each book is in exactly one library. In lesson 04 you'll learn to read it from the *other* end.

## Check yourself

1. Why does `![...](diagrams/hello.svg)` show a picture on GitHub while a ```` ```plantuml ```` block does not?
2. What three things must a diagram in your repo have to pass the course's markdown requirement?

**Key:** 1. GitHub renders images from files/links (PNG, JPG, SVG, GIF) and Mermaid blocks, but not PlantUML blocks. 2. The rendered image file, the embed line pointing at it, and a caption naming the diagram's type and phase.

**Next:** `lessons/02-oo-theory-the-java-way.md` — the object-oriented vocabulary, in Java.
