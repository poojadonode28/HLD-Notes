# QPS, RPS and TPS in System Design

## 1. RPS — Requests Per Second

RPS represents the number of requests a system
receives or handles per second.

### Formula

```text
RPS = Total Requests / Time in Seconds
```

### Example

Suppose 1000 users send one API request each
within one second.

```text
1000 Requests
      |
Spring Boot API
```

RPS = 1000

---

## 2. QPS — Queries Per Second

QPS represents the number of queries processed
per second.

It is commonly used to measure database load.

### Example

Suppose one API request executes three database queries.

```text
GET /api/orders/101
        |
        |-- SELECT order
        |-- SELECT customer
        |-- SELECT payment
```

If the application receives 1000 requests per second:

```text
RPS = 1000
Queries Per Request = 3

QPS = 1000 * 3
    = 3000
```

### Formula

```text
QPS = RPS * Average Queries Per Request
```

One API request can execute multiple database queries.

---

## 3. TPS — Transactions Per Second

TPS represents the number of transactions
processed per second.

A single transaction can contain multiple
database queries.

### Example

Suppose a user transfers Rs. 1000 to another user.

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 101;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 102;

INSERT INTO transactions (amount)
VALUES (1000);

COMMIT;
```

Here:

- API Requests = 1
- Data Modification Queries = 3
- Database Transactions = 1

If 100 such transfers complete per second:

```text
RPS = 100
QPS = 100 * 3 = 300
TPS = 100
```

### Formula

```text
TPS = Total Transactions / Time in Seconds
```

---

## 4. Difference Between RPS, QPS and TPS

| Metric | Full Form | Measures |
|---|---|---|
| RPS | Requests Per Second | API traffic |
| QPS | Queries Per Second | Query load |
| TPS | Transactions Per Second | Transaction processing |

### Relationship

```text
Client
   |
1000 API Requests/sec
   |
Spring Boot Application
   |
3000 Database Queries/sec
   |
1000 Transactions/sec
```

Assuming each request executes three queries
within one successful transaction:

```text
RPS = 1000
QPS = 3000
TPS = 1000
```

RPS and TPS are not always equal because one
request may execute zero, one or multiple transactions.

---

# Interview Questions

## Q1. Calculate RPS, QPS and TPS

Suppose an e-commerce application receives
2000 API requests per second.

Each API request executes four database queries
within a single successful transaction.

Calculate RPS, QPS and TPS.

### Solution

```text
RPS = 2000

QPS = 2000 * 4
    = 8000

TPS = 2000 * 1
    = 2000
```

| Metric | Result |
|---|---|
| RPS | 2000 |
| QPS | 8000 |
| TPS | 2000 |

---

## Q2. How to Calculate Average RPS?

Suppose an e-commerce application receives
10 million API requests per day.

Calculate the average RPS.

### Step 1: Convert Days into Seconds

```text
1 Minute = 60 Seconds
1 Hour   = 3600 Seconds
1 Day    = 24 * 60 * 60
         = 86400 Seconds
```

### Step 2: Calculate Average RPS

```text
Total Requests = 10,000,000

Average RPS = Total Requests / Total Seconds

Average RPS = 10,000,000 / 86,400
            = 115.74
            ≈ 116 RPS
```

### Common Calculations

| Daily Requests | Average RPS |
|---|---:|
| 100 Thousand | 1.16 |
| 1 Million | 11.57 |
| 10 Million | 115.74 |
| 100 Million | 1157.41 |
| 1 Billion | 11574.07 |

### Formula

```text
Average RPS = Daily Requests / 86400
```

---

## Q3. Average RPS vs Peak RPS

### Average RPS

Average RPS represents the average number of
requests received per second over a given period.

### Peak RPS

Peak RPS represents the maximum number of requests
received per second during a particular period.

### Example

```text
Morning Traffic   = 1000 RPS
Afternoon Traffic = 2000 RPS
Evening Traffic   = 5000 RPS
Midnight Traffic  = 500 RPS

Peak RPS = 5000
```

### Interview Question

Suppose:

```text
Average RPS    = 1000
Peak RPS       = 5000
Server Capacity = 1000 RPS
```

Should we design the system based on average
RPS or peak RPS?

### Solution

We should design the system to handle peak RPS.

```text
Required Servers = Peak RPS / Server Capacity

Required Servers = 5000 / 1000
                 = 5 Servers
```

However, five servers will operate at 100%
of their measured capacity during peak traffic.

### What if One Server Crashes?

```text
Total Servers     = 5
Failed Servers    = 1
Remaining Servers = 4

Available Capacity = 4 * 1000
                   = 4000 RPS

Incoming Traffic = 5000 RPS
```

The remaining servers cannot handle the complete load.

Therefore, we should provision additional capacity.

| Servers | Total Capacity | Utilization at Peak |
|---|---:|---:|
| 5 | 5000 RPS | 100% |
| 6 | 6000 RPS | 83.3% |
| 7 | 7000 RPS | 71.4% |
| 8 | 8000 RPS | 62.5% |

### Solutions

- Provision additional servers.
- Use horizontal scaling.
- Implement autoscaling.
- Use load balancing.
- Maintain sufficient spare capacity.
- Perform load testing.

### Interview Answer

I would design the system based on peak RPS
rather than average RPS.

Although five servers are theoretically sufficient,
I would provision additional capacity to handle
unexpected traffic spikes and server failures.

---

## Q4. How Does Redis Caching Reduce Database QPS?

Suppose:

```text
Incoming Traffic    = 2000 RPS
Queries Per Request = 1
Redis Cache Hit Ratio = 80%
```

Calculate the MySQL QPS after introducing Redis.

### Cache Hit

A cache hit occurs when the requested data
is available in Redis.

The application does not need to query MySQL.

### Cache Miss

A cache miss occurs when the requested data
is not available in Redis.

The application retrieves the data from MySQL.

### Solution

```text
Cache Hit Ratio  = 80%
Cache Miss Ratio = 100% - 80%
                 = 20%

Cache Hits = 2000 * 0.80
           = 1600

Cache Misses = 2000 * 0.20
             = 400

MySQL QPS = 400
```

### Architecture

```text
                Client
                   |
               2000 RPS
                   |
          Spring Boot Service
                   |
                 Redis
                   |
          +--------+--------+
          |                 |
      Cache Hit         Cache Miss
         80%                20%
          |                 |
      1600 RPS           400 RPS
          |                 |
    Return Cached         MySQL
         Data            400 QPS
```

### Before and After Redis

| Metric | Without Redis | With Redis |
|---|---:|---:|
| Application RPS | 2000 | 2000 |
| MySQL QPS | 2000 | 400 |
| Database Load Reduction | 0% | 80% |

### Formula

```text
Cache Miss Ratio = 1 - Cache Hit Ratio

Database QPS = RPS * Queries Per Request * Cache Miss Ratio
```

This formula assumes all the queries are cacheable
and cache hits avoid database queries.

### What if the Request Contains Read and Write Queries?

Suppose:

```text
Total RPS = 1000

Read Requests  = 800
Write Requests = 200

Cache Hit Ratio for Reads = 80%
```

Assuming one database query per request:

```text
Database Read QPS = 800 * 0.20
                  = 160

Database Write QPS = 200

Total Database QPS = 160 + 200
                   = 360
```

Caching reduces read queries, but writes still
need to be persisted in the database.

### Interview Answer

I would introduce Redis caching to reduce
the number of repeated database read queries.

With an 80% cache hit ratio, only 20% of
the cacheable read requests would reach MySQL.

This reduces database load and improves scalability.

---

## Q5. How to Calculate the Required Number of Servers?

Suppose:

```text
Peak Traffic       = 12000 RPS
Server Capacity    = 2000 RPS
Target Utilization = 75%
```

How many servers are required?

### Step 1: Calculate Effective Server Capacity

We do not want to operate each server
at 100% of its capacity.

```text
Effective Server Capacity = Server Capacity * Target Utilization

Effective Server Capacity = 2000 * 0.75
                          = 1500 RPS
```

### Step 2: Calculate Required Servers

```text
Required Servers = Peak RPS / Effective Server Capacity

Required Servers = 12000 / 1500
                 = 8 Servers
```

### Comparison

| Servers | RPS Per Server | Utilization |
|---|---:|---:|
| 6 | 2000 | 100% |
| 7 | 1714 | 85.7% |
| 8 | 1500 | 75% |
| 9 | 1333 | 66.7% |

### Why Not Six Servers?

```text
6 Servers * 2000 RPS = 12000 RPS
```

Six servers can theoretically handle the traffic,
but every server operates at 100% capacity.

There is no spare capacity for:

- Unexpected traffic spikes
- Server failures
- Increased processing requirements

Therefore, eight servers are required to maintain
the target utilization of 75%.

### What if One Server Fails?

```text
Total Servers     = 8
Failed Servers    = 1
Remaining Servers = 7

RPS Per Server = 12000 / 7
               ≈ 1714 RPS

Utilization = (1714 / 2000) * 100
            ≈ 85.7%
```

To maintain 75% utilization even after one
server fails, provision nine servers.

This is an example of N+1 redundancy.

```text
Required Servers = 8
Additional Server = 1

Total Servers = 9
```

### Formula

```text
Required Servers = ceil(
    Peak RPS / (Server Capacity * Target Utilization)
)
```

### Java Implementation

```java
public class ServerCapacity {

    public static int calculateServers(
            double peakRps,
            double serverCapacity,
            double targetUtilization) {

        double effectiveCapacity =
                serverCapacity * targetUtilization;

        return (int) Math.ceil(
                peakRps / effectiveCapacity
        );
    }

    public static void main(String[] args) {

        int servers = calculateServers(
                12000,
                2000,
                0.75
        );

        System.out.println(servers);
    }
}
```

### Output

```text
8
```

### Interview Answer

I would calculate the effective capacity of
each server based on the target utilization.

If a server can handle 2000 RPS and we want
to operate it at 75% capacity, its effective
capacity is 1500 RPS.

For 12000 peak RPS, we need eight servers.

I would provision an additional server if we
need to maintain the same utilization during
a single-server failure.

---

## Important Considerations

Server capacity should be measured using load testing.

The actual capacity depends on:

- CPU and memory
- Database performance
- Network bandwidth
- API processing complexity
- Connection pool size
- External service latency
- Cache hit ratio

The target utilization in these examples represents
a percentage of measured request-handling capacity.

It does not necessarily represent CPU utilization.

Adding more application servers does not guarantee
higher RPS if the database or another shared
component becomes a bottleneck.

---

## Quick Revision — Formulas

| Metric | Formula |
|---|---|
| RPS | Total Requests / Seconds |
| Average Daily RPS | Daily Requests / 86400 |
| QPS | RPS * Average Queries Per Request |
| TPS | Total Transactions / Seconds |
| Cache Miss Ratio | 1 - Cache Hit Ratio |
| Cached Read QPS | Read RPS * Queries Per Request * Cache Miss Ratio |
| Effective Server Capacity | Server Capacity * Target Utilization |
| Required Servers | ceil(Peak RPS / Effective Server Capacity) |
| Server Utilization | Traffic Per Server / Server Capacity * 100 |
| N+1 Redundancy | Required Servers + 1 |

---

## Key Takeaways

- RPS measures request traffic.
- QPS measures query load.
- TPS measures transaction processing.
- One API request can execute multiple queries.
- One transaction can contain multiple queries.
- Design systems to handle peak RPS.
- Redis caching reduces database read QPS.
- Avoid operating servers at maximum capacity.
- Maintain spare capacity for traffic spikes.
- Use autoscaling to handle changing traffic.
- Use N+1 redundancy to tolerate a server failure.
- Perform load testing to determine actual server capacity.
