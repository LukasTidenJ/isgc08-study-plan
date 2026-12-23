# 01 — Setup and your first picture

**Goal:** Get one diagram from a text file to a picture that shows on GitHub. Nothing more.

**Before this:** `lessons/00-uml-from-zero.md` — you can read the three diagram types.

**Time:** 45–60 min.

---

> **Start in 2 minutes:** In Terminal: `D="$HOME/Documents/Skola/ISGC08 java och UML"` then `ls "$D/diagrams"`. You should see `hello.puml` and `hello.svg` from last time — you're back in the loop.

## The idea

Three things, and no more than three:

1. A **`.puml` file** is a text file. You write the diagram in it using PlantUML words.
2. The **PlantUML program** turns that text file into a **picture file** (`.svg`). You don't edit the picture; if you want to change the picture, you change the text and run PlantUML again.
3. **GitHub** shows a picture in a `README.md` only if two things are true: the picture is committed as a real file in the repo, *and* the README has an `![...]` line pointing to it.

So every diagram is **three files** in a little team:

```
diagrams/
  hello.puml    <- you edit this (text)
  hello.svg     <- PlantUML made this (picture, never edit)
README.md       <- the page; one line embeds hello.svg so it shows as a picture
```

**One trap:** GitHub does *not* show PlantUML code as a picture. If you paste the text into the README, GitHub prints the text. You must commit the `.svg` image and point at the image.

**Where things go on this machine** (same in every lesson):

| What | Path |
|---|---|
| Your notes repo (root) | `~/Documents/Skola/ISGC08 java och UML` |
| Diagrams | `~/Documents/Skola/ISGC08 java och UML/diagrams` |
| `plantuml.jar` (the PlantUML engine; SproutStudio bundles its own — you only need this file for the optional terminal route) | `~/tools/plantuml.jar` |

The folder name has a **space**, so always wrap the path in quotes: `"$HOME/Documents/Skola/ISGC08 java och UML/diagrams"`. A plain `diagrams/hello.puml` only works when the terminal is standing in the folder that contains `diagrams/`.

**Handy trick:** at the top of the terminal, type

```bash
D="$HOME/Documents/Skola/ISGC08 java och UML"
```

Then `"$D/diagrams/hello.puml"` means your diagram file until you close the terminal. All the commands below use `$D`.

## Type it

Do these in order, and look at the result after each step. If a step looks different from the "you should see" line, stop there and fix that step before moving on.

**Step 1 — open Terminal and set the short name.** Open Terminal (Spotlight `⌘Space` → "Terminal") and type:

```bash
D="$HOME/Documents/Skola/ISGC08 java och UML"
ls ~/tools/plantuml.jar
```

*You should see:* `/Users/lukastidenjonsson/tools/plantuml.jar` (that's the PlantUML engine — you won't need to call it in this lesson, SproutStudio does the rendering).

**Step 2 — make the diagrams folder and the text file.** Copy-paste this whole block:

```bash
mkdir -p "$D/diagrams"
cat > "$D/diagrams/hello.puml" <<'EOF'
@startuml
Alice -> Bob : hello toolchain
@enduml
EOF
```

*You should see:* no message (that means it worked). Open the file to look at it:

```bash
open -a SproutStudio "$D/diagrams/hello.puml"
```

You should see three lines of text: `@startuml`, `Alice -> Bob : hello toolchain`, `@enduml`. Every PlantUML file starts with `@startuml` and ends with `@enduml`.

**Step 3 — turn the text into a picture.** In SproutStudio (the file is open): menu ▸ **Export ▸ SVG**. It writes `hello.svg` next to `hello.puml`. Check in Finder (or `ls "$D/diagrams"`) — two files, `hello.puml` and `hello.svg`. Open `hello.svg`:

```bash
open "$D/diagrams/hello.svg"
```

You should see a small diagram: the boxes **Alice** and **Bob** with one arrow from Alice to Bob labelled `hello toolchain`.

*(From here on, "render" always means SproutStudio's **Export ▸ SVG** — that's how every lesson produces its picture. If you ever prefer a terminal: `java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/hello.puml"` does exactly the same thing.)*

**Step 4 — put the picture in a README.** Copy-paste:

```bash
cat > "$D/README.md" <<'EOF'
# My ISGC08 notes

## Diagrams

![Sequence: hello toolchain](diagrams/hello.svg)

*Demo · sequence diagram · smoke test*
EOF
```

The line `![...](diagrams/hello.svg)` says: "show the file `diagrams/hello.svg` here". The path is relative to the README — that works because `README.md` and the `diagrams/` folder are in the same place.

**Step 5 — commit and push.** Make the course folder a git repo and send it to GitHub:

```bash
cd "$D"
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

*You should see:* `git commit` prints a few files changed; `gh repo create` prints the new repo URL.

**Step 6 — check on GitHub.** Open the URL it printed (or `https://github.com/LukasTidenJ/isgc08-notes`). You should see the README with the little Alice→Bob picture. If you only see a row of raw text or a broken-image icon, the file didn't get committed or the path is wrong — run `git status` and `ls "$D/diagrams"`.

## Exercise — build it yourself

Make a **second** diagram, your own, and get it onto GitHub. No syntax to invent — copy, change two words.

1. Make a copy of `hello.puml` called `hello2.puml`:
   ```bash
   cd "$D"
   cp diagrams/hello.puml diagrams/hello2.puml
   ```
2. Open `diagrams/hello2.puml` in SproutStudio. Change `Alice` to your own name and `Bob` to a friend's name; change `hello toolchain` to `Hej!`. Save (`⌘S`).
3. Render it: in SproutStudio menu ▸ **Export ▸ SVG** (it writes `hello2.svg` next to `hello2.puml`). Open the `.svg` to check.
4. Add this to `README.md` **under** the first diagram (keep the first one):

   ```markdown
   ![Sequence: hello again](diagrams/hello2.svg)

   *Demo · sequence diagram · my first change*
   ```
5. Commit and push:
   ```bash
   cd "$D"
   git add diagrams/hello2.puml diagrams/hello2.svg README.md
   git commit -m "diagrams: hello2 with my name"
   git push
   ```
6. Refresh the GitHub page. You should see **two** pictures.

**Rules:** commit the `.svg` too — the `.puml` alone is not a picture. Keep the caption line under each image.

## Solution — compare after you finish

`diagrams/hello2.puml`:

![Sequence diagram — Setup and your first picture (1)](../diagrams/lesson-01-setup-and-first-diagram-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
Lukas -> Anna : Hej!
@enduml
```

</details>

README section (both diagrams):

```markdown
## Diagrams

![Sequence: hello toolchain](diagrams/hello.svg)

*Demo · sequence diagram · smoke test*

![Sequence: hello again](diagrams/hello2.svg)

*Demo · sequence diagram · my first change*
```

Render `hello2.puml` in SproutStudio (**Export ▸ SVG**), then commit from the terminal:

```bash
cd "$D" && git add diagrams/ README.md && git commit -m "diagrams: hello2 with my name" && git push
```

**Why it works:**

- **`Alice -> Bob : hello` is a sequence diagram:** two participants, one arrow from the first to the second, the text after `:` is the label. Changing the names changes the boxes; nothing else to learn yet.
- **The `.svg` is a file in the repo,** so GitHub shows it as an image. It needs no PlantUML on GitHub's side.
- **The embed path is relative** (`diagrams/hello2.svg`) because `README.md` and the folder `diagrams/` sit side by side in your repo root.
- **The caption names type and phase.** Labb 1 requires every diagram to say what kind it is and whether it's analysis or design; you are building that habit on day one.

## Check yourself

1. You changed the text in `hello.puml`. What must you do before GitHub shows the change?
2. Why does `![hello](diagrams/hello.svg)` show a picture while pasting the three `@startuml …` lines into the README does not?

**Key:** 1. Render again so the `.svg` is updated, then commit + push both files. 2. GitHub renders image files; it does not render PlantUML text.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Run the PlantUML loop: edit `.puml` → `-tsvg` → open `.svg`.
- Embed a rendered diagram in a GitHub `README.md` so it shows as a picture.
- Commit and push so the repo page updates — and explain why GitHub can't render PlantUML text itself.

**Next:** `lessons/02-oo-theory-the-java-way.md` — the object-oriented words, slowly, in Java.
