# 19 — Chain of Responsibility

**Goal:** Build a chain that passes a request to the first handler that can deal with it — and step-debug it like the course example.

**Before this:** `lessons/18-facade.md`, GoF Ch. 5 (Chain of Responsibility), `example_chain_of_responsibility` in `ISGC08-examples`.

**Time:** 55–75 min.

---

> **Start in 2 minutes:** Open GoF Chapter 5 and read only Chain of Responsibility's **Intent** and **Motivation** (~a page); then open the `example_chain_of_responsibility` folder in `ISGC08-examples` and just look at the file names.

## The idea

**Intent (GoF):** *"Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it."*

The **sender** (client) doesn't know which object will deal with the request. The request enters a **Handler** at one end; each handler either **handles** it or **forwards it to its successor**. When one handles it, the chain can stop.

**Participants:**

| Role | Job |
|---|---|
| **Handler** | interface/abstract class declaring `handleRequest(req)`; **optionally** already holds a `successor : Handler` and default-forwarding code |
| **ConcreteHandler** | handles the requests it's responsible for; **forwards** the rest to its successor |
| **Client** | initiates the request to *some* handler on the chain (often the head); doesn't know the chain's length or who will answer |

Two ways to connect:

1. **Successor in the base class:** `Handler` has a `successor` field + `setSuccessor(Handler)`; the default `handleRequest` forwards. (The GoF structure.)
2. **Client assembles a list:** `List<Handler> chain` — often easier in Java, and a Factory/agenda decides the order.

**Two behaviours you must keep straight:**

| | Stop at first handler | Everyone gets a chance |
|---|---|---|
| Means | "who is responsible for this?" | "does any handler have something to add/object?" |
| Result | a result, or `null`/nothing if unhandled | accumulate (e.g. list of errors), or a boolean "changed" |
| Example | click routed to the topmost element containing the point; expense approvals | validation pipeline, request filters |

**Consequences** (name both sides): *benefits* — sender and receiver decoupled; chain order/configurable at runtime; new handlers are easy; fits requests whose "right" handler depends on data or structure. *Liabilities* — **no guarantee the request is handled** (a request can fall off the end unless you add a catch-all or define "unhandled"); flow is hard to read and debug because the path depends on the data (so **step-debugging is a core skill**); order is a hidden dependency (reordering silently changes behaviour); a successor pointer in every handler costs memory/indirection.

**Connection to the lab's VG features:** the kursplan says move/delete/resize of *any* element requires a Chain of Responsibility. Why? Because when a gesture (a point or a drag) arrives, the controller doesn't know which element — a leaf, or a group's child — should act; a chain over the elements (or over gesture handlers) can route the request: "first element that can handle this point/gesture handles it, otherwise pass it on". The questions you must answer before coding are in the exercise.

## Type it

The course example: `example_chain_of_responsibility` in `ISGC08-examples` — a branch, with `CheckAuthority` containing `main`. **Switch to the branch, open it in Eclipse, set a breakpoint in every handler's `handle` method, run `CheckAuthority` in debug and step through.** You'll literally watch which handler is asked first, which forwards, and who answers. Do this before the exercise.

A toy **expense approval** chain:

```java
abstract class Approver {
    protected Approver successor;
    void setSuccessor(Approver next) { this.successor = next; }
    abstract void handle(int amount);
}

class TeamLead extends Approver {
    void handle(int amount) {
        if (amount <= 1000) System.out.println("TeamLead approves " + amount);
        else if (successor != null) successor.handle(amount);
    }
}
// Manager ≤ 10000, Director ≤ 100000; more than that → nobody handles it.
```

Wire `teamLead.setSuccessor(manager); manager.setSuccessor(director);` and call `teamLead.handle(amount)` for `500`, `5 000`, `50 000`, `500 000`. Notice what happens at 500 000 — that's the "unhandled" liability, live.

## Exercise — build it yourself

Build a **support ticket chain**, then answer the lab's VG questions on paper.

1. `playground/TicketChain.java`: `Ticket { String category; int priority; String text; }`.
2. `abstract Handler` with `successor`, `setSuccessor`, `abstract String handle(Ticket t)` — return a non-null `String` when handled, `null` when forwarded.
3. Three concrete handlers: `BillingHandler` (category `"billing"`, priority any), `TechnicalHandler` (category `"tech"`), `FallbackHandler` (handles everything else). Chain them; test all three paths and a ticket that no specialised handler accepts.
4. Now make a **pipeline** variant: three validators (`NotEmpty`, `MaxLength(20)`, `NoNumbers`) where **every** handler runs and collects all failures into a `List<String>` — the "everyone gets a chance" behaviour. Compare the two in 2 lines.
5. Reorder the chain and change one test result — write the 1-line reason.
6. PlantUML: class diagram (Handler, concrete handlers, `Handler --> Handler : successor`, Client) + a **sequence diagram** of one ticket route. Render, embed.
7. Write `notes/ch19-vg-questions.md`: (a) the VG criteria from the kursplan (move/delete/resize + how triggered); (b) why the spec says Chain of Responsibility is required; (c) **7 questions you must answer before designing the lab's chain** — what is a handler (element? group? tool?), what does "handled" return, order (topmost/drawn last first?), what happens when unhandled, what does a group handler do vs a leaf, who builds the chain and when (per click? once?), where does drag state live? **Questions, no design.**
8. Revisit `notes/ch14-grasp-to-gof.md` and update the Chain of Responsibility row: which GRASP it embodies, which variation it protects.

**Rules:** unhandled must be a decided outcome (return `null` and document, or add a catch-all). Order written down and tested. The diagram's successor is `Handler`-typed, not concrete.

## Solution — compare after you finish

```java
abstract class Handler {
    protected Handler successor;
    void setSuccessor(Handler next) { this.successor = next; }
    abstract String handle(Ticket t);
}

class BillingHandler extends Handler {
    String handle(Ticket t) {
        if (t.category().equals("billing")) return "billing team takes ticket: " + t.text();
        return successor != null ? successor.handle(t) : null;
    }
}
// TechnicalHandler, FallbackHandler the same shape; Fallback always returns a value.
```

**Why it works:**

- **Each handler only knows its own condition + `successor`** — no handler knows who is after it or how long the chain is; the sender only sees the `Handler` type. That's the decoupling the intent promises.
- **The `successor != null` check** covers the last node; a chain with no fallback returns `null` for "nobody handled it" — visible only if you *define and test* the unhandled case (liability).
- **Order is semantics:** with Manager before TeamLead, an amount of 500 would be swallowed by Manager — the same reason "topmost/last drawn first" matters in a drawing hit-test chain.
- **Pipeline variant:** `List<String>` accumulated across handlers means all handlers run — the other GoF variant, correct for validation, wrong for "select the one element under the pointer".
- **The `example_chain_of_responsibility` step-debug** shows this in real code: you should be able to narrate "asked X → forwarded → asked Y → handled" for a specific input.

## Check yourself

1. A request is sent to the head of a chain and no handler handles it. What happens by default in GoF's structure, and what are the two fixes?
2. Why did the kursplan's VG features specifically require a Chain of Responsibility?

**Key:** 1. It falls off the end (returns `null`/nothing) — there is no guarantee of handling; fix by adding a catch-all handler at the end or by returning an explicit "unhandled" result that the caller checks. 2. Because the sender (controller/gesture handler) doesn't know which element (or group) should handle the point/gesture, and the objects form a tree — a chain gives every candidate a chance and decouples the sender from the receiver, which is required for move/delete/resize to work on any element.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Build a chain with a `Handler` and a successor — both stop-at-first and all-get-a-chance variants.
- Step-debug the course example and narrate who handled what.
- Define what happens when nobody handles the request.
- Say why the VG features need a Chain of Responsibility — and list the questions to answer before coding.

**Next:** `lessons/20-lab-track-and-oral-exam.md` — the lab plan, self-review gates and the oral exam.
