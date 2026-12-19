# 13 — GRASP part 1

**Goal:** Assign responsibilities with the five basic GRASP rules: Information Expert, Creator, Controller, Low Coupling, High Cohesion.

**Before this:** `lessons/12-design-principles-and-reading-patterns.md`, the Larman GRASP excerpt (Canvas `Filer`).

**Time:** 40–55 min.

---

> **Start in 2 minutes:** Open the Larman GRASP excerpt in Canvas (`Filer`) and find the heading for **Information Expert** — read its first paragraph only.

## The idea

**GRASP** = *General Responsibility Assignment Software Patterns*. The question is always: **which class should get this responsibility?**

| GRASP | The question | The rule | Watch out |
|---|---|---|---|
| **Information Expert** | where should this *operation* go? | put it in the class that **has the information needed to do it** | the literal expert may be an unfocused class or create coupling → then delegate or invent a class |
| **Creator** | who creates a new `A`? | assign `B` the job if `B` **contains** `A` (composition), **aggregates** `A`, **records** `A`, **closely uses** `A`, or **has the initialisation data** (in that preference order) | not a factory for polymorphic families (lesson 15) |
| **Controller** | who receives a **system event**? | a class representing the **system** or a **use-case handler** — not the UI widget | watch the bloated controller (a 30-method class) |
| **Low Coupling** | how do we limit the effect of change? | assign responsibilities so dependencies are minimal and attached to stable things | not an end in itself — indirection for a dependency you'll never change is waste |
| **High Cohesion** | how do we keep classes focused? | one coherent job per class; easy to understand, not a god class | splitting into 40 tiny classes is also bad |

These are not five patterns you "apply" once — they are the five questions you ask while drawing every class diagram. **Information Expert** and **Creator** give the default assignment; **Low Coupling/High Cohesion** are the tests that tell you when the default is wrong; **Controller** is the rule that keeps BPMN-style use-case handling out of buttons.

**Controller vs MVC Controller:** the GRASP Controller is a *class that receives system events* and delegates the work — in your MVC labs it usually lives in the controller layer (e.g. `DocumentController` or a class that handles the `save` use case). The MVC "C" is an architectural layer; the GRASP Controller is a responsibility-assignment answer about "who answers when this event arrives".

## Type it

A **parking garage** toy: `Garage`, `Level`, `Spot`, `Car`, `Ticket`.

- `garage.isFull()` → **Information Expert** says `Garage` (it holds levels/spots), or `Level` per level... choose the class that has the data.
- `spot.isFree()` → `Spot` has the state.
- `garage.feeFor(ticket)` → the fee depends on a rate table the `Ticket` doesn't have. Information expert is **not obvious**; don't force it into `Ticket` — put the rate table in its own class (a **Pure Fabrication**, lesson 14).
- Creating a `Ticket` when a car enters → **Creator**: the `Level` or `Garage` that records the entry or has the data (`entryTime`, `spot`); the UI (a button handler) must **not** do it.

## Exercise — build it yourself

Write the responsibility table for a **hotel booking** toy.

1. Classes: `Hotel`, `Room`, `Booking`, `Guest`, `RoomType`.
2. For each operation, decide the owner class and name the GRASP criterion: `book(guest, room, nights)`, `cancel(booking)`, `totalFor(booking)`, `isAvailable(room, date)`, `nightlyPrice(room)`.
3. Put it in `notes/hotel-table.md`: `operation | owner class | which GRASP | one-sentence justification`.
4. Draw a design class diagram with the 5 classes, multiplicities, typed attributes and signatures (use the lesson 04 standard).
5. Mark the 3 operations where the information is split across classes and say what you'd do rather than cramming them into one class.
6. Describe one "system event" for this hotel (e.g. "guest checks in") and say which class receives it (GRASP Controller) and which class it delegates to.

**Rules:** every operation gets a named GRASP criterion. No "the UI does it". No silent switching of owner mid-operation.

## Solution — compare after you finish

| Operation | Owner | GRASP | Why |
|---|---|---|---|
| `book(guest, room, nights)` | `Hotel` (or a `BookingService` — see below) | Creator + Controller | the hotel records bookings and has the data; the event comes from the system, not a widget |
| `cancel(booking)` | `Booking` (sets its status) | Information Expert | the booking holds its own status |
| `totalFor(booking)` | `Booking` (or `RoomType` × nights) | Information Expert | `Booking` has nights + room |
| `isAvailable(room, date)` | `Room` | Information Expert | `Room` knows its own bookings |
| `nightlyPrice(room)` | `Room` → its `RoomType` | Expert + delegation | price belongs to the type, not the individual room |

**Why it works:**

- **`Hotel` creates the `Booking`** because it records bookings and has the guest/room/nights — Creator. It fits the MVC Controller role too: the reception UI calls `Hotel`, not the other way around.
- **`Booking` asks `RoomType` for the price** instead of copying the price into every booking (Expert in the narrow class + delegation). Earlier you'd duplicate price data.
- **`totalFor` in `Booking`** needs `nights` (own data) and `room.nightlyPrice()` — a one-hop delegation; don't make the UI compute the total.
- **`isAvailable` on `Room`** prevents `Hotel` from reaching into bookings: the hotel asks the room.
- **The split-information ops (fee/price/total)** are where you'd consider a Pure Fabrication (`PricingService`) rather than forcing everything into one class — the hotel table works because price is in `RoomType`; the parking fee table has no natural domain owner.

## Check yourself

1. A user clicks "Book room" in a Swing window — which class should *receive* that system event, using GRASP Controller?
2. `Creator` criteria: `B` should create `A` if… name three, in order.

**Key:** 1. A class representing the system / the use case (a hotel/booking controller or service), not the `JButton`. 2. `B` contains, aggregates or records `A` (then: closely uses it; has the initialisation data).

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Assign responsibilities with Information Expert, Creator and Controller.
- Evaluate two candidate assignments with Low Coupling and High Cohesion.
- Tell a GRASP Controller class from MVC's Controller layer.
- Defend every method in a class diagram with a named GRASP criterion.

**Next:** `lessons/14-grasp-part-2.md` — the four rules that fix the awkward cases.
