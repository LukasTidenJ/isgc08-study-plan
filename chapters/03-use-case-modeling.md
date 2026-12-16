# Chapter 3 — Use-case diagrams & writing the problem textually

**Part:** Foundations · **Est. time:** 2 h · **Course link:** Modul 0 Steg 1 tutorial 2 (UML och OO-teori), Labb 1

## Goals

- Derive actors and use cases from a plain-language requirement text.
- Draw a correct use-case diagram: system boundary, actors, use cases, `<<include>>`/`<<extend>>`, association lines. Know what is *not* a use case.
- Write a short textual analysis that pairs with the diagram (the course examines "textuellt som i UML-baserade modeller").

## Reading

- PlantUML use-case syntax: <https://plantuml.com/use-case-diagram>. 25 min — try every arrow type once.
- Larman, GRASP excerpt or the UML chapters of *Applying UML and Patterns* if you have access: "Use-Case Model" / "Use Cases" sections. Skip EBP detail; just understand: actor = external role with a goal, use case = a goal of a value to an actor.
- Course tutorial 2's use-case material. 20 min.

## Cheat sheet

- **Actor**: a *role* outside the system (person or external system). Actors are not "modules" or job titles inside the system. If it's a person's role, it's an actor; if the actor's goal benefits someone else, it's still their goal.
- **Use case**: a switch of events that produces a *goal* of value to an actor, named **verb + object phrase from the actor's world**: "Open file", "Save file", "Choose colour", not "OpenButton" or "FileHandler".
- **System boundary**: a rectangle around the use cases. Put the system name on it. Nothing but use cases inside, nothing but actors outside, associations between them.
- **Association**: plain line actor–use case. Do not arrow it. An arrow implies direction of initiative and is optional/inconsistent — keep plain lines in the course's style.
- **`<<include>>`**: *always* part of the base use case (like a subroutine call), arrow dashed from base → included. Use sparingly.
- **`<<extend>>`**: *optional/conditional* extension of the base case, arrow dashed from extending → base. Also sparingly. Most beginners over-use both — an actor's association is not an include.
- **Not in a use-case diagram**: classes, sequence flows, decision boxes, class associations, "database", "the View", "the Controller". Use cases are about *goals of actors*, nothing else.
- **Use-case description** (textual companion): name, actor(s), preconditions, main success scenario (numbered steps), alternative/exception flows (numbered alt/exception paths), postcondition. Keep the scenario short (5–9 steps), each step "actor does X / system responds Y".

**PlantUML skeleton**

```plantuml
@startuml
left to right direction
actor Customer
actor Bank as "Bank (external)"
rectangle "Movie Ticket System" {
  usecase "Buy ticket" as UC1
  usecase "Pay by card" as UC2
  usecase "Choose seat" as UC3
}
Customer -- UC1
Customer -- UC2
UC1 .> UC2 : <<include>>
UC3 .> UC1 : <<extend>>
Bank -- UC2
@enduml
```

## Exercises

**3.1 — Actors vs not.** For a **café ordering system**: identify at least 3 actors and 3 things that look like actors but are not (and say why). Include one external *system* actor. Justify each in a phrase.

**3.2 — Use case list for a library.** For a **city library loan system** (borrow, return, search catalogue, reserve a book, pay fine, librarian adds new book), write two lists: valid use cases (verb-object, from actor's world) and things that are **not** use cases ("Login screen", "Book entity", "Handle errors"), with a one-phrase reason per non-use-case. At least 8 valid ones.

**3.3 — Draw the library diagram (PlantUML).** Build the use-case diagram for 3.2: system boundary, both actors (Member, Librarian, maybe external), associations as plain lines, one `<<include>>` that is genuinely always included, one `<<extend>>` that is genuinely optional. Render to `.svg`, commit both.

**3.4 — Explain your arrows.** Under the diagram, write two sentences: which use case includes which and why that relationship is "always", and which extends which and why that relationship is "optional/circumstantial". If you can't defend an arrow, remove it. Deliverable: updated commit with the why-lines.

**3.5 — Write one full use-case description.** Pick "Pay fine" (or "Buy ticket"). Write the description in the format from the cheat sheet: preconditions, 6–9 numbered main-success steps alternating actor/system, at least 2 alternative/exception flows (numbered `3a`, `5a`, ...), postcondition. Constraint: no UI widget names (no "click OK button") — speak about intents and information.

**3.6 — Derive from the spec.** Take the Labb 1 requirement sentence(s) from the kursplan ("texteditor … Swing … cut/copy/paste, File menu Open/New/Save/Save As/Exit; also the auto-check/save-guard hints"). Without designing anything, list the actors and the use cases, and write the *questions you would ask the customer* (at least 4: e.g. what should happen when ...?). Do **not** answer them by inventing design — note them as open questions. Deliverable: `notes/ch03-labb1-requirements.md` (requirements analysis only).

**3.7 — `.include` vs duplicate step.** Take a use case "Place order" and "Cancel order" that both involve "Verify customer signed in". Show the wrong version (duplicated step as a separate use case with plain association to both) and the corrected version using `<<include>>`. One sentence on why the arrow direction matters.

## Done when

- [ ] I can explain actor vs use case vs system boundary to someone standing up.
- [ ] My library diagram renders, has a boundary, correct relationship directions, and no arrows on actor associations.
- [ ] A written use-case description has numbered alt flows with `3a`-style labels and no UI widget names.
- [ ] I can tell what is not in a use-case diagram without hesitating.
