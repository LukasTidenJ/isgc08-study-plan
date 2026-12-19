# When it doesn't work — the starter list

Find your error message in the left column. Most beginner problems are one of these.

## Terminal / files

| Symptom | Cause and fix |
|---|---|
| `No file found` from PlantUML | the path you gave doesn't exist **relative to where your terminal is**. Use the full quoted path: `"$HOME/Documents/Skola/ISGC08 java och UML/diagrams/hello.puml"`, or `cd` first. Check with `ls`. |
| `...: No such file or directory` | same thing: a wrong path or a typo. `ls` the folder to see the real name. |
| Commands with `$D` print an empty path | you didn't set it **in this terminal window**: `D="$HOME/Documents/Skola/ISGC08 java och UML"` — it resets when you open a new window. |
| Something with a space in the path breaks | quote it: `"$D/diagrams/hello.puml"` — not `$D/diagrams/hello.puml`. |
| `open -a SproutStudio` says it can't find the app | you have SproutStudio; if you installed/removed an app, `open` may need the full name: `open "/Applications/SproutStudio.app"`. |
| I edited the `.puml` but the picture didn't change | re-render after editing: `java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/x.puml"`. |

## Java compile / run

| Symptom | Cause and fix |
|---|---|
| `error: ';' expected` | missing semicolon at the end of the line the error shows. |
| `error: cannot find symbol` | typo in a variable/method/class name, or a missing `import` at the top of the file. Compare the spelling letter by letter. |
| `error: class X is public, should be declared in a file named X.java` | rename the file to exactly the class name (capitalisation counts). |
| `Error: Could not find or load main class Foo` | run it as `java -cp out Foo` — the **class name only** (no `.class`, no `playground/`), and you must have compiled with `-d out` first. |
| `javac: file not found` | wrong path/folder — `ls` the file first. |
| `reached end of file while parsing` | a `}` is missing somewhere. Count braces: every `{` needs a `}`. |
| Program prints nothing | you forgot to run it, or the `main` method's name is spelled wrong (`main` not `Main`). |
| `java: command not found` | the JDK is missing from PATH — on this Mac it works from `/usr/bin/java`; restart the terminal. |

## PlantUML / diagrams

| Symptom | Cause and fix |
|---|---|
| PlantUML prints `Syntax Error?` | the error message gives a line number and what it expected. Copy the example from the lesson exactly, then change one thing at a time. |
| Picture is blank or "no diagrams found" | the file must start with `@startuml` and end with `@enduml` on their own lines. |
| Boxes look wrong / arrows weird | look for a missing colon or quote: `A -> B : text` needs the colon; labels with spaces are fine after the colon; in class boxes, attribute lines are `- name : Type`. |

## GitHub / markdown

| Symptom | Cause and fix |
|---|---|
| Image shows as a broken icon on GitHub | path in the README doesn't match the file, or the `.svg` wasn't committed. Check with `git ls-files diagrams` and the exact case of the filename. |
| GitHub shows raw `@startuml` text instead of a picture | you pasted PlantUML code into the README. Commit the rendered `.svg` and embed it with `![...](diagrams/x.svg)`. |
| `git push` asks for a username/password | `gh auth login` once; it's already signed in on this Mac (`gh auth status`). |
| `fatal: not a git repository` | you're in the wrong folder, or you haven't run `git init` there. `cd "$D"` and check with `git status`. |
| Committed a huge file or a build folder by mistake | add it to `.gitignore` (already has `out/`, `bin/`, `playground/`), then `git rm --cached <file>`. |

## Eclipse

| Symptom | Cause and fix |
|---|---|
| Red `X` on the project, no obvious error | open the **Problems** tab; the first line explains it. A common one: a `module-info.java` was created — delete it. |
| "The declared package does not match the expected package" | the folder and `package …;` line disagree. Create classes via right-click ▸ New ▸ Class so Eclipse keeps them in sync. |
| Run button runs the wrong class | right-click the file that has `main` ▸ **Run As ▸ Java Application**. |
| Can't find a JAR's class | it isn't on the build path: right-click project ▸ **Build Path ▸ Configure Build Path ▸ Libraries ▸ Add External JARs…** |

## "I'm stuck and nothing above matches"

1. Copy the **whole** error message (or screenshot) into `notes/stuck.md` with what you did.
2. Re-read the last 10 lines of the lesson — usually a step was skipped (a missing `import`, a missing `@enduml`, a file saved under another name).
3. Check with the solution of the lesson and diff what you have against it.
4. Bring it to supervision/tillfälle as a specific question ("I ran X, expected Y, got Z").
