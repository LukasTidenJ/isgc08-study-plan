# Chapter 13 — GRASP part 1

**Part:** Design · **Est. time:** 2.5 h · **Course link:** Genomgång 4 — GRASP (Larman särtryck on Canvas `Filer`)

## Goals

- Explain what GRASP is (General Responsibility Assignment Software Patterns): *who should get this responsibility?* — the five basic ones from memory with their criteria.
- **Information Expert** (assign to the class with the info needed) — the workhorse.
- **Creator** (who creates `X`?) — the `new` placement rule, and how it differs from Factory (Ch. 15).
- **Controller** (which class receives an input system event?) — and how it maps to the MVC Controller you built in Ch. 11.
- **Low Coupling** and **High Cohesion** as *evaluative* principles you use to compare candidate assignments.
- Apply them to a toy domain and justify each assignment in one sentence.

## Reading

- Larman, *Applying UML and Patterns* — the GRASP chapters of the särtryck on Canvas. Read the five patterns listed above first (save the "more GRASP" ones for Ch. 14). 60 min. Take notes as: pattern → one-sentence rule → example from the text → what it costs/risks.
- Genomgång 4 screencast. 25 min.
- Skim the chapter's tie to MVC: the *Controller* GRASP is *not* identical to MVC's Controller — write down the difference from the text.

## Cheat sheet

**GRASP = nine "who gets this responsibility" rules of thumb.** Responsibilities = the *obligations* of an object (knowing something, doing something, deciding, creating). The nine (five basic + four advanced, advanced in Ch. 14):

| GRASP | Assignment question | Rule | Trade-off / risk |
|---|---|---|---|
| **Information Expert** | Where should this *operation* live? | Put it on the class that has the **information needed to do it**. | keeps cohesion up; but too literal → poor cohesion, low coupling may suffer, and you can't always put the rule in the domain object (persistence / UI) |
| **Creator** | Who creates a new instance of `A`? | Give `B` the job if `B` **contains/owns** `A` (composition), **aggregates** `A`, **records** `A`, **closely uses** `A` at creation, or **has the initialization data** for `A` (in that order of preference). | keeps coupling low + keeps creator/holder consistent; not a factory for polymorphic families (that's Ch. 15) |
| **Controller** | Which class should receive a *system event*? | A class representing the **system** or a **use case** coordinator (e.g. `Controller`, a use-case handler) — not usually a UI widget. | de-couples UI from logic; beware the **bloated controller** ("god class") → then use use-case handlers |
| **Low Coupling** | How do we reduce the impact of change? | Assign responsibilities so unnecessary dependencies are minimised; evaluate candidate designs: fewer/looser dependencies → better. | "Low coupling is a **means**, not an end**: don't add indirection just to reduce a dependency you'll never change; coupling to a stable/abstract thing is acceptable." |
| **High Cohesion** | How do we keep classes focused? | Assign responsibilities so **each class does one coherent thing, is easy to understand, and isn't a god-class**. | the complement of Low Coupling; good decomposition raises cohesion; splitting into 40 atomic classes is over-design. |

**Use the criteria like this**

- New requirement/operation: ask *who has the data?* (Expert). Then *did that make the class unfocused?* (Cohesion) and *did that create a new dependency?* (Coupling). If yes, consider *delegation* or a *Pure Fabrication* (Ch. 14).
- New object creation: ask *creator* questions in order. **Creator ≠ "new it in the constructor of the same class"**: usually the owner/creator is another class.
- New system event (user presses Save / deposits money): ask *which class should receive the input event?* → a Controller (a use-case/system class), not the `JButton` and not a `JLabel`.

**One-line examples** (toy): a `Board` containing `Cell`s — `board.cellAt(x,y)` (Expert), `Board` creates its cells at construction (Creator: contains). A `Cart` creates `CartLine`? or a `CartLine` needs the `Product` (initialization data) → `Cart.addProduct(product, qty)` creates the line (contains + has data). A `Library` system event "borrow book" is received by a `BorrowController`, not by the `LoanWindow`.

**GRASP vs GoF**: GRASP = *heuristics for assigning responsibilities* (foundational, always applicable); GoF = *named structural solutions* (specific problems). GRASP helps you decide where the GoF pattern participants' responsibilities live while you design the classes; GoF patterns often **satisfy** GRASP (Facade = Indirection + Low Coupling, Factory = Creator + Protected Variations).

## Exercises

**13.1 — Five rules by heart.** From memory: name all 5 GRASP patterns of this chapter, write each rule, and give a 1-class/short scenario example of each. Then verify against the särtryck. Deliverable: `notes/ch13-recall.md`.

**13.2 — Info Expert in a toy domain.** Domain: a **parking garage** (Garage, Level, ParkingSpot, Car, Ticket). Place these operations using Information Expert and name the class + who calls it: `totalIncomeToday()`, `isFull()`, `durationOf(ticket)`, `feeFor(ticket)` (needs a `Rate` table), `assignSpot()`. Where does Expert *not* obviously work (fee needs a table that isn't in Ticket)? Write what you'd do instead — don't invent a pattern name yet, just state the tension.

**13.3 — Creator question order.** Apply the Creator criteria in order to: `Order.createLine(product, qty)`, `Board` creating `BoardCell`, `Document` creating its `Paragraph`s, `WidgetPanel` creating `JButton`s, `LoadService` creating `User` objects from a file. For each: cite which criterion ranks highest and why the first criterion (composition/owns) might veto the tempting alternative. Make the preference order explicit.

**13.4 — Controller: input vs system.** In a toy **library** app with use cases "Borrow book", "Return book", "Pay fine": propose the controllers for each event — write down what class receives the event from the UI and what it delegates to. Then explain: what is the difference between the **GRASP Controller** class and MVC's **Controller** layer? (Both may be named Controller; say exactly how they relate in the course's architecture and which layer the GRASP Controller class lives in.)

**13.5 — Two candidate assignments, evaluated.** In the parking garage toy, `garage.summary()` could (A) loop levels/spots itself (Expert in Garage), or (B) be delegated: `Garage` asks each `Level.summary()` which asks each `Level`... (Multi-Expert). Write both designs' dependency lists; decide with *Low Coupling* + *High Cohesion*; state one risk of (B) (what about `garage.totalArea()`?).

**13.6 — Bloat sniffing.** Write a 6-method list for a `BorrowController` handling "Borrow", "Return", "Pay fine", "Search", "Add book", "Register member". Which cohesion problem will appear first? Name one refactor that restores cohesion while keeping one Controller boundary class per layer (hint: the boundary class can *delegate*, it doesn't have to *do*).

**13.7 — Blank-page design then compare.** Re-read the parking garage or use the **café order** toy from Ch. 4: no reference open. Produce a design class diagram (classes, typed attributes, 8–10 full signatures, multiplicities) in which **every** method assignment can be defended by naming a GRASP criterion. Under the diagram add a table: class | method/attribute | GRASP justification. Render, embed. Then list two methods where you couldn't defend the assignment and what data you'd need to move.

**13.8 — Which GRASP does MVC already satisfy?** For a scenario in `Example_MVC_Skier_GUI` (or your Ch. 11 toy), locate the GRASP decisions baked into it: who is Expert for what, who is the Creator, who receives the event. Write one sentence per GRASP name, citing a real class name.

## Done when

- [ ] I wrote all five rules (and their trade-offs) from memory before checking.
- [ ] I placed the parking-garage operations using Expert and justified any that didn't fit gracefully.
- [ ] I applied Creator's criteria **in preference order**, not just "whatever has the data".
- [ ] I can distinguish a GRASP Controller class from MVC's Controller layer and say where each lives.
- [ ] I justified every method in one class diagram with a named GRASP criterion.
- [ ] My diagram uses types/signatures/multiplicities (earlier standards still apply).
