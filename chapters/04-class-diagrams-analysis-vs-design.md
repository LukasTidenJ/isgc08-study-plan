# Chapter 4 — Class diagrams: analysis vs design

**Part:** Foundations · **Est. time:** 3 h · **Course link:** Modul 0 Steg 1 tutorial 2; Labb 1

## Goals

- Distinguish an **analysis** class model (conceptual: classes, attributes, associations, multiplicities) from a **design** class model (implementation-level: visibility, full types, method signatures, operations, iterators, design-pattern structure).
- Produce design class boxes with *all* attributes with datatypes, methods with **full signatures**, and *all relationship attributes* — the requirement in Labb 1.
- Use every relationship type correctly: association, aggregation, composition, inheritance (`<|--`), dependency, and multiplicities, plus role names, navigability, and qualified attributes.

## Reading

- PlantUML class diagram (full): <https://plantuml.com/class-diagram> — especially *Multiplicities*, *Relations*, *Associations*, *Notes*, `hide`/`show`. 35 min.
- Larman excerpt if available: "Domain Model" / "Design Model" sections. 20 min.
- Course tutorial 2 class-diagram part. 20 min.
- GoF Ch. 1 §1.1 and §1.2 (what a pattern is; the *Model-View-Controller* example diagram uses UML with classes and relationships). 20 min.

## Cheat sheet

**Analysis vs design model — what belongs in each**

| | Analysis | Design |
|---|---|---|
| Vocabulary | problem-domain concepts (Customer, Order) | solution concepts (OrderRepository, OrderPanel, Factory) |
| Attributes | names with conceptual types ("id: Integer") | names with Java types (`int id`, `String name`, `List<OrderLine> lines`) |
| Methods | often omitted or only responsibilities | full signatures: `+ addLine(p : Product, q : int) : void`, throwing/shown exceptions if relevant |
| Visibility | not shown | `+` public, `-` private, `#` protected, `~` package |
| Relationships | associations + multiplicities (business rules) | associations, aggregation/composition, inheritance, dependencies + **implemented/bound to concrete classes** |
| Purpose | structure of the problem; validate with domain expert | structure of the code; validate against code/interfaces |

Two rules the course grades on (explicitly in Labb 1):
1. **Every attribute has a datatype.** `- name : String`, not just `- name`.
2. **Every method has a full signature** (visibility, return type, parameters typed), e.g. `+ saveToFile(p : Path) : boolean`, not just `save`.
3. **All relationship attributes are shown** — an association can carry information (e.g. `OrderLine` knows `quantity`), and/or a class holds a reference whose role name/multiplicity must appear.

**Reading relationship lines**

| PlantUML | Meaning | Java |
|---|---|---|
| `A -- B` | association | `class A { B b; }` (usually) |
| `A "1" -- "0..*" B : owns >` | association + multiplicity + role label + navigability `>` | `class A { List<B> owns; }` |
| `A o-- B` | aggregation ("has-a", independent lifecycle) | `class A { List<B> content; }` |
| `A *-- B` | composition ("part of", owner controls lifecycle) | `class A { B part = new B(); }` |
| `A <|-- B` | inheritance (`B extends A`) | `class B extends A` |
| `A <|.. B` | realization/implementation (`B implements A`) | `class B implements A` |
| `A ..> B` | dependency ("uses", transient) | `void foo(B b)` or `new B()` |
| `A "1" -- "1" B : name` | one-to-one with role name | `class A { B name; }` |

Multiplicity reads from the *other* end: `Customer "1" -- "0..*" Order` → one customer may have zero-to-many orders; each order belongs to exactly one customer.

**Design class-box template (PlantUML)**

```plantuml
@startuml
class Sketch {
  - id : int
  - title : String
  - shapes : List<SketchElement>
  + addElement(e : SketchElement) : void
  + totalArea() : double
  + saveToFile(path : String) : boolean
}
abstract class Shape {
  - colour : String
  - {abstract} draw(g : Object) : void
  + area() : double
}
class Circle {
  - radius : double
}
Sketch "1" *-- "0..*" Shape : elements >
Sketch *-- "1..*" Metadata
class Metadata { - created : String }
@enduml
```

(That's a *toy* sketch model — your lab's domain is different; don't copy it into a lab.)

## Exercises

**4.1 — Classify twelve diagram elements.** Write 12 statements/boxes (mix of domain nouns, UI widgets, controllers, repository, a "database table", an algorithm) and label each *analysis model*, *design model*, or *neither*. Justify in 4 words each.

**4.2 — Domain-model a cafe order.** For a **café**: 4–6 analysis classes, associations with multiplicities and sensible role names, one aggregation (or composition) that is genuinely justified, one association class or association attribute. PlantUML, render, embed. Add notes justifying why each whole/part is *composition* rather than *association*.

**4.3 — Analysis → design in three steps.** Take a 3-class analysis model you wrote (e.g. from 4.2) and produce `diagrams/analysis-*.puml` and `diagrams/design-*.puml`. The design version must add: visibility, Java-typed attributes, at least 8 full method signatures, and at least one interface realized by a concrete class (`<|..`). Label each diagram with a caption naming the type and whether it's analysis or design.

**4.4 — Multiplicity drill.** For each pair, state both end multiplicities and write the Java field(s) that implement it: (a) Library–Book (a book is one copy owned by one library, many copies), (b) Course–Student (students take many courses, courses have many students — what's the catch in *Java*?), (c) Order–OrderLine (line exists only as part of the order; has `quantity`), (d) Shape–Point (a circle has a centre point), (e) User–Role. Then: which of these is many-to-many and why can't you store it on only one side without an association class/join structure?

**4.5 — Method signature upgrade.** Turn these into full signatures: `save()`, `load()`, `notify the observer`, `calculateTotal()`, `canUndo()`, `add(shape)`, `remove(shape)`. Include visibility, return type, correctly typed parameters, and pick a type from Java's API (`boolean`, `Path`, `int`, `String`, `List<Shape>`...). Compare with a partner or with the lab spec's expectations.

**4.6 — Relationship smell test.** Read each and say what's wrong and the fix: (a) `Circle *-- Point` is drawn as composition but the point is shared between several circles; (b) `Customer "1" -- "1" Order` when an order may be anonymous/one-off; (c) `Manager <|-- Employee` "because a manager is also an employee" when `Employee` has `salary` that managers shouldn't inherit?; (d) an arrow `A --> B` with role label `A` on the B end; (e) dependency `..>` used for a permanent field; (f) class named `FileManagerControllerUtilHelper`. One sentence each on *what it means* and *the correction*.

**4.7 — Get your own model reviewed.** Swap a class diagram with a study partner (or the course supervisor). Reviewers must fill in three rows: *missing datatype*, *missing signature*, *relationship without multiplicity or role*. Aim to have three findings against you before the labs. Deliverable: review notes in `notes/ch04-review.md`.

## Done when

- [ ] I can point to a concrete difference between analysis and design class diagrams in my own files.
- [ ] Every attribute in my design diagram has a datatype, every method a full signature.
- [ ] Every relationship in my diagram has a multiplicity or a defensible reason not to.
- [ ] Composition vs aggregation vs association: I got all three right in review.
- [ ] Each diagram has a caption naming its type (class) and phase (analysis/design) AND is an embedded rendered image.
