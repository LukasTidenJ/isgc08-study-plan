# 05 — Sequence diagrams

**Goal:** Draw a sequence diagram step by step: two participants, one arrow, then answers, then an `alt` fork. Then learn the difference between analysis and design versions.

**Before this:** lessons 00–04. You can build a class diagram box by box.

**Time:** 50–70 min.

---

> **Start in 2 minutes:** Create `diagrams/practice-sequence.puml` containing `@startuml`, `Alice -> Bob : hi`, `@enduml` and render it. Two columns and one arrow = the whole diagram type in miniature.

## The idea

A **sequence diagram** answers: *who sends a message to whom, and in what order?*

- Each participant gets a **column** (a lifeline) at the top: `participant ":ATM" as ATM`. The `as ATM` is a short nickname you use in the rest of the file. (An actor is written `actor User` — same idea.)
- Time runs **down** the page. The first line of the file happens first.
- **A solid arrow** `A -> B : text` is a **message** from A to B. The text after the colon is the message name: `ATM -> Bank : checkBalance(card)`.
- **A dashed arrow** `A --> B : text` is an **answer** going back: `Bank --> ATM : true`.
- **`activate` / `deactivate`** draws a thin bar on a column for the time that object is busy. Optional at first, neat later.
- **`alt` / `else` / `end`** is a fork: two possibilities depending on a condition. Write the condition in square brackets:

```plantuml
alt [approved]
  Bank --> ATM : true
else [refused]
  Bank --> ATM : false
end
```

Two other fragments exist (`opt` = maybe happens, `loop` = repeats). Learn them when you need them; `alt` is the important one because failure paths matter.

**Analysis vs design.** The same scenario in two versions:

- **Analysis** sequence diagram: the columns are *concepts* (`:Customer`, `:System`, `:Bank`) and the message text is plain English ("check balance").
- **Design** sequence diagram: the columns are **the classes from your design class diagram** (`:ATMView`, `:ATMController`, `:BankFacade`) and the message text is the **method** you would write (`+ withdraw(card, 500) : Result`).

A simple example of the difference:

| Analysis | Design |
|---|---|
| `User -> :Machine : pick product` | `VendingView -> VendingController : onProductChosen("A3")` |
| `:Machine -> :Stock : is it available?` | `VendingController -> VendingFacade : buy("A3") : Change` |

**The course's counting rule (Labb 1):** every analysis sequence diagram needs **at least one** design sequence diagram. So if you draw 3 analysis scenarios, draw 3 design ones. Keep names paired: `analysis-sequence-save.puml` ↔ `design-sequence-save.puml`.

## Type it — build it up

Create `diagrams/practice-sequence.puml` and build in small steps, rendering after each.

**Step 1 — two columns and one message.**

```plantuml
@startuml
actor User
participant ":Machine" as M
User -> M : insert coin
@enduml
```

![Sequence diagram — Sequence diagrams (2)](../diagrams/lesson-05-sequence-diagrams-2.svg)

Render (`java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/practice-sequence.puml"`) and open the `.svg`.
*You should see* `User` and `:Machine` across the top, and one solid arrow from User to `:Machine` with `insert coin` on it.

**Step 2 — a third participant and an answer.**

```plantuml
@startuml
actor User
participant ":Machine" as M
participant ":Stock" as S
User -> M : insert coin
M -> S : isAvailable(product)
S --> M : true
M --> User : show "ready"
@enduml
```

![Sequence diagram — Sequence diagrams (3)](../diagrams/lesson-05-sequence-diagrams-3.svg)

Render → three columns; the two dashed arrows go back to the left. `true` answers the question `isAvailable`, and the last answer goes back to User.

**Step 3 — the fork with `alt`.** Replace the middle with:

```plantuml
@startuml
actor User
participant ":Machine" as M
participant ":Stock" as S
User -> M : pick product
M -> S : isAvailable(product)
alt [available]
  S --> M : true
  M --> User : dispense product
else [sold out]
  S --> M : false
  M --> User : show "sold out"
end
@enduml
```

![Sequence diagram — Sequence diagrams (4)](../diagrams/lesson-05-sequence-diagrams-4.svg)

Render → the arrows are split into two boxes. Each box has its condition in `[ ]`: `alt [available]` and `else [sold out]`. Conditions are **not optional decoration** — a fork without a condition is a bug.

**Step 4 — activate bars (optional but nice).** Add `activate M` after the first arrow and `deactivate M` at the end:

```plantuml
User -> M : pick product
activate M
M -> S : isAvailable(product)
...
deactivate M
```

Render → a narrow bar now runs down `:Machine` while it is working.

## Exercise — build it yourself

An **ATM withdrawal**: *"The card holder requests cash. The ATM asks the bank whether the account has enough money. If yes, the ATM dispenses cash and asks the bank to debit the account. If no, it shows 'insufficient funds'."*

You'll make **one analysis** and **one design** diagram, and then pair them.

1. Copy `practice-sequence.puml` to `diagrams/analysis-sequence-withdraw.puml`. Columns: `:CardHolder` (actor), `:ATM`, `:Bank`. Messages in plain English: "request cash", "check balance", then an `alt [sufficient]` / `else [insufficient]` with the two outcomes. Render + embed with caption `*Analysis · sequence diagram · withdraw cash*`.
2. Copy the analysis file to `diagrams/design-sequence-withdraw.puml`. Rename the columns to real classes: `:ATMView`, `:ATMController`, `:BankFacade`, `:BankService`. Turn every message into a method call with parentheses: `withdraw(card, 500)`, `checkBalance(card, 500)`, `debit(card, 500)`. Keep the `alt [approved]` / `else [refused]`.
3. Check the **one-class-per-layer rule**: `:ATMView` should only talk to `:ATMController`, and the controller should only enter the Model through `:BankFacade`. No arrow from View straight to Model.
4. Embed the design diagram with caption `*Design · sequence diagram · withdraw cash*`, commit + push.
5. Count: analysis diagrams = 1, design diagrams = 1 → rule satisfied.

**Rules:** design columns are real class names; every message on a design arrow has `()`; every `alt` has a condition in `[ ]`.

## Solution — compare after you finish

Analysis:

![Sequence diagram — Sequence diagrams (6)](../diagrams/lesson-05-sequence-diagrams-6.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
actor ":CardHolder" as H
participant ":ATM" as A
participant ":Bank" as B
H -> A : request cash
A -> B : check balance
alt [sufficient]
  B --> A : approved
  A --> H : dispense cash
  A -> B : debit account
  A --> H : return card
else [insufficient]
  B --> A : refused
  A --> H : show "insufficient funds"
  A --> H : return card
end
@enduml
```

</details>

Design:

![Sequence diagram — Sequence diagrams (7)](../diagrams/lesson-05-sequence-diagrams-7.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
actor ":CardHolder" as H
participant ":ATMView" as V
participant ":ATMController" as C
participant ":BankFacade" as F
participant ":BankService" as B
H -> V : insertCard()
V -> C : onCardInserted()
H -> V : enterAmount(500)
V -> C : onWithdrawRequested(500)
activate C
C -> F : withdraw(card, 500) : Result
activate F
F -> B : checkBalance(card, 500) : boolean
activate B
B --> F : true
deactivate B
alt [approved]
  F -> B : debit(card, 500)
  F --> C : Result.ok()
  C --> V : showCash(500)
else [refused]
  F --> C : Result.insufficient()
  C --> V : showMessage("insufficient funds")
end
deactivate F
C --> V : ejectCard()
deactivate C
@enduml
```

</details>

**Why it works:**

- **Analysis uses concepts** as columns (`:ATP`, `:Bank`) and plain words on arrows; **design uses classes** (`:ATMView`, `:ATMController`…) and method-looking messages. Same scenario, two levels of detail.
- **Each `alt` has a condition** (`[sufficient]`, `[approved]`) and the `else` holds the other branch — so the failure path is designed, not forgotten.
- **The layer rule:** `:ATMView` calls only `:ATMController`; `:ATMController` reaches the Model only through `:BankFacade`; `:BankService` is never called by the View or the Controller. That's what "one class per layer crosses the boundary" means.
- **`activate`/`deactivate`** show who is busy while the call runs — useful to see nesting.

## Check yourself

1. In the design diagram, why is `:BankService` never called by `:ATMView`?
2. You have 3 analysis sequence diagrams and 2 design ones. What must you do?

**Key:** 1. The layer-boundary rule: only one class per layer (the controller, via the facade) may communicate across the layer boundary. 2. Draw the missing third design diagram — one design diagram per analysis diagram is the course rule.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a sequence diagram step by step: lifelines, calls, returns, activation, `alt`/`else` with conditions.
- Tell an analysis from a design sequence diagram (concepts vs real classes and signatures).
- Apply the rule: one class per layer crosses a layer boundary.
- Keep the count rule: at least one design diagram per analysis diagram.

**Next:** `lessons/06-interfaces-abstract-polymorphism.md` — the Java tool the patterns are made of.
