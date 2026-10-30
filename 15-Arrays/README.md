# 15 - Arrays

If Objects are for grouped data with names (keys), **Arrays** are for ordered lists of data. 

## Creating and Accessing Arrays
You create an array using square brackets `[ ]`. Arrays are **zero-indexed**, meaning the first item is at position `0`, not `1`.

```javascript
const techStack = ["JavaScript", "TypeScript", "Svelte"];

console.log(techStack[0]); // "JavaScript"
console.log(techStack[2]); // "Svelte"
```

## The `.length` Property
You can easily find out how many items are in an array.
```javascript
console.log(techStack.length); // 3
```

*Pro-tip:* To get the very last item in an array without knowing its exact length, use `.at(-1)`.
```javascript
console.log(techStack.at(-1)); // "Svelte"
```

## Basic Array Mutation (Modifying the List)
You can add or remove items from an array using built-in methods.

*   `push()`: Adds an item to the **end**.
*   `pop()`: Removes an item from the **end**.
*   `unshift()`: Adds an item to the **beginning** (slow, use sparingly).
*   `shift()`: Removes an item from the **beginning** (slow, use sparingly).

```javascript
const queue = ["Alice", "Bob"];

queue.push("Charlie"); // ["Alice", "Bob", "Charlie"]
queue.pop();           // Removes "Charlie". Array is back to ["Alice", "Bob"]
```

*Note: In modern React/Svelte state management, mutating arrays directly with `.push()` is often discouraged in favor of creating entirely new arrays using the Spread Operator, which you will learn soon!*