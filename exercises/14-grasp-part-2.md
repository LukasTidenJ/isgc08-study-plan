# 14 — Extra exercises

**Allowed concepts:** lessons 00–14 — GRASP part 2: Polymorphism, Pure Fabrication, Indirection, Protected Variations, Don't talk to strangers, and the GRASP→GoF bridge (no GoF implementations yet).

## Exercise 1 — Four variations, four shields

**Goal:** A Protected Variations table for a small web shop.

**Build:**
1. In `notes/ex14-pv.md`, table: *anticipated change | point of instability | abstraction/interface | what stays unchanged*.
2. Fill at least 5 rows: currency, shipping carrier, discount rules, payment provider, receipt format (HTML/email/print), logging.
3. For each, name which GRASP resolves it (Polymorphism / Pure Fabrication / Indirection / Protected Variations).

**Rules:** every row must name an abstraction, not a class to change.

## Exercise 2 — Pure Fabrication: is it one?

**Goal:** Tell domain concepts from invented ones.

**Build:**
1. Classify each as domain or Pure Fabrication, and justify in 4 words: `Customer`, `Order`, `OrderRepository`, `PasswordHasher`, `Invoice`, `PdfGenerator`, `Cart`, `EmailSender`, `DiscountRule`, `AuditLog`.
2. Pick two Pure Fabrications and say which domain class they keep free of unrelated knowledge.

**Rules:** no GoF patterns by name yet.

## Exercise 3 — Fix four Law-of-Demeter chains

**Goal:** Rewrite `a.getB().getC().doD()` style chains with delegation.

**Build:**
1. Rewrite each with one-line delegation and a `tell, don't ask` message, then say what dependency disappears:
   (a) `order.getCustomer().getAddress().getCity()`
   (b) `invoice.getLines().get(i).getProduct().getPrice()`
   (c) `document.getEditor().getTextArea().setEditable(false)`
   (d) `machine.getState().getDisplay().show("sold out")`
2. Each answer: the new calls, then 1 sentence on the coupling removed.
3. Do not just add getters on every layer — think about who should *do* the work.

**Rules:** each answer ≤3 lines; at least two must use "tell" (method on the middle object does the work).

## Solutions

### Exercise 1

| Change | Point of instability | Shield | Unchanged |
|---|---|---|---|
| new currency | price formatting/lookup | `MoneyFormatter` interface (Pure Fabrication) | Order, Cart |
| new carrier | shipping cost/shipment | `ShippingCarrier` interface (Polymorphism) | Checkout |
| new discount campaign | where discounts are computed | `DiscountRule` interface injected into pricing (Indirection/PV) | Order |
| new payment provider | provider API | `PaymentGateway` interface (Adapter later) | Checkout |
| receipt format | rendering | `ReceiptRenderer` interface | Order/Invoice |
| logging target | `System.out` calls | `Logger` interface (Pure Fabrication) | everything else |

**Why it works:** each row is a Protected Variation: find the thing expected to vary, wrap it in an abstraction, inject it. If no domain class owns it naturally (a formatter, a logger, a gateway), it's a Pure Fabrication.

### Exercise 2

| Class | Kind | Why |
|---|---|---|
| `Customer`, `Order`, `Invoice`, `Cart` | domain | problem concepts users talk about |
| `OrderRepository` | Pure Fabrication | persistence isn't a business concept; keeps `Order` free of SQL |
| `PasswordHasher` | Pure Fabrication | crypographic detail, not domain |
| `PdfGenerator`, `EmailSender`, `AuditLog` | Pure Fabrication | formatting/transport/logging |
| `DiscountRule` | borderline | policy is domain-ish but usually a pluggable Fabrication |

**Why it works:** Pure Fabrication keeps the domain classes cohesive by giving "non-business" responsibilities (persistence, formatting, communication) to invented classes. Naming them as inventions is the point of the pattern, not an apology.

### Exercise 3

| Chain | Rewrite | Coupling removed |
|---|---|---|
| (a) | `order.customerCity()` (order delegates to its customer; customer delegates to address) | Order no longer needs to know Customer has Address has City |
| (b) | `invoice.productPrice(line)` or `invoice.linePrice(i)` | Invoice doesn't reach through `Line` into `Product` |
| (c) | `document.setReadOnly(true)` (editor/textarea react inside) | Controller/Document don't know the widget hierarchy |
| (d) | `machine.showMessage("sold out")` | everyone outside doesn't know Machine has State has Display |

**Why it works:** each rewrite removes a link the caller had to know about, decreases dependency count and lets the middle object change its internals (e.g. `Address` field added) without breaking callers.
