# 18 - Promises

In JavaScript, tasks like fetching data from a database or reading a file take time. If JavaScript stopped and waited for these tasks to finish, your whole website would freeze. 

To solve this, JavaScript uses **Promises**. A Promise is an object representing the eventual completion (or failure) of an asynchronous task.

## The Three States of a Promise
1. **Pending:** The data is being fetched.
2. **Fulfilled (Resolved):** The data arrived successfully.
3. **Rejected:** The network failed or there was an error.

## Consuming Promises: `.then()` and `.catch()`
When you trigger an asynchronous task (like `fetch()`), it returns a pending Promise. You use `.then()` to tell JavaScript what to do when it succeeds, and `.catch()` to handle failures.

```javascript
fetch("https://api.github.com/users/shivam")
  .then((response) => {
    // This runs when the Promise is fulfilled
    return response.json(); 
  })
  .then((data) => {
    // This runs after the JSON parsing Promise is fulfilled
    console.log(data);
  })
  .catch((error) => {
    // This runs if the network drops or the URL is wrong
    console.error("Something went wrong!", error);
  });
```

## Running Promises in Parallel: `Promise.all`
Sometimes you need to fetch data from three different APIs before you can render your page. If you fetch them one by one, it takes a long time. 

`Promise.all` allows you to trigger all of them at the exact same time (in parallel) and wait until *all* of them are fulfilled.

```javascript
const fetchUsers = fetch("/api/users");
const fetchPosts = fetch("/api/posts");

// Takes an array of Promises
Promise.all([fetchUsers, fetchPosts])
  .then((responses) => {
    // 'responses' is an array containing the results in the exact same order
    const usersResponse = responses[0];
    const postsResponse = responses[1];
    
    console.log("Both APIs finished loading!");
  })
  .catch((error) => {
    // If EVEN ONE Promise fails, the entire Promise.all goes to catch()
    console.error("One of the requests failed:", error);
  });
```