# 06 - Operators

Operators are the symbols that perform mathematical calculations, assign values, and combine strings.

## Arithmetic Operators
These behave exactly like standard math:
* `+` (Addition)
* `-` (Subtraction)
* `*` (Multiplication)
* `/` (Division)
* `**` (Exponentiation / Power)
* `%` (Remainder / Modulo) - *Extremely useful for determining if a number is even or odd (e.g., `num % 2 === 0`).*

## String Concatenation
The `+` operator has a dual purpose. If one of the values is a string, JavaScript converts the other value to a string and glues them together.
```javascript
const greeting = "Hello, " + "world!";
const ageStatement = "I am " + 25; // "I am 25"
```
*(Note: In modern JavaScript, we prefer Template Literals using backticks `` ` `` instead of using `+` for strings).*

## Assignment Operators
You use `=` to assign a value. But JavaScript gives you shortcuts to perform math and assign the result at the same time.
```javascript
let score = 10;

score = score + 5; // The long way (15)
score += 5;        // The short way (20)

score -= 10; // (10)
score *= 2;  // (20)
```

## Increment / Decrement
If you just need to add or subtract exactly `1`, use `++` or `--`.
```javascript
let counter = 0;
counter++; // counter is now 1
counter--; // counter is now 0
```