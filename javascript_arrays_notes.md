# JavaScript Arrays


---

## 1. What Is an Array?

An **array** is a list of values stored in a single variable. Instead of creating ten separate variables for ten items, you can keep them together in one list.

Inside an array, you can store:
* **Numbers** (`10`, `25`, `99`)
* **Strings / text** (`"apple"`, `"notes"`, `"done"`)
* **Booleans** (`true`, `false`)
* **Objects** (`{ title: "Read", done: true }`)
* **Other arrays** (`[[1, 2], [3, 4]]`)
* **Mixed types** all together in one list

```javascript
const mixedList = ["Ali", 21, true, { role: "student" }];
```

---

## 2. Indexes, `.length`, and Getting the Last Item

JavaScript starts counting array positions at **`0`**, not `1`. This position number is called an **index**.

* The **first** item is at index `0`.
* The **second** item is at index `1`.
* The **third** item is at index `2`.
* **`.length`** tells you how many items are inside the array.
* The **last item's index** is always **`arr.length - 1`**.

If you ask for an index that is `0` or higher but does not exist (like `arr[arr.length]`), JavaScript does not throw an error—it returns `undefined`.

```javascript
const fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.length);              // 3 (three items total)
console.log(fruits[0]);                  // "Apple" (first item)
console.log(fruits[1]);                  // "Banana" (second item)
console.log(fruits[fruits.length - 1]); // "Mango" (last item, index 2)
console.log(fruits[3]);                  // undefined (no item at index 3)
```

---

## 3. Checking If Something Really Is an Array

In JavaScript, if you run `typeof` on an array, it gives `"object"`. That is confusing because plain objects (`{}`) and `null` also say `"object"`.

To check safely whether a value is truly an array, use **`Array.isArray(value)`**.

```javascript
console.log(Array.isArray([1, 2, 3]));       // true
console.log(Array.isArray([]));              // true
console.log(Array.isArray("hello"));         // false
console.log(Array.isArray({ a: 1 }));        // false
console.log(Array.isArray(null));            // false
```

**Why this helps:** If a function expects an array and receives `null` or an object instead, calling `.map()` or `.filter()` on it will crash with a `TypeError`. Checking `Array.isArray()` first keeps your code safe.

---

## 4. Basic Ways to Add, Remove, and Check Items

Before jumping into callback methods, it helps to know a few everyday array helpers:

* **`push(item)`**: Adds one or more items to the **end** of the array and returns the new length.
* **`pop()`**: Removes and returns the **last** item from the array.
* **`unshift(item)`**: Adds one or more items to the **start** of the array.
* **`shift()`**: Removes and returns the **first** item from the array.
* **`includes(item)`**: Checks if a value exists inside the array (`true` or `false`).
* **`indexOf(item)`**: Finds the first index of `item`, or returns `-1` if it is not found.
* **`slice(start, end)`**: Cuts out a piece of the array from `start` up to (but not including) `end` without changing the original array.

```javascript
const list = ["a", "b", "c"];

list.push("d");          // ["a", "b", "c", "d"]
list.pop();             // removes "d" -> ["a", "b", "c"]
list.includes("b");     // true
list.indexOf("c");      // 2
list.slice(0, 2);       // ["a", "b"] (original `list` is unchanged)
```

---

## 5. How Callback Parameters Work (Very Important!)

Many array methods take a **callback function**—a small function that JavaScript runs once for each item in the array.

### JavaScript Does Not Care What You Name the Parameter
The computer does not understand English words like `item`, `task`, `price`, or `student`. Instead, JavaScript passes the **current item** into your **first parameter** by position.

```javascript
const scores = [50, 80, 95];

// All three do the exact same thing:
scores.find((score) => score >= 80);  // 80
scores.find((x) => x >= 80);          // 80
scores.find((potato) => potato >= 80); // 80
```

Think of the parameter as a **temporary box** that holds one item for one step of the loop, then gets the next item on the next step.

### Reading Properties From Objects Inside an Array
If your array contains objects, your callback parameter holds the **whole object**—not just one property inside it. Use a dot (`.`) to read the property you want.

```javascript
const tasks = [
  { title: "Read chapter", done: true },
  { title: "Write code", done: false }
];

// Inside this callback, `task` is { title: "Read chapter", done: true }
// `task.title` is "Read chapter"
// `task.done` is true
```

---

## 6. Core Array Methods Explained Simply

### `forEach()` — Do Something for Every Item
* **What it does:** Runs your function once for every item (for example, printing to the console).
* **What it returns:** `undefined`. It does **not** build a new array.

```javascript
const names = ["Sara", "Bilal", "Zoya"];

names.forEach((name) => {
  console.log("Hi, " + name);
});
```

### `map()` — Change Every Item Into a New Array
* **What it does:** Takes every item, transforms it into something new, and puts the results into a **new array of the same length**.
* **What it returns:** A new array. Does not change the original array.

```javascript
const numbers = [2, 4, 6];
const tripled = numbers.map((num) => num * 3);

console.log(tripled); // [6, 12, 18]
console.log(numbers); // [2, 4, 6] (unchanged)
```

**Common mistake:** Returning a comparison (`===`, `>`, `<`) inside `.map()` gives `true`/`false` values instead of the actual data you wanted to extract.

```javascript
const tasks = [{ title: "Notes", done: true }];

tasks.map((t) => t.done === true); // [true]  (booleans)
tasks.map((t) => t.title);        // ["Notes"] (titles)
```

### `filter()` — Keep Only Items That Pass a Test
* **What it does:** Checks each item using a condition that returns `true` or `false`. Keeps items where the result is `true` and drops items where it is `false`.
* **What it returns:** A new array (can be shorter, the same length, or `[]` if nothing matches).

```javascript
const marks = [45, 78, 32, 88, 60];
const passed = marks.filter((mark) => mark >= 50);

console.log(passed); // [78, 88, 60]
```

### `find()` — Get Only the First Matching Item
* **What it does:** Searches from left to right and stops as soon as it finds the **first** item that matches the condition.
* **What it returns:** That single matching item (not an array), or `undefined` if nothing matches.

```javascript
const users = [
  { id: 1, role: "guest" },
  { id: 2, role: "admin" },
  { id: 3, role: "admin" }
];

const firstAdmin = users.find((user) => user.role === "admin");
console.log(firstAdmin); // { id: 2, role: "admin" }
```

### `some()` — Does *At Least One* Item Match?
* **What it does:** Checks if **one or more** items pass the test. Like a logical **OR**.
* **What it returns:** `true` or `false`.

```javascript
const nums = [3, 7, 12, 5];

console.log(nums.some((n) => n > 10)); // true (12 is > 10)
console.log(nums.some((n) => n > 50)); // false (none are > 50)
```

### `every()` — Does *Every Single* Item Match?
* **What it does:** Checks if **all** items pass the test. Like a logical **AND**. If even one item fails, it returns `false`.
* **What it returns:** `true` or `false`.

```javascript
const scores = [80, 90, 85];
console.log(scores.every((s) => s >= 70)); // true (all are >= 70)

const mixed = [80, 40, 85];
console.log(mixed.every((s) => s >= 70));  // false (40 fails)
```

### `reduce()` — Combine Everything Into One Value
* **What it does:** Walks through the array and combines all items into a **single result**—such as a total sum, a count, or a summary object.
* **Parameters:** `(accumulator, currentItem) => nextAccumulator, initialValue`.
  * `accumulator` (often named `acc`, `sum`, or `total`): holds the running result so far.
  * `currentItem`: the current element being processed.
  * `initialValue`: the starting value for `accumulator` (such as `0`).

```javascript
const prices = [100, 250, 150];

const total = prices.reduce((sum, price) => {
  return sum + price;
}, 0);

console.log(total); // 500
```

**Why `initialValue` matters:** If you call `.reduce()` on an empty array `[]` without an initial value, JavaScript throws a `TypeError`. Passing `0` (or another starting value) keeps it safe and clear.

---

## 7. Chaining Array Methods Together

Because `.filter()` and `.map()` return new arrays without ruining the original one, you can chain them together step by step.

```javascript
const orders = [
  { item: "Keyboard", price: 60, paid: true },
  { item: "Mouse", price: 25, paid: false },
  { item: "Monitor", price: 200, paid: true }
];

const paidTotal = orders
  .filter((order) => order.paid)            // keeps Keyboard and Monitor objects
  .map((order) => order.price)              // turns them into numbers: [60, 200]
  .reduce((sum, price) => sum + price, 0);  // adds them up: 260

console.log(paidTotal); // 260
```

**Tip when chaining:** Always ask yourself what each step outputs before writing the next method. For example, `.map((order) => order.price)` turns objects into numbers, so `.reduce()` receives numbers, not objects.

---

## 8. Copying Arrays: Shallow Copy vs. Deep Copy

If you write `const b = a;`, you are **not** copying the array—`a` and `b` point to the **same array in memory**. Changing one changes the other.

### Shallow Copy (`[...arr]` or `arr.slice()`)
* Creates a **new outer array**.
* Simple values (numbers, strings, booleans) are independent.
* **Nested objects or nested arrays are still shared** between the original and the copy.

```javascript
const matrix = [[1, 2], [3, 4]];
const shallowCopy = [...matrix];

shallowCopy[0].push(99);

console.log(matrix[0]);      // [1, 2, 99] -> inner array was shared!
console.log(shallowCopy[0]); // [1, 2, 99]
```

### Deep Copy (`structuredClone(arr)`)
* Makes a full independent clone of the array **and** any nested objects or arrays inside it.
* Changes inside the copy will not affect the original.

```javascript
const originalUsers = [{ name: "Ali", tags: ["js"] }];
const deepUsers = structuredClone(originalUsers);

deepUsers[0].tags.push("git");

console.log(originalUsers[0].tags); // ["js"] (safe!)
console.log(deepUsers[0].tags);     // ["js", "git"]
```

---

## 9. Sorting Arrays (Especially Numbers)

By default, `.sort()` with **no arguments** turns everything into strings and sorts them alphabetically (by character code), **and it changes the original array**.

For numbers, `"100"` comes before `"2"` as text—which is wrong for math!

To sort numbers from smallest to largest without mutating the original array:
1. Copy the array first using `[...arr]`.
2. Pass `(a, b) => a - b`.

```javascript
const numbers = [2, 10, 100, 5];

// Wrong for numbers:
// numbers.sort() -> [10, 100, 2, 5]

// Right for numbers (ascending, without mutating `numbers`):
const sortedAsc = [...numbers].sort((a, b) => a - b);
console.log(sortedAsc); // [2, 5, 10, 100]

// Descending (largest to smallest):
const sortedDesc = [...numbers].sort((a, b) => b - a);
console.log(sortedDesc); // [100, 10, 5, 2]
```

---

## 10. Quick Checklist of Common Mistakes

1. **Forgetting `return` inside `{ ... }`:** In an arrow function, if you use curly braces `{ ... }`, you must write `return` to send a value back. Without `return`, you get `undefined`.
2. **Using `.map()` when you mean `.filter()` (or vice versa):** `.map()` transforms every item; `.filter()` keeps or drops items based on a `true`/`false` test.
3. **Treating an object like a boolean or primitive:** If `item` is `{ active: true }`, check `item.active`, not `item`.
4. **Calling `.reduce()` on an empty array without an initial value:** Always pass an initial value like `0` when summing numbers.
5. **Mutating by accident:** Remember that `.sort()` changes the array in place—use `[...arr].sort(...)` when you want to keep the original order intact.
6. **Relying on `typeof` for arrays:** Use `Array.isArray(x)` instead.