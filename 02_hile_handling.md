# File Handling in Node.js

## 1. What is File Handling?

File Handling ka matlab hai files ke saath
kaam karna, jaise file create, read, write,
update aur delete karna.

Iska use application mein data ko file mein
store karne aur zaroorat padne par wapas
read karne ke liye hota hai.

## 2. `fs` Module

Node.js ka built-in `fs` (File System) module
files aur directories ke saath kaam karne
ke liye use hota hai.

```js
const fs = require("fs");
```

Yahan `require("fs")` Node.js ke File System
module ko import karta hai. Ye built-in hai,
isliye ise npm se install nahi karna padta.

## 3. Important Methods

**`fs.readFile()` — Read**

File ka content asynchronously read karta hai.
Result callback ke through milta hai.

**`fs.writeFile()` — Write / Overwrite**

File mein content write karta hai. File nahi
hai toh create ho jaati hai. File pehle se hai,
toh default behaviour mein purana content
overwrite ho jaata hai.

**`fs.appendFile()` — Add Content**

File ke end mein naya content add karta hai.
File exist nahi karti, toh create ho jaati hai.

**`fs.unlink()` — Delete**

File ko delete karta hai. Iska use carefully
karna chahiye, kyunki deleted file ko recover
karna hamesha possible nahi hota.

## 4. Practical Example

### Step 1: `app.js` File Banao

Apne project folder mein `app.js` banao
aur ye code likho:

```js
const fs = require("fs");

fs.writeFile("notes.txt", "Hello Node.js!", (err) => {
  if (err) {
    console.log("Error writing file:", err);
    return;
  }

  console.log("File written successfully!");

  fs.readFile("notes.txt", "utf8", (err, data) => {
    if (err) {
      console.log("Error reading file:", err);
      return;
    }

    console.log("File content:", data);
  });
});
```

### Code Explanation

- `require("fs")` File System module import karta hai.
- `writeFile()` `notes.txt` mein content likhta hai.
- `(err) => { ... }` callback hai, jo operation complete hone par execute hota hai.
- Agar `err` milta hai, toh error handle hota hai.
- `return` callback ko aage execute hone se rokta hai.
- `readFile()` file ka content read karta hai.
- `"utf8"` content ko readable text string banata hai.

### Expected Output

```text
File written successfully!
File content: Hello Node.js!
```

Is process mein pehle file write hoti hai.
Uske successful hone ke baad hi file read hoti hai.

### Step 2: Terminal Mein Run Karo

```bash
node app.js
```

Run karne par same folder mein `notes.txt`
file create hogi. Uske andar ye content hoga:

```text
Hello Node.js!
```

### Step 3: `appendFile()` Use Karo

Ab `app.js` ka code is example se replace
karke run karo:

```js
const fs = require("fs");

fs.appendFile("notes.txt", "\nLearning File Handling!", (err) => {
  if (err) {
    console.log("Error appending file:", err);
    return;
  }

  console.log("Content added successfully!");
});
```

**Output:**

```text
Content added successfully!
```

Ab `notes.txt` mein ye content hoga:

```text
Hello Node.js!
Learning File Handling!
```

`appendFile()` purana content delete nahi karta.
Ye uske end mein naya content add karta hai.
Har baar run karne par naya content dobara add hoga.

### Step 4: `unlink()` Use Karo

File delete karne ke liye:

```js
const fs = require("fs");

fs.unlink("notes.txt", (err) => {
  if (err) {
    console.log("Error deleting file:", err);
    return;
  }

  console.log("File deleted successfully!");
});
```

**Output:**

```text
File deleted successfully!
```

Successful hone par `notes.txt` delete ho jayegi.
Is code ko tabhi run karna jab file delete karni ho.

## 5. Synchronous vs. Asynchronous

### Synchronous — `fs.readFileSync()`

Synchronous operation complete hone tak
JavaScript execution flow mein aage ka code
wait karta hai. Ise blocking kehte hain.

```js
const fs = require("fs");

const data = fs.readFileSync("notes.txt", "utf8");
console.log(data);
```

Yahan `console.log(data)` tabhi execute hoga
jab file read ho chuki hogi. Agar file read
karne mein error aaye, toh exception aa sakta hai.

### Asynchronous — `fs.readFile()`

Asynchronous operation ke wait karte waqt
Node.js doosre available work ko process kar
sakta hai. Result callback mein milta hai.

```js
const fs = require("fs");

fs.readFile("notes.txt", "utf8", (err, data) => {
  if (err) {
    console.log(err);
    return;
  }

  console.log(data);
});

console.log("Reading file...");
```

**Possible Output:**

```text
Reading file...
Hello Node.js!
```

Aksar `"Reading file..."` pehle print hota hai,
kyunki callback file read complete hone par
execute hota hai.

**Remember:** Asynchronous ka matlab ye nahi
ki result turant milta hai. Result operation
complete hone ke baad milta hai.

## 6. Handling Errors

File operations fail ho sakte hain, jaise file
exist na karna ya permission na milna.

Isliye callback mein error check karna zaroori hai:

```js
if (err) {
  console.log("Something went wrong:", err);
  return;
}
```

Agar error aaye, toh use handle karne ke baad
`return` callback ko aage execute hone se rokta hai.

## 7. Important Points

- `fs` Node.js ka built-in module hai.
- Async methods callbacks, promises ya `async/await` use kar sakte hain.
- `fs/promises` promise-based file operations deta hai.
- Server applications mein unnecessary synchronous file operations avoid karne chahiye, kyunki ye event loop ko block kar sakte hain.
- `writeFile()` default mein content overwrite karta hai, jabki `appendFile()` end mein content add karta hai.

## 8. Remember

- `readFile()` → Read
- `writeFile()` → Write / Overwrite
- `appendFile()` → Add content
- `unlink()` → Delete

## 9. Interview Answer (Simple English)

**Q: What is file handling in Node.js?**

File handling in Node.js means creating, reading, writing, updating, and deleting files. Node.js provides the built-in `fs` module for these operations. It supports synchronous and asynchronous methods. Asynchronous methods are generally preferred in server applications because they help avoid blocking the event loop while file operations are in progress.