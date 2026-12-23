# 07 — Packages, JARs & javadoc

**Goal:** Organise code into packages that match your MVC layers, export a runnable JAR, put an external JAR on the build path, and read/write javadoc — all in Eclipse.

**Before this:** `lessons/06-interfaces-abstract-polymorphism.md`

**Time:** 45–60 min.

---

> **Start in 2 minutes:** In Eclipse: **File ▸ New ▸ Java Project** ▸ Project name `isgc08-pkg` ▸ untick "Create module-info.java" ▸ **Finish**. Step 1 adds the first package.

## The idea

**A package is a folder with a matching `package` line** at the top of every file inside it. Two files, two packages:

```
isgc08-pkg/src/
  model/Greeter.java    ← first line: package model;
  app/Main.java         ← first line: package app;
```

Eclipse keeps them in sync: make a package `model` and a class `Greeter` in it → the folder is `src/model/`, the file is `Greeter.java`, and the first line is `package model;`. (You've already been using packages since lesson 02 — `lesson02`, `lesson06`, … each was the folder `src/lesson02/`, `src/lesson06/`. That's why the class from one lesson couldn't collide with another's `Dog` or `Shape`.)

**The class's full name is the package plus the class:** `model.Greeter`. That's what `import model.Greeter;` is short for — after the import you can write `Greeter` instead of `model.Greeter`.

A package does a second job: **visibility**. A class or method written without `public` (package-private) can only be used by code in the *same* package. So a layer can hide its insides from the other layers — with the compiler as the guard, not hope.

**The course's layer convention** (what the labs use):

```
src/
  app/          Main.java             — wires everything together
  model/        Document.java         — domain + rules; must not import Swing
  controller/   DocumentController.java
  view/         DocumentView.java     — Swing; calls the controller, not the model
```

and the layer check is one search: **is there any `javax.swing` in `src/model`?** — it must be none.

**A JAR is a zip file with your classes inside** plus `META-INF/MANIFEST.MF`. If the manifest has `Main-Class: app.Main`, the jar runs as a program — that single line is what `java -jar app.jar` (or double-clicking the jar) needs. Eclipse's **Export ▸ Java ▸ JAR file** writes that line when you pick the Main class.

**Using someone else's JAR** (in this course: `Painter.jar`, the drawing engine): put it in `lib/`, then tell Eclipse: right-click project ▸ **Build Path ▸ Configure Build Path ▸ Libraries ▸ Add External JARs…** The place Java searches for classes is called the **classpath** — that dialog is the `-cp` flag with buttons.

**Javadoc** is documentation written in the source as `/** ... */` comments and turned into an HTML site:

```java
/**
 * Returns the total price.
 * @param qty how many items, must be 0 or more
 * @return the price in cents
 */
```

Eclipse turns it into HTML for you (**Project ▸ Generate Javadoc…**). And reading someone's `doc/index.html` (the drawing engine's!) is how you learn an API you've never seen: **class list → class page → method summary → method detail**.

## Type it — build it up

Work in the Eclipse project `isgc08-pkg`. Each new class: right-click the package ▸ **New ▸ Class** ▸ name ▸ Finish. Run a class: right-click in its editor ▸ **Run As ▸ Java Application**.

**Step 1 — package `model`, class `Greeter`.** Right-click `src` ▸ **New ▸ Package** ▸ `model` ▸ Finish. Then right-click `model` ▸ New ▸ Class ▸ `Greeter`. Eclipse wrote `package model;` on line 1 — make the file look like this:

```java
package model;

public class Greeter {
    public String greet(String name) { return "Hello, " + name; }
}
```

**Step 2 — package `app`, class `Main` that uses it.** Right-click `src` ▸ New ▸ Package ▸ `app`. Right-click `app` ▸ New ▸ Class ▸ `Main`. Type:

```java
package app;

import model.Greeter;

public class Main {
    public static void main(String[] args) {
        System.out.println(new Greeter().greet("ISGC08"));
    }
}
```

Run `Main`. *You should see:* `Hello, ISGC08`.

Three things to notice:

- `import model.Greeter;` lets you write `Greeter` instead of `model.Greeter`. Delete the import line for a second: Eclipse underlines `Greeter` in red — hover it, and the quick fix (*Import 'Greeter' (model)*) puts the line back. That's how you add imports every day in Eclipse.
- In Package Explorer, `Greeter.java` sits in `src/model/` and `Main.java` in `src/app/` — the folders *are* the packages.
- Eclipse compiled both files into `bin/model/Greeter.class` and `bin/app/Main.class` when you saved. You never type a compile command.

**Step 3 — export a runnable JAR.** Right-click the project `isgc08-pkg` ▸ **Export…** ▸ type `jar` ▸ **Java ▸ JAR file** ▸ Next. Set the **JAR file** path to `hello.jar` inside the project folder (`/Users/lukastidenjonsson/eclipse-workspace/isgc08-pkg/hello.jar`). Next ▸ Next ▸ in **Main class** pick `app.Main` ▸ **Finish** (say Yes/OK to any overwrite or compiler warnings).

Now look inside the jar: in Finder, right-click `hello.jar` ▸ **Open With ▸ Archive Utility** ▸ open `META-INF/MANIFEST.MF` in TextEdit. Find this line:

```
Main-Class: app.Main
```

That line is the **only** difference between a jar that runs as a program and one that doesn't: it is what the command `java -jar hello.jar` reads. (Try it: double-click `hello.jar` in Finder, or in a terminal `java -jar hello.jar` — the jar is a complete program now, no Eclipse needed.)

**Step 4 — break the layer rule on purpose, then search it away.** In `Greeter.java`, add `import javax.swing.*;` on line 3. Now select the `model` package in Package Explorer and search it: **Search ▸ File…** (⌘H) ▸ **Containing text:** `javax.swing` ▸ **Scope:** *Selected resources* ▸ **Search**. The Search tab shows one hit — the import you just added.

Undo the import (⌘Z), search again: **0 matches**. That's your layer check for every lab. (Same check in a terminal, if you ever want it: `grep -rn "javax.swing" src/model` — it should print nothing.)

## Exercise — build it yourself

Build and document a small library in **Eclipse**. (First time with packages and classes? [eclipse-basics.md](../eclipse-basics.md) §2–4 has every click.)

1. **File ▸ New ▸ Java Project** ▸ name `isgc08-lib` ▸ untick module-info ▸ Finish. Right-click `src` ▸ New ▸ Package three times: `app`, `domain`, `util`. New ▸ Class in each:
   - `Book` in `domain`: fields `private String title; private String author;`, a constructor, `String label()` returning `title + " (" + author + ")"`.
   - `TextUtils` in `util`: `public static String initials(String name)` — the first letter of each space-separated word, uppercased (e.g. `"AB"` for `"Anna Bo"`).
   - `Main` in `app`: make two books, print their `label()`, print one set of initials from `TextUtils`. Run `Main`.
2. Add javadoc to `Book`: a `/** ... */` comment on the class, and on the constructor with `@param title` and `@param author`.
3. Generate the HTML: right-click the project `isgc08-lib` ▸ **Export… ▸ Java ▸ Javadoc** (or **Project ▸ Generate Javadoc…**) ▸ choose the project ▸ destination `build/doc` inside the project folder ▸ Finish. Open `build/doc/index.html`, click through to `Book` → its constructor. It rendered your comments.
4. Export a runnable JAR: right-click project ▸ **Export ▸ Java ▸ JAR file** ▸ file `isgc08-lib.jar` inside the project folder ▸ Main class `app.Main` ▸ Finish. Then double-click `isgc08-lib.jar` in Finder (or `java -jar isgc08-lib.jar` in a terminal) — it runs your `Main`.
5. Put a JAR on the build path: open the project folder in Finder, make a `lib/` folder, drop `plantuml.jar` (or any jar) into it. In Eclipse right-click `isgc08-lib` ▸ **Build Path ▸ Configure Build Path ▸ Libraries ▸ Add External JARs…** ▸ pick the jar ▸ **Apply and Close**. The project must still compile without errors.
6. Write what you clicked in `notes/ch07-commands.md` (the four things: packages, export JAR, javadoc, build path).

**Rules:** each package in Eclipse matches its folder; no Swing imports in `domain`; javadoc on the `Book` class and constructor; `Main` runs in Eclipse and the exported jar runs outside it.

## Solution — compare after you finish

```
~/eclipse-workspace/isgc08-lib/
  src/app/Main.java          package app;      public class Main     (main here)
  src/domain/Book.java       package domain;   public class Book
  src/util/TextUtils.java    package util;     public class TextUtils
  build/doc/index.html       ← generated javadoc site
  isgc08-lib.jar             ← exported runnable JAR (Main-Class: app.Main)
  lib/                       ← external jars you added to the build path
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

- **The `package model;` line matches the folder `src/model/`** — that's the class's identity (`model.Greeter`), which is why `import model.Greeter;` is needed from `app`. Eclipse creates both together so they can't disagree.
- **Eclipse compiles everything under `src` into `bin/`** on every save; the Build Path (Libraries tab) is where Java looks for classes outside the project — the `-cp` flag with buttons.
- **The JAR export wizard writes `Main-Class: app.Main` into the manifest**; without that line the jar is just a zip of classes and `java -jar` says *"no main manifest attribute"*.
- **Reading javadoc** = opening `index.html` and using the summary table to find the method you need. **Writing** javadoc = the same format, so you already know its shape — `@param` for each input, `@return` for the result.

## Check yourself

1. Which line inside the jar lets it run as a program, and how do you set it in Eclipse?
2. How do you check in one search that `src/model` doesn't depend on Swing?
3. `Main` in package `app` wants `Greeter` in package `model`. What line makes `Greeter` available by its short name?

**Key:** 1. `Main-Class: app.Main` in `META-INF/MANIFEST.MF` — set by choosing the Main class in the **Export ▸ Java ▸ JAR file** wizard. 2. Select `src/model` in Package Explorer, Search ▸ File… for `javax.swing` (0 matches) — terminal equivalent `grep -rn "javax.swing" src/model`. 3. `import model.Greeter;` — or write the full name `model.Greeter` everywhere you use it.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Organise code into packages that match your layers, and prove it with a search.
- Export a runnable JAR and explain what `Main-Class` does.
- Add an external JAR to Eclipse's build path and explain the classpath.
- Read someone else's javadoc and generate javadoc HTML for your own API.

**Next:** `lessons/08-collections-and-generics.md` — lists, sets, maps and the `equals`/`hashCode` contract.
