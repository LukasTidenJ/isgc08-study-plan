# 04 — Extra exercises

**Allowed concepts:** lessons 00–04 — analysis vs design class diagrams, attributes with types (design), full signatures, multiplicities, association/aggregation/composition/inheritance, role labels.

## Exercise 1 — Hospital: analysis then design

**Goal:** A small hospital model in two passes.

**Build:**
1. Concepts: `Patient`, `Ward`, `Bed`, `Admission`, `Doctor`. Private attributes only.
2. Analysis diagram `diagrams/ex-hospital-analysis.puml`: attribute names (no types), associations with multiplicities; one aggregation (`Ward` has `Bed`s) and one composition (`Admission` owns... choose and justify — maybe `Admission` holds one `Bed`? if beds outlive admissions it's aggregation).
3. Design diagram `diagrams/ex-hospital-design.puml`: Java types, visibility, ≥ 8 full signatures, multiplicities, role labels.
4. Write 2 lines: why the relation between `Admission` and `Patient` is association (not ownership).

**Rules:** every design attribute typed; every method full signature; multiplicities at both ends of every association.

## Exercise 2 — Multiplicity and field drill

**Goal:** Turn six relationships into multiplicities + Java fields.

**Build:**
1. For each: (a) `Course` — `Student` (many-to-many), (b) `Playlist` — `Track` (playlist holds many tracks, a track can be in many playlists? decide), (c) `Car` — `Engine` (one engine, owned, created with the car), (d) `Comment` — `Author` (many comments per author, each comment one author), (e) `Team` — `Player` (16–22 players), (f) `Invoice` — `InvoiceLine` (1 to many, owned).
2. Write the PlantUML lines with multiplicities and role labels.
3. For each, write the Java field line on the owning side.

**Rules:** a many-to-many can't be one field on one side — say what's needed instead (a collection on at least one side + a join/association class or ownership decision).

## Exercise 3 — Find the five mistakes

**Goal:** Repair a design class diagram.

**Build:** The diagram below has five defects. Find and fix them.

![Class diagram — Extra exercises (1)](../diagrams/ex-04-class-diagrams-analysis-vs-design-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class User {
  - name
  + save()
}
class Document {
  - title : String
  + String getTitle()
}
class File
User "1" -- "0..*" Document
Document *-- File
User <|-- Admin
@enduml
```

</details>

**Rules:** defect = missing type, missing visibility/return type, wrong relationship kind, missing multiplicity, or bad inheritance arrow.

## Solutions

### Exercise 1

Analysis (fragment):

![Class diagram — Extra exercises (2)](../diagrams/ex-04-class-diagrams-analysis-vs-design-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
class Patient { name }
class Ward { name }
class Bed { number }
class Admission { admittedOn }
class Doctor { name }
Patient "1" -- "0..*" Admission : has >
Ward "1" o-- "0..*" Bed : contains >
Bed "0..1" -- "0..*" Admission : used by >
Doctor "1" -- "0..*" Admission : responsible >
@enduml
```

</details>

Design adds:

```plantuml
class Admission {
  - admittedOn : LocalDate
  - dischargedOn : LocalDate
  + isOpen() : boolean
  + discharge(day : LocalDate) : void
}
```

**Why it works:** the analysis has concepts and multiplicities only; the design adds types, visibility and signatures. `Admission`–`Patient` is an association because admissions don't own patients and patients exist without admissions — no diamond.

### Exercise 2

| Pair | PlantUML | Java on the owning side |
|---|---|---|
| Course–Student | `Course "0..*" -- "0..*" Student : enrolled >` | needs a join (`Enrollment` association class) or a `List<Student>` on one side + back-reference |
| Playlist–Track | `Playlist "1" -- "0..*" Track : lists >` (or many-to-many) | `List<Track> tracks;` |
| Car–Engine | `Car "1" *-- "1" Engine : has >` | `private final Engine engine = new Engine();` |
| Comment–Author | `Comment "0..*" --> "1" Author : written by >` | `Comment { Author author; }` |
| Team–Player | `Team "1" o-- "16..22" Player : roster >` | `List<Player> players;` |
| Invoice–InvoiceLine | `Invoice "1" *-- "1..*" InvoiceLine : contains >` | `List<InvoiceLine> lines;` |

**Why it works:** multiplicity is placed at the end of the class it counts; composition (`*--`) is for parts the whole creates and owns; the many-to-many needs a third thing (`Enrollment`) or the same pair of collections.

### Exercise 3

| Defect | Fix |
|---|---|
| `User.name` has no type | `- name : String` |
| `Document save()` on User has no visibility/return | `+ save() : void` (on the right class — probably `Document`) |
| `File` has no multiplicity on `Document *-- File` end | `Document "1" *-- "0..1" File : stored as >` |
| `File` used as a class for file data with no attributes — decide | give it `- path : String` or rename to `FileRef` |
| `User <|-- Admin` direction wrong in PlantUML? | `<|--` draws triangle at `User` → that's the right superclass end; instead the missing multiplicities and the `Document *-- File` composition (File isn't truly owned) are the real defects |

**Why it works:** the checker looks at every box and line: no type, no visibility, no multiplicity. Fixing them makes the diagram readable by the next person.
