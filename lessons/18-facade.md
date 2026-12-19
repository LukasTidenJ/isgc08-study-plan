# 18 — Facade

**Goal:** Put one goal-named doorway in front of a subsystem and keep the subsystem's own classes out of the client's reach.

**Before this:** `lessons/17-composite.md`, GoF Ch. 4 (Facade), and read the **View** side of `Example_MVC_Skier_GUI` (the course says Facade is used "fullt ut" there).

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Open GoF Chapter 4 and read only Facade's **Intent** and **Motivation** (~a page), then come back here.

## The idea

**Intent (GoF):** *"Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use."*

A **subsystem** is a group of classes that together do something (all of `model`, all of the drawing engine, a home theater). The **Facade** is a class that offers the client a few **goal-named** methods and, behind each one, performs the right sequence of subsystem calls.

**Participants — there are only two:**

| Role | Job |
|---|---|
| **Facade** | knows which subsystem classes do the work; delegates client requests to them; combines steps so the client makes one call |
| **Subsystem classes** | do the actual work; know **nothing** about the Facade; don't point back at it |

**Collaborations:** client calls one Facade method → the Facade calls several subsystem objects in the correct order and returns a simple answer. The client never learns the choreography.

**The difference from Adapter in one question:** *Is the client blocked by a **mismatched** interface to **one** class (→ Adapter), or by the **complexity of many** classes (→ Facade)?* Adapter **converts**; Facade **simplifies and decouples**. Also: **Mediator** coordinates peers that talk to each other; **Proxy** controls access to one object, same interface; **Decorator** adds behaviour to one object, same interface. A Facade does not forbid direct subsystem use — if a client really needs the low-level API, it can still call it. The pattern is about offering a **simpler doorway**, not blocking the old one.

**Consequences:**

- *Benefits:* clients depend only on the Facade; the subsystem can change its internals without touching clients; **layering** — one entry point per layer (this is the course's "one class per layer may communicate in/out" rule); hides complexity.
- *Liabilities:* a Facade grows into a **god class** if every method/feature is added to it; can hide useful functionality; extra indirection. Keep it narrow: methods named for **client goals** ("saveToFile", "watchMovie"), not a re-export of every getter; if a second audience appears, add a **second Facade** rather than widening this one; if the subsystem classes can stay package-private, do that — then the Facade is *really* the only door.

**In the labs:** the Model Facade is the single doorway the other layers use — load/save, add/remove element, etc. It hides the Composite tree, the adapter to the drawing engine and the persistence format.

## Type it

**Home theater**: `Amplifier`, `DvdPlayer`, `Projector`, `Lights` — each with 2–3 methods.

```java
class Amplifier { void on() { System.out.println("amp on"); } void setVolume(int v) { System.out.println("vol " + v); } }
class DvdPlayer { void play(String title) { System.out.println("play " + title); } void stop() { System.out.println("stop"); } }
class Projector { void on() { System.out.println("projector on"); } void wideMode() { System.out.println("16:9"); } }
class Lights { void dim(int pct) { System.out.println("lights " + pct + "%"); } }

class TheaterFacade {
    private final Amplifier amp = new Amplifier();
    private final DvdPlayer dvd = new DvdPlayer();
    private final Projector projector = new Projector();
    private final Lights lights = new Lights();

    void watchMovie(String title) {          // one client goal = several subsystem calls
        lights.dim(10);
        projector.on();
        projector.wideMode();
        amp.on();
        amp.setVolume(5);
        dvd.play(title);
    }
    void endMovie() {
        dvd.stop();
        amp.on();
        lights.dim(100);
    }
}
```

The client says `theater.watchMovie("Dune")` — one call, no knowledge of the order or the classes.

## Exercise — build it yourself

Build a **computer start-up** facade, then try to grow it wrongly and fix it.

1. `playground/ComputerFacadeDemo.java`: subsystem classes `Cpu`, `Memory`, `HardDrive` with realistically named methods (`freeze()`, `jump(long addr)`, `load(long sector, int size)`; `load(addr, data)`; `read(sector, size)`).
2. `ComputerFacade.start()` does the right ordered sequence: CPU freeze → hard drive read → memory load → CPU jump. `shutdown()` another ordered sequence. `Computer` client calls only those two.
3. Draw the PlantUML class diagram: client `-->` Facade, Facade `-->` the three subsystem classes; **no arrow** from subsystem to Facade. Render + caption.
4. Now the bad version: a colleague adds 6 getters to the facade (`getAmpVolume()`, `getLightsLevel()`, …). Write the two alternatives you'd choose between: (a) add them all to the facade, (b) keep the Facade goal-named and expose a separate optional low-level facade or let that client reach the subsystem directly. Decide and write 2 sentences why.
5. Read the **View** part of `Example_MVC_Skier_GUI` in `ISGC08-examples`: name the facade class, 2–3 classes behind it, one multi-step choreography it does, and its client. Write it in `notes/ch18-example.md`.
6. Fill the **Facade** row of `notes/pattern-worksheet.md` (problem, why naive fails, verbatim-ish intent, participants, collaborations, 2 benefits, 2 liabilities, alternative, when not).

**Rules:** the Client must not name any subsystem class. The facade methods must be goals, not getters. The diagram must have no arrow pointing *to* the Facade from the subsystem.

## Solution — compare after you finish

```java
class Cpu { void freeze() {} void jump(long pos) {} void execute() {} }
class Memory { void load(long pos, byte[] data) {} }
class HardDrive { byte[] read(long sector, int size) { return new byte[size]; } }

class ComputerFacade {
    private final Cpu cpu = new Cpu();
    private final Memory memory = new Memory();
    private final HardDrive disk = new HardDrive();

    void start() {                                    // one goal
        cpu.freeze();
        memory.load(0, disk.read(0, 1024));
        cpu.jump(0);
        cpu.execute();
    }
    void shutdown() { cpu.freeze(); }
}

class Computer {
    private final ComputerFacade facade = new ComputerFacade();
    void boot() { facade.start(); }
}
```

**Why it works:**

- **`start()` is the choreography** — three subsystem objects called in a specific order; the client only says "start".
- **No subsystem class appears in `Computer`** — that's the weak coupling Facade buys you; swap `HardDrive` for a solid-state class and `Computer` is untouched.
- **The goal-named rule** is what keeps the Facade from becoming a god class: `start()`/`shutdown()` describe what the *client* wants. Adding `getLightsLevel()` would be re-exporting the subsystem — that's a different use case and deserves different treatment (direct use or a separate facade).
- **The diagram's missing back-arrows** are the structural proof: subsystem classes don't know the Facade exists (GoF's Structure shows the same).

## Check yourself

1. Adapter or Facade: "the client needs to call `Inventory.reserve` but the method is `Stockroom.checkOut`" vs "the client needs to print an invoice and that takes 5 classes"?
2. What two habits keep a Facade from becoming a god class?

**Key:** 1. Adapter (one class, mismatched interface) vs Facade (many classes, simplify). 2. Name methods for client goals not subsystem getters, and split/add a second Facade when a new audience appears instead of widening the first.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Write a goal-named doorway in front of a subsystem that clients use instead of internals.
- State Facade's benefits and liabilities, and keep it from becoming a god class.
- Find the facade in the course's `Example_MVC_Skier_GUI`.
- Tell Facade apart from Adapter, Mediator, Proxy and Decorator.

**Next:** `lessons/19-chain-of-responsibility.md` — pass a request down a chain until someone handles it.
