# Modules in Node.js (CommonJS)

## 1. Module Kya Hota Hai?

Module ek separate file hoti hai
jisme hum code likhte hain.

Isse code ko alag-alag files mein
organize kar sakte hain aur zaroorat
padne par reuse kar sakte hain.

**Example:**
- `math.js` → calculation ka code
- `app.js` → main file, jahan `math.js`
  ka code use hoga

## 2. Modules Ki Types

- **Built-in:** Node.js ke saath aate hain,
  jaise `fs`, `http`.
- **Local:** Hum khud banate hain,
  jaise `math.js`.
- **Third-party:** npm se install karte hain,
  jaise `express`.

## 3. Module Export Aur Import
## Kyun Karte Hain?

Ek file ka code doosri file mein
automatically available nahi hota.

CommonJS mein:
- `module.exports` se code export karte hain.
- `require()` se code import karte hain.

## 4. Practical Example

### Step 1: `math.js` Naam Ki File Banao

```js
const add = (a, b) => {
  return a + b;
};

module.exports = add;
```

**Explanation:**

- `add` function do numbers ko add karta hai.
- `module.exports = add;` function ko
  doosri file ke liye export karta hai.
- Yahan `add()` call nahi kiya;
  function khud export kiya.

### Step 2: Usi Folder Mein `app.js` Banao

```js
const add = require("./math");

console.log(add(2, 3));
```

**Explanation:**

- `require("./math")` `math.js` se
  exported value leta hai.
- `./` current folder ko refer karta hai.
- `const add` mein imported function
  store hota hai.
- `add(2, 3)` function ko call karta hai.

**Output:**

```text
5
```

### Step 3: Terminal Mein Run Karo

```bash
node app.js
```

## Important Points

- Is example mein dono files
  same folder mein honi chahiye.
- CommonJS mein `module.exports` aur
  `require()` use hote hain.
- Har file ka apna module scope hota hai.
- `module.exports = add;` poora function
  export karta hai.
- `module.exports = { add };` ek object
  export karta hai, jise import karke
  `add` property use kar sakte hain.

## 5. Interview Answer (Simple English)

**Q: What are modules in Node.js?**

Modules are separate files used to
organize and reuse code.

Node.js supports built-in, local,
and third-party modules.

In CommonJS, `module.exports` is used
to export code, and `require()` is used
to import it into another file.

Modules make applications easier
to maintain.

---

**Remember:**

`Create file → Write code → Export → Import → Use`