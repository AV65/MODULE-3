# Lesson 4 - Methods of Fetching APIs

## Learning Objectives

- Learn about three common ways to fetch data from APIs: XML, Axios, and Fetch API.
- Understand the advantages and use cases for each method.
- Discover why Fetch API is often the preferred method.

## Fetching Data from APIs

When you want to get data from an API, there are several methods you can use. Here, we’ll explore three popular ones: XML, Axios, and Fetch API.

### 1. Using XML (XMLHttpRequest)

XMLHttpRequest (XHR) is an older method for making HTTP requests. It’s a bit more complex and less modern compared to newer methods.

#### Example: Fetching Data with XMLHttpRequest

```javascript
var xhr = new XMLHttpRequest();
xhr.open('GET', 'https://api.example.com/data', true);
xhr.onreadystatechange = function () {
  if (xhr.readyState === XMLHttpRequest.DONE) {
    if (xhr.status === 200) {
      var data = JSON.parse(xhr.responseText);
      console.log(data);
    } else {
      console.error('Error:', xhr.status);
    }
  }
};
xhr.send();
```

#### Explanation

1. **`xhr.open('GET', 'https://api.example.com/data', true)`**:
   - This line sets up the request. `GET` is the method, the URL is where to send the request, and `true` means the request is asynchronous.

2. **`xhr.onreadystatechange`**:
   - This function is called whenever the state of the request changes.

3. **`xhr.readyState === XMLHttpRequest.DONE`**:
   - Checks if the request is complete.

4. **`xhr.status === 200`**:
   - Checks if the request was successful.

5. **`xhr.responseText`**:
   - Contains the response data, which is converted from JSON to a JavaScript object.

### 2. Using Axios

Axios is a modern JavaScript library that simplifies making HTTP requests. It’s more user-friendly and supports promises.

#### Example: Fetching Data with Axios

```javascript
axios.get('https://api.example.com/data')
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

#### Explanation

1. **`axios.get('https://api.example.com/data')`**:
   - Sends a GET request to the specified URL.

2. **`.then(response => { ... })`**:
   - Handles the successful response, where `response.data` contains the data from the server.

3. **`.catch(error => { ... })`**:
   - Handles any errors that occur during the request.

### 3. Using Fetch API (Preferred Method)

Fetch API is a modern and flexible way to make HTTP requests. It’s built into most modern browsers and is often the preferred method due to its simplicity and support for promises.

#### Example: Fetching Data with Fetch API

```javascript
fetch('https://api.example.com/data')
  .then(response => {
    if (!response.ok) {
      throw new Error('Network response was not ok');
    }
    return response.json();
  })
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

#### Explanation

1. **`fetch('https://api.example.com/data')`**:
   - Sends a GET request to the specified URL.

2. **`.then(response => { ... })`**:
   - Handles the response. Checks if the response is successful with `response.ok`. Converts the response to JSON.

3. **`.then(data => { ... })`**:
   - Handles the data from the server.

4. **`.catch(error => { ... })`**:
   - Handles any errors that occur during the request.

## Why Fetch API is Preferred

1. **Modern and Simplified**: Fetch API is designed to be simpler and more modern compared to XMLHttpRequest.
2. **Promise-Based**: Fetch uses promises, which makes handling asynchronous operations easier and more readable.
3. **Built-In**: Fetch is built into most modern browsers, so you don’t need to include extra libraries like Axios.

## Key Terms

1. **XMLHttpRequest (XHR)**: An older method for making HTTP requests.
2. **Axios**: A popular JavaScript library for making HTTP requests with a simpler syntax.
3. **Fetch API**: A modern, built-in method for making HTTP requests with support for promises.

## Learn More

Watch these videos about:

- [XMLHttpRequest](https://www.youtube.com/watch?v=4K33w-0-p2c&t=1s)

- [Fetch API](https://www.youtube.com/watch?v=23hrM4saaMk&t=7s)

- [Axios](https://www.youtube.com/watch?v=qM4G1Ai2ZpE)

### You're now equipped with different ways to fetch data from APIs! 🚀 Keep experimenting and choosing the best tool for your needs! 💻