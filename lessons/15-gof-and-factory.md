# 15 — GoF catalogue and Factory

**Goal:** Know the 23-pattern catalogue by family, state Factory's intent, and build Simple Factory, Factory Method and Abstract Factory.

**Before this:** `lessons/14-grasp-part-2.md`, `lessons/12-design-principles-and-reading-patterns.md`, GoF Ch. 3 (Factory Method, Abstract Factory) + the intro to Ch. 3.

**Time:** 55–75 min.

---

> **Start in 2 minutes:** Open GoF Chapter 3 and read only the **Intent** lines of *Factory Method* and *Abstract Factory* (two one-sentence lines).

## The idea

GoF's 23 patterns are grouped by the **question** they answer:

- **Creational (5)** — *how are objects created?* Factory Method, Abstract Factory, Builder, Prototype, Singleton.
- **Structural (7)** — *how are classes/objects put together?* Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy.
- **Behavioural (11)** — *how do objects share work and talk?* Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor.

This course's five: **Factory** (Creational); **Adapter, Composite, Facade** (Structural); **Chain of Responsibility** (Behavioural).

**Factory is one question — "who says `new`?" — with three answers:**

| Flavour | Who decides the class | New product costs | New product *kind* (a family) |
|---|---|---|---|
| **Simple Factory** (an idiom, not GoF) | a `switch`/map in one method | edit that method | same |
| **Factory Method** (GoF) | a `Creator` subclass overrides `factoryMethod()` | a new creator subclass | new creator per family |
| **Abstract Factory** (GoF) | a concrete **factory object** per family | edit every concrete factory | **change the abstract factory + all concrete factories** |

**Intent, Factory Method:** *"Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses."*

**Intent, Abstract Factory:** *"Provide an interface for creating families of related or dependent objects without specifying their concrete classes."*

**The trade in one breath:** a factory **decouples the client from the concrete class** (the client only knows the `Payment` interface), but **someone still has to choose** — the choice moves to *one* place (a config string, the `main`, a subclass). Adding a product edits that one place — that's the liability that pays for the decoupling.

From lesson 13–14: Factory = **Creator + Protected Variations** ("shield which concrete class gets created").

## Type it — build it up

A **card payment** toy. Four small steps in `playground/PaymentDemo.java` — run after each.

**Step 1 — the naive version.** Payment types and a checkout full of `if`:

```java
interface Payment { String pay(long cents); }

class CardPayment implements Payment {
    public String pay(long cents) { return "card: " + cents; }
}
class InvoicePayment implements Payment {
    public String pay(long cents) { return "invoice: " + cents; }
}

public class PaymentDemo {
    static String checkout(String kind, long cents) {
        Payment p;
        if (kind.equals("card")) p = new CardPayment();
        else if (kind.equals("invoice")) p = new InvoicePayment();
        else throw new IllegalArgumentException(kind);
        return p.pay(cents);
    }
    public static void main(String[] args) {
        System.out.println(checkout("card", 500));
        System.out.println(checkout("invoice", 500));
    }
}
```

Run it → `card: 500`, `invoice: 500`. Every new payment kind edits `checkout`.

**Step 2 — Simple Factory: move the choice to one place.** Add a factory class and let `checkout` call it:

```java
class PaymentFactory {
    static Payment create(String kind) {
        switch (kind) {
            case "card":    return new CardPayment();
            case "invoice": return new InvoicePayment();
            default:        throw new IllegalArgumentException("unknown payment: " + kind);
        }
    }
}
// checkout becomes:
static String checkout(String kind, long cents) {
    return PaymentFactory.create(kind).pay(cents);
}
```

Same output. The *client* (`checkout`) no longer names concrete classes — the factory does.

**Step 3 — a registry: new payment kinds without editing `create`.** Replace the factory with a `Map<String, Supplier<Payment>>`:

```java
import java.util.*;
import java.util.function.Supplier;

class PaymentFactory {
    private static final Map<String, Supplier<Payment>> REGISTRY = new HashMap<>();
    static void register(String kind, Supplier<Payment> supplier) { REGISTRY.put(kind, supplier); }
    static Payment create(String kind) {
        Supplier<Payment> s = REGISTRY.get(kind);
        if (s == null) throw new IllegalArgumentException("unknown payment: " + kind);
        return s.get();
    }
}
```

In `main`, before checkout: `PaymentFactory.register("card", () -> new CardPayment());` (+ invoice). `Supplier<Payment>` is "a function with no arguments that returns a Payment" — `() -> new CardPayment()` is one ([java-primer.md](../java-primer.md) §4). Now adding `klarna` is one `register(...)` line.

**Step 4 — Factory Method: let a subclass decide.** New file `playground/PaymentCreatorDemo.java`:

```java
abstract class PaymentCreator {
    abstract Payment factoryMethod();                     // the hook subclasses fill in
    String charge(long cents) {                           // the operation that USES the product
        Payment p = factoryMethod();
        return "charged " + cents + " via " + p.pay(cents);
    }
}
class CardCreator extends PaymentCreator {
    Payment factoryMethod() { return new CardPayment(); }
}
class InvoiceCreator extends PaymentCreator {
    Payment factoryMethod() { return new InvoicePayment(); }
}
// in main — the ONE place that knows a concrete creator:
PaymentCreator creator = new CardCreator();
System.out.println(creator.charge(500));
```

Notice `charge()` never mentions `CardPayment`. But *somebody* had to do `new CardCreator()` — say that sentence out loud: **the chooser always exists; the pattern only moves it.**

**Step 5 — Abstract Factory: families that must match.** Toy UI kit — two related products, two platforms:

```java
interface Button { String render(); }
interface Checkbox { String render(); }
interface GuiFactory { Button button(); Checkbox checkbox(); }
```

`WinButton`, `WinCheckbox`, `WinFactory`; `MacButton`, `MacCheckbox`, `MacFactory`. A `Dialog` takes a `GuiFactory` in its constructor and builds its button + checkbox from it — so it can never mix a Win button with a Mac checkbox. Then try to add a third product `Slider` and **count** the files touched (interface + both factories + products) — that's the Abstract Factory liability in numbers.

## Exercise — build it yourself

1. **Notification toy** `playground/NotificationDemo.java`: `Notifier { String send(String msg); }` with `EmailNotifier` and `SmsNotifier`; a **Simple Factory** keyed by `"email"`/`"sms"`; a `Sender`/client with zero `new EmailNotifier()` or `new SmsNotifier()` lines.
2. Refactor that toy to **Factory Method** (`NotifierCreator` abstract with `factoryMethod()` + `send(String)`; `EmailCreator`, `SmsCreator`). Write one line: who chooses the creator?
3. From memory, write the **Intent** of Factory Method and Abstract Factory, and the participants of each (role → responsibility), in `notes/factory-notes.md`.
4. Read the course's `example_factory` folder in `ISGC08-examples`: write `notes/ch15-example.md` — product abstraction, which factory flavour, the client, and what a 3rd variant would touch.
5. Write 4 sentences in `notes/factory-consequences.md`: 2 benefits + 2 liabilities of Factory, and one line per flavour saying when it's right.
6. Fill the **Factory Method** row of `notes/pattern-worksheet.md`.

**Rules:** in the toy, no `new` of a concrete product outside the factory/creator; list every file the new product touches.

## Solution — compare after you finish

```java
// Simple Factory + registry, full shape
interface Notifier { String send(String msg); }
class EmailNotifier implements Notifier { public String send(String m) { return "email: " + m; } }
class SmsNotifier   implements Notifier { public String send(String m) { return "sms: " + m; } }

class NotifierFactory {
    private static final java.util.Map<String, java.util.function.Supplier<Notifier>> R =
        new java.util.HashMap<>();
    static void register(String k, java.util.function.Supplier<Notifier> s) { R.put(k, s); }
    static Notifier create(String k) {
        var s = R.get(k);
        if (s == null) throw new IllegalArgumentException("unknown: " + k);
        return s.get();
    }
}

// client
class Sender {
    String notifyBy(String kind, String msg) { return NotifierFactory.create(kind).send(msg); }
}
```

**Why it works:**

- **Every flavour depends on the product interface** (`Payment`, `Notifier`) — the client can't see the concrete class.
- **Simple Factory** = one place that knows; **Factory Method** = a subclass hook; **Abstract Factory** = a family object. The differences above are the whole exam answer.
- **The `Map<String, Supplier<...>>` registry** is the open-for-extension version of the switch — adding a product is data, not an edit to tested code.
- **`example_factory` autopsy**: identify the product interface, the factory class, the client, and the one file a new variant would touch — that's the same analysis you just did.

## Check yourself

1. Which GoF section tells you what gets *harder* if you use Factory?
2. Two related products (`Button`, `Checkbox`) for three platforms. Which flavour — and why not the weaker one?

**Key:** 1. **Consequences** (benefits and liabilities). 2. Abstract Factory — the family must stay consistent; one concrete factory per platform guarantees you never mix platforms.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Name the three GoF pattern families (23 patterns) and place Factory.
- Build a Simple Factory, a Factory Method and an Abstract Factory.
- State Factory's benefits and liabilities, and pick the right flavour with a reason.
- Read `example_factory` and say what adding a product touches.

**Next:** `lessons/16-adapter.md` — make two incompatible interfaces work together.
