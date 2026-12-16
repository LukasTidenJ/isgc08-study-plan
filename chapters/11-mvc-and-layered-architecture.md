# Chapter 11 — MVC & layered architecture

**Part:** Design · **Est. time:** 3 h · **Course link:** Genomgång 1–3 (MVC, MVC example, MVC + Swing), Labb 1 & 2

## Goals

- Explain Model / View / Controller responsibilities precisely, and how they map to the course's grading requirement: **"Minimal communication between MVC layers — only one class in each part may communicate out of or into the layer."**
- Read the course's own MVC examples (`Example_MVC_Skier`, `Example_MVC_Skier_GUI`) and say what each class is responsible for and which classes cross layer boundaries.
- Model MVC in UML: with a class diagram showing interfaces between layers, and with sequence diagrams per scenario, in both **analysis** and **design** form.
- Explain why a boundary interface is worth the boilerplate (swappable View → Labb 3, testable View, decoupled layers).

## Reading

- Genomgång 1–3 screencasts (in Canvas `Moduler > Screencasts`, posted per the schedule). Notes while watching: 1 slide = 1 bullet.
- Course example repo: <https://github.com/karlstad-business-school/ISGC08-examples> — clone it, open `Example_MVC_Skier` and then `Example_MVC_Skier_GUI`. Read the code of every class once; draw, on paper, which class calls which. 45 min.
- Larman excerpt if available: the chapters' **Model–View separation / Controller** discussion; otherwise any solid MVC article. 20 min.
- For the conceptual history: GoF Ch. 1 §1.1's MVC diagram (`Model`, `View`, `View::update`, `Controller`...). Notice it's the *original* Smalltalk MVC, and compare with the course's layered version. 15 min.

## Cheat sheet

**Responsibilities**

| Layer | Does | Must NOT |
|---|---|---|
| **Model** | domain state, rules, persistence; notifies "something changed" | know about Swing widgets, dialogs, or how it is displayed |
| **View** | renders state, captures user input, shows dialogs; never decides business rules | call the Model directly (go through a boundary class / Controller), own domain data |
| **Controller** | translates user intent into model calls, chooses what the view shows, coordinates | contain rendering code, know the UI's widget-level structure deeply |

**The course's stricter rule** — *minimal communication between layers*:

- Each layer exposes **one gateway class** toward the others. The other classes of that layer are private to it (package-private, or just never imported outside).
- View ⇄ Controller and Controller ⇄ Model interfaces are declared as **Java interfaces** (the labs require "definierade gränssnitt").
- Nobody calls "around" the gateway: not View→Model, not View→Model-internals, not Controller→View's internal widgets.

**Sketch of the shape (generic, not a lab design)**

```
 [ View impl ] --implements--> <<interface>> ViewBoundary
        |                             ^
        | calls                        | calls
        v                             |
 <<interface>> ControllerBoundary ---> Controller impl ---> ModelBoundary <<interface>> <-- Model impl
```

**Why it pays** (you'll reuse these three arguments):

1. **Swappability** — Labb 3 replaces the Swing View with a console View with no Model change (and chooses via a Factory).
2. **Testability** — a fake View/Model implementing a boundary interface can be plugged into a test.
3. **Guarded change** — the one class per boundary is the only place you update when a layer's contract changes.

**UML that proves it**: in the class diagram, put the *interface* boxes on the boundary and draw dependencies from the calling layer to the interface (never to the impl). In the sequence diagram, every message crossing a boundary line must touch the gateway class only.

## Exercises

**11.1 — Layer assignment drill.** For each class/behaviour, say which layer and *which of the three rules it satisfies or violates*: (a) `saveToFile(File)`, (b) `JOptionPane.showConfirmDialog`, (c) `document.isDirty()`, (d) `"the text is now bold"` rendering, (e) `undo()`, (f) `new SwingDocumentView(controller)`, (g) `if (text.length() > 1000) alert()`, (h) reading the file bytes, (i) deciding which menu items are enabled. Justify in one phrase; fix the ones that "want" to sit in two layers.

**11.2 — Read the course's MVC example.** In `Example_MVC_Skier` (then `_GUI`), answer: list every class with a one-line responsibility; identify, for each layer, the single class that crosses the boundary; find one message/sequence from View to Model and note how many hops it takes and which classes it touches. Deliverable: `notes/ch11-example-walkthrough.md` with a table.

**11.3 — Sequence the crossing.** Pick one scenario in `Example_MVC_Skier_GUI` (e.g. something the user triggers) and draw a **design sequence diagram** of it with the real class names. Then check: is your diagram's message names *verbatim* present in the code? Is there any arrow from View straight to Model? Commit as `diagrams/ch11-example-sequence.puml` + `.svg`.

**11.4 — Two MVCs from one scenario (no lab content).** Take the plain scenario "user asks to save a note" for a toy *notes app* and write: (a) a use-case description (from Ch. 3), (b) an *analysis* sequence diagram (conceptual lifelines), (c) a *design* sequence diagram whose lifelines include only one boundary class per layer and whose message signatures match interfaces you name. Captions mark analysis vs design.

**11.5 — Clean vs dirty boundary (refactor in a scratch toy).** Write a tiny 3-class sketch of a "counter app" **wrong**: View calls Model directly and Model calls `label.setText(...)`. Then refactor to: `CounterModel` (state, `increment()`, `getValue()`), `CounterController` (the only class that touches both sides), `CounterView` (renders + forwards events via a listener interface). One paragraph naming every violation you removed and the specific benefit (swappability/testability/guarded change) each removal buys. *Scratch toy only — do not use lab code here.*

**11.6 — Self-review against the "one class per layer" rule.** Take your own (or the example's) design class diagram and draw a *communication matrix*: rows = all classes, columns = all classes, cell = an arrow if a class refers/calls another. Then circle every cell that crosses a layer boundary. Violation = any cell crossing that isn't the designated gateway. Fix and note what changed.

**11.7 — MVC & UML labelling audit.** Which of these would earn marks in Labb 1: (a) a use-case diagram captioned "Class diagram analysis"; (b) a class diagram with `+`, `-` and `List<X>` types but no multiplicities on its associations; (c) two analysis sequence diagrams, one design sequence diagram; (d) a design sequence diagram with an animation frame on a class not in the class diagram; (e) a diagram embedded as a `.puml` code block on GitHub. For each: verdict + fix. (Hint: (c) violates the "one design per analysis" count.)

**11.8 — The three arguments, from memory.** Close your notes, write from memory the three reasons for a boundary interface and explain what breaks in the "wrong" counter sketch above if you swap in a console View.

## Done when

- [ ] I can state the responsibility and forbidden knowledge of all three layers.
- [ ] I walked `Example_MVC_Skier` → `_GUI` and can name each layer's single gateway class.
- [ ] I produced one analysis + one design sequence diagram where the design has exactly one boundary class per layer crossing and real signatures.
- [ ] My communication matrix has no unauthorized cross-layer reference.
- [ ] I did the dirty→clean toy refactor and can name the three benefits.
