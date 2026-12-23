# 19 — Chain of Responsibility

**Goal:** Build a chain that passes a request to the first handler that can deal with it — and step-debug it like the course example.

**Before this:** `lessons/18-facade.md`, GoF Ch. 5 (Chain of Responsibility), `example_chain_of_responsibility` in `ISGC08-examples`.

**Time:** 55–75 min.

---

> **Start in 2 minutes:** Open GoF Chapter 5 and read only Chain of Responsibility's **Intent** and **Motivation** (~a page); then open the `example_chain_of_responsibility` folder in `ISGC08-examples` and just look at the file names.

## The idea

**Intent (GoF):** *"Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it."*

**Everyday version:** a customer emails support. First-line support tries to answer; if they can't, they forward to a specialist; if they can't, it goes to the manager. The **customer** (the sender) only knows the first-line address — not who will end up answering. Each **handler** either **handles** the request or **forwards it to its successor**.

![Class diagram — Chain of Responsibility (1)](../diagrams/lesson-19-chain-of-responsibility-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
abstract class Handler {
  # successor : Handler
  + setSuccessor(next : Handler) : void
  {abstract} + handle(amount : int) : void
}
class TeamLead {
  + handle(amount : int) : void
}
class Manager {
  + handle(amount : int) : void
}
class Director {
  + handle(amount : int) : void
}
class Fallback {
  + handle(amount : int) : void
}
class Client
Client --> Handler : sends request to the head >
Handler <|-- TeamLead
Handler <|-- Manager
Handler <|-- Director
Handler <|-- Fallback
Handler --> Handler : successor >
@enduml
```

</details>

**Participants:** **Handler** (interface or abstract class: declares `handleRequest`, optionally holds the successor + default forwarding), **ConcreteHandler** (handles what it's responsible for, forwards the rest), **Client** (starts the request at some handler; doesn't know how many will run).

**Two behaviours — keep them straight:**

| | Stop at first handler | Everyone gets a chance |
|---|---|---|
| Means | "who is responsible for this?" | "does anyone have something to add/object?" |
| Example | expense approval; clicking the topmost element under the pointer | validation pipeline, request filters |
| Result | a value, or "unhandled" | accumulated result (e.g. list of errors) |

**Consequences — both sides:** *benefits* — sender decoupled from receiver; chain order is configurable; adding a handler is easy; suits requests whose handler depends on data. *liabilities* — **no guarantee** it's handled (falls off the end — add a catch-all or define "unhandled"); the flow is hard to read because it depends on the data (step-debugging is the skill); **order is a hidden dependency** (reordering silently changes behaviour); successor pointer in every handler costs indirection.

**Why the VG features need this:** the kursplan says moving/deleting/resizing *any element* requires a Chain of Responsibility. The controller that receives a mouse gesture doesn't know which element (leaf? group? nested?) should handle it — a chain lets each candidate have its chance and keeps the sender out of it. The questions to answer before coding are in the exercise.

## Type it — build it up

Everything in this lesson goes in package **`lesson19`** of your `playground` project. Create class `ExpenseChain` with right-click `lesson19` ▸ **New ▸ Class**, paste the code below Eclipse's `package lesson19;` line, save (⌘S), and run with right-click in the editor ▸ **Run As ▸ Java Application** — after every step.

**Step 1 — the Handler base class with the successor.**

```java
abstract class Approver {
    protected Approver successor;                    // the next in line (may be null)
    void setSuccessor(Approver next) { successor = next; }

    abstract void handle(int amount);
}
```

**Step 2 — three handlers that pass the buck.**

```java
class TeamLead extends Approver {
    void handle(int amount) {
        if (amount <= 1_000) System.out.println("TeamLead approves " + amount);
        else if (successor != null) successor.handle(amount);       // forward
    }
}
class Manager extends Approver {
    void handle(int amount) {
        if (amount <= 10_000) System.out.println("Manager approves " + amount);
        else if (successor != null) successor.handle(amount);
    }
}
class Director extends Approver {
    void handle(int amount) {
        if (amount <= 100_000) System.out.println("Director approves " + amount);
        else if (successor != null) successor.handle(amount);
    }
}
```

**Step 3 — wire the chain in one place and test four amounts.**

```java
public class ExpenseChain {
    public static void main(String[] args) {
        Approver lead = new TeamLead();
        Approver manager = new Manager();
        Approver director = new Director();
        lead.setSuccessor(manager);
        manager.setSuccessor(director);

        for (int amount : new int[]{500, 5_000, 50_000, 500_000}) {
            System.out.println("— request " + amount);
            lead.handle(amount);
        }
    }
}
```

Run it. Three amounts print an approval. The fourth (500 000) prints **nothing after its header** — the request **fell off the end of the chain**. That silence is the classic liability, live.

**Step 4 — fix the unhandled case.** Choose your rule and write it down:
- add a `Fallback extends Approver` at the tail that always prints `"rejected — too large: " + amount`; **or**
- make `handle` return a `boolean`/`String` (`null` = unhandled) and let the caller check.

Add the fallback and run again: now 500 000 prints the rejection. That's one decision made explicit.

**Step 5 — order matters.** Swap `manager` and `lead` in the chain (manager first) and send 500. Now **Manager** approves it (10 000 ≥ 500) and `TeamLead` is never asked. That's not a bug in the code — it's the semantics of "first handler that *can* handles". Rule for approval chains: put the **least authority first**; for clicking elements: **topmost first**.

**Step 6 — the other variant: everyone gets a chance.** Create a second class `ValidatorChain` in package `lesson19`: three validators over a `String` — `NotEmpty`, `MaxLength(20)`, `NoDigits` — all run, and each adds its complaint to a `List<String> problems`:

Chain them in a loop (not a successor pointer) — here is the whole file, with one small class per rule:

```java
import java.util.ArrayList;
import java.util.List;

interface Validator { void check(String s, List<String> problems); }

class NotEmpty implements Validator {
    public void check(String s, List<String> problems) {
        if (s.isEmpty()) problems.add("empty");
    }
}

class MaxLength implements Validator {
    private final int max;
    MaxLength(int max) { this.max = max; }
    public void check(String s, List<String> problems) {
        if (s.length() > max) problems.add("too long");
    }
}

class NoDigits implements Validator {
    public void check(String s, List<String> problems) {
        for (int i = 0; i < s.length(); i++) {              // look at each character
            if (Character.isDigit(s.charAt(i))) {
                problems.add("contains digits");
                break;                                       // one complaint is enough
            }
        }
    }
}

public class ValidatorChain {
    public static void main(String[] args) {
        List<Validator> chain = new ArrayList<>();
        chain.add(new NotEmpty());
        chain.add(new MaxLength(20));
        chain.add(new NoDigits());

        List<String> problems = new ArrayList<>();
        String text = "hello 12345678901234567890";
        for (Validator v : chain) v.check(text, problems);    // every validator gets a turn
        System.out.println(problems);                        // [too long, contains digits]
    }
}
```

**Step 7 — step-debug the course example.** In `ISGC08-examples/example_chain_of_responsibility`, open `CheckAuthority` (it has `main`). Put a breakpoint in each handler's handle method, run it under **Debug** (lesson 19's Eclipse debug clicks: [eclipse-basics.md](../eclipse-basics.md) §7), and record: which handler is asked first, who forwards, who handles, what is returned for two different inputs. Keep the trace in `notes/ch19-debug-trace.md`.

## Exercise — build it yourself

A **support ticket chain**, then the VG questions on paper.

1. Create class `TicketChain` in package `lesson19`: `class Ticket { String category; int priority; String text; }` (with a constructor and getters).
2. `abstract class Handler { Handler successor; void setSuccessor(Handler h); abstract String handle(Ticket t); }` — `handle` returns a **non-null String** when handled, **`null`** when forwarded.
3. Three handlers: `BillingHandler` (category `"billing"`), `TechnicalHandler` (category `"tech"`), `FallbackHandler` (everything else). Wire billing → tech → fallback. Test a ticket of each category.
4. **Make it fail on purpose:** remove `FallbackHandler` and send a `"billing"` ticket with priority 9 but *link* the chain wrong (e.g. send the ticket to `TechnicalHandler` instead of billing) — observe `null` come back. Decide what `null` means and write the rule down.
5. **Reorder** billing and tech after the chain is built; run the tests and note which result changed.
6. Draw the class diagram in `diagrams/ticket-chain.puml` (Handler, 3 concrete handlers, `Handler --> Handler : successor`, Client) and the sequence diagram for one ticket route. Render + embed.
7. `notes/ch19-vg-questions.md` — (a) quote the VG criteria from the kursplan (move/delete/resize + how triggered); (b) why the spec requires a Chain of Responsibility; (c) **7 design questions you must answer before designing the lab's chain** — what is a handler (element/group/tool)? what does "handled" return? order (topmost/last drawn first)? what happens when unhandled? what does a group handler do vs a leaf? who builds the chain and when? where does drag state live? **Questions, no design.**
8. Revisit `notes/ch14-grasp-to-gof.md`: update the Chain of Responsibility row — which GRASP it embodies, which variation it protects.

**Rules:** unhandled is a decided outcome; chain order written down and tested; the class diagram's successor is `Handler`-typed, not concrete.

## Solution — compare after you finish

```java
class Ticket {
    private final String category;
    private final int priority;
    private final String text;
    Ticket(String category, int priority, String text) {
        this.category = category; this.priority = priority; this.text = text;
    }
    String category() { return category; }
    int priority() { return priority; }
    String text() { return text; }
}

abstract class Handler {
    protected Handler successor;
    void setSuccessor(Handler next) { successor = next; }
    abstract String handle(Ticket t);
}

class BillingHandler extends Handler {
    String handle(Ticket t) {
        if (t.category().equals("billing")) return "billing team takes: " + t.text();
        return successor != null ? successor.handle(t) : null;
    }
}

class TechnicalHandler extends Handler {
    String handle(Ticket t) {
        if (t.category().equals("tech")) return "tech team takes: " + t.text();
        return successor != null ? successor.handle(t) : null;
    }
}

class FallbackHandler extends Handler {
    String handle(Ticket t) { return "general queue takes: " + t.text(); }  // never forwards
}

public class TicketChain {
    public static void main(String[] args) {
        Handler billing = new BillingHandler();
        Handler tech = new TechnicalHandler();
        Handler fallback = new FallbackHandler();
        billing.setSuccessor(tech);
        tech.setSuccessor(fallback);

        System.out.println(billing.handle(new Ticket("billing", 1, "wrong invoice")));
        System.out.println(billing.handle(new Ticket("tech", 5, "wifi down")));
        System.out.println(billing.handle(new Ticket("other", 2, "hello?")));
    }
}
```

*You should see:*

```
billing team takes: wrong invoice
tech team takes: wifi down
general queue takes: hello?
```

**Why it works:**

- **Each handler knows only its own condition + `successor`** — nobody knows how long the chain is or who comes next; the sender sees only `Handler`.
- **`successor != null`** covers the tail; a chain *without* a fallback returns `null`, which the caller must check — the "no guarantee" liability turned into a defined outcome.
- **Order is semantics:** sending directly to `TechnicalHandler` means a billing ticket falls through to the tech or returns `null`; putting `Manager` before `TeamLead` approves 500 at the wrong level. Same code, different result.
- **The pipeline variant** (all validators run, accumulating problems) is the other GoF variant — right for validation, wrong for "select the one element under the pointer".
- **The `example_chain_of_responsibility` step-debug** is the demo you'll repeat at the oral exam: "asked X → forwarded → asked Y → handled".

## Check yourself

1. A request is sent to the head of a chain and no handler handles it. What happens in GoF's structure, and what two fixes exist?
2. Why did the kursplan's VG features require a Chain of Responsibility?

**Key:** 1. It falls off the end (returns `null`/nothing) — there is no guarantee of handling; fix by a catch-all handler at the tail, or by returning an explicit "unhandled" result the caller checks. 2. The sender (controller/gesture handler) doesn't know which element (or group) should handle the point/gesture, and the objects form a tree — the chain gives every candidate a chance and decouples the sender from the receiver, which is what move/delete/resize on *any* element needs.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a chain with a `Handler` and a successor — both stop-at-first and all-get-a-chance variants.
- Step-debug the course example and narrate who handled what.
- Define what happens when nobody handles the request.
- Say why the VG features need a Chain of Responsibility — and list the questions to answer before coding.

**Next:** `lessons/20-lab-track-and-oral-exam.md` — the lab plan, self-review gates and the oral exam.
