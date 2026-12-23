# 08 — Extra exercises

**Allowed concepts:** lessons 00–08 — `List`, `ArrayList`, `LinkedList`, `Vector`, `Set`, `HashSet`, `Map`, `HashMap`, `TreeMap`, `Comparator`, generics, `equals`/`hashCode`, `removeIf`.

In Eclipse, put these classes in package `ex08` of your `playground` project (right-click `ex08` ▸ New ▸ Class; run with Run As ▸ Java Application).

## Exercise 1 — Timing and choosing

**Goal:** Feel the difference between `ArrayList`, `LinkedList` and `Vector`.

**Build:**
1. Create class `ListBench` in package `ex08`: a `static void bench(String kind, List<String> list)` that inserts 100 000 strings at **index 0** and 100 000 at the **end**, timing each with `System.nanoTime()` and printing a line per kind.
2. `main` calls it three times: `bench("ArrayList", new ArrayList<>());`, then `LinkedList`, then `Vector`.
3. Run it. Read: `LinkedList` wins at index 0, `ArrayList` wins at the end, `Vector` is slower than `ArrayList` at both.
4. Write 3 sentences explaining which operation is O(1) vs O(n) for each and why `Vector` is legacy.
5. Declare all three as `List<String>` and swap implementations in one line — note what that proves.

**Rules:** one line per kind; no `get(i)` loops on `LinkedList`. (`System.nanoTime()` is a clock in nanoseconds — subtract two readings to get elapsed time; `/ 1_000_000` gives milliseconds.)

## Exercise 2 — Comparator chains

**Goal:** Sort a list of employees by two keys, both directions.

**Build:**
1. Create class `Comparators` in package `ex08`: a plain `class Employee` with `private final String name, dept; private final int salary;` getters `name()`, `dept()`, `salary()` and a `toString()`.
2. Put 6 employees in an `ArrayList<Employee>` (2 depts).
3. Sort by salary descending: `es.sort((a, b) -> b.salary() - a.salary());` — print.
4. Sort by dept A→Z, then salary high→low in **one** lambda: first `int c = a.dept().compareTo(b.dept()); if (c != 0) return c;` then `return b.salary() - a.salary();` — print.
5. Sort by name length, then alphabetically — print.

**Rules:** use `List.sort(comparator)`; one list, three sorts. (`String.compareTo` returns negative/zero/positive — the same rule as a comparator: negative means `a` before `b` alphabetically.)

## Exercise 3 — Generics: raw vs typed, and a tiny generic method

**Goal:** See what generics catch, and write one generic method.

**Build:**
1. `List raw = new ArrayList(); raw.add("x"); raw.add(42);` — compile, run, print, note the unchecked warning.
2. `List<String> typed = new ArrayList<>(); typed.add(42);` — capture the compile error line in notes.
3. Write `static <T> T first(List<T> xs) { return xs.get(0); }` and call it with a `List<Integer>` and a `List<String>`.

**Rules:** no casts in `first`; `T` is the "some type" placeholder — the compiler fills it in per call.

## Solutions

### Exercise 1

```java
import java.util.*;

public class ListBench {
    static void bench(String kind, List<String> list) {
        long t0 = System.nanoTime();
        for (int i = 0; i < 100_000; i++) list.add(0, "x");    // insert at the FRONT
        long t1 = System.nanoTime();
        for (int i = 0; i < 100_000; i++) list.add("end");     // insert at the END
        long t2 = System.nanoTime();
        System.out.println(kind + "   front: " + (t1 - t0) / 1_000_000 + " ms"
                                 + "   end: " + (t2 - t1) / 1_000_000 + " ms");
    }

    public static void main(String[] args) {
        bench("ArrayList",  new ArrayList<>());
        bench("LinkedList", new LinkedList<>());
        bench("Vector",     new Vector<>());
    }
}
```

**Why it works:** `ArrayList` inserts at index 0 by shifting every element (O(n)), `LinkedList` only rewires two nodes (O(1) at the head); at the end, `ArrayList` appends (O(1)) while `LinkedList` allocates a node each time. `Vector` does the same as `ArrayList` but every method is `synchronized` — extra cost for threads you don't use. Swap `new ArrayList<>()` for `new LinkedList<>()` with the *same declared type* (`List<String>`) proves you coded to the interface.

### Exercise 2

```java
import java.util.*;

class Employee {
    private final String name;
    private final String dept;
    private final int salary;

    Employee(String name, String dept, int salary) {
        this.name = name; this.dept = dept; this.salary = salary;
    }
    String name() { return name; }
    String dept() { return dept; }
    int salary() { return salary; }
    @Override public String toString() { return name + " (" + dept + ", " + salary + ")"; }
}

public class Comparators {
    public static void main(String[] args) {
        List<Employee> es = new ArrayList<>();
        es.add(new Employee("Ada", "tech", 52000));
        es.add(new Employee("Bo", "tech", 47000));
        es.add(new Employee("Cissi", "sales", 51000));
        es.add(new Employee("Dan", "sales", 47000));
        es.add(new Employee("Eva", "tech", 51000));
        es.add(new Employee("Finn", "sales", 43000));

        // 1. salary high -> low
        es.sort((a, b) -> b.salary() - a.salary());
        System.out.println(es);

        // 2. dept A->Z, then salary high->low
        es.sort((a, b) -> {
            int byDept = a.dept().compareTo(b.dept());
            if (byDept != 0) return byDept;
            return b.salary() - a.salary();
        });
        System.out.println(es);

        // 3. name length short->long, then alphabetically
        es.sort((a, b) -> {
            int byLen = a.name().length() - b.name().length();
            if (byLen != 0) return byLen;
            return a.name().compareTo(b.name());
        });
        System.out.println(es);
    }
}
```

**Why it works:** a comparator lambda returns a number: negative → `a` first, zero → same place, positive → `b` first. To sort by two keys, compare the first key; only if it ties (returns `0`) compare the second. `String.compareTo` follows the same negative/zero/positive rule, alphabetically. The rule lives outside `Employee`, so the same list can be sorted three ways without touching the class.

### Exercise 3

```java
import java.util.*;

public class GenericsDemo {
    static <T> T first(List<T> xs) { return xs.get(0); }

    public static void main(String[] args) {
        List raw = new ArrayList();              // raw: no <...> — accepts anything
        raw.add("x");
        raw.add(42);
        System.out.println(raw);                 // [x, 42]

        List<String> typed = new ArrayList<>();
        typed.add("x");
        // typed.add(42);                        // compile error — generics doing its job

        List<Integer> numbers = new ArrayList<>();
        numbers.add(3);
        numbers.add(9);
        System.out.println(first(numbers));      // 3   — T is Integer here

        List<String> words = new ArrayList<>();
        words.add("pear");
        System.out.println(first(words));        // pear — T is String here
    }
}
```

**Why it works:** the raw `List` accepts anything and only fails *later*, when you read an element out and cast it (the "unchecked" warning is the compiler telling you so). `List<String>.add(42)` fails right at the call site — the type is known. In `static <T> T first(List<T> xs)`, `T` means "some type": the compiler fills it in from the argument (`Integer`, `String`, …) and checks the return type matches.
