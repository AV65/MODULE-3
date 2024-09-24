# Lesson 5 - Understanding `async` and `await` in JavaScript ⏳

## Learning Objectives

- Understand what `async` and `await` are in JavaScript.
- Learn how to use `async` and `await` to handle asynchronous operations.
- Explore examples to see how `async` and `await` work in practice.

## What are `async` and `await`?

JavaScript is a language that runs in the browser and handles multiple tasks at once. Sometimes, you need to wait for one task to finish before starting another. This is where `async` and `await` come in. They make it easier to work with asynchronous operations, allowing you to write code that looks more like traditional, synchronous code.

### `async` Keyword

The `async` keyword is used to declare an asynchronous function. When a function is declared with `async`, it automatically returns a promise. This means that the function will always return a value, but it might take some time to do so.

### `await` Keyword

The `await` keyword can only be used inside an `async` function. It tells the function to wait for a promise to resolve (finish) before moving on to the next line of code. This makes your code easier to read and write because it looks more like traditional, step-by-step code.

## Why Use `async` and `await`?

- **Readable Code**: `async` and `await` make asynchronous code look and behave like synchronous code, which is easier to read and understand.
- **Error Handling**: It simplifies error handling when working with promises.
- **Avoid Callback Hell**: Helps avoid the deeply nested callbacks known as "callback hell."

## Example: Using `async` and `await`

### Traditional Promise-Based Approach

```javascript
const fetchData = () => {
  return fetch('https://api.example.com/data')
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
};

fetchData();

```

### `async` and `await` Approach

```javascript
const fetchData = async () => {
  try {
    const response = await fetch('https://api.example.com/data');
    if (!response.ok) {
      throw new Error('Network response was not ok');
    }
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error('Error:', error);
  }
};

fetchData();
```

### Detailed Explanation

1. **Declare the Async Function**:
   - `async function fetchData() { ... }`: Declares an asynchronous function.

2. **Use `await` to Fetch Data**:
   - `const response = await fetch('https://api.example.com/data');`: Waits for the fetch request to complete and assigns the response to the variable `response`.

3. **Check Response and Parse JSON**:
   - `if (!response.ok) { throw new Error('Network response was not ok'); }`: Checks if the response is okay. If not, it throws an error.
   - `const data = await response.json();`: Waits for the response to be parsed as JSON and assigns it to the variable `data`.

4. **Handle Errors**:
   - `catch (error) { console.error('Error:', error); }`: Catches any errors that occur during the fetch or JSON parsing and logs them to the console.

## Additional Examples

### Example: Fetching User Data

```javascript
const fetchUserData = async () => {
  try {
    const response = await fetch('https://api.example.com/user');
    if (!response.ok) {
      throw new Error('Network response was not ok');
    }
    const user = await response.json();
    console.log(user);
  } catch (error) {
    console.error('Error fetching user data:', error);
  }
};

fetchUserData();
```

### Example: Sequential Asynchronous Operations

Sometimes, you might need to perform multiple asynchronous operations in sequence.

```javascript
const fetchMultipleData = async () => {
  try {
    const response1 = await fetch('https://api.example.com/data1');
    const data1 = await response1.json();
    console.log('Data 1:', data1);

    const response2 = await fetch('https://api.example.com/data2');
    const data2 = await response2.json();
    console.log('Data 2:', data2);
  } catch (error) {
    console.error('Error:', error);
  }
};

fetchMultipleData();
```

## Key Terms

1. **`async`**: A keyword used to declare an asynchronous function that returns a promise.
2. **`await`**: A keyword that pauses the execution of an async function, waiting for a promise to resolve.
3. **Promise**: An object representing the eventual completion or failure of an asynchronous operation.

## Learn More

- Check out this [video](https://drive.google.com/file/d/1ivlAmGRIOmpTG9Z7wKnDJrzS-lmaJCBC/view?usp=drive_link) by ByteGrad on how to use Fetch API.

- Then watch this [video](https://drive.google.com/file/d/1GQLPYMrl-B9StT_yN9-yAeSRGu2RR0C_/view?usp=drive_link) where he uses `async` and `await`. This video will illustrate the difference between using Traditional Fetch API and the modern format of using Fetch API with `async` and `await`.

### You're on your way to mastering asynchronous programming with `async` and `await`! 🚀 Keep experimenting and integrating! 💻