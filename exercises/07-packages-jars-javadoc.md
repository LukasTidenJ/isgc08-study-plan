# 07 — Extra exercises

**Allowed concepts:** lessons 01–07 — packages, javac/java with `-cp`, JARs (`jar cfe`, manifest), external JARs, javadoc.

## Exercise 1 — Layer layout and lint

**Goal:** A three-package project whose architecture can be checked with one `grep`.

**Build:**
1. `playground/layered/src/` with `app/Main.java`, `domain/Task.java`, `util/Text.java`.
2. `Task` holds title + done, `label()`. `Text.initials(String)` in util. `Main` prints two tasks.
3. Compile with `javac -d out $(find src -name '*.java')`, run with `java -cp out app.Main`.
4. Add the forbidden-import lint: `grep -rn "javax.swing" src/domain` (empty), and a `notes/ex07-lint.md` with the command + output.
5. Add a `render`-style one-liner: `find src/domain -name '*.java' | wc -l`.

**Rules:** every file's `package` matches its folder. No Swing anywhere yet.

## Exercise 2 — A tiny library JAR + a client that uses it

**Goal:** Compile a client against a JAR you built yourself.

**Build:**
1. Build `lib/greetlib.jar` containing `greet/Formatter.class` with `public String shout(String s)` (a `greet` package).
2. Build a separate `app/Client.java` that calls `new greet.Formatter().shout("hej")`, compile with `javac -cp lib/greetlib.jar -d out app/Client.java` (note: `-d out` for both).
3. Run with `java -cp out:lib/greetlib.jar app.Client` (macOS/Linux `:`).
4. Also run it without the jar on the classpath to see the `NoClassDefFoundError`.
5. Write in notes: the one difference between this and `java -jar`.

**Rules:** the client source has no source access to `Formatter.java` — compile against the jar only.

## Exercise 3 — Write the javadoc you'd want to read

**Goal:** A javadoc HTML page for one interface with `@param`, `@return`, `@throws`.

**Build:**
1. `playground/docdemo/src/calc/TaxRule.java`: `interface TaxRule { long tax(long netCents) throws IllegalArgumentException; }` with a full javadoc block.
2. Run `javadoc -d build/doc -sourcepath src -subpackages calc`.
3. Open `build/doc/calc/TaxRule.html`: click through to method detail and check all three tags rendered.
4. Paste the method-detail text into `notes/ex07-javadoc.md` and note one difference between the summary table and the detail section.

**Rules:** every method has `@param`, `@return` (if non-void), `@throws` (if declared).

## Solutions

### Exercise 1

```
playground/layered/
  src/
    app/Main.java
    domain/Task.java
    util/Text.java
```

```java
// domain/Task.java
package domain;

public class Task {
    private final String title;
    private boolean done;
    public Task(String title) { this.title = title; }
    public String label() { return (done ? "[x] " : "[ ] ") + title; }
    public void complete() { done = true; }
}
```

**Why it works:** the folder name is part of the class's identity (`domain.Task`); `javac -d out` writes `out/domain/Task.class`. The grep works because a package is a compile-time boundary — a class in `domain` importing `javax.swing` would be visible in the source, one grep away.

### Exercise 2

```bash
# build the library
javac -d libout $(find greet -name '*.java')
jar cf lib/greetlib.jar -C libout .
# build the client against the jar
javac -cp lib/greetlib.jar -d out app/Client.java
java -cp out:lib/greetlib.jar app.Client
# failure mode (no jar on the classpath)
java -cp out app.Client       # NoClassDefFoundError: greet/Formatter
```

**Why it works:** `-cp` is the classpath used to find classes at compile and run time; without the jar the JVM cannot load `greet.Formatter`. `java -jar` works differently: it ignores `-cp` and reads `Main-Class` (+ `Class-Path`) from the JAR's manifest.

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

**Why it works:** the summary table lists the signature; the detail section shows the description with `@param`/`@return`/`@throws` formatted. The javadoc tool is how the drawing engine documents its API — same structure when you open its `doc/index.html`.
