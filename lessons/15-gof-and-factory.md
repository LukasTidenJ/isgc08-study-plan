# 15 — GoF catalogue and Factory

**Goal:** Know the 23-pattern catalogue by family, state Factory's intent, and build Simple Factory and Factory Method (and recognise Abstract Factory).

**Before this:** `lessons/14-grasp-part-2.md`, `lessons/12-design-principles-and-reading-patterns.md`, GoF Ch. 3 (Factory Method, Abstract Factory) + the intro to Ch. 3.

**Time:** 55–75 min.

---

> **Start in 2 minutes:** Open GoF Chapter 3 and read only the **Intent** lines of *Factory Method* and *Abstract Factory* (two one-sentence lines).

## The idea

GoF's 23 patterns live in **three families**, grouped by the *question* they answer:

- **Creational (5)** — *how are objects created?* Factory Method, Abstract Factory, Builder, Prototype, Singleton.
- **Structural (7)** — *how are classes/objects composed?* Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy.
- **Behavioural (11)** — *how do objects share responsibilities and communicate?* Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor.

This course focuses on **five**: Factory (Creational); Adapter, Composite, Facade (Structural); Chain of Responsibility (Behavioural).

**Factory** is three related things. Read GoF's exact words in Ch. 3:

- **Simple Factory** (an idiom, not GoF): a method that returns a concrete `Product` based on a value/string. One `switch`/map in one place; client never writes `new`.
- **Factory Method** (GoF): *"Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses."* The `Creator` has a `factoryMethod()` and an `operation()` that uses the returned `Product`; the `ConcreteCreator` decides.
- **Abstract Factory** (GoF): *"Provide an interface for creating families of related or dependent objects without specifying their concrete classes."* One factory object with several `create…()` methods, one concrete factory per **family**.

The trade you must be able to say: a factory **decouples the client from the concrete classes** (client depends on `Product`), but **someone still has to choose** the concrete class — the chooser moves to one place (a config, the composition root, a subclass). Adding a new product edits the factory (or adds a new creator subclass). The simple vs factory-method vs abstract-factory choice is about *how much variation* you actually have.

**Consequences, from memory:** benefits — client coupled only to the product interface, creation knowledge localised, family consistency (AF only); liabilities — the chooser still exists somewhere, new products touch a factory class, extra indirection, abstract factory doubles as a lot of classes.

## Type it

A **card payment** toy: `Payment` interface, `CardPayment`, `InvoicePayment`.

```java
interface Payment { String pay(long cents); }
class CardPayment implements Payment {
    public String pay(long cents) { return "card: " + cents; }
}
class InvoicePayment implements Payment {
    public String pay(long cents) { return "invoice: " + cents; }
}

class PaymentFactory {                          // Simple Factory
    static Payment create(String kind) {
        switch (kind) {
            case "card":    return new CardPayment();
            case "invoice": return new InvoicePayment();
            default:        throw new IllegalArgumentException("unknown payment: " + kind);
        }
    }
}

class Checkout {
    String buy(String kind, long cents) {
        Payment p = PaymentFactory.create(kind);  // only place concrete classes are named
        return p.pay(cents);
    }
}
```

Now the **Factory Method** version of the same toy: an abstract `PaymentCreator` with `Payment factoryMethod()` and `String charge(long cents)` (the operation that calls it), plus `CardCreator`/`InvoiceCreator` overriding the hook. The client creates the right creator:

```java
abstract class PaymentCreator {
    abstract Payment factoryMethod();
    String charge(long cents) { return "charged " + factoryMethod().pay(cents); }
}
class CardCreator extends PaymentCreator {
    Payment factoryMethod() { return new CardPayment(); }
}
// somewhere (config / Main): PaymentCreator creator = new CardCreator();
```

## Exercise — build it yourself

Answer the GoF questions and build the three flavours on a **notification** toy.

1. From memory, write GoF's **Intent** of Factory Method and Abstract Factory, and the participants of each (role → responsibility).
2. Build `Notification` (`EmailNotification`, `SmsNotification`) with a **Simple Factory** `NotificationFactory.create(String kind)`. A `Sender` class must have zero `new EmailNotification()`/`new SmsNotification()`.
3. Refactor to **Factory Method**: abstract `NotifierCreator` with `factoryMethod()` + `send(String msg)`; two concrete creators. Show where the choice is made and write one line saying what the client still knows.
4. Add **Abstract Factory** for a family: `UiFactory` (`createButton()`, `createCheckbox()`) with `WinFactory` and `MacFactory`, products `Button`/`Checkbox`. Build a `Dialog` that takes a `UiFactory` and never mixes families. Then say how many files you touch to add a `Slider` product — and whether that's acceptable.
5. In `notes/factory-consequences.md`, write 4 sentences: 2 benefits and 2 liabilities of Factory, and one sentence per flavour saying when it's the right pick.
6. Read the course's `example_factory` folder in `ISGC08-examples`: write `notes/ch15-example.md` — product abstraction, factory variant, who the client is, what a 3rd variant would touch.
7. Fill the **Factory Method** row of `notes/pattern-worksheet.md`.

**Rules:** one factory per toy; no `new` of a concrete product outside the factory/creator; list every file the new product touches.

## Solution — compare after you finish

| Flavour | Chooser | New product | New product *kind* (family) |
|---|---|---|---|
| Simple Factory | `switch`/map in one method | edit the switch | same |
| Factory Method | a subclass of `Creator` + somewhere selecting it | new concrete creator | new creator class |
| Abstract Factory | the injected concrete factory object | edit each concrete factory | **new method on the abstract factory + all concrete factories** |

**Why it works:**

- **Intent, Factory Method:** "Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses."
- **Intent, Abstract Factory:** "Provide an interface for creating families of related or dependent objects without specifying their concrete classes."
- **The client in every flavour depends on the product interface** — `NotifierCreator.send()` calls `factoryMethod().send(msg)` and never mentions `EmailNotification`.
- **A factory is Creator + Protected Variations from GRASP** (lesson 13–14): you've hidden the "which class?" decision behind a method/interface.
- **The trade:** Simple Factory puts the choice in one `switch`/map (add a product = edit the factory); Factory Method moves the choice into a subclass (add a product = new creator subclass, but someone still picks the creator); Abstract Factory keeps families consistent (add a *product kind* = edit the abstract factory and every concrete factory).

## Check yourself

1. Which GoF section would you read to find "what gets harder if I use Factory"?
2. You have two related products (`Button`, `Checkbox`) for three platforms. Simple Factory, Factory Method or Abstract Factory — and why?

**Key:** 1. **Consequences** (benefits and liabilities). 2. Abstract Factory — the products come as families that must stay consistent; one concrete factory per platform guarantees no mixing.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Name the three GoF pattern families (23 patterns) and place Factory.
- Build a Simple Factory, a Factory Method and an Abstract Factory.
- State Factory's benefits and liabilities, and pick the right flavour with a reason.
- Read `example_factory` and say what adding a product touches.

**Next:** `lessons/16-adapter.md` — make two incompatible interfaces work together.
