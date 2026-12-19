# 02 — OO theory, the Java way

**Goal:** Understand the object-oriented words — class, object, encapsulation, inheritance, composition, polymorphism — by typing a small Java program and watching it run.

**Before this:** `lessons/01-setup-and-first-diagram.md` — you have a working diagrams folder and repo.

> Arrays feel shaky? Two minutes: [java-primer.md](../java-primer.md) §1.

**Time:** 45–60 min.

---

> **Start in 2 minutes:** Make the folder this lesson's Java goes in: `mkdir -p "$D/playground"` — then open `playground/AnimalDemo.java` (create it if needed) and be ready to type.

## The idea

You know basic Java. Here are the object-oriented words explained slowly, with the Java you already know.

**Class and object.** A **class** is a description — a recipe. An **object** is one actual thing made from that recipe. `class Dog { … }` is the recipe; `new Dog("Rex")` makes one actual dog, with its own name. `new` is the verb that makes an object.

**Field and method.** A **field** is a variable that lives inside each object (the object's memory). A **method** is something the object can do. `Dog` has a field `name` and a method `speak()`.

**Encapsulation.** Mark fields **`private`** so only the class's own methods can change them. Anyone outside uses the methods you offer. That way an object protects its own rules. `private String name;` means "you can't read this directly, use the method".

**Inheritance.** `class Dog extends Animal` means: *a Dog is a kind of Animal*. The Dog gets everything Animal has, plus its own extras. You use it when "is-a" is really true. Here is the **slow version** of the most important thing in this course:

```java
Animal a = new Dog("Rex");   // a variable of type Animal holds a Dog object
a.speak();                   // which speak() runs? Dog's! not Animal's
```

Read that again. The variable is declared as `Animal` (**static type**), but the object inside it is really a `Dog` (**dynamic type**). When you call a method, **the object's real class decides which method runs.** That is **polymorphism** — "many shapes". It means you can tell a whole list of different animals to speak, in one line, without asking "are you a dog or a cat?".

**Composition.** Instead of `class Car extends Engine`, write `class Car { private Engine engine; }` — a car *has* an engine. "Has-a" is often safer than "is-a": you can swap the engine, and changing `Engine` doesn't break `Car`.

**Abstract.** A method can be declared without a body: `abstract void speak();` in an `abstract class Animal`. Each subclass must write it. You can't create `new Animal()` — you create the subclasses.

That's the whole vocabulary. Everything later in the course builds on the sentence "the object's real class decides which method runs".

## Type it

Create `playground/AnimalDemo.java` (make the folder if it's missing: `mkdir -p "$D/playground"`).

```java
public class AnimalDemo {

    static abstract class Animal {
        private final String name;                 // private field: each animal remembers its own name
        Animal(String name) { this.name = name; }
        String name() { return name; }             // method to read it
        abstract void speak();                     // no body: each subclass must write speak()
    }

    static class Dog extends Animal {              // Dog IS an Animal
        Dog(String n) { super(n); }                // super(n) = run Animal's constructor
        void speak() { System.out.println(name() + ": woof"); }
    }

    static class Cat extends Animal {
        Cat(String n) { super(n); }
        void speak() { System.out.println(name() + ": meow"); }
    }

    public static void main(String[] args) {
        Animal a = new Dog("Rex");                 // static type Animal, dynamic type Dog
        a.speak();                                  // prints "Rex: woof" — the object decides!

        Animal[] all = { new Dog("Fido"), new Cat("Misse") };
        for (Animal x : all) {
            x.speak();                              // one line, no if, no instanceof
        }
    }
}
```

Run it:

```bash
D="$HOME/Documents/Skola/ISGC08 java och UML"
cd "$D"
javac -d out playground/AnimalDemo.java
java -cp out AnimalDemo
```

*You should see:*

```
Rex: woof
Fido: woof
Misse: meow
```

**Now change one thing:** add a third class `Snake extends Animal` whose `speak()` prints `"hiss"`, and add `new Snake("Kaa")` to the array. Notice you did **not** change the loop. That's polymorphism: the loop never learned the name `Snake`.

## Exercise — build it yourself

Build a tiny bank example: one abstract class and two subclasses. The first lines are written for you — fill in the rest.

```java
public class AccountDemo {

    static abstract class Account {
        private long balance;                                    // cents
        Account(long opening) { this.balance = opening; }
        long balance() { return balance; }
        void deposit(long cents) { balance += cents; }
        protected void addToBalance(long cents) { balance += cents; }
        abstract String kind();                                  // "savings" or "checking"
    }

    // 1. TODO: class SavingsAccount extends Account
    //    - constructor takes opening, calls super(opening)
    //    - method addInterest(): adds 2% of balance (use addToBalance(...))
    //    - kind() returns "savings"

    // 2. TODO: class CheckingAccount extends Account
    //    - constructor takes opening, calls super(opening)
    //    - kind() returns "checking"

    public static void main(String[] args) {
        SavingsAccount s = new SavingsAccount(10_000);
        s.addInterest();
        // 3. TODO: make an array with s and a new CheckingAccount(5_000):
        //    Account[] accounts = { s, new CheckingAccount(5_000) };
        // 4. TODO: loop over it with  for (Account a : accounts)
        //    and print  a.kind() + ": " + a.balance() + " cents"
    }
}
```

5. Run it. *You should see* `savings: 10200 cents` and `checking: 5000 cents`.
6. Draw a class diagram of your hierarchy in `diagrams/account-class.puml`: `Account` box (with its field and methods), the two subclass boxes, and inheritance arrows. Start from this skeleton and fill in the blanks:

![Class diagram — OO theory, the Java way (1)](../diagrams/lesson-02-oo-theory-the-java-way-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
abstract class Account {
  - balance : long
  + balance() : long
  + deposit(cents : long) : void
  {abstract} + kind() : String
}
class SavingsAccount
class CheckingAccount
Account <|-- SavingsAccount
Account <|-- CheckingAccount
@enduml
```

</details>

7. Render it (`java -jar ~/tools/plantuml.jar -tsvg "$D/diagrams/account-class.puml"`) and embed it in your README with a caption:
   `*Analysis · class diagram · accounts*`.

**Rules:** `balance` is `private`. No `if` checking the account type. The two `<|--` arrows stay in the diagram.

## Solution — compare after you finish

```java
    static class SavingsAccount extends Account {
        SavingsAccount(long opening) { super(opening); }
        void addInterest() { addToBalance(balance() * 2 / 100); }
        String kind() { return "savings"; }
    }

    static class CheckingAccount extends Account {
        CheckingAccount(long opening) { super(opening); }
        String kind() { return "checking"; }
    }

    public static void main(String[] args) {
        SavingsAccount s = new SavingsAccount(10_000);
        s.addInterest();
        Account[] accounts = { s, new CheckingAccount(5_000) };
        for (Account a : accounts) {
            System.out.println(a.kind() + ": " + a.balance() + " cents");
        }
    }
```

**Why it works:**

- **`private balance` + protected `addToBalance`** lets the subclass add interest without opening the field to everyone.
- **`for (Account a : accounts)`** — the loop asks for `kind()` and `balance()`, which exist on `Account`, so it works for any account kind. The object's real class runs its own `kind()`.
- **`Account <|-- SavingsAccount`** is the inheritance arrow: solid line, hollow triangle pointing at the parent (the class being extended).

## Check yourself

1. `Animal a = new Dog("Rex");` — which type decides what `a.speak()` does?
2. Why is `class Car { private Engine engine; }` often safer than `class Car extends Engine`?

**Key:** 1. The object's real class, `Dog` (dynamic type) — `Animal` only decides that the line compiles. 2. Composition ("has-a") lets you swap the engine and does not make a car inherit all of `Engine`'s methods; inheritance is for a real "is-a".

## You can now…

*If you can't say one of these out loud without notes, go back to the section named in it.*

- Explain class vs object, field, method, encapsulation, inheritance, composition and polymorphism with a Java example.
- Predict which `speak()` runs, using "the object's real class decides".
- Read an inheritance class diagram (`<|--`) and draw one.
- Explain why composition is often safer than inheritance.

**Next:** `lessons/03-use-cases-and-writing-the-problem.md` — draw your first use-case diagram, one line at a time.
