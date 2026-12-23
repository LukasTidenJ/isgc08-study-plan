# 16 — Adapter

**Goal:** Make an incompatible class fit the interface your client expects, with translation in both directions.

**Before this:** `lessons/15-gof-and-factory.md`, GoF Ch. 4 (Adapter), and read `example_adapter` in `ISGC08-examples`.

**Time:** 50–70 min.

---

> **Start in 2 minutes:** Open GoF Chapter 4 and read only Adapter's **Intent** and **Motivation** (about a page) — then close the book and come back here.

## The idea

**Intent (GoF):** *"Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces."*

Two things don't fit together:

- your **Client** calls a **Target** interface — the interface your code already uses: `interface Logger { void log(String msg); }`;
- an **Adaptee** — an existing class with the useful work but a different API: `class LegacyLogger { void writeEntry(String level, String text) }` — a jar or old code you **cannot change**.

You put an **Adapter** between them: a class that `implements Target`, **holds** an Adaptee, and in each Target method translates and **delegates**.

| Role | Class | Job |
|---|---|---|
| **Target** | the interface the client calls | what your code expects |
| **Adaptee** | the existing class | the work, wrong interface |
| **Adapter** | `implements Target` + field of Adaptee | translate (name, parameters, units, return values, errors) and call the adaptee |
| **Client** | your code | depends **only** on Target |

![Class diagram — Adapter (1)](../diagrams/lesson-16-adapter-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
interface Logger {
  + log(message : String) : void
}
class LegacyLogger {
  + writeEntry(level : String, text : String) : void
}
class LoggerAdapter {
  - legacy : LegacyLogger
  + log(message : String) : void
}
class App {
  - logger : Logger
  + run() : void
}
App --> Logger : calls >
Logger <|.. LoggerAdapter
LoggerAdapter --> LegacyLogger : delegates >
@enduml
```

</details>

**Translation is semantics, not just names.** If the adaptee takes *whole kronor* and your client has *cents*, convert. If it returns an error code where your client expects an exception, map it. A rename-only adapter that's off by 100× still compiles and still looks fine — the bug hides until the numbers matter.

**Object adapter vs class adapter.** The adapter above **holds** the adaptee (composition, delegation) — the Java way: it can adapt subclasses of the adaptee, and the Adaptee's methods don't leak into your class. A *class adapter* would inherit the adaptee *and* implement the Target (`extends LegacyLogger implements Logger`) — Java allows only that one-class form; you can't adapt subclass instances and the adaptee's whole API becomes public on the adapter.

**Neighbours — don't confuse them:**

| Pattern | Changes | One-line difference |
|---|---|---|
| **Adapter** | the interface of **one existing class** | makes a mismatch fit |
| **Facade** | nothing — simplifies **a whole subsystem** | one simple door for many classes |
| **Decorator** | keeps the **same** interface | **adds** behaviour around one object |
| **Proxy** | keeps the **same** interface | **controls access** to one object |

## Type it — build it up

All three demos go in package **`lesson16`** of your `playground` project: classes `LoggerDemo`, `PaymentAdapterDemo`, `SensorAdapter`. Create each with right-click `lesson16` ▸ **New ▸ Class**, paste the code below Eclipse's `package lesson16;` line, save (⌘S) and run with right-click in the editor ▸ **Run As ▸ Java Application**.

**Step 1 — see the mismatch.** Create class `LoggerDemo` in package `lesson16`:

```java
interface Logger {
    void log(String message);
}

class LegacyLogger {                                   // pretend: inside a jar you cannot edit
    void writeEntry(String level, String text) {
        System.out.println(level + ": " + text);
    }
}
```

A client that wants `Logger` cannot call `writeEntry("INFO", ...)` — the name and the parameter count don't match. That's the whole reason for the next step.

**Step 2 — write the adapter.** Add:

```java
class LoggerAdapter implements Logger {
    private final LegacyLogger legacy;
    LoggerAdapter(LegacyLogger legacy) { this.legacy = legacy; }
    @Override public void log(String message) {
        legacy.writeEntry("INFO", message);            // translate: 1 arg → 2 args, give a default level
    }
}

class App {                                            // the Client: knows only Logger
    private final Logger logger;
    App(Logger logger) { this.logger = logger; }
    void run() { logger.log("started"); }
}

public class LoggerDemo {
    public static void main(String[] args) {
        App app = new App(new LoggerAdapter(new LegacyLogger()));
        app.run();                                     // INFO: started
    }
}
```

Save and run `LoggerDemo`. *Expected:* `INFO: started`. Notice **`App` never names `LegacyLogger`**.

**Step 3 — semantic translation: money.** Create class `PaymentAdapterDemo` in package `lesson16` — Target wants cents, Adaptee wants whole kronor and returns error codes:

```java
interface Payment { void charge(int cents); }

class LegacyCardApi {
    public int authorize(int wholeKronor, String currency) {
        System.out.println("legacy authorize " + wholeKronor + " " + currency);
        return wholeKronor > 0 ? 0 : 5;                // 0 = ok, 5 = declined
    }
}

class PaymentException extends RuntimeException {
    PaymentException(String message) { super(message); }
}

class PaymentAdapter implements Payment {
    private final LegacyCardApi card;
    PaymentAdapter(LegacyCardApi card) { this.card = card; }

    @Override public void charge(int cents) {
        int kronor = cents / 100;                      // ← translate the UNIT
        int result = card.authorize(kronor, "SEK");    // ← translate the CALL
        if (result == 5) throw new PaymentException("card declined");   // ← translate the ERROR
        if (result != 0) throw new PaymentException("card error " + result);
    }
}

class Shop {
    private final Payment payment;
    Shop(Payment payment) { this.payment = payment; }
    void buy(int cents) { payment.charge(cents); }
}

public class PaymentAdapterDemo {
    public static void main(String[] args) {
        new Shop(new PaymentAdapter(new LegacyCardApi())).buy(1250);   // legacy authorize 12 SEK
        try {
            new Shop(new PaymentAdapter(new LegacyCardApi())).buy(0);
        } catch (PaymentException e) {
            System.out.println("caught: " + e.getMessage());           // caught: card declined
        }
    }
}
```

Save and run `PaymentAdapterDemo`: the legacy API prints `12 SEK` for 1250 cents, and the declined call throws an exception the Shop can catch. **That division is the point of the exercise** — a rename-only adapter would have sent 1250 "kronor".

Two bits of syntax you haven't typed before, both small:

- **`class PaymentException extends RuntimeException`** — a custom exception is just a class that extends `RuntimeException`; `super(message)` stores the message that `e.getMessage()` returns later.
- **`try { ... } catch (PaymentException e) { ... }`** — "try this; if it throws, jump here instead of crashing" ([java-primer.md](../java-primer.md) §10).

**Step 4 — walk the course example.** Open `ISGC08-examples/example_adapter`: find the Target (what `TargetClient` calls), the Adaptee (in `Painter.jar`, see `doc/index.html`), and `PaintAdapter`'s delegation. Write the four roles in a note.

## Exercise — build it yourself

Create class `SensorAdapter` in package `lesson16` — a thermometer that speaks Fahrenheit.

1. Adaptee: `class OldThermometer { int readingFahrenheitTenths() { return 2120; } }` (tenths of °F: 2120 = 212 °F).
2. Target: `interface Sensor { double celsius(); }`.
3. Adapter `ThermometerAdapter implements Sensor`: convert — `double f = tenths / 10.0;` then `(f - 32) * 5 / 9`.
4. Make it print the right answers for: `2120` → `100.0`, `320` → `0.0`, `-400` → `-40.0` (change the number inside `OldThermometer` to test each).
5. Draw the class diagram in `diagrams/sensor-adapter.puml` from this skeleton (fill in the attributes):

![Class diagram — Adapter (2)](../diagrams/lesson-16-adapter-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
interface Sensor {
  + celsius() : double
}
class OldThermometer {
  + readingFahrenheitTenths() : int
}
class ThermometerAdapter {
  + celsius() : double
}
Sensor <|.. ThermometerAdapter
ThermometerAdapter --> OldThermometer : delegates >
@enduml
```

</details>

6. Render, embed with caption.
7. Write 2 lines in `notes/ch16-notes.md`: what breaks if the thermometer jar is swapped for one with `getKelvin()`? (Answer: a new adapter, or edit this one — the client stays.)

**Rules:** the client never imports `OldThermometer`. Conversions happen in one method with a comment. Every Target method is present.

## Solution — compare after you finish

```java
interface Sensor { double celsius(); }

class OldThermometer {
    int readingFahrenheitTenths() { return 2120; }
}

class ThermometerAdapter implements Sensor {
    private final OldThermometer old;
    ThermometerAdapter(OldThermometer old) { this.old = old; }
    @Override public double celsius() {
        double f = old.readingFahrenheitTenths() / 10.0;   // tenths → degrees F
        return (f - 32) * 5 / 9;                           // F → C
    }
}

public class SensorAdapter {
    public static void main(String[] args) {
        System.out.println(new ThermometerAdapter(new OldThermometer()).celsius());  // 100.0
    }
}
```

**Why it works:**

- **Target = what the client calls** (`Sensor`, `Payment`, `Logger`) — decide Target from the client side, not from what the legacy class looks like.
- **The adapter is the only class that names the Adaptee** — swapping the old jar touches only adapters, never the client.
- **`tenths / 10.0` and `(f - 32) * 5 / 9`** are where a real adapter earns its keep: interface conversion *and* semantic conversion. An adapter bug is usually a unit or error-code bug, so test the translated values.
- **`<|..`** = implements Target; the `-->` to the Adaptee is delegation. There is no arrow from Adaptee to Adapter (the old class doesn't know you exist).

## Check yourself

1. Who decides what the Target interface looks like — and why not the Adaptee?
2. Why is the object adapter the normal form in Java, and what is the limitation of the `extends Adaptee implements Target` variant?

**Key:** 1. The Client: Target must be the interface the client's code already expects, otherwise you're just renaming the Adaptee's API. 2. Class adapter needs two "is-a" parents (Target + Adaptee); Java has single-class inheritance and the `extends Adaptee implements Target` form can't adapt subclass instances and exposes the Adaptee's whole API.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Name Target, Adaptee, Adapter and Client, and draw the object-adapter structure.
- Wrap an incompatible class and translate units and errors — not just names.
- Explain why the object adapter is the Java way.
- Tell Adapter apart from Facade, Decorator and Proxy.

**Next:** `lessons/17-composite.md` — part-whole trees and uniform treatment.
