# Express.js — HTTP Headers

## 1. Short Notes (Quick Revision)

- Headers are key-value pairs that provide extra information about an HTTP request or response.
- `req.headers` reads incoming request headers.
- `req.get()` reads a specific request header.
- `res.setHeader()` sets a response header.
- Request: Client → Server.
- Response: Server → Client.
- Custom headers can use `X-` prefix, but it is not mandatory.

## 2. What Are HTTP Headers?

Headers carry additional information along with an HTTP request or response.

Examples include browser information, content type and authentication details.

Headers are different from the body, which carries the main data.

## 3. Request Headers

Request headers are sent by the client to the server.

```js
app.get("/api/users", (req, res) => {
  console.log(req.headers);
  res.json(users);
});
```

- `req.headers` gives an object containing request headers.
- Header names are usually available in lowercase.

To read one specific header:

```js
console.log(req.get("user-agent"));
```

`user-agent` provides information about the client software making the request.

## 4. Response Headers

Response headers are sent by the server to the client.

```js
app.get("/api/users", (req, res) => {
  res.setHeader("X-MyName", "Krishnakant Ji");
  res.json(users);
});
```

- `res.setHeader(name, value)` sets a response header.
- `X-MyName` is the custom header name.
- `Krishnakant Ji` is its value.

You can check it in browser DevTools → Network → Response Headers.

## 5. Request vs Response Headers

**Request headers**
- Travel from client to server.
- Read using `req.headers`.
- Describe the incoming request.

**Response headers**
- Travel from server to client.
- Set using `res.setHeader()`.
- Provide information about the response.

## 6. Important Points

- Header names are case-insensitive.
- `res.json(users)` sends the response body.
- `res.setHeader()` sets a response header.
- The `X-` prefix is an older convention, not a requirement.
- Cross-origin browser requests may restrict which response 
headers JavaScript can read.

## 7. Interview Answer (Simple English)

HTTP headers are key-value pairs that provide additional information 
about an HTTP request or response. Request headers travel from the 
client to the server, while response headers travel from the server 
to the client. In Express.js, we can read request headers using 
`req.headers` and set response headers using `res.setHeader()`.

--------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------

# HTTP Status Codes — Express.js

## Quick Revision
Status code batata hai ki server par request ka result kya raha.

- `200` — Request successful
- `201` — Naya user/resource create hua
- `400` — Request mein problem hai
- `404` — Resource nahi mila
- `500` — Server ke andar error aaya

## Express mein kaise use karte hain?

```js
res.status(201).send("User created successfully");
```

- `res.status(201)` — response ka status set karta hai.
- `.send()` — client ko message bhejta hai.

JSON bhejna ho toh:

```js
res.status(400).json({
  msg: "All fields are required"
});
```

## Apne User Creation Code mein

1. Client POST request bhejta hai.
2. Middleware form data ko parse karke `req.body` mein rakhta hai.
3. `if` check karta hai ki koi required field missing toh nahi.
4. Field missing ho toh `400` response milta hai.
5. Sab fields hon toh user `users` array mein add hota hai.
6. `fs.writeFile()` data ko JSON file mein save karta hai.
7. File successfully save ho toh `201` response milta hai.

**Important:** Agar file save karte waqt error aaye, toh `500` response dena chahiye.

## Yaad rakhna

- `res.status()` status code set karta hai.
- `.json()` JSON response bhejta hai.
- `.send()` normal text ya doosra response bhej sakta hai.
- JavaScript case-sensitive hai: `.json()` sahi hai, `.JSON()` galat.

## Interview Answer (Simple English)

HTTP status codes tell the client whether a request was successful or failed. In Express, we use `res.status()` to set the status code and `.json()` or `.send()` to send the response.