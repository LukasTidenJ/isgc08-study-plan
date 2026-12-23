# 06 — Extra exercises

**Allowed concepts:** lessons 00–06 — interfaces, abstract classes, `implements`, `extends`, polymorphism, default methods, functional interfaces (one-method interfaces + lambdas), class-diagram `..|>`.

No collections (08) — use arrays. No Swing (09). In Eclipse, put these classes in package `ex06` of your `playground` project (right-click `ex06` ▸ New ▸ Class; run with Run As ▸ Java Application).

## Exercise 1 — A `Saveable` mixin

**Goal:** Give saving to classes that already share an abstract superclass.

**Build:**
1. Create class `SaveableDemo` in package `ex06`: `abstract class Figure { abstract double area(); }`, two subclasses `Square` and `Circle`.
2. Add `interface Saveable { String serialize(); }` and make **both** figures implement it without editing `Figure`.
3. Add `static void saveAll(Saveable[] items)` that prints each `serialize()` with `System.out.println`.
4. `main`: a `Figure[]` array and a `Saveable[]` array, print both.

**Rules:** `Figure` unchanged; no `instanceof`; each `serialize()` returns a format you could parse back, e.g. `SQUARE;3.0`.

## Exercise 2 — Functional interface and lambda

**Goal:** Use a single-method interface as a plug-in rule.

**Build:**
1. `interface Validator { boolean test(String s); }` — one method, so a lambda fits.
2. `static void printKept(String[] xs, Validator v)` — loop over `xs` and print every string where `v.test(s)` is `true`.
3. Call it twice from `main` with two different lambdas: one that keeps non-empty strings (`s -> !s.isEmpty()`), one that keeps strings longer than 2 (`s -> s.length() > 2`).
4. Run it on `{" ank a ", "", "b", "  "}`.

**Rules:** no class implementing `Validator` — a lambda line each.

## Exercise 3 — Interface or abstract class?

**Goal:** A 6-row decision table.

**Build:** For each scenario choose interface / abstract class / both, and write the one-sentence reason:
(a) all figures share `colour` and a `log(msg)` helper, plus need their own `draw()`;
(b) "can be printed" for `Employee`, `Invoice`, `Report` which already extend three different classes;
(c) you want `Comparable` sorting for `Song`;
(d) a `Shape` family where every subclass needs a common constructor;
(e) a pluggable `FeeRule` that clients supply per season;
(f) `default boolean largerThan(Shape other)` built from `area()`.

**Rules:** decision table in `notes/ex06-decision.md`, 6 rows.

## Solutions

### Exercise 1

```java
abstract class Figure { abstract double area(); }

interface Saveable { String serialize(); }

class Square extends Figure implements Saveable {
    private final double side;
    Square(double side) { this.side = side; }
    double area() { return side * side; }
    @Override public String serialize() { return "SQUARE;" + side; }
}

class Circle extends Figure implements Saveable {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    double area() { return Math.PI * radius * radius; }
    @Override public String serialize() { return "CIRCLE;" + radius; }
}

public class SaveableDemo {
    static void saveAll(Saveable[] items) {
        for (Saveable s : items) System.out.println(s.serialize());
    }
    public static void main(String[] args) {
        Square sq = new Square(3);
        Circle c = new Circle(1);
        saveAll(new Saveable[] { sq, c });
    }
}
```

**Why it works:** `Figure` stays a pure "shapes" abstraction; `Saveable` is a second ability added where it belongs. `saveAll` knows only `Saveable`, so a `Note` that doesn't extend `Figure` can join the array later. This is the "seam" the Adapter pattern uses.

### Exercise 2

```java
interface Validator { boolean test(String s); }

public class ValidatorDemo {
    static void printKept(String[] xs, Validator v) {
        for (String s : xs) {
            if (v.test(s)) System.out.println("[" + s + "]");
        }
    }
    public static void main(String[] args) {
        String[] xs = { " ank a ", "", "b", "  " };
        System.out.println("not empty:");
        printKept(xs, s -> !s.isEmpty());        // lambda = the body of Validator.test
        System.out.println("longer than 2:");
        printKept(xs, s -> s.length() > 2);
    }
}
```

**Why it works:** an interface with **exactly one method** can be implemented by a lambda — Java fills in `test(String s)` with the lambda body. That's why the JDK can use lambdas wherever it expects a one-method interface (you saw the same thing with `ActionListener` in lesson 09 and `Runnable` in lesson 10).

### Exercise 3

| # | Choice | Reason |
|---|---|---|
| a | abstract class | shared `colour` field and helper = shared state/implementation, and it's a genuine is-a family |
| b | interface | the three classes already have superclasses; only a capability can be added |
| c | interface (`Comparable<Song>`) | one capability, already a JDK interface; no state |
| d | abstract class | needs a constructor and probably shared fields |
| e | interface | pluggable rule, client supplies implementations; no sharing wanted |
| f | default method on the interface | computable from the interface's own `area()`, so it can live there without state |

**Why it works:** the deciding questions are "is there shared state/implementation?" (abstract class) and "does an unrelated class need this capability?" (interface). `default` methods let an interface carry behaviour that depends only on its abstract methods.
