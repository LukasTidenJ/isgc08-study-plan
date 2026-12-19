# 09 — Swing basics

**Goal:** Build a window with a menu bar, a text area in a scroll pane, buttons, a status label, and a custom-painted panel.

**Before this:** `lessons/08-collections-and-generics.md`

**Time:** 50–65 min.

---

> **Start in 2 minutes:** Create `playground/NotepadShape.java` with the empty skeleton `public class NotepadShape { public static void main(String[] args) { } }` — you'll paste the window code into it from Type it.

## The idea

A Swing window is a **`JFrame`**. You put a **`JPanel`** (or several nested panels) in it as the content pane, then add components: `JButton`, `JLabel`, `JTextField`, `JTextArea`, `JComboBox`, `JMenuBar`/`JMenu`/`JMenuItem`. Every component is a Java object with methods — you build the UI in code (`new JFrame()`, `new JButton("Save")`), no GUI builder needed.

**Layout managers** decide where components go. You do not type pixel coordinates for the whole window; you pick a layout for each panel:

| Layout | What it does | Use for |
|---|---|---|
| `BorderLayout` | 5 regions (`NORTH`, `CENTER`, `SOUTH`, `WEST`, `EAST`); `CENTER` takes the leftover space | the frame root: menu/toolbar top, canvas centre, status bottom |
| `FlowLayout` | lays components left → right, wraps | toolbars, rows of colour swatches |
| `GridLayout` | equal cells in a grid | keypads, button grids |
| `BoxLayout` | stacks vertically or horizontally with struts/glue | forms, side palettes |
| `GridBagLayout` | constraints per cell — powerful, fiddly | last resort for fine forms |

A `JTextArea` goes inside a **`JScrollPane`** so it gets scrollbars. Menus: build `JMenuBar`, add `JMenu`s, add `JMenuItem`s, then `frame.setJMenuBar(bar)`. Dialogs: `JOptionPane.showMessageDialog(...)`, `showConfirmDialog(...)`, and `JFileChooser.showOpenDialog(parent)` / `showSaveDialog(parent)` (where the return value tells you whether the user pressed approve or cancel).

**Custom painting** is a method you override: `protected void paintComponent(Graphics g)` on a `JPanel`. Your state lives in fields on the panel; the paint method only draws the current state; `repaint()` asks Swing to call `paintComponent` again. Always call `super.paintComponent(g)` first (it clears the background) and remember coordinates start at `(0,0)` **top-left**, y growing downward.

> First time you see `e -> ...`? That's a **lambda** — read [java-primer.md](../java-primer.md) §4 (2 min). It means "when this happens, do that". You'll copy this pattern a lot.

**The threading rule:** all UI work happens on the **Event Dispatch Thread (EDT)**. Build windows inside `SwingUtilities.invokeLater(() -> { ... });`. Never do slow work (`Thread.sleep`, file I/O over a network, big loops) inside an event handler — it freezes the window while it runs.

## Type it

`playground/NotepadShape.java` — one window with a menu, a text area and a status bar:

```java
import javax.swing.*;
import java.awt.*;

public class NotepadShape {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Anteckningar");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            JMenuBar bar = new JMenuBar();
            JMenu file = new JMenu("Arkiv");
            JMenuItem newItem = new JMenuItem("Nytt");
            newItem.addActionListener(e -> System.out.println("Nytt clicked"));
            file.add(newItem);
            bar.add(file);
            frame.setJMenuBar(bar);

            JTextArea text = new JTextArea(10, 30);
            JLabel status = new JLabel("status: ready", SwingConstants.LEFT);

            JPanel root = new JPanel(new BorderLayout());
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

```bash
javac -d out playground/NotepadShape.java
java -cp out NotepadShape
```

Click the menu item — the terminal prints. Resize the window: the text area grows and the status bar stays at the bottom. That's `BorderLayout`.

## Exercise — build it yourself

Build a **notepad-shaped window** with no file I/O.

1. Create `playground/NotepadWindow.java`.
2. `JFrame` titled `"Anteckningar"`, `EXIT_ON_CLOSE`.
3. Menu bar: `Arkiv` with `Nytt`, `Öppna`, `Spara`, `Spara som…`, `Avsluta` — each prints its name to the terminal.
4. `JTextArea` (10 rows, 40 cols) inside a `JScrollPane` in `BorderLayout.CENTER`.
5. `JLabel` status in `BorderLayout.SOUTH` showing `"status: ready"` initially; make each menu item also set the status label to the item's name.
6. Add a `JPanel` palette in `BorderLayout.WEST` with 3 buttons (`Linje`, `Rektangel`, `Cirkel`) in a `BoxLayout` stacked vertically.
7. Run, resize, click every button and every menu item. Tab focus should be sensible (`setFocusable` not needed unless something is broken).

**Rules:** no file reading/writing. No custom painting yet. All UI-building inside `invokeLater`.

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

- **`BorderLayout` on the root** gives the classic notepad shape: menu on top (frame menu bar), palette left, text centre expanding, status pinned at the bottom.
- **The action listeners are lambdas** — one line per item, and each knows its own name (`name` captured from the loop). We'll make them not print in lesson 10.
- **`JScrollPane` around `JTextArea`** is what gives scrollbars; a bare text area just clips.
- **`SwingUtilities.invokeLater`** puts the window creation on the EDT, the thread that owns all Swing components.
- **`frame.pack()`** sizes the window to its content; `setLocationRelativeTo(null)` centres it.

## Check yourself

1. Which layout gives "canvas in the middle grows, status bar at the bottom stays"?
2. Why must you call `super.paintComponent(g)` before drawing in a custom `JPanel`?

**Key:** 1. `BorderLayout` — `CENTER` gets the extra space, `SOUTH` stays fixed height. 2. It clears the panel's background before your drawing (otherwise old pixels smear); without it, painting artefacts accumulate on repaint/resize.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a Swing window from code: menu bar, text area in a scroll pane, buttons, status bar.
- Pick a layout manager and say how it behaves when the window resizes.
- Draw in `paintComponent` from fields and repaint with `repaint()`.
- Explain the EDT rule and start the UI inside `SwingUtilities.invokeLater`.

**Next:** `lessons/10-events-and-mouse.md` — make the buttons and the mouse do things.
