# Express.js Middleware

## 1. Short Notes (Quick Revision)

- **Middleware** is a function that runs during the request-response cycle.
- `app.use()` registers middleware in an Express application.
- `req` contains request information; `res` is used to send a response.
- `next()` passes control to the next middleware or route handler.
- Middleware can log requests, validate data, authenticate users and handle errors.
- Middleware generally executes in the order it is registered.
- If middleware neither sends a response nor passes control onward, the request may hang.

---

## 2. What Is Middleware?

Middleware is a function that can access the incoming request (`req`), 
the response (`res`), and the `next` function.

It runs as part of request processing and can:

- Execute code.
- Read or modify request and response objects.
- End the request-response cycle by sending a response.
- Pass control to the next middleware using `next()`.
- Pass an error to Express using `next(err)`.

**Example:** Before returning users' data, middleware can 
check whether a request is authenticated.

## 3. Basic Syntax

```js
app.use((req, res, next) => {
  console.log("Middleware executed");
  next();
});
```

- `app.use()` — registers middleware.
- `req` — incoming request details.
- `res` — response object.
- `next()` — continues processing.

### What happens if we don't call `next()`?

Middleware must either end the response or pass control onward. 
Otherwise, the request may remain pending.

```js
app.use((req, res, next) => {
  console.log("Request received");
  next();
});
```

Here, `next()` allows Express to continue to the next applicable handler.

---

## 4. How Middleware Works

Typical request flow:

1. A client sends an HTTP request.
2. Express runs matching middleware in registration order.
3. Each middleware performs its task.
4. `next()` passes control to the next applicable handler.
5. A route handler sends the response.

```text
Client Request
      ↓
Logging Middleware
      ↓
Authentication Middleware
      ↓
Route Handler
      ↓
Client Response
```

This is a conceptual example. Actual execution depends on the 
registered middleware, route matching and whether a handler 
ends the response or passes control onward.

## 5. Types of Middleware

### A. Application-Level Middleware

Registered on the Express application using `app.use()` 
or methods such as `app.get()`.

```js
app.use((req, res, next) => {
  console.log(req.method, req.path);
  next();
});
```

### B. Route-Level Middleware

Runs only for a particular route or set of routes.

```js
app.get(
  "/profile",
  (req, res, next) => {
    console.log("Checking profile request");
    next();
  },
  (req, res) => {
    res.send("Profile page");
  }
);
```

### C. Built-in Middleware

Express provides middleware for common tasks.

```js
app.use(express.json());
app.use(express.urlencoded({ extended: false }));
```

- `express.json()` — parses incoming JSON request bodies.
- `express.urlencoded()` — parses URL-encoded form bodies.

Register body-parsing middleware **before routes** that need the parsed `req.body`.

### D. Error-Handling Middleware

Uses four parameters: `err`, `req`, `res`, and `next`.

```js
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: "Internal Server Error" });
});
```

Register error-handling middleware after the routes and middleware whose 
errors it should handle. In real applications, avoid exposing 
sensitive error details to clients.

---

## 6. Practical Example: Request Logging

```js
const fs = require("fs");

app.use((req, res, next) => {
  const log = `${Date.now()} : ${req.ip} : ${req.method} : ${req.path}\n`;

  fs.appendFile("./log.txt", log, (err) => {
    if (err) {
      return next(err);
    }

    next();
  });
});
```

**How it works:**

- `Date.now()` — current timestamp in milliseconds.
- `req.ip` — IP address reported by Express.
- `req.method` — HTTP method, such as `GET` or `POST`.
- `req.path` — URL path, such as `/api/users`.
- `fs.appendFile()` — appends the log entry without replacing existing 
     file content.
- `next(err)` — passes a logging error to error-handling middleware.
- `next()` — continues normal request processing when logging succeeds.

This example waits for the file operation before continuing. For a 
production application, consider whether a logging failure should 
block the request and use a proper logging system if needed.

---

## 7. Middleware Order and Path Matching

Middleware generally executes in the order it is registered.

```js
app.use("/api", (req, res, next) => {
  console.log("API request");
  next();
});

app.get("/api/users", (req, res) => {
  res.json([]);
});
```

The middleware runs for matching paths under `/api`, including `/api/users`.

If middleware sends a response without calling `next()`, later handlers do not run for that request.

**Remember:** Register middleware before the routes that need it.

---

## 8. Common Mistakes

- **Forgetting `next()`:** the request may hang if no response is sent.
- **Not sending a response:** a request can remain pending if control is not passed onward.
- **Wrong registration order:** routes may run before middleware that they depend on.
- **Ignoring errors:** always consider errors from asynchronous operations.
- **Calling `next()` more than once:** can cause unexpected behavior.
- **Confusing `next()` and `next(err)`:** the first continues normal processing; 
the second passes control to error handling.

---

## 9. Interview Answer (Simple English)

**What is middleware in Express.js?**

Middleware is a function that runs during the request-response cycle. 
It can access the request and response objects, execute logic, and pass 
control to the next handler using `next()`. Middleware is commonly used 
for logging, authentication, request validation, and error handling.