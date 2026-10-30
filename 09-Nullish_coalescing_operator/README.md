# 09 - Nullish Coalescing Operator (`??`)

The Nullish Coalescing operator (`??`) is a modern JavaScript feature (ES2020) used to provide a default value when a variable is missing.

## The Problem with `||` (OR)
Historically, developers used the `||` operator to set defaults.
```javascript
// If user.score doesn't exist, default to 10.
let finalScore = user.score || 10; 
```
But there is a massive bug here. `||` triggers on **any falsy value**. In JavaScript, `0` and `""` (empty string) are considered falsy. 

If the user actually played the game and got a score of `0`, the `||` operator thinks the value is missing, and overwrites their valid `0` with the default `10`!

## The Solution: `??`
The `??` operator ONLY triggers if the value on the left is exactly `null` or `undefined`. It completely ignores `0` and `""`, recognizing them as valid data.

```javascript
let actualScore = 0;

let badDefault = actualScore || 10;  // Result: 10 (Bug!)
let goodDefault = actualScore ?? 10; // Result: 0 (Correct!)

let missingScore = null;
let newDefault = missingScore ?? 10; // Result: 10 (Correct, value was missing)
```
Always use `??` when providing fallback data from APIs or user inputs to preserve zeros and empty strings.