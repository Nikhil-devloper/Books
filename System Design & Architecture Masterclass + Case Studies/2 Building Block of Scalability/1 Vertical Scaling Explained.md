# **Vertical Scaling (Scaling Up)**

## **1. What is Vertical Scaling?**

**Vertical Scaling**, also called **Scaling Up**, means increasing the power of an existing server instead of adding more servers.

You upgrade the hardware of your current machine:

- Increase RAM.
- Increase CPU cores.
- Use faster storage.
- Upgrade to a more powerful machine.

**Simple example:**

Imagine your application is running on a server with:

- 8 GB RAM
- 2 CPU cores

As traffic increases, the server starts struggling.

Instead of adding another server, you upgrade the existing server to:

- 64 GB RAM
- 16 CPU cores

Now the same application can handle more traffic without changing its code.

## **2. How Vertical Scaling Works**

[System Design 101. DNS Resolution | by Kushal Banda | Bootcamp | Medium](https://images.openai.com/static-rsc-4/s-px0Dz0ubDcHqy5ZYPSwSW2wEej4A_ZqXhyhA8-PRR4j-Q7Zl8pMFBvuTfYpvVnP4KpRxxs_wJu5R4db0c7wooxeoC0cr-urnPXHYRyyINYAk4CBhryQ7s-YWzwbQF_UYR5bSgDqEnwik3YM0HwLjgkdEgdGj4cLnOIJ20LQ1s?purpose=inline)

[medium.com](https://medium.com/design-bootcamp/system-design-101-part-1-e7be99fdf02f?utm_source=chatgpt.com)

Incoming UsersApplication Server8 GB RAM + 2 CPUServer Struggles Under LoadUpgrade Server64 GB RAM + 16 CPUImproved Performance

The important point:

**Same server + More powerful hardware = Vertical Scaling**

## **3. Real-World Example: E-commerce Website**

Suppose you operate an e-commerce website.

Initially, your infrastructure looks like this:

| Resource                      | Configuration          |
| ----------------------------- | ---------------------- |
| RAM                           | 8 GB                   |
| CPU                           | 2 cores                |
| Normal traffic                | 1,000 concurrent users |
| Expected Black Friday traffic | 10,000 users           |

When traffic increases:

- Pages take 5 seconds to load.
- API requests start timing out.
- The server struggles to process requests.

### **Solution: Upgrade the server**

| Resource             | Before  | After    |
| -------------------- | ------- | -------- |
| RAM                  | 8 GB    | 64 GB    |
| CPU                  | 2 cores | 16 cores |
| Users (illustrative) | 1,000   | 10,000   |

The application code remains unchanged. Only the server capacity increases.

*Note: Actual user capacity depends on application design, database performance, caching and workload.*

## **4. Cost of Vertical Scaling**

As server configurations become more powerful, costs can increase significantly.

The following are illustrative monthly costs from the lecture, not current cloud-provider quotes.

| RAM      | CPU     | Monthly Cost |
| -------- | ------- | ------------ |
| 1 GB     | 1 vCPU  | $8           |
| 8 GB     | 2 vCPU  | $67          |
| 384 GB   | 96 vCPU | $4,600       |
| 3,904 GB | 128 CPU | $26,688      |

**Important observation:**

- Bigger servers are significantly more expensive.
- High-end hardware is specialized and costly.
- Increasing server capacity indefinitely is not economically practical.

## **5. Why Does Vertical Scaling Have Limits?**

### **A. Hardware limitations**

Every physical server has limitations.

You cannot keep increasing CPU and RAM forever.

Eventually, you reach the maximum hardware capacity supported by the machine.

### **B. Moore's Law**

Gordon Moore, Intel's co-founder, observed in 1965 that transistor density on integrated circuits approximately doubled every two years.

This observation helped explain the rapid growth in computing capabilities.

However, continuously shrinking transistors has become increasingly difficult because of physical and engineering limitations.

**Takeaway:** Hardware improvements cannot provide unlimited computing power.

### **C. CPU processing limitations**

Consider a hypothetical social network processing:

- 4 million likes per second.
- Each like requires 1 millisecond of CPU processing.

Calculation:

```plaintext
4,000,000 likes × 1 millisecond

= 4,000,000 milliseconds

= 4,000 seconds of CPU time per second
```

Therefore, approximately **4,000 CPU cores** would be needed just for this workload, assuming one core processes one such operation at a time.

A single server with 448 cores would not be sufficient.

This demonstrates why adding more power to one server eventually stops being practical.

## **6. When Should You Use Vertical Scaling?**

Vertical scaling is useful in several situations.

### **A. Small and Medium Applications**

For applications with moderate traffic, one powerful server is often sufficient.

Examples:

- Company websites.
- Small e-commerce applications.
- Internal business applications.
- Startup MVPs.

Benefits:

- Simple infrastructure.
- Easy deployment.
- No distributed-system complexity.
- Minimal code changes.

### **B. Databases**

Databases often benefit significantly from vertical scaling.

For example, increasing RAM allows more frequently accessed database data and indexes to remain in memory.

This can reduce disk I/O and improve query performance.

Companies often start with a powerful database server before considering database sharding or other distributed database techniques.

### **C. Applications That Are Difficult to Distribute**

Some applications are designed to run on a single machine.

Examples:

- Legacy enterprise applications.
- Certain scientific computing workloads.
- Some financial systems.

Distributing these applications may require significant architectural changes and development costs.

## **7. Advantages of Vertical Scaling**

| Advantage                         | Explanation                                             |
| --------------------------------- | ------------------------------------------------------- |
| No major code changes             | Usually, the existing application can continue running. |
| Simple architecture               | No need to manage multiple application servers.         |
| Less network latency              | Components can communicate locally.                     |
| Easier monitoring                 | Fewer servers to monitor.                               |
| Easier debugging                  | Simpler infrastructure to troubleshoot.                 |
| Simpler backup                    | Fewer machines to manage.                               |
| Immediate performance improvement | More CPU and RAM can improve performance.               |

## **8. Disadvantages of Vertical Scaling**

| Disadvantage                      | Explanation                                                          |
| --------------------------------- | -------------------------------------------------------------------- |
| Hardware limitations              | One server has a maximum capacity.                                   |
| Single Point of Failure           | If the server goes down, the application may become unavailable.     |
| Expensive                         | High-end servers can be very costly.                                 |
| Downtime                          | Upgrading hardware may require restarting or migrating the server.   |
| Vendor dependency                 | Specialized hardware may limit cloud-provider choices.               |
| Limited geographical distribution | One server cannot independently serve multiple geographical regions. |

## **9. Real-World Examples**

### **Stack Overflow**

Stack Overflow has historically demonstrated how a relatively small number of powerful servers, combined with aggressive optimization and caching, can serve substantial traffic.

The important lesson is that scaling is not always about adding more servers.

**Good code optimization + Caching + Powerful hardware = Better performance.**

### **Friendster**

Friendster was an early social networking platform that experienced serious performance and scalability problems as its user base grew.

Its difficulties illustrate the risk of relying on infrastructure that cannot evolve quickly enough with growing demand.

The lesson is that delaying architectural improvements can make scaling problems increasingly expensive to solve.

## **10. When Should You Move From Vertical to Horizontal Scaling?**

Consider horizontal scaling when:

1. Upgrading the existing server becomes too expensive.
2. You are approaching hardware limitations.
3. Server downtime is unacceptable.
4. You need better fault tolerance.
5. You need geographical distribution.
6. Your application needs to handle significantly more traffic.

## **11. Vertical vs Horizontal Scaling**

| Feature         | Vertical Scaling                 | Horizontal Scaling                   |
| --------------- | -------------------------------- | ------------------------------------ |
| Also called     | Scaling Up                       | Scaling Out                          |
| Approach        | Upgrade existing server          | Add more servers                     |
| Hardware        | More powerful machine            | Multiple machines                    |
| Code changes    | Usually not required             | May be required                      |
| Complexity      | Low                              | Higher                               |
| Hardware limit  | Yes, per server                  | Can add more servers                 |
| Fault tolerance | Limited with one server          | Can be improved with redundancy      |
| Cost            | Expensive at high configurations | Depends on workload and architecture |

## **12. Typical Scaling Journey**

Many applications start with vertical scaling because it is simple.

As traffic grows, they gradually introduce horizontal scaling.

Start ApplicationSingle ServerVertical ScalingTraffic Still Increasing?Continue With Vertical ScalingIntroduce Horizontal ScalingMultiple Application ServersLoad BalancerHandle More TrafficNoYes

An important point: You can combine both approaches.

For example:

- Application servers can scale horizontally.
- Database servers can scale vertically.
- Caching layers can be distributed.

## **Key Takeaways**

1. **Vertical Scaling = Scaling Up.**
2. Increase the CPU, RAM and hardware capacity of an existing server.
3. It is simple and usually requires minimal code changes.
4. It works well for small and medium applications.
5. Databases often benefit from vertical scaling.
6. Every server has a maximum hardware capacity.
7. High-end servers become increasingly expensive.
8. A single server can become a Single Point of Failure.
9. Horizontal scaling becomes useful when vertical scaling is no longer sufficient.
10. Both approaches can be used together.

**Remember:**

> Vertical Scaling means making one machine more powerful. Horizontal Scaling means adding more machines to distribute the workload.

## **Interview Question**

**Q: What is vertical scaling, and what are its disadvantages?**

Answer:

Vertical scaling means increasing the hardware capacity of an existing server, such as adding more RAM or CPU cores.

It is simple to implement and usually does not require major application code changes.

However, it has hardware limitations, can become expensive, may require downtime during upgrades, and creates a Single Point of Failure if the application depends on only one server.

*Next topic: Horizontal Scaling (Scaling Out) — How applications handle increasing traffic by adding multiple servers.*