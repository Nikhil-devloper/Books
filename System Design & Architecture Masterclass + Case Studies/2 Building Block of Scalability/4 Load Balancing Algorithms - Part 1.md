# **Load Balancing Algorithms: Round Robin & Weighted Round Robin**

## **1. What is a Load Balancing Algorithm?**

A load balancing algorithm decides **which server should receive the next incoming request**.

It is the decision-making mechanism (brain) of a load balancer.

Different algorithms are useful in different situations depending on:

- Server capacity
- Traffic volume
- Request complexity
- Server performance

Two commonly used algorithms are:

1. Round Robin
2. Weighted Round Robin

## **2. Round Robin**

Round Robin distributes incoming requests equally across all available servers.

It follows a circular pattern.

### **How it works**

Suppose we have 3 application servers:

```plaintext
              Incoming Requests
                      |
                +-----------+
                |   Load    |
                | Balancer  |
                +-----------+
                 /    |    \
                /     |     \
               v      v      v
          Server 1 Server 2 Server 3

          Request 1 -> Server 1
          Request 2 -> Server 2
          Request 3 -> Server 3
          Request 4 -> Server 1
          Request 5 -> Server 2
          Request 6 -> Server 3
```

The pattern continues:

```plaintext
Server 1 -> Server 2 -> Server 3
     ^                       |
     |_______________________|
```

### **Example**

Suppose an e-commerce application receives 9,000 requests per second.

We have 3 identical application servers.

| Server    | Requests per second |
| --------- | ------------------- |
| Server 1  | 3,000               |
| Server 2  | 3,000               |
| Server 3  | 3,000               |
| **Total** | **9,000**           |

Each server receives an equal number of requests.

### **Advantages**

- Simple to implement.
- Equal request distribution.
- Predictable behaviour.
- Easy to debug.
- No complex calculations required.

### **Disadvantages**

- Does not consider server capacity.
- Does not consider actual server load.
- Treats simple and complex requests equally.
- Not suitable when servers have different hardware specifications.

### **When to use Round Robin?**

Use Round Robin when:

- All servers have similar hardware.
- All servers have similar processing capacity.
- Requests have approximately similar processing costs.
- You need simple and predictable load distribution.

## **3. Weighted Round Robin**

Weighted Round Robin is an improved version of Round Robin.

Instead of distributing requests equally, it distributes requests based on the **weight assigned to each server**.

A server with a higher weight receives more requests.

### **Why do we need it?**

Imagine you have three servers:

| Server   | CPU Cores | Capacity |
| -------- | --------- | -------- |
| Server 1 | 8         | Low      |
| Server 2 | 8         | Low      |
| Server 3 | 32        | High     |

With normal Round Robin, all servers receive 33% of the traffic.

This creates a problem:

- Older servers become overloaded.
- Powerful servers have unused capacity.
- Response times become inconsistent.

Weighted Round Robin solves this problem.

### **How it works**

Assign weights based on server capacity.

| Server    | Weight |
| --------- | ------ |
| Server 1  | 1      |
| Server 2  | 1      |
| Server 3  | 4      |
| **Total** | **6**  |

The distribution becomes:

```plaintext
              Load Balancer
                    |
          Weighted Round Robin
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Server 1  Server 2  Server 3
        Weight 1  Weight 1  Weight 4
          1x        1x        4x
```

For every 6 requests:

- Server 1 gets 1 request.
- Server 2 gets 1 request.
- Server 3 gets 4 requests.

### **Example**

Incoming traffic = 9,000 requests per second.

| Server    | Weight | Requests/sec |
| --------- | ------ | ------------ |
| Server 1  | 1      | 1,500        |
| Server 2  | 1      | 1,500        |
| Server 3  | 4      | 6,000        |
| **Total** | **6**  | **9,000**    |

Now the powerful server handles more traffic.

**Formula:**

```plaintext
Server Traffic =
(Total Requests × Server Weight) / Total Weight
```

For Server 3:

```plaintext
(9000 × 4) / 6 = 6000 requests/sec
```

## **4. How Does Weighted Round Robin Work Internally?**

One simple implementation uses a virtual list.

Suppose:

- Server A has weight 2.
- Server B has weight 3.

The load balancer creates this virtual list:

```plaintext
A -> B -> A -> B -> B
```

It then follows normal Round Robin through this list.

As a result:

- Server A receives 2 requests.
- Server B receives 3 requests.

Some implementations use more sophisticated calculations and counters, but the goal remains the same: distribute traffic proportionally to server weights.

## **5. Real-World Use Cases of Weighted Round Robin**

### **A. Canary Deployment**

Canary deployment means gradually releasing a new application version to a small percentage of users.

Example:

You have:

- Old application version.
- New application version.

Instead of sending all traffic to the new version immediately, gradually increase its traffic.

| Week   | Old Version Weight | New Version Weight | New Version Traffic |
| ------ | ------------------ | ------------------ | ------------------- |
| Week 1 | 19                 | 1                  | 5%                  |
| Week 2 | 15                 | 5                  | 25%                 |
| Week 3 | 10                 | 10                 | 50%                 |
| Week 4 | 1                  | 19                 | 95%                 |
| Week 5 | Removed            | Active             | 100%                |

Monitor:

- Error rates.
- Response times.
- Application performance.
- User complaints.

If something goes wrong, reduce the new version's weight.

**Important:** Traffic distribution can be changed through load balancer configuration without changing application code or redeploying the application.

### **B. Geographic Load Distribution**

Companies can distribute traffic across different geographical regions.

Example:

| Region | Weight | Traffic |
| ------ | ------ | ------- |
| USA    | 7      | 70%     |
| Europe | 2      | 20%     |
| Asia   | 1      | 10%     |

Weights can be adjusted according to regional traffic patterns and available capacity.

### **C. Cost Optimization**

Cloud providers offer different instance types.

For example:

- On-demand instances: More expensive but stable.
- Spot instances: Cheaper but can be interrupted.

Weighted distribution can help prioritize more reliable instances while still using cheaper capacity.

## **6. Limitations of Weighted Round Robin**

Although Weighted Round Robin is useful, it has some limitations.

### **1. Does Not Consider Actual Server Load**

Weights are predetermined.

Imagine Server 2 suddenly receives three PDF generation requests.

Each PDF request takes 5 seconds.

Server 2 now has approximately 15 seconds of processing work queued up.

But Weighted Round Robin does not automatically understand this increased workload.

It continues distributing requests according to configured weights.

### **2. Does Not Understand Request Complexity**

Different requests require different processing power.

Example:

| Request              | Processing Time |
| -------------------- | --------------- |
| Homepage API         | 50 ms           |
| User Profile API     | 50 ms           |
| PDF Generation API   | 5 seconds       |
| Video Processing API | Much higher     |

Round Robin treats every request as one request, regardless of its processing cost.

This can create uneven CPU and memory utilization.

### **3. Does Not Adapt to Real-Time Conditions**

It does not automatically detect situations such as:

- Garbage collection pauses.
- Memory leaks.
- Increasing response times.
- Sudden CPU spikes.

It continues distributing requests according to the configured pattern.

## **7. Round Robin vs Weighted Round Robin**

| Feature                     | Round Robin    | Weighted Round Robin       |
| --------------------------- | -------------- | -------------------------- |
| Distribution                | Equal          | Based on weight            |
| Server capacity             | Not considered | Considered through weights |
| Configuration               | Simple         | Requires weights           |
| Identical servers           | Suitable       | Suitable                   |
| Different server capacities | Not ideal      | Suitable                   |
| Canary deployment           | Limited        | Useful                     |
| Cost optimization           | Limited        | Useful                     |

## **8. Where Are These Algorithms Used?**

Examples mentioned in the lesson:

- **Nginx:** Uses Round Robin as its default upstream balancing method.
- **Kubernetes:** Service traffic distribution commonly uses round-robin-like balancing, depending on the networking implementation.
- **AWS Application Load Balancer:** Uses Round Robin within target groups as its default routing algorithm.

## **9. Interview Preparation**

**Q1. What is Round Robin load balancing?**

Round Robin distributes incoming requests equally across available servers in a circular sequence.

**Q2. What is Weighted Round Robin?**

Weighted Round Robin distributes requests based on the weights assigned to servers. Higher-weight servers receive more requests.

**Q3. Why do we need Weighted Round Robin?**

When servers have different processing capacities, equal distribution can overload weaker servers. Weighted Round Robin solves this by sending more traffic to powerful servers.

**Q4. What is the main limitation of Weighted Round Robin?**

It does not consider the actual real-time load or processing complexity of individual requests.

**Q5. Can Weighted Round Robin be used for Canary Deployment?**

Yes. We can gradually increase traffic to a new application version by changing its weight.

## **10. Key Takeaways**

- Round Robin distributes requests equally.
- Weighted Round Robin distributes requests proportionally to server weights.
- Round Robin works well when servers have similar capacities.
- Weighted Round Robin is useful when server capacities differ.
- Weighted Round Robin supports gradual traffic migration and canary deployments.
- Neither algorithm automatically understands the actual processing load of individual requests.

**Next Topic:** More intelligent load balancing algorithms:

- Least Connections
- IP Hash

GitHub Markdown ready

Save this as `round-robin-weighted-round-robin.md` in your System Design notes repository.