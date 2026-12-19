# 04 — Class diagrams: analysis vs design

**Goal:** Build a class diagram from an empty page, one small piece at a time. First a single box, then data, then methods, then a line between two boxes.

**Before this:** lessons 00–03. You have seen a class diagram in lesson 00 and can render a `.puml`.

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Create `diagrams/practice-class.puml` containing `@startuml`, `class Book`, `@enduml` and render it. One box on screen = Step 1 done.

## The idea

A **class diagram** is a drawing of your classes. Every class is **one box with three rooms**:

```
+---------------------------+
|          Book             |  1. the class name
+---------------------------+
| - title : String          |  2. attributes — the data each object keeps in a field
| - pages : int             |
+---------------------------+
| + borrow() : void         |  3. methods — what the object can do
| + isLong() : boolean      |
+---------------------------+
```

Three small things to know about the rooms:

- The **sign** in front of a field or method: **`-` means private**, **`+` means public**. (You know these from Java.) A `#` means protected. Write them.
- The **type** comes after a colon: `title : String`, `pages : int`. Every attribute needs one. In Java that field would be `private String title;`.
- A method **always has parentheses and a return type**: `borrow() : void`, `isLong() : boolean`. Even if it takes no arguments, write the empty `()`.

**A line between two boxes** is an **association** — the classes know about each other. On each end of the line there is a number, the **multiplicity**: how many objects can be connected to *one* object on the other side.

| Write | Means |
|---|---|
| `1` | exactly one |
| `0..1` | zero or one (optional) |
| `0..*` or `*` | zero or many |
| `1..*` | at least one |

```
Library "1" -- "0..*" Book : holds >
```

Read it **from the other end's point of view**: "one Library holds 0..\* Books, and each Book is held by 1 Library". Add a word on the line (`: holds >`) so the reader knows what the connection means. The `>` says which way you'd read the connection — A knows its B.

Two special diamonds (you'll only need them occasionally): `A *-- B` (filled diamond) = **composition** — A owns its B-parts, if A is deleted its parts go too. `A o-- B` (empty) = **aggregation** — A has B-parts, but they can exist without A. When unsure, use a plain `--` line.

### Analysis vs design

The same classes appear in two versions, with a clear job each:

| | **Analysis** diagram | **Design** diagram |
|---|---|---|
| Contains | the problem's concepts (Book, Member, Loan) | your code's classes |
| Attributes | name only: `title` | name **and type**: `- title : String` |
| Methods | not written (or only the idea) | **full**: `+ borrow() : void` |
| Visibility | not shown | `+` and `-` shown |
| Validated against | the requirements | your Java code |

*(A type like `LocalDate` simply means "a date". You never need to use it in code in this lesson — it's just a type name in a diagram.)*

Work order: **analysis first** (what things exist?), **then design** (exact types and methods). Both are required in Labb 1, and every diagram must be labelled which one it is.

## Type it — build it up

Do the steps in order. Render after each one and watch the box grow.

**Step 1 — a class with just a name.** Make `diagrams/practice-class.puml`:

```plantuml
@startuml
class Book
@enduml
```

![Class diagram — Class diagrams: analysis vs design (1)](../diagrams/lesson-04-class-diagrams-analysis-vs-design-1.svg)

Render: `java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/practice-class.puml"` → open the `.svg`. You see one box: `Book`.

**Step 2 — add the data.** A box gets a curly-brace block. Inside it, one line per attribute. Start the attribute with `-` (private), then name, colon, type:

```plantuml
@startuml
class Book {
  - title : String
  - pages : int
}
@enduml
```

![Class diagram — Class diagrams: analysis vs design (2)](../diagrams/lesson-04-class-diagrams-analysis-vs-design-2.svg)

Render → the middle room now has two lines.

**Step 3 — add what it can do.** Add method lines after the attributes (PlantUML doesn't care about blank lines, but writing them neatly helps you read it later):

```plantuml
@startuml
class Book {
  - title : String
  - pages : int
  + borrow() : void
  + isLong() : boolean
}
@enduml
```

![Class diagram — Class diagrams: analysis vs design (3)](../diagrams/lesson-04-class-diagrams-analysis-vs-design-3.svg)

Render → a bottom room has appeared.

**Step 4 — add a second class and a line.** Add a `Member` class and one association line with multiplicities on both ends and a label:

```plantuml
@startuml
class Book {
  - title : String
  - pages : int
  + borrow() : void
  + isLong() : boolean
}
class Member {
  - name : String
}
Member "1" -- "0..*" Book : borrows >
@enduml
```

![Class diagram — Class diagrams: analysis vs design (4)](../diagrams/lesson-04-class-diagrams-analysis-vs-design-4.svg)

Render → two boxes joined by a line, `1` near Member, `0..*` near Book. Read it: "one Member borrows 0..\* Books; each Book is borrowed by 1 Member" (not perfectly true in a library, but that's the drawing).

**Step 5 — try a diamond.** Change `--` to `*--` and the label to `owns >`. Render. The line now has a filled diamond at Member. Composition: "the Member owns the Books; they go when the member goes" — does that make sense for a library? No! So for a library you would go back to plain `--`. That's how you decide the line type: **read it out loud and ask whether "parts die with the whole" is true.**

## Exercise — build it yourself

A **pet clinic**. You have two classes: `Pet` (has `name` and `species`, and can `describe()` itself) and `Owner` (has `name` and `phone`). One owner can own zero or more pets; each pet has one owner.

1. Copy your practice file to `diagrams/clinic-analysis.puml`. Delete the Book/Member parts. Write the **analysis** version: two class boxes with attribute **names only** (no types, no methods) and one association line with the label `owns >` and multiplicities that read "one Owner owns 0..\* Pets; each Pet has 1 Owner".
2. Render and look at it. Embed in README with caption `*Analysis · class diagram · pet clinic*`.
3. Copy it to `diagrams/clinic-design.puml`. Turn it into the **design** version: add visibility (`-`/`+`), **types on every attribute** (`name : String`, `phone : String`, `species : String`), and add the two methods `+ describe() : String` on `Pet` and `+ pets() : int` on `Owner`? — no: `+ describe() : String` on `Pet` and `+ contact() : String` on `Owner`.
4. Add a third class `Visit` with `- date : LocalDate` and `- costCents : int` and `+ price() : int`. Connect: one Pet has 0..\* Visits, each Visit belongs to 1 Pet. Use a **composition** `*--` (delete the pet → its visit records go too) and write the label `has >`.
5. Render both, embed the design one with caption `*Design · class diagram · pet clinic*`, commit + push.

**Rules:** in the design diagram, every attribute has a type and every method has `()` and a return type. Multiplicities on **both** ends of every line. Two diagrams, two labels.

## Solution — compare after you finish

Analysis (fragment):

![Class diagram — Class diagrams: analysis vs design (5)](../diagrams/lesson-04-class-diagrams-analysis-vs-design-5.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class Pet {
  name
  species
}
class Owner {
  name
  phone
}
Owner "1" -- "0..*" Pet : owns >
@enduml
```

</details>

Design (fragment):

![Class diagram — Class diagrams: analysis vs design (6)](../diagrams/lesson-04-class-diagrams-analysis-vs-design-6.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class Pet {
  - name : String
  - species : String
  + describe() : String
}
class Owner {
  - name : String
  - phone : String
  + contact() : String
}
class Visit {
  - date : LocalDate
  - costCents : int
  + price() : int
}
Owner "1" -- "0..*" Pet : owns >
Pet "1" *-- "0..*" Visit : has >
@enduml
```

</details>

**Why it works:**

- **Design = analysis + types + visibility + methods.** The boxes are the same concepts; only the amount of code-level detail differs.
- **`Owner "1" -- "0..*" Pet`** reads: one owner owns zero-to-many pets; each pet has exactly one owner. Write the `1` next to Owner and `0..*` next to Pet — the number sits at the end of the thing being counted.
- **`Pet "1" *-- "0..*" Visit`** — a filled diamond next to `Pet` means Pet is the whole that owns the visits; the `0..*` next to Visit says how many visits one pet can have.
- **`+ describe() : String`** has visibility, parentheses and a return type — that is what "full signature" means, and the Labb 1 spec requires it.

## Check yourself

1. In `Library "1" -- "0..*" Book : holds >`, how many libraries can a book belong to?
2. Name two things a **design** class diagram has that an **analysis** diagram does not.

**Key:** 1. Exactly one (`1`). 2. Attribute types, visibility (`+`/`-`), and full method signatures.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a class box by hand: name, typed attributes, full signatures, `+`/`-` visibility.
- Read and write multiplicities at both ends of a line, with a role label.
- Tell association, aggregation and composition apart by asking "do the parts die with the whole?".
- Turn an analysis model into a design model.

**Next:** `lessons/05-sequence-diagrams.md` — who says what to whom, in order.
