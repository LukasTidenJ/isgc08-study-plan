# 07 — Packages, Eclipse projects, JARs & javadoc

**Goal:** Organise code into packages that match your MVC layers, build a runnable JAR, add an external JAR to the build path, and read/write javadoc.

**Before this:** `lessons/06-interfaces-abstract-polymorphism.md`

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Run `mkdir -p "$D/playground/pkg/src/app"` — the first folder of the package demo. Remember: a folder *is* a package.

## The idea

**A package is a folder with a matching `package` line** at the top of every file inside it. Two files, two folders:

```
playground/pkg/src/
  model/Greeter.java    ← first line: package model;
  app/Main.java         ← first line: package app;
```

The `package model;` line must match the folder `model/` — Java refuses to find the class otherwise. **The class's full name becomes `model.Greeter`** — that is what `import model.Greeter;` means.

A package does a second job: **visibility**. A class written with no `public` (package-private) can only be used by code in the *same* package. So a layer can hide its insides from the other layers — with the compiler as the guard, not hope.

**The course's layer convention:**

```
src/
  app/          Main.java             — wires everything together
  model/        Document.java         — domain + rules; must not import Swing
  controller/   DocumentController.java
  view/         DocumentView.java     — Swing; calls the controller, not the model
```

and the layer check is one terminal command: `grep -rn "javax.swing" src/model` → must print **nothing**.

**A JAR is a zip file with your classes inside** plus `META-INF/MANIFEST.MF`. If the manifest has `Main-Class: app.Main`, `java -jar app.jar` runs it. Three commands:

```bash
javac -d out src/model/Greeter.java src/app/Main.java   # compile both files into out/
jar cfe app.jar app.Main -C out .                       # c = create, f = file, e = main class, -C out . = take contents of out/
java -jar app.jar                                       # run
```

(More files later? `javac -d out src/model/*.java src/app/*.java` — the shell's `*` expands to every `.java` in that folder.)

**Using someone else's JAR** (in this course: `Painter.jar`, the drawing engine): put it in `lib/`, then tell Java where it is. Terminal: `-cp lib/other.jar:out`; Eclipse: **right-click project ▸ Build Path ▸ Configure Build Path ▸ Libraries ▸ Add External JARs…** The `-cp` list is called the **classpath** — the places Java searches for classes.

**Javadoc** is documentation written in the source as `/** ... */` comments and turned into an HTML site:

```java
/**
 * Returns the total price.
 * @param qty how many items, must be 0 or more
 * @return the price in cents
 */
```

`javadoc -d build/doc -sourcepath src -subpackages model` produces `build/doc/index.html`. And reading someone's `doc/index.html` (the drawing engine's!) is how you learn an API you've never seen: **class list → class page → method summary → method detail**.

## Type it

**Step 1 — two packages, compiled by hand.** Paste this whole block into Terminal:

```bash
D="$HOME/Documents/Skola/ISGC08 java och UML"
mkdir -p "$D/playground/pkg/src/app" "$D/playground/pkg/src/model"
cat > "$D/playground/pkg/src/model/Greeter.java" <<'EOF'
package model;
public class Greeter {
    public String greet(String name) { return "Hello, " + name; }
}
EOF
cat > "$D/playground/pkg/src/app/Main.java" <<'EOF'
package app;
import model.Greeter;
public class Main {
    public static void main(String[] args) {
        System.out.println(new Greeter().greet("ISGC08"));
    }
}
EOF
cd "$D/playground/pkg"
javac -d out src/model/Greeter.java src/app/Main.java
java -cp out app.Main
```

*You should see:* `Hello, ISGC08`.

Three things to notice:

- `javac -d out` = "put the compiled `.class` files in `out/`". They land as `out/app/Main.class` and `out/model/Greeter.class` — `javac` recreates the package folders inside `out/`.
- `java -cp out app.Main` = "look for classes in `out/`, then run **`app.Main`**" — the **full class name including the package**, not a file path.
- `Main.java` says `import model.Greeter;` so it can write `Greeter` instead of `model.Greeter`. Both spellings work; the import is just shorthand.

If the terminal says `error: cannot find symbol Greeter`, check that the first line of `Greeter.java` is `package model;` and that the file sits in the folder `src/model/` — the line and the folder must match exactly.

**Step 2 — make it a runnable JAR.** Same terminal, still in `playground/pkg`. A JAR is just a zip file of your `.class` files. Read `cfe` as: **c**reate, **f**ile name `hello.jar`, **e**ntry point `app.Main`, then `-C out .` = "switch into `out/` and take everything in it":

```bash
jar cfe hello.jar app.Main -C out .
java -jar hello.jar
```

*You should see* `Hello, ISGC08` again. Then `jar tf hello.jar` lists the contents — including `META-INF/MANIFEST.MF`. Unzip that file (`unzip -p hello.jar META-INF/MANIFEST.MF`) and find the line `Main-Class: app.Main`. That line is the **only** difference between a jar you can `java -jar` and one you can't.

**Step 3 — break the layer rule on purpose.** Add `import javax.swing.*;` to the top of `model/Greeter.java`, then run:

```bash
grep -rn "javax.swing" src/model
```

It prints the line. Remove the import; grep prints nothing. That's your layer check for every lab.

## Exercise — build it yourself

Build and document a small library in **Eclipse** (first time in Eclipse? read [eclipse-basics.md](../eclipse-basics.md) — the clicks below assume §2–4).

1. **File ▸ New ▸ Java Project** → name `isgc08-lib` → Finish (no module-info). *(First time in Eclipse? Do [eclipse-basics.md](../eclipse-basics.md) §2–4 first — it shows where the buttons are.)*
2. Right-click `src` ▸ New ▸ Package → `app`, `domain`, `util`. One class in each:
   - `Book` in `domain`: `private String title; private String author;`, a constructor, `String label()` returning `title + " (" + author + ")"`.
   - `TextUtils` in `util`: `public static String initials(String name)` (returns e.g. `"AB"` for `"Anna Bo"`).
   - `Main` in `app`: print two books' `label()` and one set of initials. Run it.
3. Add javadoc to `Book`: a `/** ... */` on the class, and on the constructor with `@param title` and `@param author`.
4. Run javadoc from the terminal in the project folder:
   ```bash
   cd ~/eclipse-workspace/isgc08-lib
   javadoc -d build/doc -sourcepath src -subpackages domain,util
   ```
   Open `build/doc/index.html` in a browser, click through to `Book` → its constructor. It rendered your comments.
5. Export a runnable JAR: right-click project ▸ **Export ▸ Java ▸ JAR file** → put it at `isgc08-lib.jar`, choose **Run Configuration** or hand-set the Main class `app.Main`, Finish. Then `cd ~/eclipse-workspace/isgc08-lib && java -jar isgc08-lib.jar` runs it.
6. Put a JAR into the build path: create `lib/`, drop your `plantuml.jar` or any jar there, right-click the project ▸ **Build Path ▸ Configure Build Path ▸ Libraries ▸ Add External JARs…** → choose it → Apply. The project must still build.
7. Write the commands you used in `notes/ch07-commands.md`.

**Rules:** packages on disk match the `package` statements; no Swing imports in `domain`; javadoc on the `Book` class and constructor; both `java -cp out app.Main` and `java -jar` work in the terminal demo.

## Solution — compare after you finish

```
playground/pkg/src/
  app/Main.java        package app;      public class Main   (main here)
  model/Greeter.java   package model;    public class Greeter
playground/pkg/out/                     ← .class files, same folder tree
playground/pkg/hello.jar                ← runnable (Main-Class in manifest)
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

**Why it works:**

- **`package model;` matches `src/model/`** — the folder is part of the class's name (`model.Greeter`), which is why `java -cp out app.Main` needs the dotted name, not a file path.
- **`jar cfe`** writes `Main-Class: app.Main` into the manifest; without it, `java -jar` fails with *"no main manifest attribute"*.
- **The classpath (`-cp out` / `-cp lib/x.jar:out`)** is simply "where to look for classes"; the `:` is macOS's separator.
- **Reading javadoc** = opening `index.html` and using the summary table to find the method you need. **Writing** javadoc = the same format, so you already know its shape.

## Check yourself

1. `java -jar` says "no main manifest attribute". What is missing, and how do you add it?
2. How do you check in one command that `src/model` doesn't depend on Swing?

**Key:** 1. The manifest needs `Main-Class: app.Main` — create the JAR with `jar cfe app.jar app.Main -C out .`, or set the main class in Eclipse's export dialog. 2. `grep -rn "javax.swing" src/model` — it should print nothing.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Organise code into packages that match your layers, and prove it with a `grep`.
- Compile and run with `javac -d out` / `java -cp out`, and build a runnable JAR (`java -jar`).
- Add an external JAR to Eclipse's build path.
- Read someone else's javadoc and write javadoc for your own API.

**Next:** `lessons/08-collections-and-generics.md` — lists, sets, maps and the `equals`/`hashCode` contract.
