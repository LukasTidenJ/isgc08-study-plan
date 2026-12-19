# 08 — Collections and generics

**Goal:** Pick the right collection, use interface types, sort with a comparator, and make your own objects work in `Set` and `Map`.

**Before this:** `lessons/07-packages-jars-javadoc.md`

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Create `playground/CollectionsDemo.java` and type the first two lines of `main`: `List<String> words = new ArrayList<>(List.of("pear", "fig", "apple", "fig"));` and `System.out.println(words);` — run it if you like.

## The idea

A **collection** stores many objects. Always declare the variable as the **interface** type and pick the implementation separately:

```java
List<String> names = new ArrayList<>();   // default choice for an ordered list
```

| You need | Interface | Implementation | Why |
|---|---|---|---|
| ordered, indexable, duplicates | `List` | `ArrayList` | fast `get(i)`, fast append |
| add/remove at both ends, middle | `List`/`Deque` | `LinkedList`/`ArrayDeque` | O(1) ends, but slow `get(i)` |
| legacy synchronized list | `List` | `Vector` | you'll meet it in old code; slower, prefer `ArrayList` |
| unique elements | `Set` | `HashSet` | fast lookup; unsorted |
| sorted unique | `Set` | `TreeSet` | elements must be comparable |
| key → value | `Map` | `HashMap` | fast `get(key)`; unsorted |
| sorted keys | `Map` | `TreeMap` | `get` is O(log n) |

**Generics** (`List<Shape>`) make the compiler check types: you can't put an `Integer` in a `List<String>`, and you get no cast when reading. Use the interface type (`List<Shape>`) in fields, parameters and return types.

**The `equals`/`hashCode` rule:** `HashSet` and `HashMap` find things by `hashCode()` and confirm with `equals()`. If two objects are equal, they **must** have the same hash code. Override both (Eclipse: **Source → Generate hashCode() and equals()**):

```java
@Override public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Tag t)) return false;
    return weight == t.weight && Objects.equals(name, t.name);
}
@Override public int hashCode() { return Objects.hash(name, weight); }
```

Without them, two equal-looking `Tag`s both get added to a `Set`, and `map.get(new Tag("x", 1))` returns `null`.

**Sorting** uses either `Comparable` (a natural order built into the class) or a **`Comparator`** (an external, swappable rule):

```java
list.sort(Comparator.comparing(Tag::nameLength).reversed());
```

A `Comparator` is the first GoF-shaped thing in the JDK: a swappable algorithm object (*Strategy*).

**Removing while iterating:** `for (String s : list) if (bad(s)) list.remove(s);` throws `ConcurrentModificationException`. Use `list.removeIf(s -> bad(s))` or `Iterator.remove()`.

## Type it

> New syntax here: `w -> w.equals("fig")` is a **lambda** and `Tag::weight` is a **method reference** — read [java-primer.md](../java-primer.md) §4 and §6 (2 min) if these are new. You only need to recognise them, not invent them.

`playground/CollectionsDemo.java`:

```java
import java.util.*;

public class CollectionsDemo {
    static class Tag {
        private final String name;
        private final int weight;
        Tag(String name, int weight) { this.name = name; this.weight = weight; }
        String name() { return name; }
        int weight() { return weight; }
        @Override public String toString() { return name + ":" + weight; }
    }

    public static void main(String[] args) {
        List<String> words = new ArrayList<>(List.of("pear", "fig", "apple", "fig"));
        Set<String> unique = new HashSet<>(words);
        System.out.println("unique: " + unique);          // 3 words (order may differ)

        Map<String, Integer> weight = new HashMap<>();
        weight.put("pear", 3);
        weight.put("fig", 1);
        System.out.println(weight.get("fig"));          // 1
        System.out.println(weight.getOrDefault("kiwi", 0)); // 0 — no NPE

        words.removeIf(w -> w.equals("fig"));
        System.out.println(words);                      // [pear, apple]

        List<Tag> tags = new ArrayList<>(List.of(
            new Tag("sale", 2), new Tag("new", 5), new Tag("eco", 3)));
        tags.sort(Comparator.comparingInt(Tag::weight).reversed());
        System.out.println(tags);                       // [new:5, eco:3, sale:2]
    }
}
```

**Try this:** `System.out.println(new Tag("sale", 2).equals(new Tag("sale", 2)));` prints **false** — the `Tag` class above has no `equals` of its own, so Java compares "is this the very same object?" and answers no. Put two equal-looking `new Tag("sale", 2)` in a `HashSet` and you get **two** entries. Add `equals` and `hashCode` (formula under the table above) and it becomes one entry — that's the whole contract.

Also note: `new ArrayList<>(List.of("a", "b"))` makes a **growable** copy of a fixed-size `List.of(...)` list, which is why `words.removeIf(...)` works on it.

## Exercise — build it yourself

Build `TagBook` — a small program exercising `Set`, `Map`, `Comparator` and `equals`/`hashCode`.

1. Create `playground/TagBook.java`.
2. `class Tag` with `private final String name; private final int weight;`, constructor, getters, **no** `equals`/`hashCode` yet.
3. Build a `Set<Tag>` and add `new Tag("sale", 2)` twice. Print the set size (expect 2 — the bug).
4. Add `equals`/`hashCode` and rerun. Size should be 1.
5. Build `Map<String, Tag>` keyed by name; put 3 tags; call `get` with a freshly constructed key object and print.
6. Sort a `List<Tag>` by weight ascending, then by name length descending using two `Comparator`s; print both orders.
7. Filter out weight < 2 with `removeIf`; print the list.

**Rules:** interface types for variables (`Set`/`Map`/`List`). No `instanceof`, no casts, no raw types. `equals` and `hashCode` must use the same fields.

## Solution — compare after you finish

```java
import java.util.*;

public class TagBook {
    static class Tag {
        private final String name;
        private final int weight;
        Tag(String name, int weight) { this.name = name; this.weight = weight; }
        String name() { return name; }
        int weight() { return weight; }

        @Override public boolean equals(Object o) {
            if (this == o) return true;
            if (!(o instanceof Tag t)) return false;
            return weight == t.weight && Objects.equals(name, t.name);
        }
        @Override public int hashCode() { return Objects.hash(name, weight); }
        @Override public String toString() { return name + ":" + weight; }
    }

    public static void main(String[] args) {
        Set<Tag> set = new HashSet<>();
        set.add(new Tag("sale", 2));
        set.add(new Tag("sale", 2));
        System.out.println("set size: " + set.size());         // 1

        Map<String, Tag> byName = new HashMap<>();
        for (Tag t : List.of(new Tag("sale", 2), new Tag("new", 5), new Tag("eco", 3)))
            byName.put(t.name(), t);
        System.out.println(byName.get(new String("eco")));     // eco:3

        List<Tag> tags = new ArrayList<>(byName.values());
        List<Tag> byWeight = new ArrayList<>(tags);
        byWeight.sort(Comparator.comparingInt(Tag::weight));
        System.out.println(byWeight);                          // sale:2, eco:3, new:5

        List<Tag> byNameLen = new ArrayList<>(tags);
        byNameLen.sort(Comparator.comparingInt((Tag t) -> t.name().length()).reversed());
        System.out.println(byNameLen);                         // sale:2, eco:3, new:5

        tags.removeIf(t -> t.weight() < 2);
        System.out.println(tags);                              // sale:2, eco:3
    }
}
```

**Why it works:**

- **`Set` is declared as a `Set<Tag>` and built as `HashSet<>`** — swapping to `TreeSet` would be a one-line change in the constructor, nothing else.
- **`HashSet` calls `hashCode()` then `equals()`** — with both overridden on `name`+`weight`, the second `sale:2` is recognised as already present, size drops from 2 to 1.
- **`byName.get(new String("eco"))` works because the key is the `String` and `String` has its own `equals`/`hashCode`.**
- **`Comparator.comparingInt(...).reversed()`** composes a rule from a method reference — the sort logic is separate from `Tag`, so the same list can be sorted differently later without editing `Tag` (that's the Strategy idea again).
- **`removeIf`** mutates through the list and avoids the iterator-invalidation crash.

## Check yourself

1. Why must `equals` and `hashCode` use the same fields?
2. `for (Tag t : list) if (t.weight() < 2) list.remove(t);` — what happens and what do you use instead?

**Key:** 1. A `HashMap`/`HashSet` picks the bucket by `hashCode` and only compares `equals` inside that bucket; if equal objects hash differently they land in different buckets and are never found/recognised. 2. `ConcurrentModificationException` — the iterator notices the list changed under it; use `list.removeIf(...)` or `iterator.remove()`.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Pick the right collection (`List` / `Set` / `Map` + implementation) for a job.
- Declare interface types and use generics without casts.
- Sort with `Comparator`s, filter with `removeIf`, and make `equals`/`hashCode` work in `HashSet`/`HashMap`.

**Next:** `lessons/09-swing-basics.md` — windows, components, layouts and custom painting.
