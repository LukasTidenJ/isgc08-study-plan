# 06 — Interfaces, abstract classes & polymorphism

**Goal:** Replace an `if`/`instanceof` chain with a Java **interface**, and know when to use an interface vs an abstract class.

**Before this:** `lessons/05-sequence-diagrams.md` — and you finished lesson 02's `AccountDemo`.

**Time:** 45–60 min.

---

> **Start in 2 minutes:** In Eclipse, right-click your `playground` project's `src` ▸ **New ▸ Package** ▸ `lesson06` ▸ Finish. Then right-click `lesson06` ▸ **New ▸ Class** ▸ `ShapesDemo` ▸ Finish. That's your first interface's home before you read a word.

## The idea

You already know `class`, `extends`, and that the object's real class picks the method (lesson 02). Two more tools.

**An interface is a list of methods with no bodies — a contract.**

```java
interface Payable {
    double amountDue();          // no body: "anything Payable must be able to tell its amount due"
}
```

A class **`implements`** the interface and then **must** write that method:

```java
class Invoice implements Payable {
    @Override public double amountDue() { return 100 * 1.25; }   // the body the interface asked for
}
```

Two small rules about the code above:

- The method in the class must be **`public`** — an interface method is public, and the class may not make it more private. That's why `public` appears here but not on ordinary methods in lesson 02.
- **`@Override`** is a note to the compiler: "I'm replacing an inherited method" — if you typo the name, Eclipse underlines it red. Write it every time you override ([java-primer.md](../java-primer.md) §12).

Why is this useful? A variable can be declared as the **interface type**, so your code only knows "this is something Payable" — not whether it's an `Invoice`, a `Subscription`, or whatever you add tomorrow:

```java
Payable p = new Invoice();
p.amountDue();                  // runs Invoice's amountDue()
```

A class can implement **many** interfaces. An **abstract class** is the other option: a half-built class with fields and constructors, where some methods are left as `abstract` for subclasses to write. You can `extends` only **one** class.

- Classes share a real **family with shared data** ("a `Teacher` *is an* `Employee`") → **abstract class** (a normal base class like `Account` in lesson 02, plus `abstract` on the methods subclasses must fill in).
- You want to add a **capability** to classes that already have a parent ("can be paid", "can be saved", "can be drawn") → **interface**.

**Polymorphism replaces the `if` chain.** Without an interface:

```java
double sum = 0;
for (Object o : things) {
    if (o instanceof Circle) {            // check...
        Circle c = (Circle) o;            // ...then cast
        sum += Math.PI * c.r * c.r;
    } else if (o instanceof Rect) {
        Rect r = (Rect) o;
        sum += r.w * r.h;
    }
}
```

With an interface, each shape knows its own `area()` and the loop just calls it:

```java
double sum = 0;
for (Shape s : shapes) sum += s.area();
```

No `instanceof`, no cast — and adding a `Triangle` touches only the new class. This is the idea behind **every** design pattern later in the course.

**Two bonus words:** a **functional interface** has exactly one method, so a lambda (`x -> ...`) can be used where it's expected; a **default method** is a method in an interface that already has a body:

```java
default boolean largerThan(Shape other) { return area() > other.area(); }
```

> `private final double r;` — `final` means "set once in the constructor, never reassigned" ([java-primer.md](../java-primer.md) §9). Arrays shaky? §1 (2 min).

## Type it — build it up

Everything in this lesson lives in the package **`lesson06`** of your Eclipse project `playground`. In Package Explorer you'll see `src/lesson06/…`, and each new file starts with `package lesson06;` — keep that line and paste the code below it. To run a class: right-click inside its editor ▸ **Run As ▸ Java Application**. (First time? [eclipse-basics.md](../eclipse-basics.md) §0–4.)

**Step 1 — the interface and one class.** Open your `ShapesDemo` class (package `lesson06`) and replace its contents below the `package lesson06;` line with:

```java
interface Shape {
    double area();                               // every Shape must have an area()
}

class Circle implements Shape {
    private final double r;                      // final: set once, never changed
    Circle(double r) { this.r = r; }

    @Override public double area() { return Math.PI * r * r; }
}

public class ShapesDemo {
    // main comes in Step 2
}
```

Save (⌘S): no red errors (a file with no `main` compiles fine; you just can't run it yet).

**Step 2 — a `main` that uses it through the interface.** Replace the `public class ShapesDemo { … }` part with:

```java
public class ShapesDemo {
    public static void main(String[] args) {
        Shape s = new Circle(1);                 // declare as Shape, create a Circle
        System.out.println(s.area());            // 3.141592653589793
    }
}
```

Run `ShapesDemo` → `3.141592653589793` in the Console.

**Notice:** `s` is a `Shape`, yet it runs `Circle.area()`. Same rule as lesson 02: the object's real class decides.

**Step 3 — a second class and a loop that doesn't care.** Add this class to the same file (above `public class ShapesDemo`):

```java
class Rect implements Shape {
    private final double w, h;
    Rect(double w, double h) { this.w = w; this.h = h; }

    @Override public double area() { return w * h; }
}
```

and change `main` to:

```java
    public static void main(String[] args) {
        Shape[] shapes = { new Circle(1), new Rect(2, 3) };
        double sum = 0;
        for (Shape sh : shapes) sum += sh.area();
        System.out.println(sum);                 // 9.141592653589793
    }
```

Run `ShapesDemo`. The loop only knows `Shape` — it never mentions `Circle` or `Rect`.

**Step 4 — add a shape without touching the loop.** Add a `Triangle` class to the same file (`base`, `height`, `area()` returns `base * height / 2`) and put `new Triangle(4, 2)` in the array. The loop stays exactly as it was — that's the whole point.

**Step 5 — a default method.** Add this line inside `interface Shape` (after `double area();`):

```java
    default boolean largerThan(Shape other) { return area() > other.area(); }
```

In `main`, print `new Circle(2).largerThan(new Rect(3, 3))` (`true` — 12.57 > 9). It works without touching `Circle`, `Rect` or `Triangle`: they inherit the method for free.

**Step 6 — the abstract-class version.** Create a new class `AbstractDemo` in package `lesson06` (right-click `lesson06` ▸ New ▸ Class ▸ `AbstractDemo` ▸ Finish) and paste all of this below the `package lesson06;` line:

```java
abstract class Employee {                         // "abstract": cannot be created with new
    private final String name;
    Employee(String name) { this.name = name; }
    String name() { return name; }

    abstract double salary();                    // no body — every subclass MUST write it
}

class Teacher extends Employee {
    private final int hours;
    Teacher(String name, int hours) { super(name); this.hours = hours; }
    @Override double salary() { return hours * 250; }
}

class Cleaner extends Employee {
    Cleaner(String name) { super(name); }
    @Override double salary() { return 20000; }
}

public class AbstractDemo {
    public static void main(String[] args) {
        Employee[] staff = { new Teacher("Anna", 40), new Cleaner("Bo") };
        for (Employee e : staff) System.out.println(e.name() + ": " + e.salary());
    }
}
```

Run `AbstractDemo`.

*You should see:*

```
Anna: 10000.0
Bo: 20000.0
```

**Now try to break it:** add the line `Employee x = new Employee("Blob");` to `main`. Eclipse underlines it red: `Cannot instantiate the type Employee` — an abstract class is only half a class. Delete the line again.

**Interface or abstract class?** Read the two examples side by side:

| | `interface Shape` | `abstract class Employee` |
|---|---|---|
| fields | none | yes (`name`) |
| constructor | no | yes |
| how a class uses it | `implements` — can implement many | `extends` — only one |
| pick it when | a **capability** ("can compute area") | a **family** with shared data ("is an employee") |

## Exercise — build it yourself

`InvoicesDemo` — one interface, two classes that have nothing else in common. Create a class `InvoicesDemo` in package `lesson06` with this starter (fill in the TODOs):

```java
// 1. TODO: interface Payable { double amountDue(); }

// 2. TODO: class Invoice implements Payable
//      fields: private final String number; private final double net;
//      constructor Invoice(String number, double net)
//      amountDue() returns net * 1.25

// 3. TODO: class Subscription implements Payable
//      fields: plan (String), months (int), monthly (double)
//      constructor Subscription(String plan, int months, double monthly)
//      amountDue() returns monthly * months

public class InvoicesDemo {
    // 4. TODO: static double totalDue(Payable[] items) — sum p.amountDue() in a loop

    public static void main(String[] args) {
        // 5. TODO: Payable[] items = { new Invoice("INV-1", 100), new Subscription("Pro", 3, 49) };
        //    print each p.amountDue(), then "total: " + totalDue(items)
    }
}
```

6. Run `InvoicesDemo`. *You should see* `125.0`, `147.0`, `total: 272.0`.
   (`static double totalDue(...)` means the method belongs to the class, so `main` can call it without an object — same reason `main` itself is static. [java-primer.md](../java-primer.md) §9.)
7. Draw the design class diagram in `diagrams/invoices-class.puml` (skeleton below — fill in the rest):

![Class diagram — Interfaces, abstract classes & polymorphism (1)](../diagrams/lesson-06-interfaces-abstract-polymorphism-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
interface Payable {
  + amountDue() : double
}
class Invoice {
  - number : String
  - net : double
  + amountDue() : double
}
class Subscription {
  - plan : String
  - months : int
  - monthly : double
}
Payable <|.. Invoice
Payable <|.. Subscription
@enduml
```

</details>

8. Render it (open the `.puml` in SproutStudio ▸ menu ▸ **Export ▸ SVG** — the `.svg` lands next to it) and embed it in your README with caption `*Design · class diagram · invoices*`.

**Rules:** the interface has no fields. `totalDue` contains no `instanceof` and no casts. Both classes implement the same interface.

## Solution — compare after you finish

```java
interface Payable {
    double amountDue();
}

class Invoice implements Payable {
    private final String number;
    private final double net;
    Invoice(String number, double net) { this.number = number; this.net = net; }
    @Override public double amountDue() { return net * 1.25; }
}

class Subscription implements Payable {
    private final String plan;
    private final int months;
    private final double monthly;
    Subscription(String plan, int months, double monthly) {
        this.plan = plan; this.months = months; this.monthly = monthly;
    }
    @Override public double amountDue() { return monthly * months; }
}

public class InvoicesDemo {
    static double totalDue(Payable[] items) {
        double total = 0;
        for (Payable p : items) total += p.amountDue();
        return total;
    }

    public static void main(String[] args) {
        Payable[] items = { new Invoice("INV-1", 100), new Subscription("Pro", 3, 49) };
        for (Payable p : items) System.out.println(p.amountDue());
        System.out.println("total: " + totalDue(items));
    }
}
```

**Why it works:**

- **`Payable[] items` + `p.amountDue()`** is polymorphism through an interface: `totalDue` never mentions `Invoice` or `Subscription`, so a third class (`Rent`) changes nothing there.
- **`<|..` (dashed line, hollow triangle)** = *implements*; `<|--` (solid) = *extends*. The diagram arrow names your Java keyword.
- **The interface has no fields**, because interfaces cannot hold state — anything shared would go in an abstract class.
- **`+ amountDue() : double`** has a sign, parentheses and a return type — that is what a *full signature* looks like in a design class diagram.

## Check yourself

1. Every `Payable` must also print a receipt, and the classes already `extend` something else. Interface or abstract class for the new method?
2. You have `if (s instanceof Circle) … else if (s instanceof Rect) …`. What do you add so the `if` can go away — and where does that change go?
3. Why must `area()` be written `public double area()` in `Circle` but `double salary()` in the abstract class `Employee`?

**Key:** 1. An interface — a second `extends` is impossible. 2. A common interface with the operation (`area()`), implemented in each class; the calling loop just calls `s.area()`, and new shapes only add a new class. 3. In an interface the method is public by definition, so the implementing class must say `public`; an abstract method in a class is package-private unless you write `public` — same visibility as any other method.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Write an interface and two classes that implement it.
- Program against the interface type and remove an `instanceof` chain from a loop.
- Choose interface vs abstract class and give a reason.
- Use and read `default` methods, and recognise a functional interface.

**Next:** `lessons/07-packages-jars-javadoc.md` — packages, JARs and javadoc.
