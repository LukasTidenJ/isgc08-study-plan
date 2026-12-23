# 18 — Facade

**Goal:** Put one goal-named doorway in front of a subsystem and keep the subsystem's own classes out of the client's reach.

**Before this:** `lessons/17-composite.md`, GoF Ch. 4 (Facade), and read the **View** side of `Example_MVC_Skier_GUI` (the course says Facade is used "fullt ut" there).

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Open GoF Chapter 4 and read only Facade's **Intent** and **Motivation** (~a page), then come back here.

## The idea

**Intent (GoF):** *"Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use."*

**The everyday version:** a home cinema has an amplifier, a DVD player, a projector and lights. To "watch a movie" you'd have to dim the lights, turn on the projector, set wide mode, turn on the amp, set the volume, start the DVD — **in that order**. Instead of everyone knowing that recipe, there's one button labelled **"Watch movie"**. That button is the Facade.

**Only two roles:**

| Role | Job |
|---|---|
| **Facade** | knows which subsystem classes do the work; delegates requests to them; combines the steps so the client makes **one call** |
| **Subsystem classes** | do the actual work; know **nothing** about the Facade (no back-arrows!) |

![Class diagram — Facade (1)](../diagrams/lesson-18-facade-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class TheaterFacade {
  + watchMovie(title : String) : void
  + endMovie() : void
}
class Amplifier {
  + on() : void
  + setVolume(v : int) : void
}
class DvdPlayer {
  + play(title : String) : void
  + stop() : void
}
class Projector {
  + on() : void
  + wideMode() : void
}
class Lights {
  + dim(pct : int) : void
}
class Client
Client --> TheaterFacade
TheaterFacade --> Amplifier
TheaterFacade --> DvdPlayer
TheaterFacade --> Projector
TheaterFacade --> Lights
@enduml
```

</details>

**The client calls one goal; the facade owns the choreography.** That decouples the client from *how many* classes are involved and *what order* they must be called in.

**Consequences — both sides:**

- *Benefits:* clients depend only on the Facade; the subsystem can change internally without touching clients; **layering** — one entry point per layer (this is exactly the course's "one class per layer may communicate in/out" rule); hides complexity.
- *Liabilities:* a Facade grows into a **god class** when every new feature is added to it; can hide useful low-level functionality; extra indirection.

**How to avoid the god facade:** name methods for **client goals** (`watchMovie`), not for subsystem getters (`getAmpVolume`); keep the audience narrow (one facade per audience); if a facade's subsystem classes can stay package-private — do that, then it's really the only door. Facade ≠ Adapter: Adapter **converts** one class's mismatched interface; Facade **simplifies** access to **many** classes. (And Mediator coordinates peers that talk to each other; Proxy controls access to one object, same interface; Decorator adds behaviour to one object, same interface.)

## Type it — build it up

Everything goes in package **`lesson18`** of your `playground` project, one file `TheaterDemo.java`: the four subsystem classes first, then `TheaterFacade`, then `public class TheaterDemo` with `main`. Create class `TheaterDemo` with right-click `lesson18` ▸ **New ▸ Class**, replace what Eclipse generated below the `package lesson18;` line with the classes, save (⌘S) and run `TheaterDemo` (right-click in the editor ▸ **Run As ▸ Java Application**).

**Step 1 — the subsystem (4 classes, each with 2–3 small methods).**

```java
class Amplifier {
    void on() { System.out.println("amp on"); }
    void setVolume(int v) { System.out.println("vol " + v); }
}
class DvdPlayer {
    void play(String title) { System.out.println("play " + title); }
    void stop() { System.out.println("stop"); }
}
class Projector {
    void on() { System.out.println("projector on"); }
    void wideMode() { System.out.println("16:9"); }
    void off() { System.out.println("projector off"); }
}
class Lights {
    void dim(int pct) { System.out.println("lights " + pct + "%"); }
}
```

**Step 2 — feel the pain without a facade.** Write this `main` and run it:

```java
public class TheaterDemo {
    public static void main(String[] args) {
        Lights lights = new Lights();
        Projector projector = new Projector();
        Amplifier amp = new Amplifier();
        DvdPlayer dvd = new DvdPlayer();

        lights.dim(10);
        projector.on();
        projector.wideMode();
        amp.on();
        amp.setVolume(5);
        dvd.play("Dune");
    }
}
```

Six lines the *client* must remember and keep in the right order. If the amp must be on before the projector, every client must learn that.

**Step 3 — the facade.** Add:

```java
class TheaterFacade {
    private final Lights lights = new Lights();
    private final Projector projector = new Projector();
    private final Amplifier amp = new Amplifier();
    private final DvdPlayer dvd = new DvdPlayer();

    void watchMovie(String title) {             // one client goal = the whole choreography
        lights.dim(10);
        projector.on();
        projector.wideMode();
        amp.on();
        amp.setVolume(5);
        dvd.play(title);
    }

    void endMovie() {
        dvd.stop();
        projector.off();
        lights.dim(100);
    }
}
```

And replace `main`'s body with:

```java
TheaterFacade theater = new TheaterFacade();
theater.watchMovie("Dune");
```

Run it — identical output, but now the **client is two lines** and knows **no** subsystem class. Add a `pauseMovie()` goal: the client change is one line and the choreography stays in one place.

**Step 4 — test the god-facade smell.** Someone asks for `getAmpVolume()`, `getProjectorFocus()`, `listDvdChapters()`. Write down (in a comment or notes) which ones are **client goals** worth adding and which are just **getters leaking the subsystem** — the second kind belongs to subsystem users or a second, narrow facade, not this one.

**Step 5 — find the course's facade.** In `ISGC08-examples/example_MVC_Skier_GUI` (the View side), find the class that the rest of the app calls and the 2–3 classes behind it; write them in `notes/ch18-example.md` (a short choreography it performs too).

## Exercise — build it yourself

A **computer start-up** facade — class `ComputerFacadeDemo` in package `lesson18`.

1. Subsystem classes: `Cpu { void freeze(); void jump(long pos); void execute(); }`, `Memory { void load(long pos, byte[] data); }`, `HardDrive { byte[] read(long sector, int size); }` — just `println` inside each.
2. `ComputerFacade.start()`: `cpu.freeze(); memory.load(0, disk.read(0, 1024)); cpu.jump(0); cpu.execute();`. `shutdown()`: a second short sequence.
3. `Computer` (the client) has only `boot()` calling `facade.start()` — **no subsystem names** in the client.
4. Run it; paste the output in `notes/ch18-notes.md`.
5. Draw the class diagram in `diagrams/computer-facade.puml` from this skeleton (add the remaining subsystem classes and arrows):

![Class diagram — Facade (2)](../diagrams/lesson-18-facade-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class Computer
class ComputerFacade {
  + start() : void
  + shutdown() : void
}
class Cpu {
  + freeze() : void
  + jump(pos : long) : void
  + execute() : void
}
class Memory {
  + load(pos : long, data : byte[]) : void
}
class HardDrive {
  + read(sector : long, size : int) : byte[]
}
Computer --> ComputerFacade : facade >
ComputerFacade --> Cpu
ComputerFacade --> Memory
ComputerFacade --> HardDrive
@enduml
```

</details>

6. Render and embed with caption `*Design · class diagram · computer facade*`.
7. Read the **View** part of `Example_MVC_Skier_GUI` (course `ISGC08-examples`): name the facade class, 2–3 classes behind it, one multi-step choreography it does, and its client → `notes/ch18-example.md`.
8. Fill the **Facade** row of `notes/pattern-worksheet.md` (problem, why naive fails, intent, participants, collaborations, 2 benefits, 2 liabilities, when NOT).

**Rules:** the client never names a subsystem class. Facade methods are goals, not getters. No arrow from any subsystem class to the facade.

## Solution — compare after you finish

```java
class Cpu {
    void freeze() { System.out.println("cpu freeze"); }
    void jump(long pos) { System.out.println("cpu jump " + pos); }
    void execute() { System.out.println("cpu execute"); }
}
class Memory {
    void load(long pos, byte[] data) { System.out.println("memory load " + data.length + " bytes at " + pos); }
}
class HardDrive {
    byte[] read(long sector, int size) { System.out.println("disk read " + size + " bytes"); return new byte[size]; }
}

class ComputerFacade {
    private final Cpu cpu = new Cpu();
    private final Memory memory = new Memory();
    private final HardDrive disk = new HardDrive();

    void start() {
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

public class ComputerFacadeDemo {
    public static void main(String[] args) { new Computer().boot(); }
}
```

**Why it works:**

- **`start()` is the choreography** — three subsystem objects called in a fixed order; the client says only "start".
- **`Computer` names no subsystem class** — swap `HardDrive` for an SSD class and `Computer` is unchanged.
- **Goal names keep the Facade from bloating**: `start()`/`shutdown()` are what the client wants. `getAmpVolume()` would re-export the subsystem; a different audience gets a different, narrow facade (or direct access, which GoF allows).
- **The diagram has no back-arrows** — structurally, the subsystem doesn't know the facade exists.

## Check yourself

1. Adapter or Facade: "the client needs to call `Stockroom.checkOut` but the method is `Inventory.reserve`" vs "the client needs to print an invoice and that takes five classes"?
2. Name two habits that stop a Facade becoming a god class.

**Key:** 1. Adapter (one class, mismatched interface) vs Facade (many classes, simplify). 2. Name methods for client goals not subsystem getters; and add a second narrow facade when a new audience appears instead of widening the first.

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Write a goal-named doorway in front of a subsystem that clients use instead of internals.
- State Facade's benefits and liabilities, and keep it from becoming a god class.
- Find the facade in the course's `Example_MVC_Skier_GUI`.
- Tell Facade apart from Adapter, Mediator, Proxy and Decorator.

**Next:** `lessons/19-chain-of-responsibility.md` — pass a request down a chain until someone handles it.
