# Labb 4 inkr. 2 — Full drawing program + VG features

> **Do after:** lessons 17–19 (Composite, Facade, Chain of Responsibility), after inkr. 1 works.
> **This is the oral exam basis.** You must be able to run it in Eclipse and explain it.
> **Docs:** lesson 20, `oral-exam-simulator.md`, `templates/labb-selfreview.md`.

## First 15 minutes (do this now)

1. Open your `labb4` project in Eclipse and confirm your inkr. 1 still runs (your test/main prints or draws something).
2. Right-click `src` ▸ **New ▸ Package** → `controller`. Repeat for `view`.
3. In `view`, right-click ▸ **New ▸ Class** → name `MainView`, superclass `javax.swing.JFrame`. Replace the class body with a blank window:
   ```java
   package view;

   import javax.swing.*;
   import java.awt.*;

   public class MainView extends JFrame {
       public MainView() {
           setTitle("Ritprogram");
           setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
           JPanel canvas = new JPanel();
           canvas.setPreferredSize(new Dimension(600, 400));
           canvas.setBackground(Color.WHITE);
           setContentPane(canvas);
           pack();
           setLocationRelativeTo(null);
       }
   }
   ```
4. In `app`, create a `Main` (or edit your existing one) and run it:
   ```java
   package app;

   import javax.swing.SwingUtilities;

   public class Main {
       public static void main(String[] args) {
           SwingUtilities.invokeLater(() -> new view.MainView().setVisible(true));
       }
   }
   ```
5. Run As ▸ Java Application. A blank white window titled **Ritprogram** opens.

**Done when:** the blank window opens in Eclipse. No buttons, no mouse, no drawing yet — next session adds the View controls (figure buttons, thickness, colours, status line) and the Controller.


---

## What you build

The **complete graphical drawing program** on top of inkr. 1:

- **Controller** + **View** (AWT/Swing) around your Model Facade.
- Buttons and mouse to choose **figure**, **line thickness**, **colour**; choose **placement** and **size**; the drawing is rendered.
- At start: if a saved drawing exists, load it (via the Model) and show it.
- At exit: save the drawing (via the Model).

**VG-level features** (checked at the oral exam — the spec says these need a **Chain of Responsibility**):

| Feature | How the user does it |
|---|---|
| **Move** any element | press and hold the mouse button on the element, drag |
| **Delete** any element | select it with the pointer + a delete function (button or key) |
| **Resize** any element | grab a corner of the element and drag |

## Requirements (from the kursplan)

| # | Requirement |
|---|---|
| R1 | Builds on inkr. 1; the Model keeps its Composite + persistence + Facade. |
| R2 | Controller + View with graphics (AWT/Swing). |
| R3 | Controls (buttons) and mouse movements choose figure, thickness, colour, placement and size. |
| R4 | Saved drawing loads at start and shows in the View; drawing saves at exit. |
| R5 | Use the **Facade** for the interface between MVC layers. |
| R6 | You may adapt the engine; adapt your Model with **Adapters** if needed. |
| R7 | **VG:** move, delete and resize any element using a **Chain of Responsibility**. |

## Build plan (8–14 h)

1. **View skeleton** (1.5 h): window with palette (figure buttons, thickness, colours), canvas panel, status line. No logic — buttons print.
2. **Controller** (2 h): listens to view events, calls Model Facade, tells view to repaint. Controller owns gesture state (press anchor, current drag).
3. **Rendering + colour/thickness** (1.5 h): custom paint canvas reads the drawing from the Facade; toolbar values flow to Model.
4. **Place & size with mouse** (2 h): press → drag → release on canvas; create the chosen element at that rectangle.
5. **Load/save at start/exit** (1 h): Model already does it — wire it into the app lifecycle.
6. **VG: Chain of Responsibility** (2–4 h): answer your lesson 19 questions on paper first; implement the chain; then move/delete/resize.
7. **Tests + demo rehearsal** (1–2 h): `MANUAL-TEST.md`, round-trip after moves, a 5-minute Eclipse demo (lesson 20).

## Self-check gate

- [ ] App starts, loads the saved drawing, shows it.
- [ ] You can draw line, rectangle, circle with chosen thickness and colours.
- [ ] Move / delete / resize work on any element.
- [ ] The Chain of Responsibility is real — you can step-debug it and narrate the order.
- [ ] One boundary class per MVC layer crossing (communication matrix).
- [ ] Fresh clone imports in Eclipse and runs; saved file at exit reloads at start.
- [ ] 5-minute demo rehearsed twice without notes.

## There is no solution here

Lesson 19 builds a toy approval chain and walks the course's `example_chain_of_responsibility` with a step-debug. The lab's chain is yours — answer the lesson 19 questions before coding.
