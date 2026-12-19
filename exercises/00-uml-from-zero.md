# 00 — Extra exercises

**Allowed concepts:** lesson 00 only — reading use-case, class and sequence diagrams. No software, no syntax.

## Exercise 1 — Name the diagram

**Goal:** Look at a picture and say which of the three diagram types it is.

**Build:** Write the answer for each description:
1. "A rectangle with ovals inside, and a stick figure with lines to the ovals."
2. "Boxes with a name, a list of data and a list of methods, joined by lines with numbers."
3. "Columns at the top with arrows going down between them, some dashed."

**Rules:** one word each: use-case / class / sequence.

## Exercise 2 — Read a class box

**Goal:** Read the three rooms of a class box.

Here is a box:

![Class diagram — Extra exercises (1)](../diagrams/ex-00-uml-from-zero-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class Invoice {
  - number : String
  - totalCents : int
  + print() : void
  + isPaid() : boolean
}
@enduml
```

</details>

Answer:
1. What is the class called?
2. Which lines are data (attributes)? Write their names and types.
3. Which lines are methods? What does `void` mean?
4. Is `totalCents` private or public? How can you tell?

**Rules:** write your answers in `notes/ex00.md` (or just say them out loud).

## Exercise 3 — Read a sequence diagram

**Goal:** Read who asks whom, and which arrow is an answer.

![Sequence diagram — Extra exercises (2)](../diagrams/ex-00-uml-from-zero-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
actor Customer
participant ":Shop" as S
participant ":Card" as C
Customer -> S : buy(item)
S -> C : charge(250)
C --> S : approved
S --> Customer : receipt
@enduml
```

</details>

Answer:
1. How many participants are there, and what are they called?
2. Which arrow is the first thing that happens?
3. Which arrows are answers (not requests)? How do you know?
4. Who sends `charge(250)` — and to whom?

## Solutions

### Exercise 1

1. **Use-case diagram** — stick figure + ovals in a rectangle.
2. **Class diagram** — boxes with three rooms joined by lines.
3. **Sequence diagram** — columns with arrows, dashed answers.

**Why it works:** each diagram type has a fixed set of shapes; you can recognise the type by the shapes alone.

### Exercise 2

1. `Invoice`.
2. `number : String` and `totalCents : int`.
3. `print() : void` and `isPaid() : boolean`. `void` = the method returns nothing.
4. Private — the `-` in front. `+` would mean public.

**Why it works:** the three rooms always come in the same order: name, data, methods. Signs (`-` / `+`) are visibility, the colon separates name and type.

### Exercise 3

1. Three: `Customer` (actor), `:Shop`, `:Card`.
2. `Customer -> S : buy(item)` — the topmost arrow.
3. `C --> S : approved` and `S --> Customer : receipt` — they are dashed (`-->`), and they carry the results of earlier calls.
4. `:Shop` sends it, to `:Card`.

**Why it works:** top-to-bottom is time; solid = request, dashed = answer. You read it like a set of phone calls.
