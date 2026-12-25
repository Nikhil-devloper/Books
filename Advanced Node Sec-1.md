# Lecture 01 – Introduction to Node.js Internals

## 1. Overview

Node.js is a JavaScript runtime environment that allows us to execute JavaScript code outside the browser.

To understand how Node.js works internally, we first need to understand two important dependencies:

1. **V8 Engine**
2. **libuv**

Node.js connects our JavaScript application with these underlying components.

---

## 2. Node.js Internal Architecture – Diagram 1

This is our initial understanding of Node.js architecture.

```mermaid
flowchart TD
    A["JavaScript Code We Write"] --> B["Node.js"]
    B --> C["V8 Engine"]
    B --> D["libuv"]

    style A fill:#d9ead3,stroke:#93c47d,color:#000
    style B fill:#cfe2f3,stroke:#6d9eeb,color:#000
    style C fill:#f4cccc,stroke:#cc6666,color:#000
    style D fill:#fce5cd,stroke:#e6b800,color:#000
```

### Understanding the diagram

**JavaScript Code We Write**

This represents the actual JavaScript code we write in our application.

Example:

```javascript
console.log("Hello Node.js");
```

We execute it using the terminal:

```bash
node index.js
```

This invokes the Node.js runtime.

**Node.js**

Node.js acts as the runtime environment that connects our JavaScript application with its underlying components.

It uses V8 and libuv to provide the functionality required by our application.

**V8 Engine**

- Developed by Google.
- Open-source JavaScript engine.
- Primarily written in C++.
- Responsible for executing JavaScript code.

**libuv**

- Open-source C library.
- Provides access to operating system capabilities.
- Handles asynchronous I/O operations.
- Manages the event loop and thread pool.

---

## 3. Node.js Internal Architecture – Diagram 2

Now let's expand our initial diagram.

Node.js doesn't just connect JavaScript with V8 and libuv. It also provides a collection of built-in modules with consistent JavaScript APIs.

```mermaid
flowchart TD
    A["JavaScript Code We Write"] --> B

    subgraph NODE["Node.js"]
        B["Node.js Runtime / APIs"]
        HTTP["HTTP"]
        FS["FS"]
        CRYPTO["Crypto"]
        PATH["Path"]

        B --- HTTP
        B --- FS
        B --- CRYPTO
        B --- PATH
    end

    B --> C["V8 Engine"]
    B --> D["libuv"]

    style A fill:#d9ead3,stroke:#93c47d,color:#000
    style B fill:#cfe2f3,stroke:#6d9eeb,color:#000
    style HTTP fill:#fff,stroke:#666,color:#000
    style FS fill:#fff,stroke:#666,color:#000
    style CRYPTO fill:#fff,stroke:#666,color:#000
    style PATH fill:#fff,stroke:#666,color:#000
    style C fill:#f4cccc,stroke:#cc6666,color:#000
    style D fill:#fce5cd,stroke:#e6b800,color:#000
```

### What changed in Diagram 2?

We introduced Node.js standard library modules.

| Module | Responsibility |
|---|---|
| `http` | Create HTTP servers and handle HTTP requests |
| `fs` | Read and write files |
| `crypto` | Cryptographic operations |
| `path` | Work with file and directory paths |

These modules expose JavaScript APIs that developers can use directly.

### Example

```javascript
const http = require("http");
const fs = require("fs");
const path = require("path");
const crypto = require("crypto");
```

We don't need to write C or C++ code to use these functionalities.

Node.js provides a JavaScript interface for accessing them.

---

## 4. Why Do We Need Node.js?

An important question:

**Why don't we directly use V8 or libuv instead of Node.js?**

There are two main reasons.

### Reason 1: Abstraction

V8 and libuv are primarily implemented in native code, not JavaScript.

- V8 is largely written in C++.
- libuv is written in C.

As JavaScript developers, we generally don't want to write native C/C++ code just to execute JavaScript or access the filesystem.

Node.js provides a JavaScript interface between our application and these underlying components.

### Reason 2: Consistent APIs

Node.js provides built-in modules with consistent JavaScript APIs.

For example:

```javascript
const fs = require("fs");

fs.readFile("data.txt", "utf8", (err, data) => {
    if (err) throw err;

    console.log(data);
});
```

We use a simple JavaScript function instead of directly interacting with native operating system APIs.

**Important:** Not every built-in module is implemented by libuv. Node.js modules can use V8, native Node.js bindings, libuv and operating system facilities depending on their functionality.

---

## 5. Responsibilities of Each Component

| Component | Main Responsibility |
|---|---|
| JavaScript Code | Application logic written by developers |
| Node.js | Runtime environment and JavaScript APIs |
| V8 | Executes JavaScript |
| libuv | Event loop and asynchronous I/O infrastructure |
| Standard Library | Provides modules like HTTP, FS, Crypto and Path |

### Remember

- V8 executes JavaScript.
- libuv handles the event loop and many asynchronous I/O operations.
- Node.js connects everything and provides developer-friendly APIs.
- Standard library modules expose functionality to our JavaScript application.

---

## 6. Important Interview Questions

### Q1. What is Node.js?

Node.js is an open-source JavaScript runtime environment that allows us to execute JavaScript outside the browser. It uses Google's V8 engine to execute JavaScript and libuv for event loop and asynchronous I/O capabilities.

### Q2. What is V8?

V8 is Google's open-source JavaScript engine. It compiles and executes JavaScript code.

### Q3. What is libuv?

libuv is a cross-platform library that provides asynchronous I/O, event loop management, networking support and thread pool functionality to Node.js.

### Q4. Why do we need Node.js if V8 already executes JavaScript?

V8 only executes JavaScript. It doesn't provide all the APIs required by a typical server-side application.

Node.js provides APIs such as filesystem, HTTP, crypto and networking, connecting JavaScript applications with operating system capabilities.

### Q5. What is the difference between V8 and libuv?

| V8 | libuv |
|---|---|
| JavaScript engine | Native asynchronous I/O library |
| Executes JavaScript | Handles event loop and I/O |
| Developed by Google | Originally developed for Node.js |
| Primarily C++ | C |

### Q6. What are Node.js built-in modules?

Built-in modules are modules provided by Node.js that developers can use without installing external npm packages.

Examples: `http`, `fs`, `path`, `crypto`.

---

## 7. Key Takeaways

1. Node.js allows JavaScript to run outside the browser.
2. V8 is responsible for executing JavaScript.
3. libuv provides event loop and asynchronous I/O infrastructure.
4. Node.js acts as the runtime and provides JavaScript APIs.
5. Node.js provides built-in modules such as `fs`, `http`, `path` and `crypto`.
6. Understanding V8 and libuv is important for understanding Node.js performance.

---

## 8. Topics to Explore in Upcoming Lectures

- How the Node.js Event Loop works.
- How libuv manages asynchronous operations.
- How the Thread Pool works.
- How Node.js handles concurrency.
- How JavaScript execution interacts with operating system operations.

---

## 9. One-Minute Revision

**Question: Explain Node.js architecture.**

Node.js is a JavaScript runtime environment that allows us to execute JavaScript outside the browser.

Internally, it uses two important components:

1. V8 – Executes JavaScript code.
2. libuv – Handles the event loop and asynchronous I/O operations.

Node.js also provides built-in modules like HTTP, FS, Crypto and Path, which expose JavaScript APIs to developers.

This allows us to build backend applications using JavaScript without directly writing native C/C++ code.

**Core concept:**

Node.js = V8 + libuv + Node.js APIs and runtime infrastructure.
============================================================================================================


# Advanced Node.js – Lecture 2: How Node.js Works Internally

## 1. Objective of This Lecture

In the previous lecture, we learned that Node.js provides a consistent JavaScript API to access functionality implemented using:

- **V8:** JavaScript engine.
- **libuv:** Handles asynchronous I/O, event loop and thread pool.
- **C++:** Implements native functionality in Node.js.

In this lecture, we will trace one Node.js standard library function to understand how Node.js internally connects JavaScript with C++.

### Exercise

1. Pick a function from the Node.js standard library.
2. Find its implementation in the Node.js source code.
3. Understand how Node.js connects JavaScript code to C++.
4. Identify how V8 and libuv fit into the architecture.

---

## 2. Function Selected: PBKDF2

We will investigate `pbkdf2`, a function available in Node.js's built-in `crypto` module.

**PBKDF2 = Password-Based Key Derivation Function 2**

It is a cryptographic algorithm used to derive a secure key from a password.

### Common use cases

- Password hashing and storage.
- Password-based key derivation.
- Protecting passwords against brute-force attacks when configured appropriately.

### Example

```javascript
const crypto = require('crypto');

crypto.pbkdf2(
  'myPassword',
  'randomSalt',
  100000,
  64,
  'sha512',
  (err, derivedKey) => {
    if (err) throw err;

    console.log(derivedKey.toString('hex'));
  }
);
```

**Note:** PBKDF2 is a key derivation function, not a simple hash function.

---

## 3. Explore Node.js Source Code

GitHub repository:

https://github.com/nodejs/node

The Node.js repository contains two important directories:

| Directory | Responsibility |
|---|---|
| `lib/` | JavaScript implementation of Node.js standard library APIs |
| `src/` | C++ implementation and integration with V8 and libuv |

Think of them as two sides of Node.js:

- `lib/` → JavaScript world.
- `src/` → C++ world.

---

## 4. Find PBKDF2 in JavaScript Source Code

Navigate through the following directory structure:

```text
node/
├── lib/
│   └── internal/
│       └── crypto/
│           └── pbkdf2.js
│
└── src/
```

Source file:

https://github.com/nodejs/node/blob/main/lib/internal/crypto/pbkdf2.js

Inside this file, we find:

- Required modules.
- Function declarations.
- Input validation.
- Function exports.

The contents look similar to ordinary JavaScript code that we write in our applications.

### Understanding the PBKDF2 Function

The JavaScript implementation defines the `pbkdf2()` function.

It performs input validation and eventually delegates the actual cryptographic operation to another function.

Simplified representation:

```javascript
function pbkdf2(password, salt, iterations, keylen, digest, callback) {
    // Input validation

    // Delegate to internal implementation
}
```

The important takeaway:

**The JavaScript API does not necessarily perform the underlying operation itself. It can delegate the work to native C++ code.**

---

## 5. Understanding process.binding()

Inside the JavaScript implementation, the lecture identifies this mechanism:

```javascript
process.binding('crypto');
```

This is an internal Node.js mechanism that connects JavaScript code with native C++ bindings.

Conceptually:

```text
JavaScript Code
      |
      v
Node.js JavaScript Library (lib/)
      |
      v
process.binding()
      |
      v
Native C++ Implementation (src/)
```

**Important:** `process.binding()` is an internal API. Application developers should not use it directly.

Modern Node.js internals also use other binding mechanisms.

---

## 6. Complete Execution Flow

```text
1. Application JavaScript
          |
          v
   crypto.pbkdf2()
          |
          v
2. Node.js JavaScript Library
   lib/internal/crypto/pbkdf2.js
          |
          v
3. Native Binding Mechanism
          |
          v
4. Node.js C++ Implementation
   src/
          |
          v
5. Native Cryptographic Implementation
   OpenSSL / Node.js native infrastructure
          |
          v
6. Result returned to JavaScript
          |
          v
   Callback receives derived key
```

### Where do V8 and libuv fit?

- **V8:** Executes JavaScript and facilitates interaction with native bindings.
- **C++:** Implements native functionality.
- **libuv:** Provides asynchronous work scheduling infrastructure, including its thread pool.

The exact implementation path depends on the Node.js version.

---

## 7. Key Concepts to Remember

| Concept | Responsibility |
|---|---|
| V8 | Executes JavaScript |
| libuv | Event loop, asynchronous I/O and thread pool |
| C++ | Native Node.js implementation |
| `lib/` | JavaScript standard library source |
| `src/` | Native C++ source |
| `process.binding()` | Internal connection between JS and native code |
| PBKDF2 | Password-based key derivation algorithm |

---

## 8. Interview Questions

### Q1. Where is Node.js standard library JavaScript code located?

Inside the `lib/` directory of the Node.js repository.

### Q2. Where is Node.js native C++ implementation located?

Inside the `src/` directory.

### Q3. How does Node.js connect JavaScript APIs to native C++ implementations?

Through internal native binding mechanisms.

### Q4. What is PBKDF2?

A password-based key derivation function used to derive cryptographic keys from passwords.

### Q5. Does V8 handle all Node.js operations?

No.

V8 executes JavaScript. Node.js uses native C++ implementations and libuv for additional system-level and asynchronous functionality.

---

## 9. Key Takeaway

Node.js is not just V8.

It is a combination of:

1. JavaScript APIs.
2. V8 JavaScript engine.
3. C++ native implementations.
4. libuv asynchronous infrastructure.

When we call a Node.js standard library function, its JavaScript API may act as a wrapper that delegates the actual work to native implementations.

---

## 10. Further Reading

- [Node.js GitHub Repository](https://github.com/nodejs/node)
- [Node.js Crypto Documentation](https://nodejs.org/api/crypto.html)
- [Node.js PBKDF2 Source Code](https://github.com/nodejs/node/blob/main/lib/internal/crypto/pbkdf2.js)
- [Node.js src Directory](https://github.com/nodejs/node/tree/main/src)

