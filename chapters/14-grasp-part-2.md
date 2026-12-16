# Chapter 14 — GRASP part 2

**Part:** Design · **Est. time:** 2.5 h · **Course link:** Genomgång 4 — GRASP (Larman särtryck on Canvas `Filer`)

## Goals

- Explain the four remaining GRASP patterns and what problem each solves: **Polymorphism**, **Pure Fabrication**, **Indirection**, **Protected Variations** (plus the *Don't talk to strangers* / *Low coupling* guidance).
- Use them to resolve the "tensions" from Chapter 13 (fee tables in Ticket, bloated controller, swapping a View, persistence outside the domain).
- Recognise the bridge from GRASP to GoF: the GRASP principles are *why* many GoF patterns exist, and the GRASP names are how you'll explain them in the oral exam.

## Reading

- Larman, särtryck — the four "more GRASP" patterns, plus "How to Apply GRASP to a Design" / the guidelines on responsibilities (any "How to use GRASP" checklist section in the excerpt). 60 min. Same note template as Ch. 13.
- Genomgång 4 remainder / screencast. 20 min.
- GoF Ch. 1 §1.6 bullet list on "how to use"; and skim the GoF's §1.1 statement that "design patterns capture existing solutions" — look for which patterns map to which GRASP you now know. 20 min.

## Cheat sheet

| GRASP | Assignment question | Rule | Example |
|---|---|---|---|
| **Polymorphism** | How to handle *type variation* in behaviour? | Assign responsibilities to the **behaviour's implementation types** (subclasses/implementors) so the client calls polymorphically instead of `if`/`switch`-by-type. Don't use it when the variation is only a *data value* (e.g. a locale string or a rate): that's one class with different attribute values, not a type hierarchy. | `Figure.draw(g)` overridden per shape; `compare(a,b)` via `Comparator`. |
| **Pure Fabrication** | To whom do we give a responsibility to keep cohesion/coupling sane? | Invent a **convenience class** that doesn't represent a domain problem concept (e.g. `PersistenceService`, `FileCodec`, `Logger`, `DocumentDAO`). | `SaveService` saving documents so `Document` doesn't know file formats. |
| **Indirection** | How to avoid direct coupling between two components? | Put an **intermediary object** in between and talk through it. | Boundary interface between View and Controller; the Facade (Ch. 18); `*Manager` between layers. |
| **Protected Variations** | How to design so that variations in requirements don't break the design? | Identify points of **instability** and shield them behind an **interface/polymorphic structure** (or a Factory) so change stays local. | "A View may be Swing, console, or file-driven" → wrap behind a `View` interface; "more shapes later" → draw polym. over an element interface. |

(Also keep using: **Low Coupling**, **High Cohesion** — the "how to evaluate an existing design" pair — and the *Don't talk to strangers* guideline: a method should only send messages to `this`, its own fields, parameters, and objects it created — i.e. one hop, not a `getA().getB().doC()` chain.)

**Why these four matter to the rest of the course**

- **Polymorphism** is the mechanism the GoF patterns rely on (strategy-like variation). It's the antidote to `instanceof` chains (Ch. 6, 10).
- **Pure Fabrication** explains groups like "Repository", "SaveService", "Adapter" and lets you say *why* a class that's not in the domain exists.
- **Indirection** = the general principle behind **Adapter, Facade, Chain of Responsibility** and MVC's boundary classes.
- **Protected Variations** = the answer to "what does this pattern protect me from if the requirements change?" — the classic exam answer.

**Using them as a script**

"**Variation point** (PV) → **hide behind abstraction** (Polymorphism / Indirection) → if the abstraction has no domain class to live on or would damage cohesion, **invent one** (Pure Fabrication)."

## Exercises

**14.1 — Four rules from memory.** Name the 4, write rule + one Java example each + the risk of each (the over-engineering trap). One line: which of the 9 GRASP are "assignment rules" and which two are "evaluation criteria"? Deliverable: `notes/ch14-recall.md`.

**14.2 — Fix the Ch. 13 tensions with the right tool.** For each of these, name the GRASP to use, then sketch the class box(es) involved (`name : Type`, full signatures) and the new dependency:
- `Ticket.feeFor()` needed a `Rate` table that changes per season and garage (Ch. 13 tension).
- `Document` needs `save()/load()` but should not know file format (persistence).
- `OrderController` grew to 30 methods (bloat).
- The UI needs to work with Swing *and* console (variation).

Do not use GoF pattern names yet; just structure it with GRASP. Note which of your structures will turn out to be a GoF pattern later (guess + confidence). Deliverable: `notes/ch14-tensions.md` + `.puml` sketched diagrams.

**14.3 — PV inventory.** For a toy **library system** make a 4-row table: *anticipated change* (e.g. new loan rules, new fine calculation, alternate storage, new UI) | *point of instability* | *stable boundary* (interface) | *what stays untouched if the change happens*. Then write the "protected variations" sentence for each row. Deliverable: table in notes.

**14.4 — Don't talk to strangers drill.** Take a method `void notifyUser(Order o)` containing `o.getCustomer().getContact().sendEmail(msg)`. (a) What's wrong (name the guideline + 2 sentences)? (b) Rewrite using "tell, don't ask" — e.g. `o.notifyCustomer(msg)` and delegate. (c) How does the rewritten version change coupling if `Contact`'s API changes? Deliverable: before/after code + 3-line analysis.

**14.5 — Pure Fabrication or domain? debate.** For each responsibility, decide if the class should be a domain concept, a Pure Fabrication, or a method on an existing class — and defend: (a) computing a loan fee; (b) writing loan records to CSV; (c) validating an ISBN; (d) e-mailing a reminder; (e) checking whether a book is on loan. If you say "method on `Loan`", justify with Expert and state what happens when the format changes.

**14.6 — Polymorphism vs conditional.** Write `double shippingCost(Parcel p)` with `if (p.type() == ParcelType.DOCUMENT) … else if (p.type() == ...)`. Refactor to polymorphic implementations; then add a `ParcelType.FRAGILE` and count the changes needed in each version. One sentence: when is **not** using polymorphism the right call? (Hint: YAGNI — 2 fixed cases that never vary before the release.)

**14.7 — GRASP → GoF bridge table.** Fill a table with your current best answer (it's fine if uncertain): for each GoF pattern you'll meet (Factory, Adapter, Composite, Facade, Chain of Responsibility) list (a) which GRASP principle it most embodies/creates, (b) which variation it protects. Revisit this table after Chapter 19 and mark what changed. Deliverable: `notes/ch14-grasp-to-gof.md`.

**14.8 — Combine everything into a designed toy.** Design a small **vending machine** (or reuse the parking garage) end-to-end using your tick list: use-case diagram (3 use cases) → analysis class model → GRASP decisions (a table of assignments + criteria) → design class diagram → 2 sequence diagrams (1 analysis, 1 design per scenario). Apply the "one boundary class per layer" rule as if it were an MVC app, add a pure-fabrication class where persistence belongs and specify it. Caption every diagram and commit. **No lab content.** Then write a 5-line self-review: what you'd change with an hour more, and which GRASP criteria decided the most.

## Done when

- [ ] I wrote all four rules and their risks from memory.
- [ ] I resolved the four Ch. 13 tensions with named GRASP (and can say which are Polymorphism/PV/Indirection/Pure Fabrication).
- [ ] I can give the "PV → hide behind abstraction → invent or reuse a class" script and apply it.
- [ ] I rewrote a law-of-Demeter chain with delegation and explained the coupling effect.
- [ ] My GRASP→GoF table is filled (to revisit in Ch. 19), and one full toy design passed the "one boundary per layer" rule.
