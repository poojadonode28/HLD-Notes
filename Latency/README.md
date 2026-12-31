# Latency in System Design

## 1. What is Latency?

Latency is the time required to complete a single
request or operation.

### Example

```text
Client ---- Request ----> Server
Client <--- Response ---- Server
```

```text
Request Sent      = 10:00:00.000
Response Received = 10:00:00.200

Latency = 200 milliseconds
```

### Formula

```text
Latency = Response Received Time - Request Sent Time
```

Lower latency means faster responses.

---

## 2. Components of Latency

Suppose a Spring Boot application communicates
with a MySQL database.

| Operation | Latency |
|---|---:|
| Request Network Latency | 20 ms |
| Application Processing | 30 ms |
| Database Operation | 100 ms |
| Response Network Latency | 20 ms |
| Total Latency | 170 ms |

```text
Total Latency = 20 + 30 + 100 + 20
              = 170 ms
```

In this example, the database operation is
the biggest contributor to latency.

---

## 3. Average Latency

Suppose five requests take the following time:

```text
Request 1 = 100 ms
Request 2 = 100 ms
Request 3 = 100 ms
Request 4 = 100 ms
Request 5 = 1000 ms
```

### Formula

```text
Average Latency = Total Response Time / Total Requests
```

### Calculation

```text
Average Latency = (100 + 100 + 100 + 100 + 1000) / 5
                = 1400 / 5
                = 280 ms
```

Although the average latency is 280 ms,
one user waited for an entire second.

Average latency can hide slow requests.

Therefore, we use latency percentiles.

---

## 4. Latency Percentiles

Latency percentiles help us understand how
requests are distributed based on response time.

| Percentile | Meaning |
|---|---|
| P50 | 50% of requests complete within this time |
| P90 | 90% of requests complete within this time |
| P95 | 95% of requests complete within this time |
| P99 | 99% of requests complete within this time |
| P99.5 | 99.5% of requests complete within this time |
| P99.9 | 99.9% of requests complete within this time |

### Example

Suppose our API processes 10,000 requests.

| Percentile | Latency | Requests Completed Within Time |
|---|---:|---:|
| P50 | 100 ms | 5000 |
| P90 | 200 ms | 9000 |
| P95 | 300 ms | 9500 |
| P99 | 800 ms | 9900 |
| P99.5 | 1000 ms | 9950 |
| P99.9 | 1500 ms | 9990 |

These counts represent the minimum number of
requests completing within each threshold.

### What is Tail Latency?

Tail latency refers to the response times of
the slowest requests in a system.

It is commonly monitored using:

- P95
- P99
- P99.5
- P99.9

Tail latency helps identify performance issues
that average latency may hide.

---

# Interview Questions

## Q1. How to Calculate Requests Using P99?

Suppose a Spring Boot application processes
10,000 requests.

```text
Total Requests = 10,000
P99 Latency    = 500 ms
```

How many requests complete within 500 ms?

### Solution

```text
Requests Within 500 ms = 10000 * 0.99
                       = 9900

Remaining Requests = 10000 * 0.01
                   = 100
```

Therefore:

- At least 9900 requests complete within 500 ms.
- Up to 100 requests take longer than 500 ms.

### General Formula

```text
Requests Within Threshold = Total Requests * Percentile / 100
```

### Example for Different Percentiles

For 10,000 requests:

| Percentile | Requests Within Threshold | Maximum Slower Requests |
|---|---:|---:|
| P90 | 9000 | 1000 |
| P95 | 9500 | 500 |
| P99 | 9900 | 100 |
| P99.5 | 9950 | 50 |
| P99.9 | 9990 | 10 |

### Interview Answer

P99 latency represents the response time within
which 99% of requests complete.

It helps us understand the experience of
users affected by slow requests.

---

## Q2. Average Latency vs P99 Latency

Suppose we have two applications.

| Metric | Application A | Application B |
|---|---:|---:|
| Average Latency | 100 ms | 150 ms |
| P95 Latency | 200 ms | 180 ms |
| P99 Latency | 5000 ms | 250 ms |

Which application would you prefer for a
production payment system?

### Solution

Application B is preferable, assuming other
factors such as reliability and availability
are comparable.

Although Application A has better average latency,
its P99 latency is significantly higher.

```text
Application A:

Average = 100 ms
P99     = 5000 ms

Application B:

Average = 150 ms
P99     = 250 ms
```

Application B provides more consistent
response times.

### Why is P99 Important?

High tail latency can cause:

- Poor user experience
- Request timeouts
- Unnecessary retries
- Resource exhaustion
- Cascading failures

### Interview Answer

I would prefer Application B because average
latency can hide slow requests.

P99 provides better visibility into tail latency.

For a payment system, consistent response times
are important to avoid timeouts, unnecessary
retries and poor user experience.

---

## Q3. What is the Difference Between Latency and Throughput?

### Latency

Latency is the time required to complete
a single request.

Example:

```text
One API Request = 200 ms

Latency = 200 ms
```

### Throughput

Throughput represents the number of requests
or operations successfully processed per unit of time.

Example:

```text
1000 Requests Completed in 1 Second

Throughput = 1000 RPS
```

### Comparison

| Latency | Throughput |
|---|---|
| Time required for one request | Number of completed requests per unit of time |
| Measured in ms or seconds | Measured in RPS, TPS, MB/s, etc. |
| Lower is generally better | Higher is generally better |
| Measures response speed | Measures processing capacity |

### Can a System Have High Latency and High Throughput?

Yes.

Suppose one request takes one second to complete.

### Sequential Processing

```text
Time:       0s       1s       2s       3s
            |--------|--------|--------|

Request 1   [========]
Request 2            [========]
Request 3                     [========]
```

```text
Latency    = 1 second per request
Throughput = 1 request per second
```

Assuming each request starts when the previous
request completes.

### Parallel Processing

```text
Time:       0s       1s
            |--------|

Request 1   [========]
Request 2   [========]
Request 3   [========]
```

```text
Latency    = 1 second per request
Throughput = 3 requests per second
```

Latency remains the same, but throughput
increases because multiple requests are
processed concurrently.

### Interview Answer

Latency measures how long an individual request
takes, whereas throughput measures how many
requests a system processes per second.

A system can achieve high throughput despite
high latency by processing multiple requests
concurrently.

---

## Q4. How to Reduce API Latency?

Suppose a Spring Boot API takes 1000 ms
to respond.

| Operation | Time |
|---|---:|
| Network | 50 ms |
| Application Processing | 100 ms |
| MySQL Query | 800 ms |
| Response Serialization | 50 ms |
| Total | 1000 ms |

The database query contributes 80% of
the total latency.

Therefore, we should optimize the database first.

### Step 1: Identify the Slow Query

Suppose we have the following query:

```sql
SELECT *
FROM orders
WHERE customer_id = 101;
```

We can use EXPLAIN to understand how MySQL
plans to execute this query.

### Step 2: What is EXPLAIN?

EXPLAIN helps us understand the execution
plan of a SQL query.

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 101;
```

It helps identify:

- Full table scans
- Index utilization
- Estimated number of rows examined
- Join execution plans
- Potential query optimization opportunities

EXPLAIN does not optimize the query itself.

It provides information that helps us
identify performance bottlenecks.

### Example Without Index

Suppose the orders table contains
10 lakh records.

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 101;
```

Illustrative output:

| table | type | possible_keys | key | rows | Extra |
|---|---|---|---|---:|---|
| orders | ALL | NULL | NULL | 1000000 | Using where |

Here:

```text
type = ALL
key  = NULL
rows = 1000000
```

MySQL plans to perform a full table scan.

It may examine all 10 lakh records
to find matching orders.

### Step 3: Create an Index

```sql
CREATE INDEX idx_customer_id
ON orders(customer_id);
```

An index helps MySQL locate matching
records without scanning the entire table,
when the optimizer chooses to use it.

### Step 4: Execute EXPLAIN Again

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 101;
```

Illustrative output:

| table | type | possible_keys | key | rows | Extra |
|---|---|---|---|---:|---|
| orders | ref | idx_customer_id | idx_customer_id | 50 | |

Now MySQL estimates that it needs to examine
approximately 50 matching records using the index.

### Before and After Indexing

| Metric | Without Index | With Index |
|---|---|---|
| Access Type | ALL | ref |
| Index Used | No | Yes |
| Estimated Rows Examined | 1000000 | 50 |

Actual results depend on the data distribution,
query and database statistics.

### Important EXPLAIN Columns

| Column | Meaning |
|---|---|
| table | Table being accessed |
| type | Method used to access the table |
| possible_keys | Indexes MySQL could use |
| key | Index selected by MySQL |
| rows | Estimated number of rows examined |
| filtered | Estimated percentage of rows passing the condition |
| Extra | Additional execution information |

### Common Access Types

| Type | Meaning |
|---|---|
| ALL | Full table scan |
| index | Full index scan |
| range | Scan a range of index values |
| ref | Lookup using a non-unique index or index prefix |
| eq_ref | Unique indexed lookup for each preceding row combination |
| const | At most one matching row using a constant unique-key lookup |

A full table scan is not always bad.

For small tables or queries that return a large
percentage of records, a full scan may be efficient.

### EXPLAIN vs EXPLAIN ANALYZE

#### EXPLAIN

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 101;
```

Provides the estimated query execution plan.

#### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 101;
```

Actually executes the query and provides
runtime information.

Available in MySQL 8.0.18 and later.

| EXPLAIN | EXPLAIN ANALYZE |
|---|---|
| Estimated execution plan | Actual execution information |
| Estimated rows | Actual rows and estimates |
| Does not normally execute the SELECT | Executes the SELECT |
| Estimated execution cost | Actual execution timing |

Be careful when running EXPLAIN ANALYZE
on expensive queries in production.

### Step 5: Measure Latency Again

Suppose indexing reduces database query
execution time from 800 ms to 50 ms.

| Operation | Before | After |
|---|---:|---:|
| Network | 50 ms | 50 ms |
| Application Processing | 100 ms | 100 ms |
| MySQL Query | 800 ms | 50 ms |
| Response Serialization | 50 ms | 50 ms |
| Total | 1000 ms | 250 ms |

```text
Latency Reduction = 1000 - 250
                  = 750 ms

Percentage Reduction = (750 / 1000) * 100
                     = 75%
```

This is an illustrative performance improvement.

### Other Ways to Reduce API Latency

| Technique | Purpose |
|---|---|
| Database Indexing | Faster data retrieval |
| Query Optimization | Reduce unnecessary database operations |
| Redis Caching | Avoid repeated database queries |
| Pagination | Avoid fetching large datasets |
| Connection Pooling | Reuse database connections |
| Parallel API Calls | Reduce sequential waiting time |
| Fix N+1 Queries | Reduce unnecessary database calls |
| Compression | Reduce large network payloads |
| CDN | Serve content closer to users |
| Load Balancing | Distribute traffic across servers |

### Important Considerations

- Avoid creating unnecessary indexes.
- Indexes consume storage.
- Indexes introduce additional write overhead.
- Compression can introduce CPU overhead.
- Measure performance before and after optimization.

### Interview Answer

I would first identify the bottleneck using
application monitoring and query execution plans.

Since the database contributes 800 ms out of
1000 ms, I would prioritize SQL query optimization,
appropriate indexing and caching frequently
accessed data.

After optimization, I would measure average,
P95 and P99 latency again.

---

## Q5. How to Reduce Latency in Microservices?

Suppose an Order Service communicates with
three independent microservices.

| Service | Latency |
|---|---:|
| User Service | 200 ms |
| Product Service | 300 ms |
| Inventory Service | 500 ms |

None of these services depends on the
response of another service.

### Approach 1: Sequential API Calls

```text
Order Service
      |
      v
User Service (200 ms)
      |
      v
Product Service (300 ms)
      |
      v
Inventory Service (500 ms)
      |
      v
Final Response
```

### Total Latency

```text
Total Latency = 200 + 300 + 500
              = 1000 ms
```

### Java Example

```java
User user = userService.getUser();

Product product = productService.getProduct();

Inventory inventory = inventoryService.getInventory();
```

The Product Service call starts only after
the User Service call completes.

The Inventory Service call starts only after
the Product Service call completes.

This creates unnecessary waiting time because
the operations are independent.

### Approach 2: Parallel API Calls

Since all three service calls are independent,
we can execute them concurrently.

```text
                  Order Service
                        |
          +-------------+-------------+
          |             |             |
     User Service  Product Service  Inventory Service
        200 ms         300 ms           500 ms
          |             |             |
          +-------------+-------------+
                        |
                 Combine Responses
                        |
                  Final Response
```

### Total Latency

```text
Total Latency = max(200, 300, 500)
              = 500 ms
```

The total latency approximately equals the
latency of the slowest service, ignoring
additional scheduling and aggregation overhead.

### Before and After

| Approach | Latency |
|---|---:|
| Sequential | 1000 ms |
| Parallel | 500 ms |

```text
Latency Reduction = (1000 - 500) / 1000 * 100
                  = 50%
```

### Java CompletableFuture Implementation

```java
import java.util.concurrent.CompletableFuture;

CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(
                () -> userService.getUser(),
                executor
        );

CompletableFuture<Product> productFuture =
        CompletableFuture.supplyAsync(
                () -> productService.getProduct(),
                executor
        );

CompletableFuture<Inventory> inventoryFuture =
        CompletableFuture.supplyAsync(
                () -> inventoryService.getInventory(),
                executor
        );

CompletableFuture.allOf(
        userFuture,
        productFuture,
        inventoryFuture
).join();

User user = userFuture.join();

Product product = productFuture.join();

Inventory inventory = inventoryFuture.join();
```

All three service calls execute concurrently
using a configured executor.

### What is supplyAsync()?

supplyAsync() executes a task asynchronously
and returns a CompletableFuture containing
the eventual result.

```java
CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(
                () -> userService.getUser(),
                executor
        );
```

### What is allOf()?

allOf() returns a CompletableFuture that completes
when all the provided futures have completed.

```java
CompletableFuture.allOf(
        userFuture,
        productFuture,
        inventoryFuture
).join();
```

### What is join()?

join() waits for the CompletableFuture to
complete and returns its result.

```java
User user = userFuture.join();
```

If the operation fails, join() can throw
a CompletionException.

### Executor Configuration in Spring Boot

```java
@Configuration
public class AsyncConfig {

    @Bean("serviceExecutor")
    public Executor serviceExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("service-call-");

        executor.initialize();

        return executor;
    }
}
```

The executor manages the threads used to
execute asynchronous tasks.

These thread pool values are illustrative
and should be determined through load testing.

### Adding a Timeout

```java
CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(
                () -> userService.getUser(),
                executor
        ).orTimeout(2, TimeUnit.SECONDS);
```

If the future does not complete within two
seconds, it completes exceptionally.

The underlying HTTP client should also have
connection and response timeouts because
orTimeout() does not necessarily stop the
underlying network operation.

### Production Considerations

- Configure appropriate thread pools.
- Configure HTTP connection and response timeouts.
- Handle exceptions.
- Use circuit breakers.
- Use bulkheads.
- Monitor thread pool utilization.
- Avoid overwhelming downstream services.
- Define an overall request deadline.

### Why Not Kafka?

Kafka is useful when operations can be
processed asynchronously without requiring
an immediate response.

Example:

```text
Order Service
      |
    Kafka
      |
Notification Service
      |
Send Confirmation Email
```

The Order Service does not need to wait
for the confirmation email to be sent.

However, if the Order Service needs user,
product and inventory information before
returning a response, parallel API calls
are more suitable.

### CompletableFuture vs Kafka

| CompletableFuture | Kafka |
|---|---|
| Concurrent task execution | Event-driven communication |
| Aggregate multiple API responses | Decouple services |
| Suitable for immediate responses | Suitable for deferred processing |
| In-process task coordination | Distributed message broker |
| No built-in durable message storage | Supports durable event storage |
| Fetch user and product details | Notifications and asynchronous payments |

### What if Services Are Dependent?

Suppose the Product Service requires
information returned by the User Service.

```text
User Service
      |
      v
Product Service
      |
      v
Inventory Service
```

If each service depends on the previous
service's response, we cannot execute all
three calls concurrently.

We must respect the dependency order.

### Interview Answer

Since all three service calls are independent,
I would execute them concurrently using
CompletableFuture in Java.

Instead of adding the latency of all three
services, the total latency would approximately
equal the latency of the slowest service.

This reduces the response time from 1000 ms
to approximately 500 ms.

If the operations do not require immediate
responses, I would consider Kafka for
asynchronous event processing.

---

## 5. How to Monitor Latency?

### Application Monitoring Tools

- Spring Boot Actuator
- Micrometer
- Prometheus
- Grafana
- OpenTelemetry
- Distributed tracing tools

### Metrics to Monitor

| Metric | Purpose |
|---|---|
| Average Latency | Overall response time |
| P50 Latency | Median user experience |
| P95 Latency | Identify slower requests |
| P99 Latency | Monitor tail latency |
| P99.9 Latency | Monitor extreme tail latency |
| Database Query Latency | Identify slow queries |
| External API Latency | Identify slow dependent services |
| Connection Pool Wait Time | Identify resource bottlenecks |
| Thread Pool Queue Time | Identify processing delays |

### Distributed Tracing

Distributed tracing helps identify which
microservice contributes the most latency.

```text
Order Service Trace: 1000 ms
      |
      |-- User Service: 200 ms
      |
      |-- Product Service: 300 ms
      |
      |-- Inventory Service: 500 ms
```

In this sequential example, the Inventory Service
is the biggest individual contributor to latency.

Distributed tracing helps identify bottlenecks
across multiple microservices.

---

## Quick Revision

| Concept | Definition |
|---|---|
| Latency | Time required to complete one request |
| Average Latency | Average response time |
| P50 | 50% of requests complete within this time |
| P95 | 95% of requests complete within this time |
| P99 | 99% of requests complete within this time |
| P99.9 | 99.9% of requests complete within this time |
| Tail Latency | Response time of the slowest requests |
| Throughput | Completed operations per unit of time |
| EXPLAIN | Estimated SQL execution plan |
| EXPLAIN ANALYZE | Actual query execution information |
| Full Table Scan | Scan all table records |
| Indexing | Improve data retrieval |
| CompletableFuture | Asynchronous task execution and composition |
| Kafka | Distributed event-driven communication |
| Distributed Tracing | Track requests across microservices |

---

## Important Formulas

```text
Latency = Response Time - Request Time

Average Latency = Total Response Time / Total Requests

Throughput = Completed Requests / Total Time

Requests Within Percentile Threshold =
    Total Requests * Percentile / 100

Sequential Latency = T1 + T2 + T3

Parallel Latency ≈ max(T1, T2, T3)

Latency Reduction Percentage =
    (Old Latency - New Latency) / Old Latency * 100
```

---

## Key Takeaways

- Latency measures individual request response time.
- Lower latency generally provides a better user experience.
- Average latency can hide slow requests.
- Monitor P95, P99 and P99.9 in production.
- High throughput does not always mean low latency.
- Identify bottlenecks before optimizing a system.
- Use EXPLAIN to analyze SQL execution plans.
- Use EXPLAIN ANALYZE to measure actual query execution.
- Use appropriate database indexes.
- Use Redis to avoid repeated database queries.
- Execute independent API calls concurrently.
- Use CompletableFuture when immediate results are required.
- Use Kafka when operations can be processed later.
- Configure timeouts, circuit breakers and bulkheads.
- Use distributed tracing to identify microservice bottlenecks.
- Measure performance before and after optimization.
