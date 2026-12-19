# 06 — Interfaces, abstract classes & polymorphism

**Goal:** Replace `instanceof` chains with a Java interface, and choose correctly between `interface` and `abstract class`.

**Before this:** `lessons/05-sequence-diagrams.md` — you completed lesson 02's hierarchy exercise.

**Time:** 45–60 min.

---

## The idea

An **interface** is a contract: method signatures with no state. A class `implements` it and must provide the methods. A class can implement **many** interfaces. The interface is what the client depends on; the concrete class is chosen somewhere else (in `main`, a factory, a configuration).

```java
interface Payable {
    double amountDue();
}
```

An **abstract class** is a partly-built class: it can have fields, constructors and shared methods, plus `abstract` methods that subclasses must fill in. A class can `extends` **one** parent only. When the subclasses share **state or implementation** and form an "is-a" family, an abstract class is right. When the capability is orthogonal — "can be saved", "can be compared", "can be drawn" — and must be added to classes that already have a superclass, an **interface** is right.

**Why you need interfaces for this course:** every GoF pattern (Adapter, Composite, Facade, Chain of Responsibility, Factory) depends on **programming to an interface** — the client holds a variable of the interface type and never mentions a concrete class. That is what lets you swap one implementation for another without editing the client.

You saw `instanceof` code like:

```java
double sum = 0;
for (Object o : shapes) {
    if (o instanceof Circle c) sum += Math.PI * c.r * c.r;
    else if (o instanceof Rect r) sum += r.w * r.h;
}
```

Polymorphism replaces that: give every shape the same interface and call `area()` on the interface. Adding a `Triangle` then touches one file (the new class) instead of the summing loop.

**Also useful:** a **functional interface** has exactly one abstract method (`Runnable`, `Comparator`, `Predicate`), so a lambda can implement it. A **default method** gives an interface a method body so existing implementors keep compiling.

## Type it

`playground/ShapesDemo.java`:

```java
import java.util.List;

interface Shape {
    double area();
}

record Circle(double r) implements Shape {
    public double area() { return Math.PI * r * r; }
}

record Rect(double w, double h) implements Shape {
    public double area() { return w * h; }
}

public class ShapesDemo {
    static double total(List<Shape> shapes) {
        double sum = 0;
        for (Shape s : shapes) sum += s.area();
        return sum;
    }
    public static void main(String[] args) {
        System.out.println(total(List.of(new Circle(1), new Rect(2, 3))));
    }
}
```

```bash
javac -d out playground/ShapesDemo.java
java -cp out ShapesDemo
```

Now **change one thing**: add `record Triangle(double base, double height) implements Shape` and add one to the list. Notice the loop did not change — that's polymorphism. Then add a `default` method to the interface (e.g. `default boolean largerThan(Shape other) { return area() > other.area(); }`) and call it in the loop without touching `Circle` or `Rect`. That's a default method.

## Exercise — build it yourself

`InvoicesDemo` — an interface and two unrelated implementors.

1. Create `playground/InvoicesDemo.java`.
2. `interface Payable { double amountDue(); }`.
3. `class Invoice implements Payable` with a `-` style field idea: fields `String number`, `double net`; `amountDue()` returns `net * 1.25`.
4. `class Subscription implements Payable` with `String plan`, `int months`, `double monthly`; `amountDue()` returns `monthly * months`.
5. `static double totalDue(List<Payable> items)` — sum without `instanceof`.
6. In `main`, build a list of one `Invoice` and one `Subscription`, print each line and the total.
7. Draw the design class diagram in PlantUML: the interface, the two classes with `+`/`-` visibility and full signatures, and `Payable <|.. Invoice` + `Payable <|.. Subscription`. Render and embed with a caption.

**Rules:** the interface has no fields. `totalDue` must not contain `instanceof`, `getClass`, or casts. Both classes implement the same interface.

## Solution — compare after you finish

```java
import java.util.List;

interface Payable {
    double amountDue();
}

class Invoice implements Payable {
    private final String number;
    private final double net;
    Invoice(String number, double net) { this.number = number; this.net = net; }
    public double amountDue() { return net * 1.25; }
    public String number() { return number; }
}

class Subscription implements Payable {
    private final String plan;
    private final int months;
    private final double monthly;
    Subscription(String plan, int months, double monthly) {
        this.plan = plan; this.months = months; this.monthly = monthly;
    }
    public double amountDue() { return monthly * months; }
    public String plan() { return plan; }
}

public class InvoicesDemo {
    static double totalDue(List<Payable> items) {
        double total = 0;
        for (Payable p : items) total += p.amountDue();
        return total;
    }
    public static void main(String[] args) {
        List<Payable> items = List.of(
            new Invoice("INV-1", 100), new Subscription("Pro", 3, 49));
        for (Payable p : items) System.out.println(p.amountDue());
        System.out.println("total: " + totalDue(items));
    }
}
```

Diagram:

```plantuml
@startuml
interface Payable {
  + amountDue() : double
}
class Invoice {
  - number : String
  - net : double
  + Invoice(number : String, net : double)
  + amountDue() : double
  + number() : String
}
class Subscription {
  - plan : String
  - months : int
  - monthly : double
  + Subscription(plan : String, months : int, monthly : double)
  + amountDue() : double
  + plan() : String
}
Payable <|.. Invoice
Payable <|.. Subscription
@enduml
```

**Why it works:**

- **`List<Payable>` + `p.amountDue()`** is polymorphism through an interface: `totalDue` never mentions `Invoice` or `Subscription`, so a third class (`Rent`) needs zero changes there.
- **`<|..` (dashed, hollow triangle)** means *implements*; `<|--` is *extends*. The diagram is a claim about your code — keep them in step.
- **No fields in `Payable`** tells you why interfaces can't share state: anything shared (a `number`, a `net` calculation) belongs on an abstract class or in each class.
- **The full signatures** (`+ Subscription(plan : String, months : int, monthly : double)`) are how a design diagram gets read into Java.

## Check yourself

1. You need every `Payable` to also print a formatted receipt, and all classes already extend `JFrame`. Interface or abstract class for that method?
2. `if (s instanceof Circle c) … else if (s instanceof Rect r) …` — what do you add to the code to remove it, and where does the change go?

**Key:** 1. Interface — `extends JFrame` is already used, so a second superclass is impossible. 2. Give every shape a common interface with the operation (e.g. `area()`), implement it in each class, and call the method through the interface; adding a shape touches only the new class.

**Next:** `lessons/07-packages-jars-javadoc.md` — put code in package folders, package it as a JAR, document it with javadoc.
