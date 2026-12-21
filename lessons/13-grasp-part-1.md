# 13 — GRASP part 1

**Goal:** Assign responsibilities with the five basic GRASP rules: Information Expert, Creator, Controller, Low Coupling, High Cohesion.

**Before this:** `lessons/12-design-principles-and-reading-patterns.md`, the Larman GRASP excerpt (Canvas `Filer`).

**Time:** 40–55 min.

---

> **Start in 2 minutes:** Open the Larman GRASP excerpt in Canvas (`Filer`) and find the heading for **Information Expert** — read its first paragraph only.

## The idea

A **responsibility** is a job a class has: knowing something, doing something, deciding something, creating something. Drawing a class diagram is mostly making one decision over and over:

> **Which class should get this responsibility?**

**GRASP** (*General Responsibility Assignment Software Patterns*) is nine rules of thumb for answering that. This lesson takes the five basic ones — one line each:

| GRASP | Ask yourself | The rule | Watch out |
|---|---|---|---|
| **Information Expert** | where should this *operation* go? | give it to the class that **has the information needed** to do it | the literal expert can be unfocused, or create coupling → then delegate or invent a class |
| **Creator** | who creates a new `A`? | assign it to `B` if `B` **contains** `A`, **aggregates** `A`, **records** `A`, **closely uses** `A`, or **has the data to initialise** `A` — in that order | not for polymorphic families (lesson 15) |
| **Controller** | who receives a **system event**? | a class that represents the whole **system** or a **use-case handler**, not a UI widget | beware the bloated controller (30 methods) |
| **Low Coupling** | how do we limit the blast radius of change? | assign responsibilities so dependencies are few and point at stable things | an *evaluation* rule, not a goal in itself: indirection costs too |
| **High Cohesion** | how do we keep classes focused? | one coherent job per class; easy to explain | splitting into 40 atomic classes is also bad |

**The important bit:** Expert and Creator give the *default* assignment. Low Coupling and High Cohesion are how you *check* whether the default was wrong. Controller keeps event handling out of the buttons.

**Controller ≠ MVC's Controller.** The GRASP Controller is the answer to "who receives this system event?" — usually a class in the controller *layer* (e.g. `DocumentController` or a `SaveUseCase`). The MVC "Controller" is an architectural layer. One is a rule about responsibility, the other is a place in the architecture; they usually coincide in the labs.

**A practical loop** — for each operation, ask:

1. *Who has the data?* → that's the **Expert** candidate.
2. *Does that overload the class or add a new dependency?* → check **Cohesion** and **Coupling**.
3. *Something being made?* → run the **Creator** checklist in order.
4. *Something arriving from the user?* → **Controller**, not the widget.

## Type it — build it up

A **parking garage** toy. No code — this is a paper/notes exercise with a small diagram at the end. Work in `notes/grasp-garage.md`.

**Step 1 — the classes.** Copy this little table of candidates:

| Class | Knows about |
|---|---|
| `Garage` | its `Level`s |
| `Level` | its `Spot`s |
| `Spot` | `isFree`, maybe which `Car` |
| `Ticket` | `entryTime`, `carType` |
| `Car` | `registrationNumber`, `type` |

**Step 2 — fill the Expert column.** For each operation, write the class that has the data:

| Operation | Expert candidate | Why |
|---|---|---|
| `spot.isFree()` | `Spot` | it holds the flag |
| `garage.isFull()` | `Garage` (or each `Level` asked) | it has the counts |
| `level.freeSpots()` | `Level` | it holds its spots |
| `ticket.minutesParked(now)` | `Ticket` | it holds `entryTime` |
| `garage.feeFor(ticket)` | **no natural expert** — see below | |
| `car.fee(ticket)`? | nobody | |

**Step 3 — notice the operation with no home.** The fee needs a *rate table* (prices per hour per car type, different each season) — and no domain class owns that. Do **not** shove it into `Ticket`: the ticket would suddenly know pricing. Write the note "pricing table belongs to a separate thing — lesson 14 names the rule". This tension is the lesson.

**Step 4 — Creator, in order.** Who creates a `Ticket` when a car enters? Walk the checklist out loud:
- contains? `Garage` contains its levels — `Level` contains spots, not tickets.
- records? `Garage` records the ticket → **`Garage`** (or the `Entry` controller).
Write the line: *`Garage` creates `Ticket` because it records it and has the data (entry time, car).*

**Step 5 — Controller.** The system event "car arrives at the barrier" should not be received by the `JButton`. Write down the receiver: an `EntryGateController` (or `Garage` as the system class), which then asks `Garage` → creates `Ticket`.

**Step 6 — draw it.** Put a 4-class class diagram in `diagrams/garage-model.puml` (fill the multiplicities yourself):

```plantuml
@startuml
class Garage {
  - name : String
  + isFull() : boolean
  + enter(car : Car, at : LocalDateTime) : Ticket
}
class Level {
  - number : int
  + freeSpots() : int
}
class Spot {
  - free : boolean
  + isFree() : boolean
}
class Ticket {
  - entryTime : LocalDateTime
  - carType : String
  + minutesParked(now : LocalDateTime) : long
}
Garage "1" o-- "1..*" Level : has >
Level "1" o-- "0..*" Spot : has >
@enduml
```

![Class diagram — GRASP part 1 (1)](../diagrams/lesson-13-grasp-part-1-1.svg)

Render it (`java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/garage-model.puml"`) and look at the `.svg`.

## Exercise — build it yourself

A **hotel booking** toy — same procedure as above, on paper (`notes/hotel-table.md`).

1. Classes: `Hotel`, `Room`, `Booking`, `Guest`, `RoomType`.
2. Table `operation | owner class | which GRASP | one-sentence justification` for: `book(guest, room, nights)`, `cancel(booking)`, `totalFor(booking)`, `isAvailable(room, date)`, `nightlyPrice(room)`.
3. For each row name the GRASP that decided (Expert / Creator / Controller).
4. Mark the operations where the information is split across classes and say what you'd do instead of cramming it into one class.
5. Draw a design class diagram of the 5 classes (typed attributes, ≥5 full signatures, multiplicities). Embed with a caption.
6. Name one **system event** (e.g. "guest checks in"), say which class receives it (GRASP Controller) and what it delegates to.

**Rules:** every operation gets a named GRASP criterion. No "the UI does it". No silent switching of owner mid-operation.

## Solution — compare after you finish

| Operation | Owner | GRASP | Why |
|---|---|---|---|
| `book(guest, room, nights)` | `Hotel` (or a `BookingService`) | Creator + Controller | hotel records bookings and has the data; the event comes from the system, not a widget |
| `cancel(booking)` | `Booking` | Information Expert | the booking holds its own status |
| `totalFor(booking)` | `Booking` | Expert (delegating to `RoomType`) | has `nights` and the room |
| `isAvailable(room, date)` | `Room` | Expert | room knows its bookings |
| `nightlyPrice(room)` | `Room` → `RoomType` | Expert + delegation | price belongs to the type, not the individual room |

**Why it works:**

- **`Hotel` creates `Booking`** because it records bookings and has guest/room/nights — Creator. And it is the system class the UI's event reaches first — Controller.
- **`Booking` asks `RoomType` for the price** instead of copying the price into every booking — Expert at the narrowest class, plus one-hop delegation.
- **`totalFor` on `Booking`** has `nights` (own data) and asks `room.nightlyPrice()` — one hop, not three.
- **The split-information rows** are where you'd invent a helper class (a Pure Fabrication — next lesson) rather than force everything into one class.

## Check yourself

1. A user clicks "Book room". Which class should *receive* that system event under GRASP Controller?
2. Name three Creator criteria, in order.

**Key:** 1. A class representing the system / the use case (hotel/booking controller or service) — not the `JButton`. 2. `B` contains, aggregates or records `A` (then: closely uses `A`; has the initialisation data).

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Assign responsibilities with Information Expert, Creator and Controller.
- Evaluate two candidate assignments with Low Coupling and High Cohesion.
- Tell a GRASP Controller class from MVC's Controller layer.
- Defend every method in a class diagram with a named GRASP criterion.

**Next:** `lessons/14-grasp-part-2.md` — the four rules that fix the awkward cases.
