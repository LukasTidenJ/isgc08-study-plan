# Chapter 6 — Java interfaces, abstract classes & polymorphism

**Part:** Foundations · **Est. time:** 3 h · **Course link:** Modul 0 Steg 1 tutorial 3 (Grunderna i Java Interface)

## Goals

- Declare and implement interfaces, use interface types as variables/parameters/return types (program to an interface, not a concrete class).
- Know when an interface is better than an abstract class, and use both together.
- Use polymorphism via interfaces to remove `if`/`instanceof` chains — the exact skill the GoF patterns (Adapter, Composite, Chain of Responsibility) are built on.

## Reading

- Oracle: *Interfaces and Inheritance* — interfaces, default/static methods, abstract classes, "when to use interfaces or abstract classes": <https://docs.oracle.com/javase/tutorial/java/IandI/index.html>. 60 min.
- The course's Java Interface tutorial (Modul 0 tutorial 3). 30 min.
- Oracle: *Lambda Expressions* (first sections only, so you recognise a functional interface when you see one): <https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html>. 20 min.

## Cheat sheet

- **Interface** = a pure contract: constants + abstract methods + (since Java 8) `default` and `static` methods. Implemented with `implements`; a class can implement *many*. Fields are implicitly `public static final`.
- **Abstract class** = a partly-built class: fields, constructors, concrete methods shared by subclasses, some `abstract` methods left to fill in. `extends`, one only.
- **Choosing**: interface when the capability is orthogonal and can be added to classes that already have a superclass ("can be compared/saved/drawn"); abstract class when subclasses share **state/implementation** and form an "is-a" family.
- **Polymorphism through an interface**:

```java
interface Shape2 { double area(); }
record Circle(double r) implements Shape2 { public double area() { return Math.PI * r * r; } }
record Rect(double w, double h) implements Shape2 { public double area() { return w * h; } }

List<Shape2> shapes = List.of(new Circle(1), new Rect(2, 3));
double sum = shapes.stream().mapToDouble(Shape2::area).sum();  // no instanceof anywhere
```

- **Default methods** let an interface evolve without breaking all implementors; they can also carry algorithms built on the abstract methods (that's how `Comparator.reversed()` etc. work — and it's the mechanism behind pattern "hooks").
- **Functional interface** = interface with exactly one abstract method → can be a lambda. `Runnable`, `Comparator`, `Predicate`, `Function`. Recognise these in the JDK.
- **Casting pitfalls**: `instanceof` + cast is a smell in an OO design; prefer polymorphic dispatch or a pattern (Adapter, Visitor, Chain of Responsibility). Records and `sealed` allow exhaustive `switch` when you really must branch.

## Exercises

**6.1 — Interface from scratch.** Create interface `Payable { double amountDue(); }` with two implementors (`Invoice`, `Subscription`), each with its own extra data. Then write a static method `double totalPayable(List<Payable> ps)` that sums without knowing the concrete classes. Deliverable: compiles, runs, prints a total per object.

**6.2 — Kill the `instanceof`.** Write a `AreaCalculator` that uses `if (s instanceof Circle) … else if (s instanceof Rect) …`. Then refactor to polymorphic dispatch over an interface with **zero** `instanceof`. Record before/after line counts and one sentence on what happens when you add a `Triangle`.

**6.3 — Add a third capability without touching the hierarchy.** Suppose `Circle` and `Rect` already extend an abstract `AbstractShape`. Now all shapes must become *saveable*. Make a `Saveable { String serialize(); }` interface and implement it in both without changing the superclass. Then write the line of code that shows the benefit: a method that takes `List<Saveable>` and writes all of them. This is exactly the kind of seam Adapter (Ch. 16) uses.

**6.4 — Abstract vs interface decision table.** Fill the table for four scenarios: (a) an abstract `Figure` with shared `colour` field + abstract `draw()`; (b) a role "can be observed by a listener"; (c) two unrelated classes both must be sorted by a comparator; (d) shapes that need a default `drawAll()` loop implemented once. Columns: interface / abstract class / both, why.

**6.5 — Contract + implementation split.** Design a mini `Renderer` package: abstract class `BaseRenderer` implements the common boilerplate (`clear()`, `log()`), and delegates the varying part to an **interface** `Canvas`. Provide two concrete `Canvas` implementations (just `System.out`). Show a client that only depends on the interface. Write one sentence: what did each of the two pieces make easy?

**6.6 — Read a functional interface.** Given `@FunctionalInterface interface Validator { boolean test(String s); }`, (a) instantiate it with a lambda that rejects empty strings, (b) use it in a method `List<String> keep(List<String> xs, Validator v)`, (c) rewrite the method call as a method reference, (d) explain in one sentence why `Validator` can be replaced by a `java.util.function.Predicate` (structurally equal). Deliverable: code + explanation.

**6.7 — Interface evolution.** Add a new method to an existing interface used by 3 implementors. First do it abstract (3 compile errors), then as a `default` method. Record what changed and when `default` is a good idea vs a smell (hint: when the default method can't be written from the other methods).

**6.8 — Diagram it.** Draw PlantUML for the Exercise 6.5 design (interface, abstract class, two implementations, a client with a dependency arrow `..>` to the interface). Render, embed. Then check: no arrow from the client to the concrete class.

## Done when

- [ ] I wrote an interface, used it as a parameter type, and implemented two unrelated classes against it.
- [ ] I refactored an `instanceof` chain into polymorphic dispatch.
- [ ] I can explain in one sentence when an abstract class beats an interface and vice versa.
- [ ] I can spot a functional interface and use it with a lambda.
- [ ] My diagram has a client depending on an abstraction, not a concrete class.
