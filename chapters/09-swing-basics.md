# Chapter 9 — Swing basics

**Part:** Foundations · **Est. time:** 3 h · **Course link:** Modul 0 Steg 1 tutorials 5 (Grafiska gränssnitt, grund) & 6 (fördjupning 1–3)

## Goals

- Build a working desktop window from code: `JFrame`, `JPanel`, `JLabel`, `JButton`, `JTextField`, `JTextArea`, `JMenuBar`/`JMenu`/`JMenuItem`, `JScrollPane`, `JFileChooser`, dialogs. (No GUI builder needed; the labs' views are hand-coded.)
- Choose and combine layouts well enough to produce a usable notepad-ish and a drawing-ish window.
- Know Swing's threading rule: all UI work on the **Event Dispatch Thread (EDT)**; `SwingUtilities.invokeLater`; why blocking work in a listener freezes the UI.
- Understand "custom drawing" basics: overriding `paintComponent(Graphics)` and calling `repaint()` — this is the seam the Labb 4 drawing API plugs into.

## Reading

- Oracle Swing tutorial — <https://docs.oracle.com/javase/tutorial/uiswing/index.html>:
  - *Using Swing Components*: `JFrame`, `JPanel`, `JButton`, `JLabel`, `JTextArea`, `JTextField`, `JMenuBar`, `JFileChooser`, `JOptionPane`/dialogs. 60 min.
  - *Laying Out Components Within a Container*: `FlowLayout`, `BorderLayout`, `GridLayout`, `BoxLayout`, and skim "Why Layout Managers?"/`GridBagLayout` intro. 30 min.
  - *Performing Custom Painting*: `paintComponent`, `Graphics`, `repaint`, "The Graphics Object", "Refining the Drawing". 25 min.
  - *Concurrency in Swing*: The Event Dispatch Thread + `SwingUtilities.invokeLater`. 15 min.
- Course tutorials 5 and 6 (grund first: the two first lessons; fördjupning 1–3 optional). 30 min.

## Cheat sheet

**Window skeleton**

```java
public class DemoView {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Demo");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            JPanel p = new JPanel(new BorderLayout());
            p.add(new JLabel("Hello"), BorderLayout.NORTH);
            p.add(new JScrollPane(new JTextArea(10, 30)), BorderLayout.CENTER);
            p.add(new JButton("Save"), BorderLayout.SOUTH);
            f.setContentPane(p);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

**Layout quick guide**

| Layout | Effect | Typical |
|---|---|---|
| `BorderLayout` | 5 regions: NORTH/CENTER/SOUTH/EAST/WEST; CENTER grows | frame root: menu top, canvas center, toolbar/tools side |
| `FlowLayout` | wraps components left→right (default for `JPanel`) | tool buttons, colour swatches |
| `GridLayout` | equal cells, `rows`/`cols` | keypads, button grids |
| `BoxLayout` | vertical/horizontal stacking with struts/glue | forms |
| `GridBagLayout` | constraints per cell — powerful, fiddly | last resort for fine forms |
| `null` layout (`setLayout(null)` + `setBounds`) | manual pixels — avoid when you can | only if you must place absolutely |

**Menus & dialogs**: `JMenuBar mb = new JMenuBar(); JMenu file = new JMenu("File"); file.add(new JMenuItem("New")); mb.add(file); frame.setJMenuBar(mb);` — don't forget to attach it. `JFileChooser fc = new JFileChooser(); fc.showOpenDialog(frame)` returns an int you check. `JOptionPane.showConfirmDialog(parent, "Save before exit?", "Unsaved", JOptionPane.YES_NO_CANCEL_OPTION)` returns `JOptionPane.YES_OPTION` etc. (Yes — these dialogs are exactly how such features are phrased in the labs.)

**Custom painting**

```java
class Canvas extends JPanel {
    @Override protected void paintComponent(Graphics g) {
        super.paintComponent(g);          // always first: clears background
        Graphics2D g2 = (Graphics2D) g;    // for stroke/antialias
        g2.setStroke(new BasicStroke(2f));
        g2.drawLine(10, 10, 100, 60);
    }
}
// somewhere: canvas.repaint();
```

Use `Graphics` for lines/strings/rects, `Graphics2D` for `setStroke`, `setColor`, `create()`/`dispose()` on a copied graphics when you change state per-element, `setRenderingHint(KEY_ANTIALIASING, ...)` so shapes look right. Coordinates: `(0,0)` top-left, y grows down, unit = pixel.

**Threading**: never do long work in an event handler; the EDT must stay free. `SwingWorker` for background work (usually not needed in the labs). Never touch Swing components from a non-EDT thread.

## Exercises

**9.1 — "Hello, window".** Write a runnable `Main` that opens a `JFrame` (title = your name), with a `JLabel` in `BorderLayout.NORTH`, a `JTextArea` inside a `JScrollPane` in CENTER, and a `JButton` in SOUTH. Run it from Eclipse. Deliverable: code + screenshot/short description in notes.

**9.2 — Layout three ways.** Recreate the same window three times, changing only the root `JPanel` layout: `FlowLayout`, `GridLayout(1,3)`, `BorderLayout` (all three regions). Then answer in two sentences which you'd pick for (a) a row of toolbar buttons, (b) a canvas + tool palette + status bar, (c) a 2×3 grid of options. Keep your favourite of the three as the base for 9.3.

**9.3 — A notepad-shaped window, no logic.** Build a window with a `JMenuBar` containing *File* with `New`, `Open`, `Save`, `Save As`, `Exit` items, a `JTextArea` centre, and a status `JLabel` (bottom) showing `"Empty"`. Clicking the menu items only sets the status label text to the item's name (observe/prove that the item's action fires). No file I/O at all here — that's a later chapter. Record in notes: which class receives the event, and how do you know which item was clicked?

**9.4 — File chooser + confirm dialog, hardcoded answers.** From 9.3, make `Open` show `JFileChooser`, print the chosen `File` to the status label (not reading it), and make `Exit` show `JOptionPane.showConfirmDialog(...)`; print which option constant came back. Note the returned `int` values/constants; be careful with `showOpenDialog` returning `APPROVE_OPTION` vs `CANCEL_OPTION`.

**9.5 — Custom paint panel.** Write a `JPanel` subclass that overrides `paintComponent` and draws a rectangle, a circle (via `drawOval` or `Graphics2D.draw`/`fill`), a line with `BasicStroke(4f)`, and a string. Add a button "Redraw" that calls `repaint()`. Then resize the window: does the drawing stay? Explain in one sentence where the drawing comes from (state stored vs recomputed). Note what `super.paintComponent(g)` does if you delete it.

**9.6 — LAYOUT BOSS: drawing-app frame.** Build (UI only, no model, no logic) a window that has: a left palette of 3 figure buttons and a line-thickness selector (e.g. `JComboBox<Integer>` or 3 buttons), a central custom-paint canvas area, and a bottom status label. Use a nested layout (`BorderLayout` root with `FlowLayout`/`BoxLayout` palette WEST). Buttons just print to console. Deliverable: compiles, runs, you can alpha-resize the window without the palette breaking.

**9.7 — EDT check.** Add a `Thread.sleep(3000)` inside one button's handler. Notice the window freeze (click other buttons/repaint during sleep). Then fix by replacing the sleep with a `javax.swing.Timer` that updates a label after 3 s — the timer's action fires later on the EDT, so the UI stays responsive while you wait. Write two lines: what must never run on the EDT, and what does.

**9.8 — Dialogs cheat list.** Enumerate the 4 Swing classes/constants needed for: "ask yes/no/cancel", "let the user pick a file to save", "show an error message", "ask for a single line of text" (`JOptionPane.showInputDialog`). One code line each in notes.

## Done when

- [ ] I can build a window with menu bar, text area, toolbar and status bar that runs.
- [ ] I chose a layout deliberately and can say how it behaves on resize.
- [ ] My custom `paintComponent` draws shapes with correct colours/strokes after `super.paintComponent(g)` and repaints on demand.
- [ ] I can explain the EDT rule and fixed a freeze once.
- [ ] I can use `JFileChooser` and `showConfirmDialog` and know which constants to compare against.
