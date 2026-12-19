# 20 — Lab track, self-review and oral exam

**Goal:** Put everything together: a working plan for Labb 1–4, the self-review gates, and a rehearsed oral exam.

**Before this:** lessons 01–19 (use the checkpoints in [`labs/`](../labs/README.md) as you go)

**Time:** 2 h planning/review, plus the lab work itself

---

> **Start in 2 minutes:** Open [`labs/README.md`](../labs/README.md) and look at the five lab pages — decide which one you'll work on next. That's enough for today's start.

## The idea

The labs are where the course is won, and the oral exam is the **one** part that is actually graded against your code. This lesson is the meta layer: what to do, in what order, what to check before you call a lab finished, and how the oral exam works.

**The map** (from the kursplan):

| Lab | You produce | Graded? | Use after |
|---|---|---|---|
| Labb 1 | Complete UML model of a text editor — analysis + design, in a GitHub repo as markdown | no (practice) | lesson 05 |
| Labb 2 | Implement Labb 1: MVC text editor, files, menus, shortcuts | no | lesson 10 |
| Labb 3 | Clone Labb 2 → console View chosen at startup by a Factory | no | lesson 14–15 |
| Labb 4 inkr. 1 | Model layer of a drawing program: Composite + Facade + persistence + engine | **oral exam basis** | lesson 15–16 |
| Labb 4 inkr. 2 | Controller + Swing View; VG: move/delete/resize with Chain of Responsibility | **oral exam basis** | lesson 19 |

**The four moves for each lab:**

1. **Copy the requirements** from the spec into `REQUIREMENTS.md` with `- [ ]` boxes and a traceability table (requirement → diagram/class/method).
2. **Write your questions** before designing (question list, not answers — you did this in lessons 16, 17, 19; keep doing it and take them to supervision/tillfällen).
3. **Design small, review early**: smallest diagram/code that answers one requirement → commit → expand.
4. **Self-review** against the gates below, then commit/push with messages that say what changed.

**The diagram gate (Labb 1 and every design diagram)**

- [ ] Every diagram: name + caption saying **type** and **analysis/design**; rendered image embedded, `.puml` committed.
- [ ] Use-case: boundary, actors outside, use cases inside, plain association lines, few and justified includes/extends.
- [ ] Design class diagram: every attribute typed, every method a full signature, relationship attributes shown, multiplicities at both ends.
- [ ] Design sequence diagrams: real class names from the class diagram; messages match signatures; fragments have conditions; **one class per layer** crosses each boundary.
- [ ] `#design sequence ≥ #analysis sequence`, with paired names.
- [ ] Cross-model consistency: every class in a sequence diagram exists in the class diagram with the same method names.
- [ ] **No code in Labb 1.**

**The code gate (Labb 2/3/4)**

- [ ] Packages per layer; `grep -rn "javax.swing" src/model` → empty.
- [ ] One boundary interface/class per layer crossing; communication matrix shows no leakage.
- [ ] Facade methods goal-named, return abstractions, hide internals.
- [ ] All requirements demonstrated against a fresh `MANUAL-TEST.md` run (including save/load round-trip, bad file, unsaved changes).
- [ ] Fresh clone imports in Eclipse and runs; external JARs documented; `.gitignore` excludes `bin/`.
- [ ] Patterns named in README: participant role → your class.
- [ ] VG features (move/delete/resize) demonstrated; chain step-debuggable; unhandled defined.

**The oral exam** is on Labb 4 inkr. 1 + 2 in **Eclipse**: you show the app, walk the architecture, explain patterns/trade-offs, and (VG) show the Chain of Responsibility. Prepare a **5-minute demo** (launch → draw all three element kinds → save → restart → reloaded → move/delete/resize → one CoR debug trace) and answer the 13 questions below aloud using **your own class names**. The [oral-exam-simulator.md](../oral-exam-simulator.md) has 30 more with answer skeletons.

**The 13 questions to answer from memory (with your class names):**

1. What is a design pattern, and what is it *not*?
2. Why three pattern families — and where is each pattern you used placed?
3. What does *this* class do? Where is the boundary class per layer?
4. Which class changes if the View becomes console-only? Why does nothing else?
5. Explain your Factory's trade-offs; which flavour and why?
6. Where is the Adapter — Target, Adaptee, Adapter, Client — and what breaks without it?
7. How does your Composite draw the picture? Where is the recursion? Overlap/groups?
8. What does your Facade protect the client from, and why isn't it a god class?
9. Why Chain of Responsibility for the VG features? What happens if nobody handles a request? Show a debug trace.
10. Name a liability of a pattern you used, and how you mitigated it.
11. Which GRASP principles led to your responsibility assignments?
12. Show a consistency path: class diagram → code → sequence diagram message.
13. Live: add a new element kind / change save format — talk me through it as you go.

**Answer structure that scores:** *Intent one-liner → named participants with role labels → what breaks without it → one benefit + one liability from your code → point at the class in Eclipse.* Same order as GoF's own sections.

## Type it

Write your **Labb 1 requirements + traceability** right now — 20 minutes.

1. Read the Labb 1 spec in `labs/labb1-design-model.md` and the course's own spec on Canvas.
2. Create `REQUIREMENTS.md` in your labb repo with one `- [ ]` per requirement sentence (grouped: use cases / class diagrams / sequence diagrams / wiki / design rules).
3. Add a table `Requirement | Where shown (diagram file / class) | Done`.
4. Write 3 questions for the supervisor. ("How detailed should the analysis class diagram be?" is a poor question — ask about a specific decision, e.g. "should the save-guard appear as a separate use case or an `<<extend>>`?").
5. Commit and push.

## Exercise — build it yourself

Do the **oral exam rehearsal** now, before you feel ready.

1. Open the [oral-exam-simulator.md](../oral-exam-simulator.md) and answer **Q1–Q5** out loud, timed 60–90 s each, recorded on your phone. Score using the rubric (2/1/0).
2. Build a **5-minute Eclipse demo** script for Labb 4 (or for your toy if labb 4 isn't built yet): the 8 steps in the Idea above. Rehearse it; time it.
3. Do the **diagram gate** on your Labb 1 repo by opening the GitHub page in a browser (not from memory). For each failed box: diagram file + fix. Iterate until all pass.
4. Run the **code gate** on your current lab: fresh clone into a new folder, import into Eclipse, run it. Fix what fails and note it.
5. Fill `notes/ch20-premortem.md`: the 8 most likely ways your demo/exam could fail (missing saved file crash, accelerator not firing, CoR order with overlapping elements, unicode loading, jar not on build path, …) → prevention + a 30-second live recovery each.

**Rules:** answer aloud, no notes. Rehearse the demo twice on different days. Questions for supervision must be specific decisions, not "is this right?".

## Solution — compare after you finish

**What a strong 60-second answer looks like** (question 9):

> "Chain of Responsibility avoids coupling the sender to the receiver: the controller initiates a move request on the first element and the request passes along the chain until one handles it. In my code, `Figure` declares `handleMove(Point delta)`, leaves check whether the point is in their bounds and return handled or forward to the successor, and `FigureGroup` passes the request to its children in reverse draw order. Without it the controller would have to walk the tree and ask `instanceof` which figure was hit, and moving a grouped element would break. The liability is that a request can fall off the end — so my chain ends in a defined unhandled result and I test that. Let me show you the trace: [step-debug]."

Score 2/2: intent + participants (with classes) + what breaks without it + liability + click in Eclipse.

**Why it works:**

- **Named classes from your project** are the proof you understand your own code — the examiner follows you into Eclipse.
- **The liability sentence** shows engineering judgement, not pattern recitation.
- **The step-debug trace** turns the abstract pattern into something the examiner can see move.

## Check yourself

1. Labb 1 has 3 analysis sequence diagrams and 2 design ones. What will the examiner say, and what do you add?
2. You have one week left before the oral exam and Labb 4 inkr. 2 works except VG features. What's the highest-value use of the week?

**Key:** 1. You broke the "at least one design sequence diagram per analysis sequence diagram" rule — add the third design diagram (with the real classes and signatures). 2. Get the three VG features working through a real Chain of Responsibility (that's the difference between pass and VG) and rehearse the Eclipse demo and oral answers — not more polish on the non-VG UI.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Turn a spec into a requirement traceability table and run the diagram and code gates.
- Self-review a Labb 1 model against the markdown, counting and labelling rules.
- Run a 5-minute Eclipse demo of Labb 4 from a script.
- Answer the oral-exam questions about your own classes — and know where you're still unsure.

**Finished.** Go back to [`labs/`](../labs/README.md), run the lab checkpoints, and rehearse with [`oral-exam-simulator.md`](../oral-exam-simulator.md).
