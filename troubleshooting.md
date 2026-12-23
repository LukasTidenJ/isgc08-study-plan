# When it doesn't work — the starter list

Find your error message in the left column. Most beginner problems are one of these.

## Eclipse — Java compile & run

Remember the workflow: code lives in a **package** (`lesson02`, `lesson06`, …, extras in `ex06`, …) inside the project `playground`; save (**⌘S**) compiles automatically; run with **right-click in the editor ▸ Run As ▸ Java Application**; output is in the **Console** tab.

| Symptom | Cause and fix |
|---|---|
| A **red squiggle** under a word or line | hover it to read the message. That's the compiler telling you what it doesn't understand. |
| A **red X** on a file or project | open the **Problems** tab (bottom) — it lists every error with file + line. Double-click a row to jump there. **Fix the first error**, press ⌘S, look again. |
| `… cannot be resolved to a type` | typo in a class name, or a missing `import`. Hover the word ▸ *Import '…'* quick fix. If it's your own class, check it's in the same package (`lessonNN`) or import it. |
| `… cannot be resolved to a variable` / `The method … is undefined` | a typo in a variable/method name, or you're calling something private / in another class. Compare the spelling letter by letter with the code block. |
| `The declared package "lesson06" does not match the expected package "…"` | the `package` line and its folder disagree. Create classes with right-click on the package ▸ New ▸ Class so Eclipse keeps them in sync. |
| `The public type Foo must be defined in its own file` | the file name must equal the `public class` name. Rename the class or the file (capitalisation counts). |
| `Editor does not contain a main type` (when you run) | you ran a class that has no `main`. Right-click the class that has `main` ▸ **Run As ▸ Java Application**. |
| The toolbar ▶ reruns the *old* class | the green ▶ repeats the last launch. Right-click **in the editor of the class you want** ▸ Run As ▸ Java Application. |
| `Cannot instantiate the type Employee` | that class is `abstract` — create an instance of a concrete subclass instead. |
| `The field … is not visible` | the field is `private` — read/write it through the class's methods (that's encapsulation, lesson 02). |
| `Local variable … defined in an enclosing scope must be final or effectively final` | a lambda is trying to change a local variable. Put the changing value in a **field** (lesson 10 Step 2 shows exactly this). |
| `reached end of file while parsing` | a `}` is missing somewhere. Count braces: every `{` needs a `}`. |
| `Unhandled exception type …` | the method throws a checked exception; either handle it with `try { … } catch (…) { … }` or add `throws …` to the method. |
| Duplicate class / two classes with the same name | two files in the same package define the same class — check you put each lesson's classes in its own package (`lessonNN`), not all in one. |
| Program prints nothing | check the **Console** tab is visible (Window ▸ Show View ▸ Console), and that you ran the class with `main` and a `System.out.println`. |
| Can't find a JAR's class (`… cannot be resolved` after adding a jar) | the jar isn't on the build path: right-click project ▸ **Build Path ▸ Configure Build Path ▸ Libraries ▸ Add External JARs…** |

## Terminal / files (git, paths)

| Symptom | Cause and fix |
|---|---|
| `No file found` from PlantUML | the path you gave doesn't exist **relative to where your terminal is**. Use the full quoted path: `"$HOME/Documents/Skola/ISGC08 java och UML/diagrams/hello.puml"`, or `cd` first. Check with `ls`. |
| `...: No such file or directory` | same thing: a wrong path or a typo. `ls` the folder to see the real name. |
| Commands with `$D` print an empty path | you didn't set it **in this terminal window**: `D="$HOME/Documents/Skola/ISGC08 java och UML"` — it resets when you open a new window. |
| Something with a space in the path breaks | quote it: `"$D/diagrams/hello.puml"` — not `$D/diagrams/hello.puml`. |
| `open -a SproutStudio` says it can't find the app | you have SproutStudio; if you installed/removed an app, `open` may need the full name: `open "/Applications/SproutStudio.app"`. |
| I edited the `.puml` but the picture didn't change | re-export after editing: SproutStudio ▸ menu ▸ **Export ▸ SVG** (overwrites the old `.svg` next to the `.puml`). |

## PlantUML / diagrams

| Symptom | Cause and fix |
|---|---|
| PlantUML prints `Syntax Error?` | the error message gives a line number and what it expected. Copy the example from the lesson exactly, then change one thing at a time. |
| Picture is blank or "no diagrams found" | the file must start with `@startuml` and end with `@enduml` on their own lines. |
| Boxes look wrong / arrows weird | look for a missing colon or quote: `A -> B : text` needs the colon; labels with spaces are fine after the colon; in class boxes, attribute lines are `- name : Type`. |
| GitHub shows no picture | commit the `.svg` too, and check the `![...](diagrams/x.svg)` path uses the exact file name (case matters). |

## GitHub / markdown

| Symptom | Cause and fix |
|---|---|
| Image shows as a broken icon on GitHub | path in the README doesn't match the file, or the `.svg` wasn't committed. Check with `git ls-files diagrams` and the exact case of the filename. |
| GitHub shows raw `@startuml` text instead of a picture | you pasted PlantUML code into the README. Commit the rendered `.svg` and embed it with `![...](diagrams/x.svg)`. |
| `git push` asks for a username/password | `gh auth login` once; it's already signed in on this Mac (`gh auth status`). |
| `fatal: not a git repository` | you're in the wrong folder, or you haven't run `git init` there. `cd "$D"` and check with `git status`. |
| Committed a huge file or a build folder by mistake | add it to `.gitignore` (already has `out/`, `bin/`, `playground/`), then `git rm --cached <file>`. |

## "I'm stuck and nothing above matches"

1. Copy the **whole** error message (or screenshot) into `notes/stuck.md` with what you did.
2. Re-read the last 10 lines of the lesson — usually a step was skipped (a missing `import`, a missing `@enduml`, a file saved under another name).
3. Check with the solution of the lesson and diff what you have against it.
4. Bring it to supervision/tillfälle as a specific question ("I ran X, expected Y, got Z").
