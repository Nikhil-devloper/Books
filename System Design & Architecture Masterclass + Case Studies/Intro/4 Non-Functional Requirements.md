# Non-Functional Requirements

Functional requirements describe **what** a system does. Non-functional requirements (NFRs) describe **how well** it does that work and under what conditions.

For example, “users can upload photos” is functional. “A photo upload should finish within a defined time on a stated connection” is a quality target. A feature can exist and still be frustrating or unsafe if its quality is poor.

```mermaid
flowchart LR
    F[Functional requirement<br/>Upload a photo] --> S[System behavior]
    N[Non-functional requirements<br/>How well and under what conditions?] --> S
    N --> P[Performance]
    N --> SC[Scalability]
    N --> A[Availability]
    N --> R[Reliability]
    N --> SEC[Security]
```

The lecture uses a photo-sharing service to illustrate the difference:

| Requirement | Kind | Example question |
|---|---|---|
| Users can upload photos | Functional | What file types and actions are supported? |
| Uploads finish within a target time | Performance | For what file size and connection? |
| Handle a very high upload rate | Scalability | What is the normal and peak load? |
| Service is operational for a target share of time | Availability | What is the measurement window and what counts as downtime? |
| Uploaded photos are not lost | Reliability / durability | How are data protected, backed up, and recovered? |

Numbers in requirements are not useful by themselves. Define the conditions, how to measure them, and which user actions they cover.

## 1. Performance: how quickly does it respond?

Performance is about the time and resources needed to complete work. **Latency** is the time for one operation to respond. A page load, an API request, and an image upload each need their own target.

```mermaid
flowchart LR
    U[User action] --> T[Measure elapsed time]
    T --> Q{Meets target<br/>under stated conditions?}
    Q -->|Yes| OK[Acceptable performance]
    Q -->|No| Find[Find the slow part]
    Find --> Fix[Improve and measure again]
```

Avoid vague targets like “the app should be fast.” Define the operation, workload, and percentile. For example: “95% of product-search API requests return within 200 ms during the agreed test workload.” The 95th percentile means 95 out of 100 measured requests are at or below that time; it does not say every request is that fast.

```mermaid
flowchart TD
    Req[Request arrives] --> App[Application work]
    App --> DB[Database query]
    DB --> Net[Network transfer]
    Net --> Resp[Response reaches user]
    App -. time spent .-> B[Measure each stage to find bottleneck]
    DB -. time spent .-> B
    Net -. time spent .-> B
```

The lecture mentions example targets such as pages under two seconds, API calls under 200 ms, and database queries under 100 ms. These are not universal standards. A suitable target depends on the operation, user expectations, workload, and measurement setup. A large report can reasonably take longer than a small status lookup.

## 2. Scalability: what happens as load grows?

Scalability is the ability to handle more work while continuing to meet important targets. Load may grow because there are more users, more actions per user, bigger files, or sharp traffic peaks.

```mermaid
flowchart LR
    L[More users or activity] --> W[More requests and data]
    W --> C{Can the system meet its targets?}
    C -->|Yes| O[Keep monitoring]
    C -->|No| B[Find the capacity bottleneck]
    B --> S[Choose a scaling change]
    S --> C
```

Two common ways to add capacity:

```mermaid
flowchart TD
    Need[Need more capacity] --> V[Vertical scaling]
    Need --> H[Horizontal scaling]
    V --> V1[Give one machine more CPU, memory, or storage]
    H --> H1[Add machines and spread work across them]
```

| Approach | Simple description | Things to consider |
|---|---|---|
| Vertical | Make an existing machine larger | Has practical size limits; a single machine can remain a failure point |
| Horizontal | Add machines and distribute work | Often needs load balancing and shared or coordinated state |

The lecture gives a streaming-service example: total registered users do not all watch at once. What matters for capacity is the number of simultaneous viewers and the traffic pattern, including peaks. “200 million users” alone does not tell us how many servers are needed.

```mermaid
xychart-beta
    title "Illustrative demand over time"
    x-axis [Quiet, Normal, Busy, Release peak, Quiet]
    y-axis "Relative requests" 0 --> 10
    line [1, 3, 4, 9, 2]
```

An architecture should be designed around a defined workload estimate. Automatic scaling can add or remove capacity, but it needs limits and monitoring; it cannot instantly fix every bottleneck, such as a saturated database or a slow external dependency.

## 3. Availability: is the service usable?

Availability describes the share of time a service is operational according to a defined measurement. It is often written as a percentage. An availability target needs a time window and a clear definition of what “available” means. A website that answers requests but cannot complete checkout may not count as fully available for buyers.

```mermaid
flowchart LR
    T[Measurement window] --> U[Time service meets availability definition]
    T --> D[Time service is unavailable]
    U --> P[Availability percentage]
    D --> P
```

Approximate annual downtime for common targets, assuming a 365-day year and that the service is measured continuously:

| Availability | Approximate downtime per year |
|---:|---:|
| 99% | 3 days, 15 hours, 36 minutes |
| 99.9% | 8 hours, 46 minutes |
| 99.99% | 52 minutes, 34 seconds |
| 99.999% | 5 minutes, 15 seconds |

These are arithmetic estimates, not guarantees about when downtime occurs. Some service agreements exclude planned maintenance or measure availability differently. Moving to a higher target usually adds cost and operational complexity, so choose a target that matches the business need.

```mermaid
flowchart LR
    Target[Higher availability target] --> More[More redundancy and recovery work]
    More --> Cost[More build and operating cost]
    Cost --> Choice[Choose a target the product needs and can support]
```

## 4. Reliability and durability: does it keep working correctly?

Reliability is the ability to perform the required work correctly over time, including when components fail. Availability and reliability are related but different: a service might be reachable while returning incorrect results, or briefly unavailable while preserving all data safely.

**Durability** is about whether saved data remains saved. A system can be available yet lose data, so important data needs protection and recovery plans.

```mermaid
flowchart TD
    E[Failure or bad condition] --> Detect[Detect it]
    Detect --> Limit[Limit the impact]
    Limit --> Recover[Recover service or data]
    Recover --> Verify[Check correctness]
    Verify --> Learn[Use the incident to improve]
```

Examples of reliability questions:

- If a server crashes during a request, can the user retry safely?
- If a payment response is delayed, how do we avoid charging twice?
- If data is deleted or corrupted, can we restore it, and how much might be lost?
- If one location fails, can another continue serving the important operation?

Backups help protect data only when restoration works. Replicas can help with availability, but they may copy a mistake or deletion too. Decide what recovery point (how much recent data loss is acceptable) and recovery time (how long restoration may take) the product can tolerate, then practice the recovery steps.

```mermaid
sequenceDiagram
    participant App as Application
    participant Main as Main data store
    participant Copy as Backup or replica
    App->>Main: Save important data
    Main-->>App: Confirm saved
    Main->>Copy: Copy data according to policy
    Note over Main,Copy: Test restore and verify correctness
```

## 5. Security: who can do what, and how is data protected?

Security requirements define how the system protects accounts, data, and operations. They include verifying identity (**authentication**), checking permissions (**authorization**), protecting data in transit and at rest, and recording important actions.

```mermaid
flowchart LR
    U[User or service] --> Auth[Authenticate identity]
    Auth --> Perm[Check permission for this action]
    Perm -->|Allowed| Data[Perform action and protect data]
    Perm -->|Denied| Stop[Reject and record as needed]
```

Make security expectations specific. “Secure messages” could mean encrypted between the user's device and server, or end-to-end encrypted so only participants can read them. Those are different designs. End-to-end encryption can also limit server-side features such as searching message contents.

## 6. Maintainability and operability: can the team run and change it?

A production system needs to be understood, monitored, fixed, and updated. Maintainability concerns how easily engineers can change it; operability concerns how well the team can deploy and run it.

```mermaid
flowchart TD
    System[Running system] --> Logs[Logs explain events]
    System --> Metrics[Metrics show health and trends]
    System --> Alerts[Alerts signal actionable problems]
    System --> Deploy[Safe deploy and rollback process]
    Logs --> Team[Team can diagnose and improve]
    Metrics --> Team
    Alerts --> Team
    Deploy --> Team
```

More services can help teams work independently, but they also mean more deployments, alerts, and failure paths to manage. Include team capacity in the design decision.

## Make every quality target testable

An NFR should state **what is measured**, **the target**, **the conditions**, and **how it is checked**.

```text
For [operation], under [workload and conditions],
[measured outcome] should meet [target],
checked by [measurement method] over [time window].
```

Example: “For product search, at 2,000 requests per second with the agreed test data, 95% of API responses should complete within 200 ms, measured at the service boundary over a 30-minute test.” This is only a sample; teams should choose values that fit their product.

```mermaid
flowchart LR
    Op[Operation] --> Load[Workload and conditions]
    Load --> Goal[Measured target]
    Goal --> Method[Measurement method and time window]
    Method --> Check[Can we test and monitor it?]
```

## Requirements can pull in different directions

Improving one quality can make another harder. Faster responses may need more machines or cached data. More redundancy can improve availability but increase cost. Stronger privacy may limit search or analytics. Make these tensions visible before choosing a design.

```mermaid
flowchart TD
    D[Design decision] --> P[Performance]
    D --> A[Availability]
    D --> S[Security and privacy]
    D --> C[Cost and complexity]
    P --> R[Choose a balance based on user and business needs]
    A --> R
    S --> R
    C --> R
```

## Quick revision

- Functional requirements say **what** the system does; NFRs say **how well** and under what conditions.
- Performance is response speed; measure latency for a named operation and workload.
- Scalability is the ability to handle growth while meeting important targets. Vertical scaling enlarges machines; horizontal scaling adds machines.
- Availability is the share of time the service meets its availability definition. Higher targets usually cost more.
- Reliability is correct behavior despite failures; durability concerns keeping saved data safe.
- Security, maintainability, and operability are also quality attributes to plan for.
- Make targets measurable with explicit conditions, methods, and time windows.
- Quality goals can conflict, so choose a balance that fits the product.

**Next:** Use the next lecture's topic when available.
