# 02 — OO theory, the Java way

**Goal:** Understand the object-oriented words — class, object, encapsulation, inheritance, composition, polymorphism — by typing tiny Java programs in Eclipse that each add **one** word.

**Before this:** `lessons/01-setup-and-first-diagram.md` — you have a working diagrams folder and repo.

> **Never written Java?** Good — this lesson starts with a 5-line program. No Java knowledge is assumed. Every step is typed, saved and run before the next one.

**Time:** 45–60 min (most of it typing and running, not reading).

---

> **Start in 2 minutes:** Open Eclipse (workspace `~/eclipse-workspace`). In Step 1 you'll make the project `playground`, the package `lesson02` and the class `Hello` — the exact clicks are in [eclipse-basics.md](../eclipse-basics.md) §0–4.

## The idea

Read this once, then learn it by typing. Each word below has its own tiny program in "Type it".

| Word | In one sentence |
|---|---|
| **class** | a recipe |
| **object** | one actual thing made from the recipe with `new` |
| **field** | a variable that lives inside each object (the object's own memory) |
| **method** | something the object can do |
| **encapsulation** | fields are `private`; outside code uses your methods |
| **inheritance** | `class Dog extends Animal` — a Dog **is an** Animal |
| **composition** | `class Car { private Engine engine; }` — a Car **has an** Engine |
| **polymorphism** | the object's real class decides which method runs |

The one sentence the whole course rests on:

```java
Animal a = new Dog("Rex");   // variable type Animal, object is a Dog
a.speak();                   // which speak() runs? Dog's! not Animal's
```

The variable's type is the **static type** (`Animal`) — it only decides that the line *compiles*. The object's real class is the **dynamic type** (`Dog`) — it decides which method *runs*. That is **polymorphism** ("many shapes"): one loop can tell a whole row of different animals to speak, without ever asking "are you a dog or a cat?".

**Composition vs inheritance** (we'll only type it, not belabour it): instead of `class Car extends Engine` ("a car *is an* engine" — false), write `class Car { private Engine engine; }` ("a car *has an* engine" — true). You can swap the engine, and `Car` doesn't inherit all of `Engine`'s methods. Use inheritance only when "is-a" is really true.

*(`abstract` classes and interfaces are lesson 06 — not needed today.)*

## Type it — six tiny steps

How every step works in Eclipse: in the left panel (**Package Explorer**) right-click the package `lesson02` ▸ **New ▸ Class** ▸ type the name ▸ **Finish**. Eclipse opens the file with a first line `package lesson02;` — **keep that line**, delete the generated class skeleton, and paste the code from the lesson below it. Save (**⌘S**), then **right-click inside the editor ▸ Run As ▸ Java Application**. Output appears in the **Console** tab at the bottom. That's the whole loop — no terminal, no separate compiling.

*(First class? The clicks are spelled out in [eclipse-basics.md](../eclipse-basics.md) §2–4.)*

**Step 1 — the smallest Java program there is.**

First, once: **File ▸ New ▸ Java Project** ▸ name `playground` ▸ untick "Create module-info.java" ▸ **Finish**. Then right-click `src` ▸ **New ▸ Package** ▸ `lesson02`. Then right-click `lesson02` ▸ **New ▸ Class** ▸ Name `Hello` ▸ **Finish**. Paste:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello from Java");
    }
}
```

Run it: right-click in the editor ▸ **Run As ▸ Java Application**.

*You should see* in the Console:

```
Hello from Java
```

Three copy-me rules:

- Eclipse wrote `package lesson02;` at the top. Leave it — every lesson has its own package (`lesson06`, `lesson08`, …) so classes from different lessons can't collide. Lesson 07 explains packages properly.
- The **file name matches the class name** (`Hello.java` holds `public class Hello`) — Eclipse names the file for you when you create the class.
- `main` is where the program starts. Ignore `static` for now — every program has that line.

**Step 2 — a class with a field and a method.** Right-click package `lesson02` ▸ New ▸ Class ▸ Name `Dog`. Paste:

```java
public class Dog {
    String name = "Rex";                         // field: this object's own memory

    void speak() {                               // method: something it can do
        System.out.println(name + ": woof");
    }

    public static void main(String[] args) {
        Dog d = new Dog();                       // make one object from the class
        d.speak();                               // ask it to speak
    }
}
```

Run `Dog` (right-click in the editor ▸ Run As ▸ Java Application — *the class in the editor*, because this project now has two classes with `main`).

*You should see:* `Rex: woof`.

`Dog` is the recipe. `new Dog()` makes one actual dog. `d.speak()` calls its method. The dot means "ask this object".

**Step 3 — two objects each have their own fields.** Open `Dog.java` (double-click it in Package Explorer) and replace the class body below the `package lesson02;` line with:

```java
public class Dog {
    String name;                                 // no value yet

    void speak() {
        System.out.println(name + ": woof");
    }

    public static void main(String[] args) {
        Dog a = new Dog();
        a.name = "Rex";
        Dog b = new Dog();
        b.name = "Fido";
        a.speak();
        b.speak();
    }
}
```

Save, run `Dog`.

*You should see:*

```
Rex: woof
Fido: woof
```

Two objects, two names. A field belongs to the **object**, not to the class.

**Step 4 — encapsulation: `private` + constructor.** Replace `Dog.java` again:

```java
public class Dog {
    private String name;                         // nobody outside may touch it now

    Dog(String name) {                           // constructor: runs on new Dog("Rex")
        this.name = name;                        // this.name = the field, name = the parameter
    }

    String name() { return name; }               // the only way to read it

    void speak() {
        System.out.println(name + ": woof");
    }

    public static void main(String[] args) {
        Dog a = new Dog("Rex");
        a.speak();
        System.out.println(a.name());            // Rex
    }
}
```

Save, run `Dog`.

*You should see:*

```
Rex: woof
Rex
```

**Step 5 — inheritance + polymorphism.** Now `Dog` gets promoted to a real pet family. Create three new classes in package `lesson02` and edit `Dog.java`:

1. New class `Animal`:

```java
public class Animal {
    private String name;
    Animal(String name) { this.name = name; }
    String name() { return name; }
    void speak() { System.out.println(name() + " makes a sound"); }
}
```

2. New class `Cat`:

```java
public class Cat extends Animal {
    Cat(String name) { super(name); }
    @Override void speak() { System.out.println(name() + ": meow"); }
}
```

3. Open `Dog.java` and replace everything below the `package lesson02;` line with (its `main` moves to `AnimalDemo` next, and `Dog` gains `extends Animal`):

```java
public class Dog extends Animal {              // Dog IS an Animal
    Dog(String name) { super(name); }          // super(name) = run Animal's constructor
    @Override void speak() { System.out.println(name() + ": woof"); }
}
```

4. New class `AnimalDemo`:

```java
public class AnimalDemo {
    public static void main(String[] args) {
        Animal a = new Dog("Rex");               // variable type Animal, object is a Dog
        a.speak();                               // which speak() runs? Dog's!
    }
}
```

Run `AnimalDemo`.

*You should see:* `Rex: woof`.

Read the two lines in `main` again, slowly:

- The variable is declared `Animal` → the compiler only lets you call things `Animal` has (`speak()`, `name()`).
- The object inside is a `Dog` → **`Dog`'s `speak()` is what runs.**

The object's real class decides. That's polymorphism.

**Now try to break it:** in `AnimalDemo`, add the line `a.name = "Bosse";` just before `a.speak()`. Eclipse underlines `name` in red — hover it (or open the **Problems** tab): `The field Animal.name is not visible`. That's the point: `AnimalDemo` lives *outside* `Animal`, so it can't touch the `private` field — outside code goes through the methods the class offers (`name()`, `speak()`). Delete the broken line again.

**Step 6 — polymorphism in a loop.** Replace `AnimalDemo.java` with:

```java
public class AnimalDemo {
    public static void main(String[] args) {
        Animal[] all = { new Dog("Fido"), new Cat("Misse") };
        for (Animal x : all) {
            x.speak();                           // one line, no if, no instanceof
        }
    }
}
```

Run `AnimalDemo`.

*You should see:*

```
Fido: woof
Misse: meow
```

The loop only knows `Animal` — it has never heard of `Cat`.

**Now change one thing:** create a new class `Snake` and add `new Snake("Kaa")` to the array in `AnimalDemo`:

```java
public class Snake extends Animal {
    Snake(String name) { super(name); }
    @Override void speak() { System.out.println(name() + ": hiss"); }
}
```

Notice you did **not** touch the loop. That's polymorphism: the loop never learned the name `Snake`.

## Exercise — build it yourself

A tiny bank: one base class and two subclasses. Create a new class `AccountDemo` in package `lesson02` with this starter — the first class is written for you, fill in the rest.

```java
class Account {
    private long balance;                        // cents
    Account(long opening) { this.balance = opening; }
    long balance() { return balance; }
    void deposit(long cents) { balance += cents; }
    String kind() { return "account"; }
}

// 1. TODO: class SavingsAccount extends Account
//    - constructor: SavingsAccount(long opening) { super(opening); }
//    - addInterest(): deposit(balance() * 2 / 100);
//    - kind() returns "savings"

// 2. TODO: class CheckingAccount extends Account
//    - constructor: CheckingAccount(long opening) { super(opening); }
//    - kind() returns "checking"

public class AccountDemo {
    public static void main(String[] args) {
        // 3. TODO: make a savings account and add interest:
        //    SavingsAccount s = new SavingsAccount(10_000);
        //    s.addInterest();
        // 4. TODO: put s and a new CheckingAccount(5_000) in an Account[] array,
        //    loop over it and print  a.kind() + ": " + a.balance() + " cents"
    }
}
```

5. Run `AccountDemo` (right-click in the editor ▸ Run As ▸ Java Application). *You should see:*

   ```
   savings: 10200 cents
   checking: 5000 cents
   ```

6. Draw a class diagram of your hierarchy in `diagrams/account-class.puml`: `Account` box (with its field and methods), the two subclass boxes, and inheritance arrows. Start from this skeleton and fill in the blanks:

![Class diagram — OO theory, the Java way (1)](../diagrams/lesson-02-oo-theory-the-java-way-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class Account {
  - balance : long
  + balance() : long
  + deposit(cents : long) : void
  + kind() : String
}
class SavingsAccount
class CheckingAccount
Account <|-- SavingsAccount
Account <|-- CheckingAccount
@enduml
```

</details>

7. Render it: open the `.puml` in SproutStudio ▸ menu ▸ **Export ▸ SVG** (it writes `account-class.svg` next to the `.puml`), and embed it in your README with a caption:
   `*Analysis · class diagram · accounts*`.

**Rules:** `balance` is `private`. No `if` checking the account type. The two `<|--` arrows stay in the diagram.

## Solution — compare after you finish

```java
class SavingsAccount extends Account {
    SavingsAccount(long opening) { super(opening); }
    void addInterest() { deposit(balance() * 2 / 100); }
    String kind() { return "savings"; }
}

class CheckingAccount extends Account {
    CheckingAccount(long opening) { super(opening); }
    String kind() { return "checking"; }
}

public class AccountDemo {
    public static void main(String[] args) {
        SavingsAccount s = new SavingsAccount(10_000);
        s.addInterest();
        Account[] accounts = { s, new CheckingAccount(5_000) };
        for (Account a : accounts) {
            System.out.println(a.kind() + ": " + a.balance() + " cents");
        }
    }
}
```

**Why it works:**

- **`super(opening)`** runs `Account`'s constructor, so the private `balance` gets set by the class that owns it. The subclass never touches the field directly — it uses `deposit(...)` and `balance()`.
- **`for (Account a : accounts)`** — the loop only calls `kind()` and `balance()`, which exist on `Account`. The object's real class runs its own `kind()`: `"savings"` or `"checking"`.
- **`Account <|-- SavingsAccount`** is the inheritance arrow: solid line, hollow triangle pointing at the parent (the class being extended).

## Check yourself

1. `Animal a = new Dog("Rex");` — which type decides what `a.speak()` does?
2. Why is `class Car { private Engine engine; }` often safer than `class Car extends Engine`?
3. What does `private` stop, and what is the way back in?

**Key:** 1. The object's real class, `Dog` (dynamic type) — `Animal` only decides that the line compiles. 2. Composition ("has-a") lets you swap the engine and does not make a car inherit all of `Engine`'s methods; inheritance is for a real "is-a". 3. `private` stops outside code from reading or changing the field; the way in is a constructor or a method (e.g. `new Dog("Rex")`, `deposit(...)`).

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Create a class in Eclipse and run it (right-click ▸ Run As ▸ Java Application); read errors from the red underlines/Problems tab.
- Explain class vs object, field, method, encapsulation, inheritance, composition and polymorphism with a Java example.
- Predict which `speak()` runs, using "the object's real class decides".
- Read an inheritance class diagram (`<|--`) and draw one.
- Explain why composition is often safer than inheritance.

**Next:** `lessons/03-use-cases-and-writing-the-problem.md` — draw your first use-case diagram, one line at a time.
