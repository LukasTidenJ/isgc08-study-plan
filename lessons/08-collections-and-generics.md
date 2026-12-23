# 08 — Collections and generics

**Goal:** Pick the right collection, use interface types, sort with a comparator, and make your own objects work in `Set` and `Map`.

**Before this:** `lessons/07-packages-jars-javadoc.md`

**Time:** 45–60 min.

---

> **Start in 2 minutes:** In Eclipse, right-click `src` in your `playground` project ▸ **New ▸ Package** ▸ `lesson08`. Then right-click `lesson08` ▸ **New ▸ Class** ▸ `CollectionsDemo`. Paste the 10-line Step 1 program under the `package lesson08;` line and press the green run (right-click in the editor ▸ Run As ▸ Java Application). You'll see your first `List`.

## The idea

A **collection** stores many objects and gives you methods to add, look up, remove and loop — so you don't have to write arrays everywhere. **Always declare the variable as the interface type** (`List`, `Set`, `Map`) and pick the implementation (`ArrayList`, `HashSet`, `HashMap`) separately:

```java
List<String> names = new ArrayList<>();   // "a list of Strings, backed by an array list"
```

Read `List<String>` as **"a list of String"**. The `<String>` part is called **generics**: the compiler stops you adding anything else to the list, so `names.get(0)` is already a `String` — no cast.

| You need | Interface | Implementation | Why |
|---|---|---|---|
| ordered, indexable, duplicates allowed | `List` | `ArrayList` | fast `get(i)`, fast append — the default choice |
| add/remove at the ends a lot | `List`/`Deque` | `LinkedList` | fast ends, slow `get(i)` |
| unique elements | `Set` | `HashSet` | fast lookup, unsorted |
| sorted unique | `Set` | `TreeSet` | needs comparable elements |
| key → value | `Map` | `HashMap` | fast `get(key)`, unsorted |
| sorted keys | `Map` | `TreeMap` | `get` is a bit slower |
| old synchronized list | `List` | `Vector` | legacy; slower — prefer `ArrayList` |

**Sorting** uses a `Comparator` — a rule for the order of two things. You write it inline as a **lambda**:

```java
list.sort((a, b) -> a.weight() - b.weight());
```

Read it as: "given two items `a` and `b`, return a number. **Negative** = `a` comes first, **zero** = same place, **positive** = `b` comes first." So `a.weight() - b.weight()` sorts lightest first. Java also has ready-made builders for common rules (you'll see `Comparator.comparingInt(t -> t.weight())` — same thing, shorter).

**Removing while iterating:** `for (String s : list) if (bad(s)) list.remove(s);` throws `ConcurrentModificationException` — you're changing a list while the loop is walking it. Use **`list.removeIf(s -> bad(s))`** instead.

**The `equals`/`hashCode` rule.** `HashSet` and `HashMap` find things in two steps: `hashCode()` picks a bucket, `equals()` confirms the match inside that bucket. So if two objects are equal, they **must** have the same hash code — override **both** on the same fields (or let Eclipse generate them: Source ▸ Generate hashCode() and equals()). Without them, two equal-looking tags both go into a `Set`, and `map.get(new Tag("sale", 2))` returns `null`.

New syntax here: `w -> w.equals("fig")` is a **lambda**, `Tag::weight` is a **method reference** (`t -> t.weight()` in short). Reading only — [java-primer.md](../java-primer.md) §4 and §6 (2 min). `toString` and `@Override` are in §12.

## Type it — build it up

All six steps are in package **`lesson08`** of your `playground` project. Create a class, paste the code below Eclipse's `package lesson08;` line, save (⌘S) and run it: right-click in the editor ▸ **Run As ▸ Java Application**. Eclipse compiles on save — there is no separate compile step.

**Step 1 — a List you can change.** In class `CollectionsDemo`:

```java
import java.util.ArrayList;
import java.util.List;

public class CollectionsDemo {
    public static void main(String[] args) {
        List<String> words = new ArrayList<>();   // an empty list of Strings
        words.add("pear");
        words.add("fig");
        words.add("apple");
        words.add("fig");

        System.out.println(words);                // [pear, fig, apple, fig]
        System.out.println(words.size());         // 4
        System.out.println(words.get(0));         // pear
    }
}
```

Run it. A `List` keeps order and keeps duplicates.

**Step 2 — a Set drops duplicates.** Add these two lines to `main`:

```java
        Set<String> unique = new HashSet<>(words);  // copy every word into a set
        System.out.println(unique);                 // 3 words (order not guaranteed), duplicates gone
```

Add `import java.util.HashSet;` and `import java.util.Set;` at the top (or replace the two imports with `import java.util.*;` — the `*` means "everything in `java.util`"). Run it: the second `"fig"` disappeared.

**Step 3 — a Map looks things up by key.** Add to `main`:

```java
        Map<String, Integer> weight = new HashMap<>();
        weight.put("pear", 3);
        weight.put("fig", 1);
        System.out.println(weight.get("fig"));              // 1
        System.out.println(weight.getOrDefault("kiwi", 0)); // 0 — no crash for a missing key
```

Add the imports for `Map` and `HashMap`. A `Map` stores **key → value** pairs; `get` returns the value for a key.

**Step 4 — remove by rule.** Add to `main`:

```java
        words.removeIf(w -> w.equals("fig"));       // "remove every w where w equals fig"
        System.out.println(words);                  // [pear, apple]
```

`w -> w.equals("fig")` is a lambda: "given a word `w`, say yes or no". `removeIf` removes every word where it says yes — safe, unlike `words.remove(...)` inside a `for` loop.

**Step 5 — sort your own objects.** Create a second class `Tag` in the same package `lesson08` (right-click `lesson08` ▸ New ▸ Class ▸ `Tag`) — one class, one file:

```java
public class Tag {
    private final String name;
    private final int weight;

    public Tag(String name, int weight) {
        this.name = name;
        this.weight = weight;
    }

    public String name() { return name; }
    public int weight() { return weight; }

    @Override public String toString() { return name + ":" + weight; }
}
```

`toString()` is what `System.out.println` calls on an object — without it you'd see `Tag@1a2b3c` instead of `sale:2` ([java-primer.md](../java-primer.md) §12).

Now add to `CollectionsDemo.main`:

```java
        List<Tag> tags = new ArrayList<>();
        tags.add(new Tag("sale", 2));
        tags.add(new Tag("new", 5));
        tags.add(new Tag("eco", 3));
        System.out.println(tags);                       // [sale:2, new:5, eco:3]

        tags.sort((a, b) -> a.weight() - b.weight());   // lightest first
        System.out.println(tags);                       // [sale:2, eco:3, new:5]
```

Save both files and run `CollectionsDemo` again — Eclipse compiles `Tag` automatically because it is in the same package `lesson08`.

**Step 6 — prove the `equals` rule.** Still in `main`:

```java
        System.out.println(new Tag("sale", 2).equals(new Tag("sale", 2)));  // false — no equals() yet!
        Set<Tag> tagSet = new HashSet<>();
        tagSet.add(new Tag("sale", 2));
        tagSet.add(new Tag("sale", 2));
        System.out.println(tagSet.size());          // 2 — two "equal" tags both kept
```

Now open `Tag.java`, add `import java.util.Objects;` at the top, and add these two methods inside the class:

```java
    @Override public boolean equals(Object o) {
        if (!(o instanceof Tag)) return false;      // not a Tag → not equal
        Tag t = (Tag) o;                            // it is a Tag: look inside
        return weight == t.weight && name.equals(t.name);
    }

    @Override public int hashCode() { return Objects.hash(name, weight); }
```

Read `equals` line by line: `o` arrives as an `Object` (any type), so first check "is it a Tag?" (`instanceof`), then cast it to `Tag` to read its fields. The cast is safe because of the check above. `Objects.hash(name, weight)` turns the same two fields into one number — **the same fields `equals` compares**, that's the contract.

Save and run `CollectionsDemo` again: `true` and `1`.

## Exercise — build it yourself

Create a class `TagBook` in package `lesson08` (right-click `lesson08` ▸ New ▸ Class) — it reuses your `Tag` from Step 5. Do the same ideas yourself, slightly differently.

1. `Tag` already has `name()`, `weight()` and `toString()`. **Remove** `equals`/`hashCode` from `Tag.java` for now (you'll add them in step 3).
2. In `TagBook.main`: make a `Set<Tag>`, add `new Tag("sale", 2)` **twice**. Print the size — expect **2** (that's the bug you are about to fix).
3. Put `equals` and `hashCode` back in `Tag.java`; rerun → size **1**.
4. Make a `Map<String, Tag>` keyed by name, put 3 tags in it, then `get("eco")` and print the result.
5. Make a `List<Tag>` of the 3 tags. Sort it by weight ascending, print. Then sort it by name length, longest first, print.
   (Hint: `(a, b) -> b.name().length() - a.name().length()`.)
6. Remove every tag with weight **2 or less** using `removeIf`; print the list.

**Rules:** variables declared as `Set`/`Map`/`List` (interfaces); no `instanceof`, no casts in `main`; `equals` and `hashCode` must use the same fields.

## Solution — compare after you finish

```java
// TagBook.java
import java.util.*;

public class TagBook {
    public static void main(String[] args) {
        Set<Tag> set = new HashSet<>();
        set.add(new Tag("sale", 2));
        set.add(new Tag("sale", 2));
        System.out.println("set size: " + set.size());         // 1

        Map<String, Tag> byName = new HashMap<>();
        byName.put("sale", new Tag("sale", 2));
        byName.put("new", new Tag("new", 5));
        byName.put("eco", new Tag("eco", 3));
        System.out.println(byName.get("eco"));                 // eco:3

        List<Tag> tags = new ArrayList<>();
        tags.add(new Tag("sale", 2));
        tags.add(new Tag("new", 5));
        tags.add(new Tag("eco", 3));

        List<Tag> byWeight = new ArrayList<>(tags);            // a copy, so tags stays unsorted
        byWeight.sort((a, b) -> a.weight() - b.weight());
        System.out.println(byWeight);                          // [sale:2, eco:3, new:5]

        List<Tag> byNameLen = new ArrayList<>(tags);
        byNameLen.sort((a, b) -> b.name().length() - a.name().length());
        System.out.println(byNameLen);                         // [sale:2, new:5, eco:3] (sale is longest)

        tags.removeIf(t -> t.weight() <= 2);
        System.out.println(tags);                              // [new:5, eco:3]
    }
}
```

(and `Tag.java` as in Step 6, with `equals` + `hashCode` + `toString`).

**Why it works:**

- **`Set<Tag> set = new HashSet<>()`** — declared as the interface, built as an implementation; changing to `TreeSet` would be a one-word edit.
- **`HashSet` calls `hashCode()` then `equals()`**: with both overridden on the same fields (`name`, `weight`), the second `sale:2` is seen as already present → size 1.
- **`byName.get("eco")`** works because the *key* is a `String`, and `String` already implements `equals`/`hashCode`.
- **`new ArrayList<>(tags)`** copies the list so sorting a copy doesn't disturb the original order.
- **`(a, b) -> a.weight() - b.weight()`** is a `Comparator` lambda: negative means `a` before `b`. The rule lives outside `Tag`, so the same list can be sorted differently later without touching the class. `Comparator.comparingInt(t -> t.weight())` is the same thing, shorter.
- **`removeIf`** removes through the list's own iterator — no `ConcurrentModificationException`.

## Check yourself

1. Why must `equals` and `hashCode` use the same fields?
2. `for (Tag t : list) if (t.weight() <= 2) list.remove(t);` — what goes wrong, and what do you use instead?
3. `List<String> names = new ArrayList<>();` — why write `List` on the left instead of `ArrayList`?

**Key:** 1. A `HashMap`/`HashSet` picks the bucket from `hashCode` and only compares `equals` inside that bucket; equal objects with different hash codes land in different buckets and are never found. 2. `ConcurrentModificationException` — the iterator notices the list changed; use `list.removeIf(...)`. 3. `List` is the interface: the rest of the code only needs "a list", so swapping `ArrayList` for `LinkedList` is a one-word change in the constructor line.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Pick the right collection (`List` / `Set` / `Map` + implementation) for a job.
- Declare interface types and use generics without casts.
- Sort with `Comparator`s, filter with `removeIf`, and make `equals`/`hashCode` work in `HashSet`/`HashMap`.

**Next:** `lessons/09-swing-basics.md` — windows, components, layouts and custom painting.
