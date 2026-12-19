# 13 — Extra exercises

**Allowed concepts:** lessons 00–13 — GRASP part 1: Information Expert, Creator, Controller, Low Coupling, High Cohesion, plus class diagrams with signatures and multiplicities.

## Exercise 1 — Expert assignments in a library

**Goal:** Place eight operations on the class that has the information.

**Build:**
1. Classes: `Library`, `Book` (title, isbn), `Copy` (barcode, loaned), `Loan` (dueDate), `Member` (name, fines).
2. For each operation name the Expert class and one sentence of justification: `isAvailable(copy)`, `isOverdue(loan)`, `fineFor(loan)`, `borrow(copy, member)`, `hasUnpaidFines(member)`, `search(title)`, `registerReturn(copy)`, `daysUntilDue(loan)`.
3. Mark any operation where Information Expert gives a poor class (e.g. fine needs a rate table) and write what you'd do instead **without naming a GoF pattern**.

**Rules:** table in `notes/ex13-expert.md`, one column per operation.

## Exercise 2 — Creator and Controller together

**Goal:** A tiny design where creation and system-event receipt follow GRASP.

**Build:**
1. Toy: **bookshop order** — customer places an order of book copies; a `ShopController` receives "add item" and "submit order".
2. Decide: which class creates `OrderLine`? which receives the system event "submit order"? which creates `Order`? Apply the Creator criteria **in order** and write which one decided.
3. Draw a design class diagram with those classes, multiplicities, 6+ full signatures.
4. Draw a 4-lifeline design sequence diagram: `:JFrame`(UI) → `:ShopController` → `:Shop` → `:Order` for "add item". One boundary class per layer crossing.

**Rules:** the UI never `new`s `Order`/`OrderLine`. Justify each creation with a Creator criterion.

## Exercise 3 — Evaluate two designs with Low Coupling & High Cohesion

**Goal:** Compare two candidate assignments and choose with reasons.

**Build:**
1. Two designs of `total()` for an order: (A) `Order.total()` loops its lines; (B) `PricingService.total(order)` reads `order.lines()` and each line's price/qty.
2. For each, list dependencies created and the class's responsibilities.
3. Choose the one with better cohesion/coupling and say for **which variation** each is better (e.g. discounts that change by customer type and campaign → which design?).

**Rules:** 2-line verdict + one sentence on the loser's cost.

## Solutions

### Exercise 1

| Operation | Expert | Why |
|---|---|---|
| `isAvailable(copy)` | `Copy` | copy knows its own `loaned` state |
| `isOverdue(loan)` | `Loan` | loan holds `dueDate` |
| `fineFor(loan)` | *not natural* — rate table missing | leave `Loan` out of it; compute in a separate fine/pricing class (Pure Fabrication, lesson 14) |
| `borrow(copy, member)` | `Library` or `Loan`-creating controller | needs copy state + member |
| `hasUnpaidFines(member)` | `Member` | member holds their fines |
| `search(title)` | `Library` | holds the catalogue |
| `registerReturn(copy)` | `Library` (delegates to `Copy`) | needs to find the open loan |
| `daysUntilDue(loan)` | `Loan` | has `dueDate` |

**Why it works:** Expert is about *where the data is*, so the small, local operations sit on the object that owns the state. The fine operation shows the limit: when the information lives in a table that is not a domain object, don't stuff it into `Loan` — that's where lesson 14's Pure Fabrication comes in.

### Exercise 2

![Class diagram — Extra exercises (1)](../diagrams/ex-13-grasp-part-1-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class ShopController {
  + addItem(orderId : long, isbn : String, qty : int) : void
  + submitOrder(orderId : long) : boolean
}
class Shop {
  - orders : List<Order>
  + createOrder(customer : String) : Order
  + order(id : long) : Order
}
class Order {
  - customer : String
  - lines : List<OrderLine>
  + addLine(l : OrderLine) : void
}
class OrderLine {
  - isbn : String
  - qty : int
  + subtotal() : long
}
ShopController --> Shop : delegates >
Shop "1" *-- "0..*" Order : holds >
Order "1" *-- "1..*" OrderLine : contains >
@enduml
```

</details>

**Why it works:** `ShopController` (GRASP Controller) receives the system event from the UI; `Order.addLine` / `Shop.createOrder` are **Creators**: `Order` contains `OrderLine`s and has the line data; `Shop` records orders. The UI only sends `addItem(...)`/`submitOrder(...)` to the controller.

### Exercise 3

- **A (`Order.total()`)** keeps `Order` cohesive (it's all about order state) and has no new dependency; every line item calculation is done by `OrderLine.subtotal()`.
- **B (`PricingService`)** is better if pricing rules vary a lot (customer type, campaign) — you keep campaign data out of `Order`. Coupling increases if `PricingService` reads all of Order's internal data.
- Verdict: default to A (Expert); move to B when the pricing rule becomes a separate, changing concern.

**Why it works:** Low Coupling and High Cohesion are *evaluation* criteria — they don't give one answer, they make you name which design pays which cost. The answer also names the variation that would flip the decision.
