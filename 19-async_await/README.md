# 19 - Async / Await

While Promises are powerful, chaining `.then()` and `.catch()` repeatedly can make your code look messy and deeply nested (often called "Callback Hell"). 

`async` and `await` are syntactic sugar introduced in ES8. They do the exact same thing as `.then()`, but they let you write your asynchronous code so it *looks* like synchronous, top-to-bottom code.

## The Two Rules
1. You can only use the `await` keyword inside a function labeled `async`.
2. When JavaScript hits an `await`, it pauses the execution of that specific function until the Promise resolves, while the rest of your website continues to run smoothly.

## Converting `.then()` to `async/await`

**The Old `.then()` Way:**
```javascript
function getUser() {
  fetch("/api/user")
    .then(res => res.json())
    .then(data => console.log(data));
}
```

**The Modern `async/await` Way:**
```javascript
async function getUser() {
  // Execution pauses here until fetch finishes
  const response = await fetch("/api/user");
  
  // Execution pauses here until JSON is parsed
  const data = await response.json();
  
  console.log(data);
}
```

## Error Handling: `try / catch`
Because `async/await` doesn't use `.catch()`, you wrap your code in a standard JavaScript `try...catch` block to handle errors securely.

```javascript
async function fetchSecureData() {
  try {
    const response = await fetch("/api/secret");
    
    if (!response.ok) {
      throw new Error("Failed to fetch data!");
    }
    
    const data = await response.json();
    return data;
    
  } catch (error) {
    // If ANYTHING goes wrong in the 'try' block, the code jumps directly here.
    console.error("Network Error:", error.message);
  }
}
```