# 05 — Sequence diagrams

**Goal:** Draw a **design sequence diagram** where every message is a real method call on real classes, and pair it with an analysis version.

**Before this:** `lessons/04-class-diagrams-analysis-vs-design.md`

**Time:** 50–70 min.

---

## The idea

A **sequence diagram** shows **which object sends which message to which object, in what order** — a scenario over time, top to bottom.

Each participant is a **lifeline** box at the top. In an **analysis** diagram the lifelines are conceptual roles (a member, the system); in a **design** diagram the lifelines are **real classes from your design class diagram** and the messages are **real method signatures** (`+ saveToFile(path : Path) : boolean`). A solid arrow `->` is a call; a dashed arrow `-->` is the return; `activate`/`deactivate` mark when an object is busy. `alt`/`else` are mutually exclusive branches with a condition; `opt` is a condition that may or may not happen; `loop` repeats. `create`/`destroy` make/drop an object.

The **layer rule** in this course: keep the columns in layers (View, Controller, Model). When a message crosses a layer boundary, it must go through **one boundary class** for that layer — never a View calling Model directly, never the Model calling the View.

**Analysis vs design sequence:**

| | Analysis | Design |
|---|---|---|
| Lifelines | conceptual roles (`:Order`) | real classes (`:OrderPanel`, `:OrderController`, `:OrderModel`) |
| Messages | user-language intents ("open file") | method names + typed parameters + return type |
| Timing | the goal-level flow | exact call chain, who calls whom, error paths |
| Purpose | validate the scenario with the requirement | show the code-level interaction that realises it |

**The course's counting rule (Labb 1):** at least **one design sequence diagram per analysis sequence diagram.** If you drew 3 analysis scenarios, you owe 3 design diagrams.

## Type it

Toy: a **vending machine**: *"The customer inserts coins and picks a product. If the product is sold out, the machine shows 'sold out'. Otherwise it dispenses the product and returns change."*

Analysis lifelines and messages (intents only):

```plantuml
@startuml
actor Customer
participant ":Machine"
participant ":Stock"
Customer -> ":Machine" : pick product
":Machine" -> ":Stock" : is it available?
alt sold out
  ":Stock" --> ":Machine" : no
  ":Machine" --> Customer : show sold out
else available
  ":Stock" --> ":Machine" : yes
  ":Machine" -> ":Stock" : take one
  ":Machine" --> Customer : dispense + change
end
@enduml
```

Design version — real classes, real signatures:

```plantuml
@startuml
actor Customer
participant ":VendingView" as V
participant ":VendingController" as C
participant ":VendingMachineFacade" as F
Customer -> V : pressButton("A3")
V -> C : onProductChosen(code : "A3")
C -> F : buy(code : String) : Change
F -> F : takeProduct("A3")
alt product missing
  F --> C : null
  C --> V : showMessage("sold out")
else product in stock
  F --> C : Change(25)
  C --> V : dispense("A3", 25)
end
@enduml
```

Note the design version introduces the **Facade** (`:VendingMachineFacade`) as the single Model-boundary class — that's lesson 18's pattern, used early in a sequence diagram.

## Exercise — build it yourself

Bank **ATM withdrawal** — main flow only: *"The card holder requests cash. The ATM asks the bank whether the account has enough money. If yes, the ATM dispenses the cash and tells the bank to debit the account; if no, it shows 'insufficient funds' and returns the card."*

1. Write the numbered scenario steps in `notes/atm-scenario.md`.
2. Draw the **analysis** sequence diagram `diagrams/analysis-sequence-withdraw.puml`: lifelines `:CardHolder`, `:ATM`, `:Bank`; messages as intents; one `alt` for sufficient/insufficient; one `opt` if you like (e.g. receipt).
3. Draw the **design** sequence diagram `diagrams/design-sequence-withdraw.puml`: lifelines are real classes from a small design class model (e.g. `:ATMView`, `:ATMController`, `:BankFacade`, `:Bank`), messages are full signatures, with activation bars and returns.
4. Ensure exactly **one class from each layer** is the one that crosses its boundary.
5. Render both, embed with captions: `*Analysis · sequence diagram · withdraw cash*` and `*Design · sequence diagram · withdraw cash*`.

**Rules:** design lifelines have real class names; match method names you can actually write in Java; every `alt` has a written condition; one class per layer crosses a boundary.

## Solution — compare after you finish

Analysis:

```plantuml
@startuml
actor ":CardHolder" as H
participant ":ATM"
participant ":Bank"
H -> ":ATM" : request cash
":ATM" -> ":Bank" : check balance
alt sufficient
  ":Bank" --> ":ATM" : approved
  ":ATM" --> H : dispense cash
  ":ATM" -> ":Bank" : debit account
  ":ATM" --> H : return card
else insufficient
  ":Bank" --> ":ATM" : refused
  ":ATM" --> H : show insufficient funds
  ":ATM" --> H : return card
end
@enduml
```

Design:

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
F -> B : checkBalance(card, 500)
activate B
B --> F : true
deactivate B
alt approved
  F -> B : debit(card, 500)
  F --> C : Result.ok()
  C --> V : showCash(500)
else refused
  F --> C : Result.insufficient()
  C --> V : showMessage("insufficient funds")
end
deactivate F
C --> V : ejectCard()
deactivate C
@enduml
```

**Why it works:**

- **The analysis lifelines are concepts** (`:CardHolder`, `:ATM`, `:Bank`), the design lifelines are **classes you will write** (`:ATMView`, `:ATMController`, `:BankFacade`, `:BankService`) — same names as in your class diagram.
- **`alt` has a condition** (`approved`) and `else` gives the alternative branch. No fragment without a guard.
- **Every message is a method call** (`withdraw(card, 500) : Result`, `showMessage("insufficient funds")`) — you can check each one against the class diagram.
- **One boundary class per layer**: the View only calls `:ATMController`, and the Controller only enters the Model through `:BankFacade`. `:BankService` is never called from the View or Controller directly.
- **Returns carry data** (`Result.ok()` / `Result.insufficient()`) — the design decides *how* failure gets back, which is exactly what an analysis diagram can't tell you.

## Check yourself

1. In the design diagram, why is `:BankService` never called by `:ATMView`?
2. Your analysis has 3 sequence diagrams and your design has 2. What's wrong and what do you do?

**Key:** 1. The layer-boundary rule: only one class per layer may communicate across that boundary (Controller through the Facade), so the View depends only on the Controller. 2. You violate the course rule "at least one design sequence diagram per analysis sequence diagram" — add a third design diagram matching the missing analysis scenario.

**Next:** `lessons/06-interfaces-abstract-polymorphism.md` — the Java tool that makes the patterns work.
