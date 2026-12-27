# The 4-Step System Design Framework

Use the same four steps for any system design question. This keeps the discussion organized and helps you avoid designing the wrong thing.

```mermaid
flowchart LR
    A[1. Gather requirements<br/>5–10 min] --> B[2. High-level design<br/>10–15 min]
    B --> C[3. Detailed design<br/>15–20 min]
    C --> D[4. Scale and optimize<br/>10–15 min]
```

For a 45–60 minute interview, these times are a guide. Adjust them to the interviewer and the problem. If time is short, touch all four steps instead of spending too long on one.

## 1. Gather requirements — about 5–10 minutes

Do not start drawing architecture until you understand what the system needs to do and what limits it must meet. Write down the answers as you clarify them.

### Functional requirements: what should it do?

For a Twitter-like service, users may need to:

- Post tweets
- Follow other users
- View a timeline
- Like and retweet posts

Agree on the most important features first; not every possible feature needs to be designed.

### Non-functional requirements: how well should it work?

Ask about:

- **Scale and traffic:** user count, daily active users, read and write QPS
- **Latency:** acceptable response time for key actions
- **Availability:** required uptime

Example assumptions from the lecture: 100 million daily active users, 500,000 read QPS, 5,000 write QPS, a 200 ms timeline target, and 99.9% availability. Treat these as example numbers, not universal requirements.

### Constraints and assumptions

Clarify whether the service is global or regional, whether it handles text only or also images and video, how long data must be kept, and whether there is a budget limit.

## 2. Create a high-level design — about 10–15 minutes

Draw the major parts of the system and show how requests and data move between them. Keep the diagram broad: save database schemas and API details for the detailed design.

```mermaid
flowchart LR
    U[Web / mobile clients] --> CDN[CDN<br/>static content]
    U --> LB[Load balancer]
    LB --> APP[Application servers]
    APP --> CACHE[Cache]
    CACHE --> DB[(Databases)]
    APP --> Q[Message queue]
    Q --> W[Async workers]
    W --> DB
    U --> OBJ[(Object storage<br/>media uploads)]
    APP --> TL[Timeline service]
    TL --> TC[Timeline cache]
    TL --> DB
```

The boxes are examples, not a required architecture. Explain the choices you make for the actual requirements.

### Walk through the core workflows

Briefly check that the design supports the main actions:

1. **Post a tweet:** client sends the request through the load balancer to an app server; the post is stored, and background work can distribute it to timelines.
2. **Read a timeline:** timeline service checks its cache and reads from storage when needed; it returns posts to the client.
3. **Follow a user:** the relationship is stored and used by timeline generation.

At this stage, show the big picture and keep moving. Go deeper when the interviewer asks or when a key design choice needs explanation.

## 3. Dive into detailed design — about 15–20 minutes

Spend this time on the important or difficult parts. Follow the interviewer's direction and explain the trade-offs behind your choices.

### Timeline generation: pull, push, or hybrid?

- **Pull:** Build a timeline when a user requests it by fetching posts from accounts they follow. This keeps write work lower, but reads can be slower.
- **Push:** When someone posts, precompute and add the post to their followers' timelines. Reads are faster, but writes use more work and storage.
- **Hybrid:** Push posts from typical accounts and pull posts from accounts with very large followings. This balances read speed with the cost of distributing a celebrity's posts.

### Data model and indexes

Possible tables include:

| Table | Example fields |
|---|---|
| `users` | user ID, username, email, creation time |
| `tweets` | tweet ID, user ID, content, timestamp |
| `follows` | follower ID, followee ID |
| `likes` | user ID, tweet ID |

Choose indexes from the queries the system must serve. Examples include an index on tweet `user_id` to find a user's posts, an index on timestamp for time ordering, and a composite index involving follower ID and timestamp for timeline queries. The exact index depends on the data layout and query pattern.

### Explain technology choices

Connect each choice to a requirement and mention the trade-off:

- **PostgreSQL or another relational database:** useful for user records, transactions, and complex queries.
- **Cassandra or another distributed database:** can support high write throughput and time-oriented data access; it requires careful data modeling and trade-offs in consistency and querying.
- **Redis or another cache:** provides low-latency reads and useful data structures, but cached data must be managed and can be lost or become stale.

These are lecture examples, not the only valid choices.

## 4. Scale and optimize — about 10–15 minutes

Find likely bottlenecks in the design, then match each one with a targeted fix. Explain what the fix improves and any cost it adds.

| Bottleneck | Possible response |
|---|---|
| Too many database writes at peak | Shard by a key such as user ID |
| Slow timeline generation | Cache results and precompute timelines where useful |
| Media upload, bandwidth, or storage cost | Use object storage and a CDN; compress media and apply lifecycle policies |
| Hot partitions caused by very popular accounts | Use consistent hashing and distribute replicas/load |

Also cover these operational concerns:

- **Monitoring and alerts:** track QPS, latency, error rates, and cache hit ratio. Alert on sustained latency or error increases and unusual traffic spikes.
- **Data center or region failure:** fail over to another region where the system and data are available.
- **Cache failure:** continue serving from the database where possible, while recognizing that this can increase load and latency.
- **DDoS or abusive traffic:** use rate limits and traffic filtering.
- **Cost:** consider lower-cost or spot instances for suitable batch work, compress older data, and archive or delete data according to retention needs.

## Keep the discussion collaborative

Check in with the interviewer as you go. For example: “Does this approach make sense?”, “Would you like me to go deeper on this component?”, or “Are there specific concerns you want me to address?” This helps focus the design on what matters.

## Quick recap

1. **Requirements:** agree on behavior, scale, quality targets, and constraints.
2. **High-level design:** draw the main components and walk through the main workflows.
3. **Detailed design:** explain critical data models, algorithms, and technology trade-offs.
4. **Scale and optimize:** identify bottlenecks, reliability needs, monitoring, and cost choices.

The goal is to show a complete thought process: understand the problem, sketch a workable system, explain important details, and show how it can handle real-world load and failures.
