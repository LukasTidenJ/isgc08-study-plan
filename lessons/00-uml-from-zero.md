# 00 — UML from zero

**Goal:** Know what a UML diagram is, and be able to *read* the three kinds this course uses. No software needed.

**Before this:** nothing.

**Time:** 20–30 min.

---

> **Start in 2 minutes:** Scroll down to the first picture in this lesson (the use-case diagram with a stick figure) and look at it for 10 seconds. No setup, no typing — that's the start.

## The idea

**UML** stands for *Unified Modeling Language*. It is a way to **draw software** on paper or on a screen. It is not a programming language — you don't run a diagram. You draw it so that you and another person can agree on what a program is supposed to be, before (or while) you write it.

This course uses **three** kinds of UML diagram:

| Diagram | Answers the question | Looks like |
|---|---|---|
| **Use-case diagram** | *Who* uses the system, and *what do they want to do?* | stick figures and ovals |
| **Class diagram** | *What kinds of things* exist, what do they know, what can they do, and how are they connected? | boxes joined by lines |
| **Sequence diagram** | *Who says what to whom, in what order?* | columns with arrows between them |

That's it. Three drawings. Every lesson in the first part of the course uses only these.

## Look at them

Nothing to type here. Just look, and read the notes.

### 1. Use-case diagram

![Use-case diagram — UML from zero (1)](../diagrams/lesson-00-uml-from-zero-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor Member
rectangle "Library system" {
  usecase "Borrow book" as UC1
  usecase "Search catalogue" as UC2
}
Member -- UC1
Member -- UC2
@enduml
```

</details>

- The stick figure is an **actor**: a *role* outside the system (a person, or another system). Here: `Member`.
- The rectangle is the **system boundary** — everything the system does is inside it.
- The ovals are **use cases**: goals the actor can achieve. They are named **verb + object** — "Borrow book", not "Book" or "Borrow button".
- The plain line between actor and use case means "this actor can do this". No arrow.

### 2. Class diagram

![Class diagram — UML from zero (2)](../diagrams/lesson-00-uml-from-zero-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class Book {
  - title : String
  - pages : int
  + borrow() : void
  + isLong() : boolean
}
class Library {
  - name : String
}
Library "1" -- "0..*" Book : holds >
@enduml
```

</details>

- A **class** is one box with three parts: the **name** on top, the **attributes** (the data each object remembers) in the middle, the **methods** (what the object can do) at the bottom.
- `- title : String` — a **minus** means private (only the class itself can touch it). The word before the colon is the name; after the colon is the **type** (`String` = text, `int` = whole number).
- `+ borrow() : void` — a **plus** means public (anyone can call it). `void` means it gives nothing back.
- The line is an **association**: "these two classes are connected". The numbers are **multiplicities** — how many objects of one class can be connected to one object of the other.
  - `Library "1" -- "0..*" Book : holds >` reads: **one** Library holds **zero or more** Books; each Book is held by **exactly one** Library. The `holds` is just a label on the line.

### 3. Sequence diagram

![Sequence diagram — UML from zero (3)](../diagrams/lesson-00-uml-from-zero-3.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
actor User
participant ":ATM" as ATM
participant ":Bank" as Bank
User -> ATM : enter card
ATM -> Bank : check the card
Bank --> ATM : approved
ATM --> User : show menu
@enduml
```

</details>

- Each column is a **participant** (an actor or an object). Time runs **downward**.
- A **solid arrow** (`->`) is a request or a message: "check the card".
- A **dashed arrow** (`-->`) is an **answer** coming back: "approved".
- The order of the arrows is the order things happen in. That's the whole point of the diagram.

## Exercise — read them (answers below)

Look at the three pictures above and answer:

1. In the use-case diagram, who is the actor?
2. In the class diagram, what is the data type of `title`?
3. In the class diagram, what does the `-` in front of `title` mean?
4. In `Library "1" -- "0..*" Book`, how many books can one library hold? How many libraries can a book belong to?
5. In the sequence diagram, who *sends* `check the card` — and who *receives* it?
6. In the sequence diagram, which arrow is an answer coming back?

**Rules:** just look and answer; no software, no syntax to remember. This is only reading.

## Solution — compare after you finish

1. `Member`.
2. `String` (text).
3. It is **private** — only code inside `Book` can access it.
4. One library holds **0 to many** books (`0..*`); each book is held by **exactly one** library (`1`).
5. `:ATM` sends it; `:Bank` receives it.
6. The dashed arrow `Bank --> ATM : approved` (and `ATM --> User : show menu`). Dashed = return/answer; solid = request.

**Why it works:**

- Every diagram answers a *different* question (who/what/when) — that's why there are three kinds and not one.
- The symbols are few: stick figure, rectangle, oval, box, line, arrow, and two kinds of arrow. In lesson 03–05 you will draw each kind yourself.

## Check yourself

1. Which diagram would you use to show "a member can borrow a book and pay a fine"?
2. What do the numbers `"1"` and `"0..*"` on a line in a class diagram tell you?

**Key:** 1. Use-case diagram — it's about who can do what. 2. How many objects can be connected: one, versus zero to many.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Tell a use-case, a class and a sequence diagram apart on sight.
- Read a class box: name, attributes, methods — and what `+` and `-` mean.
- Read a multiplicity like `"1" -- "0..*"` and say what it means in words.
- Read a sequence diagram: solid arrow = request, dashed = answer, top-to-bottom = time.

**Next:** `lessons/01-setup-and-first-diagram.md` — install nothing new, just get your first picture onto GitHub.
