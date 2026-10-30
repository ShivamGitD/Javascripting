# 04 - Naming Conventions

JavaScript allows you to name variables almost anything, but following standard conventions is critical for readable, maintainable code.

## The Rules (Syntax)
1. Names can only contain letters, numbers, underscores (`_`), and dollar signs (`$`).
2. Names **cannot** start with a number (e.g., `1stUser` is invalid).
3. Names cannot be JavaScript reserved keywords (like `let`, `const`, `function`, `return`).

## The Standard: camelCase
In JavaScript, the universally accepted naming convention for standard variables and functions is **camelCase**. 
* The first word is entirely lowercase.
* Every subsequent word starts with a capital letter.
* No spaces or underscores.

```javascript
const firstName = "Shivam";
const maxUserLimit = 100;
let isDataLoaded = true;
```

## Semantic Naming (Self-Documenting Code)
A variable's name should describe exactly what it holds. Avoid single-letter variables unless they are used in a tiny, mathematical loop.

**Bad:**
```javascript
const d = ["Apple", "Banana"]; // What is 'd'?
let a = false; // What does 'a' represent?
```

**Good:**
```javascript
const fruitInventory = ["Apple", "Banana"];
let isUserLoggedIn = false;
```

*Pro-tip for Booleans:* Always prefix boolean variables with words like `is`, `has`, or `can` (e.g., `hasPermissions`, `isActive`) so they read like a true/false question.