# 05 — Extra exercises

**Allowed concepts:** lessons 00–05 — use cases, class diagrams, sequence diagrams (analysis + design), fragments, activation, matching signatures.

## Exercise 1 — Login: analysis + design pair

**Goal:** One analysis and one design sequence diagram for a login.

**Build:**
1. `diagrams/ex-analysis-sequence-login.puml`: lifelines `:User`, `:App`, `:AuthService`; messages are intents; one `alt` (valid credentials / invalid).
2. `diagrams/ex-design-sequence-login.puml`: lifelines are real classes (`:LoginView`, `:LoginController`, `:UserFacade`, `:CredentialStore`); messages are full signatures (`+ login(user : String, pass : String) : boolean`); activation, returns, `alt`/`else`; only one class per layer crosses a boundary.
3. Render both, embed each with its caption.

**Rules:** design lifelines match a class diagram (include a 4-class design class diagram in the same page); `alt` conditions written.

## Exercise 2 — A loop and a self-message

**Goal:** Show repetition and an object calling itself.

**Build:**
1. Domain: **music player** — at end of track, auto-advance to the next track.
2. Draw `diagrams/ex-design-sequence-advance.puml`: lifelines `:PlayerView`, `:PlayerController`, `:PlaylistFacade`, `:TrackPlayer`.
3. Include a `loop` fragment over "next track", a self-message on `:TrackPlayer` (e.g. `pollPosition()` or `attemptNext()`), and one `opt` for "playlist ended → stop".
4. Mark the return + one `create` for a new `:PlaybackSession`.

**Rules:** ≤ 6 lifelines; loop has a condition (`[until playlist empty]`); no node without a reason to exist.

## Exercise 3 — Consistency repair

**Goal:** Three sequence-diagram messages don't exist in the class diagram. Find and fix them.

**Build:** Given `design-class` has `Document` with `+ open(path : Path) : void`, `+ save() : boolean`, `+ title() : String`, and a sequence diagram calls: (a) `doc.loadFile("notes.txt")`, (b) `doc.save() : void`, (c) `doc.getName()`. Find all mismatches, fix both diagrams (or change the sequence to the real signatures) and say which artefact is authoritative.

**Rules:** one fix per mismatch; don't change the class diagram silently — commit both.

## Solutions

### Exercise 1

![Sequence diagram — Extra exercises (1)](../diagrams/ex-05-sequence-diagrams-1.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
actor User
participant ":LoginView" as V
participant ":LoginController" as C
participant ":UserFacade" as F
participant ":CredentialStore" as S
User -> V : type user, pass + click
V -> C : login("anna", "secret")
activate C
C -> F : authenticate(user, pass) : boolean
activate F
F -> S : find(user)
S --> F : hashed
F --> C : true
deactivate F
alt valid
  C -> V : showMain()
else invalid
  C -> V : showError("bad credentials")
end
deactivate C
@enduml
```

</details>

**Why it works:** `:LoginView` calls only `:LoginController` (the one boundary class); the controller calls `:UserFacade` (the only Model door); every arrow is a real signature you can write in Java. The analysis version would have `:User`, `:App`, `:AuthService` and intents, with the same `alt` shape.

### Exercise 2

![Sequence diagram — Extra exercises (2)](../diagrams/ex-05-sequence-diagrams-2.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
participant ":PlayerView" as V
participant ":PlayerController" as C
participant ":PlaylistFacade" as F
participant ":TrackPlayer" as P
loop [until playlist empty]
  C -> P : attemptNext()
  P -> P : pollPosition()
  alt track finished
    P --> C : TrackEnded
    C -> F : nextTrack() : Optional<Track>
    F --> C : next
    opt no next track
      C -> V : show("playlist ended")
    end
  end
end
@enduml
```

</details>

**Why it works:** the `loop` has a condition `[until playlist empty]`; the self-message carries the repeated check inside one object; the `opt` guards the "no next track" case — no fragment without a guard.

### Exercise 3

| Message | Problem | Fix |
|---|---|---|
| `doc.loadFile("notes.txt")` | method is `open(path : Path)` and argument is `String` | `doc.open(Path.of("notes.txt"))` |
| `doc.save() : void` | `save()` returns `boolean` | show `: boolean` and use the return in an `alt`/`if` |
| `doc.getName()` | no such method — it's `title()` | `doc.title()` |

**Why it works:** the design class diagram and the design sequence diagrams are two views of the *same* code; a signature that isn't in the class diagram means one of them is wrong. Fix both and commit them together — the examiner will check them against each other.
