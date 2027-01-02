
# Capacity Estimation (Back-of-the-Envelope Estimation)

## 1. What is Capacity Estimation?

Capacity estimation is the process of calculating the approximate infrastructure and resources required to handle the expected workload of a system.

It helps us estimate:

- User traffic
- Average and peak RPS
- Read and write traffic
- Storage requirements
- Network bandwidth
- Redis cache memory
- Application servers
- Database capacity

---

## 2. Questions to Ask the Interviewer

Before starting capacity estimation, ask the following questions:

1. How many daily active users (DAU) are expected?
2. How many requests does each user make per day?
3. What is the expected peak traffic multiplier?
4. What is the read-to-write ratio?
5. What is the average size of each stored record?
6. What is the average request and response size?
7. How long should we retain the data?
8. What is the database replication factor?
9. What percentage of data should be cached?
10. What is the expected cache hit ratio?
11. How many requests can a single server handle?
12. What is the expected annual growth rate?

If the interviewer does not provide these numbers, make reasonable assumptions and communicate them clearly.

---

## 3. Important Unit Conversions

### Time Conversions

| Time | Seconds |
|---|---:|
| 1 Minute | 60 |
| 1 Hour | 3,600 |
| 1 Day | 86,400 |
| 1 Month (30 days) | 2,592,000 |
| 1 Year | 31,536,000 |

For quick interview calculations:

    1 Day ≈ 100,000 seconds

This approximation underestimates RPS. Use exact values when finalizing infrastructure requirements.

### Storage Conversions

| Unit | Bytes |
|---|---:|
| 1 KB | 10^3 |
| 1 MB | 10^6 |
| 1 GB | 10^9 |
| 1 TB | 10^12 |
| 1 PB | 10^15 |

    1000 Bytes = 1 KB
    1000 KB = 1 MB
    1000 MB = 1 GB
    1000 GB = 1 TB
    1000 TB = 1 PB

### Number Conversions

| Number | Value | Indian System |
|---|---:|---|
| 1 Thousand | 10^3 | 1 Thousand |
| 1 Million | 10^6 | 10 Lakh |
| 10 Million | 10^7 | 1 Crore |
| 100 Million | 10^8 | 10 Crore |
| 1 Billion | 10^9 | 100 Crore |

---

## 4. Standard Capacity Estimation Flow

```mermaid
flowchart TD
    A[User Traffic] --> B[Average and Peak RPS]
    B --> C[Read and Write Traffic]
    C --> D[Storage Estimation]
    D --> E[Network Bandwidth]
    E --> F[Redis Cache Estimation]
    F --> G[Application Server Estimation]
    G --> H[Database Capacity Estimation]
```

---

## 5. Traffic Estimation

### Important Terms

- DAU: Daily Active Users
- MAU: Monthly Active Users
- RPS: Requests Per Second
- QPS: Queries Per Second
- TPS: Transactions Per Second

### Formulas

    Daily Requests = DAU × Requests Per User Per Day

    Average RPS = Daily Requests / 86400

    Peak RPS = Average RPS × Peak Multiplier

### Interview Question 1

Suppose we are designing a social media application.

| Parameter | Value |
|---|---:|
| Daily Active Users | 10 Million |
| Requests Per User Per Day | 20 |
| Peak Multiplier | 3 |

### Solution

#### Daily Requests

    10,000,000 × 20
    = 200,000,000
    = 200 Million Requests

#### Average RPS

    200,000,000 / 86400
    = 2314.8 RPS

Approximate calculation:

    200,000,000 / 100000
    = 2000 RPS

#### Peak RPS

    2314.8 × 3
    = 6944.4 RPS

Approximately 7000 RPS using the exact daily seconds.

### Interview Explanation

Assuming 10 million daily active users and 20 requests per user per day, the system receives 200 million requests daily.

The average traffic is approximately 2300 RPS, and with a peak multiplier of three, the system should handle approximately 7000 RPS.

### What if the Interviewer Directly Provides RPS?

Suppose the interviewer says the system receives 45 requests per second.

First clarify:

- Is it average RPS or peak RPS?
- Is it for the entire system or per user?

Assuming it is average system-wide RPS:

    Daily Requests = 45 × 86400
                   = 3,888,000

    Peak RPS = 45 × 3
             = 135 RPS

DAU is not mandatory if average RPS is already provided.

---

## 6. Read and Write Traffic Estimation

Read/write ratio helps determine whether a system is read-heavy or write-heavy.

### Formulas

    Read RPS = Total RPS × Read Percentage

    Write RPS = Total RPS × Write Percentage

    Daily Writes = Daily Requests × Write Percentage

### Interview Question 2

| Parameter | Value |
|---|---:|
| Daily Active Users | 5 Million |
| Requests Per User | 40 |
| Read Percentage | 80% |
| Write Percentage | 20% |
| Peak Multiplier | 4 |

### Solution

    Daily Requests = 5 Million × 40
                   = 200 Million

    Average RPS = 200 Million / 100000
                = 2000 RPS (Approx.)

    Peak RPS = 2000 × 4
             = 8000 RPS (Approx.)

#### Average Read Traffic

    2000 × 0.8 = 1600 RPS

#### Average Write Traffic

    2000 × 0.2 = 400 RPS

#### Peak Read Traffic

    8000 × 0.8 = 6400 RPS

#### Peak Write Traffic

    8000 × 0.2 = 1600 RPS

#### Daily Write Requests

    200 Million × 0.2
    = 40 Million Writes

### Final Result

| Metric | Approximate Value |
|---|---:|
| Daily Requests | 200 Million |
| Average RPS | 2000 |
| Peak RPS | 8000 |
| Average Read RPS | 1600 |
| Average Write RPS | 400 |
| Peak Read RPS | 6400 |
| Peak Write RPS | 1600 |

### Architecture Decisions

For read-heavy systems:

- Redis Cache
- Database Read Replicas
- Database Indexing
- CDN for suitable content

For write-heavy systems:

- Batch Processing
- Query Optimization
- Vertical Scaling
- Database Sharding when necessary
- Asynchronous Processing using Kafka

---

## 7. Storage Estimation

Storage estimation determines how much data the system generates and stores over time.

### Formulas

    Daily Storage = New Records Per Day × Record Size

    Monthly Storage = Daily Storage × 30

    Yearly Storage = Daily Storage × 365

    Total Storage = Yearly Storage × Retention Years

    Physical Storage = Total Storage × Replication Factor

### Interview Question 3

Design a URL Shortener with the following requirements:

| Parameter | Value |
|---|---:|
| New URLs Per Day | 10 Million |
| Record Size | 500 Bytes |
| Retention | 5 Years |
| Replication Factor | 3 |

### Solution

#### Daily Storage

    10,000,000 × 500
    = 5,000,000,000 Bytes
    = 5 GB

#### Monthly Storage

    5 × 30 = 150 GB

#### Yearly Storage

    5 × 365 = 1825 GB
            = 1.825 TB

#### Five-Year Storage

    1.825 × 5 = 9.125 TB

#### Storage Including Replication

    9.125 × 3 = 27.375 TB

### Replication Architecture

```mermaid
flowchart TD
    A[Primary DB - 9.125 TB] --> B[Replica 1 - 9.125 TB]
    A --> C[Replica 2 - 9.125 TB]
```

### Final Result

| Metric | Storage |
|---|---:|
| Daily Storage | 5 GB |
| Monthly Storage | 150 GB |
| Yearly Storage | 1.825 TB |
| Five-Year Logical Storage | 9.125 TB |
| Total Physical Storage | 27.375 TB |

### Important Points

- Replication factor 3 means three total copies of data.
- Logical storage is the original data size.
- Physical storage includes replicated copies.
- Additional storage is required for indexes, transaction logs, backups and database overhead.
- Replication is not a replacement for backups.

---

## 8. Network Bandwidth Estimation

Network bandwidth determines how much data travels between clients and servers per second.

### Types

- Incoming Bandwidth: Client to Server
- Outgoing Bandwidth: Server to Client

### Formulas

    Incoming Bandwidth = RPS × Request Size

    Outgoing Bandwidth = RPS × Response Size

    Daily Data Transfer = Average Bandwidth × 86400

### Interview Question 4

| Parameter | Value |
|---|---:|
| Average RPS | 5000 |
| Peak RPS | 15000 |
| Request Size | 2 KB |
| Response Size | 20 KB |

### Solution

#### Average Incoming Bandwidth

    5000 × 2 KB
    = 10000 KB/s
    = 10 MB/s

#### Average Outgoing Bandwidth

    5000 × 20 KB
    = 100000 KB/s
    = 100 MB/s

#### Peak Incoming Bandwidth

    15000 × 2 KB
    = 30000 KB/s
    = 30 MB/s

#### Peak Outgoing Bandwidth

    15000 × 20 KB
    = 300000 KB/s
    = 300 MB/s

#### Daily Outgoing Data

    100 MB/s × 86400
    = 8,640,000 MB
    = 8640 GB
    = 8.64 TB

### MB/s vs Mbps

    1 Byte = 8 Bits

    1 MB/s = 8 Mbps

    300 MB/s = 2400 Mbps
             = 2.4 Gbps

Network capacity is generally measured in bits per second.

### Final Result

| Metric | Value |
|---|---:|
| Average Incoming | 10 MB/s |
| Average Outgoing | 100 MB/s |
| Peak Incoming | 30 MB/s |
| Peak Outgoing | 300 MB/s |
| Daily Outgoing Data | 8.64 TB |

Actual bandwidth also includes protocol overhead, internal service communication and replication traffic.

---

## 9. Redis Cache Memory Estimation

Caching frequently accessed data reduces database traffic and improves latency.

There are two separate calculations:

1. How much data should Redis store?
2. How many requests will Redis serve?

### Important Terms

#### Cache Percentage

Percentage of unique records stored in Redis.

#### Cache Hit Ratio

Percentage of read requests successfully served by Redis.

#### Cache Miss Ratio

    Cache Miss Ratio = 1 - Cache Hit Ratio

### Formulas

    Cached Records = Unique Records × Cache Percentage

    Cache Memory = Cached Records × Record Size

    Redis Hits = Read Requests × Cache Hit Ratio

    DB Reads = Read Requests × Cache Miss Ratio

### Interview Question 5

| Parameter | Value |
|---|---:|
| Daily Read Requests | 100 Million |
| Unique URLs Accessed | 10 Million |
| Cache Percentage | 20% |
| Record Size | 500 Bytes |
| Cache Hit Ratio | 80% |

### Solution

#### Number of Cached Records

    10 Million × 0.2
    = 2 Million Records

#### Redis Memory

    2,000,000 × 500
    = 1,000,000,000 Bytes
    = 1 GB

#### Requests Served by Redis

    100 Million × 0.8
    = 80 Million Requests

#### Requests Reaching Database

    100 Million × 0.2
    = 20 Million Requests

### Cache Architecture

```mermaid
flowchart TD
    A[100 Million Read Requests] --> B[Redis Cache]
    B -->|80% Cache Hit| C[80 Million Served by Redis]
    B -->|20% Cache Miss| D[20 Million Database Reads]
```

### Practice Example

| Parameter | Value |
|---|---:|
| Unique Records | 10000 |
| Cache Percentage | 20% |
| Record Size | 2 KB |
| Read Requests | 5000 |
| Cache Hit Ratio | 90% |

    Cached Records = 10000 × 0.2
                   = 2000

    Cache Memory = 2000 × 2 KB
                 = 4000 KB
                 = 4 MB

    Redis Hits = 5000 × 0.9
               = 4500

    DB Reads = 5000 × 0.1
             = 500

### Important Points

- Number of unique records and number of requests are different.
- Caching 20% of records does not mean serving only 20% of requests.
- Frequently accessed records can serve a large percentage of traffic.
- Cache hit ratio must be validated using actual access patterns.
- Redis memory estimation must consider keys, metadata, TTL, fragmentation, replication and headroom.

---

## 10. Application Server Estimation

Application server estimation determines how many instances are required to handle peak traffic.

Servers should not continuously operate at their maximum capacity.

### Formulas

    Effective Server Capacity =
        Maximum Server RPS × Target Utilization

    Required Servers =
        ceil(Peak RPS / Effective Server Capacity)

    N+1 Servers = Required Servers + 1

### Interview Question 6

| Parameter | Value |
|---|---:|
| Average RPS | 4000 |
| Peak RPS | 12000 |
| Maximum Server Capacity | 2000 RPS |
| Target Utilization | 75% |

### Solution

#### Effective Server Capacity

    2000 × 0.75 = 1500 RPS

#### Required Servers

    12000 / 1500 = 8 Servers

#### One-Server Failure Tolerance

    8 + 1 = 9 Servers

Even if one server fails, the remaining eight servers can handle the peak traffic at the target capacity.

### Architecture

```mermaid
flowchart TD
    A[Clients - 12000 RPS] --> B[Load Balancer]
    B --> S1[Server 1]
    B --> S2[Server 2]
    B --> S3[Server 3]
    B --> S4[Server 4]
    B --> S5[Server 5]
    B --> S6[Server 6]
    B --> S7[Server 7]
    B --> S8[Server 8]
    B --> S9[Server 9]
```

### Practice Example

| Parameter | Value |
|---|---:|
| Peak RPS | 20000 |
| Maximum Server Capacity | 5000 RPS |
| Target Utilization | 80% |

    Effective Capacity = 5000 × 0.8
                       = 4000 RPS

    Required Servers = 20000 / 4000
                     = 5

    Failure Tolerance = 5 + 1
                      = 6 Servers

### Important Points

- Always calculate effective capacity first.
- Always round the server count upwards.
- Server capacity should be determined through load testing.
- Target request capacity is not necessarily the same as CPU utilization.
- Use stateless application servers and load balancing.
- Deploy servers across independent availability zones.
- Consider autoscaling for dynamic traffic.

---

## 11. Database Capacity Estimation

Database capacity estimation helps determine:

- Number of read replicas
- Primary database write capacity
- Database utilization
- Whether database sharding is required

### Formulas

    DB Read QPS =
        Read RPS × Cache Miss Ratio × Queries Per Read

    DB Write QPS =
        Write RPS × Queries Per Write

    Read Replicas =
        ceil(DB Read QPS / Capacity Per Replica)

    Primary Utilization =
        (Write QPS / Primary Write Capacity) × 100

### Interview Question 7

| Parameter | Value |
|---|---:|
| Peak Read RPS | 10000 |
| Peak Write RPS | 2000 |
| Cache Hit Ratio | 80% |
| Read Replica Capacity | 1000 QPS |
| Primary Write Capacity | 3000 QPS |

Assume one database query per uncached read or write request.

### Solution

#### Redis Read Requests

    10000 × 0.8
    = 8000 RPS

#### Database Read Requests

    10000 × 0.2
    = 2000 QPS

#### Required Read Replicas

    2000 / 1000
    = 2 Read Replicas

#### Primary Database Capacity

    Write Traffic = 2000 QPS

    Primary Capacity = 3000 QPS

    2000 < 3000

Therefore, a single primary database can handle the write traffic.

#### Primary Utilization

    (2000 / 3000) × 100
    = 66.67%

### Architecture

```mermaid
flowchart TD
    A[Application Servers] -->|10000 Read RPS| B[Redis]
    A -->|2000 Write QPS| C[Primary DB]
    B -->|8000 Cache Hits| D[Cached Response]
    B -->|2000 Cache Misses| E[Read Router]
    E --> F[Read Replica 1]
    E --> G[Read Replica 2]
    C -. Replication .-> F
    C -. Replication .-> G
```

### Final Result

| Metric | Value |
|---|---:|
| Redis Hits | 8000 RPS |
| Database Reads | 2000 QPS |
| Read Replicas | 2 |
| Primary Database | 1 |
| Primary Utilization | 66.67% |

### What if Write Traffic Exceeds Primary Capacity?

Consider:

- Query optimization
- Batch processing
- Vertical scaling
- Reducing unnecessary writes
- Database partitioning
- Database sharding

Read replicas primarily help scale reads, not primary write throughput.

For production, consider additional replica capacity, replication overhead and automatic failover.

---

## 12. Complete System Design Capacity Estimation

### Interview Question 8: Design a URL Shortener

Design a URL shortener supporting 10 million daily active users.

### Requirements

| Parameter | Value |
|---|---:|
| Daily Active Users | 10 Million |
| Requests Per User Per Day | 20 |
| Read/Write Ratio | 90:10 |
| Peak Multiplier | 3 |
| URL Record Size | 500 Bytes |
| Data Retention | 5 Years |
| Replication Factor | 3 |
| Request Size | 1 KB |
| Response Size | 2 KB |
| Unique URLs Accessed Daily | 10 Million |
| Cache Percentage | 20% |
| Cache Hit Ratio | 80% |
| Maximum Server Capacity | 2000 RPS |
| Target Server Utilization | 75% |
| Read Replica Capacity | 1000 QPS |
| Primary Write Capacity | 3000 QPS |

Assumptions:

- Each write creates one new URL.
- Each uncached read requires one database query.
- Each write requires one database query.
- Read/write ratio remains constant during peak traffic.
- Traffic and record size remain constant over five years.
- Storage and cache overhead are excluded.

### Step 1: Traffic Estimation

    Daily Requests = 10 Million × 20
                   = 200 Million

    Average RPS = 200 Million / 100000
                = 2000 RPS (Approx.)

    Peak RPS = 2000 × 3
             = 6000 RPS (Approx.)

### Step 2: Read and Write Traffic

    Average Read RPS = 2000 × 0.9
                     = 1800

    Average Write RPS = 2000 × 0.1
                      = 200

    Peak Read RPS = 6000 × 0.9
                  = 5400

    Peak Write RPS = 6000 × 0.1
                   = 600

    Daily Writes = 200 Million × 0.1
                 = 20 Million

### Step 3: Storage Estimation

    Daily Storage = 20 Million × 500 Bytes
                  = 10 GB

    Yearly Storage = 10 × 365
                   = 3650 GB
                   = 3.65 TB

    Five-Year Storage = 3.65 × 5
                      = 18.25 TB

    Replicated Storage = 18.25 × 3
                       = 54.75 TB

### Step 4: Network Bandwidth

    Average Incoming = 2000 × 1 KB
                     = 2 MB/s

    Average Outgoing = 2000 × 2 KB
                     = 4 MB/s

    Peak Incoming = 6000 × 1 KB
                  = 6 MB/s

    Peak Outgoing = 6000 × 2 KB
                  = 12 MB/s

### Step 5: Redis Cache Estimation

    Cached Records = 10 Million × 0.2
                   = 2 Million

    Cache Memory = 2 Million × 500 Bytes
                 = 1 GB

    Peak Redis Hits = 5400 × 0.8
                    = 4320 RPS

    Peak DB Reads = 5400 × 0.2
                  = 1080 QPS

### Step 6: Application Server Estimation

    Effective Server Capacity = 2000 × 0.75
                              = 1500 RPS

    Required Servers = 6000 / 1500
                     = 4 Servers

    N+1 Servers = 4 + 1
                = 5 Servers

### Step 7: Database Capacity Estimation

    DB Read Traffic = 1080 QPS

    Read Replicas = ceil(1080 / 1000)
                  = 2 Replicas

    DB Write Traffic = 600 QPS

    Primary Capacity = 3000 QPS

    Primary Utilization = (600 / 3000) × 100
                        = 20%

A single primary database is sufficient for the estimated write traffic.

---

## 13. Final Capacity Estimation Summary

| Metric | Approximate Capacity |
|---|---:|
| Daily Active Users | 10 Million |
| Daily Requests | 200 Million |
| Daily Read Requests | 180 Million |
| Daily Write Requests | 20 Million |
| Average RPS | 2000 |
| Peak RPS | 6000 |
| Average Read RPS | 1800 |
| Average Write RPS | 200 |
| Peak Read RPS | 5400 |
| Peak Write RPS | 600 |
| Daily Storage | 10 GB |
| Yearly Storage | 3.65 TB |
| Five-Year Storage | 18.25 TB |
| Replicated Storage | 54.75 TB |
| Average Incoming Bandwidth | 2 MB/s |
| Average Outgoing Bandwidth | 4 MB/s |
| Peak Incoming Bandwidth | 6 MB/s |
| Peak Outgoing Bandwidth | 12 MB/s |
| Cached Records | 2 Million |
| Redis Memory | 1 GB |
| Peak Redis Hits | 4320 RPS |
| Peak Database Reads | 1080 QPS |
| Application Servers | 4 |
| Application Servers with N+1 | 5 |
| Read Replicas | 2 |
| Primary Database | 1 |
| Primary Utilization | 20% |

---

## 14. Exact vs Approximate Estimation

During interviews, we approximate one day as 100000 seconds for easy calculations.

However, one day actually contains 86400 seconds.

### Exact Calculations

    Average RPS = 200,000,000 / 86400
                = 2314.81

    Peak RPS = 2314.81 × 3
             = 6944.44

    Required Servers = ceil(6944.44 / 1500)
                     = 5

    N+1 Servers = 5 + 1
                = 6

### Comparison

| Metric | Approximate | Exact (Rounded) |
|---|---:|---:|
| Average RPS | 2000 | 2315 |
| Peak RPS | 6000 | 6944 |
| Peak Read RPS | 5400 | 6250 |
| Peak Write RPS | 600 | 694 |
| Redis Hits | 4320 | 5000 |
| Database Read QPS | 1080 | 1250 |
| Peak Incoming | 6 MB/s | 6.94 MB/s |
| Peak Outgoing | 12 MB/s | 13.89 MB/s |
| Application Servers | 4 | 5 |
| N+1 Servers | 5 | 6 |
| Read Replicas | 2 | 2 |
| Primary Utilization | 20% | 23.15% |

Storage and cache memory remain unchanged because they were calculated directly from daily record counts.

Always use exact values or conservative rounding when finalizing infrastructure capacity.

---

## 15. Final High-Level Architecture

The following architecture uses six application servers based on exact traffic estimation and one-server failure tolerance.

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]

    B --> C1[Application Server 1]
    B --> C2[Application Server 2]
    B --> C3[Application Server 3]
    B --> C4[Application Server 4]
    B --> C5[Application Server 5]
    B --> C6[Application Server 6]

    C1 --> D[Read Write Routing]
    C2 --> D
    C3 --> D
    C4 --> D
    C5 --> D
    C6 --> D

    D -->|Reads| E[Redis Cache]
    D -->|Writes| F[Primary Database]

    E -->|Cache Hit| G[Return Response]
    E -->|Cache Miss| H[Read Router]

    H --> I[Read Replica 1]
    H --> J[Read Replica 2]

    F -. Replication .-> I
    F -. Replication .-> J
```

This is a baseline capacity architecture.

For production-grade high availability, we should additionally consider:

- Redundant load balancers
- Multi-AZ deployment
- Redis replication and automatic failover
- Database primary failover
- Additional read replica capacity
- Monitoring and alerting
- Backups and disaster recovery
- Autoscaling
- Database sharding if storage or throughput requires it

---

## 16. Complete Formula Cheat Sheet

| Metric | Formula |
|---|---|
| Daily Requests | DAU × Requests Per User |
| Average RPS | Daily Requests / 86400 |
| Peak RPS | Average RPS × Peak Multiplier |
| Read RPS | Total RPS × Read Percentage |
| Write RPS | Total RPS × Write Percentage |
| Daily Writes | Daily Requests × Write Percentage |
| Daily Storage | Daily New Records × Record Size |
| Monthly Storage | Daily Storage × 30 |
| Yearly Storage | Daily Storage × 365 |
| Total Storage | Yearly Storage × Retention Years |
| Physical Storage | Logical Storage × Replication Factor |
| Incoming Bandwidth | RPS × Request Size |
| Outgoing Bandwidth | RPS × Response Size |
| Daily Data Transfer | Average Bandwidth × 86400 |
| Cached Records | Unique Records × Cache Percentage |
| Cache Memory | Cached Records × Record Size |
| Redis Hits | Read RPS × Cache Hit Ratio |
| Cache Miss Ratio | 1 - Cache Hit Ratio |
| DB Read QPS | Read RPS × Cache Miss Ratio × Queries Per Read |
| DB Write QPS | Write RPS × Queries Per Write |
| Effective Server Capacity | Maximum RPS × Target Utilization |
| Required Servers | ceil(Peak RPS / Effective Capacity) |
| N+1 Servers | Required Servers + 1 |
| Read Replicas | ceil(DB Read QPS / Replica Capacity) |
| Primary Utilization | Write QPS / Write Capacity × 100 |
| Concurrent Requests | Average RPS × Average Latency in Seconds |

---

## 17. Common Interview Mistakes

1. Confusing daily requests with requests per second.
2. Forgetting to calculate peak traffic.
3. Confusing read requests with unique records.
4. Confusing cache percentage with cache hit ratio.
5. Using maximum server capacity instead of effective capacity.
6. Forgetting to round server and replica counts upwards.
7. Confusing KB, MB, GB and TB.
8. Confusing MB/s with Mbps.
9. Forgetting database replication.
10. Ignoring database indexes and storage overhead.
11. Assuming one API request always generates one database query.
12. Using approximate RPS without correcting for underestimation.
13. Ignoring failure tolerance and availability requirements.
14. Assuming read replicas increase primary write capacity.
15. Choosing infrastructure capacity without load testing.

---

## 18. How to Explain Capacity Estimation in an Interview

Before starting capacity estimation, I would clarify the expected daily active users, requests per user, peak traffic multiplier, read/write ratio, average record size and retention period.

Based on these assumptions, I would calculate average and peak RPS, followed by read and write traffic.

Next, I would estimate storage requirements, including replication, and calculate incoming and outgoing network bandwidth.

For frequently accessed data, I would estimate Redis memory requirements and determine how much database traffic can be reduced through caching.

Finally, I would calculate the number of application servers and database read replicas required, considering target utilization, headroom and failure tolerance.

I would validate these estimates using load testing and production monitoring.

---

## 19. Key Takeaways

- Always clarify requirements before estimation.
- Communicate assumptions clearly.
- Use simple numbers for quick calculations.
- Design for peak traffic rather than average traffic alone.
- Calculate storage from new records, not total read requests.
- Cache frequently accessed data to reduce database load.
- Calculate effective server capacity before server count.
- Consider replication, redundancy and failure tolerance.
- Capacity estimation provides an approximate starting point.
- Actual infrastructure requirements must be validated through load testing.

---

## 20. Revision Sequence

    DAU
      ↓
    Daily Requests
      ↓
    Average RPS
      ↓
    Peak RPS
      ↓
    Read / Write RPS
      ↓
    Storage
      ↓
    Network Bandwidth
      ↓
    Redis Cache
      ↓
    Application Servers
      ↓
    Database Capacity

**Capacity Estimation Completed.**
