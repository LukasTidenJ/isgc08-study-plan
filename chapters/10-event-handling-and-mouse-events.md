# Chapter 10 — Event handling, listeners & mouse events

**Part:** Foundations · **Est. time:** 3 h · **Course link:** Modul 0 Steg 1 tutorial 7 (Händelsehantering i grafiska gränssnitt; grund = the first two lessons up to "General Information about Writing Event Listeners"; fördjupning = up to "Implementing Listeners for Commonly Handled Events")

## Goals

- Explain the delegation event model: event source → listener → event object; and the *listener interface* idea (an interface as a callback contract).
- Use `ActionListener` (buttons/menu items/`JTextField`), `DocumentListener`/`KeyListener`/`KeyStroke` bindings, `WindowListener`, and — crucial for Labb 4 — `MouseListener` **and** `MouseMotionListener` (`mousePressed`, `mouseDragged`, `mouseReleased`, `mouseClicked`, `mouseMoved`).
- Know adapters (`MouseAdapter`, `WindowAdapter`) and why they exist; know the "one listener class or anonymous/lambda?" trade-off.
- Translate a mouse gesture (press → drag → release) into coordinates deltas, and reason about which *object* under the pointer should handle the event (this is exactly the Chain of Responsibility/VG territory).

## Reading

- Oracle *Writing Event Listeners*: <https://docs.oracle.com/javase/tutorial/uiswing/events/index.html>
  - *General Information about Writing Event Listeners* — <https://docs.oracle.com/javase/tutorial/uiswing/events/generalrules.html> (delegation model, listener interfaces).
  - *Low-Level Events*: *How to Write a Mouse Listener* and *How to Write a Mouse-Motion Listener* — <https://docs.oracle.com/javase/tutorial/uiswing/events/mouselistener.html>.
  - Skim *How to Write a Window Listener*, *How to Write a Document Listener*.
  - *Events and the Event Dispatch Thread* — skim to confirm what you know from Ch. 9.
- Optional: Oracle *Key Bindings* (`InputMap`/`ActionMap` + `KeyStroke.getKeyStroke("ctrl X")`) — needed for Ctrl-X/Ctrl-C/Ctrl-V accelerators in menus.
- Course tutorial 7 (grund two lessons; fördjupning up to Implementing Listeners for Commonly Handled Events). 30 min.

## Cheat sheet

**Delegation model**

1. An event **source** (a `JButton`, a `JPanel` with the mouse over it, a menu item) fires when something happens: it's a component the user interacts with.
2. You **register** a listener on it: `button.addActionListener(l)`.
3. The source calls the listener's single method with an **event object** describing what/when/where: `actionPerformed(ActionEvent e)`, `mousePressed(MouseEvent e)`.
4. You recover the source: `e.getSource()` (the object) or `e.getActionCommand()` (its String command) — or, better, give each handler *its own* object/closure instead of branching on the source.

**The main listener interfaces**

| Interface | Method(s) | Source | Use for |
|---|---|---|---|
| `ActionListener` | `actionPerformed(ActionEvent)` | `JButton`, `JMenuItem`, `JTextField` (Enter) | commands |
| `MouseListener` | `mouseClicked`, `mousePressed`, `mouseReleased`, `mouseEntered`, `mouseExited` | any `Component` | press/release (select, place, start drag) |
| `MouseMotionListener` | `mouseDragged`, `mouseMoved` | any `Component` | dragging figures, hover |
| `KeyListener` | `keyPressed`/`keyReleased`/`keyTyped` | a component | raw keys — prefer key bindings for accelerators |
| `DocumentListener` | `insertUpdate`, `removeUpdate`, `changedUpdate` | `JTextArea`'s `Document` | "dirty" flag / live text tracking |
| `WindowListener` | `windowClosing`, ... | `JFrame` | intercept exit with unsaved changes (`windowClosing`) |

- **Adapters** (`MouseAdapter`, `WindowAdapter`, `MouseMotionAdapter`): abstract classes with empty implementations so you override only the method you need. **Lambdas** also work for single-method interfaces (`addActionListener(e -> save())`). For multi-method interfaces, use an adapter or an anonymous class. For a listener that needs fields and state, make a named inner/nested class (and *test it*).
- **Mouse coordinates**: `MouseEvent.getX()/getY()` are relative to the component you attached the listener to. `getPoint()` gives a `Point`. A gesture is a *sequence*: `mousePressed` stores an anchor point; `mouseDragged` computes `(x - anchorX, y - anchorY)`; `mouseReleased` commits. **That state lives in the listener/controller, not in the view's paint method.**
- **Mouse motion needs both listeners**: adding only `MouseListener` gives you no `mouseDragged`. Add both.
- **Hit-testing** (which figure is under the pointer?) is easy to get quadratic if you loop and `instanceof`. A clean design asks each element "do you contain this point?" — see `Shape.contains(Point)`. Whether each element *decides itself* is the door to Chain of Responsibility (Ch. 19).
- **Menu accelerators**: `menuItem.setAccelerator(KeyStroke.getKeyStroke("ctrl X"))` — does *not* fire if the component isn't in the window's key bindings; on `JMenu` accelerators work while the menu bar is attached. (Test it early, not at hour 20 of a lab.)
- **Event source != place**: a `JTextArea` handles Ctrl-C itself for the default text copy. If you supply a custom `Action`, note that Swing's default text actions live in the component's `ActionMap`.

## Exercises

**10.1 — Three ways to handle one click.** Make a window with one `JButton`. Handle its click three times: (a) anonymous inner `ActionListener`, (b) lambda, (c) a named listener class that stores a click counter field. Log `e.getActionCommand()` in each. One line on when you must use (c).

**10.2 — Many buttons, no `if`s.** Add 4 buttons ("Open", "New", "Save", "Exit"). Wire them **without** `if (e.getSource() == ...)` chains: e.g. one shared `ActionListener` that reads `e.getActionCommand()` and looks up the behaviour in a `Map<String, Runnable>` (from Ch. 8, 8.6) or separate lambdas. Then add a 5th button and count how many existing lines you changed.

**10.3 — Mouse coordinate logger.** On a `JPanel`, add BOTH `MouseListener` and `MouseMotionListener` (via `MouseAdapter`). Print `(x , y)` in `mousePressed`, `mouseDragged`, `mouseReleased`. Paste 5 sample lines of the log. Confirm with a screenshot/description that *drag* gives continuous coordinates (only `MouseMotionListener` provides `mouseDragged` — note what happens if you forget to add it).

**10.4 — Drag-a-box gesture (no figures, just a rect).** On a canvas panel: `mousePressed` anywhere records `anchor = e.getPoint()`, `mouseDragged` draws a rubber-band rectangle from anchor to current point (store `current` and call `repaint()`), `mouseReleased` commits the rectangle to a `List<Rectangle>` and clears the live preview. Use the same `paintComponent`. Deliverable: 1-file demo; 3 lines explaining where drag state is stored (fields) and why not in the paint method.

**10.5 — Click = select.** Extend 10.4: `mousePressed` on an existing rectangle selects it (store `selected = rect`), painting draws the selected one with a different colour. Use `rect.contains(e.getPoint())`. What order do you loop? Note in one line what happens when rectangles overlap and press order matters — you'll meet this again in Ch. 19.

**10.6 — Key bindings for accelerators.** Add a menu item `Copy` with `setAccelerator(KeyStroke.getKeyStroke("ctrl C"))` and an action that just prints "copy" to the status bar. Test it while the text area has focus. Then break it on purpose by giving `Copy` a custom `Action` vs `JTextArea`'s default copy action; explain in two sentences what interfered (this is *the* reason ctrl-C/V/X behave strangely in text editors — and why the lab spec says the shortcuts must work).

**10.7 — Window-closing guard (skeleton only).** Add a `WindowListener` via `WindowAdapter` that on `windowClosing` asks `JOptionPane.showConfirmDialog(..., "Unsaved. Save before exit?", YES_NO_CANCEL)` and *for now* prints the chosen constant and does nothing else. Note: `DO_NOTHING_ON_CLOSE` + explicit `dispose()`/`setVisible(false)` is the mechanism when you must veto the close; `EXIT_ON_CLOSE` can't be vetoed. Write two lines on which constant combination you'll need for a real guard.

**10.8 — Hit-testing design sketch (text only).** A drawing app has figures that can overlap, and the user clicks a point. Write 3 design options in prose + a one-line consequence each: (a) `if/instanceof` chain in the controller, (b) `for (Figure f : figures) if (f.contains(p)) ...` in a single place, (c) ask each figure in a chain "can you handle this point?" Do **not** code (b)/(c) yet. Circle the option that would also handle *dragging and deleting* the hit figure uniformly. (This is your prep for Ch. 19.)

## Done when

- [ ] I wired buttons/menu items via lambdas and via a `Map`-lookup with no `if` chain.
- [ ] I logged and dragged with a full press→drag→release cycle on a canvas, storing gesture state in fields.
- [ ] I implemented a click-to-select using an element's own `contains(point)` test.
- [ ] A menu accelerator fires, and I can explain why a custom action can break a text component's default copy.
- [ ] My close-window guard asks the dialog and I know the veto mechanism.
- [ ] I wrote the 3 hit-testing options and its consequence.
