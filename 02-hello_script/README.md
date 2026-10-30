# 02 - External Scripts & Separation of Concerns

Writing JavaScript directly inside your HTML file (inline scripts) gets extremely messy as your application grows. Modern development strictly follows the "Separation of Concerns" principle: HTML handles structure, CSS handles styling, and JavaScript handles logic.

## The `src` Attribute
To link an external JavaScript file, you use the `<script>` tag, but you leave it empty and provide a `src` (source) attribute pointing to your `.js` file.

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<body>
  <h1>My Website</h1>
  
  <!-- Linking to our external file -->
  <script src="./app.js"></script>
</body>
</html>
```

```javascript
// app.js
console.log("This code lives in its own file!");
```

## Why do we do this?
1. **Readability:** Your HTML isn't cluttered with hundreds of lines of logic.
2. **Reusability:** You can link the exact same `app.js` file to multiple HTML pages.
3. **Browser Caching:** When a user visits your site, their browser downloads the `.js` file and saves it. If they navigate to another page that uses the same script, the browser doesn't have to download it again, making your site significantly faster.

*Note: You cannot put code inside a script tag that has a `src` attribute. The browser will ignore the inner code.*