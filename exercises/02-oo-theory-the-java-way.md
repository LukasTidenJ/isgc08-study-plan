# 02 — Extra exercises

**Allowed concepts:** lessons 00–02 — classes, objects, encapsulation, inheritance, composition, polymorphism, class-diagram notation.

No interfaces (06), no collections (08) — use arrays. In Eclipse, put these classes in package `ex02` of your `playground` project (right-click `ex02` ▸ New ▸ Class; run with Run As ▸ Java Application).

## Exercise 1 — A shape hierarchy

**Goal:** Three classes in an `extends` chain, each overriding one method.

**Build:**
1. `ShapeDemo.java`: `class Shape` with `private final String name`, constructor, `String name()`, and `double area() { return 0; }` (each subclass overrides it).
2. `Circle extends Shape` (`radius`), `Rect extends Shape` (`w`, `h`) and `Square extends Rect` (one side).
3. `main`: a `Shape[]` array with all three; print `name + ": " + area()` for each; no `instanceof`.
4. Add a `Triangle` and change only the new class + the list.

**Rules:** `radius`/`w`/`h` are `private`. Every subclass overrides `area()`; the base just returns `0`.

## Exercise 2 — Make it a composition

**Goal:** Replace an inheritance with a "has-a" relationship and say what improved.

**Build:**
1. Given `class Player extends AudioDevice { void play() { … } }` where `AudioDevice` holds volume + `setVolume(int)`.
2. Rewrite `Player` to hold `private final AudioDevice device` (passed in the constructor) and expose `play()` and `setVolume(int)` by delegation.
3. Write 3 lines: what `Player` no longer inherits, and why `Player extends AudioDevice` was a false "is-a".

**Rules:** no `extends AudioDevice`.

## Exercise 3 — Draw it

**Goal:** A PlantUML class diagram of Exercise 1 with composition + inheritance arrows.

**Build:**
1. Draw `Shape`, `Circle`, `Rect`, `Square`, `Triangle` with `<|--` arrows, attributes typed, method signatures.
2. Add `class Palette { - colours : String }` and `Shape "0..*" --> "1" Palette : drawn with >` (association, not composition).
3. Render, embed with caption `*Analysis · class diagram · shapes*`.

**Rules:** every attribute typed; use `<|--` for inheritance; multiplicities at both ends of the association.

## Solutions

### Exercise 1

```java
class Shape {
    private final String name;
    Shape(String name) { this.name = name; }
    String name() { return name; }
    double area() { return 0; }
}
class Circle extends Shape {
    private final double radius;
    Circle(double r) { super("circle"); radius = r; }
    double area() { return Math.PI * radius * radius; }
}
class Rect extends Shape {
    protected final double w, h;
    Rect(double w, double h) { super("rect"); this.w = w; this.h = h; }
    double area() { return w * h; }
}
class Square extends Rect {
    Square(double side) { super(side, side); }
    String name() { return "square"; }
}
class Triangle extends Shape {
    private final double base, height;
    Triangle(double b, double h) { super("triangle"); base = b; height = h; }
    double area() { return base * height / 2; }
}

public class ShapeDemo {
    public static void main(String[] args) {
        Shape[] shapes = { new Circle(1), new Rect(2, 3), new Square(4), new Triangle(2, 5) };
        for (Shape s : shapes) System.out.println(s.name() + ": " + s.area());
    }
}
```

**Why it works:** `Shape` is the static type in the list and decides `s.area()` compiles; each subclass's `area()` runs. `Square extends Rect` is a genuine is-a here because `Rect` only holds w/h.

### Exercise 2

```java
class AudioDevice {
    private int volume;
    void setVolume(int v) { volume = v; }
    void play() { System.out.println("playing at " + volume); }
}
class Player {
    private final AudioDevice device;
    Player(AudioDevice device) { this.device = device; }
    void play() { device.play(); }
    void setVolume(int v) { device.setVolume(v); }
}
```

**Why it works:** a player *has* a device, it isn't one. Composition lets you inject a different `AudioDevice` (e.g. a test double or a Bluetooth one) and stops `Player` inheriting every future device method.

### Exercise 3

![Class diagram — Extra exercises (1)](../diagrams/ex-02-oo-theory-the-java-way-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class Shape {
  - name : String
  + Shape(name : String)
  + name() : String
  + area() : double
}
class Circle {
  - radius : double
  + area() : double
}
class Rect {
  # w : double
  # h : double
  + area() : double
}
class Square
class Triangle
class Palette {
  - colours : String
}
Shape <|-- Circle
Shape <|-- Rect
Rect <|-- Square
Shape <|-- Triangle
Shape "0..*" --> "1" Palette : drawn with >
@enduml
```

</details>

**Why it works:** the `<|--` arrows point from superclass to subclass (PlantUML draws the triangle at the superclass end). The `-->` association is navigable from Shape to Palette and carries the role label `drawn with`.
