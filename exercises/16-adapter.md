# 16 — Extra exercises

**Allowed concepts:** lessons 00–16 — Adapter (Target/Adaptee/Adapter/Client, object adapter, semantic translation), class diagrams, plus Adapter vs Facade/Decorator/Proxy distinctions.

## Exercise 1 — Three adapters for one legacy API

**Goal:** Wrap a temperature sensor that speaks Fahrenheit and integers.

**Build:**
In Eclipse, put this class in package `ex16` of your `playground` project (right-click `ex16` ▸ New ▸ Class; run with Run As ▸ Java Application).

1. Create class `SensorAdapter` in package `ex16`: Adaptee `class OldThermometer { int readingFahrenheitTenths() }` (−40°F = −400 tenths).
2. Target `interface Sensor { double celsius(); }`.
3. Adapter `ThermometerAdapter implements Sensor`: convert tenths-of-F → °C: `(tenths / 10.0 - 32) * 5 / 9`.
4. Test: an adaptee that returns `2120` (212°F) → `100.0 °C`; `320` → `0.0`; `-400` → `-40.0`.
5. Draw the class diagram (4 roles) and write 2 lines: what breaks if the thermometer's class is replaced by a new jar with `getKelvin()`?

**Rules:** Client never imports `OldThermometer`; conversion in one method with a comment.

## Exercise 2 — Adapter or Decorator?

**Goal:** Classify six wrapper requests.

**Build:** Name Adapter / Decorator / Facade / Proxy / none and the discriminator in 3 words:
(a) `OldPrinter.print(String)` must satisfy `DocSink.submit(Doc)`;
(b) a `TimestampingLogger` wraps a `Logger` and adds a timestamp to each `log`, same interface;
(c) five invoice classes behind `InvoicePrinter.printInvoice(order)`;
(d) a `LazyImage` implements `Image` and loads the file on first `draw`;
(e) `new BufferedReader(new InputStreamReader(in))` — which is which?
(f) a class that renames `getUser()` to `findUser()` and changes nothing else.

**Rules:** one-line answers in `notes/ex16-classify.md`.

## Exercise 3 — Convert a value object through an adapter

**Goal:** An adapter that translates types, not just names.

**Build:**
1. Adaptee: `LegacyMoney { long cents(); String currency(); }` with `LegacyMoney convert(LegacyMoney from, String toCurrency)` using a fixed rate table.
2. Target: `interface Money { long cents(); String currency(); Money to(String currency); }`.
3. Adapter `MoneyAdapter implements Money`: delegates `cents()`, `currency()`, and `to` calls `legacy.convert(...)`, wrapping the returned `LegacyMoney` in a new `MoneyAdapter`.
4. Test: `EUR` 1000 cents → `SEK`, back to `EUR` — print both.
5. Write 1 line: why returning the `LegacyMoney` directly would break the Target contract.

**Rules:** every method of `Money` present; adapter returns `Money`, never `LegacyMoney`.

## Solutions

### Exercise 1

```java
interface Sensor { double celsius(); }

class OldThermometer {
    int readingFahrenheitTenths() { return 2120; }
}

class ThermometerAdapter implements Sensor {
    private final OldThermometer old;
    ThermometerAdapter(OldThermometer old) { this.old = old; }
    @Override public double celsius() {
        double f = old.readingFahrenheitTenths() / 10.0;   // tenths → degrees F
        return (f - 32) * 5 / 9;                           // F → C
    }
}

public class SensorAdapter {
    public static void main(String[] args) {
        Sensor s = new ThermometerAdapter(new OldThermometer());
        System.out.println(s.celsius());   // 100.0
    }
}
```

**Why it works:** the client depends on `Sensor`; the adapter holds the only `OldThermometer` reference. Both conversions are in the adapter — if it only renamed the method and returned `int` as if it were °C, a "reasonable-looking" number would be wrong. Swapping the jar means writing one new adapter (or editing this one), nothing else.

### Exercise 2

| | Answer | Discriminator |
|---|---|---|
| a | Adapter | converts one mismatched interface (`submit` ~ `print`) |
| b | Decorator | same interface, adds behaviour |
| c | Facade | simplifies many classes behind one |
| d | Proxy | same interface, controls access (lazy load) |
| e | `InputStreamReader` = Adapter (byte→char interface); `BufferedReader` = Decorator (adds buffering behind the same `Reader`) | interface conversion vs behaviour added |
| f | **none** (or a trivial Adapter) | if it genuinely adapts a different interface it's an Adapter; naming-only wrapper with no semantic change is just renaming — avoid it |

**Why it works:** the one question is "does the interface change (Adapter) or stay the same while behaviour is added/controlled (Decorator/Proxy)?"; Facade is for many classes, not one.

### Exercise 3

```java
interface Money { long cents(); String currency(); Money to(String currency); }

class LegacyMoney {
    private final long cents; private final String currency;
    LegacyMoney(long cents, String currency) { this.cents = cents; this.currency = currency; }
    long cents() { return cents; }
    String currency() { return currency; }
    LegacyMoney convert(LegacyMoney from, String to) {
        if (from.currency().equals(to)) return from;
        long rate = from.currency().equals("EUR") && to.equals("SEK") ? 1120 : 1;
        return new LegacyMoney(from.cents() * rate / 1000, to);
    }
}

class MoneyAdapter implements Money {
    private final LegacyMoney m;
    MoneyAdapter(LegacyMoney m) { this.m = m; }
    public long cents() { return m.cents(); }
    public String currency() { return m.currency(); }
    public Money to(String currency) {
        return new MoneyAdapter(m.convert(m, currency));   // re-wrap so the Target type is honoured
    }
}
```

**Why it works:** `Money.to` is declared to return `Money`, so the adapter must wrap the legacy result on the way out. Returning the `LegacyMoney` would leak an Adaptee type through the Target — clients would then depend on the legacy class, defeating the whole point.
