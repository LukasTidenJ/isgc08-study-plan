# 08 — Collections and generics

**Goal:** Pick the right collection, use interface types, sort with a comparator, and make your own objects work in `Set` and `Map`.

**Before this:** `lessons/07-packages-jars-javadoc.md`

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Create `playground/CollectionsDemo.java` and type the first two lines of `main`: `List<String> words = new ArrayList<>(List.of("pear", "fig", "apple", "fig"));` and `System.out.println(words);` — run it if you like.

## The idea

A **collection** stores many objects so you don't have to write arrays everywhere. **Always declare the variable as the interface type** (`List`, `Set`, `Map`) and pick the implementation (`ArrayList`, `HashSet`, `HashMap`) separately:

```java
List<String> names = new ArrayList<>();   // "a list of Strings, backed by an array list"
```

Read `List<String>` as **"a list of String"** — the `<String>` is the type inside the list (generics); the compiler stops you adding anything else.

| You need | Interface | Implementation | Why |
|---|---|---|---|
| ordered, indexable, duplicates allowed | `List` | `ArrayList` | fast `get(i)`, fast append — the default choice |
| add/remove at the ends a lot | `List`/`Deque` | `LinkedList` | O(1) ends, but slow `get(i)` |
| unique elements | `Set` | `HashSet` | fast lookup, unsorted |
| sorted unique | `Set` | `TreeSet` | needs comparable elements |
| key → value | `Map` | `HashMap` | fast `get(key)`, unsorted |
| sorted keys | `Map` | `TreeMap` | `get` is O(log n) |
| old synchronized list | `List` | `Vector` | legacy; slower — prefer `ArrayList` |

**The `equals`/`hashCode` rule.** `HashSet` and `HashMap` find things by `hashCode()` (which bucket?) and confirm with `equals()`. So if two objects are equal, they **must** have the same hash code — override **both** (or let Eclipse generate them: Source ▸ Generate hashCode() and equals()). Without them, two equal-looking tags both go into a `Set`, and `map.get(new Tag("sale", 2))` returns `null`.

**Sorting** uses a `Comparator` — a little rule object you can write inline as a **lambda**:

```java
list.sort((a, b) -> a.weight() - b.weight());              // classic lambda
list.sort(Comparator.comparingInt(t -> t.weight()));       // or the ready-made builder
list.sort(Comparator.comparingInt(t -> t.weight()).reversed());
```

New syntax here: `w -> w.equals("fig")` is a **lambda**, `Tag::weight` is a **method reference** (`t -> t.weight()` in short). Reading only — [java-primer.md](../java-primer.md) §4 and §6 (2 min).

**Removing while iterating:** `for (String s : list) if (bad(s)) list.remove(s);` throws `ConcurrentModificationException`. Use **`list.removeIf(s -> bad(s))`** instead.

**`List.of(a, b)`** makes a fixed-size list on the spot; `new ArrayList<>(List.of(...))` makes a *growable* copy of it.

## Type it — build it up

`playground/CollectionsDemo.java` in six small steps. Compile after each (`javac -d out playground/CollectionsDemo.java`, then `java -cp out CollectionsDemo`).

**Step 1 — a List you can change.**

```java
import java.util.*;

public class CollectionsDemo {
    public static void main(String[] args) {
        List<String> words = new ArrayList<>(List.of("pear", "fig", "apple", "fig"));
        words.add("kiwi");
        System.out.println(words);             // [pear, fig, apple, fig, kiwi]
        System.out.println(words.size());      // 5
        System.out.println(words.get(0));      // pear
    }
}
```

**Step 2 — a Set drops duplicates.**

```java
Set<String> unique = new HashSet<>(words);
System.out.println(unique);                // 4 words — order may vary
```

Notice the second `"fig"` disappeared. A `List` keeps order and duplicates; a `Set` doesn't.

**Step 3 — a Map looks things up by key.**

```java
Map<String, Integer> weight = new HashMap<>();
weight.put("pear", 3);
weight.put("fig", 1);
System.out.println(weight.get("fig"));             // 1
System.out.println(weight.getOrDefault("kiwi", 0)); // 0  (no crash for a missing key)
```

**Step 4 — remove by rule.**

```java
words.removeIf(w -> w.equals("fig"));       // "remove every w where w equals fig"
System.out.println(words);                  // [pear, apple, kiwi]
```

**Step 5 — sort your own objects.** Add a small class inside `CollectionsDemo`:

```java
    static class Tag {
        private final String name;
        private final int weight;
        Tag(String name, int weight) { this.name = name; this.weight = weight; }
        String name() { return name; }
        int weight() { return weight; }
        @Override public String toString() { return name + ":" + weight; }
    }
```

and in `main`:

```java
List<Tag> tags = new ArrayList<>(List.of(
    new Tag("sale", 2), new Tag("new", 5), new Tag("eco", 3)));
tags.sort(Comparator.comparingInt(t -> t.weight()).reversed());
System.out.println(tags);                   // [new:5, eco:3, sale:2]
```

**Step 6 — prove the `equals` rule.** Still in `main`:

```java
System.out.println(new Tag("sale", 2).equals(new Tag("sale", 2)));  // false — no equals()!
Set<Tag> tagSet = new HashSet<>();
tagSet.add(new Tag("sale", 2));
tagSet.add(new Tag("sale", 2));
System.out.println(tagSet.size());          // 2 — two "equal" tags both kept
```

Now add `equals` + `hashCode` inside `Tag` (copy from the cheat sheet above — `Objects.equals(name, t.name) && weight == t.weight`, `Objects.hash(name, weight)`), rerun: `true` and `1`. That's the contract.

## Exercise — build it yourself

`playground/TagBook.java` — do the six steps yourself, slightly differently.

1. `class Tag` with `private final String name; private final int weight;`, a constructor, `name()`, `weight()`, `toString()`. **No** `equals`/`hashCode` yet.
2. Make a `Set<Tag>` and add `new Tag("sale", 2)` **twice**. Print the size — expect **2** (that's the bug you are about to fix).
3. Add `equals` and `hashCode`; rerun → size **1**.
4. Make a `Map<String, Tag>` keyed by name, put 3 tags in it, and do `get` with a freshly made key string. Print the result.
5. Sort a `List<Tag>` by weight ascending, then by name length descending using two different `Comparator`s; print both orders.
6. Filter out weight < 2 with `removeIf`; print the list.

**Rules:** variables declared as `Set`/`Map`/`List` (interfaces); no `instanceof`, no casts, no raw types; `equals` and `hashCode` must use the same fields.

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
            if (!(o instanceof Tag)) return false;
            Tag t = (Tag) o;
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
        System.out.println(byName.get("eco"));                 // eco:3

        List<Tag> tags = new ArrayList<>(byName.values());

        List<Tag> byWeight = new ArrayList<>(tags);
        byWeight.sort(Comparator.comparingInt(Tag::weight));
        System.out.println(byWeight);                          // sale:2, eco:3, new:5 (HashMap order may vary)

        List<Tag> byNameLen = new ArrayList<>(tags);
        byNameLen.sort(Comparator.comparingInt((Tag t) -> t.name().length()).reversed());
        System.out.println(byNameLen);                         // sale:2, eco:3, new:5

        tags.removeIf(t -> t.weight() < 2);
        System.out.println(tags);
    }
}
```

**Why it works:**

- **`Set<Tag> set = new HashSet<>()`** — declared as the interface, built as an implementation; changing to `TreeSet` would be a one-line edit in the constructor.
- **`HashSet` calls `hashCode()` then `equals()`**: with both overridden on the same fields (`name`, `weight`), the second `sale:2` is seen as already present → size 1.
- **`byName.get("eco")`** works because the *key* is a `String` and `String` already implements `equals`/`hashCode`.
- **`Comparator.comparingInt(Tag::weight)`** builds a sort rule from a method; the rule lives outside `Tag`, so the same list can be sorted differently later without touching the class.
- **`removeIf`** removes through the list's own iterator — no `ConcurrentModificationException`.

## Check yourself

1. Why must `equals` and `hashCode` use the same fields?
2. `for (Tag t : list) if (t.weight() < 2) list.remove(t);` — what goes wrong, and what do you use instead?

**Key:** 1. A `HashMap`/`HashSet` picks the bucket from `hashCode` and only compares `equals` inside that bucket; equal objects with different hash codes land in different buckets and are never found. 2. `ConcurrentModificationException` — the iterator notices the list changed; use `list.removeIf(...)`.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Pick the right collection (`List` / `Set` / `Map` + implementation) for a job.
- Declare interface types and use generics without casts.
- Sort with `Comparator`s, filter with `removeIf`, and make `equals`/`hashCode` work in `HashSet`/`HashMap`.

**Next:** `lessons/09-swing-basics.md` — windows, components, layouts and custom painting.
