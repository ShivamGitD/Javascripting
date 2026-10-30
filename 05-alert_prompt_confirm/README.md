# 05 - Browser UI Interactions

Before complex UI libraries like React or Svelte existed, developers used built-in browser methods to interact with users. While these are rarely used in modern production apps (because they look dated and freeze the page), they are excellent tools for learning and quick debugging.

## 1. `alert()`
Displays a simple popup box with a message and an "OK" button.
```javascript
alert("Welcome to the dashboard!");
```

## 2. `prompt()`
Displays a popup asking the user to type something. It takes two arguments: the question, and an optional default answer. It returns a string of whatever the user typed.

```javascript
const age = prompt("How old are you?", "18");
console.log(`User claims to be ${age} years old.`);
```

## 3. `confirm()`
Displays a popup with a question and two buttons: "OK" and "Cancel". It returns a boolean (`true` if they clicked OK, `false` if they clicked Cancel).

```javascript
const isReady = confirm("Are you ready to delete this file?");

if (isReady) {
  console.log("File deleted.");
} else {
  console.log("Deletion canceled.");
}
```

## The "Blocking" Problem
All three of these methods are **synchronous and blocking**. When an `alert` pops up, JavaScript literally freezes time. Nothing else on the page can load, update, or animate until the user clicks the button. This is why modern apps build custom popup modals using HTML/CSS instead.