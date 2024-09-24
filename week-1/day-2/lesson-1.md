# Lesson 1 - Understanding the JavaScript Document Object Model (DOM) 

## Learning Objectives

- Understand what the Document Object Model (DOM) is.
- Learn how to select and manipulate HTML elements using the DOM.
- Recognize the importance of the DOM in web development.

## Introduction to the DOM 🧠

The Document Object Model (DOM) is a programming interface for web documents. It represents the structure of a document as a tree of objects. JavaScript can interact with the DOM to create dynamic web pages.

### What is the DOM?

The DOM is an object-oriented representation of the web page, which can be modified with a scripting language like JavaScript. It allows you to access and change the content, structure, and style of a document.

- Watch [Interacting with the browser](https://drive.google.com/file/d/1kqdyIujkPzChlZbdBxR2BUEhnkNmQ-PI/view?usp=drive_link) and [Introduction to the DOM](https://drive.google.com/file/d/1e9KWIFFcPoDA6C1COvsx-DdyVvg-Rr9o/view?usp=drive_link) to learn more.


## Selecting Elements

You can use various methods to select elements from the DOM:

### `getElementById`

Selects a single element by its ID.

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.getElementById('title');
        console.log(title); // Output: <h1 id="title">Hello, World!</h1>
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains an `h1` element with the ID `title` and the text "Hello, World!".

-   The JavaScript uses `document.getElementById('title')` to select this element and assigns it to the variable `title`.

-   `console.log(title)` logs the entire `h1` element to the console.


Watch [Get Element By ID](https://www.youtube.com/watch?v=t90K6HExEJo&list=PL4cUxeGkcC9gfoKa5la9dsdCNpuey2s-V&index=2) to learn more.


### `getElementsByClassName`

Selects all elements with a specified class name.

```html
<!DOCTYPE html>
<html>
<body>
    <p class="text">First paragraph.</p>
    <p class="text">Second paragraph.</p>
    <script>
        const texts = document.getElementsByClassName('text');
        console.log(texts.length); // Output: 2
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains two `p` elements, each with the class `text`.
-   The JavaScript uses `document.getElementsByClassName('text')` to select these elements and assigns the collection to the variable `texts`.
-   `console.log(texts.length)` logs the number of elements with the class `text`, which is 2.

### `getElementsByTagName`

Selects all elements with a specified tag name.

```html
<!DOCTYPE html>
<html>
<body>
    <div>First div</div>
    <div>Second div</div>
    <script>
        const divs = document.getElementsByTagName('div');
        console.log(divs.length); // Output: 2
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains two `div` elements.
-   The JavaScript uses `document.getElementsByTagName('div')` to select these elements and assigns the collection to the variable `divs`.
-   `console.log(divs.length)` logs the number of `div` elements, which is 2.

### `querySelector`

Selects the first element that matches a specified CSS selector. This method is recommended because it can used to get elements based on ID, ClassName or TagName.

#### By ID:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.querySelector('#title');
        console.log(title); // Output:  <h1 id="title">Hello, World!</h1>
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains an `h1` element with the ID `title` and the text "Hello, World!".
-   The JavaScript uses `document.querySelector('#title')` to select this element and assigns it to the variable `title`.
-   `console.log(title)` logs the entire `h1` element to the console.

#### By Class Name:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 class="title">Hello, World!</h1>
    <script>
        const title = document.querySelector('.title');
        console.log(title); // Output: <h1 class="title">Hello, World!</h1>
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains an `h1` element with the class `title` and the text "Hello, World!".
-   The JavaScript uses `document.querySelector('.title')` to select this element and assigns it to the variable `title`.
-   `console.log(title)` logs the entire `h1` element to the console.

#### By Tag Name:

```html
<!DOCTYPE html>
<html>
<body>
    <h1>Hello, World!</h1>
    <script>
        const title = document.querySelector('h1');
        console.log(title.textContent); // Output: Hello, World!
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains an `h1` element with the text "Hello, World!".
-   The JavaScript uses `document.querySelector('h1')` to select this element and assigns it to the variable `title`.
-   `console.log(title.textContent)` logs the text content of the `h1` element, which is "Hello, World!".

### `querySelectorAll`

Selects all elements that match a specified CSS selector.

```html
<!DOCTYPE html>
<html>
<body>
    <p class="text">First paragraph.</p>
    <p class="text">Second paragraph.</p>
    <script>
        const texts = document.querySelectorAll('.text');
        console.log(texts.length); // Output: 2
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains two `p` elements, each with the class `text`.

-   The JavaScript uses `document.querySelectorAll('.text')` to select these elements and assigns the collection to the variable `texts`.

-   `console.log(texts.length)` logs the number of elements with the class `text`, which is 2.


Watch [The Query Selector](https://drive.google.com/file/d/1YSP9SQSw9nz_Kg0adA0ypppsYSN9w6oy/view?usp=drive_link) to learn more.


### Adding and Removing Classes

You can dynamically add and remove classes from elements to change their appearance or behavior using the `classList` property.

#### Adding a Class

To add a class to an element, you can use the `classList.add` method. This is useful for applying styles or other class-based behaviors.

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        .highlight {
            background-color: yellow;
        }
    </style>
</head>
<body>
    <p id="text">This is a paragraph.</p>
    <button onclick="addHighlight()">Add Highlight</button>
    <script>
        function addHighlight() {
            const text = document.getElementById('text');
            text.classList.add('highlight');
        }
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains a `p` element with the ID `text` and the text "This is a paragraph.", and a button that triggers the `addHighlight` function when clicked.
-   The CSS defines a `highlight` class that sets the background color to yellow.
-   The JavaScript defines the `addHighlight` function, which selects the `p` element by its ID and adds the `highlight` class to it using `text.classList.add('highlight')`. When the button is clicked, the paragraph's background color changes to yellow.

#### Removing a Class

To remove a class from an element, you can use the `classList.remove` method. This is useful for removing styles or other class-based behaviors.

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        .highlight {
            background-color: yellow;
        }
    </style>
</head>
<body>
    <p id="text" class="highlight">This is a paragraph.</p>
    <button onclick="removeHighlight()">Remove Highlight</button>
    <script>
        function removeHighlight() {
            const text = document.getElementById('text');
            text.classList.remove('highlight');
        }
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains a `p` element with the ID `text` and the class `highlight` (which makes its background yellow), and a button that triggers the `removeHighlight` function when clicked.
-   The CSS defines a `highlight` class that sets the background color to yellow.
-   The JavaScript defines the `removeHighlight` function, which selects the `p` element by its ID and removes the `highlight` class from it using `text.classList.remove('highlight')`. When the button is clicked, the paragraph's background color is removed.

#### Toggling a Class

To toggle a class on an element, you can use the `classList.toggle` method. This adds the class if it is not present and removes it if it is. This is useful for creating toggle effects.

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        .highlight {
            background-color: yellow;
        }
    </style>
</head>
<body>
    <p id="text">This is a paragraph.</p>
    <button onclick="toggleHighlight()">Toggle Highlight</button>
    <script>
        function toggleHighlight() {
            const text = document.getElementById('text');
            text.classList.toggle('highlight');
        }
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains a `p` element with the ID `text` and the text "This is a paragraph.", and a button that triggers the `toggleHighlight` function when clicked.
-   The CSS defines a `highlight` class that sets the background color to yellow.
-   The JavaScript defines the `toggleHighlight` function, which selects the `p` element by its ID and toggles the `highlight` class on it using `text.classList.toggle('highlight')`. When the button is clicked, the paragraph's background color is toggled on or off.


### Manipulating Elements

You can manipulate elements by changing their content, style, or attributes.

#### Changing Content

Using `textContent`:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.getElementById('title');
        title.textContent = 'Hello, JavaScript!';
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains an `h1` element with the ID `title` and the text "Hello, World!".
-   The JavaScript selects this element and changes its text content to "Hello, JavaScript!" using `title.textContent = 'Hello, JavaScript!'`.

Result:

```html
<h1 id="title">Hello, JavaScript!</h1>
```

Using `innerHTML`:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.getElementById('title');
        title.innerHTML = '<span>Hello, JavaScript!</span>';
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains an `h1` element with the ID `title` and the text "Hello, World!".
-   The JavaScript selects this element and changes its inner HTML to include a `span` element with the text "Hello, JavaScript!" using `title.innerHTML = '<span>Hello, JavaScript!</span>'`.

Result:

```html
<h1 id="title"><span>Hello, JavaScript!</span></h1>
```

- Watch [Changing Text and HTML Content](https://www.youtube.com/watch?v=hDN5IGUv3Yw&list=PL4cUxeGkcC9gfoKa5la9dsdCNpuey2s-V&index=5) to learn more.

#### Changing Style

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.getElementById('title');
        title.style.color = 'red';
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains an `h1` element with the ID `title` and the text "Hello, World!".
-   The JavaScript selects this element and changes its color to red using `title.style.color = 'red'`.

#### Changing Attributes

```html
<!DOCTYPE html>
<html>
<body>
    <a id="link" href="https://example.com">Visit Example</a>
    <script>
        const link = document.getElementById('link');
        link.href = 'https://newsite.com';
        link.textContent = 'Visit New Site';
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains an `a` element (link) with the ID `link`, an href attribute set to "<https://example.com>", and the text "Visit Example".
-   The JavaScript selects this element and changes its href attribute to "<https://newsite.com>" and its text content to "Visit New Site" using `link.href = 'https://newsite.com';` and `link.textContent = 'Visit New Site';`.

Result:
```html
<a id="link" href="https://newsite.com">Visit New Site</a>
```

### Adding and Removing Elements

You can also add or remove elements from the DOM.

#### Adding Elements

```html
<!DOCTYPE html>
<html>
<body>
    <div id="container"></div>
    <script>
        const container = document.getElementById('container');
        const newElement = document.createElement('p');
        newElement.textContent = 'New paragraph';
        container.appendChild(newElement);
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains a `div` element with the ID `container`.
-   The JavaScript selects this element and creates a new `p` element using `document.createElement('p')`, sets its text content to "New paragraph" using `newElement.textContent = 'New paragraph';`, and appends it to the `div` element using `container.appendChild(newElement);`.

Result:
```html
<div id="container">
    <p>New paragraph</p>
</div>
```

#### Removing Elements

```html
<!DOCTYPE html>
<html>
<body>
    <p id="text">This is a paragraph.</p>
    <script>
        const text = document.getElementById('text');
        text.remove();
    </script>
</body>
</html>
```

**Explanation:**

-   The HTML contains a `p` element with the ID `text` and the text "This is a paragraph.".
-   The JavaScript selects this element and removes it from the DOM using `text.remove();`.

Result:
```html
<body>
    <!-- The paragraph element has been removed from the DOM -->
</body>
```

### Why the DOM Matters

- The DOM allows you to create dynamic and interactive web pages.

- It enables real-time updates and changes to the content without reloading the page.

- It is essential for building modern web applications.

## Learn More

Watch these videos for a better understanding of the DOM:

- [Parent, Sibling and Child Nodes](https://drive.google.com/file/d/1x4gRFP9Cwdf7qdLV6-eleqBobpo-4cGm/view?usp=drive_link)

- Read more about the DOM on [W3Schools](https://www.w3schools.com/js/js_htmldom.asp).

### You're on your way to mastering the DOM in JavaScript! 🚀 Practice selecting and manipulating elements to enhance your web development skills! 💻