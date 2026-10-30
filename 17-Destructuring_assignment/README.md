# 17 - Destructuring Assignment

Destructuring is an ES6 feature that allows you to easily extract values from Arrays and Objects and assign them to distinct variables on a single line.

## 1. Object Destructuring (Extremely Common)
Instead of accessing properties repeatedly using dot notation (`user.name`, `user.age`), you can unpack them immediately.

**The Old Way:**
```javascript
const user = { username: "Shivam", role: "Admin" };
const username = user.username;
const role = user.role;
```

**The Modern Way (Destructuring):**
```javascript
const user = { username: "Shivam", role: "Admin" };

// Unpacks the keys and creates variables with the exact same names
const { username, role } = user;

console.log(username); // "Shivam"
```

*Note: Destructuring is exactly how components receive "Props" in modern React and Svelte!*

## 2. Array Destructuring
Unlike objects, arrays don't have keys. Array destructuring unpacks items based strictly on their **position/order** in the list.

```javascript
const rgb = [255, 100, 50];

// The first item goes into 'red', the second into 'green', etc.
const [red, green, blue] = rgb;

console.log(red); // 255
```

## 3. The Spread Operator (`...`)
Often used alongside destructuring, the Spread Operator unpacks all the contents of an object or array so you can easily copy them into a new one.

```javascript
const oldArray = [1, 2];
const newArray = [...oldArray, 3, 4]; // [1, 2, 3, 4]

const baseUser = { id: 1, name: "Shivam" };
const updatedUser = { ...baseUser, isAdmin: true }; 
// { id: 1, name: "Shivam", isAdmin: true }
```