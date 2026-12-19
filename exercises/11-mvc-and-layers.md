# 11 — Extra exercises

**Allowed concepts:** lessons 00–11 — MVC layers, boundary interfaces, single boundary class per layer, design class/sequence diagrams, Swing view behind an interface.

## Exercise 1 — Layer assignment

**Goal:** Put 10 responsibilities in the right layer and name one rule each.

**Build:**
1. Decide the layer for each, and write one sentence: (a) `saveToFile(Path)`; (b) `JOptionPane.showConfirmDialog`; (c) `document.isDirty()`; (d) `showText(String)`; (e) `undo()`; (f) `new SwingDocumentView(controller)`; (g) `if (text.length() > 10000) warn()`; (h) reading file bytes; (i) enabling/disabling the Save menu item; (j) `addDirtyListener(Runnable)`.
2. Mark the three that are tempting to put in two layers and say which interface you'd create to keep them in one.

**Rules:** no code; table `item | layer | why` in `notes/ex11-layers.md`.

## Exercise 2 — Communication matrix

**Goal:** Prove (or find) a boundary violation in a small design.

**Build:**
1. Take your lesson 11 toy: classes `NoteModel` (implements `NoteModelBoundary`), `NoteViewImpl` (implements `NoteView`), `NoteController`.
2. Make a square matrix of all classes; put `X` where one class references/calls another (fields, parameters, `new`, imports).
3. Circle every cell crossing a layer boundary. A legal matrix has crossings only `Controller → NoteModelBoundary` and `Controller → NoteView`.
4. If you find a violation, fix the code and redraw. Commit the clean matrix in `notes/ex11-matrix.md`.

**Rules:** every class counts — including `Main`, which may know the concrete classes (it's the composition root), but it should be outside the layers.

## Exercise 3 — Wrong-then-right

**Goal:** Repair three MVC violations in a given sketch.

**Build:**
1. Sketch has: `View` has a field `NoteModel model` and calls `model.save()`, and the View shows the Save menu; `Model` has a `JOptionPane` confirm on empty notes; `Controller` holds a `JButton` field and calls `saveButton.setEnabled(false)`.
2. For each violation: name it, name the rule (layer responsibility / one boundary class / dependency direction), write the fix in one sentence + one line of Java.
3. Redraw the fixed class diagram for the three classes with the boundary interfaces.

**Rules:** no full code; fixes must keep the layers' responsibilities intact.

## Solutions

### Exercise 1

| Item | Layer | Why |
|---|---|---|
| a `saveToFile(Path)` | Model | persistence + rules; no widget |
| b `showConfirmDialog` | View | a dialog is presentation; decision logic goes to Controller |
| c `isDirty()` | Model | document state |
| d `showText(String)` | View | rendering |
| e `undo()` | Model (history) | rule/state |
| f `new SwingDocumentView(controller)` | `Main` / composition root | wiring knows concretes; the layers don't |
| g "text > 10000 → warn" | Controller or Model (rule), View only displays | business rule not in View |
| h reading file bytes | Model (or a pure-fabrication store called by Model) | I/O belongs behind the Model boundary |
| i enable/disable Save menu | View (given state from Controller) | widget state is View, the *condition* is Controller/Model |
| j `addDirtyListener(Runnable)` | boundary interface between Model and Controller | notification crosses a boundary through the interface |

**Why it works:** the questions are "who has the data?", "who owns the rule?", "who owns the widget?". The tempting double-layer items (b, g, i) get resolved by an interface: the View asks the Controller "should Save be enabled?", it doesn't read `model.isDirty()` itself.

### Exercise 2

```
                NoteModelBoundary  NoteModel  NoteView  NoteViewImpl  NoteController  Main
NoteModel              X                                               X(see below)
NoteController         X                        X                                     X
NoteViewImpl                          (none)              X
Main                   X              X          X         X               X            X
```

**Why it works:** the only cross-boundary arrows from inside the layers are `Controller → NoteModelBoundary` and `Controller → NoteView`. `Main` is the composition root — it's allowed to know everything because it *is* the wiring; layers never reference `Main`.

### Exercise 3

| Violation | Fix |
|---|---|
| View holds `NoteModel` and calls `save()` | View depends on a `NoteController` boundary, and `save()` is a model op the Controller calls |
| Model opens a `JOptionPane` | move the confirm into the Controller; Model returns "invalid" or the Controller checks `isEmpty()` before calling the Model |
| Controller touches `saveButton` | View exposes `setSaveEnabled(boolean)` on its interface; the Controller calls that, never the widget |

**Why it works:** each fix moves the knowledge to one layer and communicates through the boundary interface — so the View could be a console implementation without changing Model or Controller.
