# Week 01 Notes

Lab 00 & Lab 01: git, unit testing (JUnit), and interfaces/inheritance.

---

## 1. Git (version control basics)

Git is a version control system that tracks changes to files over time and lets you sync work between your computer (local) and a remote host like GitHub.

### Core workflow (local → remote)

The typical first-use loop:

1. **`git clone <url>`** — Copies an existing remote repository down to your machine. Used once, at the start.
2. **`git add <file>`** — Stages a changed file, marking it to be included in the next commit. `git add .` stages everything changed.
3. **`git commit -m "message"`** — Saves a snapshot of the staged changes to your local history, with a message describing what changed.
4. **`git push`** — Uploads your local commits to the remote (GitHub) so others (and the grader) can see them.

### Other common commands

- **`git status`** — Shows which files are changed, staged, or untracked. The command you run most often to see where you are.
- **`git pull`** — Downloads and merges changes from the remote into your local copy.
- **`git init`** — Creates a brand-new git repository in the current folder (used when starting from scratch instead of cloning).
- **`git log`** — Shows the history of commits.

### Key concepts

- **Repository (repo):** the project folder git is tracking, including its full history.
- **Staging area:** an in-between zone. `add` moves changes into it; `commit` saves what's in it. This lets you commit some changes but not others.
- **Local vs. remote:** commits live on your machine until you `push`. Committing does **not** upload anything by itself.
- **Commit message:** a short description of what a snapshot changed. Good messages make history readable.

---

## 2. Unit Testing with JUnit

A **unit test** checks that one small piece of code (a "unit," usually a method) behaves as expected. JUnit is the standard testing framework for Java. Tests give you confidence that code works and warn you when a change breaks something.

### Lifecycle annotations (execution order)

These control setup and cleanup around tests:

| Annotation | Runs | Notes |
|---|---|---|
| `@BeforeAll` | Once, before any test | Must be `static` |
| `@BeforeEach` | Before **every** test | Fresh setup each time |
| `@AfterEach` | After **every** test | Cleanup each time |
| `@AfterAll` | Once, after all tests | Must be `static` |
| `@Test` | Marks a method as a test | The actual checks |

**Why `@BeforeEach` matters:** it rebuilds test objects before each test so every test starts from a clean, uncontaminated state. If one test modifies an object, the next test still gets a brand-new one. `@AfterEach` typically clears the objects (e.g., setting them to `null`).

### Common assertions

Assertions are the actual checks — a test passes if all its assertions hold:

- **`assertNotNull(x)`** — verifies an object was created (not null). Used in instantiation tests.
- **`assertEquals(expected, actual)`** — verifies two values are equal.
- **`assertNotEquals(a, b)`** — verifies two values are **not** equal.
- **`assertTrue(condition)`** / **`assertFalse(condition)`** — verifies a boolean is true / false.

### Example patterns (from RectangleTest)

- **Instantiation test:** create an object, then `assertNotNull` to confirm it exists.
- **Getter test:** confirm a getter returns the value the object was constructed with.
- **Setter test:** set a new value, assert it changed, then also test edge cases (e.g., feeding a negative number and checking how the setter handles it).
- **Equality test:** two objects built with the same values should be equal; changing one should make them unequal. This exercises the class's `equals` method.

---

## 3. Interfaces & Inheritance

### Inheritance — `extends`

A class can inherit fields and methods from a parent (super) class using `extends`.

```java
public class Rectangle extends Polygon
```

- The child gets the parent's members and can use them.
- **`super`** refers to the parent class — e.g., `super.setSides(4)` calls the parent's method.
- Inheritance models an **"is-a"** relationship: a Rectangle *is a* Polygon.

### Interfaces — `implements`

An **interface** is a contract that lists methods a class *must* provide, without saying how. A class promises to fulfill the contract using `implements`.

```java
public class Rectangle extends Polygon implements Shape
```

- The interface (e.g., `Shape`) declares *what* must exist (e.g., `getArea()`).
- The class decides *how* — Rectangle implements `getArea()` as `width * height`; a Triangle would implement it differently.
- This is the key idea: **interfaces separate what from how.** Different classes fulfill the same contract in their own way.
- A class can extend only one parent but can implement multiple interfaces.

### Related concepts seen in the Rectangle class

- **`@Override`** — signals a method is replacing/fulfilling one from a parent class or interface. Used on `toString`, `equals`, `hashCode`, and `getArea`.
- **`equals` + `hashCode` rule:** if you override `equals`, you should also override `hashCode` so equal objects produce the same hash. They almost always travel together.
- **`instanceof` pattern matching:** `o instanceof Rectangle rectangle` checks the type *and* casts to a usable variable in one step.
- **Constants with `static final`:** `public static final int SIDES = 4;` — `static` means shared by the whole class (not per-object); `final` means the value can't change.
- **Constructor chaining with `this()`:** one constructor can call another, e.g. `this(5, 5)` reuses the two-argument constructor to avoid duplicated setup code.
- **`this` keyword:** refers to the current object; used to distinguish a field from a parameter of the same name (e.g., `this.width = width`).
