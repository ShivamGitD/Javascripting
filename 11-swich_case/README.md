# 11 - Switch Statements

A `switch` statement is an alternative to writing a long, messy chain of `if...else if...else if` statements. It takes a single value and matches it against multiple potential "cases."

## Syntax and `break`

The most important part of a switch statement is the `break` keyword. If you forget to include `break` at the end of a case, JavaScript will "fall through" and execute the next case's code as well, even if it doesn't match!

```javascript
const userRole = "editor";

switch (userRole) {
  case "admin":
    console.log("Full access granted.");
    break; // Stops the switch immediately
    
  case "editor":
    console.log("Can edit posts.");
    break;
    
  case "viewer":
    console.log("Can only read posts.");
    break;
    
  default: // Acts like the 'else' fallback
    console.log("Role not recognized.");
    break;
}
```

## The Modern Alternative: Object Maps
While `switch` is valid, modern developers often prefer using **Object Maps** because they are cleaner and easier to read. 

Here is the exact same logic written the modern way:
```javascript
const userRole = "editor";

const roleMessages = {
  admin: "Full access granted.",
  editor: "Can edit posts.",
  viewer: "Can only read posts."
};

// Look up the role, fallback to "Role not recognized" if missing
const message = roleMessages[userRole] ?? "Role not recognized.";
console.log(message);
```