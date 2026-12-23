# 11 — MVC and layered architecture

**Goal:** Split a tiny app into Model, View and Controller, with one boundary class per layer, and draw the roles.

**Before this:** `lessons/10-events-and-mouse.md`, `lessons/06-interfaces-abstract-polymorphism.md`

**Time:** 50–70 min.

---

> **Start in 2 minutes:** In Eclipse, right-click `src` in your `playground` project ▸ **New ▸ Package** ▸ `lesson11`. That package will hold the counter's model, view and controller classes.

## The idea

You already know interfaces (lesson 06), Swing (09) and events (10). **MVC** is a rule for *who is allowed to know what* when those are combined:

| Layer | Responsible for | Must **not** know |
|---|---|---|
| **Model** | the data and the rules; saving/loading; that "something changed" | any widget, any Swing class, any dialog |
| **View** | showing the state, collecting input, showing dialogs | the Model's internals or its rules |
| **Controller** | turning a user action into Model calls; choosing what the View shows next | the View's internal widgets in detail |

The course adds a strict version of the rule: **only one class in each layer may communicate out of or into that layer.** So there is one **boundary class** per layer boundary — usually behind an interface — and the other classes of that layer stay invisible:

```
SwingCounterView ──implements──▶ CounterView (interface)      ← the View's one door
CounterModel     ──implements──▶ Counter  (interface)          ← the Model's one door
CounterController ──▶ Counter          (calls the Model door)
CounterController ──▶ CounterView       (calls the View door)
```

Three payoffs you will see in the labs:

1. **Swappable View** — Labb 3 replaces the Swing view with a console view, no Model/Controller changes.
2. **Testable** — a fake View or fake Model can implement the interface.
3. **Guarded change** — the boundary class is the only place to edit when a layer's contract changes.

**Why a `Map` is not needed here — the wiring lives in `main`.** `Main` creates the concrete classes and hands them to the controller. That's the only place allowed to know all the concrete names (it's called the composition root).

> `Runnable` in the code below means "a piece of code with no arguments and no return value" — a lambda fits (see [java-primer.md](../java-primer.md) §4).

## Type it — build it up

Six tiny classes in package **`lesson11`** of your `playground` project, one layer at a time: `Counter`, `CounterModel`, `CounterView`, `CounterController`, `SwingCounterView`, `Main`. Create each with right-click `lesson11` ▸ **New ▸ Class**, paste the code below Eclipse's `package lesson11;` line, save (⌘S). Because they're in the same package they see each other without imports. Run `Main`: right-click inside its editor ▸ **Run As ▸ Java Application**.

**Step 1 — the Model: state + rules, no Swing.** `Counter.java` (interface) and `CounterModel.java`:

```java
// Counter.java
public interface Counter {
    void increment();
    int value();
}
```

```java
// CounterModel.java
public class CounterModel implements Counter {
    private int value = 0;
    public void increment() { value++; }
    public int value() { return value; }
}
```

**Step 2 — the View's boundary interface.** `CounterView.java`:

```java
public interface CounterView {
    void show(int value);         // the View can display a number
}
```

Only `show(int)` — the controller doesn't need to know there are buttons.

**Step 3 — the Controller: the only class that sees both sides.**

```java
// CounterController.java
public class CounterController {
    private final Counter model;
    private CounterView view;                    // set after the view is created (see Step 5)

    public CounterController(Counter model) {
        this.model = model;
    }

    public void setView(CounterView view) {      // Main calls this once the view exists
        this.view = view;
    }

    public void onIncrementClicked() {           // called by the View when + is pressed
        model.increment();                       // 1. change the model
        view.show(model.value());                // 2. tell the view what to display
    }
}
```

**Step 4 — the Swing View implements the interface.** `SwingCounterView.java` — a `JFrame` built the lesson 09 way:

```java
import javax.swing.*;
import java.awt.*;

public class SwingCounterView implements CounterView {
    private final JLabel label = new JLabel("0", SwingConstants.CENTER);

    public SwingCounterView(CounterController controller) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Counter");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            JButton plus = new JButton("+");
            plus.addActionListener(e -> controller.onIncrementClicked());   // forward the click
            JPanel root = new JPanel(new BorderLayout());
            root.add(label, BorderLayout.CENTER);
            root.add(plus, BorderLayout.SOUTH);
            f.setContentPane(root);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }

    @Override public void show(int value) {
        SwingUtilities.invokeLater(() -> label.setText("" + value));
    }
}
```

**Step 5 — `Main` wires them together.** The controller needs the view, and the view needs the controller. The tiny fix is the `setView` method from Step 3 — `Main` creates everything and connects the last wire:

```java
public class Main {
    public static void main(String[] args) {
        Counter model = new CounterModel();
        CounterController controller = new CounterController(model);
        CounterView view = new SwingCounterView(controller);
        controller.setView(view);
    }
}
```

Create class `Main` in package `lesson11` and run it (right-click inside its editor ▸ Run As ▸ Java Application).

Click **+** — the label counts up. The click goes: `+` button → lambda → `controller.onIncrementClicked()` → `model.increment()` → `view.show(value)` → label.

**Step 6 — feel what the rule protects.** Delete the controller from the picture for a second: let the Swing view hold `CounterModel` and call `model.increment()` + `label.setText(...)` itself. It still works. So why was the first version better? Because now the *view* knows business logic, and the View→Model boundary has two classes crossing it. When Labb 3 asks for a console view, the wrong version has to be rewritten in two places; the right version just adds a new class.

## Exercise — build it yourself

Turn the counter into a **temperature converter** with the same three boundaries.

**Fastest way to start:** don't write from a blank page — copy the counter code. For each new class, right-click package `lesson11` ▸ **New ▸ Class** with the name below, then paste the matching counter class's code into it and edit:

| New class | start from |
|---|---|
| `ConverterModel` (interface) | `Counter` |
| `CelsiusModel` | `CounterModel` |
| `ConverterView` (interface) | `CounterView` |
| `ConverterController` | `CounterController` |
| `SwingConverterView` | `SwingCounterView` |

Then edit one class at a time (keep `Main` as it is until step 4):

1. `ConverterModel` interface: `setFahrenheit(double f)`, `celsius()`, `fahrenheit()`. Implementation `CelsiusModel` (field `celsius`; `setFahrenheit(f)` stores `(f - 32) * 5 / 9`; `fahrenheit()` returns `celsius * 9 / 5 + 32`).
2. `ConverterView` interface: `show(double celsius, double fahrenheit)`, `clear()`. A Swing view implements it: a `JTextField` (type Fahrenheit in), a `Konvertera` button, two `JLabel`s.
3. `ConverterController` — fields `ConverterModel model`, `ConverterView view`, method `convert(double fahrenheit)`. The View's button calls `controller.convert(Double.parseDouble(field.getText()))`; the controller calls the model, then `view.show(model.celsius(), model.fahrenheit())`.
   (`Double.parseDouble("212")` turns the text in the field into the number `212.0`.)
4. `Main`: build model, controller, view; `controller.setView(view)`; run `Main` (right-click inside it ▸ Run As ▸ Java Application). Type `212` → see `100.0 °C` and `212.0 °F`.
5. Draw the **design class diagram** in `diagrams/converter-class.puml` (skeleton):

![Class diagram — MVC and layered architecture (1)](../diagrams/lesson-11-mvc-and-layers-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
interface ConverterModel {
  + setFahrenheit(f : double) : void
  + celsius() : double
  + fahrenheit() : double
}
interface ConverterView {
  + show(celsius : double, fahrenheit : double) : void
  + clear() : void
}
class CelsiusModel
class SwingConverterView
class ConverterController {
  - model : ConverterModel
  - view : ConverterView
  + convert(fahrenheit : double) : void
}
CelsiusModel ..|> ConverterModel
SwingConverterView ..|> ConverterView
ConverterController --> ConverterModel : model >
ConverterController --> ConverterView : view >
@enduml
```

</details>

6. Draw the **design sequence diagram** `diagrams/converter-sequence.puml` for one click:

![Sequence diagram — MVC and layered architecture (2)](../diagrams/lesson-11-mvc-and-layers-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
actor User
participant ":SwingConverterView" as V
participant ":ConverterController" as C
participant ":CelsiusModel" as M
User -> V : click Konvertera
V -> C : convert(212.0)
activate C
C -> M : setFahrenheit(212.0)
C -> M : celsius()
M --> C : 100.0
C -> V : show(100.0, 212.0)
deactivate C
@enduml
```

</details>

7. Render both: open each `.puml` in SproutStudio ▸ menu ▸ **Export ▸ SVG** (writes `converter-class.svg` and `converter-sequence.svg` next to them) and embed them with captions.

**Rules:** Swing imports only in the view class and `Main`. Controller has no `JLabel`/`JTextField` fields. Model has no Swing imports. Exactly **one** class per layer crosses a boundary.

## Solution — compare after you finish

```java
// ConverterModel.java
public interface ConverterModel {
    void setFahrenheit(double f);
    double celsius();
    double fahrenheit();
}

// CelsiusModel.java
public class CelsiusModel implements ConverterModel {
    private double celsius;
    public void setFahrenheit(double f) { celsius = (f - 32) * 5 / 9; }
    public double celsius() { return celsius; }
    public double fahrenheit() { return celsius * 9 / 5 + 32; }
}

// ConverterView.java
public interface ConverterView {
    void show(double celsius, double fahrenheit);
    void clear();
}

// ConverterController.java
public class ConverterController {
    private final ConverterModel model;
    private ConverterView view;

    public ConverterController(ConverterModel model) { this.model = model; }
    public void setView(ConverterView view) { this.view = view; }

    public void convert(double fahrenheit) {
        model.setFahrenheit(fahrenheit);
        view.show(model.celsius(), model.fahrenheit());
    }
}

// SwingConverterView.java
import javax.swing.*;
import java.awt.*;

public class SwingConverterView implements ConverterView {
    private final JTextField input = new JTextField("212", 8);
    private final JLabel celsius = new JLabel("—", SwingConstants.CENTER);
    private final JLabel fahrenheit = new JLabel("—", SwingConstants.CENTER);

    public SwingConverterView(ConverterController controller) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("Converter");
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            JButton convert = new JButton("Konvertera");
            convert.addActionListener(e -> controller.convert(Double.parseDouble(input.getText())));
            JPanel top = new JPanel();
            top.add(input);
            top.add(convert);
            JPanel root = new JPanel(new BorderLayout());
            root.add(top, BorderLayout.NORTH);
            root.add(celsius, BorderLayout.CENTER);
            root.add(fahrenheit, BorderLayout.SOUTH);
            f.setContentPane(root);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        });
    }

    @Override public void show(double c, double fahr) {
        SwingUtilities.invokeLater(() -> {
            celsius.setText(c + " °C");
            fahrenheit.setText(fahr + " °F");
        });
    }

    @Override public void clear() {
        SwingUtilities.invokeLater(() -> {
            celsius.setText("—");
            fahrenheit.setText("—");
        });
    }
}

// Main.java
public class Main {
    public static void main(String[] args) {
        ConverterModel model = new CelsiusModel();
        ConverterController controller = new ConverterController(model);
        ConverterView view = new SwingConverterView(controller);
        controller.setView(view);
    }
}
```

**Why it works:**

- **The controller's field types are the interfaces** (`ConverterModel`, `ConverterView`) — dependency inversion: it never depends on `CelsiusModel` or `SwingConverterView`.
- **The View forwards the click**: `button.addActionListener(e -> controller.convert(...))`. It doesn't know any model exists.
- **The sequence diagram crosses exactly one boundary per message** and only through the controller's interfaces — no View→Model line, no Model→View line.
- **The class diagram's `..|>` arrows** mean "implements", and every arrow from the controller points at an *interface*, never at a concrete class — if it pointed at `SwingConverterView`, that would be the violation.

## Check yourself

1. What is wrong with a View whose button handler contains `model.setValue(...)`?
2. Should the controller's field be declared as `ConverterModel` or `CelsiusModel`? Why?

**Key:** 1. It bypasses the controller, creates a View→Model dependency, and puts the business decision in the UI (two classes cross a layer boundary). 2. The interface — the controller must not depend on a concrete implementation, so the view/model can be swapped and tested.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Say what each MVC layer is responsible for — and what it must not know.
- Put one boundary interface per layer, with only one class crossing each boundary.
- Prove it with a design class diagram and a design sequence diagram.
- Swap a View behind its interface without touching Model or Controller (toy).

**Next:** `lessons/12-design-principles-and-reading-patterns.md` — SOLID, coupling, and how to read a GoF pattern.
