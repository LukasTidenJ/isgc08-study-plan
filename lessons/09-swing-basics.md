# 09 — Swing basics

**Goal:** Build a window with a menu bar, a text area in a scroll pane, buttons, a status label, and a custom-painted panel.

**Before this:** `lessons/08-collections-and-generics.md`

**Time:** 50–65 min.

---

> **Start in 2 minutes:** In Eclipse, right-click `src` in your `playground` project ▸ **New ▸ Package** ▸ `lesson09`. Right-click `lesson09` ▸ **New ▸ Class** ▸ `NotepadShape`. That's where the window code goes — Step 1 turns it into a window.

## The idea

A Swing window is made of three kinds of object:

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

**Every Swing program starts the same way.** A window is built on Swing's one UI thread (the **EDT**, Event Dispatch Thread), so the build code goes inside:

```java
SwingUtilities.invokeLater(() -> { ... build the frame here ... });
```

Read the `() -> { ... }` as "later, when the UI thread is ready, run this block". Copy this wrapper as-is in every Swing program — you don't need to understand it to use it. **Rule:** never do slow work (`Thread.sleep`, big loops) inside a button handler — it freezes the window while it runs.

**Clicking a button** uses a **listener**: a small piece of code you hand to the button, which Swing runs when the button is clicked:

```java
save.addActionListener(e -> System.out.println("save clicked"));
```

`e -> ...` is a lambda (a one-line method, [java-primer.md](../java-primer.md) §4): "given the click event `e`, do this". Lesson 10 goes deep on events; today one line is enough.

**Components you'll use:** `JTextArea` (multi-line text) always goes inside **`new JScrollPane(textArea)`** so it gets scrollbars. For menus: a `JMenuBar` → `JMenu("Arkiv")` → `JMenuItem("Nytt")`, then `frame.setJMenuBar(bar)`. For dialogs later: `JOptionPane.showMessageDialog(...)`, `JOptionPane.showConfirmDialog(...)`, and `JFileChooser` with `showOpenDialog(frame)` / `showSaveDialog(frame)`.

**Custom painting** = overriding `paintComponent(Graphics g)` on a `JPanel`. Your **state lives in fields**; the method only *draws the fields*; calling `repaint()` asks Swing to call it again. Always start with `super.paintComponent(g)` (clears the background). Coordinates: `(0,0)` top-left, y goes down.

## Type it — build it up

All the classes in this lesson go in package **`lesson09`** of your `playground` project. Create a class below the `package lesson09;` line Eclipse wrote, paste the code, save (⌘S) and run it: right-click in the editor ▸ **Run As ▸ Java Application**. (A window opens; the Console tab stays empty except for what you print.)

**Step 1 — an empty window.**

```java
import javax.swing.*;

public class NotepadShape {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Anteckningar");      // the window, with a title
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);  // red button ends the program
            frame.setSize(400, 300);                        // width 400, height 300
            frame.setLocationRelativeTo(null);              // centre it on screen
            frame.setVisible(true);                         // show it
        });
    }
}
```

Run it. *You should see:* a 400×300 window titled *Anteckningar*. Close it with the red button — the program ends (`EXIT_ON_CLOSE`).

**Step 2 — a text area and a status label, placed with `BorderLayout`.** Replace the file with:

```java
import javax.swing.*;
import java.awt.*;

public class NotepadShape {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Anteckningar");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            JTextArea text = new JTextArea(10, 30);         // 10 rows, about 30 characters wide
            JLabel status = new JLabel("status: ready");

            JPanel root = new JPanel(new BorderLayout());
            root.add(new JScrollPane(text), BorderLayout.CENTER);   // grows, gets scrollbars
            root.add(status, BorderLayout.SOUTH);                   // pinned to the bottom

            frame.setContentPane(root);                     // the root panel fills the window
            frame.pack();                                   // size the window to fit its contents
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
        });
    }
}
```

Run it and **resize** the window: the text area grows, the status label stays at the bottom.

**Step 3 — a button with a listener.** Add these two lines just before `JPanel root = ...`:

```java
            JButton save = new JButton("Spara");
            save.addActionListener(e -> System.out.println("save clicked"));
```

and add the button to the top of the root panel:

```java
            root.add(save, BorderLayout.NORTH);             // pinned to the top
```

Run it and click **Spara** — the Console prints `save clicked`. (A first event listener; lesson 10 makes it do real work.)

**Step 4 — a menu bar.** Add this block just before `frame.setContentPane(root);`:

```java
            JMenuBar bar = new JMenuBar();
            JMenu file = new JMenu("Arkiv");
            JMenuItem newItem = new JMenuItem("Nytt");
            newItem.addActionListener(e -> {
                text.setText("");                           // clear the text area
                status.setText("new document");
            });
            file.add(newItem);
            bar.add(file);
            frame.setJMenuBar(bar);
```

Run it: `Arkiv ▸ Nytt` clears the text area and changes the status — because `text` and `status` are variables the lambda can see.

**Step 5 — your own painted panel.** Create a second class `PaintPanel` in the same package `lesson09` (right-click `lesson09` ▸ New ▸ Class ▸ `PaintPanel`):

```java
import javax.swing.*;
import java.awt.*;

public class PaintPanel extends JPanel {
    private final int x = 40, y = 40, w = 120, h = 80;   // the state: where the rectangle is

    PaintPanel() {
        setPreferredSize(new Dimension(300, 200));       // how much space it asks for
        setBackground(Color.WHITE);
    }

    @Override protected void paintComponent(Graphics g) {
        super.paintComponent(g);              // clears the background first — always
        g.setColor(new Color(200, 220, 255));
        g.fillRect(x, y, w, h);
        g.setColor(Color.DARK_GRAY);
        g.drawRect(x, y, w, h);
        g.drawString("hello paint", x, y - 6);
    }
}
```

Now in `NotepadShape.main`, change one thing: replace `new JScrollPane(text)` in the `CENTER` line with `new PaintPanel()`. Leave everything else as it is (`text` just isn't shown any more — harmless). Save and run `NotepadShape` again (right-click in `NotepadShape`'s editor ▸ Run As ▸ Java Application) — you see the rectangle.

Now **resize**: the drawing stays (it comes from the fields, drawn fresh every time). Delete `super.paintComponent(g);` and resize to see the smearing bug — then put it back.

## Exercise — build it yourself

Build a **notepad-shaped window** — no file I/O yet.

1. Create class `NotepadWindow` in package `lesson09`: a `JFrame` titled `"Anteckningar"` with `EXIT_ON_CLOSE`.
2. A `JTextArea(10, 40)` inside a `JScrollPane` → `BorderLayout.CENTER`.
3. A `JLabel` status in `BorderLayout.SOUTH` starting as `"status: ready"`.
4. A **palette** in `BorderLayout.WEST`: a `JPanel` with `BoxLayout` stacked vertically holding 3 buttons: `Linje`, `Rektangel`, `Cirkel` — each sets the status label to its own name.
5. A menu bar `Arkiv` with five items: `Nytt`, `Öppna`, `Spara`, `Spara som…`, `Avsluta` — each **sets the status label** to its own name.
6. Run, resize, click every button and menu item.

**Palette skeleton** (fill in the listener lines yourself):

```java
JPanel palette = new JPanel();
palette.setLayout(new BoxLayout(palette, BoxLayout.Y_AXIS));   // stack top to bottom
JButton line = new JButton("Linje");
// TODO: line.addActionListener(e -> ...);
palette.add(line);
// TODO: two more buttons: Rektangel, Cirkel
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

            // menu bar: one item per name in the array
            JMenuBar bar = new JMenuBar();
            JMenu file = new JMenu("Arkiv");
            for (String name : new String[]{"Nytt", "Öppna", "Spara", "Spara som…", "Avsluta"}) {
                JMenuItem item = new JMenuItem(name);
                item.addActionListener(e -> status.setText(name));   // each lambda remembers its own name
                file.add(item);
            }
            bar.add(file);
            frame.setJMenuBar(bar);

            // palette: three buttons stacked vertically
            JPanel palette = new JPanel();
            palette.setLayout(new BoxLayout(palette, BoxLayout.Y_AXIS));
            for (String shape : new String[]{"Linje", "Rektangel", "Cirkel"}) {
                JButton b = new JButton(shape);
                b.addActionListener(e -> status.setText(shape));
                palette.add(b);
            }

            JPanel root = new JPanel(new BorderLayout(8, 8));   // 8 px gaps between the regions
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

*(Prefer writing the five menu items and three buttons out by hand? Totally fine — same behaviour, just more lines. The loop only saves typing.)*

**Why it works:**

- **`BorderLayout`** is what makes the notepad shape: `WEST` palette, `CENTER` growing text area, `SOUTH` status pinned to the bottom.
- **The `for` loops create one listener per item.** Each pass through the loop makes a new variable (`name` or `shape`), and that pass's lambda remembers its own — no `if (item == …)` anywhere.
- **`JScrollPane` around the `JTextArea`** is what gives you scrollbars; without it long text just clips.
- **`frame.pack()`** sizes the window to the preferred sizes of its content; `setLocationRelativeTo(null)` centres it.

## Check yourself

1. Which layout gives "canvas in the middle grows, status bar at the bottom stays"?
2. Why call `super.paintComponent(g)` first in a custom panel?
3. What does `SwingUtilities.invokeLater(() -> { ... })` do, in one sentence?

**Key:** 1. `BorderLayout` — `CENTER` gets the extra space, `SOUTH` keeps its height. 2. It clears the panel's background before you draw; without it, old pixels smear on repaint/resize. 3. It hands the block to Swing's UI thread to run when it's ready — the thread that all windows must be built and changed on.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a Swing window from code: menu bar, text area in a scroll pane, buttons, status bar.
- Pick a layout manager and say how it behaves when the window resizes.
- Draw in `paintComponent` from fields and repaint with `repaint()`.
- Explain the EDT rule and start the UI inside `SwingUtilities.invokeLater`.

**Next:** `lessons/10-events-and-mouse.md` — make the buttons and the mouse do things.
