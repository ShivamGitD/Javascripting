# 08 - Logical Operators

Logical operators allow you to combine multiple conditions together.

## 1. AND (`&&`)
Returns `true` **only if ALL** conditions are true.
```javascript
const hasTicket = true;
const isVIP = false;

if (hasTicket && isVIP) {
  console.log("Enter the VIP lounge."); // Will not run
}
```

## 2. OR (`||`)
Returns `true` if **AT LEAST ONE** condition is true.
```javascript
const isWeekend = true;
const isHoliday = false;

if (isWeekend || isHoliday) {
  console.log("You don't have to work today!"); // Will run
}
```

## 3. NOT (`!`)
Flips a boolean value. `true` becomes `false`, and `false` becomes `true`.
```javascript
const isBanned = false;

if (!isBanned) {
  console.log("Welcome back!"); // Will run because !false is true
}
```

## Short-Circuit Evaluation (Crucial for React/Svelte)
In JavaScript, `&&` stops evaluating as soon as it finds a `false`. If the first thing is false, it doesn't even look at the second thing. Modern frameworks use this to conditionally render UI components.

```javascript
let isLoggedIn = true;

// If isLoggedIn is true, it renders the <Dashboard>.
// If isLoggedIn is false, it completely ignores the <Dashboard>.
isLoggedIn && renderDashboard(); 
```