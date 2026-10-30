# 14 - Objects

Objects are the most important data structure in JavaScript. They allow you to group related data together using **Key-Value pairs**. You will use Objects constantly to represent users, products, database entries, and UI states.

## Creating an Object Literal
You create an object using curly braces `{ }`. 
```javascript
const user = {
  username: "Shivam",
  age: 24,
  isAdmin: true
};
```

## Reading Data
There are two ways to access data inside an object.

**1. Dot Notation (Used 95% of the time)**
Use this when you know the exact name of the key.
```javascript
console.log(user.username); // "Shivam"
```

**2. Bracket Notation**
Use this when the key has spaces (which is bad practice) OR when the key is stored inside a variable.
```javascript
const propertyToFind = "age";
console.log(user[propertyToFind]); // 24
```

## Updating and Adding Data
Even though the object is declared with `const`, you can still modify its internal properties!
```javascript
// Updating an existing property
user.age = 25; 

// Adding a brand new property
user.country = "India"; 

console.log(user); 
// { username: "Shivam", age: 25, isAdmin: true, country: "India" }
```