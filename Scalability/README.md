# Scalability in System Design

## What is Scalability?

Scalability is the ability of a system to handle increasing
workloads while maintaining acceptable performance.

There are two types of scaling:

- Horizontal Scaling (Scale Out)
- Vertical Scaling (Scale Up)

---

## Q1. What is the difference between Horizontal and Vertical Scaling?

### Horizontal Scaling (Scale Out)

Increasing the number of servers to distribute the workload.

```text
                 Load Balancer
                       |
          +------------+------------+
          |            |            |
       Server 1     Server 2     Server 3
```

### Advantages

- Better availability
- Fault tolerance
- Independent scaling
- Supports distributed workloads

### Disadvantages

- Increased architectural complexity
- Network communication overhead
- Distributed state management

### Vertical Scaling (Scale Up)

Increasing the capacity of an existing server by adding
CPU, RAM or improving disk performance.

```text
Before Scaling          After Scaling

CPU: 4 Cores            CPU: 16 Cores
RAM: 8 GB               RAM: 64 GB
```

### Advantages

- Simple implementation
- Less architectural complexity
- No additional load balancing required

### Disadvantages

- Hardware limitations
- Potential downtime during upgrades
- Single point of failure in a single-server architecture

### Comparison

| Horizontal Scaling | Vertical Scaling |
|---|---|
| Scale out | Scale up |
| Add more servers | Upgrade existing server |
| Better fault tolerance | Does not eliminate SPOF |
| Distributed architecture | Simpler architecture |
| Suitable for microservices | Suitable for databases and legacy systems |

---

## Q2. How would you handle a sudden increase in traffic from 1,000 to 10,000 requests per second?

First, I would identify the actual bottleneck by monitoring:

- CPU utilization
- Memory utilization
- API latency
- Database performance

If the application server is the bottleneck, I would
evaluate both horizontal and vertical scaling.

For a moderate increase in workload, vertical scaling
may be sufficient.

However, since the traffic has increased tenfold,
I would prefer horizontal scaling by adding more
application instances and introducing a load balancer.

I would ensure that application instances are stateless
so that any instance can process incoming requests
independently.

If the database is the bottleneck, I would consider:

- Query optimization
- Indexing
- Redis caching
- Read replicas
- Database sharding

Finally, I would configure auto-scaling and perform
load testing to validate system capacity.

### Architecture

```text
                  Client Requests
                         |
                   Load Balancer
                         |
            +------------+------------+
            |            |            |
         Server 1     Server 2     Server 3
            |            |            |
            +------------+------------+
                         |
                  Application Logic
                         |
              +----------+----------+
              |                     |
          Redis Cache            Database
```

### Important Monitoring Metrics

| Metric | Description |
|---|---|
| CPU Utilization | Percentage of CPU processing capacity being used |
| Memory Utilization | Amount of available RAM being used |
| API Latency | Time taken to complete a request |
| Throughput | Number of requests processed per unit of time |
| Database Performance | Efficiency of database read and write operations |

### CPU Utilization

CPU utilization tells us how much of the available
CPU processing capacity is being used.

If CPU utilization is continuously at 95%, the server
may have insufficient processing capacity.

Possible solutions:

- Optimize application code
- Increase CPU cores
- Add more application instances

### Memory Utilization

Memory utilization tells us how much of the available
RAM is being used.

Example:

```text
Total RAM: 8 GB
Used RAM:  7.2 GB

Memory Utilization: 90%
```

High memory pressure in Java can cause frequent
garbage collection and OutOfMemoryError.

### API Latency

Latency is the time taken to complete a request.

```text
Request sent:      10:00:00.000
Response received: 10:00:00.200

Latency: 200 milliseconds
```

### Database Performance

Database performance tells us how efficiently the
database handles read and write operations.

Important metrics:

- Query execution time
- Active database connections
- Slow queries
- Database CPU utilization
- Lock contention

### Monitoring Tools

| Tool | Purpose |
|---|---|
| Spring Boot Actuator | Exposes application metrics |
| Micrometer | Collects application and JVM metrics |
| Prometheus | Collects and stores metrics |
| Grafana | Visualizes metrics |

---

## Q3. How do you handle session management in horizontally scaled applications?

Suppose we have three application servers behind
a load balancer.

A user logs in through Server 1, and the session
is stored in Server 1's local memory.

The next request goes to Server 2.

Server 2 cannot identify the authenticated session
because the session information is stored locally
on Server 1.

The user may be treated as unauthenticated.

### Solution: Shared Redis Session Store

Instead of storing sessions in individual servers,
we store them in a centralized Redis session store.

```text
                     Client
                        |
                  Load Balancer
                        |
          +-------------+-------------+
          |             |             |
       Server 1      Server 2      Server 3
          |             |             |
          +-------------+-------------+
                        |
                   Shared Redis
```

### Execution Flow

1. User logs in through Server 1.
2. Server 1 stores the session in Redis.
3. Client receives a session ID through a cookie.
4. The next request reaches Server 2.
5. Server 2 retrieves the session from Redis.
6. Server 2 validates the session and processes the request.

### Example

```text
Redis Key:   session:ABC123
Redis Value: userId:101
TTL:         30 minutes
```

Application instances no longer maintain session
state locally.

In Spring Boot, this can be implemented using
Spring Session with Redis.

### Stateful vs Stateless Servers

| Stateful Server | Stateless Server |
|---|---|
| Maintains client session state locally | Does not maintain client session state locally |
| Requests may depend on a particular server | Any instance can process a request |
| Horizontal scaling is more difficult | Horizontal scaling is easier |

---

## Q4. What happens if the shared Redis server goes down?

If the shared Redis server goes down, application
instances cannot retrieve user sessions.

Authenticated users may face authentication failures.

Redis becomes a Single Point of Failure (SPOF)
in this architecture.

### Solution

- Redis Replication
- Redis Sentinel
- Automatic Failover

### Redis Replication

Redis replication maintains copies of data across
multiple Redis instances.

```text
                 Primary Redis
                       |
             +---------+---------+
             |                   |
          Replica 1           Replica 2
```

However, creating replicas alone is not sufficient.

We also need an automatic failover mechanism.

### Redis Sentinel

Redis Sentinel is a high-availability mechanism
that monitors Redis instances and automatically
promotes a replica when the primary fails.

### Before Failure

```text
                 Primary Redis
                       |
             +---------+---------+
             |                   |
          Replica 1           Replica 2

        Redis Sentinels monitor instances
```

### After Failure

```text
              Old Primary Redis (Down)

                       X

              Replica 1 (New Primary)
                       |
                    Replica 2
```

Redis Sentinel automatically promotes an eligible
replica to become the new primary.

Sentinel-aware application clients discover the
new primary and reconnect to it.

### Responsibilities of Redis Sentinel

- Monitoring
- Failure detection
- Automatic failover
- Notification
- Primary discovery for clients

### What if Redis Sentinel itself goes down?

We generally deploy at least three Sentinel instances
across independent machines or failure domains.

The Sentinels coordinate and vote before performing
a failover.

### Redis Replication vs Sentinel vs Cluster

| Concept | Purpose |
|---|---|
| Replication | Maintains copies of data |
| Sentinel | Monitoring and automatic failover |
| Cluster | Data sharding and high availability |

Redis replication is asynchronous, so recent session
updates may be lost during failover.

### Can we fall back to MySQL if Redis goes down?

It depends on the purpose of Redis.

#### Redis as a Cache

If Redis stores frequently accessed product or
user profile information, the application can
fall back to MySQL.

```text
Application
     |
 Redis Cache (Down)
     |
 MySQL Database
```

This requires fallback logic and may increase
database load significantly.

#### Redis as a Session Store

In our architecture, session information is
stored only in Redis.

```text
Redis:

session:ABC123 -> userId:101
```

MySQL stores persistent user information.

```text
MySQL:

userId:101 -> Name, Email, Password Hash
```

MySQL cannot validate an existing session if the
session information is stored only in Redis.

| Redis Usage | MySQL Fallback |
|---|---|
| Product caching | Yes |
| User profile caching | Yes |
| Session storage | No, unless sessions are also stored in MySQL |

Sessions can also be stored in MySQL using
Spring Session JDBC, depending on the architecture.

---

## Q5. How do you scale a read-heavy and write-heavy database?

First, I would analyze the read-to-write ratio
and identify the database bottleneck.

### Read-Heavy System

For a read-heavy system, I would introduce:

- Redis caching
- Database read replicas
- Query optimization
- Indexing

```text
                   Application
                        |
          +-------------+-------------+
          |             |             |
       Primary       Replica 1     Replica 2
       (Writes)       (Reads)       (Reads)
```

Write requests go to the primary database.

Read requests can be distributed across read replicas.

### Write-Heavy System

For a write-heavy system, I would consider:

1. Query optimization
2. Batch processing
3. Vertical scaling
4. Database sharding

### 1. Query Optimization

Optimize SQL queries to reduce execution time
and database resource consumption.

Without an appropriate index:

```sql
UPDATE users
SET status = 'ACTIVE'
WHERE email = 'abc@gmail.com';
```

The database may scan the entire table to locate
the required record.

Create an index:

```sql
CREATE INDEX idx_email ON users(email);
```

An index helps the database locate the required
record efficiently.

However, unnecessary indexes can slow down writes
because indexes must also be maintained during
insert, update and delete operations.

Other optimization techniques:

- Remove unnecessary indexes.
- Avoid unnecessary updates.
- Keep transactions short.
- Reduce lock contention.

### 2. Batch Processing

Group multiple database operations together
to reduce database round trips.

Without batching:

```sql
INSERT INTO users VALUES (1, 'Rahul');
INSERT INTO users VALUES (2, 'Amit');
INSERT INTO users VALUES (3, 'Priya');
```

With batching:

```sql
INSERT INTO users VALUES
(1, 'Rahul'),
(2, 'Amit'),
(3, 'Priya');
```

Spring Boot example:

```java
jdbcTemplate.batchUpdate(
    "INSERT INTO users (id, name) VALUES (?, ?)",
    batchArgs
);
```

### Benefits

- Reduced network round trips
- Reduced transaction overhead
- Improved write throughput

### Use Cases

- Bulk uploads
- Log ingestion
- Background jobs
- Bulk database updates

### 3. Vertical Scaling

Increase the capacity of the existing database server.

| Resource | Benefit |
|---|---|
| CPU | Processes more queries concurrently |
| RAM | Keeps more data and indexes in memory |
| Faster SSD | Improves disk performance |
| Higher IOPS | Supports more storage operations per second |

Vertical scaling has hardware limitations and
does not necessarily solve lock contention.

### 4. Database Sharding

Distribute different portions of data across
multiple database servers.

```text
                  Application
                       |
                 Shard Router
                       |
          +------------+------------+
          |            |            |
       Shard 1      Shard 2      Shard 3
       ID 1-1000    ID 1001-2000 ID 2001-3000
```

Each shard handles its own read and write operations.

### Read-to-Write Ratio

| Reads/sec | Writes/sec | Ratio | Approach |
|---|---|---|---|
| 9000 | 1000 | 9:1 | Read replicas and caching |
| 5000 | 5000 | 1:1 | Analyze both bottlenecks |
| 1000 | 9000 | 1:9 | Write optimization and sharding |

The number of replicas or shards should be determined
through capacity estimation and load testing.

### Replication vs Sharding

| Replication | Sharding |
|---|---|
| Copies the same data | Distributes different data |
| Improves redundancy | Distributes storage capacity |
| Improves read scalability | Improves read and write scalability |

---

## Q6. What is Replication Lag and how do you handle it?

Suppose a user updates their name from Rahul to Amit.

The write succeeds on the primary database.

Immediately afterward, the user reads their profile
from a read replica, but it still returns Rahul.

```text
Primary Database          Read Replica
Name: Amit                Name: Rahul
        |                      |
        +-- Replication ------>+
             Pending
```

This happens because MySQL commonly uses
asynchronous replication.

The primary acknowledges the successful write
before the replica has applied the transaction.

This delay is called Replication Lag.

Reading outdated data is called a Stale Read.

Once the replica applies the transaction,
it will return Amit.

This is an example of Eventual Consistency.

### Solution 1: Read from Primary After Write

Immediately after a successful write, route reads
requiring the latest data to the primary database.

```text
Write Request -> Primary DB -> Amit

Read Request  -> Primary DB -> Amit
```

This provides Read-Your-Writes Consistency.

However, the application needs read-routing logic
to determine which database should serve the request.

### Solution 2: Redis Flag with TTL

After updating a user's data, store a flag in Redis.

```text
Key:   recent_write:101
Value: true
TTL:   20 seconds
```

This flag indicates that user 101's data was
recently modified.

#### Store the Flag

After successfully committing the database transaction:

```java
redisTemplate.opsForValue().set(
    "recent_write:" + userId,
    "true",
    Duration.ofSeconds(20)
);
```

#### Check the Flag Before Reading

```java
public User getUser(Long userId) {

    boolean recentlyUpdated = Boolean.TRUE.equals(
        redisTemplate.hasKey("recent_write:" + userId)
    );

    if (recentlyUpdated) {
        return primaryRepository.findUser(userId);
    }

    return replicaRepository.findUser(userId);
}
```

#### Execution Flow

```text
                 Read Request
                       |
               Check Redis Flag
                       |
              +--------+--------+
              |                 |
           Exists           Not Exists
              |                 |
          Primary DB        Read Replica
```

#### Example

| User ID | Recently Updated | Read From |
|---|---|---|
| 101 | Yes | Primary |
| 102 | No | Replica |
| 103 | No | Replica |

Only requests for recently modified data are
temporarily redirected to the primary database.

#### Limitation

The flag does not tell us whether replication
has completed.

It only tells us that a recent write happened.

If the TTL is 20 seconds but replication takes
25 seconds, the replica may still return stale data
after the flag expires.

### Solution 3: Timestamp-Based Read Routing

Instead of storing a boolean flag, we can store
the timestamp of the user's last successful write
in Redis.

Whenever a read request arrives, we check whether
a write operation occurred within the last 20 seconds.

- If yes, read from the primary database.
- Otherwise, read from a read replica.

#### Step 1: Update the Primary Database

```sql
UPDATE users
SET name = 'Amit'
WHERE id = 101;
```

#### Step 2: Store the Last Write Timestamp

After successfully committing the transaction,
store the current timestamp in Redis.

```java
redisTemplate.opsForValue().set(
    "last_write:" + userId,
    String.valueOf(System.currentTimeMillis()),
    Duration.ofSeconds(60)
);
```

Example:

```text
Key:   last_write:101
Value: Current timestamp in milliseconds
TTL:   60 seconds
```

The timestamp represents when the application
recorded the user's latest successful write.

#### Step 3: Check the Timestamp Before Reading

```java
public User getUser(Long userId) {

    String lastWrite = redisTemplate.opsForValue()
            .get("last_write:" + userId);

    if (lastWrite != null) {

        long lastWriteTime = Long.parseLong(lastWrite);

        long currentTime = System.currentTimeMillis();

        long timeDifference = currentTime - lastWriteTime;

        if (timeDifference < 20000) {
            return primaryRepository.findUser(userId);
        }
    }

    return replicaRepository.findUser(userId);
}
```

Here, 20000 milliseconds represents 20 seconds.

#### Execution Flow

```text
                  Read Request
                        |
              Get Last Write Timestamp
                     from Redis
                        |
            Current Time - Last Write Time
                        |
             Is difference < 20 seconds?
                        |
               +--------+--------+
               |                 |
              Yes                No
               |                 |
           Primary DB        Read Replica
```

#### Example

Suppose user 101 updates their name at 10:00:00.

| Current Time | Time Difference | Read From |
|---|---|---|
| 10:00:05 | 5 seconds | Primary |
| 10:00:10 | 10 seconds | Primary |
| 10:00:19 | 19 seconds | Primary |
| 10:00:20 | 20 seconds | Replica |
| 10:00:25 | 25 seconds | Replica |

#### What if the user updates the data again?

Suppose the user performs another write operation
at 10:00:15.

The last write timestamp is updated in Redis.

```text
Previous Last Write: 10:00:00

New Last Write:      10:00:15
```

The 20-second read-routing window starts again.

| Current Time | Time Difference | Read From |
|---|---|---|
| 10:00:20 | 5 seconds | Primary |
| 10:00:30 | 15 seconds | Primary |
| 10:00:34 | 19 seconds | Primary |
| 10:00:35 | 20 seconds | Replica |

#### Advantages

- Tracks the last write time for each user.
- Avoids routing all read requests to the primary.
- Supports configurable read-routing windows.
- Works across multiple application instances.
- Provides more information than a boolean flag.

#### Limitations

- Requires synchronized application server clocks.
- Redis failure can affect read-routing decisions.
- Concurrent writes must not overwrite a newer
  timestamp with an older timestamp.
- A database commit followed by a failed Redis
  update can result in incorrect routing.
- Does not guarantee replication has completed.

The 20-second routing window and 60-second Redis TTL
are illustrative configurations.

The Redis TTL should be at least as long as the
configured read-routing window.

### What if replication is not completed even after 20 seconds?

Suppose replication takes 25 seconds.

| Time | Read From | Result |
|---|---|---|
| 0 seconds | Primary | Amit |
| 5 seconds | Primary | Amit |
| 19 seconds | Primary | Amit |
| 20 seconds | Replica | Rahul |
| 25 seconds | Replica | Amit |

Increasing the time window does not guarantee
consistency because replication lag can exceed
any fixed duration.

Therefore, timestamp-based routing is a practical
mitigation, not a strict consistency guarantee.

For stronger consistency, we can use GTID-based
read routing.

### Solution 4: Monitor Replication Lag

MySQL provides replication status through:

```sql
SHOW REPLICA STATUS;
```

Example:

```text
Seconds_Behind_Source: 20
```

This indicates an estimated replication delay.

We can temporarily remove excessively lagging
replicas from read routing.

However, this metric does not guarantee that
a particular transaction has been replicated.

### Solution 5: GTID-Based Read Routing

GTID stands for Global Transaction Identifier.

Every transaction in a GTID-enabled MySQL database
has a unique transaction identifier.

Suppose a user updates their profile.

The primary commits the transaction with a GTID.

For simplicity, assume the identifier is T101.

```text
Primary Database:

Transaction: T101
Name: Amit
```

Before reading from a replica, we check whether
the replica has applied transaction T101.

#### Execution Flow

1. Update data on the primary database.
2. Track the committed transaction's GTID.
3. Check whether the selected replica has applied it.
4. If yes, read from that replica.
5. Otherwise, wait briefly or read from the primary.

```text
                  Read Request
                        |
            Has replica applied GTID?
                        |
               +--------+--------+
               |                 |
              Yes                No
               |                 |
          Read Replica       Primary DB
```

MySQL provides functions such as:

```sql
SELECT WAIT_FOR_EXECUTED_GTID_SET(
    'transaction_gtid',
    1
);
```

The function waits for the specified GTID set
to be executed on the replica.

- Return value 0: Required transactions executed.
- Return value 1: Timeout occurred.

If a timeout occurs, the application can fall
back to the primary database.

The actual GTID must be obtained from the committed
transaction, and the read must use the verified replica.

Unlike a fixed TTL, GTID-based routing verifies
actual transaction completion.

### Comparison of Replication Lag Solutions

| Approach | Complexity | Consistency Guarantee |
|---|---|---|
| Read from primary | Low | Read-your-writes |
| Redis flag with TTL | Low | No strict guarantee |
| Timestamp-based routing | Low | No strict guarantee |
| Replication lag monitoring | Medium | No strict guarantee |
| GTID-based routing | High | Read-your-writes when correctly implemented |

### Causes of Replication Lag

- High CPU utilization on replicas
- Excessive write traffic
- Slow transactions
- Network issues
- Insufficient replica resources
- Long-running transactions

### Interview Answer

Replication lag occurs because the read replica
has not yet applied the latest transaction from
the primary database.

To handle this, I would maintain the user's last
write timestamp in Redis.

Whenever a read request arrives, I would check
whether the user's data was modified within the
last 20 seconds.

If yes, I would route the request to the primary.
Otherwise, I would route it to a read replica.

However, this approach does not guarantee consistency
if replication lag exceeds 20 seconds.

For stronger read-your-writes consistency, I would
use GTID-based routing to verify whether the replica
has applied the required transaction.

---

## Q7. What is Auto-Scaling?

Auto-scaling automatically increases or decreases
application instances based on workload.

Suppose an application has 10 instances during
peak hours.

At midnight, traffic decreases significantly.

Instead of keeping all 10 instances running,
auto-scaling removes unnecessary instances
to reduce infrastructure costs.

### Example

| Time | Requests/sec | Instances |
|---|---|---|
| Peak hours | 10000 | 10 |
| Midnight | 500 | 2 |
| Next morning | 8000 | 8 |

### Auto-Scaling Policies

| Configuration | Example |
|---|---|
| Minimum instances | 2 |
| Maximum instances | 20 |
| Scale out | CPU above 70% for 3 minutes |
| Scale in | CPU below 30% for 5 minutes |

These thresholds are illustrative and should be
determined through load testing.

### Metrics

- CPU utilization
- Memory utilization
- Requests per second
- API latency
- Queue length

### Tools

| Platform | Tool |
|---|---|
| AWS | Auto Scaling Group (ASG) |
| Kubernetes | Horizontal Pod Autoscaler (HPA) |
| Azure | Azure Autoscale |

### Important Considerations

- Configure minimum and maximum instance limits.
- Configure stabilization periods.
- Perform health checks before routing traffic.
- Gracefully drain requests before removing instances.
- Perform load testing.

Stabilization periods help prevent frequent
scaling fluctuations.

### Interview Answer

I would implement auto-scaling to dynamically
increase or decrease application instances based
on traffic and resource utilization.

When traffic increases, the system automatically
adds instances.

When traffic decreases, the system removes
unnecessary instances to optimize infrastructure costs.

---

## Q8. What is the difference between Scalability and Elasticity?

### Scalability

The ability of a system to handle increasing workloads
while maintaining acceptable performance.

### Elasticity

The ability of a system to dynamically increase or
decrease resources based on changing workload demand.

### Example

```text
Scalability:

2 Servers -> 4 Servers -> 10 Servers

Elasticity:

2 Servers -> 10 Servers -> 2 Servers
```

### Comparison

| Scalability | Elasticity |
|---|---|
| Ability to handle workload growth | Ability to adapt to changing demand |
| Can be manual or automatic | Typically automatic |
| Focuses on capacity | Focuses on matching capacity to demand |
| Handles increasing workload | Handles increasing and decreasing workload |

Auto-scaling is a mechanism used to achieve elasticity.

### Remember

Scalability = Ability to scale.

Elasticity = Ability to scale according to demand.

---

## Q9. When would you prefer Vertical Scaling over Horizontal Scaling?

I would prefer vertical scaling when the existing
server has insufficient CPU or memory capacity and
upgrading hardware is simpler than distributing
the workload.

### Scenarios

- Moderate increase in workload
- Memory-intensive operations
- Monolithic applications
- Relational databases
- Legacy applications
- Applications that are difficult to distribute

For example, a database server with insufficient
RAM can be upgraded from 16 GB to 64 GB.

Vertical scaling is often simpler than introducing
database sharding.

However, vertical scaling has hardware limitations
and does not eliminate a single point of failure.

### When to Choose Which?

| Scenario | Preferred Approach |
|---|---|
| Moderate increase in traffic | Vertical scaling may be sufficient |
| Massive increase in traffic | Horizontal scaling |
| High availability required | Horizontal scaling with redundancy |
| Individual operation requires more memory | Vertical scaling |
| Frequently changing traffic | Horizontal scaling with auto-scaling |
| Database resource limitations | Evaluate vertical scaling first |

Both horizontal and vertical scaling can be used
together in production systems.

---

## Q10. Why does Horizontal Scaling not always increase throughput proportionally?

Suppose one application server handles 1,000
requests per second.

We increase the number of application servers to 10,
expecting 10,000 requests per second.

However, the system can only handle 4,000
requests per second.

### Reason

Other shared components may become bottlenecks.

```text
                10,000 Requests/sec
                         |
                   Load Balancer
                         |
                10 Application Servers
                  Capacity: 10,000 RPS
                         |
                      Database
                  Capacity: 4,000 RPS
                         |
               Overall Capacity: 4,000 RPS
```

Assuming each request requires one database operation:

| Component | Capacity |
|---|---|
| Load Balancer | 20000 RPS |
| Application Servers | 10000 RPS |
| Database | 4000 RPS |
| Overall System | 4000 RPS |

Adding more application servers will not solve
the database bottleneck.

### Other Possible Bottlenecks

- Database connection pool exhaustion
- Database lock contention
- Network bandwidth limitations
- Slow downstream microservices
- Redis capacity limitations
- Shared resource contention

### Solution

1. Monitor the entire system.
2. Identify the actual bottleneck.
3. Optimize the bottleneck component.
4. Scale the required component.
5. Perform load testing.

### Interview Answer

Horizontal scaling does not always guarantee
a linear increase in throughput because other
shared components, such as databases, caches,
networks and downstream services, may become
bottlenecks.

I would monitor the entire system to identify
the limiting component and optimize or scale
that component accordingly.

A system is only as fast as its bottleneck.

---

## Quick Revision

| Concept | Definition |
|---|---|
| Scalability | Ability to handle increasing workloads |
| Horizontal Scaling | Adding more servers |
| Vertical Scaling | Increasing server capacity |
| Load Balancer | Distributes incoming requests |
| CPU Utilization | Percentage of CPU capacity being used |
| Memory Utilization | Amount of RAM being used |
| Latency | Time taken to complete a request |
| Throughput | Requests processed per unit of time |
| Stateless Server | Does not maintain client session state locally |
| Redis Session Store | Centralized session storage |
| SPOF | Single Point of Failure |
| Redis Replication | Maintains copies of Redis data |
| Redis Sentinel | Monitoring and automatic failover |
| Redis Cluster | Data sharding and high availability |
| Read Replica | Database copy used to serve reads |
| Sharding | Distributes data across database servers |
| Batch Processing | Groups multiple operations together |
| Replication Lag | Delay in applying changes to replicas |
| Stale Read | Reading outdated data |
| Eventual Consistency | Replicas eventually reflect completed updates |
| Read-Your-Writes | Reading your own completed updates |
| Redis Flag | Indicates that a recent write occurred |
| Timestamp-Based Routing | Routes reads based on the last write time |
| GTID | Global Transaction Identifier |
| TTL | Time To Live |
| Auto-Scaling | Automatically adjusts resource capacity |
| Elasticity | Dynamically adapts resources to demand |
| Bottleneck | Component limiting overall system performance |

---

## Key Takeaways

- Identify the bottleneck before scaling.
- Evaluate both horizontal and vertical scaling.
- Horizontal scaling does not always increase throughput linearly.
- Keep application instances stateless.
- Avoid single points of failure.
- Use Redis Sentinel for automatic Redis failover.
- Understand the difference between caching and session storage.
- Use replication to improve redundancy and read scalability.
- Use sharding to distribute data and write workloads.
- Optimize queries and use batching for write-heavy workloads.
- Handle replication lag based on consistency requirements.
- Timestamp-based routing reduces stale reads but does not guarantee consistency.
- Use GTID-based routing for stronger read-your-writes consistency.
- Use auto-scaling to optimize resource utilization.
- Validate system capacity through load testing.
