# 07 — Packages, Eclipse projects, JARs & javadoc

**Goal:** Organise code into packages that match your MVC layers, build a runnable JAR, add an external JAR to the build path, and read/write javadoc.

**Before this:** `lessons/06-interfaces-abstract-polymorphism.md`

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Run `mkdir -p "$D/playground/pkg/src/app"` — the first folder of the package demo. Remember: a folder *is* a package.

## The idea

A **package** is a folder with a `package` statement at the top of every file in it. It does two jobs: it groups related classes, and it creates a **visibility boundary** — a class with no modifier (package-private) can only be seen inside the same package. So `model` classes can be invisible to `view` classes *by the compiler*, not by hope.

In this course a package layout mirrors the architecture:

```
src/
  app/        Main.java             — wires everything together
  model/      Document.java         — domain + rules; never imports Swing
  controller/ DocumentController.java
  view/       DocumentView.java     — Swing; never imports model
```

You can check it in one command: `grep -rn "javax.swing" src/model` must print nothing. That's a design rule made testable.

A **JAR** is a zip file of classes plus `META-INF/MANIFEST.MF`. If the manifest says `Main-Class: app.Main`, then `java -jar app.jar` runs the program. Build one with:

```bash
jar cfe app.jar app.Main -C out .
java -jar app.jar
jar tf app.jar          # list the contents
```

To use **someone else's JAR** (in this course: `Painter.jar`, the drawing engine): put it in `lib/`, add it to the command line with `-cp lib/app.jar:lib/painter.jar` on the terminal, or **Project → Properties → Java Build Path → Libraries → Add External JARs…** in Eclipse. In a runnable JAR, `-cp` or the manifest's `Class-Path:` handles it.

**Javadoc** is the documentation tool. You write `/** ... */` comments on public members with `@param`, `@return`, `@throws`, `{@code ...}`; `javadoc` turns them into HTML. Reading an unfamiliar API's `doc/index.html` (like the drawing engine's) is a skill the labs test: class list → class page → method summary → method detail.

## Type it

Everything here is done from the terminal, so you don't need Eclipse to follow along. Eclipse clicks are in the exercise.

```bash
mkdir -p playground/pkg/src/app playground/pkg/src/model
cat > playground/pkg/src/model/Greeter.java <<'EOF'
package model;
public class Greeter {
    public String greet(String name) { return "Hello, " + name; }
}
EOF
cat > playground/pkg/src/app/Main.java <<'EOF'
package app;
import model.Greeter;
public class Main {
    public static void main(String[] args) {
        System.out.println(new Greeter().greet("ISGC08"));
    }
}
EOF
javac -d playground/pkg/out $(find playground/pkg/src -name '*.java')
java -cp playground/pkg/out app.Main
jar cfe playground/pkg/hello.jar app.Main -C playground/pkg/out .
java -jar playground/pkg/hello.jar
```

Now break the rule on purpose: add `import javax.swing.*;` to `model/Greeter.java` and run `grep -rn "javax.swing" playground/pkg/src/model` — that's the layer check you'll use on your labs.

## Exercise — build it yourself

Build and document a small **library** project.

1. In Eclipse, create a Java project `isgc08-lib` with packages `app`, `domain`, `util`, and one class in each (`Main`, `Book`, `TextUtils`). Step-by-step clicks: [eclipse-basics.md](../eclipse-basics.md) §2–3 (if Eclipse is new to you, read the whole page first — it's 10 minutes).
2. `Book`: `private String title`, `private String author`, a constructor, and `String label()` returning `title + " (" + author + ")"`.
3. `util/TextUtils`: `public static String initials(String name)`.
4. `app/Main`: print 2 books' `label()` and one set of initials.
5. `domain/Book.java`: add javadoc on the class and constructor with `@param`, and on `label()` with `@return`.
6. Run `javadoc -d build/doc -sourcepath src -subpackages domain,util`, open `build/doc/index.html` in a browser and click through to `Book`.
7. From Eclipse: **File → Export → Java → JAR file** (or `jar cfe`), set Main class `app.Main`, save as `isgc08-lib.jar`, then run `java -jar isgc08-lib.jar` from the terminal.
8. Add `lib/` with any third jar (e.g. your `plantuml.jar`) to the project's **Java Build Path** and confirm the project still builds. Note the steps in `notes/ch07-commands.md`.

**Rules:** packages on disk must match the `package` statements. No Swing imports in `domain`. Javadoc on all public members of `Book`. Both `java -cp` and `java -jar` must work.

## Solution — compare after you finish

```
src/
  app/Main.java
  domain/Book.java
  util/TextUtils.java
```

```java
// src/domain/Book.java
package domain;

/** A book in the library catalogue. */
public class Book {
    private final String title;
    private final String author;

    /**
     * Creates a book.
     * @param title  the book's title
     * @param author the author's full name
     */
    public Book(String title, String author) {
        this.title = title;
        this.author = author;
    }

    /**
     * Returns a display label for lists and receipts.
     * @return title and author, e.g. {@code Dune (Frank Herbert)}
     */
    public String label() {
        return title + " (" + author + ")";
    }
}
```

```bash
javac -d out $(find src -name '*.java')
jar cfe isgc08-lib.jar app.Main -C out .
java -jar isgc08-lib.jar
javadoc -d build/doc -sourcepath src -subpackages domain,util
```

**Why it works:**

- **`package domain;` matches `src/domain/`** — Java requires the folder and the package to agree, or the class isn't found. Eclipse enforces this when you use New → Class.
- **Package-private classes stay invisible across layers** — that's the compiler enforcing the architecture; you only have to choose visibility deliberately.
- **`jar cfe` sets the manifest's `Main-Class`** — without the `e` the JAR has no entry point and `java -jar` fails with "no main manifest attribute".
- **The javadoc tool reads `/** ... */` with `@param`/`@return`** and turns it into the same kind of `index.html` you'll open for the drawing engine. Reading and writing are the same format.

## Check yourself

1. `java -jar` says "no main manifest attribute" — what's missing and how do you add it?
2. How do you check that your Model package doesn't depend on Swing?

**Key:** 1. The manifest needs `Main-Class: app.Main`; create the JAR with `jar cfe app.jar app.Main -C out .` or set the main class in Eclipse's JAR export. 2. `grep -rn "javax.swing" src/model` — it should print nothing.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Organise code into packages that match your layers, and prove it with a `grep`.
- Compile and run with `javac -d out` / `java -cp out`, and build a runnable JAR (`java -jar`).
- Add an external JAR to Eclipse's build path.
- Read someone else's javadoc and write javadoc for your own API.

**Next:** `lessons/08-collections-and-generics.md` — lists, sets, maps and the `equals`/`hashCode` contract.
