# 14 — GRASP part 2

**Goal:** Use Polymorphism, Pure Fabrication, Indirection and Protected Variations to fix the cases the first five rules couldn't, and see the bridge to the GoF patterns.

**Before this:** `lessons/13-grasp-part-1.md`, Larman excerpt (the "more GRASP" section).

**Time:** 40–55 min.

---

> **Start in 2 minutes:** Open the same GRASP excerpt at the heading for **Polymorphism** — read its first paragraph only, then come back.

## The idea

Lesson 13's five rules answer *who has the data* and *who receives the event*. When the answer is "nobody obvious" — that's when these four rules show up:

| GRASP | The question | The rule | Example |
|---|---|---|---|
| **Polymorphism** | how do I handle behaviour that varies by *type*? | give the behaviour to the types (implement the same interface); the client calls one method — no `if`/`switch` on type | `shape.area()`, `rule.tax(net)` |
| **Pure Fabrication** | who gets a job when no domain class fits? | **invent** a class that isn't a business concept — `FeeTable`, `Repository`, `SaveService`, `Logger` — to keep domain classes focused | `SeasonRates implements FeeTable` |
| **Indirection** | how do I stop two things from knowing each other? | put an **intermediary** between them and talk through it | the boundary interfaces in MVC; later, a Facade |
| **Protected Variations** | how do I keep the design steady when a requirement varies? | find the point of **instability** and put an **interface** in front of it | "the view may change" → `View` interface; "rates change" → `FeeTable` |

Plus the guideline **Don't talk to strangers** (a.k.a. Law of Demeter): a method should only call methods on `this`, its own fields, its parameters, and objects it creates — **not** `a.getB().getC().doD()`.

**The script** you'll use for the rest of the course:

> **Variation point** → **hide it behind an abstraction** (Polymorphism / Indirection) → if no domain class can own the abstraction, **invent one** (Pure Fabrication).

**How this bridges to GoF:** GRASP is *why* the GoF patterns exist. Facade ≈ Indirection + Low Coupling + Protected Variations. Adapter ≈ Indirection + Low Coupling. Factory ≈ Creator + Protected Variations. In the oral exam, naming the GRASP behind a pattern is literally the "how they are used" part.

## Type it — build it up

The fee problem from lesson 13: `Ticket` doesn't own the rate table and shouldn't learn it.

All the classes in this lesson go in **one file**, `GarageFee.java`, in package **`lesson14`** of your `playground` project, in this order: `FeeTable`, `SeasonRates`, `Garage`, `Ticket`, and last `public class GarageFee` with `main`. Only the class whose name matches the file name gets `public`; the others stay plain. In Eclipse: right-click package `lesson14` ▸ **New ▸ Class** ▸ `GarageFee` ▸ Finish. Eclipse opens a file with `package lesson14;` on line 1 — replace everything below that line with the classes as you build them, save (⌘S), and run `GarageFee` (right-click in the editor ▸ **Run As ▸ Java Application**).

**Step 1 — the abstraction (Pure Fabrication).** Paste this below the `package lesson14;` line:

```java
interface FeeTable {                               // invented class — not a domain concept
    long feeFor(long minutes, String carType);     // one method → a lambda can implement it
}

class SeasonRates implements FeeTable {            // one concrete table per season
    public long feeFor(long minutes, String carType) {
        long hourly = carType.equals("truck") ? 3000 : 2000;
        return Math.max(0, minutes) * hourly / 60;
    }
}
```

**Step 2 — the domain class depends on the interface, not on a table.** Add `Garage`:

```java
class Garage {
    private final FeeTable fees;                   // depends on the abstraction (Protected Variations)
    Garage(FeeTable fees) { this.fees = fees; }    // the table is handed in (Indirection)
    long feeFor(Ticket ticket) {
        return fees.feeFor(ticket.minutes(), ticket.carType());
    }
}
```

And a `Ticket` for the demo:

```java
class Ticket {
    private final long minutes;
    private final String carType;
    Ticket(long minutes, String carType) { this.minutes = minutes; this.carType = carType; }
    long minutes() { return minutes; }
    String carType() { return carType; }
}
```

**Step 3 — wire it in `main` and run.**

```java
public class GarageFee {
    public static void main(String[] args) {
        Garage garage = new Garage(new SeasonRates());
        System.out.println(garage.feeFor(new Ticket(90, "car")));    // 3000
        System.out.println(garage.feeFor(new Ticket(60, "truck")));  // 3000
    }
}
```

The file now holds `FeeTable`, `SeasonRates`, `Garage`, `Ticket` and (at the bottom) `public class GarageFee`. Run `GarageFee`. *Expected:* `3000` twice.

**Step 4 — a new season without touching `Garage`.** Add a second class in the same file:

```java
class HolidayRates implements FeeTable {
    public long feeFor(long minutes, String carType) { return 0; }   // free parking on holidays
}
```

In `main`: `new Garage(new HolidayRates())` → `0`. **`Garage` was not edited.** That's the Protected Variations payoff. Also: a lambda works too — `new Garage((mins, type) -> mins * 10)`.

**Step 5 — fix a Demeter chain.** Here's a smell:

```java
void notifyUser(Order o) { o.getCustomer().getContact().sendEmail("shipped"); }
```

The caller knows `Order` has a `Customer` which has a `Contact` which can send email — three hops of knowledge. Rewrite it as a **tell**:

```java
// in Order:
void notifyCustomer(String msg) { customer.notify(msg); }
// in Customer:
void notify(String msg) { contact.sendEmail(msg); }
// caller:
void notifyUser(Order o) { o.notifyCustomer("shipped"); }
```

Now if `Customer` changes how it stores `Contact`, nothing outside `Customer` cares.

## Exercise — build it yourself

1. **Protected Variations table** in `notes/ch14-vending-pv.md` — a **vending machine** toy. Rows: *anticipated change | point of instability | abstraction | what stays unchanged*. At least 4 rows: which snack is dispensed, prices, payment method, display/logging.
2. For each row name the GRASP rule that resolves it.
3. **Design class diagram** (`diagrams/vending-model.puml`) where all four rules from this lesson actually appear (e.g. a `PaymentMethod` interface, a `PriceTable`/`Display` Pure Fabrication). Under it, a 4-row table `class | which GRASP justifies it`.
4. **Fix a Demeter chain** in any toy code you have: rewrite `a.getB().getC().doD()` with one delegation method; 1 line on the coupling change.
5. **Bridge table** in `notes/ch14-grasp-to-gof.md` — your best guess for now:

   ```
   Pattern            | GRASP it embodies              | variation it protects
   Factory            |                                |
   Adapter            |                                |
   Composite          |                                |
   Facade             |                                |
   Chain of Resp.     |                                |
   ```

   You'll fill it properly after lesson 19.

**Rules:** in steps 1–3 no GoF pattern names (GRASP only). A class with no domain name is fine — say which Pure Fabrication it is.

## Solution — compare after you finish

| Variation | Point of instability | Shield (abstraction) | Stays unchanged |
|---|---|---|---|
| which snack is dispensed | machine choosing concrete products | `Product` interface + selection | the dispense loop |
| prices change | price lookup inside the machine | `PriceTable` (Pure Fabrication), injected | the machine, the products |
| payment method changes | payment logic inside the machine | `PaymentMethod` interface `pay(long cents) : boolean` | the machine controller |
| display/logging changes | prints spread through the machine | `Display` interface | the machine logic |

First-pass bridge table: Factory → Creator + Protected Variations → protects "which class is instantiated"; Adapter → Indirection + Low Coupling → "the foreign interface"; Composite → Polymorphism → "new element kinds / groups"; Facade → Indirection + PV → "subsystem change"; Chain of Responsibility → Indirection + Low Coupling → "which object handles the request".

**Why it works:**

- **Every row names an abstraction.** The change gets absorbed by one new class; the rest of the code is closed (OCP).
- **`Garage` taking a `FeeTable` in its constructor** is Indirection *and* Dependency Inversion — you didn't need a new word, just a new parameter.
- **`SeasonRates` is an honest Pure Fabrication**: no domain concept called a fee table exists; you invented it so `Garage` and `Ticket` stay focused on parking.
- **The Demeter fix** removed knowledge: `notifyUser` no longer knows about `Contact`. Short chains = fewer things to change.

## Check yourself

1. Which GRASP justifies inventing a `DocumentRepository` class that appears nowhere in the requirements?
2. "The View must be either Swing or console." Which GRASP is *directly* about that, and what do you build?

**Key:** 1. Pure Fabrication. 2. Protected Variations (with Polymorphism + Indirection): one `View` interface that both implement, so the layers depend on the abstraction only.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Apply Polymorphism, Pure Fabrication, Indirection and Protected Variations to a design.
- Run the script: variation point → abstraction → invent a class only if needed.
- Replace an `a.getB().getC()` chain with delegation.
- Connect each GoF pattern to the GRASP principle behind it.

**Next:** `lessons/15-gof-and-factory.md` — the GoF catalogue and your first creational pattern.
