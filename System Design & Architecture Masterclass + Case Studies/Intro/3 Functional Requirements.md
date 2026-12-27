# Functional Requirements

Functional requirements describe **what a system must do**. They name the actions users can take and the responses the system must provide.

“Build a chat app” is too broad to guide a design. It is a starting idea. We need to ask what people should be able to do in that app.

```mermaid
flowchart LR
    I[Vague idea<br/>Build a chat app] --> Q[Ask what users need to do]
    Q --> R1[Send messages]
    Q --> R2[Create group chats]
    Q --> R3[See delivery status]
    Q --> R4[Search messages]
```

Each answer can change the design. Text messages are different from large video files. Search needs different data access than sending a message. A clear list of behaviors gives the design something concrete to satisfy.

## Start with users and their goals

List the kinds of people who use the system. Then write down what each person needs to do. This helps reveal features that a broad product name can hide.

For an online store:

```mermaid
flowchart TD
    S[Online store] --> B[Buyer]
    S --> V[Seller]
    S --> A[Administrator]
    B --> B1[Search and view products]
    B --> B2[Manage cart and pay]
    B --> B3[Track order or request return]
    V --> V1[Create listings]
    V --> V2[Update stock]
    V --> V3[Review sales and returns]
    A --> A1[Manage accounts]
    A --> A2[Review transactions]
    A --> A3[Handle disputes]
```

One useful way to phrase a requirement is:

> **As a** [type of user], **I want to** [do something], **so that** [get a useful result].

Example: “As a buyer, I want to track my order so that I know when it is expected to arrive.” The user story explains the goal; acceptance rules make it testable.

```mermaid
flowchart LR
    U[Who?] --> G[What goal?]
    G --> O[What useful outcome?]
    O --> AC[What checks prove it works?]
```

## Clarify each feature

Do not stop at a feature name. Ask questions that uncover its behavior and boundaries.

For messaging, “send a message” could mean:

```mermaid
flowchart TD
    M[Send a message] --> K{What kind?}
    K --> T[Text and emoji?]
    K --> I[Image or file?]
    K --> V[Video?]
    M --> L{What limits?}
    L --> S[Maximum size?]
    L --> E[Does it expire?]
    M --> C{Can it change?}
    C --> ED[Can it be edited?]
    C --> DE[Can it be deleted?]
    M --> D{What does status mean?}
    D --> DEL[Accepted, delivered, or read?]
```

Supporting videos may require storage for large files and processing into playback-friendly formats. Supporting only text has different needs. Requirements shape the architecture, so clarify them before settling on components.

## Set the scope: must-have and later

A product may have many possible features, but the first release usually needs a smaller scope. An **MVP** (minimum viable product) is the smallest useful version that lets users complete the core task and helps the team learn.

For a video service, the first version might upload and play videos. Comments, subscriptions, live streams, and monetization could be added later if they are not needed to test the core experience.

```mermaid
flowchart LR
    R[All requested features] --> P[Prioritize by user value and need]
    P --> M[MVP: upload and play]
    P --> N[Later: comments and playlists]
    P --> F[Future: live streams and monetization]
```

| Priority | Meaning | Example for a video product |
|---|---|---|
| Must-have | Needed for the first useful release | Upload and play a video |
| Should-have | Valuable, but the first release can work without it | Playlists |
| Later or optional | Can wait until the core product is proven | Monetization features |

Priorities should come from product goals and user needs. The MVP is not simply the smallest amount of code; it must still be useful and safe to use.

## Make requirements measurable and testable

Words such as “fast,” “easy,” and “good” mean different things to different people. Replace them with observable behavior, limits, and conditions.

| Vague statement | More testable statement |
|---|---|
| Uploads should be quick | A 100 MB video upload completes within two minutes on the agreed test connection and conditions |
| Search should be good | 95% of searches return results within 200 ms under the specified workload |

These examples need their test conditions defined. “Standard broadband” can mean different speeds, and search latency depends on query mix and data size. Agree on what is measured, where, and under what load.

```mermaid
flowchart LR
    V[Vague: works quickly] --> M[Define action and user]
    M --> N[Set measurable target]
    N --> C[Specify test conditions]
    C --> T[Can the team verify it?]
```

Requirements can also include constraints that affect the design. For example, supporting a stated number of active users puts a scale boundary on the system. End-to-end encryption changes what the service can inspect: if only users hold the decryption keys, the server cannot read message text to provide ordinary server-side content search. These requirements need precise definitions and are closely related to non-functional requirements, which the next lecture covers.

## Find the requirements people forget

People often name the main action and overlook the surrounding rules. Ask what happens when users undo actions, change their minds, lose access, or encounter an error.

```mermaid
flowchart TD
    F[Feature: publish a post] --> P[Privacy: who can see it?]
    F --> E[Edit: can it be changed?]
    F --> D[Delete: what happens to replies?]
    F --> B[Block: what does the blocked person see?]
    F --> R[Report: how can harmful content be flagged?]
```

For a ride-sharing app, the obvious features include requesting a ride, accepting it, tracking the trip, and paying. More questions reveal additional behavior:

```mermaid
flowchart LR
    R[Ride requested] --> A{Driver accepts?}
    A -->|Yes| T[Track ride]
    A -->|Cancels| M[Find another driver or tell rider]
    T --> G{GPS signal available?}
    G -->|Yes| L[Update location]
    G -->|No| X[Show limited status and recover tracking]
    T --> P{Payment succeeds?}
    P -->|Yes| C[Complete trip]
    P -->|No| H[Explain next step and handle balance]
```

Other questions might include: Can the rider schedule a trip? When does surge pricing apply, and how is it shown? What if the driver cancels after accepting? Hidden behavior is still behavior the system needs to define.

## Think about change without overbuilding

Requirements evolve. A post feature might begin with text, then add emoji, images, video, and disappearing stories. Architects should avoid choices that make likely changes unnecessarily painful, while not building every future feature in advance.

```mermaid
timeline
    title One feature can grow over time
    First release : Text posts
    Next : Emoji and images
    Later : Video posts
    Later still : Stories that disappear
```

A sensible approach is to make today's requirement clear, identify likely changes, and keep boundaries understandable. Build future capability when there is a real reason, not just because it might be useful someday.

## A practical requirements workflow

```mermaid
flowchart TD
    I[Name the product goal] --> U[List user types]
    U --> S[Write user goals and stories]
    S --> Q[Ask detailed behavior questions]
    Q --> X[Include errors, edge cases, and permissions]
    X --> P[Prioritize first release and later work]
    P --> T[Make acceptance checks measurable]
    T --> D[Use requirements to guide the design]
    D -. new information .-> Q
```

For each important feature, write down:

1. **Who** uses it?
2. **What** action can they take?
3. **What result** should they see?
4. **What limits** apply, such as size, timing, or permissions?
5. **What happens** on errors, retries, cancellations, edits, and deletes?
6. **How will we check** that it works?
7. **Is it needed now**, or can it come later?

## Quick revision

- Functional requirements say what the system does for its users.
- A product label such as “chat app” is too vague; list specific user actions and outcomes.
- Identify user types and their different goals.
- Ask detailed questions about inputs, limits, statuses, edits, deletes, privacy, and failures.
- Prioritize core behaviors for a useful first release and defer lower-priority features deliberately.
- Make requirements testable by stating measurable outcomes and test conditions.
- Requirements guide architecture and evolve as the product changes.

**Next lecture:** Non-functional requirements.
