# 12 — Extra exercises

**Allowed concepts:** lessons 01–12 — design pattern definition, GoF description sections, three families, SOLID, coupling/cohesion, section-by-section reading, JDK patterns recognition.

## Exercise 1 — Spot the SOLID violation and fix it

**Goal:** Three short code smells, one fix each.

**Build:** For each snippet, name the broken principle, fix it in ≤10 lines:
(a)
```java
class Report {
    void print() { ... }
    void saveToDb() { ... }
    void sendEmail() { ... }
}
```
(b)
```java
double area(Object shape) {
    if (shape instanceof Circle) return ...;
    if (shape instanceof Square) return ...;
    throw new IllegalArgumentException();
}
```
(c)
```java
class OrderService {
    void place(Order o) { Database db = new MySqlDatabase(); db.insert(o); }
}
```
2. In `notes/ex12-solid.md`: `snippet | principle | fix in one line | what improves`.

**Rules:** at least one fix uses an interface. Name the principles by letter.

## Exercise 2 — Read a GoF entry in the right order

**Goal:** Extract six pieces from the GoF Factory Method or Composite entry.

**Build:**
1. Open GoF Ch. 4 (Composite) or Ch. 3 (Factory Method).
2. Copy the section headings in the order the book gives them; then write, from that section: **Intent** (exact), **Motivation** (2 sentences of your own), **Applicability** (2 bullets), **Participants** (role → job), **Consequences** (one benefit, one liability in your words), **Related Patterns** (what it's contrasted with).
3. Write 2 lines: what you would have misunderstood if you had only read **Structure**.

**Rules:** all six in `notes/ex12-gof-reading.md`; no copying whole paragraphs except the Intent.

## Exercise 3 — Pattern recognition in the JDK

**Goal:** Name the pattern *shape* in four familiar places.

**Build:**
1. For each, name the participants (Context/Strategy/Client etc. if relevant) and the GoF pattern it most resembles (or "none"):
   (a) `Collections.sort(list, comparator)` — `Comparator` passed in;
   (b) `new BufferedReader(new InputStreamReader(in))` — which wrapper adapts the interface and which adds behaviour?
   (c) `list.iterator()` returning an `Iterator` that knows how to traverse the concrete list;
   (d) `button.addActionListener(lambda)` — a callback registered on a source;
   (e) `Collections.unmodifiableList(list)`.
2. Write one sentence per item: the pattern name + the variation it protects / what changes without it.

**Rules:** if you're unsure between two, give both and the discriminator.

## Solutions

### Exercise 1

**(a) SRP** — three reasons to change (printing, persistence, notification) in one class. Split: `Report` (data), `ReportPrinter`, `ReportRepository`, `EmailSender`.

**(b) OCP** — new shape edits `area()`. Fix: `interface Shape { double area(); }`, each shape implements it, `area(Shape s)` just returns `s.area()`.

**(c) DIP** — domain code `new`-ing a concrete DB. Fix: `interface OrderStore { void insert(Order o); }`; the service receives an `OrderStore` in its constructor; `MySqlOrderStore implements OrderStore` is chosen in `Main`.

**Why it works:** all three fixes add one small abstraction (an interface or a method split) that isolates what changes. Open/Closed, Dependency Inversion and Single Responsibility all come down to "depend on the stable thing, isolate the varying thing".

### Exercise 2

Order: Intent → Also Known As → Motivation → Applicability → Structure → Participants → Collaborations → Consequences → Implementation → Sample Code → Known Uses → Related Patterns.

**Why it works:** Structure is just a picture of Participants + Collaborations; only Consequences tells you when the structure is worth it, and Motivation is what makes Structure *make sense* in the first place.

### Exercise 3

| Item | Pattern shape | Why |
|---|---|---|
| (a) `Collections.sort(list, comparator)` | **Strategy** (Context = the sort, Strategy = `Comparator`) | the algorithm is swappable without subclassing the data |
| (b) `BufferedReader(new InputStreamReader(in))` | `InputStreamReader` = **Adapter**, `BufferedReader` = **Decorator** | adapter converts byte stream → char reader; decorator adds buffering behind the same `Reader` interface |
| (c) `list.iterator()` | **Factory Method** + **Iterator** | the collection decides which concrete iterator to return, the client only sees `Iterator` |
| (d) `addActionListener` | **Observer** | a source notifies registered listeners when it fires (Swing's delegation model) |
| (e) `Collections.unmodifiableList` | **Proxy** (or read-only Decorator) | same `List` interface, different access control behaviour |

**Why it works:** the JDK is where the patterns become concrete — recognising them here is how the oral-exam "how are patterns used?" question gets real answers instead of definitions.
