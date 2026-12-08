# JavaScript Arrays — Complete Study & Revision Guide

---

## 1. What an Array Is & How Indexing Works

An **array** in JavaScript is an ordered list of values stored in a single variable. Values can be primitives (numbers, strings, booleans) or objects/nested arrays.

- **Zero-based indexing:** The first item is at index `0`, the second at `1`, and so on.
- **`.length` property:** Returns the total number of elements in the array (`1` more than the last index).
- **Last element index:** Always `arr.length - 1` (for a non-empty array). Accessing `arr[arr.length]` gives `undefined`.

```javascript
const fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.length); // 3
console.log(fruits[0]); // "Apple"
console.log(fruits[fruits.length - 1]); // "Mango"
console.log(fruits[3]); // undefined
```

---

## 2. Checking If Something Is an Array: `Array.isArray()`

`typeof` is unreliable for arrays because `typeof []` returns `"object"` (the same as `typeof {}` and `typeof null`).

Use **`Array.isArray(value)`** to check whether `value` is genuinely an array.

```javascript
Array.isArray([1, 2, 3]); // true
Array.isArray([]); // true
Array.isArray("hello"); // false (string, not an array)
Array.isArray({ 0: "a", 1: "b", length: 2 }); // false (array-like object, not an array)
Array.isArray(null); // false
```

**Why it matters:** Calling array methods like `.map()` or `.filter()` on a non-array throws a `TypeError`. Checking `Array.isArray()` first keeps your code safe.

---

## 3. Callback Parameters & Local Scoping

Higher-order array methods (`.forEach()`, `.map()`, `.filter()`, `.find()`, `.some()`, `.every()`, `.reduce()`) take a **callback function** and run it once per element.

### The Computer Does Not Know English Words

JavaScript does **not** understand the meaning of words like `item`, `mark`, `m`, `price`, or `task`. The array method passes the **current element** into your parameter by **position** (first parameter = current element).

```javascript
const scores = [42, 85, 60];

scores.find((score) => score >= 80); // 85
scores.find((x) => x >= 80); // 85
scores.find((potato) => potato >= 80); // 85
```

### Temporary Local Variable Per Pass

Think of a callback parameter as a temporary local variable created automatically for **one pass** of the loop:

- Pass 1: parameter is set to `arr[0]`, callback runs.
- Pass 2: parameter is set to `arr[1]`, callback runs.
- Pass 3: parameter is set to `arr[2]`, callback runs.

### Reading Properties from Objects

When an array holds **objects**, the callback parameter holds the **entire object** for that pass—not just one property inside it.

```javascript
const tasks = [
  { title: "Read chapter", done: true },
  { title: "Practice JS", done: false },
];

// `task` is the whole object: { title: "Read chapter", done: true }
// Use `task.done` or `task.title` to read a specific property.
```

---

## 4. Core Callback Methods

### `forEach()` — Run Side Effects for Each Item

- **Purpose:** Executes a function once per element (logging, updating external state, etc.).
- **Returns:** `undefined` (does **not** build a new array).

```javascript
const names = ["Ali", "Sara", "Omar"];
names.forEach((name) => {
  console.log("Hello, " + name);
});
```

### `map()` — Transform Every Item into a New Array

- **Purpose:** Converts every element into a new value and returns a **new array of the same length**.
- **Returns:** New array containing each return value from the callback.

```javascript
const scores = [10, 20, 30];
const boosted = scores.map((s) => s + 5); // [15, 25, 35]
// `scores` is still [10, 20, 30]
```

**Watch out:** Returning a boolean expression in `.map()` (like `task.title === ""`) produces booleans (`[false, false]`), not the title strings. Return `task.title` to collect the strings.

### `filter()` — Keep Items That Match a Condition

- **Purpose:** Tests each element with a boolean condition (`true` = keep, `false` = drop) and returns a **new array** (length `0` up to original length).
- **Returns:** New array of matching elements, or `[]` if nothing matches.

```javascript
const marks = [80, 35, 90, 40];
const passed = marks.filter((m) => m >= 50); // [80, 90]

const none = marks.filter((m) => m > 100); // []
```

### `find()` — Get the First Matching Item

- **Purpose:** Returns the **first** element that satisfies the condition.
- **Returns:** The matching element itself, or `undefined` if no element matches.

```javascript
const users = [
  { id: 1, active: false },
  { id: 2, active: true },
  { id: 3, active: true },
];

const firstActive = users.find((u) => u.active); // { id: 2, active: true }
```

### `some()` — Logical OR ("At Least One")

- **Purpose:** Checks whether **at least one** element satisfies the condition.
- **Returns:** `true` or `false`.

```javascript
const marks = [80, 35, 90];
marks.some((m) => m >= 50); // true (80 and 90 pass)
marks.some((m) => m > 95); // false (none > 95)
```

### `every()` — Logical AND ("Every Single One")

- **Purpose:** Checks whether **all** elements satisfy the condition.
- **Returns:** `true` or `false`.

```javascript
const marks = [80, 35, 90];
marks.every((m) => m >= 50); // false (35 fails)

const allHigh = [80, 75, 90];
allHigh.every((m) => m >= 50); // true
```

### `reduce()` — Consolidate All Items into One Value

- **Purpose:** Combines all elements into a single accumulated result (a sum, count, object, etc.).
- **Parameters:** `(accumulator, currentValue) => nextAccumulator, initialValue`.
- **Why `initialValue` matters:** Always pass an initial value (like `0`) so the starting point is explicit and calling `.reduce()` on an empty array `[]` does not throw a `TypeError`.

```javascript
const nums = [10, 20, 30];
const total = nums.reduce((sum, n) => sum + n, 5);
// Start: sum = 5
// n = 10 -> sum = 15
// n = 20 -> sum = 35
// n = 30 -> sum = 65
// Result: 65
```

---

## 5. Method Chaining (`filter` -> `map` -> `reduce`)

Because `filter()` and `map()` return new arrays without mutating the original, you can chain them together so each step feeds its output into the next.

```javascript
const cart = [
  { name: "Notebook", price: 400, inStock: true },
  { name: "Pen Set", price: 150, inStock: false },
  { name: "Desk Lamp", price: 1200, inStock: true },
  { name: "Stapler", price: 300, inStock: true },
];

const finalTotal = cart
  .filter((item) => item.inStock) // keeps Notebook, Desk Lamp, Stapler
  .map((item) => item.price * 0.9) // [360, 1080, 270]
  .reduce((sum, discountedPrice) => sum + discountedPrice, 0); // 1710
```

**Mental check at every link in the chain:**

1. After `.filter(...)`, what type is each item? Still the original object (`{ name, price, inStock }`).
2. After `.map(...)`, what type is each item now? A number (`price * 0.9`).
3. In `.reduce(...)`, `discountedPrice` is already that number, so `sum + discountedPrice` adds numbers cleanly.

---

## 6. Copying Arrays: Shallow Copy vs. Deep Copy

### Shallow Copy (`[...arr]` or `arr.slice()`)

- Creates a **new outer array**.
- Primitive values inside are independent copies.
- **Nested objects or nested arrays still share references** with the original. Changing a property or pushing to an inner array in the shallow copy affects the original inner object/array at that same position.

```javascript
const grid = [
  [1, 2],
  [3, 4],
];
const shallowGrid = [...grid];

shallowGrid[0].push(99);
console.log(grid[0]); // [1, 2, 99] (shared inner array!)
console.log(grid[1]); // [3, 4]     (separate inner array, unaffected)
```

### Deep Copy (`structuredClone(arr)`)

- Clones the outer array **and** recursively clones nested objects/arrays so changes to nested data do not mutate the original.

```javascript
const original = [{ count: 1 }];
const deepCopy = structuredClone(original);

deepCopy[0].count = 99;
console.log(original[0].count); // 1 (completely isolated)
```

---

## 7. Sorting Numbers Properly

By default, `.sort()` with **no arguments** converts elements to strings and sorts by UTF-16 code units (lexicographical order)—which puts `"10"` and `"2"` in string order rather than numeric order. Also, `.sort()` mutates the array it is called on.

To sort numbers ascending, copy first (if you want to keep the original intact) and pass `(a, b) => a - b`:

```javascript
const nums = [2, 100, 10];
const sortedAsc = [...nums].sort((a, b) => a - b); // [2, 10, 100]

const vals = [10, -5, 3, 22];
const sortedVals = [...vals].sort((a, b) => a - b); // [-5, 3, 10, 22]
```

- If `a - b < 0`, `a` comes before `b`.
- If `a - b > 0`, `b` comes before `a`.
- If `a - b === 0`, their relative order stays as is.

---

## 8. Common Pitfalls Checklist

1. **Curly braces `{ ... }` in arrow functions:** If you wrap the callback body in `{ }`, you must write an explicit `return ...;`. Without `return`, the callback returns `undefined`.
2. **Empty array + `reduce()` without initial value:** `[].reduce(fn)` throws a `TypeError`. Always pass an initial value like `0` or `{}` when needed.
3. **Confusing the whole object with a property:** In `arr.filter((item) => ...)`, `item` is the full object; use `item.inStock`, not `item === true`.
4. **Wrong condition vs. wrong transformation:** `.filter()` expects a boolean test; `.map()` returns the transformed value itself.
5. **Mutating vs. non-mutating:** `map()`, `filter()`, `reduce()`, `some()`, `every()`, and `find()` do not mutate the original array; `.sort()` mutates in place (so copy first with `[...arr]` when needed).
