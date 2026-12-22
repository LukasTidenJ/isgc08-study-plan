# 06 — Interfaces, abstract classes & polymorphism

**Goal:** Replace an `if`/`instanceof` chain with a Java **interface**, and know when to use an interface vs an abstract class.

**Before this:** `lessons/05-sequence-diagrams.md` — and you finished lesson 02's `AccountDemo`.

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Create `playground/ShapesDemo.java` and type only the `interface Shape { double area(); }` part. You've written your first interface before reading further.

## The idea

You already know `class`, `extends`, and that the object's real class picks the method. Two more tools.

**An interface is a list of methods with no bodies — a contract.**

```java
interface Payable {
    double amountDue();          // no body: "anything Payable must be able to tell its amount due"
}
```

A class **`implements`** the interface and then **must** write that method:

```java
class Invoice implements Payable {
    public double amountDue() { return 100 * 1.25; }   // the body the interface asked for
}
```

Why is this useful? A variable can be declared as the **interface type**, so your code only knows "this is something Payable" — not whether it's an `Invoice`, a `Subscription`, or whatever you add tomorrow:

```java
Payable p = new Invoice();
p.amountDue();                  // runs Invoice's amountDue()
```

A class can implement **many** interfaces. An **abstract class** is the other option: a half-built class with fields and constructors, where some methods are left as `abstract` for subclasses to write. You can `extends` only **one** class.

- Classes share a real **family with shared data** ("a SavingsAccount *is an* Account") → **abstract class** (a normal base class like `Account` in lesson 02, plus `abstract` on the methods subclasses must fill in).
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

> New syntax: none beyond `interface`/`implements`. Arrays shaky? [java-primer.md](../java-primer.md) §1 (2 min).

## Type it — build it up

Do the steps in order. Compile and run after each one.

**Step 1 — the interface and one class.** Create `playground/ShapesDemo.java`:

```java
interface Shape {
    double area();                               // every Shape must have an area()
}

class Circle implements Shape {
    private final double r;
    Circle(double r) { this.r = r; }
    public double area() { return Math.PI * r * r; }
}
```

*Compile it:* `javac -d out playground/ShapesDemo.java` → no errors (a file can have no `main`).

**Step 2 — a `main` that uses it through the interface.**

```java
public class ShapesDemo {
    public static void main(String[] args) {
        Shape s = new Circle(1);                 // declare as Shape, create a Circle
        System.out.println(s.area());            // 3.141592653589793
    }
}
```

Run: `java -cp out ShapesDemo`. **Notice:** `s` is a `Shape`, yet it runs `Circle.area()`.

**Step 3 — a second class and a loop that doesn't care.**

```java
class Rect implements Shape {
    private final double w, h;
    Rect(double w, double h) { this.w = w; this.h = h; }
    public double area() { return w * h; }
}
```

and in `main`:

```java
Shape[] shapes = { new Circle(1), new Rect(2, 3) };
double sum = 0;
for (Shape sh : shapes) sum += sh.area();
System.out.println(sum);                          // 9.141592653589793
```

**Step 4 — add a shape without touching the loop.** Add `Triangle` (`base`, `height`, returns `base * height / 2`), put `new Triangle(4, 2)` in the array. The loop stays exactly the same — that's the whole point.

**Step 5 — a default method.** Add this line inside `interface Shape` (after `double area();`):

```java
default boolean largerThan(Shape other) { return area() > other.area(); }
```

Print `new Circle(2).largerThan(new Rect(3, 3))` from `main`. It compiles without touching `Circle` or `Rect`.

## Exercise — build it yourself

`InvoicesDemo` — one interface, two classes that have nothing else in common. (Starter code + TODOs below.)

```java
public class InvoicesDemo {

    // 1. TODO: interface Payable { double amountDue(); }

    // 2. TODO: class Invoice implements Payable
    //      fields: private final String number; private final double net;
    //      constructor Invoice(String number, double net)
    //      amountDue() returns net * 1.25

    // 3. TODO: class Subscription implements Payable
    //      fields: plan (String), months (int), monthly (double)
    //      constructor Subscription(String plan, int months, double monthly)
    //      amountDue() returns monthly * months

    // 4. TODO: static double totalDue(Payable[] items) — sum p.amountDue() in a loop

    public static void main(String[] args) {
        // 5. TODO: Payable[] items = { new Invoice("INV-1", 100), new Subscription("Pro", 3, 49) };
        //    print each p.amountDue(), then "total: " + totalDue(items)
    }
}
```

6. Compile and run: `javac -d out playground/InvoicesDemo.java` then `java -cp out InvoicesDemo`. *You should see* `125.0`, `147.0`, `total: 272.0`.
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

8. Render (`java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/invoices-class.puml"`) and embed in your README with caption `*Design · class diagram · invoices*`.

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
    public double amountDue() { return net * 1.25; }
}

class Subscription implements Payable {
    private final String plan;
    private final int months;
    private final double monthly;
    Subscription(String plan, int months, double monthly) {
        this.plan = plan; this.months = months; this.monthly = monthly;
    }
    public double amountDue() { return monthly * months; }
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

**Key:** 1. An interface — a second `extends` is impossible. 2. A common interface with the operation (`area()`), implemented in each class; the calling loop just calls `s.area()`, and new shapes only add a new class.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Write an interface and two classes that implement it.
- Program against the interface type and remove an `instanceof` chain from a loop.
- Choose interface vs abstract class and give a reason.
- Use and read `default` methods, and recognise a functional interface.

**Next:** `lessons/07-packages-jars-javadoc.md` — packages, JARs and javadoc.
