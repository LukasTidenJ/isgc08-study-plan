# 16 — Adapter

**Goal:** Make an incompatible class fit the interface your client expects, with translation in both directions.

**Before this:** `lessons/15-gof-and-factory.md`, GoF Ch. 4 (Adapter), and read `example_adapter` in `ISGC08-examples`.

**Time:** 50–70 min.

---

> **Start in 2 minutes:** Open GoF Chapter 4 and read only Adapter's **Intent** and **Motivation** (about a page) — then close the book and come back here.

## The idea

**Intent (GoF):** *"Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces."*

You have two things that don't fit:

- a **Client** that calls a **Target** interface (`Payment.charge(cents)`) — the interface your code already uses,
- an **Adaptee** — an existing class with a *different* API (`LegacyCardApi.authorize(amountInOre, currency)`), often third-party, an old jar, or another team's code you **cannot or should not change**.

You insert an **Adapter**: a class that `implements Target` and **holds an Adaptee**, and in each Target method **delegates** to the Adaptee while translating.

**Participants:**

| Role | Class | Job |
|---|---|---|
| **Target** | the interface your client calls | declares the shape the client expects |
| **Adaptee** | the existing class | has the useful functionality, wrong interface |
| **Adapter** | `implements Target` + field of type Adaptee | translates calls (name, parameters, units, return type, exceptions) |
| **Client** | code that uses Target | depends **only** on Target |

```
Client  -->  <<Target>>  <|..  Adapter  -->  Adaptee
                              (delegates)
```

**Translation means semantics, not only names.** If the adaptee takes *öre* and the client passes *kronor* (or cents), convert. If it returns an error code where the client expects an exception, map it. If it takes `(amount, currency)` and the client only has cents, default the currency and say so. Most adapter bugs are successful-looking wrong numbers.

**Object adapter vs class adapter:** the object adapter (above, holds the adaptee) is the Java way. A class adapter would *inherit* both Adaptee and Target, which needs multiple inheritance of classes; Java has none (you can `extends Adaptee implements Target` — then you inherit the adaptee's implementation, but you can't adapt a subclass, and you expose the adaptee's whole interface).

**Don't use Adapter** if you can simply change the Adaptee's interface (or both sides agree on a new interface) — Adapter is for "can't change" or "many clients depend on the Target". And know the neighbours: **Facade** simplifies *many* classes; **Decorator** adds behaviour keeping the *same* interface; **Proxy** controls access keeping the same interface.

## Type it

The course's `Painter.jar` / drawing-engine situation in miniature: a legacy **logger** jar you can't modify.

```java
// The client's world (Target):
interface Logger {
    void log(String message);
}

// The legacy jar (Adaptee) — can't change:
class LegacyLogger {
    void writeEntry(String level, String text) { System.out.println(level + ": " + text); }
}

// The Adapter:
class LoggerAdapter implements Logger {
    private final LegacyLogger legacy;
    LoggerAdapter(LegacyLogger legacy) { this.legacy = legacy; }
    @Override public void log(String message) {
        legacy.writeEntry("INFO", message);       // translate the call
    }
}

// The Client — knows only Logger:
class App {
    private final Logger logger;
    App(Logger logger) { this.logger = logger; }
    void run() { logger.log("started"); }
}
```

`App` has a compile-time dependency on `Logger` only. Swap `LegacyLogger` for a new logger jar and only `LoggerAdapter` (or a new adapter class) changes.

## Exercise — build it yourself

Build `PaymentAdapter` for a legacy card API — and translate the units.

1. `playground/PaymentAdapterDemo.java`:
   - Target: `interface Payment { void charge(int cents); /* or returns a boolean */ }`
   - Adaptee: `class LegacyCardApi { public int authorize(int amountInOre, String currency) }` returning `0` = OK, `5` = declined, other = error.
   - Adapter: `PaymentAdapter implements Payment`, holds a `LegacyCardApi`; `charge(int cents)` converts **cents → öre?** Think: 1 krona = 100 öre, 1 krona = 100 cents, so `cents` and `öre` are the same unit — so the adaptee should take `öre` directly. Better: make the Adaptee internal unit ambiguous and *document* your conversion; or use `LegacyCardApi.authorize(int wholeKronor, String currency)` so `charge(int cents)` must convert to kronor and decide what to do with the remainder.
2. Map the Adaptee's error codes to **exceptions** the Target's callers understand (`IllegalStateException("card declined")` or your own `PaymentException`).
3. Write a `Shop` client that only references `Payment`.
4. Test: charge 1250 cents with a `LegacyCardApi` that prints the received amount; try a declined card and a missing one; show the messages.
5. Draw the class diagram (Target, Adaptee, Adapter, Client; `<|..` for implements, `-->` for delegates). Render, embed with a caption.
6. Read the course's `example_adapter` (and `doc/index.html` of `Painter.jar`): name Target, Adaptee, Adapter, Client and the delegation in `notes/ch16-example_adapter.md`.

**Rules:** `Shop` must not mention `LegacyCardApi`. Adapter is the only class that imports it. Conversion must be explicit, and the test must show the adaptee receiving the expected number.

## Solution — compare after you finish

```java
interface Payment { void charge(int cents); }

class LegacyCardApi {
    public int authorize(int wholeKronor, String currency) {
        System.out.println("legacy authorize " + wholeKronor + " " + currency);
        return wholeKronor > 0 ? 0 : 5;
    }
}

class PaymentException extends RuntimeException {
    PaymentException(String message) { super(message); }
}

class PaymentAdapter implements Payment {
    private final LegacyCardApi card;
    PaymentAdapter(LegacyCardApi card) { this.card = card; }
    @Override public void charge(int cents) {
        int kronor = cents / 100;                       // translate the unit
        int result = card.authorize(kronor, "SEK");    // translate the call
        if (result == 5) throw new PaymentException("card declined");
        if (result != 0) throw new PaymentException("card error " + result);
    }
}

class Shop {
    private final Payment payment;
    Shop(Payment payment) { this.payment = payment; }
    void buy(int cents) { payment.charge(cents); }
}
```

**Why it works:**

- **Target is what the client calls** (`Payment`), not what the legacy class looks like. Decide Target from "who calls", not from which class is prettier.
- **The adapter is the only class with a `LegacyCardApi` field/import** — the dependency inversion payoff: `Shop` compiles against an abstraction.
- **The `cents / 100` line is the whole point of a real adapter**: if you only rename `authorize` to `charge` and forget the unit, the shop is off by 100× and the code looks fine. Document the division and test it with a printed amount.
- **Error-code → exception mapping** gives the Target's callers one error model instead of checking magic ints; that's translation of semantics, not just signature.
- **`<|..` in the diagram** is *implements Target*; the `-->` from Adapter to Adaptee is the delegation to the old class. No arrow from Adaptee to Adapter.

## Check yourself

1. Which class decides what Target looks like, and why?
2. `class X extends Payable {}` — why is a "class adapter" awkward in Java compared to the object adapter?

**Key:** 1. The Client, through the Target interface it expects — the Target must be the interface the client's code already uses, not the Adaptee's API. 2. Class adapter needs inheritance from both the Target (interface) and the Adaptee (class); Java allows only one class `extends`, so an object adapter (holding the adaptee and delegating) is the normal design; the `extends Adaptee implements Target` hybrid can't adapt subclass instances and leaks the Adaptee's methods.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Name Target, Adaptee, Adapter and Client, and draw the object-adapter structure.
- Wrap an incompatible class and translate units and errors — not just names.
- Explain why the object adapter is the Java way.
- Tell Adapter apart from Facade, Decorator and Proxy.

**Next:** `lessons/17-composite.md` — part-whole trees and uniform treatment.
