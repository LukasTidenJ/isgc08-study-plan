# 10 — Extra exercises

**Allowed concepts:** lessons 00–10 — `ActionListener` (lambda/anonymous/inner class), `MouseAdapter`, `MouseMotionAdapter`, `KeyStroke` accelerators, `WindowAdapter`, `DocumentListener`, `JOptionPane`, `JFileChooser`, `repaint`, fields for gesture state.

In Eclipse, put these classes in package `ex10` of your `playground` project (right-click `ex10` ▸ New ▸ Class; run with Run As ▸ Java Application).

## Exercise 1 — Move a rectangle by dragging

**Goal:** Press *inside* the rectangle and drag it; the rectangle follows.

**Build:**
1. Create class `DragRect` in package `ex10`: a `JPanel` holding one `Rectangle rect = new Rectangle(100, 100, 120, 80)`.
2. `mousePressed`: if `rect.contains(e.getPoint())` store `offset = e.getPoint() - rect.topLeft` (store two ints or a `Point`), else set a `dragging = false` flag.
3. `mouseDragged`: only if dragging, set `rect.setLocation(e.getX() - offX, e.getY() - offY)` and `repaint()`.
4. `mouseReleased`: clear the flag.
5. Add both listeners. Press *outside* the rectangle and drag — nothing must move.

**Rules:** the offset must be from where you grabbed, not the rectangle's centre. Drag state in fields, never a local.

## Exercise 2 — Many handlers, no `if` chains

**Goal:** Five menu items and buttons with zero `if (e.getSource() == ...)`.

**Build:**
1. Create class `CommandTable` in package `ex10`: a window with buttons `Öppna`, `Spara`, `Nytt`, `Avsluta`, `Hjälp` and a status label.
2. Build a `Map<String, Runnable>` mapping each button's action command text to its behaviour (all set the status label except `Avsluta`).
3. One shared `ActionListener` looks up `e.getActionCommand()` in the map and runs (or shows "okänd" if missing).
4. Add a 6th button and change **no** existing handler — only the registration.
5. Write 1 line: which collection meets this need and why.

**Rules:** no `if`/`switch` on the source or command; `getActionCommand()` + map only.

## Exercise 3 — Close guard with veto

**Goal:** Ask before the window closes; stay open unless the user confirms.

**Build:**
1. Create class `CloseGuard` in package `ex10`: a `JFrame` with `setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE)`.
2. A `WindowAdapter` overriding `windowClosing` that calls `JOptionPane.showConfirmDialog(frame, "Stänga?", "Osparat", JOptionPane.YES_NO_CANCEL_OPTION)`.
3. `YES` → `frame.dispose()`; `NO`/`CANCEL` → do nothing (window stays open). Print which constant came back during testing.
4. Click the X twice: first NO (still there), then YES (closes).

**Rules:** `EXIT_ON_CLOSE` must not be set; `DISPOSE`/`dispose()` after confirmation only.

## Solutions

### Exercise 1

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class DragRect extends JPanel {
    private final Rectangle rect = new Rectangle(100, 100, 120, 80);
    private int offX, offY;
    private boolean dragging;

    DragRect() {
        setPreferredSize(new Dimension(480, 300));
        setBackground(Color.WHITE);
        MouseAdapter m = new MouseAdapter() {
            @Override public void mousePressed(MouseEvent e) {
                dragging = rect.contains(e.getPoint());
                if (dragging) { offX = e.getX() - rect.x; offY = e.getY() - rect.y; }
            }
            @Override public void mouseDragged(MouseEvent e) {
                if (!dragging) return;
                rect.setLocation(e.getX() - offX, e.getY() - offY);
                repaint();
            }
            @Override public void mouseReleased(MouseEvent e) { dragging = false; }
        };
        addMouseListener(m);
        addMouseMotionListener(m);
    }

    @Override protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        g.setColor(new Color(200, 220, 255));
        g.fillRect(rect.x, rect.y, rect.width, rect.height);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Drag rect");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            f.add(new DragRect());
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

**Why it works:** the `offset` keeps the grab point glued to the cursor — using the cursor directly as the top-left would jump the rectangle on the first drag event. `dragging` allows a press outside to safely do nothing. Both listeners must be added (drag events come only from `MouseMotionListener`).

### Exercise 2

```java
import javax.swing.*;
import java.awt.*;
import java.util.*;

public class CommandTable {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Commands");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            JLabel status = new JLabel("status: ready");
            JPanel buttons = new JPanel();
            Map<String, Runnable> actions = new LinkedHashMap<>();
            actions.put("Öppna",  () -> status.setText("öppnar…"));
            actions.put("Spara",  () -> status.setText("sparar…"));
            actions.put("Nytt",   () -> status.setText("nytt dokument"));
            actions.put("Hjälp",  () -> status.setText("hjälp"));
            actions.put("Avsluta", () -> System.exit(0));

            for (String name : actions.keySet()) {
                JButton b = new JButton(name);
                b.setActionCommand(name);
                b.addActionListener(e ->
                    actions.getOrDefault(e.getActionCommand(), () -> status.setText("okänd")).run());
                buttons.add(b);
            }
            f.add(buttons, BorderLayout.NORTH);
            f.add(status, BorderLayout.SOUTH);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

**Why it works:** the map is the dispatch table — adding a command is one `put` line; no existing handler changes. `getOrDefault` gives a safe fallback for unknown commands (the same `Map` idea you'll use in Factory and Chain of Responsibility).

### Exercise 3

```java
import javax.swing.*;
import java.awt.event.*;

public class CloseGuard {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Close guard");
            f.setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);
            f.addWindowListener(new WindowAdapter() {
                @Override public void windowClosing(WindowEvent e) {
                    int choice = JOptionPane.showConfirmDialog(
                        f, "Stänga?", "Osparat", JOptionPane.YES_NO_CANCEL_OPTION);
                    System.out.println("choice = " + choice);
                    if (choice == JOptionPane.YES_OPTION) f.dispose();
                }
            });
            f.setSize(300, 200);
            f.setVisible(true);
        });
    }
}
```

**Why it works:** `DO_NOTHING_ON_CLOSE` hands the close event to the listener instead of auto-closing; `dispose()` finally closes the window. `showConfirmDialog` returns one of `YES_OPTION`/`NO_OPTION`/`CANCEL_OPTION` (or `CLOSED_OPTION`), which you compare by constant — printing it during testing is how you stop guessing which constant you got.
