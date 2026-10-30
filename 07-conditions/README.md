# 07 - Conditions (Control Flow)

Conditions allow your code to make decisions. They evaluate a statement to see if it is `true` or `false`, and run different code based on the result.

## The `if / else` Statement
The standard way to branch logic.
```javascript
const userRole = "admin";

if (userRole === "admin") {
  console.log("Welcome to the control panel.");
} else if (userRole === "editor") {
  console.log("Welcome to the writing desk.");
} else {
  console.log("Access denied.");
}
```

## The Strict Equality Operator (`===`)
**Always use `===` instead of `==`.** 
*   `==` (Loose equality) tries to convert types before comparing. `0 == "0"` is `true`, which causes massive bugs.
*   `===` (Strict equality) checks both the **value** and the **type**. `0 === "0"` is safely `false`.

## The Ternary Operator (The Modern Shortcut)
In modern frontend development (React, Svelte), you often need to render different UI elements based on a condition, but you can't write a full `if/else` block inside your HTML template. 

You use the **Ternary Operator**, which is a one-line `if/else`.
*   **Syntax:** `condition ? doIfTrue : doIfFalse`

```javascript
const isOnline = true;

// The old, verbose way:
let statusMessage;
if (isOnline) {
  statusMessage = "User is online";
} else {
  statusMessage = "User is offline";
}

// The modern, clean way:
const modernStatus = isOnline ? "User is online" : "User is offline";
```