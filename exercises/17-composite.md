# 17 — Extra exercises

**Allowed concepts:** lessons 00–17 — Composite (Component/Leaf/Composite/Client, recursion, transparent vs safe), cycle and encapsulation guards, Composite vs Decorator, class diagrams.

## Exercise 1 — Expression tree

**Goal:** Arithmetic expressions as a Composite: numbers are leaves, operations are composites.

**Build:**
In Eclipse, put these classes in package `ex17` of your `playground` project (right-click `ex17` ▸ New ▸ Class; run with Run As ▸ Java Application).

1. Create class `ExpressionTree` in package `ex17`: `interface Expr { long eval(); String print(); }`.
2. Leaves `Num(long v)`; composites `Add(Expr l, Expr r)` and `Mul(Expr l, Expr r)`.
3. Build `(2 + 3) * (4 + 1)` as a tree; print and evaluate → 25.
4. Add a `Neg(Expr e)` wrapper — check: is that Composite or Decorator? Both have one child; say which role it plays here and why.
5. Confirm `eval()` recurses through `Expr` with no `instanceof`.

**Rules:** `print()` must include parentheses around operations.

## Exercise 2 — Cycle and encapsulation guards

**Goal:** Make a directory tree refuse self-containment and expose read-only children.

**Build:**
1. Create class `DirTree` in package `ex17`: `Dir` with `add(Node)`, `children()`.
2. Reject `null`, reject `this`, and reject adding an ancestor (walk *up* — so add a `parent` field on `Dir`, careful to keep it consistent; or reject repeated adding of the same node object).
3. `children()` returns an unmodifiable copy; show the exception from `dir.children().add(...)`.
4. Add a `find(String name)` that walks recursively and returns the first match; test a nested tree of depth 3.
5. Write 2 lines: which guard is about infinite recursion and which is about invariants.

**Rules:** at least two guards; an explicit test proving each one throws.

## Exercise 3 — Classify and fix a bad tree

**Goal:** Spot four problems in a given composite sketch.

**Build:** The sketch: `Component` declares `add/remove/getChild` **and** a leaf throws `UnsupportedOperationException`; `Composite.children` is `public final List<Component>`; `Composite.add` accepts `null`; client code does `if (c instanceof Composite) ((Composite)c).add(x)`. For each: name the variant (transparent/safe) and one fix or trade-off.

**Rules:** 4-row table in `notes/ex17-review.md`.

## Solutions

### Exercise 1

```java
interface Expr { long eval(); String print(); }

class Num implements Expr {
    private final long v;
    Num(long v) { this.v = v; }
    public long eval() { return v; }
    public String print() { return Long.toString(v); }
}
class Add implements Expr {
    private final Expr left, right;
    Add(Expr left, Expr right) { this.left = left; this.right = right; }
    public long eval() { return left.eval() + right.eval(); }
    public String print() { return "(" + left.print() + " + " + right.print() + ")"; }
}
class Mul implements Expr {
    private final Expr left, right;
    Mul(Expr left, Expr right) { this.left = left; this.right = right; }
    public long eval() { return left.eval() * right.eval(); }
    public String print() { return "(" + left.print() + " * " + right.print() + ")"; }
}
class Neg implements Expr {
    private final Expr inner;
    Neg(Expr inner) { this.inner = inner; }
    public long eval() { return -inner.eval(); }
    public String print() { return "-(" + inner.print() + ")"; }
}

public class ExpressionTree {
    public static void main(String[] args) {
        Expr e = new Mul(new Add(new Num(2), new Num(3)), new Add(new Num(4), new Num(1)));
        System.out.println(e.print() + " = " + e.eval());   // 25
    }
}
```

**Why it works:** every node implements `Expr`; `Add.eval()` calls `eval()` on its two `Expr` children and doesn't care whether they're numbers or subtrees. `Neg` is a **one-child wrapper** — structurally a Decorator, used here inside the expression tree; if `Neg` only adds behaviour to a leaf expression, say Decorator, not Composite.

### Exercise 2

```java
import java.util.*;

abstract class Node { abstract void list(String indent); }
class File extends Node {
    private final String name;
    File(String name) { this.name = name; }
    void list(String indent) { System.out.println(indent + "- " + name); }
}
class Dir extends Node {
    private final String name;
    private Dir parent;
    private final List<Node> children = new ArrayList<>();
    Dir(String name) { this.name = name; }
    void add(Dir d) {
        if (d == null) throw new IllegalArgumentException("null");
        if (d == this) throw new IllegalArgumentException("self");
        for (Dir p = parent; p != null; p = p.parent) if (p == d) throw new IllegalArgumentException("ancestor");
        d.parent = this;
        children.add(d);
    }
    void add(File f) { if (f == null) throw new IllegalArgumentException("null"); children.add(f); }
    List<Node> children() { return List.copyOf(children); }
    void list(String indent) {
        System.out.println(indent + "+ " + name);
        for (Node n : children) n.list(indent + "  ");
    }
}
```

**Why it works:** `this`/ancestor guards stop infinite recursion; the unmodifiable `children()` stops clients from inserting nodes without the guard/parent bookkeeping. `List.copyOf` throws `UnsupportedOperationException` on `.add(...)`, so the failure is immediate and clear.

### Exercise 3

| Problem | Variant | Fix / trade-off |
|---|---|---|
| leaf throws on `add` | transparent | lean towards safe: move `add/remove` to `Composite` only; or keep transparent and document + test the leaf exception |
| `public final List<Component>` | encapsulation | return `List.copyOf(children)` |
| `add(null)` accepted | invariant | `if (c == null) throw new IllegalArgumentException(...)` |
| `instanceof Composite` at client | safe variant cost | construct in one place (loader/controller) and pass `Component` around; or use the transparent variant so no cast is needed |

**Why it works:** transparency keeps clients uniform at the price of misusing leaves; safe lets the compiler catch misuse at the price of casts at construction. You pick and *state* it — the outline of GoF's transparent/safe discussion.
