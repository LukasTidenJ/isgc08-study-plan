# Labb 3 — Console view + Factory (clone of Labb 2)

> **Do after:** lessons 11–14 (MVC, GRASP) and lesson 15 (Factory).
> **No submission.** This lab is the pattern payoff: swap a layer without touching the other two.
> **Docs:** your Labb 2 project, lesson 15, `ISGC08-examples` (`example_factory`).

## First 15 minutes (do this now)

1. **Copy Labb 2** to a new folder:
   ```bash
   cp -R ~/eclipse-workspace/labb2 ~/eclipse-workspace/labb3
   ```
2. Make the copy a separate project in Eclipse: open `~/eclipse-workspace/labb3/.project` in SproutStudio (it's just text) and change `<name>labb2</name>` to `<name>labb3</name>`. Save.
3. In Eclipse: **File ▸ Import… ▸ General ▸ Existing Projects into Workspace** → *Select root directory* = `~/eclipse-workspace/labb3` → **Finish**.
4. Run it (**Run As ▸ Java Application**, `Main`). Labb 2 must still open its window.
5. In package `view`, right-click ▸ **New ▸ Class** → `ConsoleView` (empty class, no code yet).

**Done when:** `labb3` is its own project that runs exactly like Labb 2, and `ConsoleView.java` exists. Next session: make it implement the view boundary and print the console menu (`1. Läs fil` / `2. Skapa ny fil`).


---

## What you build

A copy of Labb 2 (new Eclipse project) with:

1. A **second View** that uses the **console** instead of Swing. It does not need to be a full editor — enough that it can **read/display a saved file** and **save a new file**.
2. Startup that **lets the user choose** the view (graphical or console).
3. A **Factory** that creates the chosen View.

The spec's console flavour:

```
1. Läs fil

2. Skapa ny fil

ditt val: 1

Ange filnamn inklusive sökväg: test.txt

test.txt: Hello World!
```

## Requirements (from the kursplan)

| # | Requirement |
|---|---|
| R1 | New Eclipse project (clone of Labb 2), developed per Modul 1 directives. |
| R2 | New **console View** implementing the same view boundary as the Swing view: read/show a saved file + save a new file are enough. |
| R3 | Startup is reworked to include the **choice of View** (GUI or console). |
| R4 | Use a **Factory** to generate the View based on the choice. |
| R5 | Model and Controller are **not** changed. If you had to change the Model, the boundary was leaky — record that discovery. |

## Build plan (3–5 h)

1. **Clone** Labb 2 into a new project: `labb3/` (or new repo branch). Confirm it still runs.
2. **Console View** (1–1.5 h): write a class implementing the view boundary. Ask the user for choice/path on stdin, call the controller, print the file text.
3. **Factory** (45 min): a factory that returns a `View` for the choice (decide: simple factory / Factory Method — lesson 15 explains the trade-off). Keep the selection in `app`/`Main` only.
4. **Wire startup** (30 min): display the menu, read the choice, use the factory, start the app with the factory's View.
5. **Test both views** (30 min): run with each choice; run the Labb 2 manual script on the GUI path; note what is console-specific.

## Self-check gate

- [ ] The console View implements the same boundary interface as the Swing View.
- [ ] `Main` (or the app class) reads the choice and asks a Factory for the View; no view concrete class name appears outside the factory + `Main`.
- [ ] Model and Controller have **zero** changed lines (check `git diff labb2..labb3 -- src/model src/controller`; note any change and why).
- [ ] Both views start from the same startup code path.

## There is no solution here

Lesson 15 walks through a toy *payment* factory with the three flavours and their trade-offs. Which flavour you choose for the View is your design decision — defend it in one sentence.
