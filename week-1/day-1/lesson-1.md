# Lesson 1 - Linking JavaScript Files to HTML 🖥️

## Learning Objectives

- Understand the different ways to link JavaScript files to an HTML document.
- Learn the best practices for linking JavaScript files for optimal performance.

## Linking JavaScript Files to HTML 🤔

JavaScript files can be linked to an HTML document in several ways: inline, internal, and external. Each method has its own use cases and best practices.

### Inline JavaScript

Inline JavaScript is written directly within an HTML element using event attributes like `onclick`, `onchange`, etc.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Inline JavaScript Example</title>
</head>
<body>
    <button onclick="alert('Button clicked!')">Click Me</button>
</body>
</html>
```

```html
<button onclick="alert('Button clicked!')">Click Me</button>
```

This line creates a button element. The onclick attribute is an inline JavaScript event handler that triggers a JavaScript function when the button is clicked. In this case, it displays an alert box with the message "Button clicked!". Don't worry about understanding the onclick attribute for now, we will cover event listeners later in the module.

### Internal JavaScript

Internal JavaScript is placed within a `<script>` tag inside the `<head>` or `<body>` section of the HTML document. This is useful for small scripts or page-specific code.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Internal JavaScript Example</title>
    <script>
        function greet() {
            alert('Hello, World!');
        }
    </script>
</head>
<body>
    <button onclick="greet()">Click Me</button>
</body>
</html>
```

#### Explanation:

#### Internal JavaScript:
- JavaScript code (`function greet() { alert('Hello, World!'); }`) is embedded directly within the `<script>` tags inside the `<head>` section.
- This method is suitable for small scripts or functions specific to the current page, keeping the HTML document tidy and self-contained.

#### Button Behavior:
- When the "Click Me" button is clicked, the `onclick` event triggers the `greet()` function.
- The `greet()` function executes the `alert('Hello, World!');` statement, displaying an alert dialog with the message "Hello, World!".

This approach allows for easy management of JavaScript functionality within a single HTML file, ideal for simple interactive elements and events.


### External JavaScript

External JavaScript is written in a separate `.js` file and linked to the HTML document using the `<script>` tag with the `src` attribute. This method is preferred for larger scripts and reusability. **You are expected to use this method for your projects.**

**script.js:**

```javascript
function greet() {
    alert('Hello, World!');
}
```

```html
<!DOCTYPE html>
<html>
<head>
    <title>External JavaScript Example</title>
    <script src="script.js"></script>
</head>
<body>
    <button onclick="greet()">Click Me</button>
</body>
</html>
```

### Best Practices for Linking JavaScript Files

#### Placing `<script>` Tags

1. **In the `<head>` Section**:

    Scripts in the `<head>` section are loaded and executed before the HTML body is parsed. This can delay the rendering of the page.

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Script in Head</title>
        <script src="script.js"></script>
    </head>
    <body>
        <h1>Hello, World!</h1>
    </body>
    </html>
    ```

2. **At the End of the `<body>` Section**:

    Placing scripts at the end of the `<body>` ensures the HTML is fully loaded before the script is executed, improving page load times.

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Script at End of Body</title>
    </head>
    <body>
        <h1>Hello, World!</h1>
        <script src="script.js"></script>
    </body>
    </html>
    ```

3. **Using the `async` Attribute**:

    The `async` attribute loads the script asynchronously with the rest of the page, not blocking HTML parsing. It executes as soon as it's loaded.

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Async Script</title>
        <script src="script.js" async></script>
    </head>
    <body>
        <h1>Hello, World!</h1>
    </body>
    </html>
    ```

4. **Using the `defer` Attribute**:

    The `defer` attribute also loads the script asynchronously but ensures it executes after the HTML is fully parsed.

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Defer Script</title>
        <script src="script.js" defer></script>
    </head>
    <body>
        <h1>Hello, World!</h1>
    </body>
    </html>
    ```

### External JavaScript with Multiple Files

You can link multiple JavaScript files to a single HTML document. The order of linking matters, as scripts are executed in the order they are linked.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Multiple Scripts</title>
    <script src="script1.js" defer></script>
    <script src="script2.js" defer></script>
</head>
<body>
    <h1>Hello, World!</h1>
</body>
</html>
```
## Learn More

Watch this [Adding JavaScript to a Web Page](https://drive.google.com/file/d/1ZKngQbCxoVpylCZguYfcKJSvaCjDLcB3/view?usp=drive_link) tutorial to see it in action!.

### You're on your way to mastering JavaScript file linking! 🚀 Keep coding and experimenting! 💻
