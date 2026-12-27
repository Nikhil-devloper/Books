# How to Think Like an Architect

A developer often asks, **“How do I make this feature work?”** An architect also asks, **“How will it behave when many people use it, something breaks, or the product changes?”**

Architectural thinking means looking at the whole system: its users, parts, connections, costs, and future. It does not mean making every design complicated. It means choosing a design that fits the real needs.

```mermaid
flowchart LR
    D[Developer view<br/>Make the feature work] --> A[Architect view<br/>Make the whole system fit]
    A --> S[Scale]
    A --> R[Reliability]
    A --> C[Cost]
    A --> E[Change over time]
```

## 1. Think in trade-offs, not perfection

There is no design that is best at everything. A choice can make one thing better while making another thing harder. Architects name those costs and choose based on the product's needs.

```mermaid
flowchart TD
    Q[Design choice] --> B[What gets better?]
    Q --> P[What becomes harder or more expensive?]
    B --> X[Choose based on requirements]
    P --> X
```

For example, a payment system should avoid confirming a payment with uncertain or conflicting data. A social feed may be able to show a slightly old post for a short time instead of becoming unavailable. The right choice depends on what harm a user would experience.

| Example | Usually important | Possible trade-off |
|---|---|---|
| Payment | Correct amount and clear transaction status | A request may need to wait or be retried if a dependency is unavailable |
| Social feed | Keep the feed usable | A new post may take a little time to appear everywhere |

Consistency and availability are not simple switches where you can always pick one and discard the other. During a network partition, some distributed designs must choose whether to keep serving requests or wait until they can safely agree. The important question is: **what should this feature do when parts of the system cannot communicate?**

```mermaid
flowchart LR
    U[User request] --> N{Can system parts<br/>communicate?}
    N -->|Yes| O[Use normal behavior]
    N -->|No| P{What matters most<br/>for this operation?}
    P -->|Protect correctness| W[Wait, reject, or retry]
    P -->|Keep serving| F[Serve with a defined limit<br/>or possibly older data]
```

## 2. Ask what can fail

The happy path is the case where every component works. Architects also walk through failures: a database stops, a network slows down, a server runs out of space, or an outside service does not answer.

```mermaid
flowchart TD
    Start[For each component] --> Ask1{Can it fail?}
    Ask1 -->|Yes| Impact[What does the user notice?]
    Impact --> Protect[Can we prevent, limit, or isolate the failure?]
    Protect --> Recover[How do we recover and check data?]
    Ask1 -->|No| Start
```

Consider checkout when the payment provider is unavailable:

```mermaid
sequenceDiagram
    participant U as Customer
    participant C as Checkout
    participant P as Payment provider
    U->>C: Place order
    C->>P: Request payment
    alt Provider responds
        P-->>C: Payment result
        C-->>U: Show clear order status
    else Provider is unavailable
        P--xC: No response
        C-->>U: Explain status and next step
        Note over C: Keep enough information to safely retry or reconcile
    end
```

Possible choices include showing an error, keeping an order pending for later processing, or using another provider. Each has different costs and risks. A retry must be designed carefully so it does not charge the customer twice. A useful recovery plan answers:

- What state do we save before trying again?
- How do we know whether the first attempt actually succeeded?
- How many times do we retry, and how long do we wait?
- What does the customer see while the result is unknown?

## 3. Think in components and interfaces

Start with the main jobs in the system and the messages they exchange. An **interface** is the agreed way one part asks another part to do something. Each part can then be changed or scaled with less impact on the others.

For photo upload, a simple set of responsibilities could be:

```mermaid
flowchart LR
    U[User] --> UP[Upload service]
    UP -->|save original| ST[(Photo storage)]
    UP -->|request processing| IM[Image processor]
    IM -->|save resized copies| ST
    ST -->|photo link| UP
    UP -->|status and link| U
```

The diagram describes responsibilities, not a required set of separate servers. At first, these parts could even live in one application. Separate them when the benefits justify the extra operating work.

```mermaid
flowchart TD
    T[Photo processing gets busy] --> Choice{What is the bottleneck?}
    Choice -->|Upload handling| ScaleUpload[Add upload capacity]
    Choice -->|Image resizing| ScaleImage[Add image workers]
    Choice -->|Storage reads or writes| ScaleStorage[Improve storage path]
```

This is why components help: different work may need different capacity. Clear interfaces also make replacement easier. If image processing changes, the upload service should not need to know every internal detail of the processor.

```mermaid
flowchart LR
    A[Upload service] -->|stable request format| I[Image processing interface]
    I --> B[Processor version 1]
    I -. can be replaced by .-> C[Processor version 2]
```

## 4. Include cost in the design

Every architecture has a cost to build, run, monitor, and maintain. More servers or services may improve capacity, but they also add bills and operational work. Keep only the level of complexity that solves a real need.

```mermaid
flowchart TD
    X[Architecture option] --> Run[Compute and storage bill]
    X --> Ops[Monitoring and on-call work]
    X --> Build[Build and maintenance time]
    Run --> Total[Total cost over time]
    Ops --> Total
    Build --> Total
    Total --> Fit{Does the benefit justify it?}
```

### Example: choosing where logs live

The lecture gives a simplified example: an application creates **1 TB of logs each month**. If a hypothetical hot-storage option costs $500 per month and an archive option costs $50 per month, moving old logs to the archive could save $450 per month, or $5,400 per year. Those prices are example numbers, not a current quote.

```mermaid
flowchart LR
    L[New logs] --> H[(Fast storage<br/>recent logs)]
    H -->|after a week| A[(Lower-cost archive<br/>older logs)]
    Q[Need to investigate] --> H
    Q -->|older event| A
```

Before archiving, decide how quickly old logs must be searchable and how long they must be retained. Cheaper storage may make retrieval slower, so the savings must fit the support and investigation needs.

## 5. Plan for the full life cycle

A system keeps changing after launch. New features arrive, traffic grows, data formats change, and older choices may become a poor fit. Ask how a design can evolve and how difficult that change would be.

```mermaid
timeline
    title A system's life after launch
    Launch : Meet today's needs
    Growth : Recheck traffic and capacity
    New features : Extend the data and interfaces
    Migration : Move data safely if the design changes
    Ongoing work : Maintain, monitor, and reduce technical debt
```

For example, a document database might make an early product easy to build. Later, the product may need reports that join many kinds of related data. That could require new data structures or a migration. Do not assume a migration will definitely take months or cost a particular amount; estimate it from the actual data, downtime limits, and team capacity.

```mermaid
flowchart LR
    N[Need a new data model] --> Plan[Plan migration]
    Plan --> Copy[Copy existing data]
    Copy --> Check[Compare and validate]
    Check -->|Correct| Switch[Move reads and writes]
    Check -->|Problems| Fix[Repair and repeat checks]
    Fix --> Check
    Switch --> Watch[Monitor and keep rollback option]
```

Life-cycle questions to ask:

- How will we add the next likely feature?
- Can we change the data shape without losing records?
- How do we roll back if a deployment or migration goes wrong?
- What will this choice cost the team to operate next year?

## 6. Learn patterns and spot anti-patterns

Patterns are commonly useful ways to solve recurring problems. They are tools, not rules to apply everywhere. An anti-pattern is a design that often creates trouble.

### Single point of failure and redundancy

If one database is the only place the system can read or write important data, its failure may stop the whole feature. Redundancy gives the system another instance or path, but adds cost and requires a plan to keep copies usable.

```mermaid
flowchart LR
    subgraph One copy
        A[App] --> D[(Only database)]
        D -. fails .-> X[Feature stops]
    end
    subgraph Redundant copies
        B[App] --> P[(Primary)]
        P --> R[(Replica or backup)]
        P -. failure plan .-> R
    end
```

A backup is useful only if it can be restored. Test recovery and decide how much data loss and downtime are acceptable.

### Tight coupling and loose coupling

Parts are tightly coupled when a small change in one part forces changes in many others. Clear APIs and message formats can reduce that dependence. A message queue can help separate when work is requested from when it is performed, but queues also need retries, monitoring, and duplicate handling.

```mermaid
flowchart LR
    subgraph Tightly coupled
        A1[Service A] --> B1[Service B]
        A1 --> C1[Service C]
        B1 --> C1
        C1 --> D1[Service D]
    end
    subgraph Clear boundary
        A2[Service A] -->|agreed message| Q[(Queue)]
        Q --> W[Worker B]
    end
```

The goal is not to use a queue everywhere. Use one when buffering or asynchronous work helps meet a requirement.

## A practical architect's checklist

Use this sequence when a feature request arrives:

```mermaid
flowchart TD
    R[Understand the user need] --> W[Estimate workload and peaks]
    W --> C[Draw the main components and data flow]
    C --> F[List likely failures and recovery]
    F --> T[Compare trade-offs, including cost]
    T --> L[Check how the design can change later]
    L --> D[Choose the simplest design that meets the needs]
    D --> M[Measure it and revisit when facts change]
```

1. **Clarify the need:** What should the user be able to do? What must never happen?
2. **Estimate the workload:** How many requests, how much data, and what peak load?
3. **Draw the system:** Which components handle the work, and what do they exchange?
4. **Walk through failures:** What if a component or network is unavailable?
5. **Compare options:** What improves, what gets harder, and what does each option cost?
6. **Look ahead:** How might the product, data, or traffic change?
7. **Choose and measure:** Start with a design that fits. Check real behavior and adjust when evidence calls for it.

## Quick revision

- Architects think about the whole system, not only the code for one feature.
- There is no perfect design. Make trade-offs based on what the product needs most.
- For every important component, ask what happens when it fails and how the system recovers.
- Divide work into clear responsibilities and define how components communicate.
- Include build cost, operating cost, and team complexity in decisions.
- Plan for changes to features, data, and workload after launch.
- Patterns such as redundancy and loose coupling can help, but each brings costs and needs a fitting use case.

**Next lecture:** Functional and non-functional requirements.
