# 09 — Extra exercises

**Allowed concepts:** lessons 00–09 — `JFrame`, `JPanel`, `JButton`, `JLabel`, `JTextArea`, `JTextField`, `JScrollPane`, `JMenuBar`/`JMenu`/`JMenuItem`, `JOptionPane`, `JFileChooser`, layouts (`BorderLayout`, `FlowLayout`, `GridLayout`, `BoxLayout`), custom `paintComponent`, `repaint`, `SwingUtilities.invokeLater`.

No events beyond "click runs code" (10): no mouse dragging, no key bindings, no file I/O.

In Eclipse, put these classes in package `ex09` of your `playground` project (right-click `ex09` ▸ New ▸ Class; run with Run As ▸ Java Application).

## Exercise 1 — Keypad with GridLayout

**Goal:** A 4×4 button grid that is correct at any window size.

**Build:**
1. Create class `Keypad` in package `ex09`: `JFrame` 320×320 (client), `GridLayout(4, 4, 4, 4)`.
2. Buttons `7 8 9 /`, `4 5 6 *`, `1 2 3 -`, `0 . = +`, each prints its label.
3. Set a larger font on the buttons; run, resize, confirm the grid stays square and fills the window.

**Rules:** one layout manager for the grid; no absolute `setBounds`.

## Exercise 2 — A paint panel with state

**Goal:** A custom-painted panel that reads its data from fields and repaints on a button.

**Build:**
1. Create class `PaintPanelDemo` in package `ex09`: a `JPanel` subclass with a `List<java.awt.Rectangle>` field and 3 rectangles added in the constructor.
2. Override `paintComponent(Graphics g)`: `super.paintComponent(g)`, then fill each rectangle with a colour, then draw a circle from a separate `Circle` field (use `java.awt.geom.Ellipse2D` or `drawOval`).
3. Add a `Rita om` button that adds one random-position rectangle and calls `repaint()`.
4. Run, resize, click `Rita om` several times.
5. Delete `super.paintComponent(g)` and observe what breaks (smearing on resize) — then put it back.

**Rules:** no drawing in the button handler; the paint method only reads fields.

## Exercise 3 — Form with BoxLayout

**Goal:** A small form with labels above text fields and two buttons.

**Build:**
1. Create class `FormDemo` in package `ex09`: a `JPanel` with `BoxLayout` vertical.
2. `Namn` label + `JTextField(20)`; `E-post` label + `JTextField(20)`; a horizontal `JPanel` with `Spara` and `Avbryt` buttons.
3. `Spara` copies the two fields into a `JLabel` `"Sparat: namn <namn>, e-post <epost>"`; `Avbryt` clears both fields.
4. Add `setMaximumSize`/`setAlignmentX` if the fields stretch weirdly; run and resize.
5. Write 2 lines: when you'd pick `BoxLayout` over `BorderLayout` for this form.

**Rules:** nested panel for the button row; no absolute positioning.

## Solutions

### Exercise 1

```java
import javax.swing.*;
import java.awt.*;

public class Keypad {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Keypad");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            JPanel grid = new JPanel(new GridLayout(4, 4, 4, 4));
            String[] labels = {"7","8","9","/","4","5","6","*","1","2","3","-","0",".","=","+"};
            for (String l : labels) {
                JButton b = new JButton(l);
                b.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 20));
                b.addActionListener(e -> System.out.println(l));
                grid.add(b);
            }
            f.setContentPane(grid);
            f.setSize(320, 320);
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

**Why it works:** `GridLayout(4, 4)` makes all 16 cells equal and stretches them with the window — no pixel arithmetic. (Note `f.setSize` includes the title bar; for exact client size you'd use `contentPane.setPreferredSize` + `pack()`.)

### Exercise 2

```java
import javax.swing.*;
import java.awt.*;
import java.awt.geom.Ellipse2D;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

public class PaintPanelDemo extends JPanel {
    private final List<Rectangle> rects = new ArrayList<>();
    private final Ellipse2D.Double circle = new Ellipse2D.Double(200, 150, 60, 60);
    private final Random rnd = new Random();

    PaintPanelDemo() {
        setBackground(Color.WHITE);
        setPreferredSize(new Dimension(480, 320));
        rects.add(new Rectangle(20, 20, 80, 50));
        rects.add(new Rectangle(120, 60, 70, 90));
        rects.add(new Rectangle(240, 30, 100, 40));
    }

    void addRect() { rects.add(new Rectangle(rnd.nextInt(400), rnd.nextInt(260), 60, 40)); repaint(); }

    @Override protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        g.setColor(new Color(160, 190, 240));
        for (Rectangle r : rects) g.fillRect(r.x, r.y, r.width, r.height);
        Graphics2D g2 = (Graphics2D) g;            // Graphics2D can fill a Shape directly
        g2.setColor(Color.DARK_GRAY);
        g2.fill(circle);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Paint panel");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            PaintPanelDemo p = new PaintPanelDemo();
            JButton b = new JButton("Rita om");
            b.addActionListener(e -> p.addRect());
            f.add(p, BorderLayout.CENTER);
            f.add(b, BorderLayout.SOUTH);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

**Why it works:** `paintComponent` reads fields only — Swing can call it any number of times (resize, expose, `repaint()`). Without `super.paintComponent(g)` the old pixels remain behind the new drawing, producing smeared rectangles. `Ellipse2D` lets you fill a floating-point shape directly with `Graphics2D.fill`.

### Exercise 3

```java
import javax.swing.*;
import java.awt.*;

public class FormDemo {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Form");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            JPanel form = new JPanel();
            form.setLayout(new BoxLayout(form, BoxLayout.Y_AXIS));

            JTextField name = new JTextField(20);
            JTextField email = new JTextField(20);
            JLabel result = new JLabel(" ");

            form.add(new JLabel("Namn"));
            form.add(name);
            form.add(new JLabel("E-post"));
            form.add(email);

            JPanel buttons = new JPanel();
            JButton save = new JButton("Spara");
            JButton cancel = new JButton("Avbryt");
            save.addActionListener(e -> result.setText("Sparat: namn " + name.getText() + ", e-post " + email.getText()));
            cancel.addActionListener(e -> { name.setText(""); email.setText(""); result.setText(" "); });
            buttons.add(save);
            buttons.add(cancel);

            JPanel root = new JPanel(new BorderLayout());
            root.add(form, BorderLayout.CENTER);
            root.add(buttons, BorderLayout.SOUTH);
            root.add(result, BorderLayout.NORTH);

            f.setContentPane(root);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }
}
```

**Why it works:** `BoxLayout` stacks the label/field pairs top-to-bottom; the button row is a nested `FlowLayout` panel so the buttons stay side-by-side. `pack()` sizes the window to the preferred sizes of the fields. `BoxLayout` is the right pick when vertical order matters and components aren't stretching; `BorderLayout` is still better for the outer five-region structure.
