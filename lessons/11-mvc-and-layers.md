# 11 — MVC and layered architecture

**Goal:** Split a tiny app into Model, View and Controller, with one boundary class per layer, and draw the roles.

**Before this:** `lessons/10-events-and-mouse.md`, `lessons/06-interfaces-abstract-polymorphism.md`

**Time:** 50–70 min.

---

> **Start in 2 minutes:** Make the folder for the three toy files: `mkdir -p "$D/playground/mvc"`. Three small files (model, view, controller) go in there.

## The idea

**MVC** gives each part one job and one reason to change:

| Layer | Responsible for | Must **not** know |
|---|---|---|
| **Model** | the data and the rules; saves/loads; tells *that* it changed | any widget, any Swing class, any dialog |
| **View** | drawing the state, collecting input, showing dialogs | the Model's internals; business rules |
| **Controller** | translating user intent into Model calls; deciding what the View shows next | the View's internal widgets in detail |

The course adds a strict rule to normal MVC: **minimal communication between layers — only one class in each layer may communicate out of or into the layer.** In practice that means one boundary class (often behind an interface) per layer boundary, and the other classes of the layer stay hidden behind it:

```
View implementation  --uses-->  <<interface>> ViewBoundary          (View → outside)
Controller implementation --uses--> <<interface>> ModelBoundary       (Controller → Model)
Model implementation  --implements--> ModelBoundary
```

Why bother? Three real payoffs you will see in the labs:

1. **Swappable View** — Labb 3 replaces Swing with a console view without touching Model or Controller.
2. **Testable** — a fake View or fake Model implementing the interface can be plugged in.
3. **Guarded change** — one class per boundary is the only place to update when a layer's contract changes.

**Draw it:** in a design class diagram the interface sits at the boundary, and the calling layer's dependency (`..>`) points at the **interface**, never at the implementation. In a design sequence diagram, every message crossing the boundary touches only the boundary class.

## Type it

> `Runnable` in the interfaces below means "a piece of code with no arguments and no return value" (a method reference or lambda fits) — see [java-primer.md](../java-primer.md) §4 if that's new.

A toy **counter** in three files, with the boundary done right. `playground/mvc/`:

```java
// Counter.java — Model + its boundary interface
interface Counter {
    void increment();
    int value();
}

class CounterModel implements Counter {
    private int value = 0;
    public void increment() { value++; }
    public int value() { return value; }
}

// CounterView.java — View boundary interface
interface CounterView {
    void show(int value);
}

// CounterController.java — the only class that touches both sides
class CounterController {
    private final Counter model;
    private final CounterView view;
    CounterController(Counter model, CounterView view) { this.model = model; this.view = view; }
    void onIncrementClicked() {
        model.increment();
        view.show(model.value());
    }
}
```

Then in `Main`: create `CounterModel`, create a Swing `CounterViewImpl` (a `JFrame` with a label and a button that calls `controller.onIncrementClicked()`), create the controller and wire them. Click +, the label shows the new number.

Now **try the wrong version**: let the view call `model.increment()` directly and delete the controller. Everything still works — so why was it wrong? Because now two classes across the View/Model boundary know each other, and the view's button handler contains business logic. That's the rule you're protecting.

## Exercise — build it yourself

Turn the counter into a small **temperature converter** with the same three friendships: `ConverterModel`, `ConverterView`, `ConverterController`, each with its boundary interface.

1. `ConverterModel` holds `private double celsius` with `setFromFahrenheit(double f)`, `celsius()`, `fahrenheit()`.
2. `ConverterView` interface: `show(double celsius, double fahrenheit)` and `clear()`.
3. A Swing view implements `ConverterView`: a text field, a `Konvertera` button, two labels.
4. `ConverterController` is the only class that sees both. Wire the button via an `ActionListener` that calls the controller.
5. `Main` creates model, view (Swing), controller; shows the window.
6. Draw a design class diagram: `ConverterModel` ..|> `Converter` interface, `ConverterController` → `Converter` interface, `ConverterController` → `ConverterView` interface, `SwingConverterView` ..|> `ConverterView`. Add multiplicities and role labels (`model`, `view`). Render and embed.
7. Draw a design sequence diagram of "user clicks Konvertera": one message to the view interface's listener → controller → model → back to view. Exactly **one class per layer crosses** a boundary.

**Rules:** Swing imports only in the view class and `Main`. Controller has no `JLabel`/`JTextField` fields. Model has no Swing imports. All three boundaries are Java interfaces (except maybe `ConverterModel` if you prefer — say why).

## Solution — compare after you finish

```java
interface ConverterModel {
    void setFahrenheit(double f);
    double celsius();
    double fahrenheit();
}

class CelsiusModel implements ConverterModel {
    private double celsius;
    public void setFahrenheit(double f) { celsius = (f - 32) * 5 / 9; }
    public double celsius() { return celsius; }
    public double fahrenheit() { return celsius * 9 / 5 + 32; }
}

interface ConverterView {
    void show(double celsius, double fahrenheit);
    void onConvert(Runnable handler);
}

class ConverterController {
    private final ConverterModel model;
    private final ConverterView view;
    ConverterController(ConverterModel model, ConverterView view) {
        this.model = model;
        this.view = view;
    }
    void convert(double fahrenheit) {
        model.setFahrenheit(fahrenheit);
        view.show(model.celsius(), model.fahrenheit());
    }
}
```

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
  + onConvert(handler : Runnable) : void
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

**Why it works:**

- **Controller depends on interfaces** (`ConverterModel`, `ConverterView`), not on `CelsiusModel` or `SwingConverterView` — that's dependency inversion, and it's why you could swap the view for a console one.
- **The View calls the Controller through `onConvert(Runnable)`** (or the controller attaches an `ActionListener`); the view doesn't know a model exists.
- **The sequence diagram crosses one boundary at a time** and only through the controller — no View→Model line.
- **`SwingConverterView` and `CelsiusModel` are the only implementations** the diagram shows implementing the boundary interfaces; if the diagram also drew `ConverterController` → `SwingConverterView` that would be the violation.

## Check yourself

1. What's wrong with a View class that has `model.setValue(...)` in its button handler?
2. In the class diagram, should the controller's field type be `ConverterModel` (interface) or `CelsiusModel`? Why?

**Key:** 1. It bypasses the Controller and creates a View→Model dependency, breaking the one-boundary-class rule and putting business decisions in the UI. 2. The interface — the controller must not depend on a concrete implementation (dependency inversion), so the implementation can be swapped and tested.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Say what each MVC layer is responsible for — and what it must not know.
- Put one boundary interface per layer, with only one class crossing each boundary.
- Prove it with a design class diagram and a design sequence diagram.
- Swap a View behind its interface without touching Model or Controller (toy).

**Next:** `lessons/12-design-principles-and-reading-patterns.md` — SOLID, coupling, and how to read a GoF pattern.
