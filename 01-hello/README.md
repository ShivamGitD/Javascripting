# 01 - Hello World & Inline Scripts

Before we write complex logic, we need to understand how JavaScript actually runs in a web environment. 

## The `<script>` Tag
Browsers read HTML from top to bottom. When the browser encounters a `<script>` tag, it pauses rendering the HTML and immediately executes the JavaScript code inside it.

```html
<!DOCTYPE html>
<html>
<body>
  <h1>My Website</h1>
  
  <script>
    // The browser runs this code right now
    console.log("Hello, World!");
  </script>
</body>
</html>
```

## The Console
In modern development, you rarely write JavaScript that immediately shows up as text on the webpage. Instead, you write logic that runs behind the scenes. 

To see what your code is doing, you use `console.log()`. This prints messages, variables, and data structures to the browser's Developer Tools console (usually opened by pressing F12).

### Why use `console.log()`?
1. **Debugging:** If a variable isn't behaving properly, logging it lets you see its current value.
2. **Data Inspection:** When you fetch JSON from a database, logging it lets you see exactly what properties it contains.

```javascript
console.log("This is a simple text log.");
console.log(42); // You can log numbers
console.log({ user: "Shivam", role: "admin" }); // You can log objects
```