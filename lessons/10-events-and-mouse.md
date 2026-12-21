# 10 — Event handling, listeners & mouse events

**Goal:** Handle button clicks, menu items, keyboard accelerators, window closing, and a mouse press → drag → release gesture on a canvas.

**Before this:** `lessons/09-swing-basics.md`

**Time:** 55–70 min.

---

> **Start in 2 minutes:** Open `playground/RubberBand.java` (or create an empty file there) — by the end of this lesson it will drag a rectangle on a canvas.

## The idea

When you click a button, something must happen. Swing's model has three parts:

1. **The source** — the `JButton`, `JMenuItem`, or `JPanel` that gets clicked or moves under the mouse.
2. **The listener** — an object you register on the source: `button.addActionListener(...)`.
3. **The event** — passed to the listener's method: `ActionEvent e` for a click, `MouseEvent e` for the mouse.

A listener is just an **interface with one or more methods**. You saw in lesson 06 that one-method interfaces can be written as a **lambda**:

```java
button.addActionListener(e -> status.setText("clicked"));   // e = the ActionEvent
```

The event objects carry information: `e.getActionCommand()` (the command string), `e.getSource()` (which component), and for mouse events `e.getX()`, `e.getY()`, `e.getPoint()` — **relative to the component the listener sits on**.

The interfaces this lesson uses:

| Interface | Its methods | Fires when |
|---|---|---|
| `ActionListener` | `actionPerformed(e)` | button/menu item clicked, text field Enter |
| `MouseListener` | `mousePressed`, `mouseReleased`, `mouseClicked`, `mouseEntered`, `mouseExited` | button down / up / click on a component |
| `MouseMotionListener` | `mouseDragged`, `mouseMoved` | the mouse moves while held down / without button |
| `WindowListener` | `windowClosing`, … | the window's close button is pressed |

**Adapters.** `MouseListener` has five methods but you usually care about two → Swing gives you `MouseAdapter`, an abstract class with *all five written as empty methods*, so you override just the two you want:

```java
new MouseAdapter() {
    @Override public void mousePressed(MouseEvent e) { ... }
    @Override public void mouseDragged(MouseEvent e) { ... }
}
```

That `new MouseAdapter() { … }` is an **anonymous class**: "make a subclass right here without a name, and use it" ([java-primer.md](../java-primer.md) §5). Because it has several methods, it can't be a lambda.

**Drag = three events.** `mousePressed` stores the start point in a **field**; `mouseDragged` gets the new point and repaints; `mouseReleased` commits the result. **Force yourself to remember:** `mousePressed`/`mouseReleased` come from `MouseListener`, **`mouseDragged` comes from `MouseMotionListener`** — you must add **both**:

```java
canvas.addMouseListener(mouse);
canvas.addMouseMotionListener(mouse);
```

**Two more tools:** `menuItem.setAccelerator(KeyStroke.getKeyStroke("ctrl C"))` gives a menu item a keyboard shortcut, and to ask before the window closes you set `DO_NOTHING_ON_CLOSE` plus a `WindowAdapter` overriding `windowClosing` (the plain `EXIT_ON_CLOSE` closes immediately, no question).

## Type it — build it up

**Step 1 — one button, one lambda.** `playground/Clicker.java`: a panel with a label and a button; the button sets the label text. (Copy your `NotepadWindow` skeleton from lesson 09 and strip it down.) Notice: the label `status` is a variable in `main`, and the lambda can read it.

**Step 2 — four buttons, no `if` chains.** Instead of one listener per button with `if (e.getSource() == …)`, put the behaviours in a `Map<String, Runnable>` keyed by the button text:

```java
Map<String, Runnable> actions = new LinkedHashMap<>();
actions.put("Öppna", () -> status.setText("öppnar…"));
actions.put("Spara", () -> status.setText("sparar…"));
actions.put("Nytt",  () -> status.setText("nytt dokument"));
```

Then one shared listener for every button:

```java
ActionListener shared = e -> actions.get(e.getActionCommand()).run();
```

`e.getActionCommand()` is the button's text (unless you set another with `setActionCommand`). Adding a fifth button = one `actions.put(...)` line; no handler changes.

**Step 3 — a mouse canvas.** Create `playground/RubberBand.java` — a `JPanel` with fields and the two listeners:

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;

public class RubberBand extends JPanel {
    private final List<Rectangle> committed = new ArrayList<>();   // finished rectangles
    private Point anchor;            // where the drag started
    private Rectangle preview;       // the rubber-band rectangle while dragging

    public RubberBand() {
        setPreferredSize(new Dimension(480, 300));
        setBackground(Color.WHITE);
        MouseAdapter mouse = new MouseAdapter() {
            @Override public void mousePressed(MouseEvent e) {
                anchor = e.getPoint();
                preview = new Rectangle(anchor);
            }
            @Override public void mouseDragged(MouseEvent e) {
                Point p = e.getPoint();
                int x = Math.min(anchor.x, p.x), y = Math.min(anchor.y, p.y);
                preview = new Rectangle(x, y, Math.abs(anchor.x - p.x), Math.abs(anchor.y - p.y));
                repaint();
            }
            @Override public void mouseReleased(MouseEvent e) {
                if (preview != null && preview.width > 4 && preview.height > 4)
                    committed.add(preview);
                anchor = null;
                preview = null;
                repaint();
            }
        };
        addMouseListener(mouse);             // press + release
        addMouseMotionListener(mouse);       // drag  ← DON'T FORGET THIS ONE
    }

    @Override protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        g.setColor(new Color(200, 220, 255));
        for (Rectangle r : committed) g.fillRect(r.x, r.y, r.width, r.height);
        if (preview != null) {
            g.setColor(Color.RED);
            g.drawRect(preview.x, preview.y, preview.width, preview.height);
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Rubber band");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            f.add(new RubberBand());
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

Compile, run, **drag** a few rectangles. While you drag, a red outline follows the mouse; on release it becomes a filled blue rectangle and stays.

**Step 4 — break it and fix it.** Comment out `addMouseMotionListener(mouse);` and run again: rectangles appear only when you press and release, the outline never follows the mouse. Why? `mouseDragged` is on `MouseMotionListener`. Put it back.

**Step 5 — a keyboard shortcut.** In a menu (like lesson 09), add `item.setAccelerator(KeyStroke.getKeyStroke("ctrl S"));` and try it. Note: accelerators on `JMenuItem` work while the frame is focused — the menu bar doesn't have to be open.

## Exercise — build it yourself

Build `playground/ClickSelect.java` — click a rectangle to select it.

1. Start from `RubberBand`'s layout: a `ClickSelect` panel with `List<Rectangle> committed` and a `Rectangle selected` field.
2. In `mousePressed`, loop over `committed` and select the one that `contains(e.getPoint())` — otherwise `selected = null`. **Loop backwards** (`for (int i = committed.size()-1; i >= 0; i--)`) so the last-added (topmost) rectangle wins on overlap. Call `repaint()`.
3. In `paintComponent`, draw the selected rectangle orange and the rest light blue.
4. In `main`, add a button `Skapa en till` under the canvas that adds a fixed rectangle `new Rectangle(20, 20, 120, 80)` and repaints.
5. Add a second rectangle at `(80, 60, 120, 80)` (they overlap!) and click in the overlap — check that the second one wins.
6. Add a menu item with `ctrl A` accelerator that clears `selected` (or selects the first) — your choice, just show it works.

**Rules:** selection is a **field** (survives repaint), not a local. Hit-testing happens in `mousePressed`. No `instanceof`.

## Solution — compare after you finish

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;

public class ClickSelect extends JPanel {
    private final List<Rectangle> committed = new ArrayList<>();
    private Rectangle selected;

    public ClickSelect() {
        setPreferredSize(new Dimension(480, 300));
        setBackground(Color.WHITE);
        addMouseListener(new MouseAdapter() {
            @Override public void mousePressed(MouseEvent e) {
                selected = null;
                for (int i = committed.size() - 1; i >= 0; i--) {      // topmost first
                    if (committed.get(i).contains(e.getPoint())) {
                        selected = committed.get(i);
                        break;
                    }
                }
                repaint();
            }
        });
    }

    public void addFixedRectangle() {
        committed.add(new Rectangle(20, 20, 120, 80));
        committed.add(new Rectangle(80, 60, 120, 80));                 // overlaps the first
        repaint();
    }

    @Override protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        for (Rectangle r : committed) {
            g.setColor(r == selected ? Color.ORANGE : new Color(200, 220, 255));
            g.fillRect(r.x, r.y, r.width, r.height);
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Click select");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            ClickSelect canvas = new ClickSelect();
            JButton add = new JButton("Skapa en till");
            add.addActionListener(e -> canvas.addFixedRectangle());
            f.add(canvas, BorderLayout.CENTER);
            f.add(add, BorderLayout.SOUTH);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

**Why it works:**

- **The backwards loop** picks the topmost of overlapping rectangles (the last one drawn). That loop order is a design decision, not an accident — the same idea as "first handler in the chain wins" in lesson 19.
- **`selected` is a field**, so it survives `repaint()`; `paintComponent` just reads it and picks the colour.
- **`contains(e.getPoint())`** is the hit test — asking the rectangle itself. Asking each object "is it you?" instead of pulling its data apart is the shape of every pattern in the rest of the course.

## Check yourself

1. You added a `MouseAdapter` with `mousePressed` and `mouseDragged`, but dragging never fires. What is missing?
2. Why can't `EXIT_ON_CLOSE` be used together with a "save before exit?" question, and what do you use instead?

**Key:** 1. `addMouseMotionListener(mouse)` — drag events come from `MouseMotionListener`; press/release from `MouseListener`. 2. `EXIT_ON_CLOSE` closes without asking; use `DO_NOTHING_ON_CLOSE` + a `WindowAdapter` overriding `windowClosing`, ask with `JOptionPane.showConfirmDialog`, and call `frame.dispose()` only if they say yes.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Wire buttons and menu items with listeners — and with a `Map` lookup instead of `if` chains.
- Handle a full mouse press → drag → release gesture, with the state kept in fields.
- Hit-test a point and select an element.
- Guard window closing with a confirm dialog — and know how to veto it.

**Next:** `lessons/11-mvc-and-layers.md` — split an app into Model, View and Controller boundaries.
