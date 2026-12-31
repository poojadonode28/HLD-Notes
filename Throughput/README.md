# Throughput in System Design

## 1. What is Throughput?

Throughput is the number of operations successfully
completed by a system per unit of time.

### Formula

```text
Throughput = Successfully Completed Operations / Total Time
```

### Example

Suppose a Spring Boot application successfully
processes 5000 requests in 10 seconds.

```text
Throughput = 5000 / 10
           = 500 RPS
```

---

## 2. Throughput Units

| System | Measurement |
|---|---|
| REST API | Requests/second |
| Database | Queries/second |
| Payment System | Transactions/second |
| Kafka | Messages/second |
| Network | MB/second |
| File Processing | Records/second |

---

## 3. Latency vs Throughput

| Latency | Throughput |
|---|---|
| Time required to complete one request | Number of operations completed per unit of time |
| Measured in milliseconds or seconds | Measured in RPS, TPS, QPS, etc. |
| Lower is generally better | Higher is generally better |
| Measures response speed | Measures processing capacity |

### Sequential Processing

Suppose each request takes one second.

```text
Time:       0s       1s       2s       3s
            |--------|--------|--------|

Request 1   [========]
Request 2            [========]
Request 3                     [========]
```

```text
Latency    = 1 second
Throughput = 1 RPS
```

### Concurrent Processing

```text
Time:       0s       1s
            |--------|

Request 1   [========]
Request 2   [========]
Request 3   [========]
```

```text
Latency    = 1 second
Throughput = 3 RPS
```

Latency remains the same, but throughput increases
because multiple requests are processed concurrently.

---

# Interview Questions

## Q1. How to Calculate Throughput?

Suppose a Spring Boot application receives
10,000 requests in 5 seconds.

```text
Total Incoming Requests = 10000
Successful Requests     = 9000
Failed Requests         = 1000
Total Time              = 5 seconds
```

### Incoming RPS

```text
Incoming RPS = Total Incoming Requests / Total Time

             = 10000 / 5

             = 2000 RPS
```

### Successful Throughput

```text
Throughput = Successful Requests / Total Time

           = 9000 / 5

           = 1800 RPS
```

### Failed Requests Per Second

```text
Failed RPS = 1000 / 5
           = 200 RPS
```

### Success Rate

```text
Success Rate = (Successful Requests / Total Requests) * 100

             = (9000 / 10000) * 100

             = 90%
```

### Summary

| Metric | Value |
|---|---:|
| Incoming RPS | 2000 |
| Successful Throughput | 1800 RPS |
| Failed RPS | 200 |
| Success Rate | 90% |
| Failure Rate | 10% |

### Interview Answer

Incoming RPS measures the number of requests
received by the system per second.

Successful throughput measures the number of
requests successfully completed per second.

These values can differ because of failures,
timeouts, or requests waiting to be processed.

---

## Q2. How Does Concurrency Affect Throughput?

Suppose a Spring Boot application has:

```text
Worker Threads          = 10
Request Processing Time = 200 ms
```

Each thread processes one request at a time.

### Step 1: Convert Milliseconds into Seconds

```text
200 ms = 200 / 1000
       = 0.2 seconds
```

### Step 2: Calculate Throughput of One Thread

```text
Throughput = 1 / Processing Time

           = 1 / 0.2

           = 5 RPS
```

### Step 3: Calculate Total Throughput

```text
Total Throughput = Number of Threads * Throughput Per Thread

                 = 10 * 5

                 = 50 RPS
```

### Formula

```text
Throughput = Number of Threads / Processing Time in Seconds
```

Or:

```text
Throughput = (Number of Threads * 1000) / Processing Time in ms
```

### Examples

| Threads | Processing Time | Theoretical Throughput |
|---:|---:|---:|
| 1 | 200 ms | 5 RPS |
| 10 | 200 ms | 50 RPS |
| 20 | 200 ms | 100 RPS |
| 50 | 200 ms | 250 RPS |
| 100 | 200 ms | 500 RPS |

### Java Implementation

```java
public class ThroughputCalculator {

    public static double calculateThroughput(
            int threads,
            double latencyInMs) {

        return (threads * 1000.0) / latencyInMs;
    }

    public static void main(String[] args) {

        double throughput = calculateThroughput(10, 200);

        System.out.println(throughput);
    }
}
```

### Output

```text
50.0
```

### Does Increasing Threads Always Increase Throughput?

No.

Increasing threads beyond system capacity
can introduce additional problems:

- CPU contention
- Context switching
- Memory consumption
- Database connection pool exhaustion
- Increased latency
- Resource contention

### Interview Answer

Concurrency improves throughput by allowing
multiple requests to be processed simultaneously.

However, increasing the number of threads does
not always increase throughput because shared
resources such as CPU, memory and database
connections can become bottlenecks.

The theoretical formula assumes all threads
are fully utilized and there are no other
resource bottlenecks.

---

## Q3. What is a Throughput Bottleneck?

A bottleneck is a component that limits
the overall processing capacity of a system.

### Example

```text
          Client
             |
             v
      Load Balancer
       10,000 RPS
             |
             v
    Spring Boot Application
         5,000 RPS
             |
             v
       MySQL Database
         2,000 QPS
```

Assume every API request requires exactly
one database query.

### Maximum System Throughput

```text
System Throughput = min(10000, 5000, 2000)

                  = 2000 RPS
```

MySQL is the bottleneck because it has
the lowest processing capacity.

### What if We Add More Application Servers?

```text
                Load Balancer
                 10,000 RPS
                      |
          +-----------+-----------+
          |                       |
    Spring Boot 1           Spring Boot 2
      5000 RPS                5000 RPS
          |                       |
          +-----------+-----------+
                      |
                MySQL Database
                  2000 QPS
```

Even though application capacity has
increased to 10,000 RPS, the database
can still handle only 2000 QPS.

```text
Maximum System Throughput = 2000 RPS
```

Adding more application servers does not
solve the database bottleneck.

### How to Increase Database Throughput?

| Technique | Purpose |
|---|---|
| Indexing | Improve query execution |
| Query Optimization | Reduce database processing time |
| Redis Caching | Reduce repeated database queries |
| Read Replicas | Distribute read traffic |
| Vertical Scaling | Increase CPU, RAM and disk capacity |
| Sharding | Distribute data and workload |
| Batch Processing | Reduce database communication overhead |
| Connection Pooling | Reuse database connections |

### Example: Redis Caching

Suppose every request performs one cacheable
database read.

```text
Incoming Traffic  = 10000 RPS
Cache Hit Ratio   = 80%
Cache Miss Ratio  = 20%
```

```text
Redis Hits = 10000 * 0.80
           = 8000 requests/second

MySQL QPS = 10000 * 0.20
          = 2000 QPS
```

Redis reduces the database workload.

The database can now theoretically support
10,000 incoming RPS, provided the application,
cache and other components have enough capacity.

### What if Each Request Requires Multiple Queries?

Suppose:

```text
Database Capacity   = 2000 QPS
Queries Per Request = 4
```

```text
Maximum API Throughput = 2000 / 4

                       = 500 RPS
```

### Formula

```text
Database-Limited Throughput =
    Database QPS / Queries Per Request
```

### How to Identify Bottlenecks?

Monitor:

- CPU utilization
- Memory utilization
- Database query latency
- Database connection pool utilization
- Thread pool utilization
- Kafka consumer lag
- Network utilization
- P95 and P99 latency

### Interview Answer

I would first identify the bottleneck before
scaling the system.

If MySQL is limiting throughput, adding more
application servers will not solve the problem.

I would optimize database queries, introduce
caching and consider read replicas, vertical
scaling or sharding depending on the workload.

---

## Q4. How Does Batch Processing Improve Throughput?

Batch processing means processing multiple
records together instead of processing
each record individually.

### Example

Suppose we need to insert 1000 records
into a MySQL database.

### Without Batch Processing

```sql
INSERT INTO users (name) VALUES ('User1');

INSERT INTO users (name) VALUES ('User2');

INSERT INTO users (name) VALUES ('User3');

-- Continue until 1000 records
```

If each query is sent individually:

```text
Total Records       = 1000
Database Round Trips = 1000
```

### With Batch Processing

Instead of inserting one record at a time,
we insert 100 records together.

```sql
INSERT INTO users (name)
VALUES
    ('User1'),
    ('User2'),
    ('User3'),
    ('User4'),
    ('User5');
```

The actual batch would contain 100 records.

```text
Total Records = 1000
Batch Size    = 100

Total Batches = 1000 / 100

              = 10
```

### Formula

```text
Total Batches = ceil(Total Records / Batch Size)
```

### Comparison

| Metric | Without Batching | With Multi-row Inserts |
|---|---:|---:|
| Total Records | 1000 | 1000 |
| Records Per Operation | 1 | 100 |
| Database Round Trips | 1000 | 10 |
| Network Overhead | High | Lower |
| Write Throughput | Lower | Higher |

### Round Trip Reduction

```text
Reduction = (1000 - 10) / 1000 * 100

          = 99%
```

This assumes each multi-row INSERT requires
one database round trip.

### Spring Boot JdbcTemplate Implementation

```java
@Service
public class UserService {

    private final JdbcTemplate jdbcTemplate;

    public UserService(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void insertUsers(List<User> users) {

        jdbcTemplate.batchUpdate(
                "INSERT INTO users (name) VALUES (?)",
                users,
                100,
                (ps, user) -> {
                    ps.setString(1, user.getName());
                }
        );
    }
}
```

### MySQL JDBC Configuration

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/mydb?rewriteBatchedStatements=true
```

The rewriteBatchedStatements property allows
MySQL Connector/J to combine compatible
batched statements into multi-row statements.

Actual database round trips depend on the
JDBC driver and statement configuration.

### Advantages of Batch Processing

- Reduces network round trips.
- Reduces database communication overhead.
- Improves write throughput.
- Reduces overall execution time.
- Can reduce transaction commit overhead.

### Disadvantages of Large Batches

- Increased memory consumption.
- Longer database transactions.
- Increased lock duration.
- More records affected if a batch fails.
- Potential increase in individual record latency.

Batch size should be selected based on
load testing and database capacity.

### Interview Answer

Instead of executing 1000 individual INSERT
queries, I would use batch processing with
a batch size of 100.

This reduces the number of batches to 10
and can significantly reduce database round
trips and improve write throughput.

In Spring Boot, I can implement this using
JdbcTemplate.batchUpdate().

---

## Q5. What is Little's Law?

Little's Law describes the relationship between
concurrency, throughput and average latency
in a stable system.

### Formula

```text
L = λ * W
```

| Symbol | Meaning |
|---|---|
| L | Average number of requests in the system |
| λ | Average throughput per second |
| W | Average time spent in the system in seconds |

In simple terms:

```text
Concurrency = Throughput * Average Latency
```

### Example

Suppose a Spring Boot application has:

```text
Throughput      = 1000 RPS
Average Latency = 200 ms
```

### Step 1: Convert Milliseconds into Seconds

```text
200 ms = 200 / 1000

       = 0.2 seconds
```

### Step 2: Apply Little's Law

```text
Concurrency = Throughput * Average Latency

            = 1000 * 0.2

            = 200 requests
```

This means that, on average, 200 requests
are present in the system simultaneously.

These requests may be waiting or actively
being processed.

### Visualization

```text
1000 Requests/Second
          |
          v
+---------------------------+
|                           |
|    Spring Boot System     |
|                           |
|  200 In-flight Requests   |
|       On Average          |
|                           |
+---------------------------+
          |
          v
1000 Completed Requests/Second

Average Latency = 200 ms
```

### More Examples

| Throughput | Average Latency | Average Concurrency |
|---:|---:|---:|
| 1000 RPS | 100 ms | 100 |
| 1000 RPS | 200 ms | 200 |
| 1000 RPS | 500 ms | 500 |
| 2000 RPS | 200 ms | 400 |
| 5000 RPS | 100 ms | 500 |
| 10000 RPS | 200 ms | 2000 |

### Java Implementation

```java
public class LittlesLaw {

    public static double calculateConcurrency(
            double throughput,
            double latencyInMs) {

        double latencyInSeconds = latencyInMs / 1000;

        return throughput * latencyInSeconds;
    }

    public static void main(String[] args) {

        double concurrency =
                calculateConcurrency(1000, 200);

        System.out.println(concurrency);
    }
}
```

### Output

```text
200.0
```

### Other Little's Law Formulas

Calculate throughput:

```text
Throughput = Concurrency / Average Latency
```

Calculate average latency:

```text
Average Latency = Concurrency / Throughput
```

### Example: Calculate Throughput

```text
Concurrency     = 100 requests
Average Latency = 0.2 seconds

Throughput = 100 / 0.2

           = 500 RPS
```

### Example: Calculate Average Latency

```text
Concurrency = 200 requests
Throughput  = 1000 RPS

Average Latency = 200 / 1000

                = 0.2 seconds

                = 200 ms
```

### Why is Little's Law Important?

Little's Law helps with:

- Capacity estimation
- Concurrency estimation
- Thread pool planning
- Connection pool planning
- Queue management
- Performance optimization
- Understanding in-flight requests

### Important Considerations

- The system should be stable over the measurement period.
- Use average latency, not P99 latency.
- Always convert milliseconds into seconds.
- Use consistent measurement boundaries.
- Concurrent requests do not necessarily equal worker threads.
- Include waiting time when measuring total time in the system.

### Interview Answer

Little's Law states that the average number
of requests in a stable system equals throughput
multiplied by average latency.

If an application processes 1000 requests per
second with an average latency of 200 milliseconds,
there will be approximately 200 concurrent
requests in the system.

---

## 4. How to Increase System Throughput?

### Horizontal Scaling

Add more application instances to distribute
the incoming workload.

```text
             Load Balancer
                   |
       +-----------+-----------+
       |           |           |
    Server 1   Server 2   Server 3
    1000 RPS   1000 RPS   1000 RPS
```

```text
Theoretical Throughput = 3000 RPS
```

This assumes there are no shared bottlenecks.

### Vertical Scaling

Increase the resources of an existing server.

```text
Before:
CPU = 4 Cores
RAM = 8 GB

After:
CPU = 16 Cores
RAM = 32 GB
```

### Caching

Use Redis to reduce repeated database queries.

```text
Client
   |
Spring Boot
   |
 Redis Cache
   |
 MySQL (On Cache Miss)
```

### Asynchronous Processing

Use Kafka to decouple services and process
operations asynchronously.

```text
Order Service
      |
    Kafka
      |
Payment Consumers
      |
   Database
```

Multiple consumers can improve processing
throughput when sufficient Kafka partitions
and downstream capacity are available.

Kafka does not automatically increase the
processing capacity of the database.

### Optimization Techniques

| Technique | Benefit |
|---|---|
| Horizontal Scaling | Distribute workload |
| Vertical Scaling | Increase server resources |
| Multithreading | Process requests concurrently |
| Redis Caching | Reduce database workload |
| Database Indexing | Improve query performance |
| Read Replicas | Scale database reads |
| Sharding | Distribute database workload |
| Batch Processing | Reduce communication overhead |
| Kafka | Decouple asynchronous processing |
| Connection Pooling | Reuse existing connections |

---

## 5. How to Monitor Throughput?

### Monitoring Tools

- Spring Boot Actuator
- Micrometer
- Prometheus
- Grafana
- OpenTelemetry
- Apache JMeter
- k6

### Important Metrics

| Metric | Purpose |
|---|---|
| Incoming RPS | Incoming traffic |
| Successful RPS | Successful throughput |
| Failed RPS | Failed operations |
| Database QPS | Database workload |
| Kafka Consumer Lag | Pending message processing |
| Thread Pool Utilization | Worker thread capacity |
| CPU Utilization | CPU bottlenecks |
| Connection Pool Utilization | Database connection capacity |
| P95/P99 Latency | Performance under load |
| Error Rate | System failures |

Throughput should always be monitored together
with latency and error rate.

High throughput is not useful if the system
has unacceptable latency or a high failure rate.

---

## Quick Revision

| Concept | Definition |
|---|---|
| Throughput | Successfully completed operations per unit of time |
| Incoming RPS | Requests received per second |
| Latency | Time required to complete one request |
| Concurrency | Number of operations in progress |
| Bottleneck | Component limiting system capacity |
| Batch Processing | Processing multiple records together |
| Little's Law | Relationship between concurrency, throughput and latency |
| Horizontal Scaling | Add more servers |
| Vertical Scaling | Increase existing server resources |

---

## Important Formulas

```text
Incoming RPS =
    Incoming Requests / Total Time

Successful Throughput =
    Successful Requests / Total Time

Success Rate =
    (Successful Requests / Total Requests) * 100

Theoretical Thread Throughput =
    Number of Threads / Processing Time in Seconds

Database-Limited Throughput =
    Database QPS / Queries Per Request

Database QPS With Caching =
    Incoming RPS * Queries Per Request * Cache Miss Ratio

Total Batches =
    ceil(Total Records / Batch Size)

Little's Law:

Concurrency = Throughput * Average Latency

Throughput = Concurrency / Average Latency

Average Latency = Concurrency / Throughput
```

---

## Key Takeaways

- Throughput measures completed operations per unit of time.
- Incoming RPS and successful throughput can be different.
- Concurrency can improve throughput.
- Increasing threads does not always increase throughput.
- Identify the bottleneck before scaling.
- Adding application servers cannot fix a database bottleneck.
- Batch processing reduces database communication overhead.
- Redis caching reduces repeated database queries.
- Kafka helps decouple asynchronous workloads.
- Little's Law helps estimate average concurrent requests.
- Always convert milliseconds into seconds when using Little's Law.
- Monitor throughput together with latency and error rate.
- Validate theoretical capacity using load testing.
