# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**

A server is a computer that receives requests from clients and sends back responses to the client. A client sends a request to the server containing the method, URL, and headers. The method is the type of action being requested, the URL is the address of the resource being requested, also known as the endpoint, the headers describe how to interpret the message, and the body is mostly used with POST and PATCH and includes metadata sent with the request, but a request does not always have a body. The server receives and processes the request, and then the server sends a response which includes the status code, headers, and body. The status code is a number indicating the result of the request, and the body is the metadata being sent back, which can be an image or JSON.

Imagine you are at a coffee shop: your customer would be your client, the barista would be the server, and when the customer makes an order, it’s like sending an HTTP request. The beverage would be the HTTP response, and the menu would be the API endpoints because it specifies what the customer would request or order.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**

In Express, `middleware` processes incoming `HTTP Requests` and consists of functions that run before the `controller` and can check or modify the request, handle authentication, or do other tasks. Whereas a `controller` is a callback function that acts like an “if,” and if a client’s request matches the request in the controller function, it will be invoked, the request will be read, and it will send a response back to the client. `next()` allows you to pass the request to the next middleware or controller in the chain instead of leaving the request hanging.

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**

It is dangerous to use API keys in the frontend because they will be exposed. If we did, users could use the developer tools to view the key and abuse it. Instead, we want to put it in our backend so that it is not visible to the client’s view. Furthermore, we would want to store our key in a `.env` file using the dotenv module so that our key has even more security and is private. For example, if we were to push our changes onto GitHub, our `.env` would be ignored while everything else is uploaded.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**

I would first check if bookmarks exists and 1 in bookmarks exists, i would then check. 