# 10 — Event handling, listeners & mouse events

**Goal:** Handle button clicks, menu items, keyboard accelerators, window closing, and a mouse press → drag → release gesture on a canvas.

**Before this:** `lessons/09-swing-basics.md`

**Time:** 55–70 min.

---

> **Start in 2 minutes:** In Eclipse, right-click `src` in your `playground` project ▸ **New ▸ Package** ▸ `lesson10`. Right-click `lesson10` ▸ **New ▸ Class** ▸ `Clicker`, paste the Step 1 program below the `package lesson10;` line, and run it (right-click in the editor ▸ Run As ▸ Java Application). Click the button — you've handled your first event.

## The idea

When you click a button, something must happen. Swing's model has three parts:

1. **The source** — the `JButton`, `JMenuItem`, or `JPanel` that gets clicked or moves under the mouse.
2. **The listener** — an object you register on the source: `button.addActionListener(...)`.
3. **The event** — passed to the listener's method: `ActionEvent e` for a click, `MouseEvent e` for the mouse.

A listener is just an **interface with one or more methods** (lesson 06). One-method interfaces can be written as a **lambda**:

```java
button.addActionListener(e -> status.setText("clicked"));   // e = the ActionEvent
```

The event objects carry information: `e.getActionCommand()` (the button's text), `e.getSource()` (which component), and for mouse events `e.getX()`, `e.getY()`, `e.getPoint()` — **relative to the component the listener sits on**.

The interfaces this lesson uses:

| Interface | Its methods | Fires when |
|---|---|---|
| `ActionListener` | `actionPerformed(e)` | button/menu item clicked, text field Enter |
| `MouseListener` | `mousePressed`, `mouseReleased`, `mouseClicked`, `mouseEntered`, `mouseExited` | button down / up / click on a component |
| `MouseMotionListener` | `mouseDragged`, `mouseMoved` | the mouse moves while held down / without button |
| `WindowListener` | `windowClosing`, … | the window's close button is pressed |

**Adapters.** `MouseListener` has five methods but you usually care about two → Swing gives you `MouseAdapter`, an abstract class with *all five written as empty methods*, so you override just the ones you want:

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

**Why fields?** A lambda (or an anonymous class) can read local variables, but it can only *change* **fields**. So anything that must survive between clicks — a counter, the drag start point, the finished rectangles — lives in a field.

**One more word:** `Runnable` = "a piece of code with no arguments and no result". A lambda `() -> status.setText("öppnar…")` is a `Runnable`; you can store it in a `Map` and `.run()` it later. That's how you avoid an `if` chain on button names.

**Two more tools:** `menuItem.setAccelerator(KeyStroke.getKeyStroke("ctrl R"))` gives a menu item a keyboard shortcut, and to ask before the window closes you set `DO_NOTHING_ON_CLOSE` plus a `WindowAdapter` overriding `windowClosing` (the plain `EXIT_ON_CLOSE` closes immediately, no question).

## Type it — build it up

All four classes live in package **`lesson10`** of your `playground` project — create each with right-click `lesson10` ▸ **New ▸ Class**, paste the code below Eclipse's `package lesson10;` line, save (⌘S) and run it with right-click in the editor ▸ **Run As ▸ Java Application**. The classes are `Clicker`, `ActionsDemo`, `RubberBand` (edited twice), and you'll build `ClickSelect` in the exercise.

**Step 1 — one button, one lambda.** Create class `Clicker` in package `lesson10`:

```java
import javax.swing.*;
import java.awt.*;

public class Clicker {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Clicker");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            JLabel status = new JLabel("not clicked yet", SwingConstants.CENTER);
            JButton b = new JButton("Klicka");

            b.addActionListener(e -> status.setText("clicked!"));   // runs on every click

            JPanel root = new JPanel(new BorderLayout());
            root.add(status, BorderLayout.CENTER);
            root.add(b, BorderLayout.SOUTH);

            f.setContentPane(root);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

Run it, click **Klicka** — the label changes. `status` is a local variable in `main`, and the lambda can *read* it (and call methods on it).

**Step 2 — a counter that changes: put it in a field.** Replace `Clicker.java` with this version. Now the class has a field and a method, and `main` only starts it:

```java
import javax.swing.*;
import java.awt.*;

public class Clicker {
    private int clicks = 0;                                      // a field — the lambda can change it
    private final JLabel status = new JLabel("0 clicks", SwingConstants.CENTER);

    void build() {
        JFrame f = new JFrame("Clicker");
        f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        JButton b = new JButton("Klicka");
        b.addActionListener(e -> {
            clicks++;                                            // changes the field
            status.setText(clicks + " clicks");
        });

        JPanel root = new JPanel(new BorderLayout());
        root.add(status, BorderLayout.CENTER);
        root.add(b, BorderLayout.SOUTH);

        f.setContentPane(root);
        f.pack();
        f.setLocationRelativeTo(null);
        f.setVisible(true);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new Clicker().build());
    }
}
```

Run it, click a few times: 1, 2, 3 clicks. Try moving `int clicks = 0;` *inside* `build()` — Eclipse underlines `clicks` in red: `Local variable clicks defined in an enclosing scope must be final or effectively final`. That error is why the counter lives in a field.

**Step 3 — three buttons, one shared listener (a `Map` instead of `if`).** Create class `ActionsDemo` in package `lesson10`:

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionListener;
import java.util.LinkedHashMap;
import java.util.Map;

public class ActionsDemo {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Actions");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            JLabel status = new JLabel("ready", SwingConstants.CENTER);

            // button text -> what that button does
            Map<String, Runnable> actions = new LinkedHashMap<>();
            actions.put("Öppna", () -> status.setText("öppnar…"));
            actions.put("Spara", () -> status.setText("sparar…"));
            actions.put("Nytt",  () -> status.setText("nytt dokument"));

            // ONE listener for every button: look up the text, run that action
            ActionListener shared = e -> actions.get(e.getActionCommand()).run();

            JPanel buttons = new JPanel();
            for (String name : actions.keySet()) {          // one button per entry, same order
                JButton b = new JButton(name);
                b.addActionListener(shared);
                buttons.add(b);
            }

            JPanel root = new JPanel(new BorderLayout());
            root.add(status, BorderLayout.CENTER);
            root.add(buttons, BorderLayout.SOUTH);

            f.setContentPane(root);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

Run it and click the three buttons. Read the `shared` line in pieces:

- `e.getActionCommand()` → the text of the button that was clicked (`"Öppna"`).
- `actions.get(...)` → the `Runnable` stored for that text.
- `.run()` → run that piece of code.

**Add a fourth button without touching the listener:** one more `actions.put("Skriv ut", () -> status.setText("skriver ut…"));` line — a new button appears automatically, because the loop builds a button for every entry in the map.

**Step 4 — a mouse canvas that drags a rectangle.** Create class `RubberBand` in package `lesson10`:

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;

public class RubberBand extends JPanel {
    private final List<Rectangle> committed = new ArrayList<>();   // finished rectangles
    private Point anchor;            // where the drag started (a point = x, y)
    private Rectangle preview;       // the rubber-band rectangle while dragging

    public RubberBand() {
        setPreferredSize(new Dimension(480, 300));
        setBackground(Color.WHITE);

        MouseAdapter mouse = new MouseAdapter() {        // anonymous class: only the 3 methods we need
            @Override public void mousePressed(MouseEvent e) {
                anchor = e.getPoint();                   // remember the start
                preview = new Rectangle(anchor);         // empty rectangle at the start
            }
            @Override public void mouseDragged(MouseEvent e) {
                Point p = e.getPoint();                  // current mouse position
                int x = Math.min(anchor.x, p.x);         // dragging up/left must work too
                int y = Math.min(anchor.y, p.y);
                int w = Math.abs(anchor.x - p.x);        // width = distance, always positive
                int h = Math.abs(anchor.y - p.y);
                preview = new Rectangle(x, y, w, h);
                repaint();                               // ask Swing to call paintComponent again
            }
            @Override public void mouseReleased(MouseEvent e) {
                if (preview != null && preview.width > 4 && preview.height > 4)
                    committed.add(preview);              // keep it — a tiny drag is ignored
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

Save and run `RubberBand`, then **drag** a few rectangles. While you drag, a red outline follows the mouse; on release it becomes a filled blue rectangle and stays.

How it fits together, in one breath: `mousePressed` saves the start point → `mouseDragged` turns start + current point into `preview` and repaints → `mouseReleased` moves `preview` into `committed`. `paintComponent` only *draws the fields*.

**Step 5 — break it and fix it.** Comment out `addMouseMotionListener(mouse);` (put `//` in front) and run again: rectangles appear only when you press and release, the outline never follows the mouse. Why? `mouseDragged` is on `MouseMotionListener`. Put the line back.

**Step 6 — a keyboard shortcut.** Add a `clearAll()` method to `RubberBand`:

```java
    void clearAll() {
        committed.clear();
        repaint();
    }
```

and change `main` so the panel has a name and the frame gets a menu:

```java
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            RubberBand canvas = new RubberBand();
            JFrame f = new JFrame("Rubber band");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            JMenuBar bar = new JMenuBar();
            JMenu file = new JMenu("Arkiv");
            JMenuItem clear = new JMenuItem("Rensa");
            clear.setAccelerator(KeyStroke.getKeyStroke("ctrl R"));   // Ctrl+R anywhere in the window
            clear.addActionListener(e -> canvas.clearAll());
            file.add(clear);
            bar.add(file);
            f.setJMenuBar(bar);

            f.add(canvas);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
```

Run it, draw a rectangle, press **Ctrl+R** (or open `Arkiv ▸ Rensa`) — the canvas clears. Accelerators on `JMenuItem` work while the frame has focus; the menu bar doesn't have to be open.

**Step 7 — ask before the window closes.** In `RubberBand.main`, replace `EXIT_ON_CLOSE` with:

```java
            f.setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);   // we decide, not Swing
            f.addWindowListener(new WindowAdapter() {
                @Override public void windowClosing(WindowEvent e) {
                    int answer = JOptionPane.showConfirmDialog(f, "Close the window?", "Confirm",
                                                               JOptionPane.YES_NO_OPTION);
                    if (answer == JOptionPane.YES_OPTION) f.dispose();   // really close
                }
            });
```

Run it and press the red close button: a question appears. **No** keeps the window; **Yes** closes it. `EXIT_ON_CLOSE` can't be combined with a question because it closes before any listener runs — `DO_NOTHING_ON_CLOSE` hands the decision to your `WindowAdapter`.

## Exercise — build it yourself

Create class `ClickSelect` in package `lesson10` — click a rectangle to select it. Starter (fill in the TODOs):

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;

public class ClickSelect extends JPanel {
    private final List<Rectangle> committed = new ArrayList<>();
    private Rectangle selected;                    // the clicked rectangle, or null

    public ClickSelect() {
        setPreferredSize(new Dimension(480, 300));
        setBackground(Color.WHITE);
        // TODO 2: addMouseListener(new MouseAdapter() { @Override public void mousePressed(MouseEvent e) { ... } });
        //         loop BACKWARDS over committed (topmost first), pick the first that contains(e.getPoint()),
        //         otherwise selected = null; then repaint();
    }

    // TODO 4: public void addFixedRectangle() { committed.add(new Rectangle(20, 20, 120, 80));
    //                                            committed.add(new Rectangle(80, 60, 120, 80)); repaint(); }

    @Override protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        // TODO 3: for each rectangle: g.setColor(r == selected ? Color.ORANGE : new Color(200, 220, 255));
        //         then g.fillRect(r.x, r.y, r.width, r.height);
    }

    public static void main(String[] args) {
        // TODO 4: frame with  ClickSelect canvas = new ClickSelect();  in BorderLayout.CENTER,
        //         a JButton "Skapa en till" in BorderLayout.SOUTH (addActionListener -> canvas.addFixedRectangle())
    }
}
```

1. Finish `main` first, so the window opens with an empty canvas and the button.
2. Add `mousePressed` hit-testing: `if (committed.get(i).contains(e.getPoint())) { selected = committed.get(i); break; }`.
3. Draw `selected` orange, the rest light blue.
4. Add the button method: **two overlapping rectangles** at `(20, 20, 120, 80)` and `(80, 60, 120, 80)`.
5. Click in the overlap — the **second** one (added last, drawn on top) must win. That's why the loop goes backwards from `committed.size() - 1` to `0`.
6. Add a menu item `Arkiv ▸ Rensa markering` with accelerator `ctrl A` that sets `selected = null` and repaints.

**Rules:** `selected` is a **field** (it must survive `repaint()`), not a local. Hit-testing happens in `mousePressed`. No `instanceof`.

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

    void clearSelection() {
        selected = null;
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

            JMenuBar bar = new JMenuBar();
            JMenu file = new JMenu("Arkiv");
            JMenuItem clear = new JMenuItem("Rensa markering");
            clear.setAccelerator(KeyStroke.getKeyStroke("ctrl A"));
            clear.addActionListener(e -> canvas.clearSelection());
            file.add(clear);
            bar.add(file);
            f.setJMenuBar(bar);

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
- **`selected` is a field**, so it survives `repaint()`; `paintComponent` just reads it and picks the colour. (`r == selected` compares *references* — "is this the same object?" — not "equal contents".)
- **`contains(e.getPoint())`** is the hit test — asking the rectangle itself. Asking each object "is it you?" instead of pulling its data apart is the shape of every pattern in the rest of the course.

## Check yourself

1. You added a `MouseAdapter` with `mousePressed` and `mouseDragged`, but dragging never fires. What is missing?
2. Why can't `EXIT_ON_CLOSE` be used together with a "save before exit?" question, and what do you use instead?
3. Why did the click counter have to be a field instead of `int clicks = 0;` inside `build()`?

**Key:** 1. `addMouseMotionListener(mouse)` — drag events come from `MouseMotionListener`; press/release from `MouseListener`. 2. `EXIT_ON_CLOSE` closes without asking; use `DO_NOTHING_ON_CLOSE` + a `WindowAdapter` overriding `windowClosing`, ask with `JOptionPane.showConfirmDialog`, and call `frame.dispose()` only if they say yes. 3. A lambda can only change fields, not local variables — the compiler says "must be final or effectively final".

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Wire buttons and menu items with listeners — and with a `Map` lookup instead of `if` chains.
- Handle a full mouse press → drag → release gesture, with the state kept in fields.
- Hit-test a point and select an element.
- Guard window closing with a confirm dialog — and know how to veto it.

**Next:** `lessons/11-mvc-and-layers.md` — split an app into Model, View and Controller boundaries.
