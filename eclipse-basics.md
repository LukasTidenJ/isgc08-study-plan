# Eclipse — the 10 minutes you need

**Everything Java in lessons 02–19 is written and run in Eclipse** — no terminal, no `javac`, no `java` commands. (You still use Terminal for git and the `$D` folder, and SproutStudio for diagrams.)

That's also how the labs and the oral exam work, so you're practising the real thing from day 1. If you haven't installed it: **Eclipse IDE for Java Developers** from <https://www.eclipse.org/downloads/packages/>. Your workspace is `~/eclipse-workspace`.

## 0. The workflow every lesson uses

1. **One project for all lesson toys: `playground`** (create it once, in lesson 02 — §2 below).
2. **One package per lesson:** `lesson02`, `lesson06`, `lesson08`, `lesson09`, `lesson10`, `lesson11`, `lesson12`, `lesson14`, `lesson15`, `lesson16`, `lesson17`, `lesson18`, `lesson19`. The extras in `exercises/` use `ex06`, `ex07`, `ex08`, … (Why? Every lesson has a `Shape`, `Payment`, `Ticket` or `Dog` — a package per lesson keeps them from colliding. Lesson 07 explains packages properly; until then just let Eclipse make them.)
3. **One class per thing you build:** right-click the lesson's package ▸ **New ▸ Class** ▸ name it (e.g. `Hello`) ▸ **Finish**.
4. **Eclipse writes `package lessonNN;` as the first line of the file** — leave it alone, and paste the lesson's code below it (replace the empty class Eclipse generated).
5. **Run it:** right-click anywhere in the editor ▸ **Run As ▸ Java Application**. Output is in the **Console** tab. That's the whole cycle. *You never compile by hand — Eclipse compiles every save (⌘S).*

If a lesson says "create `ShapesDemo`", it means: right-click package `lesson06` ▸ New ▸ Class ▸ Name `ShapesDemo` ▸ Finish, then paste the code. When a code block contains several classes (e.g. `Shape`, `Circle`, `Rect` and `ShapesDemo`), paste the whole block into that one file — Java allows extra non-public classes in the same file.

## 1. First launch

1. Open Eclipse. When it asks for a **workspace**, use `~/eclipse-workspace` (browse to it if needed), then *Launch*.
2. Close the *Welcome* tab (X on the tab) so you see the empty workbench.
3. Check the Java version: **Eclipse ▸ Settings ▸ Java ▸ Installed JREs** (older versions: *Window ▸ Preferences ▸ Java ▸ Installed JREs*). You should see a JDK 17+ (this Mac has Temurin 25). If not: *Add…* → *Standard VM* → *Directory* → pick the JDK's home folder (on this Mac: `/Library/Java/JavaVirtualMachines/temurin-25.jdk/Contents/Home`).

## 2. Create a project

1. **File ▸ New ▸ Java Project**.
2. **Project name:** `playground` (the lessons say when a different one is needed, e.g. `isgc08-lib` in lesson 07).
3. If there's a checkbox **"Create module-info.java"** — **untick it** (this course doesn't use modules).
4. **Finish**. Say yes if Eclipse asks to create `module-info.java`? — no, say **Don't Create**. If you created one by mistake: right-click it ▸ Delete.

## 3. Create a package and a class

1. Right-click `src` ▸ **New ▸ Package** ▸ name it (e.g. `lesson02` or `domain`) ▸ **Finish**.
   - The package name must be lowercase; it becomes a folder `src/lesson02/`.
2. Right-click the package ▸ **New ▸ Class**.
3. **Package:** already filled in. **Name:** `Hello` (capital letter, no spaces). Tick **public static void main(String[] args)** only if you want the empty `main` generated — the lessons paste their own code anyway. **Finish**.
4. Eclipse opens the file in the editor. The first line is `package lesson02;` — keep it. Replace the rest with the lesson's code, press **⌘S** — Eclipse compiles on save. Red squiggles mean errors; hover one to read it, or look at the **Problems** tab at the bottom.

## 4. Run it

- Right-click anywhere in the editor ▸ **Run As ▸ Java Application** (or press the green ▶ on the toolbar — but that reruns the *last* program, so the right-click is safer when a lesson has several).
- The **Console** tab at the bottom shows your `System.out.println` output. *If the Console isn't visible: Window ▸ Show View ▸ Console.*
- Running a class that has no `main` fails with "Editor does not contain a main type" — every runnable example below marks the class to run.

## 5. The files on disk — where your code actually is

Eclipse writes your code into plain files inside the project folder in `~/eclipse-workspace`:

```
~/eclipse-workspace/playground/
  .project .classpath        ← Eclipse's bookkeeping (not your code)
  src/lesson02/Hello.java    ← the .java files you write (this is what git tracks)
  bin/lesson02/Hello.class   ← compiled .class files (built output)
```

So yes — your Eclipse project folder is a normal folder. The build output goes to `bin/` automatically; you never type `-d out`.

## 6. Add an external JAR (lesson 07, Labb 4)

1. Put the jar somewhere sensible, e.g. `lib/Painter.jar` or `lib/plantuml.jar`.
2. Right-click the project ▸ **Build Path ▸ Configure Build Path…** ▸ **Libraries** tab.
3. **Add External JARs…** (or *Classpath ▸ Add External JARs*) → pick the jar → **Apply and Close**.
4. Now `import` from that jar works, and the class appears under *Referenced Libraries*.

That's exactly what the terminal's `-cp` flag does on the command line: tells Java where to look for classes outside your project.

## 7. Debug — step through your code (needed in lesson 19 and the oral exam)

1. Double-click in the left **gutter** next to a line → a blue dot = **breakpoint**. Execution will stop there.
2. Right-click file ▸ **Debug As ▸ Java Application** (or the bug 🐞 button). Eclipse asks to switch to the **Debug** perspective → *Switch*.
3. The program stops on the breakpoint (the line is highlighted). Press **F6** = run this line, stop on the next one (step over). **F5** = step into a method. **F8** = continue until the next breakpoint. **F7** = step out.
4. Look at the **Variables** tab (top right) to see the values of fields and locals while it's stopped. Hovering a variable shows its value too.
5. The red square ⏹ button (top right) stops the program.

## 8. The two export dialogs you need in lesson 07

**Runnable JAR:** right-click the project ▸ **Export…** ▸ Java ▸ **JAR file** ▸ Next ▸ choose the destination file (e.g. `hello.jar` inside the project folder) ▸ Next ▸ Next ▸ set the **Main class** to the class with `main` (e.g. `app.Main`) ▸ **Finish**. Eclipse writes a `META-INF/MANIFEST.MF` inside the jar containing `Main-Class: app.Main` — the line that makes the jar runnable. To look inside: in Finder, right-click the jar ▸ Open With ▸ Archive Utility.

**Javadoc HTML:** right-click the project (or use the **Project** menu) ▸ **Generate Javadoc…** ▸ select the project ▸ set the destination to `build/doc` (inside the project folder) ▸ **Finish** ▸ say Yes to update the location if asked. Open `build/doc/index.html` in a browser.

That's all of Eclipse the course needs. If something is red and you don't know why, open the **Problems** view and read the first message in the list.
