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

- Classes share a real **family with shared data** ("a SavingsAccount *is an* Account") → **abstract class** (like `Account` in lesson 02).
- You want to add a **capability** to classes that already have a parent ("can be paid", "can be saved", "can be drawn") → **interface**.

**Polymorphism replaces the `if` chain.** Without an interface, code that handles many shapes looks like this:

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

Every new shape means editing that `if`. With an interface, each shape knows its own `area()`, and the loop just calls it:

```java
double sum = 0;
for (Shape s : shapes) sum += s.area();
```

No `instanceof`, no cast, and adding a `Triangle` touches only the new class. This is the idea behind **every** design pattern later in the course.

**Two bonus words:**
- a **functional interface** has exactly one method, so a lambda (`x -> ...`) can be used where it's expected (you'll see this in Swing, lesson 09);
- a **default method** is a method in an interface that already has a body: `default boolean largerThan(Shape o) { return area() > o.area(); }`. Implementors get it for free.

> New syntax in this lesson: none beyond `interface`/`implements`. If arrays feel shaky, [java-primer.md](../java-primer.md) §1 is two minutes.

## Type it

`playground/ShapesDemo.java` — two classes, one interface, one array:

```java
interface Shape {
    double area();                               // every Shape must have an area()
}

class Circle implements Shape {                  // Circle IS a Shape
    private final double r;
    Circle(double r) { this.r = r; }
    public double area() { return Math.PI * r * r; }
}

class Rect implements Shape {
    private final double w, h;
    Rect(double w, double h) { this.w = w; this.h = h; }
    public double area() { return w * h; }
}

public class ShapesDemo {
    static double total(Shape[] shapes) {        // takes anything Shape-shaped
        double sum = 0;
        for (Shape s : shapes) sum += s.area();  // the object's own area() runs
        return sum;
    }

    public static void main(String[] args) {
        Shape[] shapes = { new Circle(1), new Rect(2, 3) };
        System.out.println(total(shapes));       // 9.14159...
    }
}
```

Compile and run:

```bash
D="$HOME/Documents/Skola/ISGC08 java och UML"
cd "$D"
javac -d out playground/ShapesDemo.java
java -cp out ShapesDemo
```

*You should see:* `9.141592653589793` (π·1² + 2·3).

**Now change one thing:** add a third class `Triangle implements Shape` with a `base` and a `height` that returns `base * height / 2`, and put `new Triangle(4, 2)` in the array. You changed **only the new class and the array** — `total()` did not change at all. That's polymorphism.

Then try the `default` method: add this line inside `interface Shape` (after `double area();`):

```java
default boolean largerThan(Shape other) { return area() > other.area(); }
```

and in `main` print `new Circle(2).largerThan(new Rect(3, 3))` — it compiles without touching `Circle` or `Rect`.

## Exercise — build it yourself

`InvoicesDemo` — one interface, two classes that have nothing else in common.

1. Create `playground/InvoicesDemo.java`.
2. Write `interface Payable { double amountDue(); }`.
3. Write `class Invoice implements Payable` with fields `private final String number;` and `private final double net;`, a constructor `Invoice(String number, double net)`, and `public double amountDue()` returning `net * 1.25`.
4. Write `class Subscription implements Payable` with fields `plan`, `months`, `monthly`, a constructor, and `public double amountDue()` returning `monthly * months`.
5. Write `static double totalDue(Payable[] items)` — loop over the array and sum `p.amountDue()`. No `instanceof`, no casts.
6. In `main`, build `Payable[] items = { new Invoice("INV-1", 100), new Subscription("Pro", 3, 49) };`, print each amount and the total.
7. Compile and run (same two commands as in Type it, with `InvoicesDemo`).
8. Draw the design class diagram in `diagrams/invoices-class.puml` from this skeleton (fill in the rest):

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

9. Render it and embed it in your README with the caption `*Design · class diagram · invoices*`.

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

In the diagram, also add constructors if you want them written out — in PlantUML a constructor is a method line with the class name and no return type:

```
+ Invoice(number : String, net : double)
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
