# 04. Versioning in Node.js (Semantic Versioning)

## 1. Short Notes (Quick Revision)

Semantic Versioning (SemVer) mein version ka format hota hai:

`MAJOR.MINOR.PATCH`

Example: `4.18.2`

- **MAJOR (4):** Breaking changes.
- **MINOR (18):** New features, without breaking existing functionality.
- **PATCH (2):** Bug fixes, without breaking existing functionality.

## 2. Version Ranges

`package.json` mein version range decide karti hai ki kaunse package 
versions install ya update ho sakte hain.

| Symbol | Meaning |
|---|---|
| `4.18.2` | Exact version |
| `^4.18.2` | `4.x.x`, but below `5.0.0` |
| `~4.18.2` | `4.18.x`, but below `4.19.0` |
| `>=4.18.2` | Version 4.18.2 ya usse newer |
| `4.18.*` | `4.18` ke patch versions |

**Yaad rakho:** `^` aur `~` version ranges hain. Ye apne aap package 
update nahi karte; update ke liye npm command chalani pad sakti hai.

## 3. Important npm Commands

```bash
npm install express@4.18.2
```

Express ka specific version install karne ke liye.

```bash
npm list express
```

Installed Express version check karne ke liye.

```bash
npm update
```

Dependencies ko unki allowed version ranges ke according update karne ke liye.

## 4. package.json vs package-lock.json

- **`package.json`** — Project ki dependencies aur unki version ranges 
store karta hai.
- **`package-lock.json`** — Installed dependency tree ke exact resolved 
versions record karta hai, taaki installs zyada consistent rahein.

## 5. Important Points

- Breaking change aaye toh MAJOR version badhta hai.
- Backward-compatible feature aaye toh MINOR version badhta hai.
- Backward-compatible bug fix aaye toh PATCH version badhta hai.
- `^` aur `~` ka behavior `0.x` versions aur prereleases mein alag ho sakta hai.

## 6. Interview Answer (Simple English)

**What is Semantic Versioning in Node.js?**

Semantic Versioning is a versioning system that uses three numbers: MAJOR, MINOR, 
and PATCH. MAJOR represents breaking changes, MINOR represents backward-compatible 
features, and PATCH represents backward-compatible bug fixes.