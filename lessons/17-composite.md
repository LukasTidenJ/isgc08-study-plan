# 17 — Composite

**Goal:** Build a tree where leaves and containers are treated the same way, and guard it against cycles and mutation.

**Before this:** `lessons/16-adapter.md`, GoF Ch. 4 (Composite), and read `example_composite` in `ISGC08-examples`.

**Time:** 50–70 min.

---

> **Start in 2 minutes:** Open GoF Chapter 4 and read only Composite's **Intent** and **Motivation** (~a page), then come back here.

## The idea

**Intent (GoF):** *"Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly."*

**The everyday version:** a file is a thing; a folder is a thing made of things; a folder can contain folders. You want to say "how big is this?" to *either* and get an answer, without asking "are you a folder or a file?".

**The four roles:**

| Role | In the menu example | Job |
|---|---|---|
| **Component** | `MenuComponent` (interface) | the common operation, e.g. `render(String indent)` |
| **Leaf** | `MenuItem` | does the operation for itself; has no children |
| **Composite** | `Menu` | holds `List<Component>` children; `render` **loops and calls the same method on each child** (recursion); `add`/`remove` children |
| **Client** | your `main` | calls `render` on the root; never asks leaf or container |

![Class diagram — Composite (1)](../diagrams/lesson-17-composite-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
interface MenuComponent {
  + render(indent : String) : void
}
class MenuItem {
  - label : String
  + render(indent : String) : void
}
class Menu {
  - label : String
  - children : List<MenuComponent>
  + add(c : MenuComponent) : void
  + render(indent : String) : void
  + children() : List<MenuComponent>
}
MenuComponent <|.. MenuItem
MenuComponent <|.. Menu
Menu "1" *-- "0..*" MenuComponent : children >
@enduml
```

</details>

**The recursion is one line:** `for (MenuComponent c : children) c.render(indent + "  ");` — the container doesn't know what's inside; `MenuItem`'s own `render` is where it stops.

**Transparent or safe?** Where do `add`/`remove` live?

| | **Transparent** | **Safe** |
|---|---|---|
| `add`/`remove` declared on | `Component` (leaf throws `UnsupportedOperationException`) | only on `Composite` |
| Client treats all nodes alike | yes, at compile time | must cast/check before adding |
| Cost | leaf is fat; misuse = runtime error | casts at the construction site |

Pick one and say why: building the tree in one place (loader/facade/controller) → **safe** keeps `Component` lean; clients adding anywhere → **transparent**.

**Consequences — say both sides.** *Benefits:* trees of any depth; clients treat leaf and container the same; new leaf kinds don't touch the traversal. *Liabilities:* hard to restrict what a tree may contain ("only these children" = explicit checks); transparency forces irrelevant methods on leaves; **cycles** (`menu.add(menu)`) recurse forever; returning the internal child list lets clients break the invariant.

**So guard the tree:** reject `null`, reject `this`, reject ancestors; keep `children` private and return `List.copyOf(children)`; keep an ordered list (draw order = order).

`List.copyOf(children)` makes a **read-only copy** of the list. Calling `add`/`remove` on the returned list throws `UnsupportedOperationException` — so no client can sneak a child in behind `add()`'s guards, and no client can delete a child while something is looping over it.

**Composite vs Decorator:** a Decorator wraps **one** component with the **same interface** and adds behaviour; a Composite holds **many** children and treats whole and part uniformly.

## Type it — build it up

Everything here lives in package **`lesson17`** of your `playground` project. Create class `CompositeMenu` with right-click `lesson17` ▸ **New ▸ Class**, paste the code below Eclipse's `package lesson17;` line, save (⌘S), and run it with right-click in the editor ▸ **Run As ▸ Java Application** — after every step.

**Step 1 — Component + Leaf.**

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
```

**Step 2 — Composite with recursion.**

```java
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
        for (MenuComponent c : children) c.render(indent + "  ");   // ← the recursion
    }
}
```

**Step 3 — a tree and a client.** Add a `public class CompositeMenu` with `main`:

```java
public class CompositeMenu {
    public static void main(String[] args) {
        Menu root = new Menu("Arkiv");
        root.add(new MenuItem("Nytt"));
        root.add(new MenuItem("Öppna"));
        Menu sub = new Menu("Senaste");
        sub.add(new MenuItem("kontrakt.docx"));
        root.add(sub);

        root.render("");            // one call renders the whole tree
    }
}
```

Run it → the nested menu prints with indentation. **Notice:** the loop in `Menu.render` never mentions `MenuItem`; `sub` is rendered by the exact same call as a leaf.

**Step 4 — break it, fix it.** Try `sub.add(root);` → your guard should throw. Remove the `if (c == this)` line, put `root.add(root)` instead, and run — infinite recursion until the stack overflows (`StackOverflowError`). Put the guard back.

**Step 5 — count leaves without touching render.** Add `int leafCount()` to `MenuComponent`; `MenuItem` returns `1`; `Menu` returns the sum of the children's `leafCount()` (a `for` loop). Adding a new node type later will need its own `leafCount` — but never a change to `render`.

## Exercise — build it yourself

Build a **file system** composite — class `FileTree` in package `lesson17` — and try to break it.

1. `abstract class Node` with `abstract long size()` and `abstract void print(String indent)`.
2. `FileNode extends Node`: fields `name`, `bytes`; `size()` returns `bytes`; `print` prints one line.
3. `DirNode extends Node`: `name`, `List<Node> children`, `add(Node)`, `size()` = sum of children's sizes, `print` recurses, `leafCount()` counts leaves (sum; leaf = 1).
4. **Guards:** `add` rejects `null` and `this`; also reject a node that's already in the tree (keeps it simple: `if (children.contains(n)) throw ...`). `children()` returns `List.copyOf(children)` — show in `main` that `dir.children().add(...)` throws.
5. Build: root dir → two files + a subdir → nested file. Print the tree and the total size.
6. Add a third node type `LinkNode` with size 0 — **change only the new class**, run again.
7. Draw the class diagram (`diagrams/filetree-class.puml`): `Node`, `FileNode`, `DirNode`, and the `"1" *-- "0..*"` self-composition on `DirNode` — render and embed.
8. Read `example_composite` in `ISGC08-examples` and write `notes/ch17-example.md`: Component, leaves, composites, the recursion method, and how the AWT and Swing versions differ.

**Rules:** the traversal uses no `instanceof`; `children()` does not expose the internal list; `add(this)` throws.

## Solution — compare after you finish

```java
import java.util.ArrayList;
import java.util.List;

abstract class Node {
    abstract long size();
    abstract void print(String indent);
    abstract int leafCount();
}

class FileNode extends Node {
    private final String name;
    private final long bytes;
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
        if (children.contains(n)) throw new IllegalArgumentException("already added");
        children.add(n);
    }
    List<Node> children() { return List.copyOf(children); }
    long size() { long total = 0; for (Node c : children) total += c.size(); return total; }
    int leafCount() { int n = 0; for (Node c : children) n += c.leafCount(); return n; }
    void print(String indent) {
        System.out.println(indent + "+ " + name);
        for (Node c : children) c.print(indent + "  ");
    }
}

public class FileTree {
    public static void main(String[] args) {
        DirNode root = new DirNode("home");
        root.add(new FileNode("notes.txt", 120));
        root.add(new FileNode("photo.png", 5000));
        DirNode docs = new DirNode("docs");
        docs.add(new FileNode("cv.pdf", 300));
        root.add(docs);
        root.print("");
        System.out.println("total bytes: " + root.size());
        System.out.println("leaves: " + root.leafCount());
    }
}
```

**Why it works:**

- **`size()` on `DirNode` calls `c.size()` through `Node`** — the recursion; files and nested dirs work identically with zero type checks.
- **`leafCount()` = 1 for a leaf, sum for a composite** — the same method means two natural things at two levels; the client doesn't care.
- **The guards** stop the simplest infinite recursion (`dir.add(dir)`) and a duplicate-child loop; `List.copyOf` stops a client from bypassing `add`.
- **A new `LinkNode` at size 0** needs no traversal edits — that's Open/Closed, visible.
- **The self-composition `"1" *-- "0..*"`** in the diagram is the visual signature of Composite: a `DirNode` contains zero-to-many `Node`s.

## Check yourself

1. Transparent or safe — which one lets a leaf be passed to `add()` at compile time, and what happens then?
2. Why is returning the internal child list a bug?

**Key:** 1. Transparent — `add` is on `Component`, so it compiles; the leaf must reject it at runtime (throw or ignore), a bug discovered late. 2. A client could add a child that skips your guard, or remove a node while you're iterating — corrupting the tree or throwing `ConcurrentModificationException`.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a tree where leaves and containers are used the same way.
- Write the recursion through the Component interface.
- Guard the tree against self-containment and leaked child lists.
- Choose transparent vs safe deliberately, and tell Composite from Decorator.

**Next:** `lessons/18-facade.md` — the single doorway into a subsystem.
