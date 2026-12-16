# Chapter 18 — Facade

**Part:** Patterns · **Est. time:** 2 h · **Course link:** Modul 2 Steg 4 (Facade), `example_MVC_Skier_GUI`, Labb 4 inkr. 1 & 2 ("Använd Facade för kommunikationen mellan Model och övriga skikt i en MVC")

## Goals

- State Facade's intent, participants (only 2: Facade + subsystem classes; client is external), and its role as a **simplifying, decoupling front** to a subsystem.
- Explain how the course uses Facade: the *one boundary class* between the Model layer and the rest of the MVC app (and see it *in* `Example_MVC_Skier_GUI`'s View part, where the course says it's "used full out").
- Distinguish Facade from Adapter, Mediator, Proxy, and from "just a god class".
- Know Facade's consequences: shields clients from subsystem changes, encourages subsystems to be self-contained — but can become a bloated exposure point and you must keep the subsystem's internal classes package-private/out of clients' reach to actually get the benefit.

## Reading

- GoF Ch. 4 — **Facade**: all sections (Intent → Related Patterns). Pay attention to "Motivation" (a subsystem with many classes that clients need to use for one simple task), Structure, Consequences, and the Related Patterns note distinguishing Facade from Adapter. ~30 min.
- **Re-read the course's Material on Steg 4** and `ISGC08-examples` → `Example_MVC_Skier_GUI`: look at the **View** part — find the class that acts as the Facade and the classes behind it. Note that the course explicitly says Facade is used "fullt ut" there. 35 min. (Also revisit `Example_MVC_Skier` for the non-GUI contrast.)
- Modul 2 Steg 4 screencast/slides. 15 min.
- Optional: refactoring.guru Facade page. 10 min.

## Cheat sheet

**Intent (GoF)**: *"Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use."*

**Participants**

| Role | Responsibility |
|---|---|
| **Facade** | knows which subsystem classes are responsible for a request; delegates client requests to the right subsystem objects; may compose a workflow across several of them |
| **Subsystem classes** | implement functionality; **know nothing about the facade**; handle work for whatever client calls them |
| (Client) | talks to the facade, not to the subsystem |

```plantuml
@startuml
Client --> Facade
Facade --> "SubsystemA" : does part of the task
Facade --> "SubsystemB"
Facade --> "SubsystemC"
@enduml
```
Clients also *can* still use subsystem classes directly if they need to (Facade doesn't outlaw direct use). Subsystem classes don't point back at the Facade.

**Collaborations**: client sends one request to the facade → facade translates it into several subsystem calls in the right order, combines results → returns a simple result. The client doesn't do the multi-step choreography.

**Consequences** (memorise both sides)

- *Benefits*: (1) **shields clients from subsystem components** — clients are coupled to only the facade; (2) **promotes weak coupling** between the subsystem and its clients, letting you change subsystem internals (or swap engine) without touching clients; (3) **layering**: defines one entry point per layer — exactly the "one class in each layer may communicate out/in" requirement in the lab specs.
- *Liabilities*: (1) a facade can become a **god class** that knows and re-exports everything; (2) it can **hide useful low-level functionality** or bloat with every new feature ("does everything" and "does too much" together), so evolve it carefully / consider per-use-case facades or multiple small facades; (3) extra indirection for clients that *already* need the low-level access.

**Facade vs the neighbours (distinguish in one sentence each)**

| | Facade | Adapter | Mediator | Proxy | (Decorator) |
|---|---|---|---|---|---|
| Wraps | **a subsystem** (many classes) | **one** existing class | **colleagues** that talk to each other | one object, same interface | one object, same interface |
| Purpose | **simplify** access, decouple | **convert** interface | reduce many-to-many coupling *between peers* | **control access** | **add behaviour** |
| Direction | client → facade → subsystem | client → adapter → adaptee | peers → mediator → peers | client → proxy → subject | wraps same-type |
| Interface offered | a **new, simpler** one | the **expected** one | peers talk via mediator | **same** as subject | **same** as component |

**Facade and MVC in the labs**: the course put one Facade per layer boundary — "only one class in each part may communicate out of or into the layer". Read the Model-side Facade for Labb 4 as *the* allowed door between Model and Controller/View: it exposes the few operations the app needs (load, save, add/remove/select element, ...) and **hides** all the Model's classes (composites, leaves, adapters, persistence). Note the design question: the facade is the *narrow public API of the layer*, not a copy of every internal class's public methods.

**Design rules to avoid a god Facade**: methods are named for *client goals* ("saveToFile(path)"), not internals ("getChildrenOfNode"); return types are abstractions already in your boundary interfaces; internal classes stay package-private where possible. If it grows a second "audience", that's a second facade.

## Exercises

**18.1 — Intent + roles from memory.** Write the intent in one sentence; draw the 3-part structure (client/facade/subsystem with 3 subsystem classes); list 2 benefits + 2 liabilities. Then check GoF and fix. Deliverable: `notes/ch18-recall.md`.

**18.2 — Walk the course's Facade in `Example_MVC_Skier_GUI`.** In the View part (per course text), identify: the facade class, the 2–3 classes behind it, and the *client*s that talk to it. Then: (a) draw a PlantUML class diagram for those classes with dependency arrows (client → facade, facade → subsystem classes, **none** subsystem → facade); (b) find one multi-step choreography the facade performs (several subsystem calls for one client request) and write it as 3 bullets in order; (c) answer: which class is the only one allowed across the View boundary, and what would go wrong if the client also called one of the subsystem classes directly? Deliverable: notes + diagram + implement answer (no lab content).

**18.3 — Facade from scratch (toy).** Domain: **home theater** (classes: `Amplifier`, `DvdPlayer`, `Projector`, `Lights`, each with 2–3 realistic methods like `on()`, `setVolume(int)`, `play(String)`, `dim(int)`, `focus()`). Build a `TheaterFacade` with exactly three goal-named methods: `watchMovie(title)`, `endMovie()`, `pauseMovie()` — each doing correct sequencing (lights dim → projector → amp → dvd play; reverse on end). The test client must mention **no** subsystem class. Deliverable: compiles; a printed log; and count: how many subsystem calls per client goal?

**18.4 — Keep it narrow, avoid the god facade.** Starting from 18.3, someone asks to add 8 "utility" methods (`getAmpVolume()`, `getProjectorFocus()`, `listDvdChapters()`, ...). Write the two versions (or a decisive plan): (a) a god facade with all 11 methods; (b) splitting into `TheaterFacade` (goals) + optional sub-facades and leaving the rest to direct subsystem use. Then write 3 lines: which clients need which, and why "Facade is not a ban on direct access". Name the phenomenon when methods accumulate (bloated facade / low cohesion).

**18.5 — Facade vs Adapter vs Mediator — classification drill.** Six situations; name the pattern (or "none") and give the discriminating fact: (a) legacy `OldPrinter.print(String)` must satisfy my `DocumentSink.submit(Doc)`; (b) a chat room lets 20 `User`s message each other via one `ChatRoom` object; (c) a client needs "export report" which touches template loader, formatter, signer, mailer; (d) a `LazyImage` loads the real image on first `draw()`; (e) a `PaymentService` wraps 4 unrelated vendor classes behind `charge()/refund()`; (f) a shape wrapper adds a border to any shape's `draw()`. One sentence of "because" each.

**18.6 — Layering proof by communication matrix.** Take the MVC toy from Ch. 11 (or the `Skier_GUI` design) and make the communication matrix again, now labelling a Facade at every layer boundary. For each boundary: name the Facade, list the classes behind it, and list every arrow that crosses. Then write one paragraph: how is the Facade doing the work of *Indirection* + *Low Coupling* + *Protected Variations* (GRASP), and which of those would be lost by removing it?

**18.7 — Blueprint a Facade boundary (paper only, no lab code).** For a generic "document app" toy in your notes, write the Facade's **signature list you would need** — as goal-named methods — for these client goals only: open a document, save, report unsaved changes, create a new document. Every method: visibility, return type, typed parameters (e.g. `+ loadDocument(path : Path) : boolean`). Then add a one-line rule you will follow: "a facade method's name is a **client goal**, not a data getter". Deliverable: `notes/ch18-facade-api-sketch.md` — sketch only, **not** the lab's API.

**18.8 — Worksheet row.** Fill the Ch. 12 worksheet for **Facade**: problem / why naïve fails / verbatim-ish intent / participants / collaborations / 2 benefits + 2 liabilities / related-pattern contrasts / when NOT to use (already tiny subsystem, clients need full power, you'll just re-export everything).

## Done when

- [ ] I can write Facade's intent, structure, 2 benefits, 2 liabilities from memory.
- [ ] I found and explained the facade in `Example_MVC_Skier_GUI`'s View and drew its dependency diagram with no back-arrows.
- [ ] I built a toy `TheaterFacade` whose client mentions no subsystem class, and counted the choreography.
- [ ] I can argue against a god facade and split goals from getters.
- [ ] I classified Adapter/Facade/Mediator/Proxy/Decorator situations correctly with a discriminating fact.
- [ ] I can explain how a layer-boundary Facade satisfies Indirection + Low Coupling + Protected Variations.
- [ ] Worksheet row filled.
