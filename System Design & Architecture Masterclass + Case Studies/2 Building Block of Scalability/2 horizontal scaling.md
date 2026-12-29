# Horizontal Scaling (Scaling Out)

## 1. What is Horizontal Scaling?

Horizontal scaling, also called **Scaling Out**, means adding more servers to handle increasing application traffic instead of making one existing server more powerful.

Instead of upgrading one server, we add multiple servers of similar capacity.

### Example

- Initially, 1 server handles 1,000 requests/second.
- Traffic increases, so we add 2 more servers.
- Now 3 servers can handle approximately 3,000 requests/second.

**Simple definition:**

> Horizontal Scaling = Adding more machines to increase application capacity.

### Architecture

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
```

---

## 2. Real-World Example: Amazon

Amazon faced scaling challenges during its early days.

- Initially, Amazon used expensive Sun servers.
- Each server cost over $100,000.
- During holiday seasons, traffic increased up to 10 times.
- Buying even bigger servers was becoming expensive.

### Their Solution

They redesigned their infrastructure using cheaper Linux servers.

- Each server cost approximately $2,000.
- By 2001, they were running more than 1,000 Linux servers.
- They achieved better scalability without depending on expensive machines.

Eventually, this infrastructure evolution contributed to the development of AWS.

**Key Takeaway:** Instead of depending on a few expensive machines, distribute the workload across many affordable machines.

---

## 3. Stateless Architecture – The Foundation

One of the most important requirements for horizontal scaling is designing applications to be stateless.

Let's understand the difference.

### A. Stateful Architecture

In a stateful architecture, the server stores user session information in its own memory (RAM).

### How It Works

1. User logs into the application.
2. Server 1 creates a session.
3. Session information is stored in Server 1's RAM.
4. The next request must go to Server 1.

### Architecture

```mermaid
flowchart TD
    U[User] --> LB[Load Balancer]
    LB --> S1[Server 1]
    S1 --> RAM[Session stored in Server 1 RAM]
    U -. Next Request .-> LB
    LB -. Must route to .-> S1
```

### Problems

- If Server 1 crashes, its sessions are lost.
- Other servers cannot automatically access its sessions.
- Users may need to log in again.
- Distributing traffic becomes difficult.

### B. Stateless Architecture

In a stateless architecture, the application server does not store user session information in its local memory.

Instead, we use external storage and tokens.

### How It Works

1. User logs in.
2. Server validates credentials.
3. Server generates a JWT token.
4. Browser stores the token.
5. User sends the token with subsequent requests.
6. Any application server can validate the token and process the request.

### Architecture

```mermaid
flowchart TD
    U[User / Browser] --> LB[Load Balancer]
    U -->|JWT Token| LB

    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]

    S1 --> DB[(Database)]
    S2 --> DB
    S3 --> DB

    S1 --> R[(Redis)]
    S2 --> R
    S3 --> R

    S1 --> S3B[AWS S3]
    S2 --> S3B
    S3 --> S3B
```

### Where Does the Data Live?

| Data | Storage |
|---|---|
| Authentication token | Browser |
| User information | Database |
| Shopping cart | Database |
| Shared session data | Redis |
| Uploaded files | AWS S3 |

**Important:** Stateless does not mean the application has no data.

It means application servers don't depend on their own local memory to maintain user state between requests.

---

## 4. Linear Scaling

Horizontal scaling allows us to increase capacity by adding more servers.

Example based on the lecture:

| Servers | Requests/Second |
|---:|---:|
| 1 | 20,000 |
| 10 | 200,000 |
| 100 | 2,000,000 |

This is called **Linear Scaling**.

### Formula

```text
Total Capacity = Number of Servers × Capacity Per Server
```

For example:

```text
100 Servers × 20,000 RPS

Total Capacity = 2,000,000 RPS
```

**Key Takeaway:** Adding more servers increases the overall processing capacity.

Note: Real-world scaling is not always perfectly linear. Network overhead, database limitations and coordination between servers can reduce efficiency.

---

## 5. Cost Advantage

Horizontal scaling can be more cost-effective than running one extremely powerful server.

### Example from the Lecture

| Configuration | Capacity |
|---|---:|
| 1 Large Server | 50,000 RPS |
| 267 Smaller Servers | 534,000 RPS |

The example assumes:

- Large server: $26,688/month.
- Small server: $100/month each.
- Small server capacity: 2,000 RPS.

### Additional Advantage

You can dynamically add or remove servers depending on traffic.

- High traffic → Add servers.
- Low traffic → Remove unnecessary servers.
- Result → Reduce infrastructure costs.

---

## 6. Fault Tolerance

Horizontal scaling also improves fault tolerance.

Imagine you have 1,000 application servers.

If one server crashes:

- Only 1 server becomes unavailable.
- Remaining 999 servers continue processing requests.
- Load balancer redirects traffic to healthy servers.

### Architecture

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]

    LB --> S1[Server 1 - Healthy]
    LB --> S2[Server 2 - Failed]
    LB --> S3[Server 3 - Healthy]
    LB --> S4[Server 4 - Healthy]

    S1 --> DB[(Database)]
    S3 --> DB
    S4 --> DB
```

Compare this with vertical scaling:

- One powerful server crashes.
- Entire application can become unavailable.

**Key Takeaway:** Horizontal scaling reduces dependency on individual servers.

### Netflix Chaos Monkey

Netflix introduced a tool called **Chaos Monkey**.

Its purpose is to deliberately terminate running instances in production environments to test whether the application can handle unexpected failures.

**Why?**

Because a properly designed distributed system should continue operating even when individual servers fail.

---

## 7. Challenges of Horizontal Scaling

Horizontal scaling provides many benefits, but it introduces distributed-system complexity.

### A. Load Balancing

When you have multiple servers, how do you distribute incoming requests?

You need a load balancer to distribute traffic across healthy servers.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
```

### B. Service Discovery

Imagine:

- Payment Service has 50 instances.
- Order Service needs to communicate with Payment Service.

How does Order Service know which Payment Service instance is available?

You need **Service Discovery** to identify healthy service instances.

### C. Centralized Logging

When you have 100 servers, checking logs individually becomes difficult.

You need centralized logging to collect logs from all application instances.

**Benefits:**

- Debug production issues.
- Track request failures.
- Identify which server processed a request.
- Monitor application behaviour.

### D. Data Consistency

Imagine two servers updating the same user's account simultaneously.

```mermaid
flowchart TD
    S1[Server 1] -->|Update Balance| DB[(Database)]
    S2[Server 2] -->|Update Balance| DB
```

You need proper database transactions, concurrency control and locking strategies to prevent incorrect updates and race conditions.

### E. File Storage

In a traditional application, uploaded files might be stored on the local server disk.

**Problem:**

1. User uploads a file to Server 1.
2. User makes another request.
3. Load balancer sends the request to Server 2.
4. Server 2 cannot find the uploaded file.

**Solution:** Use shared object storage such as AWS S3.

```mermaid
flowchart TD
    U[User] --> LB[Load Balancer]

    LB --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]

    S1 --> S3B[(AWS S3)]
    S2 --> S3B
    S3 --> S3B
```

Now every application server can access the same files.

### F. Scheduled Jobs

Imagine you have 20 application instances.

Each instance runs a scheduled job every hour.

The same job might execute 20 times!

**Solution:** Use distributed job scheduling, a scheduler or a distributed locking mechanism to ensure only one intended execution occurs.

### G. Shared Caching

Local in-memory caching creates consistency problems.

For example:

- Server 1 caches User A's information.
- Server 2 caches an older version.
- Both servers now have different data.

**Solution:** Use shared caching solutions such as:

- Redis
- Memcached

---

## 8. Auto Scaling

Auto Scaling automatically increases or decreases the number of running servers based on application demand.

### Example

| CPU Utilization | Action |
|---|---|
| Above 70% | Add instances |
| Below 30% | Remove extra instances |
| Normal | Maintain current capacity |

### Architecture

```mermaid
flowchart TD
    CW[CloudWatch Monitoring] --> AS[Auto Scaling]
    AS --> EC2[EC2 Instances]

    EC2 --> S1[Application Server 1]
    EC2 --> S2[Application Server 2]
    EC2 --> S3[Application Server 3]
```

**Benefits:**

- Automatically handles traffic spikes.
- Reduces manual intervention.
- Saves infrastructure costs.
- Maintains application performance.

**AWS Example:** EC2 Auto Scaling can launch or terminate EC2 instances based on configured scaling policies and CloudWatch metrics.

---

## 9. Geographical Distribution

Horizontal scaling also allows applications to run servers in different geographical locations.

### Without Geographical Distribution

- Server located in Virginia.
- Indian users send requests to Virginia.
- Higher network latency.

### With Geographical Distribution

- Indian users → Asia servers.
- European users → Europe servers.
- American users → US servers.

### Architecture

```mermaid
flowchart TD
    U[Global Users] --> DNS[Global Traffic Routing]

    DNS --> AS[Asia Servers]
    DNS --> ES[Europe Servers]
    DNS --> US[US Servers]

    AS --> ADB[(Regional Data)]
    ES --> EDB[(Regional Data)]
    US --> UDB[(Regional Data)]
```

**Key Takeaway:** Geographical distribution helps reduce latency and improves user experience.

---

## 10. When Should You Choose Horizontal Scaling?

### Choose Horizontal Scaling When:

- You expect rapid user growth.
- You need high availability.
- You want geographical distribution.
- Your application experiences traffic spikes.
- You want automatic scaling.
- You're building cloud-native applications.

### Consider Vertical Scaling When:

- You're building a prototype.
- Your application has complex stateful logic.
- You're working with legacy applications.
- Your user base is small and stable.
- Your workload needs high single-machine performance.

---

## 11. Horizontal vs Vertical Scaling

| Parameter | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Also called | Scaling Up | Scaling Out |
| Approach | Upgrade existing server | Add more servers |
| Hardware | More powerful machine | Multiple machines |
| Cost | Can become expensive | Can use cheaper instances |
| Fault tolerance | Limited with one server | Better with redundancy |
| Complexity | Relatively simple | More complex |
| Availability | Single-server failure risk | Can continue if instances fail |
| Scaling limit | Hardware limitations | Can add more instances |
| Architecture | Can be stateful | Stateless design preferred |

---

## 12. Real-World Architecture: Uber

Uber operates a large microservices architecture.

Different services run multiple instances.

### Example

```mermaid
flowchart TD
    U[User Request] --> API[API Servers]

    API --> LS[Location Service]
    LS --> MS[Mapping Service]
    MS --> OS[Other Services]
```

Each service can scale independently.

For example:

- API Service: 100 instances.
- Location Service: 200 instances.
- Mapping Service: 300 instances.

When ride requests increase, Uber can scale the affected services rather than scaling the entire application.

---

## 13. How Modern Applications Use Both Scaling Strategies

Most production applications use a combination of vertical and horizontal scaling.

### Example Architecture

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]

    LB --> S1[App Server 1]
    LB --> S2[App Server 2]
    LB --> S3[App Server 3]

    S1 --> R[(Redis Cache)]
    S2 --> R
    S3 --> R

    S1 --> DB[(Database)]
    S2 --> DB
    S3 --> DB

    S1 --> S3B[(AWS S3)]
    S2 --> S3B
    S3 --> S3B
```

- Application servers → Horizontal scaling.
- Database → Often vertical scaling initially.
- Redis → Shared caching.
- S3 → Shared file storage.
- Load balancer → Distributes traffic.
- Auto Scaling → Automatically adjusts instances.

Databases can also be horizontally scaled, but distributed databases introduce additional complexity around consistency, replication and partitioning.

---

## 14. Important Interview Points

1. Horizontal scaling means adding more servers instead of upgrading an existing server.
2. It is also called Scaling Out.
3. Stateless architecture makes horizontal scaling easier.
4. JWT allows multiple servers to independently validate authentication.
5. Redis can provide shared session storage and caching.
6. AWS S3 provides shared object storage.
7. Load balancers distribute traffic across application servers.
8. Auto Scaling automatically adjusts the number of instances.
9. Centralized logging helps debug distributed applications.
10. Fault tolerance improves because the application doesn't depend on one server.

---

## 15. Quick Revision

| Concept | Purpose |
|---|---|
| Horizontal Scaling | Add more servers |
| Stateless Architecture | Any server can handle any request |
| Load Balancer | Distributes traffic |
| Redis | Shared cache |
| S3 | Shared file storage |
| Auto Scaling | Automatically adds/removes servers |
| Fault Tolerance | Application can survive individual server failures |
| Service Discovery | Finds available service instances |
| Centralized Logging | Collects logs from multiple servers |
| Chaos Monkey | Tests resilience against failures |

---

## 16. What Comes Next?

The next important system design topic is **Load Balancing**.

Horizontal scaling gives us multiple servers, but we need a mechanism to distribute incoming traffic across those servers efficiently.

That is exactly what a load balancer does.