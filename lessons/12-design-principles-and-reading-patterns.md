# 12 — Design principles and how to read a pattern

**Goal:** Explain what a design pattern is and isn't, fix a SOLID violation, and fill in your reusable **pattern worksheet**.

**Before this:** `lessons/11-mvc-and-layers.md`

**Time:** 50–70 min.

---

> **Start in 2 minutes:** Open your GoF EPUB and jump to Chapter 1, section *1.1 What Is a Design Pattern?* — read just that one section (~2 pages).

## The idea

**A design pattern is a named, proven solution to a recurring design problem in a given context.** Think of a recipe in a cookbook for a kitchen problem: "my sauce splits" → "make a roux". The recipe doesn't cook for you; it tells you the *roles* (flour, butter), the *collaboration* (melt, whisk, add milk), and the *trade-offs* (it takes 10 minutes, it's not gluten-free).

In software a pattern describes:

- **roles** — which classes/objects take part,
- **responsibilities and collaborations** — who does what, and who calls whom,
- **consequences** — what gets easier and what gets harder.

It is **not** code you paste, not a library, not an algorithm. And it's not a badge of quality: used without a reason, a pattern just adds classes and indirection. Its superpower is the **name** — "put a Facade here" communicates a whole design and its trade-offs in three words.

**GoF describes every pattern in the same order.** Memorise this list — lessons 15–19 will have you read patterns this way:

> **Intent** → Also Known As → **Motivation** (the story showing why the naive design hurts) → Applicability → Structure (the diagram) → **Participants** (role → job) → **Collaborations** (who calls whom) → **Consequences** (benefits *and* liabilities) → Implementation → Sample Code → Known Uses → Related Patterns

Read it in that order: Intent + Motivation give you *the idea*, Participants + Collaborations give you *the mechanism*, Consequences give you *judgement*. Reading only Structure and Sample Code is the classic mistake.

**Two questions that judge any design:**

- **Coupling** — how many things must change when this one thing changes? (*low* is good — and coupling to a stable interface is fine.)
- **Cohesion** — does this class do one job? (*high* is good.)

**SOLID in one line each:**

| | Principle | Means | Smell |
|---|---|---|---|
| **S** | Single responsibility | one reason to change per class | `ManagerUtilHelper` |
| **O** | Open/closed | open for extension, closed for modification | adding a type = editing an `if` chain |
| **L** | Liskov substitution | a subtype can stand in for its supertype without surprises | override throws `UnsupportedOperationException` |
| **I** | Interface segregation | small role interfaces beat one fat one | interface methods nobody calls |
| **D** | Dependency inversion | depend on abstractions, not concretions | `new MySqlDatabase()` inside a service |

## Type it — build it up

Everything in this lesson goes in package **`lesson12`** of your `playground` project. Create each class with right-click `lesson12` ▸ **New ▸ Class**, paste the code below Eclipse's `package lesson12;` line, save (⌘S) and run with right-click in the editor ▸ **Run As ▸ Java Application**.

**Step 1 — feel an OCP violation.** Create class `TaxDemo` in package `lesson12`:

```java
public class TaxDemo {
    static double tax(String customerType, double net) {
        if (customerType.equals("private")) return net * 0.25;
        else if (customerType.equals("company")) return net * 0.20;
        else throw new IllegalArgumentException("unknown: " + customerType);
    }
    public static void main(String[] args) {
        System.out.println(tax("private", 100));   // 25.0
        System.out.println(tax("company", 100));   // 20.0
    }
}
```

Run it. Now add a `"student"` rate (0.10). You had to **edit `tax()`** — adding a type modified tested code. That's the OCP smell.

**Step 2 — make it open for extension.** Add an interface and a `Map` of rules; the method never changes again. Replace `TaxDemo.java` with:

```java
import java.util.*;

interface TaxRule {                                 // one method → a lambda can implement it
    double tax(double net);
}

public class TaxDemo {
    // one map for the whole class (static = belongs to the class, final = always this map)
    static final Map<String, TaxRule> RULES = new HashMap<>();

    static {                                        // runs once, at startup, before main
        RULES.put("private", net -> net * 0.25);    // "net -> net * 0.25" IS a TaxRule
        RULES.put("company", net -> net * 0.20);
        RULES.put("student", net -> net * 0.10);    // new type = one line, tax() untouched
    }

    static double tax(String customerType, double net) {
        TaxRule r = RULES.get(customerType);
        if (r == null) throw new IllegalArgumentException("unknown: " + customerType);
        return r.tax(net);
    }

    public static void main(String[] args) {
        System.out.println(tax("private", 100));
        System.out.println(tax("company", 100));
        System.out.println(tax("student", 100));    // 10.0
    }
}
```

Three new things in that code, all worth one line each:

- **`static final Map<String, TaxRule> RULES`** — a field that belongs to the class (one map shared by everyone), set once and never reassigned ([java-primer.md](../java-primer.md) §9).
- **`static { ... }`** — a block that runs once, when the class is loaded, before `main`. We use it just to fill the map.
- **`net -> net * 0.25`** — a lambda that becomes a `TaxRule` (the interface has exactly one method, so Java accepts a lambda where a `TaxRule` is expected — lesson 06's "functional interface").

Same output for the first two, new type added without touching `tax()`. (You may prefer an `interface` with three small implementing classes — same idea, a bit more typing.)

**Step 3 — feel an LSP violation.** Create class `LspDemo` in package `lesson12`:

```java
class Rectangle {
    protected int width, height;         // protected = visible to this class and its subclasses
    void setWidth(int w) { width = w; }
    void setHeight(int h) { height = h; }
    int area() { return width * height; }
}
class Square extends Rectangle {
    @Override void setWidth(int w) { width = w; height = w; }
    @Override void setHeight(int h) { width = h; height = h; }
}

public class LspDemo {
    static int check(Rectangle r) {        // a caller that assumes it's a rectangle
        r.setWidth(5);
        r.setHeight(4);
        return r.area();
    }
    public static void main(String[] args) {
        System.out.println(check(new Rectangle()));  // 20
        System.out.println(check(new Square()));     // 16 — surprise!
    }
}
```

`Square` cannot stand in for `Rectangle` — the caller's expectation breaks. Fix: don't extend; give both an interface `Shape { int area(); }` (remember lesson 06's "favour composition over inheritance").

## Exercise — build it yourself

1. **Write the definition** in `notes/pattern-definition.md` — ≤4 sentences, from memory, *before* re-reading §1.1. Then check what you missed (named? context? roles? consequences?).
2. **Make your pattern worksheet** in `notes/pattern-worksheet.md`:

   ```
   ### <Pattern name>
   - Problem:
   - Why the naive design fails:
   - Intent (one sentence, from GoF):
   - Participants (role → responsibility):
   - Collaborations (who calls whom):
   - 2 benefits:
   - 2 liabilities:
   - Alternative / when NOT to use:
   ```
3. **Fill it once:** copy the exact **Intent** of Composite and Adapter from GoF Ch. 4 into the worksheet's two headings. Also write the two Composite *benefits* and two *liabilities* in your own words.
4. **Refactor a SOLID smell** (the `TaxDemo` was O — now do D): take the lesson 11 `ConverterController` and confirm every field is an interface type. If not, fix it; write one line saying what changed.
5. **Count the reasons to change** in your counter/MVC toy: for each class write one line — its single job (or note if it has two).
6. **List the GoF families**: Creational / Structural / Behavioural, with how many patterns each (check GoF §1.3).

**Rules:** no pattern names invented for the SOLID fix. You don't fill all `###` entries yet — you'll add rows as you meet each pattern in lessons 15–19.

## Solution — compare after you finish

**A good definition:** "A named solution to a recurring design problem in a given context. It describes the roles, responsibilities, collaborations and consequences of a design; it is not code you can call and it does not remove the need to decide."

**Tax refactor check:** the fix moved the *variation* (which rate for which customer type) out of the method into data you can extend. The method's dependency is now on a stable abstraction (`TaxRule`), and a new type touches nothing it already tests.

**Composite — the two sentences to write:** benefits — recursive hierarchies of any depth, clients treat leaf and container alike; liabilities — hard to restrict the tree's structure, and the Component can become fat/inconsistent.

**D check:** the controller's fields should read `private final ConverterModel model;` and `private ConverterView view;` — interface types — with `SwingConverterView` and `CelsiusModel` appearing only in `Main`. If your code has a concrete class in a controller/model field, that's the D violation.

**Why it works:**

- **SOLID is coupling/cohesion in five costumes.** OCP = "let variation happen without editing stable code"; LSP = "subtypes must be safe substitutes"; DIP = "depend on what's stable". The `Map<String, TaxRule>` and `Shape` interface are small, concrete ways to see it.
- **The worksheet forces the GoF order on you**: if you can't write "Why the naive design fails", you cannot yet explain *why* the pattern exists — you've only memorised the diagram.
- **Reasons-to-change counting** is the SRP test you'll reuse in every later class.

## Check yourself

1. Why is "a reusable solution to a problem" a weak definition of a design pattern? What three things does it miss?
2. Which SOLID principle does `class Car { private Engine engine; }` (instead of `Car extends Engine`) most directly support?

**Key:** 1. It misses the **name**, the **context**, and **roles/collaborations/consequences** — nothing about when it applies or what it costs. 2. Composition over inheritance supports **open/closed** (Car isn't coupled to Engine's whole API), **Liskov** (Car is not a fake subtype of Engine) and low coupling.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Define what a design pattern is and what it is not; list a GoF entry's sections in order.
- Judge a design with coupling/cohesion and SOLID.
- Fix an SRP, OCP, LSP or DIP violation in small code.
- Recognise pattern shapes in the JDK and keep a pattern worksheet going.

**Next:** `lessons/13-grasp-part-1.md` — who should do what: GRASP, the five basic ones.
