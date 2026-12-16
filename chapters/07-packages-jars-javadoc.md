# Chapter 7 — Packages, Eclipse projects, JARs & javadoc

**Part:** Foundations · **Est. time:** 2 h · **Course link:** Modul 0 Steg 1 tutorials 4 (Java packages) & 9 (JAR-filer), Steg 2 Eclipse

## Goals

- Organise code into packages with a sensible layout for a MVC app (`model`, `controller`, `view`, `app`, ...), and know why (encapsulation boundaries, import hygiene, "who is allowed to talk to whom" as a design statement).
- Create, run and inspect a JAR; run an app with `java -jar`; put a JAR on a classpath in Eclipse and from the CLI.
- Use javadoc on your own public API, and read javadoc to discover an unfamiliar API (needed for Labb 4's drawing API, which ships with `doc/` javadoc).

## Reading

- Oracle: *Packages* — <https://docs.oracle.com/javase/tutorial/java/package/index.html>. 25 min.
- Oracle: *Packaging Programs in JAR Files* — <https://docs.oracle.com/javase/tutorial/deployment/jar/index.html>: creation (`jar cfe`), `-f`, manifest, `java -jar`, running from a classpath, `jar tf`. Skip the "applets"/"JavaFX" bits. 30 min.
- Course tutorial 4 and tutorial 9 (grund = *applications*). 25 min.
- Javadoc tool overview: skim the syntax table (`@param`, `@return`, `@throws`, `{@code}`) — Oracle's `javadoc` guide or any cheat sheet. 15 min.
- Oracle *Packages* "Creating a Package" + Eclipse "Working with JAR files" (Export JAR wizard). 10 min.

## Cheat sheet

**Package layout for an MVC lab (this shape, not the lab's actual answer)**

```
src/
  app/Main.java                  // only place that wires layers together
  model/                         // domain + services; no Swing imports here
  controller/                    // coordinates model <-> view; no Swing widgets inside?
  view/                          // Swing; no direct model calls (go via controller/facade)
  view/console/                  // Labb 3's alternate view
```

- One package = a namespace + an encapsulation boundary; classes default to *package-private* visibility — **that's a tool**: "no class outside this layer can see this class" becomes a compiler rule, not a hope.
- `import` is a *dependency* you can grep for. Forbid `javax.swing` in `model/` — grep it in your CI/review and the architecture is testable.
- `package` statement first line; directory matches package; use reverse-domain names for real code, but short lowercase names (`model`, `view`) are fine for course labs.
- **JAR** = zip + `META-INF/MANIFEST.MF`. Main class declared with `Main-Class:`. Create: `jar cfe app.jar app.Main -C out .`; run: `java -jar app.jar`; list: `jar tf app.jar`.
- **Classpath** on CLI: `java -cp "app.jar:lib/painter.jar" app.Main` (macOS/Linux use `:`, Windows `;`). In Eclipse: *Project > Properties > Java Build Path > Libraries > Add External JARs*. In Exported JARs: *Add External JARs* / *Run Configurations*.
- **Reading someone's javadoc** (e.g. `ISGC08-drawingapi/doc/index.html`): start at `index.html` → class list → class page (summary table of constructors/methods) → method detail (parameters, return, throws). This is the intended way to learn the drawing API for Labb 4.
- **Writing javadoc**: `/** One-sentence summary. {@code inline} code. @param x ... @return ... @throws ... */`; run `javadoc -d doc -sourcepath src -subpackages model`.

## Exercises

**7.1 — Package from the CLI.** Create a 3-package tree by hand (`app`, `domain`, `util`) with `javac -d out $(find src -name '*.java')` and run `java -cp out app.Main`. Deliverable: the commands in `notes/ch07-commands.md` with output.

**7.2 — Same tree in Eclipse.** Build the same 3-package structure as an Eclipse Java project. Run it, then check `.classpath`/`.project` in the project folder and note what Eclipse generated (2–3 lines). Commit with a `.gitignore` that excludes `bin/` and `.classpath`-noise if you prefer (decide which files to *keep* in git and say why).

**7.3 — Make a JAR with a manifest.** Export (or `jar cfe`) a runnable JAR from 7.1; run it with `java -jar`. Then `jar tf app.jar` and read `META-INF/MANIFEST.MF` (unzip it). Paste the manifest into your notes and explain each line you care about (`Manifest-Version`, `Main-Class`, `Created-By`).

**7.4 — Use an external JAR the way Labb 4 will.** Take any jar you can find locally (or make a tiny library `lib.jar` with one class), put it in `lib/`. Compile a client against `-cp lib/lib.jar`, run with `-cp lib/lib.jar:out ...`, and add it in Eclipse via *Java Build Path > Libraries*. Deliverable: 3 command lines that work.

**7.5 — Read javadoc for a mystery API.** Open <https://github.com/karlstad-business-school/ISGC08-drawingapi> (its `doc/` javadoc or the wiki) and answer, *without looking at source first*: (a) what public entry classes exist? (b) what does a minimal usage example look like according to the wiki? (c) which methods would you guess are the extension points if you wanted your own model behind it? Write answers + your confidence (high/low per answer) in `notes/ch07-drawingapi.md`. (Reading docs and the minimal example is preparation for Labb 4; do not start designing the lab yet.)

**7.6 — Document your own public API.** Add javadoc to the interfaces from Chapter 6 (`Payable`, `Validator`, ...) with `@param`/`@return`/`@throws` and run the `javadoc` tool to `build/doc`. Open `index.html` and confirm it reads like documentation. Note one thing you only discovered while writing the docs.

**7.7 — Layer-boundary lint by grep.** In a small project of yours, grep for forbidden imports across packages: `grep -rn "javax.swing" src/model` (expect nothing). Write this as a reusable one-liner in `notes/ch07-commands.md`, because you can run it on your lab later.

## Done when

- [ ] I can create a package, compile by hand, and run from CLI without an IDE.
- [ ] I built a runnable JAR with `Main-Class` and ran `java -jar`.
- [ ] I added an external JAR to Eclipse's build path and used its class.
- [ ] I navigated a javadoc workspace to find an unknown API's entry points.
- [ ] My own javadoc builds to HTML and includes param/return docs.
