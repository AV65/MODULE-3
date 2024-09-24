# Lesson 1 - Fetching and Displaying Data from an API using Fetch API 

## Learning Objectives

- Understand how to fetch data from an API using the Fetch API in JavaScript.
- Learn how to display fetched data in an HTML document.

## Introduction

Fetching data from APIs and displaying it on a web page is a common task in web development. The Fetch API provides a simple and efficient way to make HTTP requests. In this lesson, we'll explore how to fetch data from an API and display it in an HTML document.

## Step-by-Step Guide

### 1. Setting Up the HTML

First, create a simple HTML structure where the data will be displayed. Save this as `index.html`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fetch API Example</title>
</head>
<body>
    <h1>Users</h1>
    <ul id="userList"></ul>
    
    <script src="script.js"></script>
</body>
</html>
```

### 2. Writing the JavaScript

Next, create a JavaScript file named `script.js`. This file will contain the code to fetch data from the API and display it in the HTML document.

```javascript
const fetchUserData = async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users');
    if (!response.ok) {
      throw new Error('Network response was not ok');
    }
    const users = await response.json();
    displayUsers(users);
  } catch (error) {
    console.error('Error fetching user data:', error);
  }
};

const displayUsers = (users) => {
  const userList = document.getElementById('userList');
  userList.innerHTML = '';

  users.forEach(user => {
    const listItem = document.createElement('li');
    listItem.textContent = `${user.name} (${user.email})`;
    userList.appendChild(listItem);
  });
};

fetchUserData();
```

### 3. Explanation of the Code

1. **Fetch User Data**: The `fetchUserData` function uses the Fetch API to get user data from a placeholder API.
   - `const response = await fetch('https://jsonplaceholder.typicode.com/users');`: This line sends a GET request to the API endpoint.
   - `if (!response.ok) { throw new Error('Network response was not ok'); }`: This checks if the response is successful. If not, an error is thrown.
   - `const users = await response.json();`: This converts the response to JSON format.
   - `displayUsers(users);`: This calls the `displayUsers` function, passing the fetched user data to it.

2. **Display Users**: The `displayUsers` function takes the user data and displays it in the HTML document.
   - `const userList = document.getElementById('userList');`: This gets the `ul` element from the HTML.
   - `userList.innerHTML = '';`: This clears any existing content in the `ul` element.
   - `users.forEach(user => { ... });`: This iterates over each user in the data.
   - `const listItem = document.createElement('li');`: This creates a new `li` element for each user.
   - `listItem.textContent = ${user.name} (${user.email});`: This sets the text content of the `li` element to the user's name and email.
   - `userList.appendChild(listItem);`: This adds the `li` element to the `ul` element.

### 4. Expected Output

After following the steps and running the HTML file in a browser, you should see a list of users displayed on the web page. Each user will be shown with their name and email in the format:

```
Users
- Leanne Graham (Sincere@april.biz)
- Ervin Howell (Shanna@melissa.tv)
- Clementine Bauch (Nathan@yesenia.net)
- Patricia Lebsack (Julianne.OConner@kory.org)
- ... (and so on)
```

## Learn More

Watch this [video](https://www.youtube.com/watch?v=zUcc4vW-jsI&list=PLK5U0tyd34tBsRqm-ki81vtlioGv9j7Ky&index=4) to see how Fetch API can be used to display data on a web page

## Conclusion

You've learned how to fetch data from an API using the Fetch API in JavaScript and display it in an HTML document. This is a fundamental skill in web development that enables you to dynamically display data from various sources on your web pages. Keep experimenting and exploring more about the Fetch API and DOM manipulation to enhance your web development skills.

### You're on your way to mastering data fetching with the Fetch API!!! 🚀 Keep experimenting and integrating! 💻