# MongoDB + Mongoose — Revision Notes

## Quick Revision

- **MongoDB:** NoSQL document database.
- **Mongoose:** Node.js se MongoDB use karne wali library.
- **Schema:** Data ka structure aur rules.
- **Model:** Database operations karne ka interface.
- **CRUD:** Create, Read, Update, Delete.

## 1. MongoDB kya hai aur kyun use karte hain?

MongoDB ek NoSQL database hai jo data ko **BSON documents** mein store karta hai. BSON, JSON jaisa hota hai, lekin kuch additional data types bhi support karta hai.

Example document:

```js
{
  firstName: "Rahul",
  email: "rahul@example.com",
  jobTitle: "Developer"
}
```

MongoDB kyun use karte hain?

- Data ko permanently store aur manage karne ke liye.
- Large datasets mein data search aur filter karne ke liye.
- Data ko update aur delete karne ke liye.
- Multiple users aur application requests ke saath data manage karne ke liye.
- Indexes ki help se queries ko fast karne ke liye.

### JSON file vs MongoDB

JSON file mein bhi data store ho sakta hai. Lekin jaise-jaise application badi hoti hai, data search, concurrent updates, indexing aur reliable data management ke liye database useful hota hai.

**Example:** Teri Express API mein pehle users `MOCK_DATA.json` se aa rahe the. Ab `User.find()` MongoDB se users laata hai.

## 2. Database, Collection aur Document

- **Database:** Data ko organize karne ka container.
- **Collection:** Related documents ka group; relational database ki table se roughly compare kar sakte hain.
- **Document:** Ek individual record; roughly ek table row jaisa.

Example:

`youtube-app-1` → database

`users` → collection

Rahul ka record → document

MongoDB mein documents ke fields ek jaise hona zaroori nahi, lekin Mongoose schema ke through apne model ka structure define kar sakte hain.

## 3. Mongoose kya hai?

Mongoose ek **ODM (Object Data Modeling) library** hai. Ye Node.js application aur MongoDB ke beech kaam karna easy banati hai.

Isse hum schema define kar sakte hain, validation laga sakte hain aur database operations perform kar sakte hain.

```js
const mongoose = require("mongoose");
```

## 4. Schema banana

```js
const userSchema = new mongoose.Schema({
  firstName: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
    unique: true,
  },
}, { timestamps: true });
```

- `type: String` — text field.
- `required: true` — field required hai.
- `unique: true` — database unique index duplicate values ko rokta hai.
- `timestamps: true` — `createdAt` aur `updatedAt` manage hote hain.

**Yaad rakh:** `unique` normal validator nahi hai. Unique index create hona zaroori hai.

## 5. Model banana

```js
const User = mongoose.model("user", userSchema);
```

Model schema ko use karke documents create, read, update aur delete karta hai.

Mongoose normally `"user"` model ke liye `users` collection use karta hai.

## 6. MongoDB se connect karna

```js
mongoose.connect(
  "mongodb://127.0.0.1:27017/youtube-app-1"
);
```

- `127.0.0.1` — local computer.
- `27017` — MongoDB ka default port.
- `youtube-app-1` — database ka naam.

Production mein connection string environment variable mein rakho aur credentials ko secret rakho.

## 7. CRUD Operations

### Create — Naya document

```js
const user = await User.create({
  firstName: "Rahul",
  email: "rahul@example.com",
});
```

Document save hota hai aur saved document return hota hai.

### Read — Saare documents

```js
const users = await User.find({});
```

Empty filter `{}` sabhi matching documents return karta hai.

### Read — ID se document

```js
const user = await User.findById(id);
```

User na mile toh result `null` ho sakta hai. Invalid ID par error aa sakta hai.

### Update — Document badalna

```js
const user = await User.findByIdAndUpdate(
  id,
  { lastName: "Sharma" },
  { new: true, runValidators: true }
);
```

- `new: true` — updated document return karta hai.
- `runValidators: true` — update par schema validators run karta hai.

### Delete — Document hatana

```js
const user = await User.findByIdAndDelete(id);
```

Deleted document return hota hai; match na mile toh `null`.

## 8. Express ke saath kaise kaam karta hai?

Typical flow:

1. Client request bhejta hai.
2. Express route request handle karta hai.
3. Middleware body parse karta hai.
4. Mongoose model database operation karta hai.
5. Server response bhejta hai.

Form data ke liye:

```js
app.use(express.urlencoded({ extended: false }));
```

JSON request body ke liye:

```js
app.use(express.json());
```

## 9. Important HTTP responses

- `200` — Request successful.
- `201` — Naya document create hua.
- `400` — Request ya input invalid hai.
- `404` — Requested user nahi mila.
- `409` — Duplicate email jaisa conflict.
- `500` — Unexpected server error.

Har async database operation ke errors handle karo. Update/delete se pehle ya baad mein check karo ki document mila bhi tha ya nahi.

## Interview Answer (Simple English)

MongoDB is a NoSQL document database that stores data in BSON documents. We use it to persist, query, and manage application data. Mongoose is an ODM library that helps Node.js applications define schemas and perform database operations through models.