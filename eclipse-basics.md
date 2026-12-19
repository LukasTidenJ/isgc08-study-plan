# Eclipse — the 10 minutes you need

You can write and run **all** the Java in lessons 02–19 from the terminal with `javac`/`java` (the commands are in each lesson). You need Eclipse for **Labb 2–4 and the oral exam**, and two lessons (07 and 20) use it directly. Here is everything you need to click.

> If it's not already installed: **Eclipse IDE for Java Developers** from <https://www.eclipse.org/downloads/packages/>. Your workspace is `~/eclipse-workspace`.

## 1. First launch

1. Open Eclipse. When it asks for a **workspace**, use `~/eclipse-workspace` (browse to it if needed), then *Launch*.
2. Close the *Welcome* tab (X on the tab) so you see the empty workbench.
3. Check the Java version: **Eclipse ▸ Settings ▸ Java ▸ Installed JREs** (older versions: *Window ▸ Preferences ▸ Java ▸ Installed JREs*). You should see a JDK 17+ (this Mac has Temurin 25). If not: *Add…* → *Standard VM* → *Directory* → pick the JDK's home folder (on this Mac: `/Library/Java/JavaVirtualMachines/temurin-25.jdk/Contents/Home`).

## 2. Create a project

1. **File ▸ New ▸ Java Project**.
2. **Project name:** `isgc08-play` (or `isgc08-lib` etc. — the lesson says which).
3. If there's a checkbox **"Create module-info.java"** — **untick it** (this course doesn't use modules).
4. **Finish**. Say yes if Eclipse asks to create `module-info.java` — actually say **Don't Create**. If you created it by mistake: right-click it ▸ Delete.
5. In the left panel (Package Explorer), expand the project. You'll see `src`.

## 3. Create a package and a class

1. Right-click `src` ▸ **New ▸ Package** ▸ name it (e.g. `domain`) ▸ **Finish**.
   - The package name must be lowercase; it becomes a folder `src/domain/`.
2. Right-click the package ▸ **New ▸ Class**.
3. **Name:** `Book` (capital B, no spaces). Tick **public static void main(String[] args)** only if this class should be runnable. **Finish**.
4. Eclipse opens the file in the editor. Type your code between the braces, press **⌘S** — Eclipse compiles on save. Red squiggles mean errors; hover one to read it, or look at the **Problems** tab at the bottom.

To put a class in the *default* package (no package line) — just right-click `src` ▸ **New ▸ Class**.

## 4. Run it

- Right-click the file (or anywhere in the editor) ▸ **Run As ▸ Java Application**.
- Or press **⌃F11** / the green ▶ button on the toolbar.
- The **Console** tab at the bottom shows your `System.out.println` output. *If the Console isn't visible: Window ▸ Show View ▸ Console.*
- If a dialog asks which application to run, pick the class with `main`.

## 5. The files on disk — where your code actually is

Eclipse writes your code into plain files inside the project folder in `~/eclipse-workspace`:

```
~/eclipse-workspace/isgc08-play/
  .project .classpath   ← Eclipse's bookkeeping (not your code)
  src/domain/Book.java  ← the .java files you write (this is what git should track)
  bin/                  ← compiled .class files (built output)
```

So yes — your Eclipse project folder is a normal folder you can `git add` and commit.

## 6. Add an external JAR (for Labb 4 / lesson 07)

1. Put the jar somewhere sensible, e.g. `lib/Painter.jar` or `lib/plantuml.jar`.
2. Right-click the project ▸ **Build Path ▸ Configure Build Path…** ▸ **Libraries** tab.
3. **Add External JARs…** (or *Classpath ▸ Add External JARs*) → pick the jar → **Apply and Close**.
4. Now `import` from that jar works, and the class appears under *Referenced Libraries*.

From the terminal instead: `javac -cp lib/painter.jar -d out ...` and `java -cp out:lib/painter.jar app.Main` (the `:` is macOS's separator).

## 7. Debug — step through your code (needed in lesson 19 and the oral exam)

1. Double-click in the left **gutter** next to a line → a blue dot = **breakpoint**. Execution will stop there.
2. Right-click file ▸ **Debug As ▸ Java Application** (or the bug 🐞 button). Eclipse asks to switch to the **Debug** perspective → *Switch*.
3. The program stops on the breakpoint (the line is highlighted). Press **F6** = run this line, stop on the next one (step over). **F5** = step into a method. **F8** = continue until the next breakpoint. **F7** = step out.
4. Look at the **Variables** tab (top right) to see the values of fields and locals while it's stopped. Hovering a variable shows its value too.
5. The red square ⏹ button (top right) stops the program.

That's all of Eclipse the course needs. If something is red and you don't know why, open the **Problems** view and read the first message in the list.
