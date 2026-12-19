# Labb 2 — Text editor implementation (MVC)

> **Do after:** lessons 06–10 (interfaces, packages/JARs, collections, Swing, events).
> **No submission.** Practice for the oral exam's way of asking "explain this class".
> **Docs:** lesson 11 (MVC), lesson 20, your own Labb 1 model.

## First 15 minutes (do this now)

You need Eclipse for this one. Clicks are in [eclipse-basics.md](../eclipse-basics.md) if any step is unfamiliar.

1. Open Eclipse (workspace `~/eclipse-workspace`).
2. **File ▸ New ▸ Java Project** → name `labb2`. Untick any *Create module-info.java*. **Finish**.
3. Right-click `src` ▸ **New ▸ Package** → `app`. Repeat for `model`, `controller`, `view`.
4. In `app`: right-click ▸ **New ▸ Class** → name `Main`, tick **public static void main(String[] args)**. Put one line in `main`:
   ```java
   System.out.println("labb2 runs");
   ```
5. Press **⌘S**, then right-click `Main.java` ▸ **Run As ▸ Java Application**. The Console shows `labb2 runs`.

**Done when:** an empty four-package project runs in Eclipse. Don't write editor logic yet — next session starts on the Model (text, dirty flag, new/open/save).


---

## What you build

The text editor you designed in Labb 1, as a Java project in Eclipse: a working notepad-ish app with a graphical UI, file handling, and MVC with **defined interfaces**.

```
┌─ Anteckningar ───────────────────────────┐
│ Arkiv                                     │
│   Nytt   Öppna   Spara   Spara som…  Avsluta
├───────────────────────────────────────────┤
│                                           │
│  text area (JTextArea in JScrollPane)     │
│                                           │
├───────────────────────────────────────────┤
│  status: ready / unsaved                  │
└───────────────────────────────────────────┘
```

## Requirements (from the kursplan)

| # | Requirement |
|---|---|
| R1 | Built in accordance with the directives in Modul 1 (MVC, defined interfaces, the layer boundaries). |
| R2 | Complete text editing: type text; **Ctrl-X / Ctrl-C / Ctrl-V** must work (menu entries optional). |
| R3 | Storage in plain text files (**unicode**); any format is fine as long as it saves and loads. |
| R4 | **File menu**: Open, New, Save, Save As, Exit. |
| R5 | MVC structure with **defined interfaces** — one class per layer boundary may communicate in/out. |
| R6 | *Think about* (recommended): automatic check for unsaved changes on **Exit** and on **Open**, offering save first. **Cut/Copy/Paste selectable in the menu.** |

## Build plan (6–10 h)

1. **Skeleton** (30 min): Eclipse project with packages `app`, `model`, `controller`, `view`. Interfaces at each boundary. One `Main` that wires them.
2. **Model** (1 h): document text, dirty flag, `new/open/save/saveAs`, `isDirty()`.
3. **View** (1–2 h): `JFrame`, menu bar with File items, `JTextArea` in a scroll pane, status label. A `View` interface the controller calls.
4. **Controller** (1.5 h): menu handler → model call → view update. Save-guard logic (confirm dialog) here, not in the view.
5. **Shortcuts** (30 min): test Ctrl-X/C/V with focus in the text area; wire accelerators for menu items.
6. **Manual test script** (30 min): write `MANUAL-TEST.md` — every menu item, every shortcut, save→reopen, bad file, unsaved changes. Run it and tick.

## Self-check gate

- [ ] Compiles and runs in Eclipse; `grep -rn "javax.swing" src/model` returns nothing.
- [ ] All five File items + Ctrl-X/C/V work.
- [ ] Saving writes unicode text; loading restores it exactly.
- [ ] One boundary class per layer crossing (your communication matrix shows no leakage).
- [ ] Save-guard on Exit and Open works without crashing.
- [ ] `MANUAL-TEST.md` exists and was run.

## There is no solution here

The lab is yours to build. For general questions use lesson 11 (MVC) and lesson 07 (packages/JARs); for self-review use `templates/labb-selfreview.md`.
