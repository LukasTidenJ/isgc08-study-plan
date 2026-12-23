# 19 — Extra exercises

**Allowed concepts:** lessons 00–19 — Chain of Responsibility (Handler/ConcreteHandler/Client, successor, stop-at-first vs all-chance, unhandled semantics, ordering), Composite + CoR, sequence diagrams, `example_chain_of_responsibility` step-debug.

In Eclipse, put these classes in package `ex19` of your `playground` project (right-click `ex19` ▸ New ▸ Class; run with Run As ▸ Java Application).

## Exercise 1 — Logger levels chain

**Goal:** A log line routes to exactly one logger by severity.

**Build:**
1. Create class `LoggerChain` in package `ex19`: `class Log` with `level` and `text` (constructor + getters); levels `DEBUG < INFO < WARN < ERROR`.
2. `abstract Logger { next; abstract void write(Log log); }` with concrete `ConsoleLogger` (handles DEBUG), `FileLogger` (handles INFO and WARN), `EmailLogger` (handles ERROR) — use a small `rank(level)` helper that maps each level name to a number.
3. Each handler: if its threshold covers the level, write and *stop*; else forward.
4. Wire in the order console → file → email; send one log of each level; print who handled what.
5. Send a log with an unknown level — decide and implement the unhandled behaviour (exception? fallback? return boolean?). Write the test.

**Rules:** handlers must not know their position; order decided in one place (`main`).

## Exercise 2 — "Everyone gets a chance" middleware

**Goal:** A pipeline where every handler can modify the request and pass it on.

**Build:**
1. Create class `RequestPipeline` in package `ex19`: `class Request` with `user`, `path` and a `List<String> notes` field (an `ArrayList` you can add to).
2. Three handlers: `AuthHandler` (rejects an empty user; otherwise adds "auth ok"), `RateLimitHandler` (adds "rate ok" if the path doesn't contain "admin"), `LoggingHandler` (always adds "logged").
3. Chain all three; a request that passes gets all three notes; one that fails at Auth stops and returns the failure.
4. Print results for a normal path and an `admin` path.
5. Write 2 lines: why the stop at the first failure is different from the "all get a chance" variant you just built, and which one you'd use for validation.

**Rules:** handler result must distinguish "continue" from "stop"; no exceptions for control flow.

## Exercise 3 — Route a click through a composite tree

**Goal:** Paper sketch combining Composite (lesson 17) with Chain of Responsibility (this lesson).

**Build:**
1. `Node` interface with `boolean handleClick(Point p)`.
2. `Leaf` checks `contains(p)`; `Group` holds children and forwards in reverse order, returning `true` if any child handled it.
3. Draw: class diagram (Node, Leaf, Group, self-composition on Group) + sequence diagram for a click that misses one leaf and hits the next.
4. Answer in 2 lines: which class decides the order? What happens if nothing handles it — how does the caller know?

**Rules:** no code required; diagrams use real class names; `handleClick` returns boolean.

## Solutions

### Exercise 1

```java
class Log {
    private final String level;
    private final String text;
    Log(String level, String text) { this.level = level; this.text = text; }
    String level() { return level; }
    String text() { return text; }
}

abstract class Logger {
    protected Logger next;
    void setNext(Logger n) { next = n; }
    abstract void write(Log log);

    static int rank(String level) {               // DEBUG=0, INFO=1, WARN=2, ERROR=3, unknown=-1
        if (level.equals("DEBUG")) return 0;
        if (level.equals("INFO"))  return 1;
        if (level.equals("WARN"))  return 2;
        if (level.equals("ERROR")) return 3;
        return -1;
    }
}

class ConsoleLogger extends Logger {
    void write(Log log) {
        if (rank(log.level()) == 0) System.out.println("console: " + log.level() + " " + log.text());
        else if (next != null) next.write(log);   // not mine → pass it on
    }
}
class FileLogger extends Logger {
    void write(Log log) {
        int r = rank(log.level());
        if (r == 1 || r == 2) System.out.println("file: " + log.level() + " " + log.text());
        else if (next != null) next.write(log);
    }
}
class EmailLogger extends Logger {
    void write(Log log) {
        if (rank(log.level()) == 3) System.out.println("email: " + log.level() + " " + log.text());
        else if (next != null) next.write(log);
    }
}

public class LoggerChain {
    public static void main(String[] args) {
        Logger console = new ConsoleLogger();
        Logger file = new FileLogger();
        Logger email = new EmailLogger();
        console.setNext(file);
        file.setNext(email);

        console.write(new Log("DEBUG", "starting"));
        console.write(new Log("INFO", "user logged in"));
        console.write(new Log("WARN", "disk almost full"));
        console.write(new Log("ERROR", "crash"));
        console.write(new Log("TRACE", "unknown level"));   // nobody handles it → nothing printed
    }
}
```

**Why it works:** handlers only know their successor, so the chain order is decided at assembly. If the unknown level has rank −1, no threshold covers it — it falls off the end unless a fallback is defined. Stopping after `System.out.println` (else-forward) makes it "first matching handler wins".

### Exercise 2

```java
import java.util.ArrayList;
import java.util.List;

class Request {
    private final String user;
    private final String path;
    private final List<String> notes = new ArrayList<>();   // filled in as the pipeline runs
    Request(String user, String path) { this.user = user; this.path = path; }
    String user() { return user; }
    String path() { return path; }
    List<String> notes() { return notes; }
}

interface Handler { boolean handle(Request r); }   // true = continue, false = stop

class AuthHandler implements Handler {
    public boolean handle(Request r) {
        if (r.user() == null || r.user().isEmpty()) { r.notes().add("auth failed"); return false; }
        r.notes().add("auth ok");
        return true;
    }
}
class RateLimitHandler implements Handler {
    public boolean handle(Request r) {
        if (r.path().contains("admin")) { r.notes().add("rate limited"); return false; }
        r.notes().add("rate ok");
        return true;
    }
}
class LoggingHandler implements Handler {
    public boolean handle(Request r) { r.notes().add("logged"); return true; }
}

public class RequestPipeline {
    public static void main(String[] args) {
        List<Handler> pipeline = new ArrayList<>();
        pipeline.add(new AuthHandler());
        pipeline.add(new RateLimitHandler());
        pipeline.add(new LoggingHandler());

        Request ok = new Request("anna", "/notes");
        for (Handler h : pipeline) if (!h.handle(ok)) break;
        System.out.println(ok.notes());          // [auth ok, rate ok, logged]

        Request bad = new Request("", "/admin");
        for (Handler h : pipeline) if (!h.handle(bad)) break;
        System.out.println(bad.notes());         // [auth failed]
    }
}
```

**Why it works:** the `boolean` return is the "continue or stop" decision; a `List<Handler>` pipeline runs while `handle` returns true. That's the *all-get-a-chance* variant (each may add to request); validation chains often want the opposite (fail fast) — and each variant's `boolean` semantics must be documented because the same interface could be read either way.

### Exercise 3

![Class diagram — Extra exercises (1)](../diagrams/ex-19-chain-of-responsibility-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
interface Node {
  + handleClick(p : Point) : boolean
}
class Leaf {
  + handleClick(p : Point) : boolean
}
class Group {
  - children : List<Node>
  + handleClick(p : Point) : boolean
}
Node <|.. Leaf
Node <|.. Group
Group "1" *-- "0..*" Node : children >
@enduml
```

</details>

![Sequence diagram — Extra exercises (2)](../diagrams/ex-19-chain-of-responsibility-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
participant ":Group(root)" as G
participant ":Group(inner)" as I
participant ":Leaf(hit)" as L
participant ":Leaf(topmost)" as T
-> G : handleClick(p)
G -> I : handleClick(p)
I -> T : handleClick(p)  [first in reverse order]
T --> I : false
I -> L : handleClick(p)
L --> I : true
I --> G : true
G --> : true
@enduml
```

</details>

**Why it works:** `Group` decides the order (reverse children = topmost first) and returns `true` as soon as a child handled the request; a `false` at the root tells the caller nothing handled it. That's the hypothetical shape the VG criteria describe — the lab's actual chain is your design.
