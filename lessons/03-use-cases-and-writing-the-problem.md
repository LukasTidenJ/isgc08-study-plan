# 03 — Use-case diagrams & writing the problem textually

**Goal:** Turn a plain requirement paragraph into a correct use-case diagram and a short written use case.

**Before this:** `lessons/02-oo-theory-the-java-way.md` — you can render diagrams and push a repo.

**Time:** 40–55 min.

---

## The idea

A **use-case diagram** shows *who uses the system* (actors) and *what goals they achieve* (use cases). Nothing else. Draw a rectangle for the **system boundary** and write the system name on it. Put **actors outside** the rectangle — an actor is a **role** (Customer, Librarian, Bank), not a person and not a module. Put **use cases inside** — each named **verb + object from the actor's world**: "Borrow book", "Save file", "Pay fine" — not "OpenButton", not "DBHandler".

An **association** is a plain line between an actor and a use case. No arrows — a use case is a goal the actor initiates or takes part in.

Two relationships connect use cases:

| Relationship | Means | Draw |
|---|---|---|
| `<<include>>` | the base use case **always** performs this one (like a subroutine) | dashed arrow `..>` from **base → included**, label `<<include>>` |
| `<<extend>>` | this use case is an **optional/conditional** extension of the base | dashed arrow `..>` from **extending → base**, label `<<extend>>` |

Beginners overuse both. If the base use case can run without it, it's not an include. If everyone always does it, it's not an extend.

**Not** in a use-case diagram: classes, sequence flows, decision boxes, "database", "the View", the "Login screen". A **written use-case description** goes *outside* the diagram: name, actors, precondition, a numbered main-success scenario (5–9 steps alternating actor/system, using intents not widget names), alternative flows numbered `3a`, `5a`…, postcondition.

## Type it

Requirements for a **cinema ticket desk**: *"A customer can buy a ticket for a showing. To buy, the customer first chooses a seat. The customer pays by card; if card payment fails the booking is cancelled. A customer may also book seats without paying immediately."*

PlantUML:

```plantuml
@startuml
left to right direction
actor Customer
actor "Card issuer" as Bank
rectangle "Cinema booking system" {
  usecase "Buy ticket" as UC1
  usecase "Choose seat" as UC2
  usecase "Pay by card" as UC3
  usecase "Reserve seats" as UC4
}
Customer -- UC1
Customer -- UC4
Customer -- UC3
Bank -- UC3
UC1 .> UC2 : <<include>>
UC3 .> UC1 : <<extend>>
@enduml
```

Look at the arrows: `Buy ticket` **always** chooses a seat → `<<include>>` from Buy ticket → Choose seat. `Pay by card` is **conditional** → `<<extend>>` from Pay by card → Buy ticket. And "Card issuer" is an actor because it's an *external system* with a role in the goal.

## Exercise — build it yourself

A **city library**: *"Members borrow books. The librarian registers new members. Members can search the catalogue and reserve a book that is on loan. If a member returns a book late, a fine is issued and the member must pay it before borrowing again."*

1. List the actors. Include one external system if the requirement implies one, and check that each actor is a role, not a class.
2. List the use cases (verb-object, from the actor's world). At least 6.
3. Draw `diagrams/library-use-case.puml`: boundary, actors, use cases, plain association lines.
4. Add **one** genuine `<<include>>` and **one** genuine `<<extend>>`; render to `.svg` and embed it in your README with a caption.
5. Write one use-case description for **Pay fine** in `notes/use-case-pay-fine.md`: precondition, 5–7 numbered success steps, **two** alternative flows (`3a`, `5a`), postcondition.
6. Under the diagram, write one sentence per arrow justifying why it is include or extend.

**Rules:** actors outside, use cases inside. Plain lines from actors. No widget names ("click OK") in the description. No classes.

## Solution — compare after you finish

Actors: **Member**, **Librarian** (and optionally **Bank** if card payment were part of the text — here it isn't, so leave it out; don't invent actors).

Use cases: Search catalogue, Borrow book, Return book, Reserve book, Register member, Pay fine. (Not "Enter member ID", "Book", "Fine", "The user interface".)

Diagram:

```plantuml
@startuml
left to right direction
actor Member
actor Librarian
rectangle "City library" {
  usecase "Search catalogue" as UC1
  usecase "Borrow book" as UC2
  usecase "Return book" as UC3
  usecase "Reserve book" as UC4
  usecase "Register member" as UC5
  usecase "Pay fine" as UC6
  usecase "Check borrowing status" as UC7
}
Member -- UC1
Member -- UC2
Member -- UC3
Member -- UC4
Member -- UC6
Librarian -- UC5
UC2 .> UC7 : <<include>>
UC6 .> UC2 : <<extend>>
@enduml
```

Written use case **Pay fine**:

```
Name: Pay fine
Actor: Member
Precondition: The member has at least one unpaid fine.
Main success scenario:
  1. Member identifies themselves at the counter.
  2. System shows the outstanding fines.
  3. Member pays the total amount.
  4. System records the payment and marks the fines paid.
  5. System shows a receipt.
Postcondition: The member has no unpaid fines.
Alternatives:
  3a. Member pays part of the total → system records the partial payment and updates the outstanding balance; continue at 5.
  4a. Payment is refused → system shows an error message and leaves the fines unpaid; end.
```

**Why it works:**

- **`Borrow book <<include>> Check borrowing status`** — you can't borrow without the status check; it runs *every* time. Arrow goes from the base (Borrow) to the included.
- **`Pay fine <<extend>> Borrow book`** — paying a fine is an optional thing the *member* can choose to do; not every loan involves paying. Arrow goes from the paying case to the base.
- **The description has no widget names.** "Member pays the total amount" is intent; the *design* decides it's a `JButton`. Use cases stay above the UI.
- **Alternative flows have labels (`3a`, `4a`)** so your reader can find the step they branch from — the same idea the sequence diagrams' `alt` fragments will use.
- **The actor list came from the text**, not from imagination — "Bank" is not an actor here because no card payment was mentioned in this requirement.

## Check yourself

1. Why is "Login screen" not a use case, and what would you name a *goal* instead?
2. `<<extend>>` — which way does the dashed arrow point, and what condition must hold?

**Key:** 1. A screen is a UI mechanism, not an actor goal; name the goal instead ("Log in", "Search catalogue"). 2. From the extending (optional) use case **to** the base use case; the extension happens only when its condition holds (e.g. "the member also wants to pay a fine").

**Next:** `lessons/04-class-diagrams-analysis-vs-design.md` — boxes, attributes, multiplicities, analysis vs design.
