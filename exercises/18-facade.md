# 18 — Extra exercises

**Allowed concepts:** lessons 00–18 — Facade (intent, 2 participants, goal-named methods, god-class avoidance), Adapter vs Facade vs Mediator vs Proxy vs Decorator, class/sequence diagrams.

## Exercise 1 — Facade for a battery charger start-up

**Goal:** One goal method hides four subsystem classes.

**Build:**
In Eclipse, put this class in package `ex18` of your `playground` project (right-click `ex18` ▸ New ▸ Class; run with Run As ▸ Java Application).

1. Create class `ChargerFacadeDemo` in package `ex18`: subsystems `PowerSupply` (`enable()`), `Controller` (`setVoltage(double)`, `setCurrent(double)`), `Charger` (`startCharge()`, `stopCharge()`).
2. `ChargerFacade.charge(double volts, double amps)` — enables supply, sets voltage/current, starts charge.
3. `ChargerFacade.stop()` — stops charge, disables supply.
4. A `Driver` client calls only `charge`/`stop`; assert by code (no import of subsystems).
5. Draw the class diagram with dependency arrows and **no** arrows from subsystems to the facade; render + caption.

**Rules:** no subsystem class named in the client; methods are goals, not getters.

## Exercise 2 — Purpose classification

**Goal:** Six scenarios; pick the pattern that fits.

**Build:** classify each and give 1-line why: (a) 5 classes need to be used as one step "export report"; (b) a legacy `FaxApi.send(fax)` must satisfy `Notifier.notify(msg)`; (c) colleagues in a chat room should not talk to each other directly; (d) an image class should be loaded only when drawn, same interface; (e) a class with 20 methods should be usable via one simple call for "buy" only; (f) a class adds scrolling behaviour around a `JPanel` while keeping `JPanel`'s interface.

**Rules:** answer with Facade / Adapter / Mediator / Proxy / Decorator; one sentence each.

## Exercise 3 — Avoid the god facade

**Goal:** Decide where a new method belongs.

**Build:**
1. Your Facade has 8 goal-named methods. Product owner asks: get the current element count, get each element's current colour, get the file format version, rename the current drawing, add an undo step, and get whether the user has unsaved changes.
2. For each: keep in the Facade, expose via a second optional/read-only facade, or don't expose anything? State the rule you use (audience + goal names).
3. Draw the two-facade variant if you split (main Facade + `ReadOnlyInfo` or similar).

**Rules:** table in `notes/ex18-god-facade.md`; no method added "because it exists on the subsystem".

## Solutions

### Exercise 1

```java
class PowerSupply { void enable() { System.out.println("supply on"); } void disable() { System.out.println("supply off"); } }
class ChargerSoft { void setVoltage(double v) { System.out.println("voltage " + v); } void setCurrent(double a) { System.out.println("current " + a); } }
class ChargerHw { void startCharge() { System.out.println("charge started"); } void stopCharge() { System.out.println("charge stopped"); } }

class ChargerFacade {
    private final PowerSupply supply = new PowerSupply();
    private final ChargerSoft soft = new ChargerSoft();
    private final ChargerHw hw = new ChargerHw();

    void charge(double volts, double amps) {
        supply.enable();
        soft.setVoltage(volts);
        soft.setCurrent(amps);
        hw.startCharge();
    }
    void stop() {
        hw.stopCharge();
        supply.disable();
    }
}

public class ChargerFacadeDemo {
    public static void main(String[] args) {
        new ChargerFacade().charge(14.4, 3.0);
    }
}
```

**Why it works:** the client knows one class and two goals. The choreography lives in the facade and can change (add a pre-charge step) without touching the driver. The subsystems don't refer to the facade — the diagram's missing back-arrows show that.

### Exercise 2

| | Pattern | Why |
|---|---|---|
| a | Facade | many classes behind one simple goal |
| b | Adapter | one class's mismatched interface converted |
| c | Mediator | peers communicate through an intermediary instead of each other |
| d | Proxy | same interface, controls access (lazy load) |
| e | Facade | one simplified interface over many methods (narrow audience) |
| f | Decorator | same interface, adds behaviour around one object |

**Why it works:** the two discriminated pairs: Facade vs Adapter = many/simplify vs one/convert; Decorator/Proxy vs Facade = same interface/add or access vs many/simplify.

### Exercise 3

| Request | Where | Rule |
|---|---|---|
| element count | read-only facade (optional) | useful to UI/status — "should I enable delete?" is a Controller question, not a Facade getter |
| element colours | not via Facade | a dump of internals — UI should not need each element |
| file format version | not via Facade | persistence internal |
| rename drawing | main Facade (goal) | client goal |
| add undo step | main Facade (goal) or not modelled | decision: client goal if the spec requires undo; otherwise YAGNI |
| unsaved changes | main Facade (`hasUnsavedChanges()`) | a client goal the app genuinely needs on Exit |

**Why it works:** the rule is **audience + goal**. The main Facade serves the controller with goal-named methods; clients that genuinely need extra low-level info get a second, narrow Facade (or can reach the subsystem directly, per GoF). Adding methods because they exist on subsystem classes is how a Facade becomes a god class.
