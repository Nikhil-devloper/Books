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
