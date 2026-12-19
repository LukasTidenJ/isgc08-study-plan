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

Your paths on this machine (same in every lesson):

- `plantuml.jar` → `~/tools/plantuml.jar` (already installed, v1.2026.10)
- diagrams → `~/Documents/Skola/ISGC08 java och UML/diagrams/`

**The folder name contains a space — always quote the path.** A bare `diagrams/hello.puml` only works when your terminal is standing in the folder that *contains* `diagrams/`, which is why it said "No file found" earlier.

1. Check the jar and make sure the diagrams folder exists:

```bash
ls ~/tools/plantuml.jar
mkdir -p "$HOME/Documents/Skola/ISGC08 java och UML/diagrams"
```

2. Create `~/Documents/Skola/ISGC08 java och UML/diagrams/hello.puml` (you already have this one):

```plantuml
@startuml
Alice -> Bob : hello toolchain
@enduml
```

3. Render it with the **full, quoted path**:

```bash
java -jar ~/tools/plantuml.jar -tsvg "$HOME/Documents/Skola/ISGC08 java och UML/diagrams/hello.puml"
ls -la "$HOME/Documents/Skola/ISGC08 java och UML/diagrams/"
```

You should see `hello.puml` and `hello.svg`. Open `hello.svg` in a browser.

4. Put this in `~/Documents/Skola/ISGC08 java och UML/README.md`. That folder **is** your notes repo root, and `diagrams/` sits right under it, so the relative image link works on GitHub:

```markdown
# My ISGC08 notes

## Diagrams

![Sequence: hello toolchain](diagrams/hello.svg)

*Demo · sequence diagram · smoke test*
```

5. Make the course folder a git repo and push it. The `.gitignore` keeps the big epub/lecture files, your practice code and the nested study-plan repo out of the notes repo:

```bash
cd "$HOME/Documents/Skola/ISGC08 java och UML"
cat > .gitignore <<'EOF'
.DS_Store
*.epub
*.pages
isgc08-study-plan/
playground/
out/
bin/
EOF
git init -b main
git add README.md .gitignore diagrams/hello.puml diagrams/hello.svg
git commit -m "setup: first rendered PlantUML diagram"
gh repo create isgc08-notes --public --source=. --remote=origin --push
```

6. Open the repo page on GitHub. Refresh. The image should be there.

> Don't want to touch the terminal for every render? Install the PlantUML plugin in Eclipse: **Help → Install New Software…** → update site `https://plantuml.github.io/plantuml-eclipse/` → install *PlantUML Feature* + *PlantUML Library Feature* → **Window → Show View → PlantUML**. You still need `plantuml.jar` for the CLI render.

## Exercise — build it yourself

Add the first real diagram to your notes repo (`~/Documents/Skola/ISGC08 java och UML`).

1. Start in the repo root: `cd "$HOME/Documents/Skola/ISGC08 java och UML" && git status` — it is a git repo after step 5 above.
2. Create `diagrams/basics-notation-class.puml` (i.e. `~/Documents/Skola/ISGC08 java och UML/diagrams/basics-notation-class.puml`): a class diagram with **two** classes, `Library` and `Book`, joined by a `"1" -- "0..*"` association with role label `holds >`.
3. Render it and open the SVG:

```bash
java -jar ~/tools/plantuml.jar -tsvg "$HOME/Documents/Skola/ISGC08 java och UML/diagrams/basics-notation-class.puml"
open "$HOME/Documents/Skola/ISGC08 java och UML/diagrams/basics-notation-class.svg"
```

4. Embed it in `~/Documents/Skola/ISGC08 java och UML/README.md` with a **caption line** underneath:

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

Commands that must all work (run from the notes repo root, `~/Documents/Skola/ISGC08 java och UML`):

```bash
D="$HOME/Documents/Skola/ISGC08 java och UML"
java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/basics-notation-class.puml"
cd "$D"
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
