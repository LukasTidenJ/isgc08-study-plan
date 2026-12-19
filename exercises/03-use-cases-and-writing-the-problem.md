# 03 — Extra exercises

**Allowed concepts:** lessons 00–03 — use-case diagrams, actors, boundary, `<<include>>`/`<<extend>>`, written use-case descriptions.

## Exercise 1 — Gym membership

**Goal:** A use-case diagram for a gym from one paragraph.

**Build:**
1. Read: *"A member can book a group class and cancel a booking. A member may also freeze their membership for up to three months. An instructor can register attendance for a class. Bookings are only accepted if the member's membership is active — the system checks this every time a booking is made."*
2. List actors (roles only; is the instructor a person acting on the system? yes).
3. List use cases (verb-object, ≥ 6), plus three things that are *not* use cases and why.
4. Draw `diagrams/ex-gym-use-case.puml` with boundary `"Gym system"`, one genuine `<<include>>`, one genuine `<<extend>>`, plain association lines.
5. Render, embed with caption `*Analysis · use-case diagram · gym*`.

**Rules:** actors outside, use cases inside, no arrows on actor associations.

## Exercise 2 — Written use case with alternatives

**Goal:** A fully written use case for "Book class".

**Build:**
1. `notes/ex-gym-book-class.md`: name, primary actor, precondition, a 6–8 step main success scenario (alternating member/system, intents only — no widget names), **two** alternative flows labelled from their step (`4a`, `5a`), and a postcondition.
2. Include one failure condition: the member's membership is not active.

**Rules:** no UI widget names; numbered alternatives; the failure path must end somewhere (cancelled), not dangle.

## Exercise 3 — Classify the arrows

**Goal:** Seven arrow claims, each right or wrong — and fix the wrong ones.

**Build:**
1. Take these from a made-up gym diagram: (a) Member → Book class `<<include>>`, (b) Book class → Check membership `<<include>>`, (c) Cancel booking → Book class `<<extend>>`, (d) Freeze membership → Book class `<<extend>>`, (e) Member — "Log in" use case, (f) "Attendance list" class inside the boundary, (g) Register attendance — Check membership `<<include>>`.
2. For each: correct (include/extend/association) or wrong; give the fix.

**Rules:** `<<include>>` = always part, base → included; `<<extend>>` = optional, extending → base.

## Solutions

### Exercise 1

Actors: **Member**, **Instructor**. (Not "the gym", not "database".)

Use cases: Book class, Cancel booking, Freeze membership, Register attendance, Check membership active. Not use cases: "Booking form", "Class entity", "Log in".

![Use-case diagram — Extra exercises (1)](../diagrams/ex-03-use-cases-and-writing-the-problem-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor Member
actor Instructor
rectangle "Gym system" {
  usecase "Book class" as Book
  usecase "Cancel booking" as Cancel
  usecase "Freeze membership" as Freeze
  usecase "Register attendance" as Attend
  usecase "Check membership active" as Check
}
Member -- Book
Member -- Cancel
Member -- Freeze
Instructor -- Attend
Book .> Check : <<include>>
Freeze .> Book : <<extend>>
@enduml
```

</details>

**Why it works:** every booking runs the check → `<<include>>` from Book class to Check. Freezing is an optional variation the member may choose → `<<extend>>` from Freeze to Book (extending → base). "Cancel booking" is a separate goal, not an extension — no arrow needed between them.

### Exercise 2

```
Name: Book class
Actor: Member
Precondition: The member is identified in the system.
Main success scenario:
  1. Member selects a group class and a date.
  2. System checks whether the membership is active.
  3. System checks that there is a free place in the class.
  4. System records the booking.
  5. System shows a confirmation to the member.
Postcondition: The member holds one booking for the class.
Alternatives:
  2a. The membership is not active → system shows "membership not active" and refuses the booking; end.
  3a. The class is full → system offers the waiting list; if the member accepts, system records a waiting-list entry; end.
```

**Why it works:** every step speaks in user intents ("selects", "shows") not widgets; `2a`/`3a` are numbered after the step they branch from; both alternatives terminate (end / another outcome), so the reader isn't left guessing.

### Exercise 3

| # | Claim | Verdict |
|---|---|---|
| a | Member → Book class `<<include>>` | wrong: an actor's association is a plain line; actors don't include use cases |
| b | Book class → Check membership `<<include>>` | right (always checked) |
| c | Cancel booking → Book class `<<extend>>` | wrong: Cancel is its own goal; no extend needed — (or if the text made "cancel instead of book" an option, the arrow direction would be extending→base, i.e. Cancel → Book) |
| d | Freeze → Book `<<extend>>` | right (optional variation of a booking-related goal only if the text supports it; here freezing is its own goal and shouldn't extend Book) |
| e | Member — "Log in" use case | acceptable only if "log in" is a real actor goal; usually an include in the protected flows |
| f | "Attendance list" class inside boundary | wrong: classes are not in use-case diagrams |
| g | Register attendance → Check membership `<<include>>` | not generally — only if the text says attendance registration also checks membership |

**Why it works:** include/extend are about one use case *using* another in every vs optional case; an actor's association is never an include, and use-case diagrams contain goals, not classes or screens.
