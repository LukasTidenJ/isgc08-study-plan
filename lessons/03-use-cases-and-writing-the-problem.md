# 03 — Use-case diagrams & writing the problem textually

**Goal:** Draw your first use-case diagram yourself — building it up one small step at a time — and write a short use-case description.

**Before this:** lessons 00–02. You have read a use-case diagram (lesson 00) and can render diagrams (lesson 01).

**Time:** 40–55 min.

---

> **Start in 2 minutes:** Open `"$D/diagrams/library-use-case.puml"` in SproutStudio — or create it with just `@startuml` and `@enduml` if it isn't there yet.

## The idea

A **use-case diagram** shows:

- **who** uses the system → the **actors** (stick figures, outside the box),
- **what the system is** → a rectangle with the system's name (**system boundary**),
- **what the actors can achieve** → **use cases** (ovals inside the box),
- and **who can do what** → a plain line from an actor to a use case.

Only those four things go in the picture. Not classes, not buttons, not database tables.

**Actors** are **roles**, not job titles or people: `Member`, `Librarian`, `Customer`. Someone can be several actors at once.

**Use cases** are named **verb + object**, from the actor's point of view: `Borrow book`, `Save file`, `Pay fine`. Good test: can you say "the actor wants to ___"? Then it's a use case.

Two optional extras that link two use cases:

- `<<include>>`: one use case **always** needs another one first. Arrow `..>` points **from** the one that needs it **to** the one it needs. Example: `Borrow book` always does `Check membership`.
- `<<extend>>`: an **optional** variation. Arrow `..>` points **from** the optional one **to** the normal one. Example: `Pay fine` can extend `Borrow book` (only sometimes does the member also pay).

For beginners: **draw plain lines first, add include/extend only if you can defend it in one sentence.** Most diagrams need zero or one of each.

**The written use case.** A picture of ovals says little about the order of events. A short text does. It has:

```
Name:        Borrow book
Actor:       Member
Precondition: the member is identified
Main success scenario:
  1. Member chooses a book.
  2. System checks the membership is active.
  3. System records the loan.
  4. System shows a confirmation.
Postcondition: the member holds one loan
Alternatives:
  2a. Membership not active → system shows an error; end.
```

Note: step 2 does **not** say "clicks the green button". Use cases talk about **goals and information**, not buttons. The button belongs to the design, later.

## Type it

We build one diagram in four small steps. After each step, render and look.

**Step 1 — one actor, one use case.** Create `diagrams/library-use-case.puml` with:

```plantuml
@startuml
left to right direction
actor Member
rectangle "Library system" {
  usecase "Search catalogue" as UC1
}
Member -- UC1
@enduml
```

![Use-case diagram — Use-case diagrams & writing the problem textually (1)](../diagrams/lesson-03-use-cases-and-writing-the-problem-1.svg)

Render: open `library-use-case.puml` in SproutStudio ▸ menu ▸ **Export ▸ SVG** (writes `library-use-case.svg` next to it) and open the `.svg`.
*You should see:* a stick figure `Member`, a box titled "Library system" with one oval, and a line between them.

**Step 2 — more use cases.** Add three ovals inside the rectangle and one line per use case:

```plantuml
@startuml
left to right direction
actor Member
rectangle "Library system" {
  usecase "Search catalogue" as UC1
  usecase "Borrow book" as UC2
  usecase "Return book" as UC3
  usecase "Reserve book" as UC4
  usecase "Pay fine" as UC5
}
Member -- UC1
Member -- UC2
Member -- UC3
Member -- UC4
Member -- UC5
@enduml
```

![Use-case diagram — Use-case diagrams & writing the problem textually (2)](../diagrams/lesson-03-use-cases-and-writing-the-problem-2.svg)

**Step 3 — add a second actor.** A librarian can do something a member can't. Add a second stick figure and its line:

```plantuml
actor Librarian
...
usecase "Register member" as UC6
...
Librarian -- UC6
```

**Step 4 — one `<<include>>`.** "Borrow book always checks the membership first." Add the extra use case and the dashed arrow:

```plantuml
usecase "Check membership" as UC7
...
UC2 .> UC7 : <<include>>
```

Render and look: `UC2` points a dashed arrow **towards** `UC7`. Read it as "Borrow book *includes* Check membership".

**Step 5 — embed it.** Add to your README:

```markdown
![Analysis use-case diagram: library](diagrams/library-use-case.svg)

*Analysis · use-case diagram · library*
```

Commit and push. (We'll write the use-case text in the exercise.)

## Exercise — build it yourself

A **cinema**: *"A customer can buy a ticket for a showing. To buy a ticket the customer must choose a seat. The customer pays by card. A customer can also reserve seats for later. A staff member can add a new showing."*

1. Copy your `library-use-case.puml` to `diagrams/cinema-use-case.puml`. You'll delete the library parts and keep the skeleton.
2. Actors: `Customer` and `Staff`. Use cases at least: `Buy ticket`, `Choose seat`, `Pay by card`, `Reserve seats`, `Add showing`. Identify which actor gets which line.
3. Make `Pay by card` an `<<extend>>` of `Buy ticket` (only sometimes do you pay right now): dashed arrow **from** `Pay by card` **to** `Buy ticket`, label `<<extend>>`.
4. Make `Buy ticket` `<<include>>` `Choose seat`: dashed arrow **from** `Buy ticket` **to** `Choose seat`.
5. Render, open the `.svg`. Check by eye: actors outside the rectangle; ovals inside; lines are plain (no arrows) from actors; the two dashed arrows point the right way.
6. Embed it in README with caption `*Analysis · use-case diagram · cinema*`. Commit + push.
7. Write the text for **Buy ticket** in `notes/cinema-buy-ticket.md`: preconditions, **5–7 numbered steps** (actor does / system does), **two alternatives** labelled from their step (`2a`, `5a`), and a postcondition. No button names.

**Rules:** actors outside, use cases inside. Actor lines have no arrows. Every use case has a verb in its name.

## Solution — compare after you finish

![Use-case diagram — Use-case diagrams & writing the problem textually (5)](../diagrams/lesson-03-use-cases-and-writing-the-problem-5.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor Customer
actor Staff
rectangle "Cinema system" {
  usecase "Buy ticket" as UC1
  usecase "Choose seat" as UC2
  usecase "Pay by card" as UC3
  usecase "Reserve seats" as UC4
  usecase "Add showing" as UC5
}
Customer -- UC1
Customer -- UC3
Customer -- UC4
Staff -- UC5
UC1 .> UC2 : <<include>>
UC3 .> UC1 : <<extend>>
@enduml
```

</details>

Written use case:

```
Name: Buy ticket
Actor: Customer
Precondition: The customer is at the ticket desk and a showing is selected.
Main success scenario:
  1. Customer selects a showing.
  2. System shows the free seats.
  3. Customer chooses a seat.
  4. System holds the seat.
  5. Customer pays by card.
  6. System confirms the payment and issues the ticket.
Postcondition: The seat is sold and the customer has a ticket.
Alternatives:
  3a. Customer chooses no seat → system keeps the showing open; end.
  5a. Card payment is refused → system releases the held seat and shows a message; end.
```

**Why it works:**

- **`Buy ticket <<include>> Choose seat`**: every ticket purchase needs a seat; the arrow points from the base use case to the required one. It runs every time → include.
- **`Pay by card <<extend>> Buy ticket`**: paying right now is optional (you could reserve instead); the arrow points from the optional case to the base. Sometimes → extend.
- **`Customer -- Buy ticket`** is a plain line — actors are never connected with dashed arrows.
- **The text has no button names** and the alternatives are numbered after the step they replace (they both end with "end" so nothing is left hanging).

## Check yourself

1. `<<extend>>` — which way does the dashed arrow point?
2. Why is "Login screen" not a use case?

**Key:** 1. From the optional use case **to** the base use case. 2. A screen is a piece of UI, not a goal — the goal would be "Log in".

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Pick actors (roles) and use cases (verb + object goals) out of a text.
- Draw a use-case diagram: boundary, actors outside, ovals inside, plain association lines.
- Justify — or remove — every `<<include>>` / `<<extend>>` arrow and its direction.
- Write a numbered use-case description with labelled alternative flows.

**Next:** `lessons/04-class-diagrams-analysis-vs-design.md` — build a class diagram box by box.
