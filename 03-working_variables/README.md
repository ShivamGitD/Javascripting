# 03 - Working with Variables (let & const)

Variables are how we store data in memory so we can use it later. In modern ES6+ JavaScript, we strictly use `let` and `const`. **Never use the legacy `var` keyword.**

## 1. `const` (Constant)
Use `const` for data that will never be reassigned. This should be your default choice for almost everything you write. It tells other developers (and TypeScript) that this variable's identity is locked.

```javascript
const birthYear = 2000;
birthYear = 2005; // ❌ ERROR: Assignment to constant variable.
```

### The Mutability Trick
`const` prevents *reassignment*, but it does not prevent *mutation* of complex data types like Objects and Arrays. You can't assign a brand new array to the variable, but you can push new items into it!

```javascript
const users = ["Shivam", "Alice"];
users.push("Bob"); // ✅ This is perfectly fine!
console.log(users); // ["Shivam", "Alice", "Bob"]

users = ["John"]; // ❌ ERROR: You cannot assign a completely new array.
```

## 2. `let`
Use `let` only when you know the variable's value will change in the future (like a counter in a loop, or a boolean flag that toggles).

```javascript
let isSidebarOpen = false;
isSidebarOpen = true; // ✅ Valid reassignment
```

## Why do we avoid `var`?
`var` suffers from "hoisting" and lacks "block scoping." This means a `var` declared inside an `if` statement can accidentally leak out and overwrite variables in the rest of your code, causing massive bugs. `let` and `const` are safely trapped inside whatever `{ brackets }` they are created in.