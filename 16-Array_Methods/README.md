# 16 - Array Methods (Functional Programming)

Modern JavaScript development rarely uses traditional `for` loops. Instead, we use declarative Array Methods. These methods are "immutable," meaning they don't change the original array; instead, they create and return a brand new array. This concept is mandatory for state management in React and Svelte.

## 1. `.map()` (Transforming Data)
`.map()` loops over every item in an array, performs an operation on it, and returns a new array with the transformed items. 

```javascript
const prices = [10, 20, 30];

// Multiplies every price by 2
const doubledPrices = prices.map((price) => {
  return price * 2;
});

console.log(doubledPrices); // [20, 40, 60]
console.log(prices); // [10, 20, 30] (Original is untouched!)
```

## 2. `.filter()` (Removing Data)
`.filter()` loops over an array and evaluates a condition. If the condition is `true`, the item is kept. If it is `false`, the item is excluded from the new array.

```javascript
const ages = [12, 18, 25, 8];

// Keeps only the ages 18 and above
const adults = ages.filter((age) => {
  return age >= 18;
});

console.log(adults); // [18, 25]
```

## 3. `.find()` (Locating a Specific Item)
`.find()` works like filter, but it stops searching the exact second it finds the *first* item that matches the condition. It returns that single item (not an array). Useful for finding a specific database user by their ID.

```javascript
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" }
];

const foundUser = users.find((user) => user.id === 2);
console.log(foundUser.name); // "Bob"
```

## 4. `.reduce()` (Calculating a Single Value)
`.reduce()` shrinks an entire array down to a single value (like a sum total). It keeps a running total (accumulator) as it loops.

```javascript
const cartTotals = [15, 20, 5];

// 'acc' is the running total, 'curr' is the current item in the loop
const grandTotal = cartTotals.reduce((acc, curr) => acc + curr, 0);

console.log(grandTotal); // 40
```