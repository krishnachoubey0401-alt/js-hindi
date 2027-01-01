# 01. HTTP Server & Request Logging

## 1. Short Notes (Quick Revision)

- `http` — HTTP server banane ke liye.
- `createServer()` — Server create karta hai.
- `req` — Client ki request ki information.
- `res` — Client ko response bhejne ke liye.
- `res.end()` — Response complete karta hai.
- `listen()` — Server ko specified port par start karta hai.
- `fs.appendFile()` — File mein data add karta hai.
- Request logging — Request ka method, URL aur time save karna.

## 2. Basic HTTP Server

Node.js ke built-in `http` module se server bana sakte hain.

```js
const http = require("http");

const server = http.createServer((req, res) => {
  res.end("Hello from server");
});

server.listen(8000, () => {
  console.log("Server started");
});
```

**Run:** `node app.js`

Browser mein open karo: `http://localhost:8000`

**Output:** `Hello from server`

- `createServer()` request aane par callback run karta hai.
- `req` mein request ki information hoti hai.
- `res.end()` client ko response bhejta hai.
- `listen(8000)` port 8000 par server start karta hai.

## 3. Request Logging

Request logging se pata chalta hai ki server par kab aur kis URL ki request aayi.

`fs.appendFile()` file mein naya data add karta hai. File na ho, toh use create bhi kar sakta hai.

### Practical Example

**File: `app.js`**

```js
const http = require("http");
const fs = require("fs");

const server = http.createServer((req, res) => {
  const log = `${new Date().toLocaleString()} : ${req.method} ${req.url}\n`;

  fs.appendFile("loginfo.txt", log, (err) => {
    if (err) {
      console.error(err);
      res.statusCode = 500;
      res.end("Internal Server Error");
      return;
    }

    res.end("Hello from server");
  });
});

server.listen(8000, () => {
  console.log("Server started");
});
```

**Run:** `node app.js`

Browser mein `http://localhost:8000` open karo.

`loginfo.txt` file mein kuch aisa save hoga:

```text
10/12/2026, 5:00:00 PM : GET /
```

**Important lines:**
- `req.method` — Request method, jaise `GET`.
- `req.url` — Requested URL.
- `new Date()` — Current date aur time.
- `\n` — Har log entry ko next line par rakhta hai.
- `err` — File mein data save karte waqt error check karta hai.

## 4. Important Points

- `http` aur `fs`, Node.js ke built-in modules hain.
- Server band karne ke liye terminal mein `Ctrl + C` dabao.
- `res.end()` se response complete karna zaroori hai.
- Browser refresh karne par ek aur request log ho sakti hai.

## 5. Interview Answer (Simple English)

**What is an HTTP server in Node.js?**

An HTTP server handles client requests and sends responses. Node.js 
provides the built-in `http` module to create a server using `http.createServer()`.

**What is request logging?**

Request logging records details such as the request method,
 URL, and time. In Node.js, we can use the `fs` module to save 
 these details in a file.

# 02. Basic HTTP Routing

## 1. Short Notes (Quick Revision)

- **Routing** — URL ke according response dena.
- `req.url` — Requested URL batata hai.
- `switch-case` — Different URLs handle karne ke liye.
- `404 Not Found` — Jab requested route available na ho.

## 2. Routing Kya Hai?

Routing ka matlab hai ki user jis URL ko request kare,
 server uske according response bheje.

Example:
- `/` → Home Page
- `/contact` → Contact Page
- `/about` → About Page

## 3. Practical Example

**File: `app.js`**

```js
const http = require("http");

const server = http.createServer((req, res) => {
  switch (req.url) {
    case "/":
      res.end("Home Page");
      break;

    case "/contact":
      res.end("Contact Page");
      break;

    case "/about":
      res.end("About Page");
      break;

    default:
      res.statusCode = 404;
      res.end("404 Not Found");
  }
});

server.listen(8000, () => {
  console.log("Server started on port 8000");
});
```

**Run:** `node app.js`

Browser mein try karo:

| URL | Response |
|---|---|
| `localhost:8000/` | Home Page |
| `localhost:8000/contact` | Contact Page |
| `localhost:8000/about` | About Page |
| `localhost:8000/help` | 404 Not Found |

## 4. Important Points

- `switch` URL check karta hai.
- `break` current case ko end karta hai.
- `default` tab chalta hai jab koi case match nahi hota.
- `404` ka matlab requested resource nahi mila.
- `req.url` mein query string bhi ho sakti hai. Isliye
 `/contact?name=Sam`, `/contact` se match nahi karega.

Agar sirf URL ka path chahiye:

```js
const path = new URL(
  req.url,
  "http://localhost:8000"
).pathname;
```

Ab `path` ki value `/contact` hogi, chahe URL mein query string bhi ho.

## 5. Interview Answer (Simple English)

**What is routing in Node.js?**

Routing is the process of handling client requests based on their URLs. 
In Node.js, we can use `req.url` and conditional statements like `if-else` 
or `switch-case` to handle different routes.

# 03. FS Module (File System)

## Short Notes (Quick Revision)

Node.js mein `fs` module se files aur folders ke saath kaam karte hain.

```js
const fs = require("fs");
```

## 1. Create / Overwrite a File

```js
fs.writeFile("a.txt", "Hello", (err) => {});
```

## 2. Add Text at the End

```js
fs.appendFile("a.txt", " World", (err) => {});
```

## 3. Read a File

```js
fs.readFile("a.txt", "utf-8", (err, data) => {});
```

## 4. Delete a File (Permanent)

```js
fs.unlink("a.txt", (err) => {});
```

## 5. Rename a File

```js
fs.rename("a.txt", "b.txt", (err) => {});
```

## 6. Make a Folder

```js
fs.mkdir("notes", (err) => {});
// { recursive: true } = folder already exists hone par bhi error nahi aayega
```

## 7. List Files in a Folder

```js
fs.readdir("notes", (err, files) => {});
// files = array of names
```

## Error Check

Har callback ke andar sabse pehle error check karte hain:

```js
if (err) return console.log(err.message);
```

## Sync vs Async

- `writeFileSync()` — blocks, next line wait karti hai.
- `writeFile()` — non-blocking, callback later run hota hai.
- `fs/promises` — `await` aur `try...catch` ke saath use hota hai.

## Path

```js
const path = require("path");

path.join(__dirname, "a.txt");
// current JS file ke next to file ka path
```

## Common Errors

- `ENOENT` — File ya folder nahi mila.
- `EEXIST` — File ya folder already exists.
