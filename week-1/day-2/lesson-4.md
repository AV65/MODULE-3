# Lesson 4 - Adding a Hamburger Menu for Mobile View

## Learning Objectives

- Understand the importance of a hamburger menu for mobile views.

- Learn how to implement a hamburger menu using HTML, CSS, and JavaScript.

- Recognize best practices for creating responsive navigation.

## Introduction to Hamburger Menus

A hamburger menu is a type of button typically used to open a side navigation drawer. It's a popular choice for mobile views as it saves space and improves user experience by hiding the navigation links until they are needed.

### What is a Hamburger Menu?

A hamburger menu consists of three horizontal lines that resemble a hamburger. When clicked, it toggles the visibility of a navigation menu, which is often hidden off-screen in mobile view.

## Creating a Hamburger Menu

Here's a step-by-step guide to adding a hamburger menu to your website.

### HTML Structure

The HTML structure includes a header, a navigation menu, and a button for the hamburger menu.

Great to hear that everything is working! Let's break down the code step-by-step to understand how the hamburger menu with a close button works in detail.

#### HTML (`index.html`):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hamburger Menu Example</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>My Website</h1>
        <button id="menuToggle" class="menu-toggle">&#9776;</button>
        <nav id="navMenu" class="nav-menu">
            <button id="closeMenu" class="close-menu">&times;</button>
            <ul>
                <li><a href="#">Home</a></li>
                <li><a href="#">About</a></li>
                <li><a href="#">Services</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </nav>
    </header>
    <script src="script.js"></script>
</body>
</html>
```

1\. **DOCTYPE and Head Section**:

   - The `<!DOCTYPE html>` declaration defines the document type and version of HTML.

   - `<html lang="en">` specifies the language of the document.

   - The `<head>` section includes metadata about the document, such as character encoding, viewport settings for responsive design, and the title of the page. It also links to an external CSS file (`styles.css`).

2\. **Body Section**:

   - `<header>`: Contains the website's title and navigation elements.

   - `<h1>`: Displays the website's title.

   - `<button id="menuToggle" class="menu-toggle">&#9776;</button>`: The hamburger menu button (`&#9776;` is the HTML entity for the hamburger icon). It has an ID of `menuToggle` and a class of `menu-toggle`.

   - `<nav id="navMenu" class="nav-menu">`: The navigation menu container. It has an ID of `navMenu` and a class of `nav-menu`.

     - `<button id="closeMenu" class="close-menu">&times;</button>`: The close button (`&times;` is the HTML entity for the "X" icon). It has an ID of `closeMenu` and a class of `close-menu`.

     - `<ul>`: An unordered list containing the navigation links (`<li><a href="#">...</a></li>`).

   - `<script src="script.js"></script>`: Links to the external JavaScript file (`script.js`).


#### CSS (`styles.css`):

```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #333;
    color: white;
    padding: 10px 20px;
}

.menu-toggle {
    font-size: 24px;
    background: none;
    border: none;
    color: white;
    cursor: pointer;
    display: none;
}

.nav-menu {
    display: flex;
}

.nav-menu ul {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
}

.nav-menu li {
    margin-left: 20px;
}

.nav-menu a {
    text-decoration: none;
    color: white;
}

.close-menu {
    display: none;
    font-size: 24px;
    background: none;
    border: none;
    color: white;
    cursor: pointer;
    position: absolute;
    top: 10px;
    right: 20px;
}

```

1\. **Basic Layout and Styling**:

   - `body`: Sets the font, removes default margin and padding.

   - `header`: Uses flexbox for layout, sets background color, text color, and padding.

   - `.menu-toggle`: Styles the hamburger button, hides it by default.

   - `.nav-menu`: Uses flexbox for layout, making the navigation menu a flex container.

   - `.nav-menu ul`: Styles the unordered list within the navigation menu as a flex container, removing default list styling.

   - `.nav-menu li`: Adds margin to list items.

   - `.nav-menu a`: Styles the navigation links, removing underline and setting text color.

   - `.close-menu`: Styles the close button, hides it by default, positions it in the top-right corner of the navigation menu.

#### Responsive Styles:

```css
@media (max-width: 768px) {
    .menu-toggle {
        display: block;
    }
    .nav-menu {
        display: none;
        position: absolute;
        top: 0;
        right: 0;
        width: 250px;
        height: 100%;
        background-color: #333;
        flex-direction: column;
        align-items: flex-start;
        padding: 20px;
        box-shadow: -2px 0 5px rgba(0, 0, 0, 0.5);
        transform: translateX(100%);
        transition: transform 0.3s ease;
    }
    .nav-menu.active {
        transform: translateX(0);
        display: flex;
    }
    .nav-menu ul {
        flex-direction: column;
        width: 100%;
    }
    .nav-menu li {
        margin: 10px 0;
    }
    .close-menu {
        display: block;
    }
}

```

1\. **Media Query for Mobile Devices**:

   - Targets screens with a maximum width of 768px.

   - `.menu-toggle`: Displays the hamburger button.

   - `.nav-menu`: Hides the navigation menu by default, positions it off-screen to the right. Sets width, height, background color, and box shadow. Uses `transform: translateX(100%)` to position it off-screen and `transition` for smooth sliding.

   - `.nav-menu.active`: Moves the navigation menu into view when the `active` class is added, using `transform: translateX(0)`.

   - `.nav-menu ul`: Changes the layout of the unordered list to a column.

   - `.nav-menu li`: Adjusts margin for list items.

   - `.close-menu`: Displays the close button.

### JavaScript (`script.js`):

```javascript
document.addEventListener("DOMContentLoaded", function() {
    const menuToggle = document.getElementById('menuToggle');
    const closeMenu = document.getElementById('closeMenu');
    const navMenu = document.getElementById('navMenu');

    if (menuToggle && navMenu && closeMenu) {
        menuToggle.addEventListener('click', () => {
            navMenu.classList.toggle('active');
        });

        closeMenu.addEventListener('click', () => {
            navMenu.classList.remove('active');
        });
    }
});
```

### Explanation of Functionality:

1.  **DOMContentLoaded Event**:

    -   Ensures the DOM is fully loaded before running the script.
    -   `document.addEventListener("DOMContentLoaded", function() { ... });` ensures that the script executes only after the entire HTML document has been loaded and parsed.
2.  **Element Selection**:

    -   `const menuToggle = document.getElementById('menuToggle');`
        -   Selects the hamburger button by its ID `menuToggle`.
    -   `const closeMenu = document.getElementById('closeMenu');`
        -   Selects the close button by its ID `closeMenu`.
    -   `const navMenu = document.getElementById('navMenu');`
        -   Selects the navigation menu by its ID `navMenu`.
3.  **Checking Element Existence**:

    -   `if (menuToggle && navMenu && closeMenu) { ... }` ensures that all necessary elements (`menuToggle`, `closeMenu`, and `navMenu`) are found before adding event listeners.
4.  **Event Listeners**:

    -   `menuToggle.addEventListener('click', () => { navMenu.classList.toggle('active'); });`
        -   Adds a click event listener to the hamburger button.
        -   When the button is clicked, the `active` class is toggled on the navigation menu, which makes the menu slide into view if it is currently hidden, or hide it if it is currently visible.
    -   `closeMenu.addEventListener('click', () => { navMenu.classList.remove('active'); });`
        -   Adds a click event listener to the close button.
        -   When the button is clicked, the `active` class is removed from the navigation menu, which slides the menu out of view.

### Recap of Functionality:

1.  **Initial State**:

    -   On mobile devices, the hamburger button is displayed, and the navigation menu is hidden off-screen to the right.
2.  **Opening the Menu**:

    -   Clicking the hamburger button (`menuToggle`) toggles the `active` class on the navigation menu (`navMenu`), causing it to slide into view.
3.  **Closing the Menu**:

    -   Clicking the close button (`closeMenu`) removes the `active` class from the navigation menu (`navMenu`), causing it to slide out of view.


### Why Hamburger Menus Matter

- Hamburger menus improve the usability of websites on mobile devices.

- They help save screen space and make navigation more accessible.

- Proper implementation enhances the overall user experience on mobile devices.

## NOTE

**There are many ways to implement a menu bar, so dont hesitate to research and try something different 😎**

### You're on your way to mastering responsive navigation in JavaScript! 🚀 Practice these techniques to enhance your web development skills! 💻