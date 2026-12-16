# Chapter 5 — Sequence diagrams

**Part:** Foundations · **Est. time:** 2.5 h · **Course link:** Modul 0 Steg 1 tutorial 2; Labb 1 (analysis + design sequence diagrams)

## Goals

- Draw sequence diagrams that show **messages between objects over time**, including the MVC layer boundaries.
- Distinguish analysis-level vs design-level sequence diagrams, and know the course rule: **at least one design sequence diagram per analysis sequence diagram**.
- Use lifelines, activation bars, synchronous vs return messages (`-->>`), `alt`/`opt`/`loop` fragments, `create`/`destroy`, self-messages — and avoid turning them into flowcharts.

## Reading

- PlantUML sequence diagram (full): <https://plantuml.com/sequence-diagram> — cover *Basic*, `->` vs `-->`, `activate`/`deactivate`, `alt`/`else`/`end`, `group`, `loop`, `create`, `ref`. 35 min.
- Course tutorial 2 sequence part + the screencast(s) for Genomgång 3 if available. 20 min.
- In `ISGC08-examples` (once cloned): open the design-model example referenced by Labb 1 and study **its single design sequence diagram** — notice how it aligns its lifelines to the MVC layers and names each message. 25 min. (Reading a reference diagram is not solving the lab.)

## Cheat sheet

**The metal model**

- **Lifeline**: `object : Class` (design — real class name) or `:ClassName` (analysis — role, often unnamed).
- **Message** (solid arrow `->`): a method call; labeled `methodName(params)` in design, or intent phrase in analysis ("open file").
- **Return** (dashed `-->`): the reply. Don't draw a return for every helper — only where it clarifies.
- **Activation bar**: `activate`/`deactivate` = the object is busy. Use it to show nesting and ownership.
- **Self message**: `obj -> obj : validate()`.
- **Fragments**: `alt`/`else` = mutually exclusive condition, `opt` = if, `loop` = repeat, `break`, `ref` = other diagram.
- **create/destroy**: `create Member` then a message to its lifeline; `destroy` at the end.
- **Layer rule**: columns should map to the layers — View, Controller, Model, plus boundary/data objects. In design, keep **one boundary class per layer communicating across the layer boundary** (the course's "minimal communication between MVC layers"; exactly one class in each part may talk in or out of it).

**Analysis vs design sequence**

| | Analysis sequence | Design sequence |
|---|---|---|
| Lifelines | conceptual roles (":Order") | actual classes from the design class diagram ("`OrderPanel`", "`OrderController`", "`OrderModel`") |
| Messages | user-language intents | real method signatures (`saveToFile(path : Path) : boolean`) |
| Timing | "the system records it" | explicit call chain, who calls whom, what is returned |
| Detail | one per use-case scenario | one per analysis scenario, plus MVC crossing and any pattern participants |

**Rule of the course**: every analysis sequence diagram needs **at least one** design sequence diagram. If your analysis diagram has 3 scenarios, you need 3 design diagrams. Name them clearly: `analysis-sequence-<scenario>.puml`, `design-sequence-<scenario>.puml`, and caption them.

**PlantUML skeleton (a toy "save" scenario in MVC shape)**

```plantuml
@startuml
actor User
participant ":View" as V
participant "c : Controller" as C
participant "m : Model" as M
User -> V : click save
V -> C : onSaveRequested()   ' analysis: "request save"
activate C
C -> M : saveDocument() : boolean
activate M
M --> C : saved
deactivate M
alt failure
  C --> V : showError(msg)
else success
  C --> V : showSaved()
end
deactivate C
@enduml
```

Keep the diagram readable: 5–9 lifelines max, fit the scenario, don't draw code line by line — draw *responsibilities and crossings*.

## Exercises

**5.1 — Sequence vocabulary recall.** Without looking: define lifeline, activation, synchronous message, return message, alt, opt, loop, self-message, create/destroy. One sentence each + its PlantUML notation. Then verify against the docs.

**5.2 — Trace a scenario from text.** For **an ATM withdrawal** (scenario: "card holder withdraws cash, sufficient funds"), write the numbered steps, then turn them into an *analysis* sequence diagram with a handful of conceptual lifelines (`:ATMCardHolder`, `:ATM`, `:Bank`) plus `<--` returns where meaningful. Render, embed, caption *analysis · sequence · withdraw cash*.

**5.3 — Add alternative flow.** Add an `alt` fragment for "insufficient funds" and an `else` branch, plus an `opt` for "receipt requested". Keep same lifelines. Commit updated render. Then list, in two lines, what the `alt` fragment *replaces* if you wouldn't use it (a separate diagram).

**5.4 — Analysis → design pair.** Pick one scenario and produce both `analysis-sequence-*.puml` and `design-sequence-*.puml` where the design version maps the conceptual lifelines onto classes from a design class diagram. Show: method signatures on messages, return types, activation bars, at least 3 MVC layer crossings. Then run the **course compliance check**: exactly one design sequence diagram per analysis one? Do the participants match classes from your design class diagram — same names, same method names?

**5.5 — One boundary per layer.** Take the design diagram from 5.4, and list for each layer transition *which class* is allowed to cross. If you find two classes from the same layer being called/calling across the boundary, redraw so one clearly does it, and write one sentence why that rule reduces coupling.

**5.6 — What's wrong here?** Given a diagram (draw it or sketch) where (a) a message arrow points straight from View to Model bypassing the Controller, (b) the View computes the file path, (c) the Model calls the View's methods directly, (d) there is an `alt` with no guard/given condition, (e) a lifeline appears for an object that's never created nor messaged, (f) every helper method is a separate arrow. Say the fix and the design principle it's protecting.

**5.7 — Self-message & loop drill.** For **a music player auto-advancing at end of track**, draw a diagram with a `loop` fragment over "play next track", a self-message `pollPosition()` or `seek(0)`, and a `create` for a `Track`/`PlaybackSession`. Render and commit. Keep it under 6 lifelines.

**5.8 — Consistency audit between models.** Put your design class diagram and design sequence diagram side by side and make a small table: every class in the sequence diagram appears in the class diagram? Every method called exists with that exact signature on the class? Every object created (`create`) is constructed by a message that exists? Record discrepancies in `notes/ch05-consistency.md`.

## Done when

- [ ] I can draw lifelines, sync/return/self messages, activation, alt/else, opt, loop, create/destroy from memory.
- [ ] I have at least one complete analysis→design sequence pair with captions and matched method names.
- [ ] In my design diagrams, only one class per layer crosses a layer boundary.
- [ ] I ran the consistency audit against a class diagram and fixed at least one mismatch.
- [ ] All rendered images are embedded in markdown that renders on GitHub.
