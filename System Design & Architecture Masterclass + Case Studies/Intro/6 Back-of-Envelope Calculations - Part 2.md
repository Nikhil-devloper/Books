# Back-of-the-Envelope Calculations — Part 2

Part 1 estimated storage and bandwidth. This part estimates **request rates** and **compute capacity**: roughly how many requests arrive per second, and how many machines might be needed to serve them.

These are first-pass estimates, not production capacity plans. State the workload and assumptions, keep units visible, and revisit the estimate with measurements and benchmarks. A server's capacity depends on its hardware, software, request mix, data, and latency target.

## 1. Estimate average and peak QPS

**QPS** means queries per second. In practice, it is often used for requests per second, though a request may perform multiple database queries.

```text
average QPS = total requests per day ÷ 86,400 seconds per day
```

For quick mental math, 86,400 seconds is often rounded to 100,000. The result is a convenient estimate, but it is about 14% lower than dividing by the exact number of seconds.

### Twitter-style read estimate

Assume 300 million daily active users each read 100 tweets per day:

```text
300 million users × 100 reads/user/day = 30 billion reads/day

Using 100,000 seconds/day:
30 billion ÷ 100,000 ≈ 300,000 read QPS

Using 86,400 seconds/day:
30 billion ÷ 86,400 ≈ 347,000 read QPS
```

The rounded estimate is useful for mental math; the exact calculation gives about **347,000 average read QPS** under these assumptions.

Traffic is not uniform throughout the day. A rough starting assumption is that peak load is **2–3 times average**:

```text
347,000 average read QPS × 2–3 ≈ 694,000–1,041,000 peak read QPS
```

The lecture's simplified rounded estimate gives 900,000 peak QPS (300,000 × 3). Real peaks depend on time zones, product behavior, and special events; use observed or modeled traffic when available.

### Write estimate and read-to-write ratio

Assume 500 million tweets are created per day:

```text
500 million writes/day ÷ 100,000 ≈ 5,000 write QPS
500 million writes/day ÷ 86,400 ≈ 5,800 write QPS
```

At a 3× peak assumption, that is about **15,000–17,400 peak write QPS**, depending on whether the rounded or exact average was used.

The daily totals imply:

```text
30 billion reads ÷ 500 million writes = 60 reads per write
```

This 60:1 ratio is a workload assumption, not a universal property of social networks. It suggests that read capacity may be a major design concern, but the ratio alone does not determine the architecture: write cost, feed-generation patterns, caching, and latency targets matter too.

> These Twitter-style numbers are hypothetical inputs for practicing the calculation, not confirmed current company measurements.

## 2. Estimate servers from workload and capacity

Start with the operation you need to serve, then estimate how many of those operations one server can handle at the required response time:

```text
servers at full capacity = peak workload ÷ workload per server
```

The following ranges are rough lecture examples only:

| Workload type | Illustrative capacity per server |
|---|---:|
| Simple cached responses | 50,000–100,000 QPS |
| API requests with moderate application logic | 5,000–10,000 QPS |
| Complex database or video-processing work | 100–1,000 QPS |

These figures are not interchangeable. A “QPS” number is meaningful only when the operation, data, hardware, and acceptable latency are specified. Benchmark a representative workload before using a number for procurement or production planning.

### Account for utilization and headroom

Planning to run every machine at 100% utilization leaves no room for bursts, failures, or uneven load. The lecture suggests a target around **60–70% CPU utilization**. Actual targets depend on the service and bottleneck; CPU alone may not represent capacity if the workload is limited by memory, storage, network, or a downstream service.

If 100 machines would be needed at full capacity, a 70% utilization target gives:

```text
100 ÷ 0.70 ≈ 143 machines
```

Use division by the target utilization when sizing capacity. Multiplying by 1.4 is a convenient approximation for a 70% target.

Redundancy and failure tolerance are additional considerations. Be explicit about how the buffer is defined:

- Adding 20% to a 5,000-machine baseline gives 6,000 machines.
- If the requirement is to keep the full baseline capacity after 10% of the fleet fails, size for `baseline ÷ 0.90`, which is about 11.1% extra, not exactly 10%.
- If utilization, redundancy, and failure tolerance all apply, combine them using the capacity that must remain available, rather than treating one buffer as a substitute for another.

## 3. Streaming example: concurrent connections

For a streaming service, concurrent viewers may be more useful than daily request counts. Assume 50 million viewers are streaming at peak and one server can sustain 10,000 concurrent streams:

```text
50 million concurrent streams ÷ 10,000 streams/server = 5,000 servers
```

That is a full-capacity baseline under the stated assumption. Adding 20% capacity gives 6,000 servers; another 10% added arithmetically gives 6,600. This is the lecture's illustrative buffer calculation, not a complete failure-tolerance or utilization plan.

For example, if the 10,000-stream figure is a hard full-capacity limit and the target is 70% utilization, the 5,000-server baseline becomes:

```text
5,000 ÷ 0.70 ≈ 7,143 servers
```

Further capacity for redundancy and failures must be derived from the service's failure scenario and regional placement. Streaming platforms also use distributed delivery networks and specialized infrastructure, so this simple server count should not be read as an estimate of any company's actual fleet.

Authentication, recommendations, profiles, and billing need their own workload estimates. For instance, if an authentication service peaks at 1 million QPS and a measured server sustains 10,000 QPS at the required latency:

```text
1,000,000 ÷ 10,000 = 100 servers at the assumed full capacity
```

At a 70% utilization target, the same estimate becomes about **143 servers**, before separately adding capacity for failures or regional requirements. The lecture's “500 recommendation servers” is an example placeholder; recommendation capacity depends heavily on model complexity, hardware acceleration, caching, and the latency objective.

## 4. Database connections and throughput

Connection limits are not the same thing as database QPS. A rough estimate can illustrate the relationship between connection occupancy and request rate:

```text
requests/second per connection ≈ 1 ÷ connection hold time in seconds
```

If each request holds a database connection for 100 ms (0.1 seconds), one continuously busy connection could complete about 10 such requests per second. At 200 connections:

```text
200 connections × 10 requests/second ≈ 2,000 requests/second
```

This assumes each request's database work and connection hold time are similar, and that the database can sustain the resulting workload. Real throughput may be lower because queries use different resources, requests may be queued, and the database has CPU, memory, storage, and lock-contention limits. Connection pooling helps reuse a bounded number of connections; it does not make the database itself capable of unlimited work.

If the database layer truly needs to sustain 100,000 QPS at 2,000 QPS per database, the arithmetic gives 50 database instances. That is usually a sign to revisit the assumptions and workload distribution, not an instruction to deploy 50 databases. Consider query efficiency, pooling, caching, partitioning, read replicas, and whether work can be served elsewhere.

### Estimate the effect of a cache

With a 90% cache hit rate, 90% of eligible requests are served by the cache and about 10% continue to the database:

```text
100,000 eligible requests/second × (1 − 0.90)
    = 10,000 database-bound requests/second
```

Under the simplified 2,000-QPS-per-database assumption, that would reduce the arithmetic estimate from 50 instances to 5. This only holds if the hit rate applies to the relevant workload and misses do not trigger substantially more database work. Cache capacity, invalidation, stale data, and hot keys also need consideration.

## 5. Geographic distribution

When serving multiple regions, split capacity according to the expected regional workload, then plan each region for its own failure and traffic scenarios. For example, with 1,000 baseline servers and this assumed distribution:

| Region | Traffic share | Baseline allocation |
|---|---:|---:|
| US | 30% | 300 |
| Europe | 25% | 250 |
| Asia | 35% | 350 |
| Other regions | 10% | 100 |

The shares sum to 100%. If a simple 20% capacity allowance is applied independently in every region, the illustrative totals are 360, 300, 420, and 120 servers (1,200 overall).

Do not assume the same percentage buffer is sufficient everywhere. A region may need to handle failover traffic from another region, and regional peaks may happen at different times. Latency, data residency, and availability requirements also affect placement.

## 6. Quick capacity reference

The lecture offers these broad rules of thumb:

| Resource | Illustrative figure |
|---|---:|
| One CPU core | About 1,000–10,000 simple operations/second |
| 32-core server | About 30,000–300,000 simple operations/second |
| Data-center network interface | Often 10 or 25 Gb/s |
| SSD | About 100,000 IOPS |
| HDD | About 100–200 IOPS |

These values vary widely with hardware generation, workload, access pattern, and configuration. “Operations per second” and IOPS are not application QPS: one application request can require many CPU operations or storage accesses. Treat this table as a reminder of the resource dimensions to investigate, not as a sizing guarantee.

## 7. Cost estimate

A first-pass monthly compute estimate is:

```text
monthly compute cost ≈ number of machines × cost per machine per month
```

For example, if the assumed machine price is $100–$500 per month:

```text
1,000 machines × $100–$500 = $100,000–$500,000/month
```

Cloud pricing depends on instance type, region, discounts, utilization, and whether capacity is reserved or on demand. This estimate also excludes data transfer, storage, managed services, support, and operational costs. Model those separately rather than hiding them in a generic server price.

Efficiency improvements can have significant impact, but calculate savings from the affected bill. A 20% reduction in a $1 million monthly bill would save $200,000 per month, or $2.4 million per year, if the workload and pricing remain constant.

## 8. Interview approach

For a clear first-pass estimate:

1. **Define the workload:** users, actions per user, average and peak rates, and request type.
2. **Calculate the rate:** divide daily volume by 86,400 seconds; use 100,000 only as a stated mental-math shortcut.
3. **Choose a capacity assumption:** tie it to the operation and required latency.
4. **Estimate the baseline:** divide peak demand by per-server capacity.
5. **Add utilization and failure headroom:** state how each allowance is applied.
6. **Check other constraints:** database, network, storage, regions, and cost may dominate.
7. **Call out uncertainty:** validate assumptions with load tests and production measurements.

Example phrasing:

> “Assuming one server sustains 10,000 requests per second for this workload at the target latency, a peak of one million QPS needs 100 servers at full capacity. At a 70% utilization target, that is about 143 servers, before adding capacity for the specific failure and regional requirements.”

This is more useful than giving a server count without its assumptions.

## Quick revision

- Average QPS is daily request volume divided by 86,400; rounding to 100,000 makes mental math easier but slightly lowers the result.
- Estimate peak traffic separately; a 2–3× multiplier is only a starting assumption.
- Server count depends on measured capacity for the actual operation and latency target.
- Plan for utilization below 100%, and calculate failure headroom from the capacity that must remain available.
- Connection count, cache hit rate, and server QPS are useful only when their assumptions match the workload.
- Regional demand, network, storage, and cost can change the estimate substantially.
- Use back-of-the-envelope math to find the scale and cost drivers, then validate with benchmarks and observed traffic.

**Next:** The lecture introduces a four-step framework for approaching system-design problems.
