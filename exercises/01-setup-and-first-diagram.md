# 01 — Extra exercises

**Allowed concepts:** lessons 00–01 — the diagrams folder, PlantUML render, `.svg` + `.puml`, embedding in `README.md`, commit + push.

Same tiny sequence diagram as in the lesson — you only change names and text. No class diagrams yet (that's lesson 04).

## Exercise 1 — Your own name card diagram

**Goal:** Make a diagram with your own name and a message, and get it on GitHub.

**Build:**
1. `cd "$D"` and copy: `cp diagrams/hello.puml diagrams/card.puml`.
2. Open `diagrams/card.puml` in SproutStudio. Make it say `YourName -> Friend : Hej från mig!` (keep `@startuml` and `@enduml`).
3. Render: `java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/card.puml"`.
4. Open the `.svg` — check both names are there.
5. Add to `README.md` (with a caption):
   ```markdown
   ![Sequence: my card](diagrams/card.svg)

   *Demo · sequence diagram · my card*
   ```
6. Commit + push. Refresh GitHub — the picture must show.

**Rules:** commit both `card.puml` and `card.svg`.

## Exercise 2 — Three participants

**Goal:** Add a third column and a message between the new two.

**Build:**
1. Copy `hello.puml` to `diagrams/three.puml`.
2. Make it a conversation between three people: `A -> B : Hej!`, `B -> C : A hälsar!`, `C --> A : Hej själv!`.
3. Render, open the SVG. Notice the order of the columns and which arrow is dashed.
4. Embed in README with caption `*Demo · sequence diagram · three participants*`; commit + push.

**Rules:** use one `->` and one `-->` at least.

## Exercise 3 — The "No file found" fix (bonus)

**Goal:** Learn why a relative path sometimes fails, so it never surprises you again.

**Build:**
1. In the terminal, from your home folder (`cd ~`), run `java -jar ~/tools/plantuml.jar -tsvg diagrams/hello.puml`. You should get "No file found" — because you're in `~`, where there is no `diagrams/` folder.
2. Run the same command with the full path: `java -jar ~/tools/plantuml.jar -tsvg "$HOME/Documents/Skola/ISGC08 java och UML/diagrams/hello.puml"`. Works.
3. Write two sentences in `notes/ex01.md` explaining the difference between `diagrams/hello.puml` and `"$D/diagrams/hello.puml"`.

**Rules:** no files changed in this exercise.

## Solutions

### Exercise 1

`diagrams/card.puml`:

![Sequence diagram — Extra exercises (1)](../diagrams/ex-01-setup-and-first-diagram-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
Lukas -> Anna : Hej från mig!
@enduml
```

</details>

README:

```markdown
![Sequence: my card](diagrams/card.svg)

*Demo · sequence diagram · my card*
```

**Why it works:** the `.svg` is the picture; the README simply points to it. Rendering after every text edit is the loop.

### Exercise 2

![Sequence diagram — Extra exercises (2)](../diagrams/ex-01-setup-and-first-diagram-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
Anna -> Bo : Hej!
Bo -> Cissi : A hälsar!
Cissi --> Anna : Hej själv!
@enduml
```

</details>

**Why it works:** each distinct name becomes a column, in the order it first appears. `-->` draws the dashed answer arrow — the same difference as request vs answer.

### Exercise 3

`diagrams/hello.puml` is a **relative** path: the terminal looks for a `diagrams` folder inside wherever you are standing. From `~` there isn't one. `"$D/diagrams/hello.puml"` is an **absolute** path: it names the whole path from the disk's root, so it works from any folder. Quoting is needed because the path contains spaces.
