# Chapter 16 — Adapter

**Part:** Patterns · **Est. time:** 2 h · **Course link:** Modul 2 Steg 2 (Adapter), `example_adapter` + `Painter.jar` & its `doc/` javadoc, Labb 4 inkr. 1

## Goals

- State Adapter's intent verbatim-ish, its participants, and its two flavours: **object adapter** (composition, delegation) vs **class adapter** (multiple inheritance — impossible in Java's single-class inheritance, so object adapter is the Java way).
- Recognise the need for Adapter: "an existing class's interface doesn't match the interface the client needs, and I can't/won't change the existing class."
- Read the course's Adapter example (`example_adapter` → `PaintAdapter`, `Painter.jar`, `TargetClient`): identify Target, Adaptee, Adapter, Client and the delegation path. Connect to Labb 4: adapting an existing drawing engine or your model to what the engine expects.
- Distinguish Adapter from Facade and from a plain wrapper/Decorator (§15's "Related Patterns" reasoning).

## Reading

- GoF Ch. 4 *Structural Patterns* — **Adapter**: Intent, Motivation, Applicability, Structure (both class & object diagrams), Participants, Collaborations, Consequences, Implementation (Java notes), Sample Code, Known Uses, Related Patterns. Full section, ~30 min.
- GoF Ch. 1 §1.6 reminded: pattern application steps. 5 min.
- `ISGC08-examples` → `example_adapter`: read `TargetClient` (runnable), `PaintAdapter`, and the javadoc in `doc/` (double-click `index.html`); the resource lives in `Painter.jar`. Also read the course's notes for Modul 2 Steg 2. 35 min.
- `ISGC08-drawingapi` wiki page (the drawing API and its minimal example) — you'll come back to it for Labb 4. Read for shape of API only. 15 min.
- Lecture slides/screencast for Modul 2 Steg 2. 15 min.

## Cheat sheet

**Intent (GoF)**: *"Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces."* Also known as: Wrapper (but see Related Patterns — "Wrapper" also names Decorator and Proxy).

**Structure — the object adapter (the one you will write)**

| Role | Class | Responsibility |
|---|---|---|
| **Target** | `interface Drawing` (client's expected interface) | the interface the client already uses |
| **Adaptee** | `PaintDevice` (existing/incompatible) | has the useful functionality, wrong method names/signatures |
| **Adapter** | `PaintAdapter implements Drawing`, holds a `PaintDevice` | implements Target by **delegating**, translating calls (renaming, unit/type conversion, parameter adaptation, exception mapping) |
| **Client** | `TargetClient` | depends **only** on the Target interface |

**Collaboration**: `client` calls `target.request()` → `adapter.request()` translates → `adaptee.specificRequest()` → result translated back (if necessary) → `client`. One hop: the client never touches the adaptee.

```
Client --> Drawing (Target)
             ^
     PaintAdapter ---> PaintDevice (Adaptee)
     [implements]     [delegates to]
```

**Class adapter (for the exam, and why not in Java)**: inherits from both Adaptee *and* Target (works in C++ multiple inheritance); in Java classes can only `extends` one class but may `implements` interfaces, so you can't get the Adaptee's implementation that way — **use object adapter**. (Or extend Adaptee and implement Target — that *is* a Java class-adapter-ish variant; then you can't adapt Adaptee subclasses because the adapter IS the adaptee, and you expose all the Adaptee's interface to clients. Mention that trade-off.)

**Consequences**

- *Benefits*: enables reuse of an existing class you can't modify (third-party jar, legacy, another team's library); client code stays clean (depends only on Target); introduces only one extra object/hop.
- *Liabilities*: adapters change the API and may add overhead (extra level of indirection, plus conversions); the adapter must faithfully **translate semantics**, not just names (units, exceptions, default values, edge cases — a recipe for subtle bugs); overuse = a wrapper around everything, hiding that you could just change the Target.

**When NOT to use it**: if you can change the Adaptee's interface directly and everyone who uses it agrees, do that instead. Adapter is for *can't change* (third-party/legacy) or *many clients with a fixed contract* (an interface in the course lab spec).

**Related-pattern reasoning (must be able to say)**

| Pattern | What it changes | Intent | Difference from Adapter |
|---|---|---|---|
| **Adapter** | the **interface** of an *existing* object | make an incompatible interface fit | — |
| **Facade** | nothing about the subsystem — it **simplifies** it | unified, simpler interface to a **whole subsystem** | Facade is *new, simplifying* interface over *many* classes; Adapter is *one* existing class re-fitted |
| **Decorator** | keeps the **same** interface, **adds** responsibilities | transparent extension (no interface change) | Decorator doesn't convert interfaces; same interface in/out |
| **Proxy** | same interface, controls **access** | surrogate (lazy, remote, protected) | Proxy doesn't convert; controls access |
| **Bridge** | separates abstraction from implementation, *designed* variation | "Adapter applied to a *planned* variation" — Adapter makes *existing* things fit usually |

**On the course's "Painter.jar"**: the jar's `doc/index.html` is the API the surrounding code expects or provides (Target-ish); your `PaintAdapter` is the Adapter bridging. Which side is Target is decided by where the *Client* is — the class that shouldn't know about the Adaptee. It's a classic studying mistake to call something an Adaptee when it's the Target — decide from "who calls" (Target is always what the client calls).

## Exercises

**16.1 — Intent & roles from memory.** State Adapter's intent in one sentence, name all 4 participants with responsibilities, and draw (on paper) the object-adapter structure. Then check against the book and mark anything you missed (target/adaptee order, delegation direction, the `implements` vs `extends` relationship).

**16.2 — Course example autopsy (`example_adapter`).** In `example_adapter`: (a) name Target (the interface the `TargetClient` depends on) and the method(s) it declares; (b) name the Adaptee (from `Painter.jar` / its javadoc) and the method(s) actually called; (c) name the Adapter (`PaintAdapter`) and write the delegation in your own words; (d) draw a class diagram of the 4 roles in PlantUML, render & embed; (e) in 2 lines, say what would break if `Painter.jar`'s class were replaced with another jar with a different API. Deliverable: `notes/ch16-example-autopsy.md` + diagram.

**16.3 — Object adapter from scratch.** Toy: a legacy `OldLogger { void writeEntry(String level, String msg); }` you can't modify. Define Target `Logger { void log(String msg); }` and `LoggerAdapter implements Logger` holding an `OldLogger`, mapping `log("hi")` → `writeEntry("INFO", "hi")`. Client `App` takes a `Logger` parameter. Deliverable: compiles; `App` has zero implicit... zero direct reference to `OldLogger`.

**16.4 — Semantic adaptation, not just renaming.** Now the legacy class has `void send(int code, double amountInOre)`; the Target is `Payment { void charge(int cents); }`. Adapt: convert ore ↔ cents correctly, map error codes to exceptions (`IllegalStateException`/your own), and default/handle the "unknown code" case. Write one paragraph: *what would go wrong if you only renamed the method*. (This is the classic adapter bug class.)

**16.5 — Adapter vs Facade exercise.** For the two situations, decide Adapter or Facade and draw the minimal structure (PlantUML is optional): (a) an app uses a new `Inventory` library whose `reserve(sku, qty)` needs to drive your existing `Stockroom.checkOut(code, units)`; (b) the UI needs "printInvoice(order)" and behind it are 5 classes (formatter, template loader, PDF renderer, signer, mailer). For each name the roles. Then a one-sentence contrast for the notes.

**16.6 — Adapter vs Decorator.** Take an interface `Repository { void save(String id, String data); }` with `FileRepository`. In variant A, the requirement is "log every save call"; in variant B, the requirement is "support a legacy class `DbApi.put(byte[] key, byte[] value)`". Which variant is Decorator and which Adapter? Sketch both class structures (one line of Java relationship each is enough) and state the discriminating rule.

**16.7 — Two-way / idempotent adapter check.** In the class diagram for your object adapter, check your arrows: the Client has a dependency on the **Target interface** only; the Adapter has a dependency on the Target *and* on the Adaptee; the Adaptee has no dependency on either. Fix any arrow that violates this, then write one sentence: "if the Adaptee had a dependency on the Target, that would be…" (what principle/pattern?).

**16.8 — Plan the Labb 4 adaption question (no solution).** Re-read the drawing API wiki page (`ISGC08-drawingapi`) for the *public API shapes* only. Write down the **questions you must answer before coding** (not answers): Which interface does the drawing engine expect my elements to provide? Which methods does it call itself (framework/hollywood style) vs methods I call on it? Where would an Adapter sit — between my model and the engine, or do I change my model to match? What can't be wrapped cheaply? Deliverable: `notes/ch16-labb4-questions.md`. Do not design the lab model yet.

**16.9 — Read the book's Implementation section.** In GoF's Adapter Implementation, list the points it makes (object vs class adapter, using an abstract `Target` and `Adapter` base class, how to adapt *parameters*/subclass-set, two-way adapters, what's different when you wrap a *class* you can't subclass). Write two that apply to Java and one that doesn't.

**16.10 — Worksheet row.** Fill the Chapter 12 worksheet for **Adapter**: problem / why naïve fails / verbatim-ish intent / participants / collaborations / 2 benefits + 2 liabilities / alternative ("change the source" or "Facade") / when NOT to use.

## Done when

- [ ] I can state Adapter's intent and draw object-adapter structure from memory with all 4 roles.
- [ ] I can say why class adapter is awkward in Java and what the object adapter trades.
- [ ] I walked `example_adapter` / `Painter.jar` and named Target, Adaptee, Adapter, Client from the *code* perspective.
- [ ] I built an adapter that translated units or errors (semantics, not only names).
- [ ] I can contrast Adapter with Facade, Decorator and Proxy in one sentence each.
- [ ] My `notes/ch16-labb4-questions.md` lists questions to answer before choosing engine adaptation.
- [ ] Worksheet row filled.
