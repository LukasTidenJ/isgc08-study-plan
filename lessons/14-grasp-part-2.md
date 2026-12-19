# 14 — GRASP part 2

**Goal:** Use Polymorphism, Pure Fabrication, Indirection and Protected Variations to fix the cases the first five rules couldn't, and see the bridge to the GoF patterns.

**Before this:** `lessons/13-grasp-part-1.md`, Larman excerpt (the "more GRASP" section).

**Time:** 40–55 min.

---

> **Start in 2 minutes:** Open the same GRASP excerpt at the heading for **Polymorphism** — read its first paragraph only, then come back.

## The idea

| GRASP | The question | The rule | Example |
|---|---|---|---|
| **Polymorphism** | how do I handle *type variation* in behaviour? | assign the behaviour to the types that implement it; the client calls the same method on the interface — no `if`/`switch` on type | `shape.area()`, `rule.tax(net)` |
| **Pure Fabrication** | to whom do I give a responsibility when no domain class fits? | **invent** a convenience class that isn't a domain concept (`Repository`, `SaveService`, `Logger`, `TaxTable`) — keeps domain classes cohesive and coupling low | `FileDocumentStore` |
| **Indirection** | how do I avoid direct coupling between two things? | put an **intermediary** between them and talk through it | boundary interface between layers; a Facade |
| **Protected Variations** | how do I keep this design stable when a requirement varies? | find the point of **instability** and shield it behind an **interface** / polymorphism | "the view may change" → `View` interface; "new shapes later" → element interface |

Plus two guidelines that apply to everything: **Low Coupling** and **High Cohesion** (the evaluators), and **Don't talk to strangers** (a method should only call methods on `this`, its own fields, its parameters, and objects it creates — not `a.getB().getC().doD()`).

**The script you'll use for the rest of the course:**

> **Variation point** → **hide it behind an abstraction** (Polymorphism/Indirection) → if there's no natural domain class to own it, **invent one** (Pure Fabrication).

**The bridge to GoF:** GRASP is *why* the GoF patterns exist. Facade = Indirection + Low Coupling + Protected Variations. Adapter = Indirection + Low Coupling. Factory = Creator + Protected Variations. When you give an oral-exam answer, naming the GRASP principle behind a pattern is exactly the "how they are used" part of learning outcome 1.

## Type it

Return to the **parking garage** fee problem from lesson 13: `Ticket` doesn't own the rate table, and `Garage` shouldn't absorb everything. Apply the script:

```java
interface FeeTable {                  // variation point: fees change per season/garage
    long feeFor(long minutes, String carType);
}

class Garage {
    private final FeeTable fees;      // depends on the abstraction, not a concrete table
    Garage(FeeTable fees) { this.fees = fees; }
    long feeFor(Ticket ticket) {
        return fees.feeFor(ticket.minutes(), ticket.carType());
    }
}
```

Read what happened: `FeeTable` is a **Pure Fabrication** (no domain thing called "fee table"); `Garage` depends on the interface (**Protected Variations**); `Garage` receives the table rather than constructing it (**Indirection**, low coupling); a new season's prices = a new class implementing `FeeTable`, with `Garage` untouched.

## Exercise — build it yourself

Apply all four rules to a **vending machine** toy.

1. List the **variation points** in `notes/vending-pv.md`: one row each — *anticipated change | point of instability | abstraction that shields it | what stays unchanged*. At least 4 rows (snack selection, price changes, payment method, display or logging).
2. For each, name the GRASP rule that resolves it (Polymorphism / Pure Fabrication / Indirection / Protected Variations).
3. Sketch a design class diagram (classes, types, full signatures, multiplicities) where every one of the four GRASP rules is actually used. In a table under it: `class | role | which GRASP justifies it`.
4. Find and fix one **law-of-Demeter** chain in any toy code you have: `a.getB().getC().doD()` → rewrite with a delegation method; write one sentence on the coupling change.
5. Fill your `notes/ch14-grasp-to-gof.md` bridge table (your best guess now):
   `Pattern | which GRASP it embodies | which variation it protects` — rows Factory, Adapter, Composite, Facade, Chain of Responsibility. You'll revisit it in lesson 19.

**Rules:** no GoF pattern names in steps 1–3 (you're using GRASP only). A class with no domain name needs a sentence saying which Pure Fabrication it is.

## Solution — compare after you finish

| Variation | Point of instability | Shield | Stays unchanged |
|---|---|---|---|
| Snack selection changes | `VendingMachine` choosing concrete products | `Product` interface + a `Supplier`/selection map (Polymorphism) | the dispense loop, the facade |
| Prices change | price lookup inside the machine | `PriceTable` (Pure Fabrication) injected (Indirection) | the machine, the products |
| Payment method changes | payment logic inside the button handler | `PaymentMethod` interface (`pay(cents) : boolean`) | the machine controller |
| Display/logging changes | prints spread across the machine | `Display` interface | the machine logic |

Bridge table (first pass): Factory → Creator + Protected Variations → protects "which class is instantiated"; Adapter → Indirection + Low Coupling → protects "the foreign interface"; Composite → Polymorphism → protects "new element kinds / groups"; Facade → Indirection + PV → protects "subsystem change"; Chain of Responsibility → Indirection → protects "which object handles the request".

**Why it works:**

- **Every row names an abstraction** — that's Protected Variations: the change is absorbed by one new class, the rest of the design is closed (`open for extension, closed for modification`).
- **`VendingMachine` depending on `PaymentMethod`** instead of on concrete payment classes is also Polymorphism and Low Coupling — one mechanism, three GRASP names.
- **`PriceTable` is honest Pure Fabrication**: no domain concept called a price table existed — you invented it to keep `VendingMachine` and `Product` focused.
- **The Demeter fix** removes a chain of three knowledge objects: `a` no longer needs to know that `B` has a `C`. That's indirection by delegation (a "tell, don't ask" move).

## Check yourself

1. Which GRASP would justify inventing a `DocumentRepository` class that appears nowhere in the requirements?
2. "I need the View to be either Swing or console" — which GRASP rule is *directly* about this, and what do you build?

**Key:** 1. Pure Fabrication — invented class to keep domain classes cohesive and coupling low. 2. Protected Variations (with Polymorphism + Indirection): a `View` interface that both implementations realise, so the layers depend on the abstraction only.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Apply Polymorphism, Pure Fabrication, Indirection and Protected Variations to a design.
- Run the script: variation point → abstraction → invent a class only if needed.
- Replace an `a.getB().getC()` chain with delegation.
- Connect each GoF pattern to the GRASP principle behind it.

**Next:** `lessons/15-gof-and-factory.md` — the GoF catalogue and your first creational pattern.
