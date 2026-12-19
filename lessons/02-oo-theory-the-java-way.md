# 02 — OO theory, the Java way

**Goal:** Explain class, object, encapsulation, inheritance, composition, polymorphism and abstraction — and show each in a small Java program.

**Before this:** `lessons/01-setup-and-first-diagram.md` — you can render a diagram and push a repo.

**Time:** 45–60 min.

---

## The idea

A **class** is a blueprint: fields (state) plus methods (behaviour). An **object** is one instance of it, with its own state. A variable that refers to an object holds its address, and `null` means "no object".

**Encapsulation** means the object keeps its state `private` and offers methods for the outside to use. The object protects its own rules. In Java the visibilities are `private` (only this class), package-private (same package, no keyword), `protected` (subclasses) and `public` (everyone).

**Inheritance** (`class Dog extends Animal`) shares code between "is-a" classes. It also **couples** the subclass to the superclass: change the parent, and children can break. **Composition** (`class Car { private Engine engine; }`) is "has-a": the car holds an engine and can swap it. *Favour composition over inheritance* — that's GoF's advice and it will come back in every pattern.

**Polymorphism** is the thing that makes design patterns possible. When you call a method through a supertype reference, **the object's real class decides which method runs.** The *static* type (what the variable is declared as) decides what compiles; the *dynamic* type (what the object actually is) decides what runs:

```java
Animal a = new Dog();   // static type Animal, dynamic type Dog
a.speak();              // runs Dog's speak(), not Animal's
```

**Abstraction** means naming the role, not the detail: an `abstract class Animal` can declare `abstract void speak();` and leave the implementation to each subclass.

## Type it

Create `AnimalDemo.java` in `playground/`:

```java
public class AnimalDemo {
    static abstract class Animal {
        private final String name;
        Animal(String name) { this.name = name; }
        String name() { return name; }
        abstract void speak();
    }
    static class Dog extends Animal {
        private final String sound = "woof";
        Dog(String n) { super(n); }
        void speak() { System.out.println(name() + ": " + sound); }
    }
    static class Cat extends Animal {
        Cat(String n) { super(n); }
        void speak() { System.out.println(name() + ": meow"); }
    }

    public static void main(String[] args) {
        Animal a = new Dog("Rex");   // static type Animal, dynamic type Dog
        a.speak();
        for (Animal x : new Animal[]{ new Dog("Fido"), new Cat("Misse") }) {
            x.speak();               // no if, no instanceof — the object decides
        }
    }
}
```

```bash
javac -d out playground/AnimalDemo.java
java -cp out AnimalDemo
```

Now **change one thing**: add a `Snake` class with `speak()` printing `"hiss"`. Notice you changed only the new class and the list — not the loop. Write that down: each subclass overrides, and the client never learns a new name.

## Exercise — build it yourself

Build `AccountDemo`: a small bank hierarchy.

1. Create `AccountDemo.java` in `playground/`.
2. `abstract class Account` with a `private long balance`, a constructor taking the opening balance, `long balance()`, `void deposit(long cents)`, and `abstract String kind()`.
3. Two subclasses: `SavingsAccount` (`kind()` returns `"savings"`) and `CheckingAccount` (`kind()` returns `"checking"`).
4. `SavingsAccount` adds `void addInterest()` which adds 2% to its balance (use integer cents: `balance = balance + balance * 2 / 100` — make the field protected or add a protected `addToBalance` method; your choice, say which and why).
5. In `main`, create a `List<Account>` (use `List.of(...)` for now), loop and print lines `"<kind>: <balance> cents"` with no `instanceof`.
6. Draw the class diagram of your hierarchy in PlantUML: `Account`, the two subclasses, the `<|--` arrow, the field and the three method signatures. Render it and embed it in your notes `README.md` with a caption.

**Rules:** `balance` must not be `public`. Use `<|--` for inheritance in the diagram. No `if` checking the account type.

## Solution — compare after you finish

```java
import java.util.List;

public class AccountDemo {
    static abstract class Account {
        private long balance;
        Account(long opening) { this.balance = opening; }
        long balance() { return balance; }
        void deposit(long cents) { balance += cents; }
        protected void addToBalance(long cents) { balance += cents; }
        abstract String kind();
    }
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
        List<Account> accounts = List.of(s, new CheckingAccount(5_000));
        for (Account a : accounts) {
            System.out.println(a.kind() + ": " + a.balance() + " cents");
        }
    }
}
```

Diagram:

```plantuml
@startuml
abstract class Account {
  - balance : long
  + Account(opening : long)
  + balance() : long
  + deposit(cents : long) : void
  # addToBalance(cents : long) : void
  {abstract} + kind() : String
}
class SavingsAccount {
  + SavingsAccount(opening : long)
  + addInterest() : void
  + kind() : String
}
class CheckingAccount {
  + CheckingAccount(opening : long)
  + kind() : String
}
Account <|-- SavingsAccount
Account <|-- CheckingAccount
@enduml
```

**Why it works:**

- **`private balance` + protected `addToBalance`** keeps the invariant (no negative junk) inside `Account`, while `SavingsAccount` can still implement interest without making the field public.
- **`Account a : accounts`** means every item in the list can be asked `.kind()` and `.balance()`, because both are declared on `Account`. The loop never mentions `SavingsAccount`.
- **`Account <|-- SavingsAccount`** is a solid line with a hollow triangle: inheritance (`extends`). A dashed line with hollow triangle (`<|..`) means `implements` — you'll use that from lesson 06.
- **Putting `kind()` on the superclass** is polymorphic behaviour: adding a third account kind adds a class and zero lines in `main`.

## Check yourself

1. `Account a = new SavingsAccount(100);` — which `kind()` runs when you call `a.kind()`, and which type decides *that it compiles*?
2. Why is `class Car { private Engine engine; }` usually safer than `class Car extends Engine`?

**Key:** 1. `SavingsAccount.kind()` runs (dynamic type); `Account` decides it compiles (static type). 2. Composition keeps a "has-a" relationship replaceable and avoids inheriting all of `Engine`'s API into `Car`; inheritance means every change in `Engine` can break `Car`, and the "is-a" claim ("a car is an engine") is false.

**Next:** `lessons/03-use-cases-and-writing-the-problem.md` — turn requirements into actors and use cases.
