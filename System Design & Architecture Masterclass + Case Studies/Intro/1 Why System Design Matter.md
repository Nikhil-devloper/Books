# Why System Design Matters

Coding and system design are related, but they answer different questions:

- **Coding:** How do we implement a feature?
- **System design:** What should we build, how should its parts fit together, and why is that a good choice for this situation?

You can know how to implement registration, posts, and comments and still have an application that struggles when usage grows. The implementation may be correct for a small workload; the system around it may not be prepared for the new volume.

## From a working feature to a growing system

Consider the lecture's social media example. At 100 users posting 10 times per day, the service receives about **1,000 posts per day**. At one million users posting once per day, it receives about **one million posts per day**. That is a very different workload, even though the feature is still “create a post.”

The lecture imagines storing posts in one database table and observes that queries could become slow as the data grows. The useful point is that a design that works at one scale may need to change at another. More precisely, **a table does not become slow just because it contains 30 million rows**. Modern databases can handle tables of that size. Performance depends on the workload, query shape, indexes, data distribution, hardware, and operational limits. Poorly indexed or increasingly expensive queries, contention, and insufficient capacity can become bottlenecks; the system design must account for them.

### Work the numbers before jumping to an architecture

The lecture gives two different workloads:

| Situation | Users | Posts per user per day | New posts per day |
|---|---:|---:|---:|
| Small application | 100 | 10 | 1,000 |
| Larger application | 1,000,000 | 1 | 1,000,000 |

The second case produces **1,000 times as many new posts each day**, even though each person posts less often. If that rate stayed constant for 30 days, it would add about **30 million posts**. That is a storage-growth estimate, not a query-latency prediction. To understand performance, we would also ask: how many users read the feed, how many posts arrive at peak times, which queries run, and how quickly must they finish?

At one million writes per day, the average is about **12 writes per second** (1,000,000 ÷ 86,400). Real traffic is rarely perfectly even, so the peak could be much higher. This is why “users” alone is not a complete capacity estimate: design needs a workload, including reads, writes, request sizes, and peaks.

```text
Product feature: “Create a post”
          │
          ├─ 100 users  → ~1,000 new posts/day
          │                Small workload; a straightforward database may be enough
          │
          └─ 1,000,000 users → ~1,000,000 new posts/day
                               About 12 writes/sec on average; peaks can be higher
                               Measure and design for the actual workload
```

### Where the load goes

Creating a post is not just one line of application code. A request may pass through an application service and write to persistent storage. Later, feed requests read posts back. Growth may stress different points: application capacity, database writes, a particular feed query, network bandwidth, or another dependency. A system-design response starts by finding which part is constrained.

```mermaid
flowchart LR
    U[Author creates a post] --> A[Application handles request]
    A -->|write| D[(Database)]
    V[Viewer opens a feed] --> B[Application handles feed request]
    B -->|read query| D
    D -->|post data| B
    B --> V
```

The diagram is intentionally simple: the lecture is introducing the problem, not prescribing a production social-media architecture. Its point is that the same database may receive both writes and reads, and those patterns can compete for resources.

```text
More users
   ↓
More writes and reads, often at the same time
   ↓
More load on storage, queries, and supporting services
   ↓
Measure the bottleneck → choose a suitable design change
```

The important distinction is that a slow service is not automatically a bad-code problem. It can be a **system design problem**: the components and their interactions no longer meet the workload's needs.

![As workload grows, measure bottlenecks and choose a design that fits the requirements and trade-offs](assets/scale-and-design.svg)

## Why design judgment matters

Code-generation tools can help produce functions and other implementation details. They do not remove the need to decide how a system should behave and what constraints matter. Engineers still need to reason about questions such as:

- Does this workload fit a relational database, or are the data and access patterns better served by a different storage model?
- Would a cache reduce repeated reads enough to justify its complexity and freshness concerns?
- What consistency does the product require, and what trade-offs are acceptable?
- What will each option cost to build, run, and operate?

These choices depend on business requirements and workload trade-offs. There is rarely one universally correct architecture.

| Decision | What you need to learn first | Example trade-off |
|---|---|---|
| SQL or NoSQL storage | Data relationships, access patterns, consistency needs | Relational structure and querying versus a model tailored to particular access patterns |
| Add a cache? | Whether reads repeat and storage is a measured bottleneck | Faster repeated reads versus extra invalidation and stale-data behavior to manage |
| How strict should consistency be? | What users must see immediately and what can lag | More immediate agreement can constrain availability or speed in some designs |
| How much capacity? | Average and peak workload, latency goal, budget | More headroom costs more; too little capacity harms user experience |

The lecture names SQL versus NoSQL, caching, consistency, and cost as examples of architectural judgment. They are not isolated technology quizzes. For example, adding a cache before identifying repeated reads may add complexity without fixing the actual bottleneck.

## How technical interviews have broadened

The instructor contrasts traditional data-structure and algorithm questions—such as reversing a linked list or finding a shortest path—with system-design questions common in many senior-level interviews. Example prompts include designing a chat application like WhatsApp or a video-streaming platform like YouTube.

These prompts usually focus on architecture and reasoning rather than asking for a complete implementation. Interviewers may want to hear how you would think about concurrent users, reliable message delivery, and the choices behind the design. The goal is to show that you can reason beyond individual functions and classes.

For the chat example, “reliably delivered” needs clarification: does it mean accepted by the service, received by the device, or displayed as read? These are different states. An offline recipient also changes the design because the system may need to retain a message until the device reconnects. Naming the requirement makes the architecture question concrete.

```mermaid
sequenceDiagram
    participant S as Sender
    participant C as Chat service
    participant R as Recipient device
    S->>C: Send message
    C-->>S: Accepted by service
    alt Recipient online
        C->>R: Deliver message
        R-->>C: Delivery acknowledgement
    else Recipient offline
        C->>C: Keep message for later
        Note over C,R: Deliver when recipient reconnects
    end
```

This is a reasoning sketch, not a complete WhatsApp design. It helps expose the distinction between accepting a message and delivering it to a recipient.

## System design and career growth

In the lecture's career progression, junior developers often implement a specification after someone else has made the larger architectural choices. Senior developers and tech leads are expected to help make those choices: a product requirement arrives, and they work out how the system should meet it.

For example, “add notifications” opens up design questions:

1. **How quickly must a notification arrive?** Is it truly real-time, or is a short delay acceptable?
2. **How should clients receive updates?** WebSockets can keep a connection open for server-initiated updates; polling has clients ask periodically and may be simpler, but can add repeated requests and delay.
3. **What happens when a user is offline?** The system may need to store notifications for later delivery, then define what counts as delivered or read.

![Notification choices depend on the required delivery delay and whether the user is connected](assets/notification-decisions.svg)

The sketch illustrates why the product requirement comes first. If “real-time” means delivery within a second, polling every several minutes cannot meet it. If a notification can arrive later, periodic polling may be acceptable. WebSockets can send updates over an open connection, but the service must manage many connections and still decide what to do when the connection disappears. Offline delivery needs durable state somewhere; a live connection alone cannot reach a disconnected device.

| Requirement question | One possible implication |
|---|---|
| Must it appear immediately? | Favor a push path such as a WebSocket while connected |
| Is delay acceptable? | Polling or deferred delivery may be simpler |
| Must it survive disconnects? | Store pending notifications and retry or fetch on reconnect |
| How will the user know its state? | Define sent, delivered, and read separately if the product needs those states |

These are product and architecture decisions, not just choices about syntax. The instructor also connects this responsibility to compensation, arguing that architectural skill can be valuable and less common. Actual pay varies widely by role, company, location, and experience; the lecture's “double or triple” comparison is not a general guarantee.

## What the course will cover

The course begins with fundamentals of **scalability** and **reliability**, then introduces common system components such as databases, caches, and message queues, including when each may be useful. It later uses case studies: how Instagram handles a very large photo workload, and how Uber matches riders with drivers in real time.

The through-line is trade-offs. A choice that helps one requirement can make another harder. System design means choosing an approach that fits the particular workload, product requirements, and operating costs.

For example, a cache can reduce repeated database reads, but it introduces a question the uncached design did not have: how quickly must cached data reflect a new post? A message queue can buffer work, but it can also mean processing happens later and needs retry handling. The right component depends on the problem being solved; merely adding more components does not make a system better.

## Quick revision

- **Coding** focuses on implementing; **system design** focuses on the system's structure, behavior, and reasons for choosing it.
- Growth changes workload. More users can mean more reads, writes, and concurrency, so designs must be evaluated against the load they need to support.
- Large row counts alone do not prove a database table is slow. Query patterns, indexes, data, and capacity matter.
- System-design interviews test architectural reasoning, including reliability and scale, beyond coding individual functions.
- Senior engineers are expected to turn product requirements into technical decisions and explain the trade-offs.
- There is no perfect solution for every system; fit the design to its requirements and costs.

### A useful way to answer “why system design?”

1. **Features are not enough:** correct code can still sit inside a system that cannot meet its workload.
2. **Scale changes the workload:** estimate reads, writes, concurrency, and peaks rather than guessing from user count alone.
3. **Find the limiting part:** measure the bottleneck before choosing a database, cache, queue, or other change.
4. **Requirements decide trade-offs:** latency, reliability, consistency, complexity, and cost pull in different directions.
5. **Architecture is part of senior engineering:** translate product needs into system choices and explain why those choices fit.

**Next lecture:** How to think like a system architect.
