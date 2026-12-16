# Chapter 8 — Collections, generics & the standard library

**Part:** Foundations · **Est. time:** 3 h · **Course link:** Modul 0 Steg 1 tutorial 8 (Collections — grund: use & understand Vector and LinkedList; fördjupning: all)

## Goals

- Use `List`, `Set`, `Map`, `Deque` and their implementations with generics; know when `ArrayList`/`LinkedList`/`HashMap`/`TreeMap`/`HashSet` actually differ in behaviour *and* complexity.
- Know `Vector` vs `ArrayList` and `LinkedList` vs `ArrayList` (the course's grund is Vector & LinkedList; treat `Vector` as a legacy-but-you-must-recognise-it class).
- Iterate, remove while iterating, sort with `Comparator`, and store custom objects correctly (`equals`/`hashCode`, `Comparable`).
- These collections are the backbone of Composite ("children"), MVC view lists, and `Map`-based handlers/lookup — the labs will use them everywhere.

## Reading

- Oracle Collections tutorial: <https://docs.oracle.com/javase/tutorial/collections/index.html> — *Introduction*, *Interfaces* (Collection, List, Set, Map), *Implementations* (Set/List/Map/Deque), *Algorithms*. 60 min.
- Oracle Generics: *Introduction* + *Wildcard Basics* skim: <https://docs.oracle.com/javase/tutorial/extra/generics/index.html>. 25 min.
- Class notes for `Vector`, `LinkedList`, `ArrayList`, `HashMap` in the JDK javadoc — focus on "synchronized?" and "which operations are O(1) vs O(n)". 20 min.
- Course tutorial 8. 25 min.

## Cheat sheet

| Type | Choose when | Gotchas |
|---|---|---|
| `ArrayList` | random access, append, iteration — **default choice** | middle insert/remove is O(n) |
| `LinkedList` | you *really* add/remove at the ends/middle, or need `Deque` ops | `get(i)` is O(n) — don't index it in a loop |
| `Vector` | legacy; **synchronized**, so slower | must recognise it in old code/examples; prefer `ArrayList` for new code |
| `HashMap` | key → value, fast lookup, unordered | needs consistent `equals`/`hashCode`; iteration order unspecified |
| `TreeMap` | keys sorted, or `subMap`/range queries | O(log n); keys need `Comparable`/`Comparator` |
| `HashSet` | uniqueness of equal objects | same `equals`/`hashCode` contract |
| `LinkedList` as `Deque`/`ArrayDeque` | stack/queue: `push/pop`, `offer/poll` | prefer `ArrayDeque` for queues in new code |

**Rules**

- Always declare the **interface** type: `List<String> names = new ArrayList<>();` — not `ArrayList<String> names = ...`. (Program to an interface — Ch. 6.)
- Removing while iterating must use `Iterator.remove()` / `removeIf(...)`, not `list.remove(x)` inside the for-each (throws `ConcurrentModificationException`).
- `equals` and `hashCode` must be **consistent**: `a.equals(b)` ⇒ `a.hashCode() == b.hashCode()`. `Map`/`Set` silently break otherwise.
- Generics: `List<Shape>` — no raw types, no casting in loops. `? extends T` = producer (read), `? super T` = consumer (write): "PECS".
- `Collections.unmodifiableList(...)` / `List.copyOf(...)` for returning internal lists; `List.of(...)` for immutable literals.
- Sorting: `list.sort(Comparator.comparing(Shape::area).reversed())`; `Comparable` = natural order on the class, `Comparator` = an external, swappable rule (note: that's a Strategy pattern in the JDK — spot it!).

## Exercises

**8.1 — Interface vs implementation recall.** For each, name the *best interface* and a concrete class: (a) an ordered list of figures in draw order; (b) unique tags on a document; (c) filename → document contents; (d) an undo history you push to and pop from; (e) a command queue. Then answer: why declare the variable as `List<...>` instead of `ArrayList<...>`?

**8.2 — Vector vs ArrayList vs LinkedList measurements.** Create each of the three, insert 100k `String`s at `index 0` and 100k at the end, time both. Record results in a small markdown table (`System.nanoTime`). Write three sentences: which lost where and why (complexity). Also check whether `Vector` accepts a generic type parameter (`Vector<String>`) and state one reason `Vector` is considered legacy (hint: synchronization).

**8.3 — Custom object in a Set & Map.** Write class `Tag { String name; int weight; }`. First *without* `equals`/`hashCode`, prove that adding two equal tags to a `HashSet` gives 2 elements and `map.get(new Tag("x",1))` fails. Then add both and show 1 element and a successful lookup. Note in one line which method the collection uses for the lookup.

**8.4 — Remove-while-iterating.** Write a `List<Integer>` with duplicates. Attempt to filter with a for-each remove; capture the `ConcurrentModificationException` trace line in your notes. Fix it both ways: with `Iterator.remove()` and with `removeIf`. Record both working loops.

**8.5 — Comparator practice.** Take a `List<Tag>` (8.3): sort by weight ascending; then by name length desc then weight asc (two-key comparator); then use `Collections.reverseOrder()`; print each. Write one sentence: which of these could not have been a `Comparable` natural order and why.

**8.6 — Map-based "handler table".** Build `Map<String, Runnable>` mapping three command names ("open", "save", "exit") to lambdas printing text. Write `void dispatch(Map<String, Runnable> m, String cmd)`. Extend to one unknown command and notice the `null`/`containsKey` issue. Keep this exercise: this mapping from name → behaviour (without `if`/`switch`) is a lighter cousin of the Factory and Chain of Responsibility patterns you'll see later — note how you'd add a new command.

**8.7 — Generics: fix the raw types.** (a) Declare a raw `List raw` and add both a `String` and an `Integer` — compile it and note the compiler warning rather than error. (b) Now declare `List<String> typed` and add an `Integer` — capture the compile error, note where it points, and write 2 lines explaining why it catches the bug at compile time instead of at runtime (`ClassCastException`). Then use a bounded type parameter `static <T extends Comparable<T>> T max(List<T> xs)` and call it with `List<Integer>` and `List<String>`. (No wildcard cast, no `@SuppressWarnings`.)

**8.8 (fördjupning) — Complexity intuition.** Using the table above, state the asymptotic cost of: `ArrayList.get(i)`, `ArrayList.add(idx)`, LinkedList head insert, `HashMap.get`, `TreeMap.get`, `HashSet.contains`. One line each with a one-word reason (contiguous/pointer/hash/tree).

## Done when

- [ ] My variables are declared with interface types, and I can say why.
- [ ] I broke and then fixed the `equals`/`hashCode` contract on a real class.
- [ ] I know how to remove during iteration and why it throws otherwise.
- [ ] I can sort with both `Comparable` and lambda-composed `Comparator`.
- [ ] I built a `LinkedHashMap`/`HashMap` name→behaviour dispatch and can explain how adding a new command changes the code.
