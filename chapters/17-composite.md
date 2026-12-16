# Chapter 17 — Composite

**Part:** Patterns · **Est. time:** 2 h · **Course link:** Modul 2 Steg 3 (Composite), `example_composite` (`Draw…` classes in AWT & Swing), Labb 4 inkr. 1

## Goals

- State Composite's intent, participants (Component, Leaf, Composite, Client), collaborations, and consequences.
- Explain the **transparent** vs **safe** variants (where `add`/`remove`/`getChild` live) and Java's options (`Composite extends Component` with collection, or `Composite` implementing `Component` via an interface).
- Read the course's `example_composite` (`Draw…` classes) and trace how drawing a top composite recurses to leaves.
- Recognise when a tree/recursive structure wants Composite, and know the risk (hard to constrain tree structure; leaf becoming fat).
- Keep this firmly toy: no lab model.

## Reading

- GoF Ch. 4 — **Composite**: all sections (Intent → Related Patterns), including "Composite vs Decorator"; note also §"Discussion" at the start of the Structural chapter. ~35 min.
- `ISGC08-examples` → `example_composite`: read the `Draw…` classes, both AWT and Swing examples. Note which methods recurse and which stop. 30 min.
- Modul 2 Steg 3 screencast/slides. 15 min.
- `ISGC08-drawingapi` wiki page (refresh from Ch. 16): how a drawing/group of elements is represented and drawn. 10 min.
- Optional: refactoring.guru Composite page. 10 min.

## Cheat sheet

**Intent (GoF)**: *"Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly."*

**Participants**

| Role | What it is | Example (toy) |
|---|---|---|
| **Component** | interface/abstract class declaring the common operations *and* (transparent variant) the child-management methods `add`/`remove`/`getChild` | `interface Graphic { void draw(); }` — if transparent also `add(Graphic)/remove(...)`? more below |
| **Leaf** | a primitive element with **no children**; implements the operations | `Dot`, `Line` |
| **Composite** | a container: **has children** (`Component`s), implements the *same* operations by **delegating to each child**, and manages its children | `Group` / `Drawing` with `List<Graphic> children` |
| **Client** | manipulates `Component`s and doesn't care whether one is a leaf or a composite | a renderer/controller |

**Collaborations**: client calls `component.draw()`; for a leaf it draws itself; for a composite, `Composite.draw()` loops its children calling `child.draw()` (recursion) — the recursion ends at leaves. `add`/`remove` are called on composites.

```plantuml
@startuml
interface Graphic {
  + draw() : void
}
class Leaf {
  + draw() : void
}
class Composite {
  - children : List<Graphic>
  + draw() : void
  + add(g : Graphic) : void
  + remove(g : Graphic) : void
  + children() : List<Graphic>
}
Graphic <|.. Leaf
Graphic <|.. Composite
Composite "1" o-- "0..*" Graphic : children >
@enduml
```

**Transparent vs safe**

| | **Transparent** | **Safe** |
|---|---|---|
| Where are `add`/`remove`/`getChild`? | on `Component` (leaf inherits but can throw/ignore) | only on `Composite` |
| Client uniformity | any `Component` can be `add`ed without cast | client must check/cast to composite to add children |
| Trade-off | leaf is fat; calling `add` on a leaf must fail cleanly (exception or no-op) | no misuse at compile time; clients need `instanceof`/casting → less uniform |
| In Java | common (interface with add/remove throwing `UnsupportedOperationException` in leaves) | also common when structure is created in one place (a loader, a builder, a controller) |

**Consequences**

- *Benefits*: defines hierarchies of *any complexity* recursively; client code is type-agnostic (leaf or container); new kinds of leaf/composite added without changing the client (OCP); matches "part-whole" domains naturally (menus, file systems, drawing groups, expression trees).
- *Liabilities*: overgeneralisation — hard to restrict the tree (e.g. "this element only allows children of type Y" requires extra checks); making `Component` uniform can force irrelevant operations on leaves (transparency cost); potential deep recursion/cycle issues if `add` doesn't guard (a group containing itself!); if child storage/iteration is exposed, breaking encapsulation is easy.

**Class design tips for a Java implementation**

- Field type: `private final List<Graphic> children = new ArrayList<>();` (Ch. 8: interface type, `ArrayList`, null-check in `add`, decide on duplicates).
- Java 8+ recursion: `children.forEach(Graphic::draw)`; but also be explicit about order (draw order matters for overlapping figures → `List`).
- **Prohibit self-add / cycles** if your tree can be a group (`if (g == this) throw`, or an `isAncestor` check) — mention this in consequences; it's a classic bug.
- **Mutability of returning lists**: `return List.copyOf(children)` / `Collections.unmodifiableList` so clients can't hijack the structure.
- Composite pairs naturally with **Iterator** (traversing children) and **Visitor** (operations over the tree) — the GoF's Related Patterns section.

**Not Composite if**: there's no *uniform* treatment needed between whole and part; if only one concrete type exists; if a flat list suffices. A plain `List` holding the elements is simpler than forcing "container leaf" for nothing.

## Exercises

**17.1 — Intent + roles from memory.** Write Composite's intent in one sentence; list Component/Leaf/Composite/Client with responsibilities; draw the class structure from memory (interface, two implementations, self-referencing `0..*`, composition on the container). Compare to GoF and fix.

**17.2 — Course example autopsy (`example_composite`).** In `example_composite`: (a) which class is the Component (or the role it plays without a shared interface — note if the course example uses an abstract class instead); (b) name 3 leaves and 1+ composite among the `Draw…` classes; (c) find the exact method that recurses and write its loop from memory after; (d) explain why the same drawing code works for AWT and Swing (what did the course do there — subclass per toolkit? abstract method?), and what that costs; (e) draw the class diagram (PlantUML) of one toolkit's hierarchy, render, embed. Deliverable: `notes/ch17-example-autopsy.md` + diagram.

**17.3 — Build a toy Composite.** Domain: **menu system** — `MenuItem` (leaf: `label`, `action()`), `Menu` (composite: `label`, children, `render(indent)`). A `Menu` may contain `MenuItem`s and other `Menu`s. Interface/abstract `MenuItemComponent` with `render(indent)` and `leafCount()`? Start with just `render`. Print a nested menu from a 2-level tree. Then add a 3rd level without changing `render`'s code (prove it: `grep` for level-specific code = none). Deliverable: code ~60 lines, output pasted in notes.

**17.4 — Transparent vs safe in your toy.** Implement *both* variants of 17.3 in two commits: **transparent** (add/remove on the Component, leaf throws `UnsupportedOperationException` with a message) and **safe** (add/remove only on `Menu`). Then write a client that builds the whole tree. Count lines that needed a cast/`instanceof` in each variant, and write a 3-sentence verdict on which *you* would use for a UI menu tree and why (uniformity vs misuse).

**17.5 — Add an operation to both variants.** Requirement: every node reports `leafCount()`. Implement it (iterate for composite, 1 for leaf). Then answer: if instead of "add a method to the Component" you had kept an *external* function walking children with `instanceof`, how many places would change when adding a new node type? Name the principle (OCP) and the two GoF patterns that address tree-walking operations (`Composite` delegation vs `Visitor`).

**17.6 — Cycle & self-insertion guard.** Add to your `Menu`: `add(Component c)` refuses `null`, refuses `this`, and refuses a component that is already an ancestor. Write the ancestor check (walk parents or keep it simple: check by reference through `contains` recursion). Then test: `menu.add(menu)` throws; `outer.add(inner); inner.add(outer)` throws. Write 2 lines on why Composite trees in the wild hit this.

**17.7 — Encapsulation of children.** In your Composite, expose children via `children()` returning what? Change the return type to `List<Component>` unmodifiable (`List.copyOf`) and write a client that tries `composite.children().add(...)` — observe the exception. One sentence on what an *unprotected* getter enables (a leaf silently discarded vs an unmanaged child — orphan/invariant break).

**17.8 — Composite vs Decorator distinction.** For each of these, say Composite or Decorator and why: (a) a `Drawing` holding many `Shape`s, drawn together; (b) a `BorderedShape` wrapping one `Shape` adding a border on draw; (c) a file tree where a directory draws a listing of its children; (d) a `ScrollingTextField` wrapping one `TextField`. One sentence each: does the outer object hold **many** children (Composite) or **one** wrapped component with same interface (Decorator)? State the discriminator clearly in your notes.

**17.9 — Think about consequences for a drawing model (questions only).** In your own words (notes, no code): what 3 design questions must be decided before storing a drawing as a Composite tree? (hint: group-of-groups? fixed vs varying properties? traversal order for drawing overlapping items? persistence of the tree? how a group knows its own bounding/size? what "select an element" means when elements are nested in a group?) Write them as questions you'd ask the customer/supervisor. **Do not design or code the Labb 4 model.**

**17.10 — Worksheet row.** Fill the Ch. 12 worksheet for **Composite** (problem / why naïve fails / verbatim-ish intent / participants / collaborations / 2 benefits + 2 liabilities / alternatives (plain `List`, Visitor, Decorator) / when NOT to use).

## Done when

- [ ] I drew Composite's structure from memory and corrected against GoF.
- [ ] I walked `example_composite`: named leaf vs composite classes and found the recursion.
- [ ] I built a toy Composite that renders arbitrary depth, and added an operation without changing the traversal code.
- [ ] I implemented and compared transparent vs safe variants and can say the trade-off.
- [ ] I added a self/ancestor guard and made `children()` unmodifiable.
- [ ] I can distinguish Composite from Decorator by "how many children/wrapping".
- [ ] Worksheet row + 3 questions about designing a drawing tree written down (no lab solution).
