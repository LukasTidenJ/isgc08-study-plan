# Chapter 12 — Design principles & how to read a pattern

**Part:** Design · **Est. time:** 3 h · **Course link:** GoF Ch. 1 (§1.1–1.6), Genomgång 4, Modul 1 & 2 framing

## Goals

- Explain what a design pattern **is** (a named solution to a recurring problem in a context, with consequences) and what it is **not** (a library, a finished algorithm, code you paste, a silver bullet).
- Use the GoF's own vocabulary for **describing** a pattern: intent, motivation, applicability, structure, participants, collaborations, consequences, implementation, sample code, known uses, related patterns.
- Diagnose bad design with **coupling/cohesion** and the SOLID principles, and use the vocabulary: "which change does this make hard?"
- Read a pattern chapter in GoF in the prescribed order (see the "Method" below) — this is how Chapters 15–19 will run.

## Reading

- GoF **Ch. 1**: §1.1 *What Is a Design Pattern?*, §1.2 *Describing Design Patterns*, §1.3 *The Catalog of Design Patterns*, §1.4 *How to Organize the Catalog?* (skim the table), §1.5 *How to Select a Design Pattern*, §1.6 *How to Use a Design Pattern*. **All of it** — this is the theory the examinable outcome 1 ("redogöra för vad designmönster är och hur de används") is built from. 60 min.
- GoF Ch. 3–5 tables of contents: list every pattern name + one-line intent (just to know the catalogue exists and which families there are). 15 min.
- Genomgång 4 screencast / lecture notes on GRASP intro (you'll read the excerpt in Ch. 13–14). 20 min.
- A SOLID summary (any source, or Head First Design Patterns intro chapter's "design principles" boxes). 25 min.

## Cheat sheet

**What a pattern is (be able to say this in one paragraph)**

> A design pattern is a **named, proven solution to a recurring design problem** in a given context. It is **not** ready-made code: it's a description of the *roles and relationships* (classes/objects, their responsibilities and collaborations) that let you solve the problem, together with its **trade-offs/consequences** and the situations where it's **applicable**. Because it has a **name**, designers can communicate a solution ("use a Facade here") in a word, and a catalogue of patterns (GoF's 23) lets you compare designs. Using one doesn't guarantee quality — applying one without a rationale adds complexity.

**How a GoF pattern is described** — and how you will read each in Ch. 15–19, in this order:

1. **Intent** — one sentence: what it does, its key mechanism. Memorise verbatim-ish.
2. **Also Known As** — aliases.
3. **Motivation** — the concrete problem + example that shows *why* naïve designs fail.
4. **Applicability** — when/where to use.
5. **Structure** — the participants UML diagram (classes, abstract roles, relationships).
6. **Participants** — each class role and its responsibility.
7. **Collaborations** — *who talks to whom*, what each does (this is what your sequence diagram must show).
8. **Consequences** — benefits + liabilities, and what gets easier/harder for future change. **Exam-relevant**: "what are the trade-offs of using Factory?".
9. **Implementation** — pitfalls when implementing in Java.
10. **Sample Code** — read after you've formed your own sketch; compare with yours.
11. **Known Uses** — real systems/libraries; connect to JDK classes you know.
12. **Related Patterns** — differences from neighbours (e.g. Composite vs Chain of Responsibility; Adapter vs Facade), + alternatives.

**The two questions to ask of any design** (all the principles boil down to these):

- **Coupling**: how many things must I change/understand to change this one thing? (Aim: low coupling, *to stable things*.)
- **Cohesion**: do these members belong together — is everything in this class about one job? (Aim: high cohesion.)
- Are we *designing for change* or *over-engineering*? Only abstract the axes that are plausibly going to vary (the "premature abstraction" trap).

**SOLID in one line each** (be able to give a Java counter-example)

- **S**ingle responsibility — one reason to change per class.
- **O**pen/closed — open for extension, closed for modification (add a new subclass/implementor, not an `if` in existing code).
- **L**iskov substitution — a subtype must be usable wherever its supertype is without surprises (throws, stronger preconditions, "Square extends Rectangle").
- **I**nterface segregation — many small role interfaces beat one fat interface; clients shouldn't depend on methods they don't use.
- **D**ependency inversion — depend on abstractions, not concretions (the boundary-interface idea from Ch. 11).

Plus: favor composition over inheritance; program to an interface; DRY; "don't repeat yourself" ≠ "make one god-class"; "KISS/YAGNI" — every pattern must justify its cost against the simplest thing that works.

**Two example pattern descriptions you already know (warm-up, not GoF)**

- A **Java `Comparator`** is a *Strategy*: swappable algorithm supplied by the client, no subclassing of the data class. `Collections.sort(list, cmp)` = context delegates comparison.
- A **`Map<String, Runnable>` name→handler** (Ch. 8) is a lightweight *Factory*/*Command* table: lookup replaces a conditional chain.

## Exercises

**12.1 — Define "design pattern" from memory.** Close the book, write the definition in ≤4 sentences, then re-read it against GoF §1.1 and mark which parts you missed (naming? trade-offs? context? naming is a shared vocabulary?). Deliverable: `notes/ch12-definition.md` with the before/after.

**12.2 — Name the GoF description sections.** List the 11 section headings of a GoF pattern entry from memory in order, then check §1.2. Then, given a reader "who only reads Structure and Sample Code", write two sentences on what harmful misunderstanding that creates.

**12.3 — Select-a-pattern walk.** Read GoF §1.5 ("How to Select a Design Pattern"). Take these problem statements and use the book's *cross-referencing index* approach to find which of the 23 patterns the catalogue points you at (answer from Ch. 3–5 index; be honest if there are several): (a) "an object's behaviour depends on its state", (b) "I want to traverse a tree of shapes without knowing whether a node is leaf or composite", (c) "several classes have incompatible interfaces to one interface my client needs", (d) "I want to decouple a GUI from a subsystem's steps", (e) "one of a family of related algorithms should be picked later, per request". Write the *book's search path*, not just the pattern name.

**12.4 — How to use a pattern (and how not to).** Read §1.6. Then explain §1.6's steps (read the pattern *twice*: once for overview, once for participants/collaborations) and write down *three* reasons from the text why a pattern can make a design worse. State one rule of thumb you'll use in Ch. 15–19 to decide "pattern not needed".

**12.5 — SOLID counter-examples.** Write a short Java snippet per principle that violates it (keep them 10–20 lines), then refactor one of them and show the "before/after" coupling problem in 1 sentence. Focus on: LSP (Square/Rectangle or a `readOnly` override that throws) and DIP (a high-level class `new`-ing a concrete `FileSaver`). **S is the one to write fast.**

**12.6 — Coupling/cohesion page.** Take the *counter app* from Ch. 11 exercise 11.5 (the "wrong" version). For each class, list its responsibilities and mark which "reasons to change" there are. Then name the single change (e.g. "show a console instead of Swing") that would force you to edit which classes. Deliverable: table + one sentence conclusion.

**12.7 — Pattern vocabulary in the JDK.** For each known JDK fact, say which pattern it is and give the participants: (a) `Collections.sort(list, comparator)`; (b) `new BufferedReader(new InputStreamReader(in))` — name the role of `InputStreamReader` in the pattern you'll meet in Ch. 16; (c) `JFrame` exposing an `ActionListener` registration point; (d) `Collections.unmodifiableList`. For (a) name the Context, Strategy, client; what is the "consequence"?

**12.8 — Write a "pattern rationale" template.** One page you'll fill in for each of Ch. 15–19: *Problem / Why naïve design fails / Pattern intent (verbatim) / Participants (roles) / Collaborations (sequence) / Consequences (2 benefits, 2 liabilities) / Alternative / When NOT to use.* Deliverable: `notes/ch12-pattern-worksheet.md`.

## Done when

- [ ] I can define a design pattern and contrast it with a library/algorithm in ≤4 sentences.
- [ ] I listed the 11 description sections in order and can say why Structure alone is misleading.
- [ ] I can apply §1.5's selection approach to turn a problem statement into candidate patterns.
- [ ] I wrote (and refactored) SOLID violation snippets, and can explain "reason to change".
- [ ] I have the pattern worksheet ready for the five GoF chapters.
