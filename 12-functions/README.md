# 12 - Functions (The Basics)

Functions are reusable blocks of code. Instead of copying and pasting the same logic 10 times, you write it once inside a function and "call" it whenever you need it.

## 1. Function Declarations
The traditional way to create a function using the `function` keyword.

```javascript
function greet() {
  console.log("Hello there!");
}

greet(); // This is how you "call" or execute the function
```

## 2. Parameters and Arguments
Functions can accept input data (Parameters) and work with it.
```javascript
// 'name' is the Parameter (the empty bucket waiting for data)
function greetUser(name) {
  console.log(`Hello, ${name}!`);
}

// "Shivam" is the Argument (the actual data filling the bucket)
greetUser("Shivam"); 
```

## 3. Default Parameters (ES6)
You can assign a default value to a parameter in case the person calling the function forgets to provide one.
```javascript
function calculateTax(price, taxRate = 0.05) {
  return price + (price * taxRate);
}

calculateTax(100, 0.10); // Uses 0.10
calculateTax(100);       // Falls back to default 0.05 safely
```

## 4. The `return` Keyword
`console.log` just prints text to the screen. If you want a function to actually calculate data and give it back to your program so you can save it in a variable, you **must** use `return`.

```javascript
function add(a, b) {
  return a + b; // Hands the data back
}

const sum = add(5, 10);
console.log(sum); // 15
```