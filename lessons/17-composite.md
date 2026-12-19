# 17 — Composite

**Goal:** Build a tree where leaves and containers are treated the same way, and guard it against cycles and mutation.

**Before this:** `lessons/16-adapter.md`, GoF Ch. 4 (Composite), and read `example_composite` in `ISGC08-examples`.

**Time:** 50–70 min.

---

> **Start in 2 minutes:** Open GoF Chapter 4 and read only Composite's **Intent** and **Motivation** (~a page), then come back here.

## The idea

**Intent (GoF):** *"Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly."*

The problem it solves: a client that draws a *shape* has to draw a *group of shapes* too, and a client that draws a group has to recurse over subgroups. Without Composite, every client ends up with `if (isGroup) … else …` and breaks when a new kind appears.

**Participants:**

| Role | Class | Job |
|---|---|---|
| **Component** | an interface (or abstract class) | the common operations, e.g. `draw()`; in the transparent variant also `add/remove/getChild` |
| **Leaf** | the primitives | implements `draw()` for themselves; no children |
| **Composite** | the container | holds a list of `Component`; implements `draw()` by **delegating to each child** (recursion); manages children |
| **Client** | the code using the tree | calls `draw()` on the root; never asks "leaf or group?" |

**Two variants** — you must be able to choose:

| | Transparent | Safe |
|---|---|---|
| Where are `add`/`remove`? | on `Component` (leaves throw `UnsupportedOperationException` or ignore) | only on `Composite` |
| Client uniformity | any `Component` can be told `add` — runtime error if leaf | must cast/check before adding — compile-time safe |
| Cost | `Component` is fat, misuse is a runtime error | casting at the construction site; less uniform |
| Best when | many kinds of composite and clients manipulate all uniformly | the tree is built in one place (loader, facade, factory) |

**Consequences** — say both sides:
*Benefits:* arbitrary depth; client code works through `Component`; new leaf/composite kinds don't change existing traversal; matches natural part-whole domains (menus, file trees, drawing groups, expression trees).
*Liabilities:* hard to restrict tree structure (e.g. "only these children allowed" needs explicit checks); transparency can put irrelevant methods on leaves; **cycles** (`group.add(group)`) create infinite recursion; exposing the child list breaks encapsulation; deep trees recurse deeply; iterating while mutating breaks.

**Java specifics that keep it safe:**

```java
private final List<Component> children = new ArrayList<>();
public void add(Component c) {
    if (c == null) throw new IllegalArgumentException("null child");
    if (c == this) throw new IllegalArgumentException("cannot contain itself");
    children.add(c);
}
public List<Component> children() { return List.copyOf(children); }  // read-only view
```

**Design hints:** keep the children in an ordered `List` (draw order = order in the list — specify which one is "on top"), reject `null`, reject `this`, and if cycles are possible write an `isAncestor` check. Clear it with `Composite` vs `Decorator`: a Decorator wraps **one** component with the **same** interface and adds behaviour; a Composite holds **many** children and treats whole and part uniformly.

## Type it

A **menu** toy in `playground/CompositeMenu.java`:

```java
import java.util.ArrayList;
import java.util.List;

interface MenuComponent {
    void render(String indent);
}

class MenuItem implements MenuComponent {
    private final String label;
    MenuItem(String label) { this.label = label; }
    public void render(String indent) { System.out.println(indent + "- " + label); }
}

class Menu implements MenuComponent {
    private final String label;
    private final List<MenuComponent> children = new ArrayList<>();
    Menu(String label) { this.label = label; }
    void add(MenuComponent c) {
        if (c == null) throw new IllegalArgumentException("null child");
        if (c == this) throw new IllegalArgumentException("cannot contain itself");
        children.add(c);
    }
    public void render(String indent) {
        System.out.println(indent + "* " + label);
        for (MenuComponent c : children) c.render(indent + "  ");
    }
}
```

Build a File menu with two items, plus an Edit menu, and add a submenu. `render("")` on the root prints the whole tree — and the `render` method of `Menu` never mentions `MenuItem`.

## Exercise — build it yourself

Build a **file system** composite and try to break it.

1. `playground/FileTree.java`: `Node` (Component) with `long size()`; `FileNode` (Leaf) with a size; `DirNode` (Composite) whose `size()` is the sum of its children's sizes.
2. Both implement `Node`; `DirNode` holds `List<Node> children`, has `add`/`remove`/`children()`.
3. **Guards:** reject `null`, reject `this`, reject an ancestor (write `isAncestor(Node candidate)` by walking… you have no parent pointer, so instead keep a `Set` or walk — decide and say which approach you took).
4. Make `children()` return an unmodifiable copy; confirm `dir.children().add(...)` throws.
5. Add a `print(String indent)` method that prints names and sizes — the recursion must go through `Node`, not `instanceof`.
6. Add a `count(Node)` that returns leaf count. Then add a **third** node type (`LinkNode` with size 0) and change nothing but the new class.
7. Render a PlantUML class diagram (Component interface, Leaf, Composite with self/many composition `"0..*"`, guard noted). Embed with a caption.
8. Read `example_composite` in `ISGC08-examples` and write `notes/ch17-example.md`: Component, leaves, composites, the recursion method, and how AWT and Swing variants differ.

**Rules:** the traversal (`size`, `print`, `count`) must not use `instanceof`. `children()` must not expose the internal list. `add(this)` must throw.

## Solution — compare after you finish

```java
abstract class Node {
    abstract long size();
    abstract void print(String indent);
    abstract int leafCount();
}

class FileNode extends Node {
    private final String name; private final long bytes;
    FileNode(String name, long bytes) { this.name = name; this.bytes = bytes; }
    long size() { return bytes; }
    void print(String indent) { System.out.println(indent + "- " + name + " (" + bytes + ")"); }
    int leafCount() { return 1; }
}

class DirNode extends Node {
    private final String name;
    private final List<Node> children = new ArrayList<>();
    DirNode(String name) { this.name = name; }
    void add(Node n) {
        if (n == null) throw new IllegalArgumentException("null");
        if (n == this) throw new IllegalArgumentException("self");
        children.add(n);
    }
    List<Node> children() { return List.copyOf(children); }
    long size() { long total = 0; for (Node c : children) total += c.size(); return total; }
    void print(String indent) {
        System.out.println(indent + "+ " + name);
        for (Node c : children) c.print(indent + "  ");
    }
    int leafCount() { int n = 0; for (Node c : children) n += c.leafCount(); return n; }
}
```

**Why it works:**

- **`size()` on `DirNode` calls `Node.size()` on each child** — that is the recursion; it works for files and for nested dirs identically, with no type check.
- **`leafCount()` returns 1 for a leaf** and sums children for a composite — the same operation means two natural things at two levels, and the client doesn't care.
- **`this` guard stops the simplest infinite recursion** (`dir.add(dir)`); `children()` returning `List.copyOf` stops a client from bypassing `add` and corrupting the list.
- **A `LinkNode` at size 0** needs no traversal edits: `size/print/leafCount` are inherited and only its own values differ — Open/Closed in action.
- **The self-referencing composition `"0..*"`** in the diagram is what a composite class looks like: a `DirNode` "contains" zero to many `Node`s.

## Check yourself

1. Transparent or safe Composite — which one lets a leaf be passed to `add()` at compile time, and what happens at runtime?
2. Why is a Component's `children()` returning the internal list a bug?

**Key:** 1. Transparent — `add` is declared on `Component`, so it compiles; the leaf must reject it (throw or ignore) at runtime, which is a bug discovered late. 2. A client could add a child that bypasses the guard/cycle check, and could remove a node while it is being iterated — breaking the invariant and causing `ConcurrentModificationException` or an inconsistent tree.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a tree where leaves and containers are used the same way.
- Write the recursion through the Component interface.
- Guard the tree against self-containment and leaked child lists.
- Choose transparent vs safe deliberately, and tell Composite from Decorator.

**Next:** `lessons/18-facade.md` — the single doorway into a subsystem.
