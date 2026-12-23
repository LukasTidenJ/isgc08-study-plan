# 07 — Extra exercises

**Allowed concepts:** lessons 00–07 — packages, classpath, JARs (manifest, `Main-Class`), build path, javadoc.

Each exercise makes its own small Eclipse project (File ▸ New ▸ Java Project in `~/eclipse-workspace`, untick module-info).

## Exercise 1 — Layer layout and lint

**Goal:** A three-package project whose architecture can be checked with one search.

**Build:**
1. New Java Project `ex07-layered`. Right-click `src` ▸ New ▸ Package, three times: `app`, `domain`, `util`.
2. New ▸ Class in each: `Task` in `domain` (fields title + done, `label()`, `complete()`); `Text` in `util` (`public static String initials(String name)`); `Main` in `app` (prints two tasks' `label()`). Run `Main`.
3. **Layer check:** select the `domain` package in Package Explorer ▸ **Search ▸ File…** (⌘H) ▸ Containing text `javax.swing` ▸ Scope: *Selected resources* ▸ Search. Expect **0 matches**.
4. Break it on purpose: add `import javax.swing.*;` to `Task.java`, search again → 1 match; undo (⌘Z), search again → 0. Write the search + result in `notes/ex07-lint.md`.

**Rules:** every `package` line matches its folder; no Swing imports in `domain`.

## Exercise 2 — A tiny library JAR + a client that uses it

**Goal:** Run a client that was compiled against a JAR you exported yourself.

**Build:**
1. Project `ex07-greetlib`, package `greet`, class `Formatter` with `public String shout(String s)` returning `s.toUpperCase() + "!"`.
2. Export it: right-click project `ex07-greetlib` ▸ **Export ▸ Java ▸ JAR file** ▸ file `greetlib.jar` inside the project folder ▸ Finish (no Main class needed).
3. Project `ex07-client`, package `app`, class `Client` with `main`:
   ```java
   System.out.println(new greet.Formatter().shout("hej"));
   ```
   `greet.Formatter` is underlined red: the jar isn't on this project's build path yet.
4. Right-click `ex07-client` ▸ **Build Path ▸ Configure Build Path ▸ Libraries ▸ Add External JARs…** ▸ pick `ex07-greetlib/greetlib.jar` ▸ **Apply and Close**. The error disappears — run `Client` → `HEJ!`.
5. Remove the jar again (Libraries tab ▸ select it ▸ Remove ▸ Apply and Close) to see `Formatter cannot be resolved to a type`. Add it back.
6. Write in notes: the difference between this and a runnable JAR.

**Rules:** the client project has no `Formatter.java`.

## Exercise 3 — Write the javadoc you'd want to read

**Goal:** A javadoc HTML page for one interface with `@param`, `@return`, `@throws`.

**Build:**
1. Project `ex07-docdemo`, package `calc`, interface `TaxRule` (New ▸ Interface): `long tax(long netCents) throws IllegalArgumentException;` with a full javadoc block.
2. **Project ▸ Generate Javadoc…** ▸ select project `ex07-docdemo` ▸ destination `build/doc` inside the project folder ▸ Finish.
3. Open `build/doc/calc/TaxRule.html` in a browser: click through to method detail and check all three tags rendered.
4. Paste the method-detail text into `notes/ex07-javadoc.md` and note one difference between the summary table and the detail section.

**Rules:** every method has `@param`, `@return` (if non-void), `@throws` (if declared).

## Solutions

### Exercise 1

```
~/eclipse-workspace/ex07-layered/
  src/app/Main.java
  src/domain/Task.java
  src/util/Text.java
  bin/                             ← compiled .class files (Eclipse writes them)
```

```java
// src/domain/Task.java
package domain;

public class Task {
    private final String title;
    private boolean done;
    public Task(String title) { this.title = title; }
    public String label() { return (done ? "[x] " : "[ ] ") + title; }
    public void complete() { done = true; }
}
```

**Why it works:** the folder under `src/` is part of the class's identity (`domain.Task`); Eclipse compiles every `.java` under `src` into `bin/` with that same folder tree. The search works because a package is a compile-time boundary — a class in `domain` importing `javax.swing` would be visible in the source, one search away.

### Exercise 2

```
ex07-greetlib/   package greet → class Formatter → exported as greetlib.jar
ex07-client/     package app   → class Client    → build path includes greetlib.jar
```

- `ex07-greetlib`: `package greet; public class Formatter { public String shout(String s) { return s.toUpperCase() + "!"; } }`
- `ex07-client`: `package app; public class Client { public static void main(String[] args) { System.out.println(new greet.Formatter().shout("hej")); } }`
- Steps: Export JAR → Add External JARs to the client's build path → run `Client`; remove the jar from Libraries → the red underline is the compile-time "class not found".

**Why it works:** the build path is the classpath — the list of places Eclipse (and the JVM) looks for classes outside your project's own `src`. Without the jar, `greet.Formatter` cannot be resolved (thinking of the terminal world: the same as `java -cp out:lib/greetlib.jar app.Client` versus `java -cp out app.Client` → `NoClassDefFoundError`). `java -jar` is different again: it ignores the classpath and reads `Main-Class` + `Class-Path` from the jar's own manifest.

### Exercise 3

```java
package calc;

/**
 * A rule that computes tax from a net amount.
 */
public interface TaxRule {
    /**
     * Computes the tax on a net amount.
     *
     * @param netCents the net amount in cents, must be non-negative
     * @return the tax in cents, never negative
     * @throws IllegalArgumentException if {@code netCents} is negative
     */
    long tax(long netCents) throws IllegalArgumentException;
}
```

**Why it works:** the summary table lists the signature; the detail section shows the description with `@param`/`@return`/`@throws` formatted. Eclipse's Generate Javadoc is the same tool that produced the drawing engine's `doc/index.html` — same structure when you open it.
