# Lesson 3 - Dynamically Rendering Content using JavaScript 

## Learning Objectives

- Understand what dynamic content is in web development.

- Learn how to dynamically render content using JavaScript.

- Recognize the importance of dynamic content for creating interactive web applications.

## Introduction to Dynamic Content 

Dynamic content refers to content that changes based on user interactions or other events. Unlike static content, which remains the same, dynamic content can be updated, removed, or created without requiring a page reload. This makes web applications more interactive and responsive.

### What is Dynamic Content?

Dynamic content is generated in real-time and can be adjusted based on various conditions. For example, it can change based on user input, data from a server, or other events happening on the web page.

## Rendering Content Dynamically

Rendering content dynamically helps avoid repetitive code and makes web development more efficient. Here's how you can dynamically render content using JavaScript.

### Using Templates

One way to avoid code repetition is by using templates. Templates allow you to define a structure once and reuse it multiple times.

#### HTML:

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Product List</h2>
    <div id="productContainer"></div>
    <script src="renderProducts.js"></script>
</body>
</html>
```

#### JavaScript (`renderProducts.js`):

```javascript
const products = [
    { name: 'Product 1', price: '$10' },
    { name: 'Product 2', price: '$20' },
    { name: 'Product 3', price: '$30' }
];

const renderProducts = products => {
    const container = document.getElementById('productContainer');
    container.innerHTML = ''; // Clear existing content

    products.forEach(product => {
        const productElement = document.createElement('div');
        productElement.innerHTML = `
            <h3>${product.name}</h3>
            <p>Price: ${product.price}</p>
        `;
        container.appendChild(productElement);
    });
}

renderProducts(products);
```

#### Explanation:

- An array of products is defined.

- The `renderProducts` function creates HTML elements for each product and appends them to the container.

- This approach avoids repeating the code for creating each product's HTML structure.

#### Resulting HTML:

After the JavaScript executes, the HTML will be:

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Product List</h2>
    <div id="productContainer">
        <div>
            <h3>Product 1</h3>
            <p>Price: $10</p>
        </div>
        <div>
            <h3>Product 2</h3>
            <p>Price: $20</p>
        </div>
        <div>
            <h3>Product 3</h3>
            <p>Price: $30</p>
        </div>
    </div>
    <script src="renderProducts.js"></script>
</body>
</html>
```


### Using a Template Literal

Using template literals makes it easier to create and manage complex HTML structures.

#### HTML:

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Employee List</h2>
    <div id="employeeContainer"></div>
    <script src="renderEmployees.js"></script>
</body>
</html>
```

#### JavaScript (`renderEmployees.js`):

```javascript
const employees = [
    { name: 'Alice', position: 'Developer' },
    { name: 'Bob', position: 'Designer' },
    { name: 'Charlie', position: 'Manager' }
];

const renderEmployees = employees => {
    const container = document.getElementById('employeeContainer');
    container.innerHTML = ''; // Clear existing content

    employees.forEach(employee => {
        const employeeElement = document.createElement('div');
        employeeElement.innerHTML = `
            <h3>${employee.name}</h3>
            <p>Position: ${employee.position}</p>
        `;

        container.appendChild(employeeElement);
    });
}

renderEmployees(employees);
```

#### Explanation:

- An array of employees is defined.

- The `renderEmployees` function creates HTML elements for each employee using template literals and appends them to the container.

- This method is concise and avoids redundancy.


#### Resulting HTML:

After the JavaScript executes, the HTML will be:

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Employee List</h2>
    <div id="employeeContainer">
        <div>
            <h3>Alice</h3>
            <p>Position: Developer</p>
        </div>
        <div>
            <h3>Bob</h3>
            <p>Position: Designer</p>
        </div>
        <div>
            <h3>Charlie</h3>
            <p>Position: Manager</p>
        </div>
    </div>
    <script src="renderEmployees.js"></script>
</body>
</html>
```

### Using a Function to Generate HTML

Creating a function to generate HTML for an item helps modularize the code and makes it reusable.

#### HTML:

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Task List</h2>
    <div id="taskContainer"></div>
    <script src="renderTasks.js"></script>
</body>
</html>
```

#### JavaScript (`renderTasks.js`):

```javascript
const tasks = [
    { title: 'Task 1', description: 'Do the laundry' },
    { title: 'Task 2', description: 'Clean the house' },
    { title: 'Task 3', description: 'Buy groceries' }
];

const generateTaskHTML = task => `
    <div>
        <h3>${task.title}</h3>
        <p>${task.description}</p>
    </div>
`;

const renderTasks = tasks => {
    const container = document.getElementById('taskContainer');
    container.innerHTML = ''; // Clear existing content
    tasks.forEach(task => {
        const taskElement = document.createElement('div');
        taskElement.innerHTML = generateTaskHTML(task);
        container.appendChild(taskElement);
    });
}

renderTasks(tasks);
```

#### Explanation:

- An array of tasks is defined.

- The `generateTaskHTML` function generates the HTML for a single task.

- The `renderTasks` function uses `generateTaskHTML` to create and append HTML elements for each task to the container.

- This approach improves code readability and reusability.

#### Resulting HTML:

After the JavaScript executes, the HTML will be:

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Task List</h2>
    <div id="taskContainer">
        <div>
            <h3>Task 1</h3>
            <p>Do the laundry</p>
        </div>
        <div>
            <h3>Task 2</h3>
            <p>Clean the house</p>
        </div>
        <div>
            <h3>Task 3</h3>
            <p>Buy groceries</p>
        </div>
    </div>
    <script src="renderTasks.js"></script>
</body>
</html>
```

### Why Dynamic Content Matters

- Dynamic content allows you to create interactive and user-friendly web applications.

- It enhances the user experience by providing real-time feedback and updates.

- It reduces the need for page reloads, making the application faster and more efficient.

## Learn More

- To understand the typical work flow of how to render content dynamically, watch this [Video](https://www.youtube.com/watch?v=j6mKJjguA-8) by TheAebey

- You can also watch the [3 EASY Ways To Generate HTML with JavaScript](https://www.youtube.com/watch?v=bhHa6AL4aBo) by decode to learn more

### You're on your way to mastering dynamic content rendering in JavaScript! 🚀 Practice these techniques to enhance your web development skills! 💻