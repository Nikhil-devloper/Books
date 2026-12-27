# Back-of-the-Envelope Calculations — Part 1

Back-of-the-envelope calculations are quick estimates used to understand the **size of a system** before choosing its architecture. They help answer questions such as:

- How much data will we store?
- How much network capacity will we need?
- Which part of the system will use the most resources?

The goal is a useful estimate, not an exact answer. State your assumptions, use easy numbers, and keep track of the units.

## 1. Storage units to remember

For these estimates, use decimal units: each step is 1,000 times larger.

| Unit | Approximate size |
|---|---:|
| 1 KB | 1,000 bytes |
| 1 MB | 1,000 KB = 1 million bytes |
| 1 GB | 1,000 MB = 1 billion bytes |
| 1 TB | 1,000 GB = 1 trillion bytes |
| 1 PB | 1,000 TB = 1 quadrillion bytes |

> **Note:** Some computer tools use 1,024-based units (KiB, MiB, GiB). For quick system-design estimates, decimal units make the math simpler. Be consistent.

### Handy example sizes

| Data | Rough size used in estimates |
|---|---:|
| One basic text character | About 1 byte |
| Short 280-character post, including some metadata | About 300 bytes |
| Smartphone photo | About 4 MB |
| HD video | About 50 MB per minute |
| 4K video | About 300 MB per minute |

Actual sizes vary with encoding, compression, and metadata. Treat these as starting assumptions, not fixed facts.

## 2. A simple way to multiply large numbers

Write large values as a number times a power of ten, multiply the small numbers, then combine the powers of ten.

**Example:** 500 million × 300 bytes

```text
500 million = 500 × 10⁶
300 bytes   =   3 × 10² bytes

500 × 3 = 1,500
10⁶ × 10² = 10⁸
1,500 × 10⁸ bytes = 150 × 10⁹ bytes = 150 GB
```

Useful landmarks: million = 10⁶, billion = 10⁹, trillion = 10¹². Rounding is fine when it preserves the order of magnitude.

## 3. Twitter: estimate daily storage for posts and photos

Start with:

```text
daily storage = items per day × average size per item
```

### Scenario assumptions

Assumptions:

- 500 million posts per day
- Each post uses about 300 bytes
- 10% of posts include a photo
- Each photo uses about 4 MB

**Post text and metadata**

```text
500 million × 300 bytes = 150 billion bytes ≈ 150 GB/day
```

**Photos**

```text
500 million × 10% = 50 million photos/day
50 million × 4 MB = 200 trillion bytes ≈ 200 TB/day
```

Photos use far more storage in this scenario: 200 TB compared with 150 GB of post text and metadata. This is why a Twitter-style system estimate should include media, not only posts.

> These figures are the lecture's hypothetical inputs for practicing the calculation. They should not be read as current, confirmed Twitter company data.

## 4. YouTube: estimate video delivery bandwidth

Bandwidth is the amount of data transferred over time. First calculate the total data, then divide by the time interval.

```text
average bandwidth = total data transferred ÷ elapsed time
```

### Three quick examples

**1. Uploading a 600 MB video in 10 minutes**

```text
600 MB ÷ 600 seconds = 1 MB/s
1 MB/s × 8 = 8 Mb/s
```

The average upload bandwidth is **8 Mb/s**.

**2. Serving 12 GB of data over 1 hour**

```text
12 GB = 12,000 MB
1 hour = 3,600 seconds
12,000 MB ÷ 3,600 seconds ≈ 3.3 MB/s
3.3 MB/s × 8 ≈ 26.4 Mb/s
```

The average bandwidth is about **26 Mb/s**.

**3. Delivering 900 TB of video over one day**

```text
900 TB = 900,000 GB
1 day = 86,400 seconds
900,000 GB ÷ 86,400 seconds ≈ 10.4 GB/s
10.4 GB/s × 8 ≈ 83.2 Gb/s
```

The average bandwidth is about **83 Gb/s**. To estimate peak capacity, account for busy-hour traffic; the peak may be several times the average.

Network speeds are usually written in **bits per second**. Storage sizes are usually written in **bytes**:

```text
1 byte = 8 bits
1 MB/s = 8 Mb/s
```

Capitalization matters: **MB** means megabytes, while **Mb** means megabits.

### Scenario assumptions

Assume 1 billion hours of viewing per day, at an average of 50 MB per minute.

```text
1 billion hours × 60 = 60 billion viewing minutes
60 billion minutes × 50 MB = 3,000 billion MB
                         ≈ 3,000 PB/day
```

A day has 86,400 seconds. For quick mental math, rounding to 100,000 seconds gives:

```text
3,000 PB ÷ 100,000 seconds ≈ 0.03 PB/s = 30 TB/s
30 TB/s × 8 ≈ 240 Tb/s
```

Using the exact 86,400 seconds gives about **34.7 TB/s**, or **278 Tb/s**. The rounded estimate is close enough to show the scale: hundreds of terabits per second. This is average delivery traffic under the assumptions; real traffic varies over time.

> This is a YouTube-style example using the lecture's assumed viewing volume and video size. It is not a published measurement of YouTube's actual traffic.

## 5. YouTube: plan for peak traffic and cache popular videos

Average traffic does not tell the whole story. Busy periods can be much higher than the average. A rough planning shortcut from the lecture is to estimate peak traffic at **2–3 times average**, then refine it using the system’s actual traffic pattern.

Popular content often accounts for a large share of requests. In a YouTube-style service, if a cache hit ratio is 80%, then:

```text
about 80% of requests are served from cache
about 20% reach the origin servers
```

Caching frequently requested content can reduce load and bandwidth needed at the origin. The cache still needs enough capacity and a way to keep its contents fresh.

## 6. Instagram: estimate long-term photo storage growth

```text
yearly storage = daily storage × 365
total stored = yearly storage × number of years retained
```

### Scenario assumptions

Assume 500 million active users each upload 2 photos a day, at 4 MB per photo.

```text
500 million × 2 = 1 billion photos/day
1 billion × 4 MB = 4 PB/day
4 PB/day × 365 ≈ 1,460 PB/year ≈ 1.46 EB/year
After 5 years: 1.46 EB × 5 ≈ 7.3 EB
```

This estimate counts only uploaded photo bytes. Videos, thumbnails, metadata, temporary files, and backups can add more. If an Instagram-style service keeps all photos, storage grows over time rather than resetting each year.

> These are simplified lecture assumptions for an Instagram-style calculation, not confirmed Instagram company data.

### Add replicas and backups to the Instagram storage estimate

If the design stores three copies of the data, a first-pass estimate is:

```text
storage including copies ≈ original storage × 3
7.3 EB × 3 ≈ 21.9 EB
```

Three copies is an assumption, not a universal rule. The real overhead depends on replication, backup retention, compression, and erasure coding. Backups and replicas also serve different purposes: replicas can help keep a service running, while backups help restore earlier data after deletion or corruption.

## 7. Quick checklist

When estimating storage or bandwidth:

1. **Name the workload:** items, users, or viewing time per day.
2. **Choose an average item size or bitrate.**
3. **Multiply for total data.** Keep the units visible.
4. **For bandwidth, divide by the time period** and convert bytes to bits if needed.
5. **Add retention and extra copies** when estimating stored data.
6. **Think about peak traffic and cache hits** when estimating network capacity.
7. **State assumptions and round sensibly.** The point is to find the right scale and the biggest cost drivers.

### Takeaways

- Media usually uses much more storage and bandwidth than small text records.
- Storage is measured in bytes; network rates are commonly measured in bits per second.
- Large estimates become manageable when expressed with powers of ten.
- Retention, replicas, and backups can multiply storage needs.
- Averages, peaks, and cache behavior describe different parts of traffic and should not be confused.

The next part of the lecture covers request-rate (QPS) calculations and server estimates.
