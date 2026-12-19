# 01 — Extra exercises

**Allowed concepts:** lessons 01 — a repo, markdown, PlantUML source + rendered image, embed, commit.

Every diagram here is a *toy* domain. No lab design.

## Exercise 1 — Two-class class diagram

**Goal:** A rendered class diagram in your notes repo showing a class, an attribute, a method and a multiplicity.

**Build:**
1. `diagrams/ex1-course-project.puml`: class `Project` (`- name : String`, `- deadline : LocalDate`, `+ daysLeft() : long`) and class `Task` (`- title : String`, `- done : boolean`). Association `Project "1" -- "0..*" Task : contains >`.
2. Render to `.svg`, embed in `README.md` under `## Exercises`, caption: `*Analysis · class diagram · toy project*`.
3. Commit message `diagrams: exercise 1 project–task`.

**Rules:** no image without its `.puml` source in the repo; caption names type + phase.

## Exercise 2 — Fix a broken embed

**Goal:** Recognise and fix the three ways an image fails to show on GitHub.

**Build:**
1. In a scratch branch, break it three ways (one at a time): (a) rename the `.svg` file but not the README link, (b) put an absolute local path (`/Users/…`) as the link, (c) paste the `.puml` text in a `plantuml` fenced block instead of the image. View the GitHub page for each and note what you see.
2. Fix each one correctly and confirm the image shows.

**Rules:** no commits left broken on `main`. Write the 3 fixes in `notes/ch01-fixes.md`.

## Exercise 3 — Render script

**Goal:** One command renders every diagram in `diagrams/`.

**Build:**
1. Write `render.sh` in the notes repo root (`~/Documents/Skola/ISGC08 java och UML`): it renders every `diagrams/*.puml` using `~/tools/plantuml.jar` and stops on the first failure (`set -e`).
2. Make it executable (`chmod +x render.sh`), add two diagrams, run `./render.sh`, check the `.svg` timestamps changed.
3. Commit `render.sh` and add the one-line usage to `README.md` (`./render.sh`).

**Rules:** the script must take no arguments. Print a line per file rendered.

## Solutions

### Exercise 1

```plantuml
@startuml
class Project {
  - name : String
  - deadline : LocalDate
  + daysLeft() : long
}
class Task {
  - title : String
  - done : boolean
}
Project "1" -- "0..*" Task : contains >
@enduml
```

README:

```markdown
## Exercises

![Analysis class diagram: toy project and tasks](diagrams/ex1-course-project.svg)

*Analysis · class diagram · toy project*
```

**Why it works:** the multiplicity reads "one Project has 0..\* Tasks; each Task is in one Project". The caption names the kind and phase so you never have to guess in the repo.

### Exercise 2

| Break | GitHub shows | Fix |
|---|---|---|
| renamed `.svg` | broken image icon + alt text | make the link match the real filename |
| absolute path | broken image | relative path `diagrams/x.svg` |
| `plantuml` fence | the raw code, no picture | embed the rendered `.svg` instead |

**Why it works:** GitHub serves the image file from the repo; PlantUML is not a renderer it supports.

### Exercise 3

```bash
#!/usr/bin/env bash
set -e
DIR="$(cd "$(dirname "$0")" && pwd)"
JAR="$HOME/tools/plantuml.jar"
for f in "$DIR"/diagrams/*.puml; do
  java -jar "$JAR" -tsvg "$f"
  echo "rendered $f"
done
```

**Why it works:** `set -e` stops on the first bad diagram instead of leaving half the images stale; one command keeps the sources and images in sync.
