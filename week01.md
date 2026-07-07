# Week 01 Notes

Concepts from the Rectangle class and its unit tests, plus git basics: version control, interfaces & inheritance, and JUnit testing.

---

## 1. Git (version control basics)

Git is a version control system that tracks changes to files over time and syncs work between your machine (local) and a remote host like GitHub.

### Core workflow (local → remote)

1. **`git clone <url>`** — copies an existing remote repository to your machine.
2. **`git add <file>`** — stages a changed file for the next commit (`git add .` stages everything).
3. **`git commit -m "message"`** — saves a snapshot of staged changes to local history with a description.
4. **`git push`** — uploads local commits to the remote.

### Other common commands

- **`git status`** — shows which files are changed, staged, or untracked.
- **`git pull`** — downloads and merges remote changes into your local copy.
- **`git init`** — creates a new repository in the current folder.
- **`git log`** — shows the commit history.

### Key concepts

- **Repository (repo):** the tracked project folder plus its full history.
- **Staging area:** an in-between zone; `add` moves changes in, `commit` saves what's in it.
- **Local vs. remote:** commits stay on your machine until you `push`. Committing does not upload anything by itself.

---

## 2. Inheritance (`extends`)

A class can inherit fields and methods from a parent (super) class using `extends`.

```java
public class Rectangle extends Polygon
```

- The child receives the parent's members and can use them.
- **`super`** refers to the parent — e.g., `super.setSides(4)` calls the parent's method.
- Inheritance models an **"is-a"** relationship: a Rectangle *is a* Polygon.

---

## 3. Interfaces (`implements`)

An **interface** is a contract listing methods a class must provide, without saying how.

```java
public class Rectangle extends Polygon implements Shape
```

- The interface (e.g., `Shape`) declares *what* must exist (e.g., `getArea()`); the class decides *how*.
- Rectangle implements `getArea()` as `width * height`; a different shape would implement it differently.
- Core idea: **interfaces separate what from how** — one contract, many implementations.
- A class extends only one parent but can implement multiple interfaces.

---

## 4. Constructors & Constructor Chaining

Rectangle has two constructors:

```java
public Rectangle(int width, int height) {
    super.setSides(Rectangle.SIDES);
    this.width = width;
    this.height = height;
    setSideLength(Math.max(width, height));
}

public Rectangle() {
    this(5, 5);
}
```

- **Constructor chaining:** the no-argument constructor calls the other with `this(5, 5)`, reusing setup logic instead of duplicating it.
- **`this` keyword:** `this.width = width` distinguishes the field from the parameter of the same name; `this(...)` calls another constructor in the same class.

---

## 5. Getters, Setters & Encapsulation

Fields `width` and `height` are `private`, exposed through public methods:

- **Getter:** returns a value (`getWidth()`, `getHeight()`).
- **Setter:** changes a value (`setWidth(int)`, `setHeight(int)`).

This is **encapsulation** — outside code reaches fields only through these methods, so the class controls access. Example: `setWidth` uses `Math.abs(width)` to prevent a negative width, while `setHeight` stores the value as-is (they behave differently).

---

## 6. Constants: `static final`

```java
public static final int SIDES = 4;
```

- **`static`** — shared by the whole class, not stored per object.
- **`final`** — the value cannot be changed once set.
- Together: a class-level constant.

---

## 7. `equals`, `hashCode`, `toString`

These three overrides commonly travel together:

- **`equals(Object o)`** — defines when two objects are equal. Uses **`instanceof` pattern matching**: `o instanceof Rectangle rectangle` checks the type *and* casts in one step. Two rectangles are equal when width and height match.
- **`hashCode()`** — if you override `equals`, you must override `hashCode` so equal objects share the same hash. The `31 * result + field` pattern combines fields.
- **`toString()`** — returns a readable description of the object.
- **`@Override`** marks each method as replacing one from a parent class or interface.

---

## 8. Unit Testing with JUnit (RectangleTest)

A **unit test** verifies one small piece of behavior (usually one method). JUnit is Java's standard testing framework.

### Lifecycle annotations (execution order)

| Annotation | Runs | Notes |
|---|---|---|
| `@BeforeAll` | Once, before any test | Must be `static` |
| `@BeforeEach` | Before **every** test | Fresh setup each time |
| `@AfterEach` | After **every** test | Cleanup each time |
| `@AfterAll` | Once, after all tests | Must be `static` |
| `@Test` | Marks a test method | The actual checks |

**Why `@BeforeEach` matters:** it rebuilds test objects before each test so every test starts from a clean state. If one test modifies an object, the next still gets a fresh one. `@AfterEach` here sets the objects to `null`.

### Common assertions

- **`assertNotNull(x)`** — verifies an object was created (not null).
- **`assertEquals(expected, actual)`** — verifies two values are equal.
- **`assertNotEquals(a, b)`** — verifies two values are not equal.
- **`assertTrue(cond)` / `assertFalse(cond)`** — verifies a boolean is true / false.

### Common test patterns

- **Instantiation test:** create an object, then `assertNotNull` to confirm it exists.
- **Getter test:** confirm a getter returns the constructed value.
- **Setter test:** set a new value, assert it changed, then test edge cases — e.g., passing a negative to `setWidth` and asserting the result is its absolute value.
- **Equality test:** two objects built with the same values are equal; changing one makes them unequal — this exercises the class's `equals` method.
