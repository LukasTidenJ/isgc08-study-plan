# 09 — Swing basics

**Goal:** Build a window with a menu bar, a text area in a scroll pane, buttons, a status label, and a custom-painted panel.

**Before this:** `lessons/08-collections-and-generics.md`

**Time:** 50–65 min.

---

> **Start in 2 minutes:** Create `playground/NotepadShape.java` with the empty skeleton `public class NotepadShape { public static void main(String[] args) { } }` — you'll paste the window code into it from Type it.

## The idea

A Swing window is three kinds of object:

- a **`JFrame`** — the actual window (title bar, close button, content area);
- **`JPanel`s** — invisible rectangles that *hold* things and *lay them out* (a root panel, a palette panel, a canvas panel);
- **components** — the things you see: `JButton`, `JLabel`, `JTextArea`, `JTextField`, and so on.

You build all of it from code: `new JFrame("title")`, `new JButton("Save")`, `panel.add(...)`. **Layout managers** decide where the components go — you don't type pixel coordinates for the whole window. You pick one layout per panel:

| Layout | What it does | Use for |
|---|---|---|
| `BorderLayout` | 5 regions: `NORTH` `SOUTH` `EAST` `WEST` + `CENTER` (which grows) | the frame root: toolbar top, canvas centre, status bottom |
| `FlowLayout` | lays things left → right, wraps (default for a `JPanel`) | rows of buttons, palette |
| `GridLayout` | equal cells | keypads, button grids |
| `BoxLayout` | stacks vertically or horizontally | vertical palettes, forms |

**Everything you see in a window is built on the Event Dispatch Thread (EDT)** — Swing's one UI thread. So build the window inside:

```java
SwingUtilities.invokeLater(() -> { ... build the frame here ... });
```

Read the `() -> { ... }` as "later, when the UI thread is ready, run this block". **Rule:** never do slow work (`Thread.sleep`, big loops) inside a button handler — it freezes the window while it runs.

**Components you'll use:** `JTextArea` (multi-line text) always goes inside **`new JScrollPane(textArea)`** so it gets scrollbars. For menus: a `JMenuBar` → `JMenu("Arkiv")` → `JMenuItem("Nytt")`, then `frame.setJMenuBar(bar)`. For dialogs: `JOptionPane.showMessageDialog(..., "text")`, `JOptionPane.showConfirmDialog(...)`, and `JFileChooser` with `showOpenDialog(frame)` / `showSaveDialog(frame)`.

**Custom painting** = overriding `paintComponent(Graphics g)` on a `JPanel`. Your **state lives in fields**; the method only *draws the fields*; calling `repaint()` asks Swing to call it again. Always start with `super.paintComponent(g)` (clears the background). Coordinates: `(0,0)` top-left, y goes down.

## Type it — build it up

Make `playground/NotepadShape.java`. After each step: compile (`javac -d out playground/NotepadShape.java`) and run (`java -cp out NotepadShape`).

**Step 1 — an empty window.**

```java
import javax.swing.*;

public class NotepadShape {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Anteckningar");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setSize(400, 300);
            frame.setLocationRelativeTo(null);   // centre it on screen
            frame.setVisible(true);
        });
    }
}
```

*You should see:* a 400×300 window titled *Anteckningar*. Close it with the red button — the program ends (`EXIT_ON_CLOSE`).

**Step 2 — put things in it with a layout.** Add a text area (in a scroll pane), a status label and a panel with a button:

```java
import javax.swing.*;
import java.awt.*;

public class NotepadShape {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Anteckningar");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            JTextArea text = new JTextArea(10, 30);
            JLabel status = new JLabel("status: ready");
            JButton save = new JButton("Spara");
            save.addActionListener(e -> System.out.println("save clicked"));

            JPanel root = new JPanel(new BorderLayout());
            root.add(new JScrollPane(text), BorderLayout.CENTER);   // grows
            root.add(save, BorderLayout.NORTH);                     // top
            root.add(status, BorderLayout.SOUTH);                   // bottom

            frame.setContentPane(root);
            frame.pack();                                           // size to fit contents
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
        });
    }
}
```

Run it. **Resize** the window: the text area grows, the button and status stay put. Click **Spara** — the terminal prints `save clicked` (a first event listener; lesson 10 makes it do real work).

**Step 3 — a menu bar.** Add before `frame.setContentPane(root);`:

```java
JMenuBar bar = new JMenuBar();
JMenu file = new JMenu("Arkiv");
JMenuItem newItem = new JMenuItem("Nytt");
newItem.addActionListener(e -> {
    text.setText("");
    status.setText("new document");
});
file.add(newItem);
bar.add(file);
frame.setJMenuBar(bar);
```

Run it: `Arkiv ▸ Nytt` clears the text area and updates the status — because `text` and `status` are variables the lambda can see.

**Step 4 — your own painted panel.** Create a second file `playground/PaintPanel.java`:

```java
import javax.swing.*;
import java.awt.*;

public class PaintPanel extends JPanel {
    private final int x = 40, y = 40, w = 120, h = 80;   // state in fields

    PaintPanel() {
        setPreferredSize(new Dimension(300, 200));
        setBackground(Color.WHITE);
    }

    @Override protected void paintComponent(Graphics g) {
        super.paintComponent(g);              // clears the background first
        g.setColor(new Color(200, 220, 255));
        g.fillRect(x, y, w, h);
        g.setColor(Color.DARK_GRAY);
        g.drawRect(x, y, w, h);
        g.drawString("hello paint", x, y - 6);
    }
}
```

In `NotepadShape.main`, replace `new JScrollPane(text)` in `CENTER` with `new PaintPanel()`. Run it — you see the rectangle. Now **resize**: the drawing stays (it comes from the fields, drawn fresh every time). Delete `super.paintComponent(g)` and resize to see the smearing bug — put it back.

## Exercise — build it yourself

Build a **notepad-shaped window** — no file I/O yet.

1. `playground/NotepadWindow.java`: `JFrame` titled `"Anteckningar"` with `EXIT_ON_CLOSE`.
2. Menu bar `Arkiv` with five items: `Nytt`, `Öppna`, `Spara`, `Spara som…`, `Avsluta` — each **sets the status label** to its own name (see Step 3's lambda pattern; you can loop over an array of names and use that same name inside each lambda).
3. A `JTextArea(10, 40)` inside a `JScrollPane` → `BorderLayout.CENTER`.
4. A `JLabel` status in `BorderLayout.SOUTH` starting as `"status: ready"`.
5. A **palette** in `BorderLayout.WEST`: a `JPanel` with `BoxLayout` stacked vertically (see the cheat sheet below) holding 3 buttons: `Linje`, `Rektangel`, `Cirkel` — each sets the status label to its name.
6. Run, resize, click every button and menu item.

**Layout skeleton for the vertical palette:**

```java
JPanel palette = new JPanel();
palette.setLayout(new BoxLayout(palette, BoxLayout.Y_AXIS));
palette.add(new JButton("Linje"));      // + addActionListener on each
// ...
```

**Rules:** no file reading/writing. No custom painting in this exercise. All UI-building inside `invokeLater`.

## Solution — compare after you finish

```java
import javax.swing.*;
import java.awt.*;

public class NotepadWindow {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Anteckningar");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            JLabel status = new JLabel("status: ready");
            JTextArea text = new JTextArea(10, 40);

            JMenuBar bar = new JMenuBar();
            JMenu file = new JMenu("Arkiv");
            for (String name : new String[]{"Nytt", "Öppna", "Spara", "Spara som…", "Avsluta"}) {
                JMenuItem item = new JMenuItem(name);
                item.addActionListener(e -> status.setText(name));
                file.add(item);
            }
            bar.add(file);
            frame.setJMenuBar(bar);

            JPanel palette = new JPanel();
            palette.setLayout(new BoxLayout(palette, BoxLayout.Y_AXIS));
            for (String shape : new String[]{"Linje", "Rektangel", "Cirkel"}) {
                JButton b = new JButton(shape);
                b.addActionListener(e -> status.setText(shape));
                palette.add(b);
            }

            JPanel root = new JPanel(new BorderLayout(8, 8));
            root.add(palette, BorderLayout.WEST);
            root.add(new JScrollPane(text), BorderLayout.CENTER);
            root.add(status, BorderLayout.SOUTH);

            frame.setContentPane(root);
            frame.pack();
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
        });
    }
}
```

**Why it works:**

- **`BorderLayout`** is what makes the notepad shape: `WEST` palette, `CENTER` growing text area, `SOUTH` status pinned to the bottom.
- **The `for` loops create one listener per item**, and each lambda captures *its own* `name` — no `if (item == …)` anywhere.
- **`JScrollPane` around the `JTextArea`** is what gives you scrollbars; without it long text just clips.
- **`frame.pack()`** sizes the window to the preferred sizes of its content; `setLocationRelativeTo(null)` centres it.

## Check yourself

1. Which layout gives "canvas in the middle grows, status bar at the bottom stays"?
2. Why call `super.paintComponent(g)` first in a custom panel?

**Key:** 1. `BorderLayout` — `CENTER` gets the extra space, `SOUTH` keeps its height. 2. It clears the panel's background before you draw; without it, old pixels smear on repaint/resize.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a Swing window from code: menu bar, text area in a scroll pane, buttons, status bar.
- Pick a layout manager and say how it behaves when the window resizes.
- Draw in `paintComponent` from fields and repaint with `repaint()`.
- Explain the EDT rule and start the UI inside `SwingUtilities.invokeLater`.

**Next:** `lessons/10-events-and-mouse.md` — make the buttons and the mouse do things.
