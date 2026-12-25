# Node.js Event Loop – Six Phases of Execution

## 1. Introduction

In the previous lecture, we discussed the `shouldContinue()` function, which determines whether the Event Loop should execute another iteration (tick).

Now let's understand what happens inside each iteration of the Event Loop.

The Event Loop continuously processes callbacks and asynchronous events as long as the Node.js process has active work.

Each iteration moves through six main phases.

## 2. Six Phases of the Event Loop

### Phase 1: Timers

The first thing Node.js does is check pending timers.

It looks for callbacks registered using:

- `setTimeout()`
- `setInterval()`

If a timer's threshold has elapsed, its callback becomes eligible for execution.

**Example:**

```js
setTimeout(() => {
  console.log("Timer completed");
}, 1000);
```

After approximately one second, the callback becomes eligible for execution.

**Important:** `setTimeout()` does not guarantee execution exactly after 1000 milliseconds. It specifies a minimum delay. Actual execution depends on Event Loop activity and scheduling.

### Phase 2: Pending Callbacks

Next, Node.js processes certain I/O callbacks that were deferred to this phase from previous Event Loop iterations.

Examples include certain TCP-related error callbacks.

For example, when a TCP connection encounters certain errors, the associated callback may be handled in this phase.

**Important clarification:**

Not every completed asynchronous operation executes in this phase. Many I/O callbacks are processed in the Poll phase.

### Phase 3: Idle and Prepare

These are internal libuv phases.

- **Idle:** Used internally by libuv.
- **Prepare:** Executes internal preparation callbacks before the Poll phase.

Application developers generally do not register callbacks directly in these phases.

**Remember:** These phases are part of the actual libuv Event Loop architecture, even though they are not commonly used directly by Node.js application developers.

### Phase 4: Poll

This is one of the most important phases.

The Poll phase is responsible for processing I/O-related callbacks.

Examples include:

- Receiving incoming network requests.
- Reading data from sockets.
- Processing completed I/O operations.

**Example: Reading a file**

```js
const fs = require("fs");

fs.readFile("data.txt", "utf8", (err, data) => {
  if (err) {
    console.error(err);
    return;
  }

  console.log("File received:", data);
});
```

When the file operation completes, its callback becomes eligible for execution.

The Poll phase has two important responsibilities:

1. Process available I/O-related callbacks.
2. Wait for new I/O events when there is no immediate work to process.

**Why does Node.js wait?**

Consider an HTTP server:

```js
const http = require("http");

const server = http.createServer((req, res) => {
  res.end("Hello World");
});

server.listen(3000);
```

When the server is running but no requests arrive, Node.js does not need to continuously execute JavaScript code.

libuv can wait for incoming network events instead of continuously consuming CPU.

This is an important part of Node.js's non-blocking I/O model.

### Phase 5: Check

The Check phase executes callbacks registered using `setImmediate()`.

`setImmediate()` is similar to `setTimeout()`, but it schedules execution differently.

**Example:**

```js
setImmediate(() => {
  console.log("Immediate callback");
});
```

The callback executes during the Check phase, after Poll processing.

**Difference:**

| Function | Event Loop phase |
|---|---|
| `setTimeout()` | Timers |
| `setInterval()` | Timers |
| `setImmediate()` | Check |

**Important:** Do not assume `setTimeout(fn, 0)` always executes before `setImmediate(fn)`. Their execution order depends on the scheduling context.

### Phase 6: Close Callbacks

The final phase handles close-related callbacks.

These events are useful when resources such as streams and sockets are closed.

**Example: Read Stream**

```js
const fs = require("fs");

const readStream = fs.createReadStream("data.txt");

readStream.on("close", () => {
  console.log("Cleanup code");
});
```

When the stream closes, its `close` event is emitted.

We can listen to this event and perform cleanup operations.

Examples:

- Closing resources.
- Releasing connections.
- Cleaning up streams.
- Handling resource termination.

The purpose is to ensure that resources are properly handled when they are closed.

---

## 3. Complete Event Loop Execution Flow

```text
              EVENT LOOP
                   |
                   v
          +----------------+
          | 1. TIMERS      |
          | setTimeout     |
          | setInterval    |
          +----------------+
                   |
                   v
          +----------------+
          | 2. PENDING     |
          |    CALLBACKS  |
          +----------------+
                   |
                   v
          +----------------+
          | 3. IDLE /      |
          |    PREPARE     |
          | Internal libuv |
          +----------------+
                   |
                   v
          +----------------+
          | 4. POLL        |
          | Process I/O    |
          | Wait for events|
          +----------------+
                   |
                   v
          +----------------+
          | 5. CHECK       |
          | setImmediate   |
          +----------------+
                   |
                   v
          +----------------+
          | 6. CLOSE       |
          |    CALLBACKS   |
          +----------------+
                   |
                   v
            NEXT ITERATION
```

**Note:** This diagram shows the conceptual phase order. Not every phase executes callbacks on every iteration. The Event Loop can wait or proceed depending on available work.

---

## 4. Important: Node.js 20 Timer Behaviour

There is an important change in modern Node.js.

Starting with libuv 1.45.0, used by Node.js 20, timer processing changed.

**Before libuv 1.45:**
- Timers could be processed both before and after the Poll phase.

**From libuv 1.45:**
- Timers are processed after the Poll phase.

This change can affect the execution order of `setTimeout()` and `setImmediate()` callbacks.

---

## 5. Key Takeaways

1. The Event Loop executes repeatedly in iterations called ticks.
2. Timers handle eligible `setTimeout()` and `setInterval()` callbacks.
3. Pending Callbacks handles certain deferred I/O callbacks.
4. Idle and Prepare are internal libuv phases.
5. Poll handles I/O callbacks and can wait for new I/O events.
6. Check executes `setImmediate()` callbacks.
7. Close Callbacks handles resource closure.
8. `setTimeout()` specifies a minimum delay, not an exact execution time.
9. Node.js 20 introduced an important timer-processing change through libuv 1.45.

---

## 6. Interview Questions

**Q1. What are the six phases of the Node.js Event Loop?**

1. Timers
2. Pending Callbacks
3. Idle and Prepare
4. Poll
5. Check
6. Close Callbacks

**Q2. What happens during the Poll phase?**

The Poll phase processes I/O-related callbacks and waits for new I/O events when there is no immediate work.

**Q3. Why does Node.js wait during the Poll phase?**

To wait efficiently for new I/O events instead of continuously consuming CPU when there is no immediate work.

**Q4. What is the difference between setTimeout() and setImmediate()?**

`setTimeout()` schedules a callback after a minimum timer threshold, whereas `setImmediate()` schedules a callback for the Check phase.

**Q5. What is the purpose of Close Callbacks?**

They handle close-related events when resources such as streams and sockets are closed.

**Q6. Does every asynchronous operation use the libuv thread pool?**

No. Some operations use operating-system asynchronous I/O mechanisms, while others use libuv's thread pool.

**Q7. What changed in Node.js 20 regarding timers?**

With libuv 1.45.0, timers are processed after Poll rather than both before and after Poll.

---

## 7. Official References

- [Node.js – Event Loop, Timers and nextTick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [Node.js – Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)
- [libuv – Design Overview](https://docs.libuv.org/en/v1.x/design.html)
- [libuv – Event Loop](https://docs.libuv.org/en/v1.x/loop.html)
