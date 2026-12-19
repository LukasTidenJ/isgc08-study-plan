# Oral exam simulator — ISGC08

Adversarial practice for the **muntlig examination** on Labb 4 (both increments), done in **Eclipse**.
Companion to [lesson 20](lessons/20-lab-track-and-oral-exam.md) — that lesson tells you *what* to prepare; this file makes you *answer* it out loud, under interruption, until it's automatic.

**30 questions** with answer skeletons · **25 rapid-fire drills** · a **25-minute mock exam script** · a **scoring tracker**.

> Every question marked *Your code* must be answered with **class names from your own Eclipse project**. Before your labs are built, answer with a toy or the course example; the week before the exam, re-answer with your classes. If you can't name the class, you don't know the answer yet.

---

## How to run the simulator

```
for each question:
  1. Read it aloud. Start a 90-second timer.
  2. Answer ALOUD, no notes, no looking at the answer skeleton. Record it (phone voice memo).
  3. Check yourself against the skeleton: mark each element you hit. Score 2 / 1 / 0.
  4. Listen back once. Cut filler ("liksom", "typ", "alltså", "some kind of"). Note the ONE missing element
     and a 5-word flashcard for it.
  5. Re-answer that question the next day before moving on.
```

**Scoring rubric** (per question):

| Score | Means |
|---|---|
| **2** | Hit: the *key idea* + *named participants/classes* + *what breaks without it* + *one benefit and one liability from your code* (+ pointed at the class in Eclipse when the question is about your code) within time |
| **1** | Correct but missing one required element, or vague on names, or ran over time with filler |
| **0** | Recited an adjective ("it's flexible") without a mechanism, invented a participant, or didn't know the verbatim-ish intent |

**Target before the oral exam:** every *Your code* question at 2, every pattern-theory question at ≥1, and **25 of 30 at 2**. Anything at 0 goes on the flashcard list and gets a second pass the next day.

**Three rounds**

- **Round 1 (after Ch. 12–19, before/while building Labb 4):** questions in Parts A, C, D only, with toys/course examples as "your code". You're testing the pattern knowledge.
- **Round 2 (after Labb 4 inkr. 1 and inkr. 2 respectively):** re-answer *Your code* questions with real class names. Re-record. This is where the score jumps.
- **Round 3 (final week):** full timed run **in question order** + one live mock (Part E script) + rapid-fire bank until it's under 3 seconds per answer.

**The answer template that scores** (from Ch. 20, memorise): *Intent one-liner → named participants with role labels → the naïve design / what breaks without it → one benefit + one liability from your code → point at the concrete class in Eclipse.*

**When you don't know:** don't bluff. Say: *"I'm not certain — from what I remember it's X, and I'd verify by checking §Y of the GoF chapter / the participants table."* That's an honest 1. Guessing a mechanism confidently is the only answer that truly costs you.

**When interrupted** mid-answer with *"why?"* or *"what if…?"* — you're being tested on that, not on finishing your script. Pause, answer the question asked, then continue. Practise this in the mock; it's the most common way a scripted answer collapses.

---

# Part A · Foundations & vocabulary (Q1–Q5)

### Q1 — What is a design pattern?
*Theory · 60 s*

**Answer skeleton**
- A **named, proven solution to a recurring design problem in a given context**.
- Not code, not a library, not an algorithm: it **describes** roles/relationships of classes and objects — responsibilities and collaborations — plus **consequences** (trade-offs) and when it's applicable.
- The **name** gives designers a shared vocabulary ("use a Facade here") and makes comparison of designs possible.
- GoF catalogue: **23 patterns** in three families, described in a standard format so you can read it like a spec.

**Escalation:** "So why does the name matter?" → one word communicates a whole collaboration + known trade-offs.
**Weak answer:** "a reusable solution/template you can copy", "a well-tested code snippet", "the best way to write a class".

### Q2 — When would you *not* use a pattern? What is a pattern *not*?
*Theory · 60 s*

**Answer skeleton**
- Not a finished design, not a silver bullet: applying one **without a reason adds indirection, classes and remoteness**.
- Use it when there's a **real variation point** or a change you need to absorb (Protected Variations) — otherwise the simplest thing that works (YAGNI/KISS).
- From GoF §1.6: reading a pattern twice is necessary for a reason; the book warns that patterns may complicate designs and that not every pattern is needed or even correct for the problem.
- In my code: I'd point to one pattern I kept because of a named variation, and — if honest — one I'd remove/simplify with another week.

**Escalation:** "Name a pattern in your architecture you could remove without losing anything." (Good answers exist — be ready to name one and say what you'd lose and gain.)
**Weak answer:** "patterns are always better than no patterns."

### Q3 — Which families does GoF group patterns into, and why?
*Theory · 60 s*

**Answer skeleton**
- **Creational (5)** — *about object creation / decoupling "which concrete class do I instantiate?"*: Factory Method, Abstract Factory, Builder, Prototype, Singleton.
- **Structural (7)** — *about how classes and objects are composed into larger structures*: Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy.
- **Behavioural (11)** — *about responsibilities and communication between objects*: Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor.
- Course focus: **Factory** (Creational), **Adapter, Composite, Facade** (Structural), **Chain of Responsibility** (Behavioural). That's 5 of 23; the rest are recognition-level for me.

**Escalation:** "Which family is Observer/Strategy/Proxy?" (Behavioural / Behavioural / Structural.)
**Weak answer:** listing the families without a one-line "about".

### Q4 — How is a GoF pattern described, and why does that order matter?
*Theory · 75 s*

**Answer skeleton**
- **Intent** → **Also Known As** → **Motivation** (the nasty example that shows why the naive design hurts) → **Applicability** → **Structure** (the participants UML) → **Participants** (role → responsibility) → **Collaborations** (who talks to whom) → **Consequences** (benefits *and* liabilities) → **Implementation** → **Sample Code** → **Known Uses** → **Related Patterns**.
- Structure alone is **misleading**: it's the same boxes whether or not the pattern makes *your* change easier. The behaviour is in Collaborations, and the engineering judgement is in Consequences ("what gets easier/harder for future change").
- I read the intent + motivation *before* the structure, then do my own sketch, then compare with the Sample Code.

**Escalation:** "Recite the intent of Composite." (See rapid-fire.)
**Weak answer:** reading only the Structure and Sample Code and calling it "understood".

### Q5 — GRASP vs GoF — what's the difference and how do they relate?
*Design · 60 s*

**Answer skeleton**
- **GRASP** = *General Responsibility Assignment Software Patterns*: heuristics/answers to **"who should get this responsibility?"**, always applicable during any design (Information Expert, Creator, Controller, Low Coupling, High Cohesion, Polymorphism, Pure Fabrication, Indirection, Protected Variations).
- **GoF** = **named structural solutions** to specific recurring problems, with concrete participants, structures and consequences.
- **Relation**: GoF patterns *satisfy* GRASP principles — Facade = Indirection + Low Coupling + Protected Variations; Factory = Creator + Protected Variations; Adapter = Indirection + Low Coupling; CoR = Indirection/Low Coupling.
- In my code: the responsibility choices inside the pattern participants (who does the work in the facade, who creates the view) were made with Expert/Creator.

**Escalation:** "Which GRASP is *not* a responsibility-assignment rule?" → Low Coupling and High Cohesion are *evaluative criteria*, and Don't-talk-to-strangers guidance.
**Weak answer:** "GRASP is the simpler patterns, GoF the harder ones."

---

# Part B · Your architecture, walked (Q6–Q10) — *Your code*

### Q6 — Give me the two-minute tour of your Labb 4 architecture.
*Your code · 2 min*

**Answer skeleton** (rehearse the order; make it a story from the outside in)
- **Layers**: Model (elements + composite + persistence + facade), Controller, View, and the app/startup class. One class per layer boundary.
- **The door**: Facade as the only Model entry point; `X` is the boundary interface between Controller and View.
- **What's inside Model**: element abstraction, concrete leaves, composite container holding `List<…>`, and where the drawing engine sits (adapted / behind an Adapter `Y`).
- **The path of one action**: listener in View → Controller method → Facade → Model → `repaint()`.
- **The VG feature**: the Chain of Responsibility holds the handlers that route point/gesture requests; order is `…`.
- **Wrap**: "The three things I'd point at if you asked *why*: Facade boundary, Composite tree, CoR for move/delete/resize."

**Escalation:** "Point." → You must open the class diagram or the package tree and hit every class you named. No hand-waving at "the model".
**Weak answer:** listing classes with no flow, or not naming the boundary class.

### Q7 — Walk me through exactly what happens when I click to draw a circle, or drag an element.
*Your code · 90 s*

**Answer skeleton**
- **Draw**: `JButton`/mouse event → View's listener → **View calls Controller** (boundary interface) → Controller calls the **Facade** with a goal-named method → Facade creates the element / asks the composite to add it → returns result → View `repaint()` → `paintComponent` asks the model (via facade) to draw/reads elements → engine draws.
- **Drag**: `mousePressed` on canvas records the anchor in the **Controller** (gesture state, not in the paint method) → `mouseDragged` sends a "move by (dx,dy)" request → **Chain of Responsibility** routes it to the element that owns the hit (order: topmost/most specific first) → handler mutates its coordinates → returns "handled" → `repaint()`; `mouseReleased` commits.
- **Key points to say**: where the drag state lives and why; which layer owns the geometry change; that the View does no rule-deciding.
- **Be ready to live-breakpoint** the chain and step through it while narrating the handler order.

**Escalation:** "What if the point is over two overlapping elements?" → first handler that reports handled wins; order defines semantics; I chose *topmost-drawn-first* and tested it.
**Weak answer:** "the view calls the model directly", "the button updates the shape".

### Q8 — Where is your Facade, and what does it hide?
*Your code · 75 s*

**Answer skeleton**
- Names: **Facade class** `F`, its **client** (controller/view), and the **hidden classes** behind it (composite/leaves, persistence, engine adapter, VG chain entry point).
- Methods are **client-goal named** (`saveToFile(path)`, `addElement(…)`, …), take/return abstractions — not internals (`getChildrenOfNode`).
- **What it hides**: the tree representation, how persistence works, how the engine is adapted, how requests are routed. Changing any of those touches `F` only.
- **Why not a god class**: only one audience (the controller); methods private to goals; if a second audience appeared, I'd add a second facade rather than widen this one.
- **What breaks without it**: every layer would import Model internals; one engine/format change ripples everywhere.

**Escalation:** "Is that method a goal or a getter? Why is it on the facade?" → be ready to defend or admit it's too low-level.
**Weak answer:** "the facade is just the main class of the model".

### Q9 — Which classes would you touch to add a new element kind (say, a triangle)?
*Your code · 90 s*

**Answer skeleton**
- Expected list: **a new leaf class** implementing the element interface + implementing the engine side (draw through the engine's interface or an Adapter) → plus **the one creation site** (factory / shape-selection switch in controller, if I have one) → possibly the drawing engine impl.
- **What should NOT change**: the composite (it loops over the abstraction), persistence if it serialises per-element data generically or needs one new case (be honest: my format does X), the controller except the selection mapping, the view except the palette button.
- Say **which design property** makes this local: polymorphism + Open/Closed + Composite's uniform treatment.
- If your persistence *does* need per-type code, **say so** — that's the honest answer, and describe the factory/hook you'd add.

**Escalation:** "Do it now, live." → Watch where you navigate; say what you're doing. Even if slow, naming the boundary that keeps the change small is the point.
**Weak answer:** "just add a subclass" without tracing the creation and persistence sites.

### Q10 — Which classes would you change to replace the Swing View with a console View?
*Your code · 60 s*

**Answer skeleton**
- Only: **the new View implementation** (implements the view boundary interface) + **the startup/app class** where the view is selected (my factory lives there) — the app code that *chooses* the view is the one knowing about concrete views; after that the Controller talks to the interface.
- **Untouched**: Model, Facade, Controller. If I had to touch Model, my boundary leaked — that's the Labb 3 lesson.
- Mention: Labb 3 is exactly this experiment; I did it (or: I will), and the concrete thing that stayed identical is `…`.
- Pattern name: this is **Protected Variations** behind an interface (plus **Factory** if selection is involved, and **Dependency Inversion**: layers depend on abstractions).

**Escalation:** "Where is the interface? Show me the method signatures your console view must implement." → point at the interface in Eclipse and name them.
**Weak answer:** "the model has to change to support the console".

---

# Part C · Pattern by pattern (Q11–Q22)

### Q11 — Why was a Factory the right pattern for choosing the view at startup (Labb 3)? Which flavour, and why?
*Theory + your code · 90 s*

**Answer skeleton**
- Problem: startup must decide **which concrete View** from a runtime choice (GUI vs console); without it the setup code `new`s concrete classes / `if`s on the choice → the *chooser* is everywhere and every new view edits it; client depends on concretes.
- Intent-mechanism: a factory **centralises** the knowledge "which concrete class implements the product"; the client only knows the **product interface** (the view boundary) and a name/value for the choice.
- **Flavour — pick and defend**:
  - *Simple Factory* (static method/switch or map): natural for two fixed views, one place to add a view; liability: editing the factory for a new view (mild OCP violation), static hard to substitute in tests.
  - *Factory Method* (abstract `Creator` + subclasses overriding the creation hook; `operation()` uses the product): product only known to creators; liability: a creator subclass per family, and **someone still has to pick the creator**.
  - *Abstract Factory*: only worth it when you create **families of related products**; overkill for one product (view) unless the view came with a matching controller set.
- **What the client still knows and why that's fine**: the *entry point* must read the choice (argument/config) and call the factory — that is the unavoidable decision point, moved to one place.

**Escalation:** "Could the choice come from config? Then where does the `new` live?" → factory (or a map of factory suppliers), never the controller.
**Weak answer:** "a factory makes the code cleaner", or not knowing which flavour they wrote.

### Q12 — What are the trade-offs of using a Factory?
*Theory · 60 s*

**Answer skeleton**
- **Benefits**: decouples client from concrete products (client depends on the Product interface only); localises creation knowledge (one place to change); supports subdivision of responsibility: creators define the "when", subclasses/factory define the "what".
- **Liabilities**: the chooser still needs some knowledge (config/entry point); adding a product edits a simple/abstract factory (or adds creator subclasses); extra indirection for one-off `new`; static factories can't be overridden/replaced (test seams suffer); an Abstract Factory for a new *kind* of product touches the abstract interface and every concrete factory.
- **In my code**: which factory, which cost I accepted, and what I'd need to add a 3rd variant.

**Escalation:** "When is `new` in the controller the right answer?" → when the concrete type never varies per situation and no substitution/test seam is wanted — plain `new` is simpler.
**Weak answer:** only benefits, no liabilities.

### Q13 — Factory Method vs Abstract Factory — difference and when each?
*Theory · 75 s*

**Answer skeleton**
- **Factory Method** *("define an interface for creating an object, but let subclasses decide which class to instantiate")*: one product, inheritance hook. `Creator` declares `factoryMethod(): Product`; `ConcreteCreator` returns the concrete; `Creator.operation()` uses the Product abstractly.
- **Abstract Factory** *("provide an interface for creating families of related or dependent objects without specifying their concrete classes")*: one factory object with several `create…()` methods; one `ConcreteFactory` per **family**; products come in matching sets.
- **Discriminator**: one varying product created by a *subclass hook* vs a *family* of related products created together as a consistent set.
- **Consequences contrast**: AF guarantees you never mix families; adding a *new kind of product* changes the abstract factory and **all** concrete factories. FM: new product = new creator subclass (plus the chooser), but family consistency isn't enforced.
- **In JDK**: `Collection.iterator()` is a Factory Method (collections return their iterator); a `DocumentKit`/cross-toolkit widgets is the AF shape.

**Escalation:** "Which one would you use if views came in families (view + its controller)?" → AF, but only if the set really varies together.
**Weak answer:** "Abstract Factory is just a factory with more factories."

### Q14 — Explain your Adapter: Target, Adaptee, Adapter, Client. What breaks without it?
*Your code · 90 s*

**Answer skeleton**
- **Intent** (GoF): convert the interface of a class into another interface clients expect; lets classes work together that couldn't otherwise because of incompatible interfaces.
- **Roles with class names**: `Target` = the interface my code depends on (`…`); `Adaptee` = the existing/foreign API (the drawing engine class `…` or an existing model class); `Adapter` = `… implements Target`, holds an Adaptee and **delegates**, translating names **and semantics** (units, defaults, exceptions, parameters); `Client` = the class that calls only the Target.
- **Delegation in one sentence**: `client.target.request()` → adapter translates → `adaptee.specificRequest(…)` → result translated back.
- **Why not just change the Adaptee**: it's third-party/engine/jar or other clients depend on it — can't change.
- **Without it**: the client (or whole model) couples to the foreign API; an engine swap means changing everything; or you'd be forced to shape your model around the engine.
- **Cost**: extra indirection + semantic translation is where bugs hide → I tested the translation (values/units/errors).

**Escalation:** "Which side is the Target?" → the side the *client* calls; decide from "who calls", not from which class looks fancier.
**Weak answer:** calling the engine the Adapter, or no Client named.

### Q15 — Why an object adapter rather than a class adapter (in Java)?
*Theory · 60 s*

**Answer skeleton**
- **Object adapter**: the adapter **holds** an Adaptee reference and implements Target by **delegation**. Java-friendly: works with Adaptee *subclasses* too (any instance), single inheritance stays free for the adapter's own hierarchy, cleaner separation.
- **Class adapter**: the adapter **inherits** from both Adaptee and Target (multiple inheritance, C++ style) — Java can't `extends` two classes; the closest is `extends Adaptee implements Target`: inherits Adaptee's implementation (no extra delegation hop) but then you *are* the Adaptee (adapting a subclass requires a new adapter per subclass, and the Adaptee's whole interface is exposed to clients).
- **Consequence of object adapter**: extra delegation hop, can't override Adaptee behaviour by inheritance (if you need to, put logic in the adapter/decorate the adaptee), but flexible and substitutable.
- **Choice**: mine is an object adapter because …

**Escalation:** "When would the delegation hop be a problem?" → performance-sensitive inner loops; not relevant at UI scale — and still, changing behaviour means wrapping.
**Weak answer:** "Java doesn't support multiple inheritance" alone, without the consequence.

### Q16 — Adapter vs Facade — one sentence each + the discriminating question.
*Theory · 45 s*

**Answer skeleton**
- **Adapter**: *convert* the interface of **one** existing class so a client's **expected** interface is satisfied — one class re-fitted, same functionality, different method surface. Target is what the client already calls.
- **Facade**: provide a **unified, simpler, higher-level** interface to a **subsystem of many classes**, so clients don't deal with its internal choreography. It *doesn't convert* anything; it *simplifies and decouples*.
- **Discriminator**: "Is the client blocked by a *mismatched* interface on **one** class (→ Adapter), or by the *complexity* of **many** classes (→ Facade)?" Adapter changes shape for compatibility; Facade adds a doorway for convenience and layering.
- In my course: Adapter = engine↔model compatibility; Facade = the Model-boundary doorway.

**Escalation:** "A facade over one class?" → that's just an indirection/wrapper — likely no pattern needed; a facade over a subsystem, by definition, fronts several classes.
**Weak answer:** "Facade is a front and Adapter is a wrapper" (no converting vs simplifying).

### Q17 — Explain your Composite: Component/Leaf/Composite, the recursion, and its trade-off.
*Your code · 90 s*

**Answer skeleton**
- **Intent** (GoF): compose objects into tree structures to represent part-whole hierarchies; let clients treat **individual objects and compositions uniformly**.
- **Roles**: `Component` = the common element abstraction (`…`); `Leaf` = leaf elements (line/rectangle/circle: `…`); `Composite` = the container (`…` holds `List<Component>`) representing a whole drawing/group; **Client** = the renderer / controller / facade.
- **Recursion**: `draw()` on the composite `for each child → child.draw()`; leaves draw themselves; recursion stops at leaves. `add`/`remove` (and any child management) live per transparency choice.
- **Why the client benefits**: the client calls `draw()` on *one* `Component` and never asks "is this a group?"; new leaf types don't change the container.
- **Trade-offs**: benefits — recursive hierarchies of any depth, uniform client, open for new leaf/composite kinds; liabilities — hard to restrict tree structure (e.g. "only these children allowed" — needs extra checks), can make `Component` fat (transparent variant forces `add` on leaves), need to guard against cycles/self-add and mutable child exposure; deep recursion.
- **In my code**: how I stored children (`List<…>`, order = draw order), the guard I added, whether `children()` is unmodifiable.

**Escalation:** "So how does the client know when it's a leaf?" → it doesn't have to; that's the point. If *some* client needs to know, my composite would make it explicit (safe variant) or use a type check — I chose ….
**Weak answer:** "it's a tree" without saying **who treats what uniformly**, or no recursion mention.

### Q18 — Transparent vs safe composite — which did you choose and why?
*Theory + your code · 75 s*

**Answer skeleton**
- **Transparent**: `add/remove/getChild` are declared on `Component` → *any* component can be used uniformly; leaves must reject child ops (throw `UnsupportedOperationException` or no-op). Consequence: `Component` is fat; misuse is a runtime error; client code is uniform.
- **Safe**: child management lives only on `Composite` → leaves can't be misused at compile time; but clients must check/cast to `Composite` before adding → less uniform, `instanceof`/cast creeps in at the *construction* site.
- **Which fits this code**: if the tree is built in one place (a loader/factory in the facade/controller) the **safe** variant keeps `Component` lean; if clients (UI, controllers) may manipulate any element uniformly, **transparent** wins.
- **My choice** `…`, and one sentence of defence tied to where construction happens.

**Escalation:** "If a leaf throws on `add`, what exception and why that one?" → an unchecked exception with a message, e.g. `UnsupportedOperationException("leaf")`; document, test it.
**Weak answer:** not knowing which one they implemented.

### Q19 — What dangers does a tree of elements have, and how did you guard?
*Your code · 60 s*

**Answer skeleton**
- **Self/ancestor cycles**: `group.add(group)` or `outer.add(inner); inner.add(outer)` → infinite recursion. Guard: reject `null`, reject `this`, reject an ancestor/descendant references (`isAncestor` walk); test both.
- **Encapsulation of children**: returning the internal `List` lets a client add an unmanaged child (invariant break) / remove a node with a dangling reference. Guard: return `List.copyOf(...)`/unmodifiable view; mutate through methods only.
- **Draw order** is semantics (overlap → topmost = last drawn). Guard: ordered `List` + documented order + a test.
- **Deep recursion / large trees** — practical depth is small here, but mention it; a cycle guard protects from stack overflow too.
- **Persistence**: saving/loading must reconstruct the tree exactly (structure + per-element attributes) — round-trip test.

**Escalation:** "Show me the test for a cycle." → have one; or say how you'd write the 5-line test.
**Weak answer:** "it's a tree, trees have no issues."

### Q20 — Facade's trade-offs — how do you keep yours from becoming a god class?
*Theory + your code · 75 s*

**Answer skeleton**
- **Benefits**: shields clients from subsystem classes; weak coupling subsystem↔client (change internals freely); one entry point per layer → layering; clients need no low-level knowledge.
- **Liabilities**: can **collect every method** and become a bloated god class; hides useful low-level features or must expose them (bloat); extra indirection for clients that need full power.
- **Mitigations (mine)**: methods are **client-goal named** and one audience (controller); internals stay hidden (package-private where possible); don't re-export every getter; if a new audience appears → second facade, not wider one; if the facade grows a second reason to change → split it (cohesion).
- **What it's worth**: Indirection + Low Coupling + Protected Variations in GRASP terms.
- **Alternative**: no facade, clients use subsystem directly → coupling; or per-use-case facades.

**Escalation:** "So which method on your facade is the weakest (too low-level) and why is it there?" → have an honest answer.
**Weak answer:** listing the benefits only, or "a facade is a class that calls other classes."

### Q21 — Why did the VG features need a Chain of Responsibility? Show me.
*Theory + your code · 2 min*

**Answer skeleton**
- **VG criteria**: move (mousePressed hold + drag), delete (select with pointer + delete function — button or key), resize (grab a corner + drag, mousePressed). Spec: *"to manage these features you need to introduce a Chain of Responsibility."*
- **Intent** (GoF): avoid coupling the sender of a request to its receiver by giving **more than one object a chance to handle** the request; **chain** the receivers and pass the request along until one handles it.
- **Why it fits here**: the thing that must act (which element?) is not known by the sender (the controller/listener); the elements are a **tree** (composite) with unknown structure; "who handles this point/gesture?" is a routing question over that tree → the sender shouldn't walk/`instanceof` the tree itself.
- **Participants**: `Handler` = element abstraction (declares handling; holds/forwards to successor or the tree does the routing); `ConcreteHandler`s = leaves (handle if the request is theirs) and composites (forward to their children, in order); `Client` = controller/facade initiating the request at the root. Order = **topmost/innermost first**, so overlapping elements resolve deterministically. "Handled" = result returned to controller (which element, whether the move applied).
- **Demo**: step-debug, call order, one request handled, one falling through.
- **Liabilities**: **no guarantee it's handled** (needs a fallback/catch-all or defined "nothing" result); order is a hidden dependency (reordering silently changes behaviour); flow is hard to trace in your head → demo/debug is the answer; successor pointer/deep recursion costs.

**Escalation:** "What if I drag over two elements / what if I resize from a corner that also lies in another element?" → first in order that can handle (hit test + corner test); if it can't (not a corner), forward; I tested overlapping order.
**Weak answer:** "it's a chain of ifs", "because the spec said so", or it's implemented as an `if/else` in the controller (that's the thing the pattern replaces).

### Q22 — What happens if nothing handles a request in your chain, and how do you know?
*Theory + your code · 60 s*

**Answer skeleton**
- The GoF liability: **there is no guarantee** a request gets handled — with no successor on the end, it falls off the chain (returns null/void/nothing).
- **My semantics**: `…` (choose: a guaranteed catch-all handler at the tail; a `Result`/`Optional` return distinguishing "not handled"; or throwing). Say what the controller does with "not handled" (e.g. status message, no-op, nothing crashes).
- **How I know**: a test with a point outside all elements returns "unhandled" and leaves the model unchanged; plus the trace of a mis-built chain: forgetting to set the successor on the head → every request vanishes → the test catches it.
- **Failure modes**: (1) head has no successor; (2) a handler forgets to forward; (3) handler swallows exceptions/requests; (4) order puts a too-greedy handler first. Each has a test (or a rule).
- **Rule I follow**: every chain is assembled in **one place** (the facade/tree root) and every chain ends in a defined endpoint.

**Escalation:** "Could a handler both handle and forward?" → the GoF notes both "one handler handles" and "all handlers get a chance" variants; for hit-routing I stop at first; for a pipeline (validation) both run.
**Weak answer:** "nothing happens" with no test / never considered it.

---

# Part D · UML & modelling (Q23–Q26)

### Q23 — What is the difference between an analysis model and a design model, and why have both?
*Theory + your diagram · 75 s*

**Answer skeleton**
- **Analysis**: problem-domain vocabulary (Customer, Order — or your lab's concepts); associations, multiplicities, relationship attributes; *no* implementation types; validates the problem with the domain expert; conceptual classes only.
- **Design**: solution vocabulary (interfaces, controllers, boundaries, concrete classes): visibility `+ - #`, **Java types on every attribute**, **full method signatures**, relationships → interfaces/implementations (realisation, dependency); validates against the code.
- **Why both**: analysis lets you check the requirements without premature implementation bias; design is what you build. Traceability between them is the proof you modelled the *same* problem; the bridge is where your patterns enter (boundary interfaces, factories, composites only appear in design).
- **In Labb 1**: I have both, labelled (caption names type + phase), and each analysis scenario has a matching design diagram.
- **Rule for me**: an attribute without a datatype in a design diagram is a defect; a conceptual class with `List<X>` in the analysis diagram is a smell (belongs in design).

**Escalation:** "Point at a box that exists in both and show the difference." → show analysis `Order` with `quantity` association attribute vs design `OrderLine` with `- quantity : int` and full signatures. (Or your equivalent.)
**Weak answer:** "design is more detailed."

### Q24 — Show me a design sequence diagram of X; why does it look like that?
*Theory + your diagram · 90 s*

**Answer skeleton** (use X = the scenario they pick — have one ready for a *save*, a *draw*, and a *drag/delete*)
- **Lifelines are real classes from my design class diagram** (`:DocumentView`, `:DocumentController`, `:DocumentModelFacade`…) — same names, same as the code.
- **Messages are method signatures** (`+ saveToFile(path : Path) : boolean`) — I can point from an arrow to the method in Eclipse.
- **Structure**: activation bars show who's working; synchronous solid calls with dashed returns; a self-message where the object handles its own step.
- **Fragments**: `alt` for branching on a **guard condition** (e.g. save failed → `showError`;  success → `showSaved`), `opt` for "maybe", `loop` for repeating; each with a condition written, no empty `alt`.
- **Layer rule**: every line crossing a layer boundary touches **the one boundary class** for that layer (the facade / the view boundary); no View→Model shortcut.
- **What it proves**: the interaction is fully specified at method level (who creates whom, what's returned, how failure is reported), consistent with the class diagram and the code.
- **Compare**: my analysis version for the same scenario has conceptual lifelines/intents and its own design twin (at least one design per analysis).

**Escalation:** "Where does the View learn about a failure?" → a return + the controller/view boundary call (show it); "Who creates the element?" → show the `create` message and who calls the factory/facade.
**Weak answer:** lifelines like ":System"/":DB" in a *design* diagram, or messages that don't exist in code.

### Q25 — Why must every analysis sequence diagram have at least one design sequence diagram?
*Course rule · 60 s*

**Answer skeleton**
- An **analysis** sequence diagram captures a **use-case scenario's** interaction in conceptual terms — it says *what happens*, validated against the requirements (the "who does what to whom, at a goal level").
- The design diagram is the **realisation**: concrete classes/method signatures/returns/error flows from the design class model. Without it, the scenario is never actually designed — the class diagram only states structure, not behaviour.
- **The course's counting rule** makes the mapping auditable: **at least one design sequence diagram per analysis one** — the count forces you to realise every scenario you modelled. (Labb 1 spec: "you must have at least one design sequence diagram for every sequence diagram you have in analysis.")
- **My repo**: analysis count = `N`, design count = `M` (M ≥ N), with names paired `analysis-sequence-<scenario>` / `design-sequence-<scenario>` and captions.

**Escalation:** "Which design diagram realises your analysis 'Save As'?" → name it; show that its lifelines are design classes.
**Weak answer:** "because it's required" with no notion of realisation/traceability.

### Q26 — What do your UML lines and arrows mean? (multiplicity, composition, realisation, dependency…)
*Theory + your diagram · 75 s*

**Answer skeleton** — be able to point at a real example for each of these:

| Notation | Meaning | Read rule |
|---|---|---|
| `A "1" -- "0..*" B` | association; **multiplicity reads from the *other* end** | one A may be linked to zero-to-many B; each B to exactly one A |
| `A o-- B` | **aggregation** — "has-a", parts can outlive the whole | weak ownership |
| `A *-- B` | **composition** — parts belong to the whole, whole controls lifecycle | strong ownership: one B per owning A at a time |
| `A <\|-- B` | **generalisation** (`B extends A`) | solid line, hollow triangle |
| `A <\|.. B` | **realisation** (`B implements A`) | dashed, hollow triangle |
| `A ..> B` | **dependency** — transient use, e.g. a parameter/`new` | dashed, open arrow |
| `A --> B` | **navigability** — A has a reference to B | open-headed solid arrow |
| role label `: owns >` | the name of the end (the field name) | combined with `>` = navigable in that direction |

- **Rule I apply**: every attribute has a type; every method a full signature; multiplicities at both ends of every association; role labels when the role isn't obvious; no unsupported arrows ("if I can't defend it, I remove it").
- **Multiplicity examples**: one-to-one, one-to-many (`1` ↔ `0..*`), many-to-many (realised in code by a collection on one side + a join/association class — not a single field), `1..*` = at least one.

**Escalation:** "Read me this one, from the *other* end." → slow down, say the sentence ("each B is linked to exactly one A…").
**Weak answer:** not reading multiplicities from the other end, or calling every association "has-a".

---

# Part E · Engineering judgement & live changes (Q27–Q30)

### Q27 — If you had to remove one pattern from your design, which would it be, and what breaks?
*Your code · 90 s*

**Answer skeleton**
- Pick one honestly and trace the consequence:
  - **Adapter** removed → client/engine couple to each other's API; engine swap = broad edits; or model shaped around engine API.
  - **Facade** removed → layers call Model internals; every change ripples; "one class per layer" impossible.
  - **Composite** removed → client code branches on type (`instanceof`/switch) to draw/iterate; adding an element touches every traversal; groups impossible/awkward.
  - **Factory** removed → the view choice `if/switch + new` lives at the entry point (and wherever else a concrete is needed); test substitution harder.
  - **CoR** removed → the controller walks the tree/hit-tests with `instanceof`, or branches per gesture; move/delete/resize spread into the controller; the spec's VG requirement fails.
- Then: **what you'd gain** (fewer classes/less indirection/less code) and **what you'd lose** (the variation the pattern protected). This is the "consequences" muscle the examiner wants.
- **Answer style**: "I'd remove X; its job was protecting variation Y; removing it moves Y's complexity to Z; since Y is (likely) to change / is required by the spec, I kept it."

**Escalation:** "So was any pattern unnecessary?" → if yes, say so and what you'd suggest instead; examiners respect a justified "this one is borderline".
**Weak answer:** "I'd remove all of them, they're just extra classes" (misses the consequences) or refusing to choose.

### Q28 — Which principles does this design lean on? Show a class that would violate SOLID without your structure.
*Design + your code · 90 s*

**Answer skeleton**
- **GRASP evidence**: Information Expert (operation on the class with the data), Creator (who `new`s the elements — the composite/loader), Controller (the controller receives system events; the facade boundary is the delegation point), Low Coupling/High Cohesion (boundary interfaces + goal-named facade), Polymorphism (drawing/hit-testing via the element abstraction, not `instanceof`), Pure Fabrication (the loader/persistence/adapter class isn't a domain concept — it's invented to keep the elements clean), Indirection (facade + boundary interface), Protected Variations (what each abstraction shields).
- **SOLID evidence**: **OCP** — new element kind = new leaf, not edits to traversals; **DIP** — controller depends on facade/view boundary abstractions, model depends on the element abstraction; **SRP** — view renders, controller organises, model holds rules; **LSP** — every element/leaf can be used wherever a `Component` is expected (my leaves don't throw on `draw`); **ISP** — narrow boundary interfaces per role rather than a fat one.
- **Where it's weakest**: name the class with the most reasons to change (a fat controller? a fake facade?). Honest self-critique scores.
- **Say the "what would break"**: e.g. if the controller held `List<Leaf>` instead of the abstraction, adding a grouped element breaks it.

**Escalation:** "What's the Single Responsibility of your Facade? Why isn't it 2?" → "the Model-layer's boundary: it speaks on behalf of the whole model, but each method maps to a client goal; splitting would create two audiences" — or admit the split you'd do.
**Weak answer:** reciting SOLID acronyms with no class names.

### Q29 — Live change: add a new element kind (or a new save format / a new gesture). Talk me through it as you go.
*Your code, Eclipse · 5–10 min*

**Answer skeleton** — practice the *narrative*, not the speed:
- Say the plan first: "add leaf class `Triangle`; implement the element interface's draw + geometry; add the creation mapping at the single factory/selection site; persistence: my format encodes type via X so add one case / it's generic so nothing; update the palette button; then test: draw, save, reload, drag, delete, resize."
- Navigate **along the boundary**: element abstraction → leaf → creation site → facade (if the API changes) → controller mapping → view button.
- Narrate what *didn't* need to change and why (that's the design claim being verified): "the composite is untouched because it loops over the abstraction."
- If the engine has a fixed API for shapes: either implement/adapt; note the Adapter implication.
- **If you discover a leak** (one boundary class needed changing for a change that should be local): say it out loud — it's the best answer you can give. "My facade leaks X; the fix would be Y."

**Escalation:** "Now add it *without* touching the controller." → that's a design improvement (factory / registry / supplier map). Wire it, or say what you'd do and how long.
**Weak answer:** silently editing files with no commentary, or having to change 6 unrelated classes and not noticing.

### Q30 — Name a liability of a pattern *from your code*, and how you mitigated it.
*Your code · 60 s*

**Answer skeleton** — pick from real ones you lived through; be concrete:
- **Facade bloat** → goal-named methods, one audience, hidden internals; watch: weakest method.
- **CoR unhandled requests** → defined "unhandled" semantics + tail/rejection + test; watch: order as hidden dependency.
- **Order/overlap in the chain** → documented topmost-first, test with overlapping elements.
- **Composite cycle/encapsulation** → reject null/this/ancestor, unmodifiable children, deterministic draw order.
- **Adapter semantic bugs** → translate units/defaults/exceptions consciously and test the translation, not just the rename.
- **Factory chooser still knows** → accepted and isolated to the entry point; if it grows, config/map.
- **Extra indirection cost / test reach**: how you test through the boundary (fake view/model or driving the facade) instead of mocking internals.
- **Finish** with the sentence: "so the liability is real but bounded; if requirement X changed, I'd revisit Y."

**Escalation:** "What would you do differently with a week more?" → pick 2 concrete things (one design improvement, one test), not "more time".
**Weak answer:** "there are no downsides" or a generic textbook liability not in your code.

---

# Rapid-fire bank — one-line answers, drill until automatic

Say the answer in ≤10 seconds, no notes. Shuffle order; if any take >3 s, it goes on a flashcard.

| # | Prompt | Answer |
|---|---|---|
| R1 | Intent of **Composite** | Compose objects into tree structures for part-whole hierarchies; clients treat individual objects and compositions **uniformly** |
| R2 | Intent of **Adapter** | **Convert** the interface of a class into another **clients expect**; classes work together that otherwise couldn't |
| R3 | Intent of **Facade** | **Unified, simpler (higher-level)** interface to a **set of interfaces** in a subsystem |
| R4 | Intent of **Chain of Responsibility** | Avoid coupling sender to receiver by giving **more than one object** a chance to handle; chain them and pass the request until one handles it |
| R5 | Intent of **Factory Method** | Interface for creating an object, **subclasses decide** which class to instantiate; defer instantiation to subclasses |
| R6 | Intent of **Abstract Factory** | Interface for creating **families of related/dependent objects** without specifying concrete classes |
| R7 | GoF catalogue counts | **23** = 5 Creational + 7 Structural + 11 Behavioural |
| R8 | Which family: Adapter? Factory? CoR? | Structural · Creational · Behavioural |
| R9 | Name 5 creational patterns | Factory Method, Abstract Factory, Builder, Prototype, Singleton |
| R10 | Name the course's 5 GoF focus patterns & families | Factory (Creational); Adapter, Composite, Facade (Structural); Chain of Responsibility (Behavioural) |
| R11 | Who is the **Client** in an Adapter diagram? | The class that calls the **Target** interface |
| R12 | Adapter's Target is decided by…? | The side the **client calls** |
| R13 | Adapter vs Facade in one question | *Mismatched interface of one class → Adapter; complexity of many → Facade* |
| R14 | Decorator vs Composite in one question | **One** wrapped same-interface component adding behaviour → Decorator; **holds many** children, uniform treatment of whole/part → Composite |
| R15 | Which GRASP pattern does a **Facade** mostly satisfy? | Indirection + Low Coupling + Protected Variations |
| R16 | Which GRASP does **Factory** satisfy? | Creator + Protected Variations (+ Low Coupling) |
| R17 | GRASP **Information Expert** | Assign responsibility to the class that **has the information** needed |
| R18 | GRASP **Creator** criteria (order) | B contains/aggregates/records/closely uses/has init data for A |
| R19 | GRASP **Controller** | Assign receiving a **system event** to a class representing the system or a use-case handler |
| R20 | GRASP **Pure Fabrication** | Invented class, **not a domain concept**, to keep cohesion high and coupling low |
| R21 | GRASP **Protected Variations** | Identify points of instability → shield behind interface/indirection |
| R22 | GRASP **Polymorphism** (rule) | Give behaviour to the implementations of the type variation; let the client call polymorphically, not `if/switch` on type |
| R23 | `A "1" -- "0..*" B` — read it | Each A links to 0..* B; each B links to exactly 1 A |
| R24 | Filled vs open diamond | **Filled** = composition (owned, lifecycle) · **open** = aggregation (has-a, shared) |
| R25 | Solid triangle? Dashed triangle? | Generalisation (`extends`) · Realisation (`implements`) |
| R26 | Dashed open arrow vs solid open-headed arrow | Dependency (transient use) vs navigability (reference) |
| R27 | Which pattern will **BufferedReader** be? **InputStreamReader**? | BufferedReader = **Decorator** (same Reader interface + buffering); InputStreamReader = **Adapter** (byte stream → character stream) |
| R28 | Which GoF pattern does `Comparator` exemplify (if asked)? | **Strategy** (a swappable algorithm object) — different; GoF structural/behavioural split |
| R29 | Pattern's **Consequences** section is… | **Benefits AND liabilities** against future change — the engineering judgement part |
| R30 | What is "program to an interface"? | Depend on the abstraction/contract, choose the concrete implementation elsewhere |

---

# Mock oral exam script (25 minutes)

For a **study partner** (examiner role) or for you recorded-alone (`timer` + self-marking). Candidate: Eclipse open on the project, class diagram tab open, README open, a debug configuration with a breakpoint ready in a CoR handler.

**Examiner rules**

- Politely **interrupt** with *"why?"* / *"what if…?"* at least 3 times. Never accept an adjective without a class name: *"which class?"*
- Ask the candidate to **point at the class in Eclipse** whenever they name a pattern participant.
- One *"what if I changed requirement X?"* per pattern.
- Time-box: when the candidate drifts past 2 minutes on one question, stop them and mark it 1.
- Close with the intended verdict and the 3 weakest answers.

**Script**

| Min | Examiner does | What good looks like |
|---|---|---|
| 0–3 | *"Show me the app. Draw one of each element, change thickness and colour, save, close, reopen."* | Runs; loads the saved drawing at start; save on exit; no fumbling with the environment (Ch. 20 rehearsal paid off) |
| 3–6 | *"Walk me from that mouse press to the shape appearing. And from a drag to the shape moving."* | Listener → Controller → Facade → Model/Composite → repaint; CoR route for drag; where drag state lives |
| 6–10 | *"Draw your architecture on the whiteboard from memory. Point at the boundary classes."* | Layers, one class per boundary, Facade + view boundary named; Core keeps Model free of UI |
| 10–16 | *"Which patterns did you use? For each: why, and what breaks without it?"* (interrupt "why?" twice) | Q6, Q14, Q17, Q21 skeleton content with class names + a liability from own code |
| 16–21 | *"Show me the VG features. Now explain the chain: who handles, what happens if nobody does, what if I drag over two elements?"* | Q21, Q22; step-debug trace narrated; reorder consequence known |
| 21–25 | *"One trade-off of your Factory? One thing in GoF Ch. 1 you remember? …"* + *"What would you do differently with a week more?"* | Q11/12, Q1/Q4, Q30; finish stands up |

**Self-marking after the mock**

- Which answers scored 0? → flashcards, re-answer tomorrow (round rules above).
- Did any "why?" interrupt derail you? → practise answering the *question asked* then resuming, on those exact questions.
- Did you point at Eclipse, or talk into the air? → next run: every pattern claim gets a click.
- Did you hit the 2-minute limit without the "what breaks without it" line? → cut the story, lead with the mechanism.

---

# Tracker

Copy to your notes repo, one line per question. **Do** = date last answered aloud; score per rubric.

| # | Topic | Round 1 (pattern knowledge) | Round 2 (your classes) | Round 3 (timed/final) | Flashcard note |
|---|---|---|---|---|---|
| Q1 | What is a design pattern |  |  |  |  |
| Q2 | When not / what not |  |  |  |  |
| Q3 | GoF families |  |  |  |  |
| Q4 | How GoF describes a pattern |  |  |  |  |
| Q5 | GRASP vs GoF |  |  |  |  |
| Q6 | 2-min architecture tour |  |  |  |  |
| Q7 | Click/drag → screen |  |  |  |  |
| Q8 | Your Facade, what it hides |  |  |  |  |
| Q9 | New element kind |  |  |  |  |
| Q10 | Swap View |  |  |  |  |
| Q11 | Factory for view choice |  |  |  |  |
| Q12 | Factory trade-offs |  |  |  |  |
| Q13 | Factory Method vs Abstract Factory |  |  |  |  |
| Q14 | Your Adapter roles |  |  |  |  |
| Q15 | Object vs class adapter |  |  |  |  |
| Q16 | Adapter vs Facade |  |  |  |  |
| Q17 | Your Composite + recursion |  |  |  |  |
| Q18 | Transparent vs safe |  |  |  |  |
| Q19 | Tree dangers & guards |  |  |  |  |
| Q20 | Facade trade-offs vs god class |  |  |  |  |
| Q21 | Why CoR for VG |  |  |  |  |
| Q22 | Unhandled request |  |  |  |  |
| Q23 | Analysis vs design model |  |  |  |  |
| Q24 | Explain a design sequence diagram |  |  |  |  |
| Q25 | Design ≥ analysis count |  |  |  |  |
| Q26 | UML arrows/multiplicities |  |  |  |  |
| Q27 | Remove a pattern: what breaks |  |  |  |  |
| Q28 | Principles & violations |  |  |  |  |
| Q29 | Live change |  |  |  |  |
| Q30 | A liability from your code |  |  |  |  |

*Skeletons follow the GoF intents and the course's own rules; wording "verbatim-ish" is intentional — the intent lines are what examiners recognise. Figures for Labb 4 come from the kursplan; always defer to the course tree if it updates.*
