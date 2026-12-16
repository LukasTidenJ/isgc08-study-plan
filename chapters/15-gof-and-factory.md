# Chapter 15 — GoF catalogue & Factory

**Part:** Patterns · **Est. time:** 3 h · **Course link:** Modul 2 Steg 1 (GoF design patterns intro + factory), `example_factory`, Modul 2 genomgång 2, Labb 3

## Goals

- Describe the GoF catalogue: 23 patterns split into **Creational (5)**, **Structural (7)**, **Behavioural (11)**; state each pattern's intent in one line for at least the course's five focus patterns (and the other creationals at recognition level).
- Know the **Factory family** — *Simple Factory* (idiom, not GoF), **Factory Method** (GoF creational), **Abstract Factory** (GoF creational) — their structure, when each is appropriate, and their consequences.
- Read the course's `example_factory` folder and explain what problem it solves and which participant is which.
- Connect Factory to **Protected Variations** & **Creator**, and to Labb 3 (choosing a View at startup from user input).

## Reading

- GoF Ch. 3 *Creational Patterns*: read **Factory Method** (Intent → Applicability → Structure → Participants → Collaborations → Consequences → Implementation → Sample Code → Known Uses) and **Abstract Factory** the same way; skim *Builder* and *Prototype* intent only; read the **discussion section at start of Ch. 3** ("Creational patterns abstract the instantiation process…"). 75 min.
- GoF Ch. 1 §1.3–1.4 catalog table + §1.5 selection (refresh from Ch. 12). 15 min.
- Clone `ISGC08-examples`: read `example_factory` completely. Write down: product interface, concrete products, creator/factory class, the client, and what changes if a 3rd product is added. 30 min.
- Modul 2 screencasts (intro + genomgång 2) + the slides referenced in Modul 2 Steg 1. 30 min.
- Optional: refactoring.guru Factory Method / Abstract Factory pages for a second angle. 15 min.

## Cheat sheet

**The catalogue** (know the families = the theory answer for LÖ 1)

- **Creational** — *about object creation/decoupling "which class do I instantiate?"*: Factory Method, Abstract Factory, Builder, Prototype, **Singleton**.
- **Structural** — *about composing classes/objects into larger structures*: Adapter, Bridge, **Composite**, Decorator, **Facade**, Flyweight, Proxy.
- **Behavioural** — *about responsibilities/communication between objects*: **Chain of Responsibility**, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor.
- Course focus: **Factory (creational), Adapter, Composite, Facade (structural), Chain of Responsibility (behavioural)**.
- A pattern entry's *Consequences* are the marks of a good answer: name a benefit AND a liability.

**Simple Factory (idiom — not in GoF, but the course calls it "a factory")**

```java
final class ShapeFactory {                       // static method, often final/private ctor
    private ShapeFactory() {}
    static Shape create(String kind) {
        return switch (kind) {                   // if/switch here only; clients don't branch
            case "circle" -> new Circle();
            case "rect"   -> new Rect();
            default -> throw new IllegalArgumentException(kind);
        };
    }
}
```
- **Pro**: one place knows the concrete classes; client has no `new` and no `if`; easy to centralise.
- **Con**: adding a variant edits the factory (open/closed is *violated* relative to the products); can't replace the family per deployment; static = untestable-ish/hard to mock.
- Also written with a `Map<String, Supplier<Product>>` table (Ch. 8).

**Factory Method** (GoF, creational) — *"Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses."*

- **Structure/participants**: `Product` (common interface), `ConcreteProduct`, **`Creator`** (declares `factoryMethod(): Product`, has an *operation* that uses the product), `ConcreteCreator` (overrides `factoryMethod()`).
- **Collaborations**: `Creator.operation()` calls `this.factoryMethod()` to get a `Product`, then **does not care** which concrete product it has — it works against `Product`.
- **When applicable**: "a class can't anticipate the class of objects it must create"; "a class wants its subclasses to specify the objects it creates"; you want to localize knowledge of which helper class is created.
- **Consequences**: + no direct coupling `Creator`→`ConcreteProduct` (depends on `Product` only); + gives hook for subclasses; − one subclass per product family; − clients must somehow pick a concrete creator (someone still needs to know) — **usually a config or an app entry point decides which creator to instantiate**.

**Abstract Factory** — *"Provide an interface for creating families of related or dependent objects without specifying their concrete classes."*

- Participants: `AbstractFactory` (`createProductA()`, `createProductB()`), `ConcreteFactory` (one per *family*), abstract `ProductA/B`, concrete products per family. Client uses only `AbstractFactory` and `ProductA/B` interfaces.
- **Consequences**: + consistent families (never mix a Windows button with a Mac checkbox); + swap a whole family by swapping the factory object; − adding a **new kind of product** means changing the abstract factory interface and *every* concrete factory; − lots of interface/classes.

**Choosing family members** (compare)

| | Simple Factory | Factory Method | Abstract Factory |
|---|---|---|---|
| Who chooses the class? | a central method (`if`/`switch`/map) | a subclass overrides the creation hook | a concrete factory object per product family |
| Inheritance-based? | no | yes | composition of a factory + products mostly |
| Handles a family of related products? | could, with branching | awkward (several factories) | yes, its purpose |
| Cost | small | medium (more classes) | high (classes per family per product) |
| Fit for Labb 3's "choose View at startup" | natural to a beginner's factory | plausible with two Creator subclasses | overkill unless you also have related creation |

**Where it comes from (GRASP)**: Creator + Protected Variations (shield *which class* is created behind a factory) + Low Coupling (client depends on Product only).

## Exercises

**15.1 — Catalogue recall.** From memory, name the families and how many patterns in each (5/7/11 = 23); list the 5 course-focus patterns under the right families. Then, given these 10 one-line intents, assign each to a pattern name (from the catalogue): "a tree of nodes where nodes may themselves be containers"; "provide a unified interface to a set of interfaces in a subsystem"; "implement a chain of objects, passing the request until one handles it"; "convert the interface of a class into another the client expects"; "define an interface for creating an object, but let subclasses decide which"; "provide an interface to access a collection without exposing its underlying representation" (Iterator, extra); "attach dependents so they're notified automatically" (Observer, extra); "provide a surrogate/placeholder to control access" (Proxy, extra); "encapsulate a request as an object" (Command, extra); "allow a class to change its behaviour when its internal state changes" (State, extra).

**15.2 — Course example autopsy (`example_factory`).** In the cloned repo, write a section in your notes: (a) what is the product abstraction and product concretes; (b) the factory (which variant — simple/method/abstract?); (c) who are the clients and what do they avoid knowing; (d) what single file changes to add a 3rd variant — and how many classes if it were Factory Method vs Abstract Factory; (e) any smell (static? `switch`? hard-coded?), and one refactor idea for later. Deliverable: `notes/ch15-example-autopsy.md`.

**15.3 — Simple Factory, then update it.** Toy: a **payment method** (Card, Invoice, Swipe...). Build `Payment` interface with `String pay(int cents)`, two concretes, and `PaymentFactory.create(kind)`. Write a client `CheckoutMachine` that never mentions a concrete payment class. Then: add a 3rd payment variant and record lines changed; and show the failure behaviour for an unknown kind (what exception/message — decide, and say why it's better than returning `null`).

**15.4 — Factory Method by the book.** Same toy. Refactor to the GoF structure: `PaymentCreator` abstract with `factoryMethod(): Payment` and an `operation()` that *uses* the product (e.g. `String charge(int cents)` that prints/returns). Two `ConcreteCreator`s override the hook. Now answer: who picks the concrete creator in your tiny test program, and why must *someone* still know? What did the client stop knowing?

**15.5 — Abstract Factory family.** Toy: cross-platform **UI widget kit** (Products: `Button`, `Checkbox`; Factories: `WinFactory`, `MacFactory`). Implement `createButton()/createCheckbox()` in both factories, and a `Dialog` client that takes *an `AbstractFactory`* and builds its UI from it. Then add a 3rd product kind (`Slider`) — count the classes touched and say whether that's acceptable given the trade-off. Also demo the *promise* of a family: `dialog` built from `WinFactory` never mixes a Mac checkbox.

**15.6 — Selection argument (§1.5 approach).** For these problem statements, say which factory flavour you'd select and *one reason against* the more powerful alternative: (a) "I have 2 concrete ways to compute tax, picked once at startup from a config string"; (b) "I need a whole cross-platform toolkit so my dialogs never mix OS widgets"; (c) "a framework's base class needs each subclass to supply its own document type when the inherited `openDocument()` runs" (hint: Factory Method's Known-Uses/framework motivation); (d) "a class hierarchy will decide which of three *related* strategies to create per request, and each comes with a matching parser".

**15.7 — Consequences, as an exam answer.** Write a 5-sentence answer to "What are the trade-offs of using a Factory?" that names a **benefit** (coupling to the product) and a **liability** (the chooser still has to know / new products edit the factory), plus how the *three flavours* each change that trade-off. Bullet-free prose.

**15.8 — Protected Variations map.** Fill a table for the toy, one row per variation: *anticipated variation* | *point of instability* | *abstraction* | *concrete* | *which factory flavour keeps the client stable?* Then a one-liner: what does the client (the caller at the top) still have to depend on, and why isn't that a flaw?

**15.9 — Apply it to an earlier toy (no lab content).** In your Ch. 14 vending machine / parking garage toy, pick one place where choosing among concrete implementations by a *string/config* would be the design. Draw a PlantUML class diagram of the simple-factory version and one of the factory-method version (interfaces, products, creators, dependencies `..>`); render both; embed with captions. Note which GRASP principles are visible in each diagram.

**15.10 — Print the pattern worksheet.** Using your Ch. 12 worksheet, fill the "Factory Method" row (Problem / why naïve fails / verbatim intent / participants / collaborations / 2 benefits + 2 liabilities / alternative / when not). This becomes a revision card for the oral exam.

## Done when

- [ ] I know the three pattern families, counts (5/7/11), and can place Factory correctly.
- [ ] I read Factory Method + Abstract Factory in the book's full section order and can name participants/collaborations.
- [ ] I built Simple Factory, refactored to Factory Method, and built an Abstract Factory family — and can say what each variant costs.
- [ ] I can answer "trade-offs of Factory" in 5 sentences with benefits *and* liabilities.
- [ ] I can explain `example_factory` without opening it.
- [ ] My worksheet row for Factory Method is filled.
