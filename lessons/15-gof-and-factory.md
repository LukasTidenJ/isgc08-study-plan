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

A **card payment** toy in package **`lesson15`** of your `playground` project. Five small steps — the first three edit class `PaymentDemo`, step 4 adds class `PaymentCreatorDemo`, step 5 adds `AbstractFactoryDemo`. Create a class with right-click `lesson15` ▸ **New ▸ Class**, paste the code below Eclipse's `package lesson15;` line, save (⌘S) and run with right-click in the editor ▸ **Run As ▸ Java Application**.

**Step 1 — the naive version.** Create class `PaymentDemo` in package `lesson15` — payment types and a checkout full of `if`:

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

In `main`, before checkout:

```java
PaymentFactory.register("card", () -> new CardPayment());
PaymentFactory.register("invoice", () -> new InvoicePayment());
```

Three things to know here:

- **`Supplier<Payment>`** is like the `Runnable` you met in lesson 10, but instead of *doing* something it **returns** a value: "a piece of code with no arguments that gives back a `Payment`". `() -> new CardPayment()` is one ([java-primer.md](../java-primer.md) §4). `s.get()` runs it.
- **`static final Map<...> REGISTRY`** — one map shared by the whole class; `static` methods (`register`, `create`) belong to the class, so you call them as `PaymentFactory.create(...)` without `new`.
- The map starts empty; the `register` calls in `main` fill it. So call `register` before `create` (order matters).

Now adding `klarna` is one `register(...)` line. Run it: same output as before.

**Step 4 — Factory Method: let a subclass decide.** Create class `PaymentCreatorDemo` in the same package `lesson15`. It reuses `Payment`, `CardPayment` and `InvoicePayment` from `PaymentDemo` — same package, so no import is needed:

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

public class PaymentCreatorDemo {
    public static void main(String[] args) {
        PaymentCreator creator = new CardCreator();       // the ONE place that picks a creator
        System.out.println(creator.charge(500));          // charged 500 via card: 500
    }
}
```

Run `PaymentCreatorDemo` (right-click inside its editor ▸ Run As ▸ Java Application).

Notice `charge()` never mentions `CardPayment`. But *somebody* had to do `new CardCreator()` — say that sentence out loud: **the chooser always exists; the pattern only moves it.**

**Step 5 — Abstract Factory: families that must match.** Create class `AbstractFactoryDemo` in package `lesson15` — a toy UI kit with two related products and two platforms:

```java
interface Button { String render(); }
interface Checkbox { String render(); }

interface GuiFactory {                 // one method per product kind
    Button button();
    Checkbox checkbox();
}

class WinButton implements Button {
    public String render() { return "[ Win button ]"; }
}
class WinCheckbox implements Checkbox {
    public String render() { return "[ Win checkbox ]"; }
}
class WinFactory implements GuiFactory {          // one factory per platform
    public Button button() { return new WinButton(); }
    public Checkbox checkbox() { return new WinCheckbox(); }
}

class MacButton implements Button {
    public String render() { return "( Mac button )"; }
}
class MacCheckbox implements Checkbox {
    public String render() { return "( Mac checkbox )"; }
}
class MacFactory implements GuiFactory {
    public Button button() { return new MacButton(); }
    public Checkbox checkbox() { return new MacCheckbox(); }
}

class Dialog {                                    // the Client: knows only the interfaces
    private final Button button;
    private final Checkbox checkbox;
    Dialog(GuiFactory factory) {                  // handed a whole family at once
        button = factory.button();
        checkbox = factory.checkbox();
    }
    String show() { return button.render() + " + " + checkbox.render(); }
}

public class AbstractFactoryDemo {
    public static void main(String[] args) {
        GuiFactory win = new WinFactory();
        GuiFactory mac = new MacFactory();
        System.out.println(new Dialog(win).show());   // [ Win button ] + [ Win checkbox ]
        System.out.println(new Dialog(mac).show());   // ( Mac button ) + ( Mac checkbox )
    }
}
```

Run it. **Notice:** `Dialog` can never mix a Win button with a Mac checkbox — it gets both from the same factory.

**Now try the liability:** add a third product `Slider` (`interface Slider { String render(); }`, plus `WinSlider`/`MacSlider`). Count what you had to touch: the `GuiFactory` interface, both factories, and the new product classes. That number is the Abstract Factory liability.

## Exercise — build it yourself

1. **Notification toy** — class `NotificationDemo` in package `lesson15`: `Notifier { String send(String msg); }` with `EmailNotifier` and `SmsNotifier`; a **Simple Factory** keyed by `"email"`/`"sms"`; a `Sender`/client with zero `new EmailNotifier()` or `new SmsNotifier()` lines.
2. Refactor that toy to **Factory Method** (`NotifierCreator` abstract with `factoryMethod()` + `send(String)`; `EmailCreator`, `SmsCreator`). Write one line: who chooses the creator?
3. From memory, write the **Intent** of Factory Method and Abstract Factory, and the participants of each (role → responsibility), in `notes/factory-notes.md`.
4. Read the course's `example_factory` folder in `ISGC08-examples`: write `notes/ch15-example.md` — product abstraction, which factory flavour, the client, and what a 3rd variant would touch.
5. Write 4 sentences in `notes/factory-consequences.md`: 2 benefits + 2 liabilities of Factory, and one line per flavour saying when it's right.
6. Fill the **Factory Method** row of `notes/pattern-worksheet.md`.

**Rules:** in the toy, no `new` of a concrete product outside the factory/creator; list every file the new product touches.

## Solution — compare after you finish

```java
// NotificationDemo.java — Simple Factory with a registry
import java.util.HashMap;
import java.util.Map;
import java.util.function.Supplier;

interface Notifier { String send(String msg); }
class EmailNotifier implements Notifier { public String send(String m) { return "email: " + m; } }
class SmsNotifier   implements Notifier { public String send(String m) { return "sms: " + m; } }

class NotifierFactory {
    private static final Map<String, Supplier<Notifier>> REGISTRY = new HashMap<>();
    static void register(String kind, Supplier<Notifier> supplier) { REGISTRY.put(kind, supplier); }
    static Notifier create(String kind) {
        Supplier<Notifier> s = REGISTRY.get(kind);
        if (s == null) throw new IllegalArgumentException("unknown: " + kind);
        return s.get();
    }
}

class Sender {                                       // the client
    String notifyBy(String kind, String msg) { return NotifierFactory.create(kind).send(msg); }
}

public class NotificationDemo {
    public static void main(String[] args) {
        NotifierFactory.register("email", () -> new EmailNotifier());
        NotifierFactory.register("sms", () -> new SmsNotifier());
        Sender sender = new Sender();
        System.out.println(sender.notifyBy("email", "hej"));   // email: hej
        System.out.println(sender.notifyBy("sms", "hej"));     // sms: hej
    }
}
```

**Factory Method version** (exercise step 2) — same output, different shape:

```java
abstract class NotifierCreator {
    abstract Notifier factoryMethod();
    String send(String msg) { return factoryMethod().send(msg); }
}
class EmailCreator extends NotifierCreator { Notifier factoryMethod() { return new EmailNotifier(); } }
class SmsCreator   extends NotifierCreator { Notifier factoryMethod() { return new SmsNotifier(); } }
// in main — the chooser: the ONE place that picks a creator
NotifierCreator creator = new SmsCreator();
System.out.println(creator.send("hej"));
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
