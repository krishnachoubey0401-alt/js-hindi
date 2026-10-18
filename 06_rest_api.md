# REST API

## 1. Short Notes (Quick Revision)

- **REST API:** Client aur server ke beech communication ka way.
- **HTTP:** Client aur server ke beech requests aur responses bhejne ke liye use hota hai.
- **HTTP Methods:** Resource par action batate hain.
- **Resources:** Data, jaise users, products ya orders.
- **JSON:** Data exchange karne ka common format.

## 2. REST API Kaise Kaam Karti Hai?

Client request bhejta hai, server use process karta hai aur response return karta hai.

Example: Shopping app mein products dekhna ya order create karna.

| Method | Purpose |
|---|---|
| `GET` | Data lena |
| `POST` | Data create/submit karna |
| `PUT` | Resource replace karna |
| `PATCH` | Kuch data update karna |
| `DELETE` | Resource delete karna |

Example endpoint: `GET /products`

Iska purpose server se products ki information lena hai.

## 3. Interview Answer (Simple English)

A REST API is a way for clients and servers to communicate over HTTP. 
It follows REST principles and uses HTTP methods like GET, POST, PUT, 
PATCH, and DELETE to perform operations on resources. It commonly uses 
JSON to exchange data between the client and server.

## 4. Important Point

Har HTTP API REST API nahi hoti. REST API ko REST principles follow karne hote hain.

------------------------------------------------------------------------------------------------
# Express.js — GET Routes & Route Parameters

## 1. Short Notes (Quick Revision)

- `app.get()` — GET request handle karta hai.
- `req.params` — URL ke route parameters access karta hai.
- `Number()` — Value ko number mein convert karta hai.
- `find()` — Array mein pehla matching element return karta hai.
- `res.json()` — JSON response send karta hai.
- `app.route()` — Same path par multiple HTTP methods define karta hai.

## 2. GET Routes

```js
app.get("/api/users", (req, res) => {
  return res.json(users);
});
```

Saare users ka data return karta hai.

```js
app.get("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);
  const user = users.find((user) => user.id === id);
  return res.json(user);
});
```

- `:id` — Dynamic route parameter.
- `req.params.id` — URL se ID milti hai.
- `Number()` — ID ko number mein convert karta hai.
- `find()` — Matching user search karta hai.
- `res.json(user)` — User ka data response mein bhejta hai.

## 3. Arrow Function & `find()`

```js
(user) => user.id === id
```

Ye arrow function hai. Ismein `user` parameter hai aur expression ka result automatically return hota hai.

Iska equivalent:

```js
(user) => {
  return user.id === id;
}
```

`find()` ko ye function har element ke liye check karne ke liye diya jata hai.

## 4. Same Path par Multiple Methods

```js
app.route("/api/users/:id")
  .patch((req, res) => {
    res.json({ status: "pending" });
  })
  .delete((req, res) => {
    res.json({ status: "pending" });
  });
```

Ek hi URL path par PATCH aur DELETE requests handle hoti hain.

## 5. Interview Answer (Simple English)

**What are route parameters in Express.js?**

Route parameters are dynamic values in a URL. We can access them using 
`req.params`. For example, `/api/users/:id` allows us to access a user's ID using `req.params.id`.