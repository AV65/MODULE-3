# Lesson 2 - Using Postman to Test API Endpoints

<div style="text-align:center;">
    <img src="https://mms.businesswire.com/media/20230322005274/en/761650/22/postman-logo-vert-2018.jpg" alt="Postman Illustration" style="width:30%;">
</div>

## Learning Objectives

- Understand what Postman is and why it's important for API testing.
- Learn how to send different types of HTTP requests using Postman.
- Explore how Postman can be used to test and debug APIs.

## What is Postman? 🤔

Postman is a popular API client that allows developers to test, design, and document APIs efficiently. It’s like a web browser but specialized for interacting with APIs. Instead of loading web pages, it allows you to send HTTP requests to servers and receive responses, helping developers test APIs easily without writing any code.

Postman is particularly useful when developing or testing APIs because:
- It lets you simulate API requests and see responses.
- You can easily test various HTTP methods like `GET`, `POST`, `PUT`, and `DELETE`.
- Postman helps debug APIs by showing you detailed response messages, including error codes.

Watch this [video](https://www.youtube.com/watch?v=VywxIQ2ZXw4) for a quick introduction to Postman.

---

## Getting Started with Postman

### Step 1: Install Postman

1. **Download Postman**: Visit [Postman's official website](https://www.postman.com/downloads/) and download the version suitable for your operating system.
2. **Install Postman**: Follow the installation instructions for your device.
3. **Sign in** (optional): You can create a free account to save your collections, environments, and API tests. However, you can also use Postman without an account.

### Step 2: Open Postman and Understand the Interface

When you open Postman, you will see the following sections:

1. **Request Builder**: The central part of Postman, where you can enter the URL and configure the type of HTTP request.
2. **Request Types**: Options for GET, POST, PUT, DELETE, etc.
3. **Response Pane**: This is where you’ll see the result of your request. It includes the status code, headers, and body of the response.
4. **History & Collections**: On the left, you’ll see saved requests and collections, allowing you to organize your tests.

---

## Testing a `GET` Request

Let’s start with testing a simple API using the `GET` method. The `GET` request is used to retrieve data from a server.

### Example: Fetching Meals using `GET`

We'll use the **MealDB** API to fetch a list of meals containing "rice" in the name.

1. **Enter the URL**: 
   - Copy and paste this URL into Postman’s request field:  
   `https://www.themealdb.com/api/json/v1/1/search.php?s=rice`

2. **Set the Request Type**: 
   - Select `GET` from the dropdown next to the URL field.

3. **Click Send**: 
   - Press the **Send** button to submit the request.

4. **Review the Response**:
   - You’ll see the API’s response, which contains meal details. The response format is JSON (JavaScript Object Notation). It contains the meal name, image, instructions, and more.

Here’s an example of the response structure:
```json
{
  "meals": [
    {
      "idMeal": "52772",
      "strMeal": "Chicken Congee",
      "strInstructions": "Put the rice into a pot, and boil...",
      "strMealThumb": "https://www.themealdb.com/images/media/meals/1529446352.jpg",
      "strYoutube": "https://www.youtube.com/watch?v=8qMupVzMxZE"
    }
  ]
}
```

---

## Testing a `POST` Request

Now let’s explore the `POST` method, which is used to send data to the server.

### Example: Sending Data Using `POST`

Imagine we have an API that accepts user registration. The API endpoint is `https://api.example.com/users/register`. Here’s how you can test it using Postman:

1. **Enter the URL**:  
   `https://api.example.com/users/register`

2. **Set the Request Type**:  
   Select `POST` from the dropdown.

3. **Add Data to the Body**:
   - Click on the **Body** tab.
   - Select **raw** and set the data type to **JSON**.
   - Enter the following JSON data:
   ```json
   {
     "username": "john_doe",
     "email": "john@example.com",
     "password": "password123"
   }
   ```

4. **Click Send**:  
   Postman will send the data to the API, simulating a user registration.

5. **Review the Response**:
   - A successful response might return a message like:
   ```json
   {
     "message": "User registered successfully!"
   }
   ```

---

## Exploring More HTTP Methods in Postman

1. **PUT Request**: Use this when you need to update data on the server. For example, you could update user information.
2. **DELETE Request**: Use this when you need to remove data from the server. For example, deleting a user's account.

---

## Common HTTP Status Codes

When testing APIs in Postman, you’ll encounter various status codes:

- **200 OK**: The request was successful, and the server returned the expected result.
- **201 Created**: A new resource was successfully created (often after a POST request).
- **400 Bad Request**: The request was malformed or had incorrect data.
- **401 Unauthorized**: Authentication is required (e.g., API key missing).
- **404 Not Found**: The requested resource was not found.
- **500 Internal Server Error**: There was an error on the server side.

---

## Learn More

Watch this [video](https://www.youtube.com/watch?v=tBhPTk5lksc) to see how to use POSTMAN to test TheMealDB API. You can visit TheMealDB website using this [LINK](https://www.themealdb.com/api.php)


---


### You're on your way to mastering API testing with Postman! 🚀 Keep practicing and improving! 👩‍💻👨‍💻

