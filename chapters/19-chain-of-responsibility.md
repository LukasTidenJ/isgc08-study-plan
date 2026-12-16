# Chapter 19 — Chain of Responsibility

**Part:** Patterns · **Est. time:** 2.5 h · **Course link:** Modul 2 Steg 5 (Chain of Responsibility, branch `example_chain_of_responsibility`, `CheckAuthority` main), Labb 4 VG criteria

## Goals

- State Chain of Responsibility's intent, participants (`Handler`, `ConcreteHandler`, `Client`, and the successor link), collaborations, and consequences.
- Explain the two variants: **"one handler handles it"** (stop when handled) vs **"all handlers get a chance"** (each may handle and/or pass on) — and know that the request *may go unhandled* unless you guarantee a catch-all at the end.
- Read the course example (branch `example_chain_of_responsibility`, `CheckAuthority` has `main`) and **step-debug** it so you can see the chain move.
- Connect to the VG-level lab requirement: moving / deleting / resizing **any** element requires a Chain of Responsibility. Reason about *why* the chain fits hit-testing/gesture routing, without designing the lab's solution.
- Know what a chain costs (no guarantee of handling; debugging can be indirect; chain order is a design decision).

## Reading

- GoF Ch. 5 *Behavioral Patterns* — **Chain of Responsibility**: all sections (Intent → Related Patterns). Note the "Motivation" (a help system / UI event bubbling) — the classic motivation is exactly a UI context. ~30 min.
- `ISGC08-examples` → branch `example_chain_of_responsibility`: `git switch example_chain_of_responsibility`. Read every class, then **step-debug `CheckAuthority`'s `main`** (breakpoint in each handler's `handle`/`handleRequest`; step into; watch the successor hop). 40 min. (Course text: "Detta exempel passar utmärkt för en step-debug så ser ni kedjan i flödet".)
- Modul 2 Steg 5 screencast + slides. 20 min.
- Re-read the Labb 4 VG criteria in the kursplan: "För att klara av dessa features behöver ni introducera en Chain of Responsibility. Valfritt element ska gå att flytta… radera… förändra storlek…". 10 min.
- Optional: refactoring.guru Chain of Responsibility page. 10 min.

## Cheat sheet

**Intent (GoF)**: *"Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it."* (Also Known As: Chain of Command.)

**Participants**

| Role | Responsibility |
|---|---|
| **Handler** | interface/abstract class: declares `handleRequest(req)`; optionally implements the **successor link** (holds a `successor : Handler`, default implementation forwards to it) |
| **ConcreteHandler** | handles the requests it is responsible for; otherwise **forwards** to its successor (if it has one) |
| **Client** | initiates the request to *some* handler on the chain (often the first/head); **does not know** how many or which handlers will run |

**Two ways to link (structure)**

1. **Successor in the Handler base class** (classic GoF): `Handler` has `successor` field + default `handleRequest` forwards; concrete ones call `super` or forward explicitly on "not mine".
2. **Client assembles the chain via a list**: `List<Handler> chain` or each handler receives its next in a `setNext(Handler)` builder call. (Composition; the chain becomes configurable in one place — a Factory can build it, ch. 15.)

**Collaborations**: client → `handler1.handleRequest(req)`. Each node either **handles** (returns a result / performs the action) or **forwards to `successor`**. If none handles and there is no catch-all, the request falls off the end (returns null/void/nothing) — *decide and document* what "unhandled" means. Whether forwarding stops after the first handler depends on the variant.

**Variants**

| | Stop at first handler | All get a chance (pipeline) |
|---|---|---|
| Behaviour | "who is responsible for this?" | "everyone may act / add to the result" |
| Return | a result; `null` = unhandled | accumulates (e.g. `boolean` "any handled" or combined result) |
| Example | a click routed to the first element that contains the point; approval limits (manager → director → CEO) | event filter chain, logging/validation stages, middleware |
| Watch out | order of the chain is now semantics: "most specific first" | every handler must be safe to run; order matters differently |

**Consequences**

- *Benefits*: reduces sender↔receiver coupling (the sender doesn't know which handler will deal with it); lets you add/remove handlers flexibly and change the chain at runtime (configurable via a list/Factory); "who handles what" can follow object structure (like a tree of elements).
- *Liabilities*: **no guarantee the request is handled** (must add a catch-all or accept a default); behaviour can be hard to trace/debug (the flow depends on the data and on chain order); having a **successor pointer in every handler** costs memory/indirection and, in a deep chain with recursion, stack depth; order becomes a hidden dependency — changing order can change behaviour silently; if many handlers do "a little", reasoning about total effect is hard.

**Relation to the patterns you know**

- **Composite**: a chain over a *tree* of objects is the natural way to say "route the request to the first child that can handle it / down to leaves" — Composite's structure + Chain of Responsibility's routing. (Think about a nested drawing: hit-test a point through groups of groups — you'll meet this in the VG work.)
- **Decorator**: same "wrap with a successor" structure, but Decorator always does its thing and calls the wrapped one for *behaviour*; CoR may *stop*.
- **Command**: a CoR handler is often handed a Command *object* (request as object), which lets the client queue/log it and lets handlers be added uniformly.
- **Template Method**: `Handler`'s "if I can't handle, forward to successor" is a template-method-ish skeleton that subclasses specialise.
- **Interpreter/events**: UI event bubbling (Swing doesn't bubble like the DOM, but `InputMap`/`ActionMap` lookups and container focus traversal are chain-like) — GoF's Motivation is exactly a UI help/event scenario.

**Designing a chain: the questions to answer (paper first)**

1. What **is the request**? A point? a gesture (press/drag/release with anchor)? a "delete this element"?
2. What **is a handler**? A single element? A group/composite? A tool/mode? — and do *leaves* and *composites* both participate?
3. **Order**: most specific→most general? first hit in draw order (topmost object first), or last drawn first? (Overlapping elements!)
4. What means **"handled"**? What's returned to the controller (an element? a boolean? a modified model? a command to undo)?
5. Who **builds the chain** and when (each click / each gesture / once and traversed by a recursive walk)? Where does the client keep the "current drag" state?
6. What do **unhandled** requests do (silently nothing? a status message? a fallback handler)?
7. How do you **test** order and "stop"? (A toy: 3 handlers with a fake printing chain — verify who runs for each input.)

## Exercises

**19.1 — Intent & participants from memory.** Write the intent in one sentence; list Handler/ConcreteHandler/Client + successor responsibility; draw the structure from memory (Handler has successor → Handler of the same type; concrete handlers forward). Check GoF and fix what you missed (esp. "sender doesn't know" and "may go unhandled").

**19.2 — Course example autopsy + step-debug log.** After switching to `example_chain_of_responsibility`: (a) list every handler class and the exact condition under which each "handles" its `CheckAuthority` request; (b) name the successor field/method and what happens if no handler handles; (c) record a **step-debug trace** for two different inputs: for each, the order handlers were called, who handled, who forwarded, the final returned result. Put the trace in a table (handler | called? | handled or forwarded | result). (d) In one sentence, which participant is the "client" and who build the chain? Deliverable: `notes/ch19-debug-trace.md`.

**19.3 — Class + sequence diagram of the course example.** Draw a PlantUML class diagram of the branch with the successor relationship (`Handler <|-- ConcreteHandler`; `Handler --> Handler : successor`), and a **sequence diagram** for one input showing the self/tail calls down the chain and the return. Render both, embed with captions. This gives you a template for the oral exam: "show the chain in the flow".

**19.4 — Build a toy chain (approval).** Domain: **expense approval** — `TeamLead` handles ≤ 1 000, `Manager` ≤ 10 000, `Director` ≤ 100 000, else unhandled. Use the *successor-in-base-class* variant (`abstract Handler` holds successor; a `setSuccessor`). Test cases: 500, 5 000, 50 000, 500 000 (unhandled — make sure you see the "falls off the end" behaviour, then decide what you'll do: add a `CFO` catch-all, or return a result object). Deliverable: code + output. Then rewrite the chain assembly as a client use and note: what changes to add a new `VP` handler? How about changing order?

**19.5 — Variant 2: everyone gets a chance.** Toy: **document validation pipeline** — `NotEmpty`, `MaxLength(100)`, `NoControlChars` each `check(String) : boolean`; chain them so *all* run and collect every failure message (use a `List<String> problems` result or pass a context object). Compare with the stop-at-first behaviour: what would the stop variant report? Then write 2 lines: which variant does *more* natural work for (a) hit-testing one click and (b) validating a form — and why.

**19.6 — Order matters: prove it.** In 19.4, reorder the chain to Director → Manager → TeamLead and test 500. Then explain in 2 sentences *why* the result changed (the first handler that "can" handles it now swallows it — the CoR semantics depend on order). State the rule for choosing order in an approval chain ("least authority that may handle, first") and the analogous rule for "topmost element first" hit-testing.

**19.7 — Chain + Composite: paper design.** Toy: a **nested UI** of `Panel`s and `Button`s (Panel contains Panels and Buttons). Click at (x, y): a `Panel` asks its children (in reverse z-order) "can you handle this click at (x,y)?", forwarding to its own successor if none did; a `Button` handles if the point is inside its bounds. Sketch: (a) the Handler interface (`handleClick(Point p) : boolean`?), (b) the class/participant relationships, (c) the traversal as a sequence diagram for one click (client → root panel → child panel → button → handled back). Then list 3 lines: how does a *handler at a composite node* differ from a *handler at a leaf*? **Toy only — not the lab's model.**

**19.8 — "No guarantee" and failure semantics.** For your 19.4 chain: enumerate 3 ways the request can vanish (no successor set on the head; a handler forgets to forward; catches and swallows) and for each the test that would catch it. Then decide a project rule: "every chain ends in a catch-all handler / returns `Optional<Result>` / throws" — pick one and justify in a sentence.

**19.9 — Read the book's Comprehension/Implementation points.** From GoF's Implementation section of CoR, list the notes it gives (successor link in the Handler vs in the client; representing requests as objects; simple forwarding; **not** automatically a linked list of pre-built nodes — composite structure can do it) and mark the 2 you will actually follow in code.

**19.10 — My VG-feature notes (questions + criteria only, no design).** Write, from the kursplan's VG criteria: (a) the exact three capabilities required (move, delete, resize an element) plus the trigger for each (mousePressed + drag for move; selecting + delete function; drag in a corner for resize); (b) why the *spec* says Chain of Responsibility is required for these — what is being routed to whom, conceptually? (c) a list of **7 design questions you must answer before coding** (toy questions: what is a "handle", what does "handled" return, overlapping elements, group/leaf, drag state ownership, what the chain is rebuilt per gesture, undo?), (d) the 2 failure modes from 19.8 applied to your future chain. **Questions and criteria, not answers — do not draw the lab's design.** Deliverable: `notes/ch19-vg-questions.md`.

**19.11 — Worksheet row + updated bridge.** Fill the Ch. 12 worksheet for **Chain of Responsibility**. Then revisit `notes/ch14-grasp-to-gof.md` and update all five rows with what you now know (which GRASP each pattern embodies; which variation it protects). This table is your oral-exam skeleton.

## Done when

- [ ] I wrote CoR's intent/participants/structure from memory and corrected it.
- [ ] I step-debugged `CheckAuthority`, logged the handler order for two inputs, and named the client + chain builder.
- [ ] I drew a class diagram + a sequence diagram of the example chain and can explain the call flow.
- [ ] I built a toy chain, saw an unhandled request fall off the end, and chose a failure semantics.
- [ ] I reordered the chain and explained why order is a hidden dependency.
- [ ] I sketched (paper) how a Composite tree can route a point request through Chain of Responsibility, and listed leaf vs composite handler differences.
- [ ] I wrote the VG criteria + my 7 design questions without designing the lab.
- [ ] Worksheet row filled and the GRASP→GoF table updated.
