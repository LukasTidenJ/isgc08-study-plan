# Java you need — a tiny primer

**Who this is for:** you're new to Java. Lesson 02 starts from a 5-line program, so nothing here is required up front — this page explains the pieces that lessons 02–10 point at. Keep it open in a tab while you work through lessons 02–10, and read a section when a lesson links to it or when a code sample uses something you don't recognise.

Each section is a *reading* skill: you don't have to write these from memory, just be able to read them.

---

## 1. Arrays — a fixed row of slots

```java
String[] names = { "Anna", "Bo", "Cissi" };   // an array of 3 Strings
names.length                                   // 3
names[0]                                       // "Anna" — counting starts at 0

for (String n : names) {                       // "for each name n in names"
    System.out.println(n);
}
```

An array's size is fixed when you create it. You can put objects in it too:

```java
Account[] accounts = { savings, new CheckingAccount(5_000) };
for (Account a : accounts) System.out.println(a.kind());
```

## 2. `List` — a row of slots that can grow

```java
import java.util.ArrayList;
import java.util.List;

List<String> names = new ArrayList<>();   // an empty list of Strings
names.add("Anna");                        // add to the end
names.add("Bo");
names.size();                             // 2
names.get(0);                             // "Anna"
names.remove("Anna");                     // remove
```

Read `List<Shape> shapes` as **"a list of Shape"**. The `<Shape>` part (generics) just says what kind of object the list may contain — the compiler stops you adding anything else. You will meet `List`, `Set` and `Map` properly in lesson 08.

`List.of(a, b, c)` makes a list on the spot from the values inside. It is **fixed size** — you can't `add` to it.

```java
List<String> names = List.of("Anna", "Bo");
```

## 3. `record` — a one-line class

```java
record Circle(double r) {}
```

is Java shorthand for a class with a private field `r`, a constructor `new Circle(1.0)`, a getter `r()`, `toString()`, and `equals`/`hashCode`. Handy for tiny data holders. You can always write a normal class instead — the lessons never require it.

## 4. Lambdas — `->`

```java
button.addActionListener(e -> status.setText("clicked"));
```

Read `e -> status.setText("clicked")` as: **"given an event `e`, do this."** It is a tiny function written inline. It only works where Java expects an interface with **one** method (like `ActionListener`, which has exactly one method: `actionPerformed`).

Shapes you'll see:

| Write | Means |
|---|---|
| `() -> { doA(); doB(); }` | takes nothing, runs two lines |
| `e -> println(e)` | takes one thing `e`, one line |
| `(a, b) -> a + b` | takes two things, returns their sum |
| `x -> { ... }` | the braces are needed when it's more than one statement (or it has no body of its own) |

You can always replace a lambda with a little class — the lambda is just shorter.

## 5. Anonymous classes — a class written on the spot

```java
MouseAdapter mouse = new MouseAdapter() {
    @Override public void mousePressed(MouseEvent e) { anchor = e.getPoint(); }
    @Override public void mouseDragged(MouseEvent e) { repaint(); }
};
```

`new MouseAdapter() { … }` means: "make a subclass of `MouseAdapter` right here, without a name, and use it immediately." `MouseAdapter` is an **abstract class with empty methods** for all the mouse events — you override only the ones you care about. That's why the braces hold only the methods you need, and why it's not a lambda (it has several methods). You meet this in lesson 10.

## 6. Method reference — `ClassName::method`

```java
Comparator.comparingInt(Tag::weight)   // short for: (Tag t) -> t.weight()
```

Anything of the form `SomeType::methodName` is shorthand for "call this method on the argument you're given." Read it aloud as `t -> t.weight()`.

## 7. `.stream()` — a different way to loop

```java
long total = children.stream().mapToLong(Node::size).sum();
```

This is a stream pipeline: take the children, turn each into its `size()`, sum them. It's the same as:

```java
long total = 0;
for (Node n : children) total += n.size();
```

When a lesson shows a stream, **write the loop instead if you prefer** — both are correct.

## 8. `switch` — choosing between cases

Classic form (you'll see this in lesson 15):

```java
switch (kind) {
    case "card":    return new CardPayment();
    case "invoice": return new InvoicePayment();
    default:        throw new IllegalArgumentException("unknown kind: " + kind);
}
```

Newer shorthand, same meaning:

```java
switch (kind) {
    case "card" -> { return new CardPayment(); }
    case "invoice" -> new InvoicePayment();
    default -> throw new IllegalArgumentException("unknown kind: " + kind);
}
```

- `return` exits the method; `break` only exits the `switch`.
- `default` is the "everything else" case.
- `throw new IllegalArgumentException("...")` is how Java complains about a bad argument. It stops the program with a message you can read.

## 9. `static` and `final` — two words that appear everywhere

- `static` method = belongs to the **class**, called as `Math.max(1, 2)`, not `someObject.max(1,2)`. `main` is static.
- `static final` field = one value shared by the whole class, e.g. `static final Map<String, TaxRule> RULES = new HashMap<>();`. `final` here means the field always points at the same map.
- `final` field = set **once** (in the constructor) and never changed afterwards. `private final String name;`.

## 10. `try` / `catch` — not used much in this course

When something can fail (like reading a missing file) Java may `throw` an `Exception`. A `try { … } catch (Exception e) { … }` block catches it and lets you show a message instead of crashing:

```java
try {
    String text = Files.readString(path);
} catch (Exception e) {
    System.out.println("Could not read: " + e.getMessage());
}
```

## 11. Reading a compiler error (in Eclipse)

Eclipse compiles on every save. When something is wrong:

1. A **red squiggle** appears under the offending word or line — hover it to read the message.
2. The **Problems** tab at the bottom lists every message with its file and line; double-click a row to jump there.
3. The **red X** on a file/project in Package Explorer means "this file won't compile" — start with the *first* error in Problems; later ones are often noise caused by it.

Typical messages and fixes:

| Message (hover text or Problems tab) | Fix |
|---|---|
| `Syntax error, insert ";" to complete Statement` | a missing semicolon at the end of the line |
| `… cannot be resolved to a type` (class) | a typo in the class name, or a missing `import` — hover it and use the quick fix *Import '…'* |
| `… cannot be resolved to a variable` / `The method … is undefined` | a typo in a name, or the variable/method is in another class/package |
| `The declared package "lesson06" does not match the expected package "…"` | the `package` line and the folder disagree — create classes with right-click ▸ New ▸ Class so Eclipse keeps them in sync |
| `The public type Foo must be defined in its own file` | rename the file to exactly the public class name (capitalisation counts) — or rename the class |
| `Cannot instantiate the type Employee` | `Employee` is `abstract` — create a concrete subclass instead |
| `Editor does not contain a main type` (when you press Run) | you ran a class with no `main` — right-click the class that *has* `main` ▸ Run As ▸ Java Application |

A useful habit: fix the **first** red error, press ⌘S, look again — half the rest usually disappear.

---

*You can also find "where am I stuck?" answers in [troubleshooting.md](troubleshooting.md) and Eclipse step-by-step in [eclipse-basics.md](eclipse-basics.md).*

## 12. Object methods: `toString`, `equals`, `@Override`

Every class you write silently **extends `Object`**, which already has a few methods: `toString()` (what `System.out.println(obj)` prints), `equals(Object)` (are these the same?) and `hashCode()`. You *override* them to give your class its own version.

```java
class Tag {
    private final String name;
    private final int weight;
    Tag(String name, int weight) { this.name = name; this.weight = weight; }

    @Override public String toString() { return name + ":" + weight; }
}

System.out.println(new Tag("sale", 2));      // sale:2
```

Without `toString()` you'd see `Tag@1a2b3c` (the class name and a hash) — that's `Object`'s default, and the reason you write your own.

`@Override` is a note to the compiler: "this replaces an inherited method". If you typo the name or the parameters, the compiler tells you (`@Override` is underlined red) instead of silently creating a new unrelated method. It's optional to type, but always write it.

`equals` and `hashCode` are taught in lesson 08 (they must be overridden together).
