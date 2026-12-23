# 15 — Extra exercises

**Allowed concepts:** lessons 00–15 — GoF catalogue/families, Factory Method, Abstract Factory, Simple Factory, consequences, `example_factory`.

In Eclipse, put these classes in package `ex15` of your `playground` project (right-click `ex15` ▸ New ▸ Class; run with Run As ▸ Java Application).

## Exercise 1 — Simple Factory, built on a map

**Goal:** Replace a `switch` factory with a table-driven one.

**Build:**
1. Create class `ShapeFactoryDemo` in package `ex15`: `interface Shape { double area(); }` with `Circle`, `Rect`.
2. First a `switch`-based `ShapeFactory.create(String)`.
3. Rewrite as `Map<String, Supplier<Shape>>` with `create` looking up and throwing for unknown keys.
4. Add a triangle **without editing `create`** — only the registration.
5. Write 2 lines: what the `Supplier` trick buys, and what it costs (naming the pattern shape this resembles in the JDK).

**Rules:** `create` has no `switch`/`if` chain in the final version; unknown key throws with a message.

## Exercise 2 — Abstract Factory widgets, then add a product

**Goal:** One family of related UI products with two platforms; measure the extension cost.

**Build:**
1. Create class `WidgetFactoryDemo` in package `ex15`: `Button` (`render()`), `Checkbox` (`render()`); `WinButton`, `WinCheckbox`, `MacButton`, `MacCheckbox`.
2. `interface GuiFactory { Button button(); Checkbox checkbox(); }`; `WinFactory`, `MacFactory`.
3. A `Dialog` class with a constructor taking a `GuiFactory`, building and rendering its button and checkbox.
4. In `main`, build one dialog per factory.
5. Add a third product `Slider` — count how many classes/files you had to edit. Write 2 lines: does that cost fit the benefit of family consistency? Say when you'd accept it.

**Rules:** `Dialog` never mentions `Win…`/`Mac…`; family built from one factory object.

## Exercise 3 — Pick the factory flavour

**Goal:** Choose between the three flavours for four scenarios, with a reason against the stronger one.

**Build:** scenarios: (a) one product type, 3 variants known at startup from a config string; (b) a cross-platform UI kit; (c) a class hierarchy where each subclass returns its own document type in a framework hook; (d) a product chosen per request from a plugin registry that grows weekly. Say: flavour, and why not a stronger one.

**Rules:** table in `notes/ex15-flavour.md`, one sentence each.

## Solutions

### Exercise 1

```java
import java.util.*;
import java.util.function.Supplier;

interface Shape { double area(); }

class Circle implements Shape {
    private final double r;
    Circle(double r) { this.r = r; }
    public double area() { return Math.PI * r * r; }
}
class Rect implements Shape {
    private final double w, h;
    Rect(double w, double h) { this.w = w; this.h = h; }
    public double area() { return w * h; }
}
class Triangle implements Shape {
    private final double b, h;
    Triangle(double b, double h) { this.b = b; this.h = h; }
    public double area() { return b * h / 2; }
}

class ShapeFactory {
    private final Map<String, Supplier<Shape>> registry = new HashMap<>();
    void register(String key, Supplier<Shape> supplier) { registry.put(key, supplier); }
    Shape create(String key) {
        Supplier<Shape> s = registry.get(key);
        if (s == null) throw new IllegalArgumentException("unknown shape: " + key);
        return s.get();
    }
}
```

**Why it works:** `Supplier<Shape>` is just "a function that takes nothing and returns a Shape" — `() -> new Circle(1.0)` is one (see [java-primer.md](../java-primer.md) §4). The factory becomes open for new products (register a lambda), and `create` has no branches. The cost: the registry itself is mutable state you must test, and the `Map<String, Supplier>` is the same shape as `Map<String, Runnable>` dispatch (a lightweight Command/Factory in JDK clothing). Simple Factory with a `switch` would be shorter and fine for 2 fixed shapes.

### Exercise 2

```java
interface Button { void render(); }
interface Checkbox { void render(); }
interface GuiFactory { Button button(); Checkbox checkbox(); }

class WinButton implements Button { public void render() { System.out.println("[Win button]"); } }
class WinCheckbox implements Checkbox { public void render() { System.out.println("[Win checkbox]"); } }
class MacButton implements Button { public void render() { System.out.println("(mac button)"); } }
class MacCheckbox implements Checkbox { public void render() { System.out.println("(mac checkbox)"); } }
class WinFactory implements GuiFactory {
    public Button button() { return new WinButton(); }
    public Checkbox checkbox() { return new WinCheckbox(); }
}
class MacFactory implements GuiFactory {
    public Button button() { return new MacButton(); }
    public Checkbox checkbox() { return new MacCheckbox(); }
}
class Dialog {
    private final Button button;
    private final Checkbox checkbox;
    Dialog(GuiFactory f) { button = f.button(); checkbox = f.checkbox(); }
    void render() { button.render(); checkbox.render(); }
}
```

**Why it works:** `Dialog` is coupled to `GuiFactory` and the two product interfaces only. Family consistency: a dialog built from one factory can't mix Mac and Win. **Cost of a new product kind (`Slider`):** the `GuiFactory` interface plus **every** concrete factory (and every product class) changes — the documented Abstract Factory liability. You accept it when family consistency matters more than adding product kinds.

### Exercise 3

| Scenario | Flavour | Why not stronger |
|---|---|---|
| (a) one type, 3 variants from config | Simple Factory | Factory Method needs subclass-per-variant and somebody still reads the config; no family to keep consistent |
| (b) cross-platform UI kit | Abstract Factory | Simple Factory lets a dialog mix platforms; FM can't group the family |
| (c) framework hook returns its document type | Factory Method | this *is* its purpose — subclass decides product; no family |
| (d) growing plugin registry | Simple Factory/registry | relevant variants aren't a fixed set in code; Abstract Factory would need editing per family per plugin |

**Why it works:** the deciding questions are "is there a **family** that must stay consistent?" (→ Abstract Factory) and "does a **subclass** decide the product?" (→ Factory Method); everything else starts at Simple Factory.
