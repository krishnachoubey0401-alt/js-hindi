# 03. HTTP Methods

## 1. Short Notes (Quick Revision)

HTTP Methods batate hain ki client server se kya action karwana chahta hai.

| Method | Use |
|---|---|
| `GET` | Data read karna |
| `POST` | Data submit ya create karna |
| `PUT` | Existing resource ko replace karna |
| `PATCH` | Resource ka kuch part update karna |
| `DELETE` | Resource delete karne ki request |

## 2. `req.method` in Node.js

`req.method` se pata chalta hai ki client ne kaunsa HTTP method use kiya hai.

```js id="a4f9jd"
const http = require("http");

const server = http.createServer((req, res) => {
  if (req.method === "GET") {
    return res.end("GET request received");
  }

  res.end("Other request received");
});

server.listen(8000, () => {
  console.log("Server started");
});
```

Browser se `http://localhost:8000` open karoge, toh `GET request received` milega.

## 3. Important Differences

**PUT vs PATCH**
- `PUT` — Resource ko generally poori tarah replace karta hai.
- `PATCH` — Resource ke selected fields update karta hai.

**GET vs POST**
- `GET` — Data retrieve karne ke liye.
- `POST` — Data submit ya create karne ke liye commonly use hota hai.

## 4. Safe vs Idempotent

- **Safe:** Request ka intended purpose server ka data change karna nahi hota.
- **Idempotent:** Same request baar-baar karne par intended final effect same rehta hai.

| Method | Safe? | Idempotent? |
|---|---|---|
| GET | Yes | Yes |
| POST | No | Not guaranteed |
| PUT | No | Yes |
| PATCH | No | Not guaranteed |
| DELETE | No | Yes |

Ye standard HTTP semantics hain. Actual result API ke 
implementation par bhi depend kar sakta hai.

## 5. Important Points

- `GET` ka use data change karne ke liye nahi karna chahiye.
- `POST` hamesha naya record create kare, ye zaroori nahi.
- HTTP method aur URL milkar request ka purpose define karte hain.

## 6. Interview Answer (Simple English)

**What are HTTP methods?**

HTTP methods define the action a client wants to perform on a 
resource. GET retrieves data, POST submits data, PUT replaces a resource, 
PATCH partially updates it, and DELETE requests its removal.

**What is the difference between PUT and PATCH?**

PUT generally replaces the entire resource, while PATCH
 updates only selected parts of it.