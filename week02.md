# Week 02 Notes

Concepts from the Polygon class and its unit tests: interfaces, switch expressions, static methods, constructors, equals/hashCode, and JUnit testing.

---

## 1. Interfaces (`implements`)

An **interface** is a contract listing methods a class must provide. `Polygon implements Shape` means Polygon promises to supply whatever `Shape` requires.

- The interface declares *what* must exist (e.g., `getArea()`); the class decides *how*.
- Methods that fulfill the contract are marked **`@Override`**.
- In Polygon, `getArea()` is overridden to compute the area of a regular polygon.
- A class can implement multiple interfaces (but extend only one parent class).

---

## 2. Fields, Constructors & Constructor Chaining

**Fields** hold an object's state. Polygon has `sides` and `sideLength`, both `private` (encapsulation — accessed only through getters/setters).

Polygon has two **constructors**:

```java
public Polygon() {
    this("nonagon", 4);
}

public Polygon(String shapeType, int sideLength) {
    sides = Polygon.getNumberOfSides(shapeType);
    this.sideLength = sideLength;
}
```

- **Constructor chaining:** the no-argument constructor calls the other with `this(...)`. `this("nonagon", 4)` reuses the two-argument constructor so setup logic isn't duplicated.
- **`this` keyword:** `this.sideLength = sideLength` distinguishes the field from the parameter of the same name.
- Notice the constructor takes a **String** shape name and converts it to a side count via a static helper — the object is built from a human-readable name, not a raw number.

---

## 3. Getters & Setters (encapsulation)

Private fields are exposed through public methods:

- **Getter:** returns a field's value (`getSides()`, `getSideLength()`).
- **Setter:** changes a field's value (`setSides(int)`, `setSideLength(int)`).

This is **encapsulation**: outside code can't touch the fields directly, only through these methods, which lets the class control access.

---

## 4. `switch` Expressions

Polygon uses the modern **switch expression** (arrow form) to map between side counts and names:

```java
return switch (sides) {
    case 3 -> "Triangle";
    case 4 -> "Square";
    ...
    default -> "I don't know what that is called";
};
```

- Uses `->` (arrow) instead of `case:` with `break`.
- **Returns a value** directly — the whole `switch` is an expression assigned/returned, not just a control block.
- No fall-through and no `break` needed.
- A **`default`** branch handles any unlisted case.
- `getNumberOfSides` does the reverse mapping (name → number) and lowercases the input first with `name.toLowerCase()`.

---

## 5. `static` Methods

`getPolygonName(int sides)` and `getNumberOfSides(String name)` are **`static`**.

- A static method belongs to the **class**, not to any instance — call it as `Polygon.getNumberOfSides("triangle")`, no object needed.
- These are **utility/helper methods**: pure conversions that don't depend on a specific object's fields.
- Contrast with instance methods like `getArea()`, which use `this` object's fields.

---

## 6. `getArea()` — overriding an interface method

```java
@Override
public double getArea() {
    return (sideLength * sideLength) / 4.0 * Math.tan(Math.PI / sides);
}
```

- Formula for the area of a **regular polygon** (all sides equal length).
- **`4.0` (not `4`) matters:** dividing by `4.0` forces floating-point division. Dividing by `4` would do integer division and lose precision.
- `Math.tan` and `Math.PI` are from Java's `Math` class; `Math.PI / sides` gives the angle in radians.

---

## 7. `equals`, `hashCode`, `toString`

These three overrides commonly travel together:

- **`equals(Object o)`** — defines when two Polygons are "equal." Uses `instanceof` pattern matching: `o instanceof Polygon polygon` checks the type **and** casts in one step. Here two polygons are equal when both `sides` and `sideLength` match.
- **`hashCode()`** — if you override `equals`, you must override `hashCode` so equal objects share the same hash. The `31 * result + field` pattern is the standard way to combine fields.
- **`toString()`** — returns a readable string describing the object (name, sides, sideLength, area).

---

## 8. Unit Testing with JUnit (PolygonTest)

A **unit test** verifies one small piece of behavior. Key elements seen in PolygonTest:

### Lifecycle annotations

- **`@BeforeEach`** — runs before every test; here it builds fresh `testPolygonOne` / `testPolygonTwo` so each test starts clean.
- **`@AfterEach`** — runs after every test; here it sets the objects back to `null`.
- **`@Test`** — marks each individual test method.

### Assertions

- **`assertEquals(expected, actual)`** — passes if the two are equal (e.g., an octagon's `getSides()` returns 8).
- **`assertNotEquals(a, b)`** — passes if they differ.

### Common test patterns

- **Getter test:** confirm a getter returns the constructed value.
- **Setter test:** set a new value, assert it changed (`assertNotEquals` old, `assertEquals` new).
- **Equality test:** two polygons built with the same values are equal; different values are not.
- **Computed test:** for `getArea()`, the test recomputes the expected value with the same formula and compares.

### LLM disclosure

When an LLM generates tests, the file includes a header comment with the author's name, the date, which LLM was used, and the exact prompt — for academic honesty around AI-assisted work.
