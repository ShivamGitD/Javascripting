# 13 - Arrow Functions

Arrow functions (`() => {}`) were introduced in ES6 and have completely taken over modern JavaScript. In React, Svelte, and Node.js, you will use Arrow Functions for almost everything.

## Syntax Comparison

**The Old Way (Function Expression):**
```javascript
const multiply = function(a, b) {
  return a * b;
};
```

**The Modern Way (Arrow Function):**
```javascript
const multiply = (a, b) => {
  return a * b;
};
```

## The "Implicit Return" Shortcut
If your function is incredibly simple and only has exactly **one line of code** that returns something, Arrow Functions let you delete the `{ }` brackets and delete the `return` keyword entirely. It returns the value automatically (implicitly).

```javascript
// A beautiful, one-line function
const multiply = (a, b) => a * b;

const result = multiply(5, 2); // 10
```

## Why are Arrow Functions the standard? (The `this` problem)
Traditional `function` keywords have a massive, confusing quirk: they create their own `this` context. If you pass a traditional function into a setTimeout or an event listener, it forgets what object it belongs to, causing your app to crash.

**Arrow functions do not have their own `this`.** They inherit `this` from the surrounding code. This makes them perfectly safe and predictable to pass around in modern UI components.