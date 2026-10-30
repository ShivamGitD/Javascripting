# 10 - Loops

Loops are used to run the same block of code multiple times, usually to process lists of data.

## 1. The `for` Loop
The most common traditional loop. It takes three statements separated by semicolons:
1.  **Start:** `let i = 0` (Create a counter)
2.  **Condition:** `i < 5` (Keep looping as long as this is true)
3.  **Step:** `i++` (What to do at the end of each loop)

```javascript
for (let i = 0; i < 3; i++) {
  console.log(`Loop iteration: ${i}`);
}
// Output:
// Loop iteration: 0
// Loop iteration: 1
// Loop iteration: 2
```

## 2. The `while` Loop
Used when you don't know exactly how many times the loop should run, but you want it to keep going until a specific condition becomes false.
```javascript
let power = 2;

while (power < 10) {
  console.log(power);
  power *= 2; 
}
// Output: 2, 4, 8
```

## The Modern Shift
While it is important to understand `for` and `while` loops, you will rarely write them in modern React, Svelte, or TypeScript development. 

Modern JavaScript uses **Declarative Array Methods** (like `.map()`, `.filter()`, and `.forEach()`) to loop over data, which you will learn in folder `16-Array_Methods`.