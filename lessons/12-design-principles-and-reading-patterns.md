# 12 — Design principles and how to read a pattern

**Goal:** Explain what a design pattern is and isn't, fix a SOLID violation, and fill in your reusable **pattern worksheet**.

**Before this:** `lessons/11-mvc-and-layers.md`

**Time:** 50–70 min.

---

> **Start in 2 minutes:** Open your GoF EPUB and jump to Chapter 1, section *1.1 What Is a Design Pattern?* — read just that one section (~2 pages).

## The idea

A **design pattern** is a **named, proven solution to a recurring design problem in a given context**. It is not code, not a library, not an algorithm: it describes **roles** (classes/objects), their **responsibilities** and **collaborations**, and its **consequences** (benefits and liabilities). The **name** is the point — "put a Facade here" communicates a whole structure and its trade-offs in a word, and a catalogue of names lets designers compare designs. Using a pattern without a reason just adds indirection.

GoF describes every pattern in the same **order** — learn this order, because you will read all five patterns in lessons 15–19 this way:

> **Intent** → Also Known As → **Motivation** (the little story showing why the naive design hurts) → **Applicability** → **Structure** (the diagram) → **Participants** (role → responsibility) → **Collaborations** (who talks to whom) → **Consequences** (benefits *and* liabilities) → Implementation → Sample Code → Known Uses → Related Patterns.

Reading only Structure + Sample Code is the classic mistake: the structure *looks* the same whether the pattern helps you or not. The **Consequences** are where the engineering judgement lives.

**Two questions to judge any design:**

- **Coupling** — how many things must change when this one changes? (Aim: low coupling, to stable things.)
- **Cohesion** — does this class do one coherent job? (Aim: high cohesion.)

**SOLID** in one line each:

| | Principle | Means | Smell |
|---|---|---|---|
| S | Single responsibility | one reason to change per class | class named `ManagerUtilHelper` |
| O | Open/closed | open for extension, closed for modification | adding a type = editing an `if` chain |
| L | Liskov substitution | any subtype can stand in for its supertype | override throws `UnsupportedOperationException` |
| I | Interface segregation | many small role interfaces beat one fat one | interfaces with methods clients never call |
| D | Dependency inversion | depend on abstractions, not concretions | `new MySqlDatabase()` inside a service |

## Type it

A **Liskov violation** in 12 lines: `Square extends Rectangle` is famous because `Square.setWidth` also changes height while callers of `Rectangle` don't expect that. Write it:

```java
class Rectangle {
    protected int width, height;
    void setWidth(int w) { width = w; }
    void setHeight(int h) { height = h; }
    int area() { return width * height; }
}
class Square extends Rectangle {
    @Override void setWidth(int w) { width = w; height = w; }
    @Override void setHeight(int h) { width = h; height = h; }
}
```

A method `int check(Rectangle r) { r.setWidth(5); r.setHeight(4); return r.area(); }` returns `20` for a `Rectangle` and `16` for a `Square` — a caller can no longer trust a `Rectangle`. Fix: don't inherit `Square` from mutable `Rectangle`; make both implement a `Shape` interface with `area()` (or make `Rectangle` immutable). That is *the* shape of "favour composition / program to an interface".

## Exercise — build it yourself

Fill in your **pattern worksheet** and use it once.

1. In `notes/pattern-worksheet.md`, write this template (one section per pattern):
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
2. Copy the wording of the **Intent** of Composite and Adapter from GoF Ch. 4 and note which of the 11 description sections you found them in.
3. Write a **small SOLID fix**: a class `TaxCalculator` with a `switch` on `customerType` (three types) that computes tax. Refactor to add a new type without editing existing code (O — open/closed) and without `switch` — use a `Map<String, TaxRule>` or polymorphism. Record which principle you used.
4. Add a **Dependency Inversion** fix to your toy from lesson 11 if it needs it: make sure every field in the controller is an interface type.
5. List which **GRASP** principle does the most work in your lesson 11 toy — write 2 sentences (you'll formally learn GRASP next lesson).

**Rules:** no pattern names for the SOLID fix beyond what's obvious. Don't write full pattern entries yet — fill them in as you meet each one in lessons 15–19.

## Solution — compare after you finish

**Pattern definition (should be close to this):** "A named solution to a recurring design problem in a given context. It describes the roles and relationships of classes and objects, their responsibilities and collaborations, and the consequences of using it; it is not code you can call and it does not remove the need to decide."

**Why the naive design fails (Composite — preview):** a client that draws a group must walk it recursively and asks "is this a leaf?" everywhere; new element kinds break every client. Composite makes the whole and the part the same type.

**SOLID fix for tax:**

```java
interface TaxRule { long tax(long netCents); }

class TaxCalculator {
    private final Map<String, TaxRule> rules;
    TaxCalculator(Map<String, TaxRule> rules) { this.rules = rules; }
    long tax(String customerType, long netCents) {
        TaxRule r = rules.get(customerType);
        if (r == null) throw new IllegalArgumentException("unknown customer type: " + customerType);
        return r.tax(netCents);
    }
}
```

**Why it works:**

- **The map of rules is open for extension** — add `rules.put("student", ...)` in the wiring code, `TaxCalculator` is unchanged (O). A `switch` would be edited every time.
- **Dependency inversion in lesson 11's toy** means `ConverterController` holds `ConverterModel`/`ConverterView` interfaces, not concrete classes — swap the view without changing the controller (this is literally Labb 3's design move).
- **The GoF reading order** is: start with Intent and Motivation to get the *idea*, then Participants/Collaborations to see the *mechanism*, then Consequences to judge it. Structure is the picture of those three, not a separate thing.
- **"Coupling/cohesion"** is the vocabulary you'll use in the oral exam answer to "why is this better?" — not "it's cleaner".

## Check yourself

1. Why is "a reusable solution to a problem" a *weak* definition of design pattern? What should you add?
2. Which SOLID principle does `class Car { private Engine engine; }` (instead of `Car extends Engine`) most directly support?

**Key:** 1. It misses *named*, *context*, *roles/collaborations*, and *consequences* — a pattern describes what gets easier and what gets harder; it isn't a generic good-practice slogan. 2. Composition over inheritance supports **open/closed** and **Liskov** (the interface of `Engine` stays out of `Car`; `Car` isn't substitutable for `Engine`), and low coupling.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Define what a design pattern is and what it is not; list a GoF entry's sections in order.
- Judge a design with coupling/cohesion and SOLID.
- Fix an SRP, OCP, LSP or DIP violation in small code.
- Recognise pattern shapes in the JDK and keep a pattern worksheet going.

**Next:** `lessons/13-grasp-part-1.md` — who should do what: GRASP, the five basic ones.
