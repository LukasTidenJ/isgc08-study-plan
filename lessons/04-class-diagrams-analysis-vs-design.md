# 04 — Class diagrams: analysis vs design

**Goal:** Draw an **analysis** class diagram (problem concepts) and a **design** class diagram (code-level: types, signatures, relationships).

**Before this:** `lessons/03-use-cases-and-writing-the-problem.md`

**Time:** 45–60 min.

---

## The idea

An **analysis class diagram** describes the *problem*: the concepts in the domain (Library, Book, Member, Loan), their attributes, and how they relate with multiplicities. No visibility markers, no Java types, no method signatures — or only responsibilities. A domain expert should be able to read it.

A **design class diagram** describes the *solution*: the classes you will write, with visibility (`+` public, `-` private, `#` protected), Java types on every attribute, **full method signatures** (visibility, return type, typed parameters), relationship attributes shown, and the relationships you will implement: association, aggregation, composition, inheritance (`<|--`), realisation (`<|..`), dependency (`..>`).

| | Analysis | Design |
|---|---|---|
| Words | domain words | solution words (`Repository`, `Controller`…) |
| Attributes | `borrowedOn` | `- borrowedOn : LocalDate` |
| Methods | omitted, or a responsibility name | `+ returnBook(day : LocalDate) : boolean` |
| Visibility | not shown | `+ - #` |
| Relationships | associations + multiplicities | all of them + navigability + interfaces |
| Validated against | requirements, domain expert | code |

**Reading multiplicities.** Put the multiplicity at each **end**, and read it *from the other class's point of view*:

```
Library "1" -- "0..*" Book : holds >
```

"Each Book is held by exactly **1** Library; each Library holds **0..\*** Books." The number near an end says how many objects of **that end's class** are associated with **one** object of the other class.

**Four relationship kinds to keep apart:**

| PlantUML | Name | Meaning | In code |
|---|---|---|---|
| `A -- B` | association | objects know each other / relate | `class A { B b; }` (usually) |
| `A o-- B` | aggregation | has-a; parts can live independently | `List<B> bs` field, reference passed in |
| `A *-- B` | composition | part-of; the whole creates/owns the parts' lifecycle | `List<B> bs`, created inside A |
| `A <\|-- B` / `A <\|.. B` | inheritance / realisation | `extends` / `implements` | `class B extends A` / `implements A` |
| `A ..> B` | dependency | uses temporarily (parameter, local) | parameter type |

`>` on a line marks **navigability**: `A --> B` means A holds a reference to B. Add role labels (`: holds >`) when the end's meaning isn't obvious.

## Type it

A café order, analysis level:

```plantuml
@startuml
class Customer {
  name
}
class Order {
  placedAt
  total
}
class OrderLine {
  quantity
}
class Product {
  name
  price
}
Customer "1" -- "0..*" Order : places >
Order "1" *-- "1..*" OrderLine : contains >
OrderLine "0..*" -- "1" Product : refers to >
@enduml
```

Read each arrow: a Customer places 0..* Orders; each Order contains 1..* OrderLines and *owns* them (composition: deleting the order deletes its lines); each OrderLine refers to exactly 1 Product.

Now the same at **design** level:

```plantuml
@startuml
class Customer {
  - id : int
  - name : String
  + addOrder(o : Order) : void
  + orders() : List<Order>
}
class Order {
  - placedAt : LocalDate
  - lines : List<OrderLine>
  + addLine(p : Product, qty : int) : void
  + total() : long
}
class OrderLine {
  - quantity : int
  + subtotal() : long
}
class Product {
  - name : String
  - priceCents : long
  + priceCents() : long
}
Customer "1" -- "0..*" Order : places >
Order "1" *-- "1..*" OrderLine : contains >
OrderLine "0..*" --> "1" Product : product >
@enduml
```

Same relationship counts, plus: visibility, real types, full signatures, and a name for the reference (`product`).

## Exercise — build it yourself

Build a **training-gym membership** model, analysis then design.

1. Write the concepts (5–6 classes) in `notes/gym-analysis.md`.
2. Draw `diagrams/gym-analysis-class.puml`: classes, attributes (names only), one association with multiplicity + role, one composition.
3. Draw `diagrams/gym-design-class.puml`: visibility, Java types for every attribute, at least 8 full method signatures, multiplicities at both ends, role labels on associations, one composition.
4. Write a 4-line note in `notes/gym.md`: for each relationship, say why it is association/aggregation/composition.
5. Render both, embed both with captions naming **analysis** and **design** respectively.

**Rules:** Every attribute in the design diagram has a datatype. Every method has a full signature. No attribute without a type. Composition must be justified — not just "it looked nice".

## Solution — compare after you finish

```plantuml
@startuml
class Member {
  - id : int
  - name : String
  - joinedOn : LocalDate
  + id() : int
  + name() : String
  + addSubscription(months : int) : void
}
class Subscription {
  - startsOn : LocalDate
  - months : int
  + endDate() : LocalDate
  + isActiveOn(day : LocalDate) : boolean
}
class Session {
  - when : LocalDateTime
  - capacity : int
  + book(m : Member) : boolean
  + attendees() : List<Member>
}
class MembershipPlan {
  - name : String
  - monthlyCents : long
  + priceFor(months : int) : long
}
Member "1" -- "0..*" Subscription : holds >
Member "0..*" -- "0..*" Session : books >
Session "1" o-- "0..*" Member : attendees >
Subscription "0..*" --> "1" MembershipPlan : plan >
@enduml
```

**Why it works:**

- **Every attribute is typed** (`- id : int`, `- joinedOn : LocalDate`) — that's the design requirement, and it's checked before anything else.
- **`Member "1" -- "0..*" Subscription`** reads: one member holds zero-to-many subscriptions; each subscription belongs to one member. Written in code as a `List<Subscription>` on `Member` (or `member` field on `Subscription`), and the multiplicity is what tells you which side.
- **A subscription has a plan (many-to-one)**, not a composition — a `MembershipPlan` exists on its own (you can delete a subscription and keep the plan). `Session "1" o-- "0..*" Member` is aggregation: the session lists members but doesn't own them.
- **Full signatures** like `+ book(m : Member) : boolean` show the parameters, return type and visibility — you can type them straight into Java.
- **The analysis diagram has no visibility or types**, which is correct: it describes the concepts, not the code.

## Check yourself

1. `Order "1" *-- "1..*" OrderLine` — how many OrderLines does an Order have, and what does the star mean for their lifetime?
2. Name one concrete difference between the analysis and design versions of the same class.

**Key:** 1. One to many (at least one) OrderLines; the `*--` composition means the lines' lifecycle is tied to the order — when the order goes, its lines go. 2. Design has visibility, Java types, and full method signatures (plus implementation-level relationships); analysis has bare domain names and concepts only.

**Next:** `lessons/05-sequence-diagrams.md` — who talks to whom, in what order.
