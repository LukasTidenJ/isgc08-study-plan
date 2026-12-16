# Chapter 2 — OO theory, the Java way

**Part:** Foundations · **Est. time:** 3 h · **Course link:** Modul 0 Steg 1 tutorial 1 (Objektorienterad teori, Java way)

## Goals

- Explain class vs object, encapsulation, inheritance, composition, polymorphism, abstraction — precisely, in your own words, with a Java example each.
- State and *apply* the rule "program to an interface, favour composition over inheritance" (GoF Ch. 1, §1.6).
- Read and write basic UML class-box notation (class, fields, methods, visibility, inheritance arrow, associaiton line).

## Reading

- Oracle: *Object-Oriented Programming Concepts* → *Classes and Objects* → *Interfaces and Inheritance* roots: <https://docs.oracle.com/javase/tutorial/java/javaOO/index.html> and <https://docs.oracle.com/javase/tutorial/java/concepts/index.html>. 60–75 min.
- GoF Ch. 1, the section "How to Use a Design Pattern" and its list of reuse/cause-of-redesign pitfalls — read the bullets only (helps you *feel* why inheritance is dangerous). 20 min.
- PlantUML class diagram syntax, first half: <https://plantuml.com/class-diagram>. 20 min.

## Cheat sheet

- **Class** = blueprint (fields + methods); **object** = an instance with its own state; a *reference* holds the address of an object, and `null` means "no object".
- **Encapsulation** = hide state behind `private`, expose *intent* via methods; an object protects its invariants. Java has `private`, package, `protected`, `public`.
- **Inheritance** (`extends`) = "is-a", shares code, creates **tight coupling** between superclass and subclass; subclasses break when the superclass changes.
- **Composition** (`class Car { private Engine engine; }`) = "has-a", flexible, delegated, replaceable at runtime. **Favour it.**
- **Polymorphism** = the *static* type (declared) decides what compiles, the *dynamic* type (object's real class) decides what runs. That's how a `List<Figure>` can draw "a line, a rect, a circle" without `if (isLine) … else if`.
- **Abstraction** = name the role, not the details: `interface Shape { void draw(); double area(); }`.

**Class box notation in PlantUML**

```plantuml
@startuml
class Diagram {}
class Circle extends Shape {}
abstract class Shape {
  - String colour
  + draw() : void
  + area() : double
}
interface Drawable {
  + render(g : Graphics) : void
}
class Circle {
  - double radius
  + Circle(c : String)
}
Shape <|-- Circle
Drawable <|.. Circle
Diagram "1" *-- "0..*" Shape : contains >
@enduml
```

Read the arrows: solid triangle = `extends`; dashed triangle = `implements`; filled diamond = composition ("owns, wants lifecycle"); open diamond = aggregation; plain line + multiplicity = association.

## Exercises

**2.1 — Vocabulary from memory.** Close the docs and write, one sentence each + one Java snippet each, for: class, object, reference, encapsulation, inheritance, composition, polymorphism, abstraction, interface, static vs instance member. Then check against the docs and mark anything you got vague. Deliverable: `notes/ch02-vocabulary.md`.

**2.2 — Predict the output before running.** Write a small hierarchy (a superclass `Animal` with `speak()` and a field `name`, two subclasses overriding `speak()` and one hiding a field with the same name). Create objects referenced by supertype variables, call `speak()`, access the field on both the variable and the getter. Write down the predicted output first, then run and explain any surprise (which decided — static type or dynamic type?). Deliverable: code + a 3-line explanation.

**2.3 — Inheritance vs composition rewrite.** Take this design: `class Stack extends ArrayList<String>` and add `push/pop`. Then write the same functionality with composition (`private ArrayList<String> items`). List two concrete things that go wrong with the first and two things that are better in the second. Deliverable: both classes compile; a 4-line comparison.

**2.4 — Draw what you wrote.** Turn the hierarchy from 2.2 into PlantUML (classes, fields, methods, visibility, one association), render `.svg`, embed in notes. Include multiplicity on the association. Deliverable: `.puml` + `.svg` embedded.

**2.5 — Find the "is-a" that isn't.** For each pair, decide inheritance, composition, or "neither, just a parameter": (a) `Square` vs `Rectangle`, (b) `Employee` vs `Address`, (c) `Printer` and `LaserPrinter`, (d) `Order` and `OrderLine`, (e) `Stack` vs `ArrayList`, (f) `Circle` and `Shape`. One sentence justification each.

**2.6 — Spot the polymorphism.** Write `List<Animal> zoo` holding one instance of each subclass. Loop and call `speak()` with no `if`/`instanceof`. Then add a new subclass `Snake` and confirm you changed only the class you added (not the loop). Write one sentence about what that property is called.

**2.7 (fördjupning) — Abstract class or interface?** For each scenario, decide and justify in one sentence: (a) several shapes share `colour` field and a helper `log(); the rest is shape-specific; (b) a class must satisfy "can be saved to file" and can also already extend `JFrame`; (c) a set of classes share no state but must all expose `execute()`. State the constraint in each case that decides it.

## Done when

- [ ] I wrote all ten definitions from memory before checking.
- [ ] I can explain why `List<Animal> a = new Dog(); a.speak()` calls `Dog.speak()` using the words *static type* and *dynamic type*.
- [ ] My class diagram renders in GitHub-flavoured markdown with correct extend/implements/composition arrows and at least one multiplicity.
- [ ] I can give a concrete example of how `extends` creates coupling and composition avoids it.
