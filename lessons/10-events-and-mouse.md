# 10 — Event handling, listeners & mouse events

**Goal:** Handle button clicks, menu items, keyboard accelerators, window closing, and a mouse press → drag → release gesture on a canvas.

**Before this:** `lessons/09-swing-basics.md`

**Time:** 55–70 min.

---

> **Start in 2 minutes:** Open `playground/RubberBand.java` (or create an empty file there) — by the end of this lesson it will drag a rectangle on a canvas.

## The idea

Swing uses the **delegation event model**. A component (a `JButton`, a `JPanel` under the mouse, a `JMenuItem`) is an **event source**. You register a **listener** on it; when the event happens the source calls a method on the listener with an **event object** that describes it:

```java
button.addActionListener(e -> status.setText("clicked"));
```

The listener is usually an **interface** you either implement in a small class, an **adapter** class, or a λ if the interface has one method. The important interfaces:

| Interface | Methods | Source | For |
|---|---|---|---|
| `ActionListener` | `actionPerformed(ActionEvent e)` | buttons, menu items, text field Enter | commands |
| `MouseListener` | `mouseClicked`, `mousePressed`, `mouseReleased`, `mouseEntered`, `mouseExited` | any component | press, release, click |
| `MouseMotionListener` | `mouseDragged`, `mouseMoved` | any component | dragging, hover |
| `WindowListener` | `windowClosing`, `windowOpened`, … | `JFrame` | intercept "close" |
| `DocumentListener` | `insertUpdate`, `removeUpdate`, `changedUpdate` | a text area's `Document` | text changed → dirty flag |

> First time you see `new MouseAdapter() { ... }`? That's an **anonymous class** — read [java-primer.md](../java-primer.md) §5 (2 min): "make a subclass right here without a name".

**Adapters** (`MouseAdapter`, `WindowAdapter`) are abstract classes with empty implementations of all listener methods, so you override only the ones you need. **Lambdas** work only for single-method interfaces (`ActionListener`), so mouse events need an adapter or a named class.

**Adding a mouse listener is not enough for drag.** `mousePressed`/`mouseReleased` come from `MouseListener`; `mouseDragged` comes from `MouseMotionListener`. Add **both**:

```java
MouseAdapter both = new MouseAdapter() {
    @Override public void mousePressed(MouseEvent e) { ... }
    @Override public void mouseDragged(MouseEvent e) { ... }
    @Override public void mouseReleased(MouseEvent e) { ... }
};
canvas.addMouseListener(both);
canvas.addMouseMotionListener(both);
```

`e.getX()` / `e.getY()` are relative to the component the listener is on. A gesture is a **sequence**: `mousePressed` stores the anchor point in a field; `mouseDragged` computes `(dx, dy)` from the anchor and repaints; `mouseReleased` commits. The state lives in fields of the listener/panel, **not** in the paint method.

**Accelerators**: `menuItem.setAccelerator(KeyStroke.getKeyStroke("ctrl S"))` binds a shortcut to the menu item. And **closing guard**: use `setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE)` plus a `WindowAdapter` overriding `windowClosing` that asks the user first — `EXIT_ON_CLOSE` closes without asking.

## Type it

`playground/RubberBand.java` — a drag that previews and commits a rectangle:

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;

public class RubberBand extends JPanel {
    private final List<Rectangle> committed = new ArrayList<>();
    private Point anchor;          // set on press
    private Rectangle preview;     // updated on drag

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
        addMouseListener(mouse);
        addMouseMotionListener(mouse);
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

Drag a few rectangles. Note that **pressing anywhere** starts a rectangle, and the preview follows the mouse. Notice which field makes the rectangle possible.

## Exercise — build it yourself

Build `ClickSelect` — click a rectangle to select it.

1. Start from `RubberBand` (copy to `playground/ClickSelect.java`).
2. Keep a `Rectangle selected` field.
3. In `mousePressed`, loop over `committed` and set `selected` to the last rectangle that `contains(e.getPoint())`; otherwise `selected = null`. (Loop in reverse if you want the topmost one — write down which order you chose.)
4. In `paintComponent`, draw the selected rectangle in a different colour (`Color.ORANGE` or similar).
5. Add a small button below the canvas (`Skapa en till`) that adds a fixed rectangle at `(20, 20)` — this proves selection survives repaint.
6. Add a `KeyStroke` accelerator: `ctrl A` selects all… or simply clears the selection; whichever you pick, show it works.

**Rules:** the `contains` test decides what is hit. No `instanceof`. The selection is a field, not a local. `mousePressed` is where hit-testing happens.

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
                for (int i = committed.size() - 1; i >= 0; i--) {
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

- **The reverse loop picks the topmost** of overlapping rectangles (the last drawn is nearest the eye): the first hit going backwards is the one the user sees on top. You must decide this order deliberately — it's a design choice, not an accident.
- **`selected` is a field** so it survives repaint; `paintComponent` reads it and colours that rectangle differently.
- **`contains(e.getPoint())`** is the hit test — and asking *each* shape rather than pulling its fields into the listener is exactly the design idea that becomes Adapter/Composite/Chain of Responsibility later.
- **`canvas.addFixedRectangle()`** creates a new rectangle at a fixed place; it stays selected if the old `selected` reference still points to it (use `repaint()` to show any change).

## Check yourself

1. You added a `MouseAdapter` for `mousePressed` and `mouseDragged`, but dragging doesn't fire. What did you forget?
2. Why does `EXIT_ON_CLOSE` make a save-guard impossible, and what do you use instead?

**Key:** 1. `addMouseMotionListener(mouse)` — drag events come from `MouseMotionListener`, press/release from `MouseListener`. 2. It closes immediately without letting a handler object; use `DO_NOTHING_ON_CLOSE` plus a `WindowAdapter` overriding `windowClosing`, ask the user, then dispose/exit if they confirm.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Wire buttons and menu items with listeners — and with a `Map` lookup instead of `if` chains.
- Handle a full mouse press → drag → release gesture, with the state kept in fields.
- Hit-test a point and select an element.
- Guard window closing with a confirm dialog — and know how to veto it.

**Next:** `lessons/11-mvc-and-layers.md` — split an app into Model, View and Controller boundaries.
