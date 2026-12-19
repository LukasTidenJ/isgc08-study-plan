# 08 — Extra exercises

**Allowed concepts:** lessons 01–08 — `List`, `ArrayList`, `LinkedList`, `Vector`, `Set`, `HashSet`, `Map`, `HashMap`, `TreeMap`, `Deque`, `Comparator`, `Comparable`, generics, `equals`/`hashCode`, `removeIf`.

## Exercise 1 — Timing and choosing

**Goal:** Feel the difference between `ArrayList`, `LinkedList` and `Vector`.

**Build:**
1. `playground/ListBench.java`: for each of the three, insert 100 000 strings at **index 0** and 100 000 at the **end**; time each with `System.nanoTime()`; print a table.
2. Read: `LinkedList` wins at index 0, `ArrayList` wins at the end, `Vector` is slower than `ArrayList` at both.
3. Write 3 sentences explaining which operation is O(1) vs O(n) for each and why `Vector` is legacy.
4. Declare all three as `List<String>` and swap implementations in one line — note what that proves.

**Rules:** one table with times; no `get(i)` loops on `LinkedList`.

## Exercise 2 — Comparator chain

**Goal:** Sort a list of records by two keys, both directions.

**Build:**
1. `playground/Comparators.java`: `record Employee(String name, String dept, int salary)` with 6 employees (2 depts).
2. Sort by salary descending; print.
3. Sort by dept ascending, then salary descending — `Comparator.comparing(Employee::dept).thenComparing(Comparator.comparingInt(Employee::salary).reversed())`.
4. Sort by name length, then alphabetically.
5. Make the class `Comparable<Employee>` by salary too and note when `Comparable` is the wrong choice (two different natural orders?).

**Rules:** use `List.sort(comparator)`; no `Collections.sort(list)` without comparator; one list, three sorts.

## Exercise 3 — Generics: raw vs typed, and a bounded helper

**Goal:** See what generics catch, and write one generic method.

**Build:**
1. `List raw = new ArrayList(); raw.add("x"); raw.add(42);` — compile, run, print, note the unchecked warning.
2. `List<String> typed = new ArrayList<>(); typed.add(42);` — capture the compile error line in notes.
3. Write `static <T extends Comparable<T>> T max(List<T> xs)` and call it with `List<Integer>` and `List<String>`.
4. Call it with a `List<Object>` to see the compile error.

**Rules:** no casts in `max`; the type parameter must be `<T extends Comparable<T>>`.

## Solutions

### Exercise 1

```java
import java.util.*;

public class ListBench {
    public static void main(String[] args) {
        for (String kind : new String[]{"ArrayList", "LinkedList", "Vector"}) {
            List<String> list = switch (kind) {
                case "LinkedList" -> new LinkedList<>();
                case "Vector" -> new Vector<>();
                default -> new ArrayList<>();
            };
            long t0 = System.nanoTime();
            for (int i = 0; i < 100_000; i++) list.add(0, "x");
            long t1 = System.nanoTime();
            for (int i = 0; i < 100_000; i++) list.add("end");
            long t2 = System.nanoTime();
            System.out.printf("%-11s front %.1f ms  end %.1f ms%n",
                kind, (t1 - t0) / 1e6, (t2 - t1) / 1e6);
        }
    }
}
```

**Why it works:** `ArrayList` inserts at index 0 by shifting every element (O(n)), `LinkedList` only rewires two nodes (O(1) at the head); at the end, `ArrayList` appends (amortised O(1)) while `LinkedList` allocates a node each time. `Vector` does the same as `ArrayList` but every method is `synchronized` — the extra cost for multiple threads you don't use. Swap `new ArrayList<>()` for `new LinkedList<>()` with the *same declared type* proves you coded to the interface.

### Exercise 2

```java
import java.util.*;

public class Comparators {
    record Employee(String name, String dept, int salary) {}

    public static void main(String[] args) {
        List<Employee> es = new ArrayList<>(List.of(
            new Employee("Ada", "tech", 52000), new Employee("Bo", "tech", 47000),
            new Employee("Cissi", "sales", 51000), new Employee("Dan", "sales", 47000),
            new Employee("Eva", "tech", 51000), new Employee("Finn", "sales", 43000)));

        es.sort(Comparator.comparingInt(Employee::salary).reversed());
        System.out.println(es);
        es.sort(Comparator.comparing(Employee::dept)
                .thenComparing(Comparator.comparingInt(Employee::salary).reversed()));
        System.out.println(es);
        es.sort(Comparator.comparingInt((Employee e) -> e.name().length())
                .thenComparing(Employee::name));
        System.out.println(es);
    }
}
```

**Why it works:** `thenComparing` chains rules in priority order; `reversed()` reverses the rule it's attached to. A `Comparable` natural order lives *inside* the class and there can be only one — so salary-natural plus dept-first can't both be `Comparable`; use `Comparator`s for alternative orderings.

### Exercise 3

```java
import java.util.*;

public class GenericsDemo {
    static <T extends Comparable<T>> T max(List<T> xs) {
        T best = xs.get(0);
        for (T x : xs) if (x.compareTo(best) > 0) best = x;
        return best;
    }
    public static void main(String[] args) {
        System.out.println(max(List.of(3, 9, 1)));
        System.out.println(max(List.of("pear", "apple", "fig")));
        // max(List.of(new Object()));  // compile error: Object is not Comparable
    }
}
```

**Why it works:** the raw `List` accepts anything and only fails *later* when you cast (unchecked warning is the compiler telling you so). `List<String>.add(42)` fails at the call site — the type is known. `T extends Comparable<T>` is a bound: the body may call `compareTo` on `T`, and the compiler checks the argument list really is comparable.
