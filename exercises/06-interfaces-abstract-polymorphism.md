# 06 — Extra exercises

**Allowed concepts:** lessons 00–06 — interfaces, abstract classes, `implements`, `extends`, polymorphism, default methods, functional interfaces, class-diagram `..|>`.

You'll see `List` and `List.of` here — read [java-primer.md](../java-primer.md) §2 (2 min) if they're new; you meet collections properly in lesson 08. No Swing (09).

## Exercise 1 — A `Saveable` mixin

**Goal:** Give saving to classes that already share an abstract superclass.

**Build:**
1. `playground/SaveableDemo.java`: `abstract class Figure { abstract double area(); }`, two subclasses `Square` and `Circle`.
2. Add `interface Saveable { String serialize(); }` and make **both** figures implement it without editing `Figure`.
3. Add a `static void saveAll(List<Saveable> items, PrintStream out)` that prints each `serialize()`.
4. `main`: a figure list and a saveable list, and print both.

**Rules:** `Figure` unchanged; no `instanceof`; each `serialize()` returns a format you could parse back, e.g. `SQUARE;3.0`.

## Exercise 2 — Functional interface and lambda

**Goal:** Use a single-method interface as a plug-in rule.

**Build:**
1. `@FunctionalInterface interface Validator { boolean test(String s); }`.
2. `static List<String> keep(List<String> xs, Validator v)`.
3. Call it three ways: lambda rejecting empty/blank, method reference to `String::isBlank` negated (or a named static method), and a `Predicate<String>` in the same signature (show they're structurally equal).
4. Print results for `List.of(" ank a ", "", "b", "  ")`.

**Rules:** no named class implementing `Validator` unless you also want to show the contrast; one lambda line each.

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
import java.io.PrintStream;
import java.util.List;

abstract class Figure { abstract double area(); }

interface Saveable { String serialize(); }

class Square extends Figure implements Saveable {
    private final double side;
    Square(double side) { this.side = side; }
    double area() { return side * side; }
    public String serialize() { return "SQUARE;" + side; }
}

class Circle extends Figure implements Saveable {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    double area() { return Math.PI * radius * radius; }
    public String serialize() { return "CIRCLE;" + radius; }
}

public class SaveableDemo {
    static void saveAll(List<Saveable> items, PrintStream out) {
        for (Saveable s : items) out.println(s.serialize());
    }
    public static void main(String[] args) {
        Square sq = new Square(3);
        Circle c = new Circle(1);
        saveAll(List.of(sq, c), System.out);
    }
}
```

**Why it works:** `Figure` stays a pure "shapes" abstraction; `Saveable` is a second ability added where it belongs. `saveAll` knows only `Saveable`, so a `Note` that doesn't extend `Figure` can join the list later. This is the "seam" the Adapter pattern uses.

### Exercise 2

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Predicate;

@FunctionalInterface
interface Validator { boolean test(String s); }

public class ValidatorDemo {
    static List<String> keep(List<String> xs, Validator v) {
        List<String> out = new ArrayList<>();
        for (String s : xs) if (v.test(s)) out.add(s);
        return out;
    }
    static List<String> keepP(List<String> xs, Predicate<String> p) {
        List<String> out = new ArrayList<>();
        for (String s : xs) if (p.test(s)) out.add(s);
        return out;
    }
    public static void main(String[] args) {
        List<String> xs = List.of(" ank a ", "", "b", "  ");
        System.out.println(keep(xs, s -> !s.isBlank()));
        System.out.println(keep(xs, s -> s.length() > 2));
        System.out.println(keepP(xs, s -> !s.isBlank()));
    }
}
```

**Why it works:** a one-method interface can be implemented by a lambda; `Predicate<String>` has the same single-method shape (`test`), so the two methods are interchangeable to the compiler (structural equality). That's why the JDK can standardise functional interfaces.

### Exercise 3

| # | Choice | Reason |
|---|---|---|
| a | abstract class | shared `colour` field and helper = shared state/implementation, and it's a genuine is-a family |
| b | interface | the three classes already have superclasses; only a capability can be added |
| c | interface (`Comparable<Song>`) | one capability, already a JDK interface; no state |
| d | abstract class | needs a constructor and probably shared fields |
| e | interface | pluggable rule, client supplies implementations; no sharing wanted |
| f | default method on the interface | computable from the interface's own `area()`, so it can live there without state |

**Why it works:** the deciding questions are "is there shared state/implementation?" (abstract class) and "does an unrelated class need this capability?" (interface). `default` methods let an interface carry behaviour that depends only on its abstract methods — that's how `Comparator.reversed()` works too.
