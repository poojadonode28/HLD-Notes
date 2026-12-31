# Availability in System Design

## Q1. What is Availability?

Availability is the ability of a system to remain operational
and accessible whenever users need it.

### Availability vs Scalability

| Availability | Scalability |
|---|---|
| Keeps the system accessible | Handles increasing workloads |
| Focuses on uptime | Focuses on capacity |
| Minimizes downtime | Maintains acceptable performance |

### How to Achieve High Availability?

- Redundancy
- Load balancing
- Health checks
- Database replication
- Automatic failover
- Multiple Availability Zones
- Eliminating Single Points of Failure

---

## Q2. How do we calculate Availability?

Availability is measured as the percentage of time
a system remains operational.

### Formula

```text
Availability = (Uptime / Total Time) * 100
```

### Example

```text
Total Time = 24 hours
Downtime   = 1 hour
Uptime     = 23 hours

Availability = (23 / 24) * 100
             = 95.83%
```

### Availability Nines

| Availability | Annual Downtime |
|---|---|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.56 minutes |
| 99.999% | 5.26 minutes |
| 99.9999% | 31.54 seconds |

### Calculate Downtime for 99.99% Availability

```text
Total minutes in a year = 365 * 24 * 60
                        = 525600

Downtime percentage = 100 - 99.99
                    = 0.01%

Allowed downtime = 525600 * (0.01 / 100)
                 = 52.56 minutes
```

Adding one more nine reduces the allowed downtime
by 10 times.

### Can we achieve 100% Availability?

In practical distributed systems, we cannot guarantee
100% availability because of:

- Hardware failures
- Network failures
- Software bugs
- Unexpected infrastructure outages

We can minimize downtime but cannot guarantee
its elimination.

---

## Q3. What is a Single Point of Failure (SPOF)?

A Single Point of Failure is a component whose failure
can make the entire system unavailable.

### Example

```text
                 Client
                    |
          Single Load Balancer
                    |
       +------------+------------+
       |            |            |
    Server 1     Server 2     Server 3
       |            |            |
       +------------+------------+
                    |
             Single MySQL DB
```

In this architecture, there are two obvious
Single Points of Failure:

- Load Balancer
- MySQL Database

Even though we have multiple application servers,
the application can become unavailable if either
of these components fails.

### Solution 1: Redundant Load Balancers

```text
                Client
                   |
           Virtual IP / DNS
                   |
        +----------+----------+
        |                     |
  Load Balancer 1       Load Balancer 2
     (Active)              (Standby)
        |                     |
        +----------+----------+
                   |
          Application Servers
```

If the active load balancer fails, the standby
load balancer takes over.

The traffic-routing mechanism must also be
designed for high availability.

### Solution 2: Database Replication

```text
              Application
                   |
            Database Router
                   |
             Primary MySQL
                   |
              Replication
                   |
             Standby MySQL
```

If the primary database fails, the standby
database can be promoted to become the new primary.

Replication alone is not sufficient.

We also need:

- Failure detection
- Automatic failover
- Connection routing
- Prevention of split-brain

---

## Q4. What is Redundancy?

Redundancy means having additional components
that can continue operating when another
component fails.

### Server vs Application Instance

A server is a physical or virtual machine that
provides computing resources such as CPU and RAM.

An application instance is an individual running
copy of an application.

```text
Physical Server
    |
    |-- Spring Boot Instance 1 (Port 8080)
    |-- Spring Boot Instance 2 (Port 8081)
    |-- Spring Boot Instance 3 (Port 8082)
```

Here we have:

- 1 physical server
- 3 application instances

If the physical server fails, all three instances
become unavailable.

### Problem: Same Physical Machine

```text
           Load Balancer
                 |
       Physical Machine 1
       +-----------------+
       | Spring Boot 1   |
       | Spring Boot 2   |
       | Spring Boot 3   |
       +-----------------+
```

This architecture provides application-level
redundancy but not machine-level redundancy.

The physical machine is still a Single Point
of Failure.

### Solution: Multiple Physical Machines

```text
               Load Balancer
                     |
       +-------------+-------------+
       |             |             |
    Machine 1     Machine 2     Machine 3
       |             |             |
   Instance 1    Instance 2    Instance 3
```

If Machine 1 fails, Machine 2 and Machine 3
can continue serving requests, provided they
have sufficient capacity.

For better availability, we can distribute
these machines across different Availability Zones.

### Types of Redundancy

| Type | Description |
|---|---|
| Application-level | Multiple application instances |
| Machine-level | Multiple independent machines |
| Database-level | Primary and standby databases |
| Network-level | Redundant network components |
| AZ-level | Deployment across multiple Availability Zones |
| Region-level | Deployment across multiple Regions |

---

## Q5. How does a Load Balancer detect unhealthy servers?

A load balancer periodically performs health checks
to determine whether application instances are healthy.

Spring Boot provides a health check endpoint
through Spring Boot Actuator.

### Step 1: Add Spring Boot Actuator Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Step 2: Health Check Endpoint

```http
GET /actuator/health
```

### Healthy Response

```json
{
    "status": "UP"
}
```

HTTP Status:

```text
200 OK
```

### Unhealthy Response

```json
{
    "status": "DOWN"
}
```

HTTP Status:

```text
503 Service Unavailable
```

If the application has completely crashed,
the load balancer may receive a connection
failure or timeout instead.

### Step 3: Configure Load Balancer Health Checks

| Configuration | Example |
|---|---|
| Endpoint | /actuator/health |
| Check Interval | 10 seconds |
| Unhealthy Threshold | 3 consecutive failures |
| Healthy Threshold | 2 consecutive successes |

These values are configurable based on
application requirements.

### Execution Flow

```text
               Load Balancer
                     |
            Periodic Health Checks
                     |
        +------------+------------+
        |            |            |
     Server 1     Server 2     Server 3
      200 OK       Timeout      200 OK
        |            |            |
     Healthy      Unhealthy     Healthy
```

1. The load balancer periodically calls the health endpoint.
2. Server 2 fails consecutive health checks.
3. The load balancer marks Server 2 as unhealthy.
4. New requests are routed to healthy servers.
5. Server 2 recovers.
6. Server 2 passes the required health checks.
7. The load balancer starts routing requests to it again.

### Liveness vs Readiness

| Liveness | Readiness |
|---|---|
| Is the application alive? | Can the application serve requests? |
| Used to detect a stuck application | Used to control traffic routing |
| May trigger a restart | May remove an instance from routing |

Spring Boot Actuator also supports dedicated
liveness and readiness endpoints.

```http
GET /actuator/health/liveness
GET /actuator/health/readiness
```

These probes must be enabled where required.

---

## Q6. What is Active-Active vs Active-Passive Architecture?

### Active-Active Architecture

Both servers actively handle incoming requests
at the same time.

The load balancer distributes requests using
algorithms such as:

- Round Robin
- Least Connections
- Weighted Round Robin

```text
            1000 Requests/sec
                    |
              Load Balancer
                    |
          +---------+---------+
          |                   |
       Server 1            Server 2
        500 RPS             500 RPS
        (Active)            (Active)
```

If Server 1 fails, Server 2 continues handling
requests, provided it has sufficient capacity.

### Advantages

- Better resource utilization
- Load distribution
- Higher combined throughput
- Improved scalability
- High availability

### Active-Passive Architecture

Only the active server handles incoming traffic.

The passive server remains on standby.

```text
            1000 Requests/sec
                    |
              Load Balancer
                    |
          +---------+---------+
          |                   |
       Server 1            Server 2
       1000 RPS              0 RPS
        (Active)           (Standby)
```

If Server 1 fails, Server 2 becomes active
through a failover mechanism.

```text
              Load Balancer
                    |
          +---------+---------+
          |                   |
       Server 1            Server 2
        (Down)              (Active)
                            1000 RPS
```

### Comparison

| Active-Active | Active-Passive |
|---|---|
| Both servers handle traffic | Only active server handles traffic |
| Better resource utilization | Standby resources may remain idle |
| Supports load distribution | Supports failover |
| Higher combined throughput | Limited to active server capacity |
| Suitable for stateless microservices | Common for primary-standby databases |

### Which Architecture Should We Prefer?

For stateless Spring Boot microservices,
I would prefer Active-Active because it provides
better resource utilization, scalability and
high availability.

For a traditional single-primary MySQL database,
Active-Passive is commonly used for write availability.

The standby database may also serve reads,
depending on the architecture.

---

## Q7. What is Failover and Failback?

### Failover

Failover is the process of switching from a failed
primary server to a healthy standby server.

### Before Failure

```text
             Application
                  |
          MySQL 1 (Primary)
                  |
             Replication
                  |
          MySQL 2 (Standby)
```

### After Failure

```text
             Application
                  |
          MySQL 2 (New Primary)

          MySQL 1 (Down)
```

MySQL 2 becomes the new primary and starts
accepting write requests.

This process is called Failover.

### Failback

Failback is the process of switching back to the
original primary server after it has recovered
and is ready to serve traffic safely.

### Should we immediately perform Failback?

No.

Suppose MySQL 1 fails at 10:00 AM and
recovers at 10:10 AM.

During those 10 minutes, MySQL 2 receives
new write requests.

| User ID | MySQL 1 (Recovered) | MySQL 2 (Current Primary) |
|---|---|---|
| 101 | Rahul | Amit |
| 102 | Priya | Priya |
| 103 | Not Present | Pooja |

MySQL 1 contains outdated data.

If we immediately make MySQL 1 the primary,
recent updates may be lost and users may
receive stale data.

### Correct Recovery Process

```text
           MySQL 1 Recovers
                   |
       Rejoin as Read-Only Standby
                   |
       Synchronize with MySQL 2
                   |
        Verify Data and Health
                   |
       Optional Controlled Failback
```

The recovered database may need to be rebuilt
from the current primary if its data has diverged.

Failback is not mandatory.

We can continue using MySQL 2 as the primary
and MySQL 1 as the standby.

### What is Split-Brain?

Split-brain occurs when multiple database servers
incorrectly believe they are the primary and
independently accept write requests.

```text
       Application
            |
     +------+------+
     |             |
  MySQL 1       MySQL 2
  Primary       Primary
     |             |
  Write A       Write B
```

This can cause conflicting data and inconsistency.

In a single-primary architecture, we must ensure
that only one database accepts writes at a time.

### Failover vs Failback

| Failover | Failback |
|---|---|
| Switch to standby | Switch back to original primary |
| Triggered by failure | Performed after recovery |
| Often automatic | Often controlled or planned |
| Restores availability | Restores original configuration |

---

## Q8. What is Fault Tolerance?

Fault tolerance is the ability of a system to
continue operating without interruption despite
component failures that it is designed to tolerate.

### Example

```text
               Load Balancer
                     |
        +------------+------------+
        |            |            |
     Server 1     Server 2     Server 3
     (Healthy)     (Down)      (Healthy)
```

Server 2 fails, but Server 1 and Server 3
continue handling requests.

If users experience no interruption or failed
requests, the system demonstrates fault tolerance
for that failure.

### High Availability vs Fault Tolerance

Suppose two systems experience a server failure.

System A:

```text
Server Fails
     |
10 Seconds Downtime
     |
System Recovers
```

System A demonstrates high availability through
rapid recovery, assuming it meets its overall
availability target.

System B:

```text
Server Fails
     |
Redundant Components Handle Traffic
     |
System Continues Without Interruption
```

System B demonstrates fault tolerance.

### Comparison

| High Availability | Fault Tolerance |
|---|---|
| Minimizes downtime | Prevents interruption for tolerated failures |
| Small downtime may be acceptable | No service interruption for supported failures |
| Focuses on rapid recovery | Focuses on continuous operation |
| Generally less expensive | Generally more expensive |

### How to Achieve Fault Tolerance?

- Redundancy
- Replication
- Automatic failover
- Retry mechanisms
- Circuit breakers
- Fallback mechanisms
- Sufficient capacity in remaining components

Redundancy alone does not guarantee fault tolerance.

### Remember

```text
High Availability = Minimum Downtime

Fault Tolerance = No Interruption for Tolerated Failures
```

---

## Q9. What are Availability Zones and Regions?

### What is a Region?

A Region is a geographical area where a cloud
provider has built its data center infrastructure.

Examples of AWS Regions:

| Region | Region Code |
|---|---|
| Mumbai | ap-south-1 |
| Hyderabad | ap-south-2 |
| Singapore | ap-southeast-1 |

### What is an Availability Zone (AZ)?

An Availability Zone is an isolated group of
one or more data centers within a Region.

Each Availability Zone has independently designed
infrastructure, including:

- Power supply
- Networking
- Cooling systems

### What is a Data Center?

A data center is a facility containing physical
servers, storage and networking equipment.

### Real-World Analogy

We can understand cloud infrastructure using
a city, wards and houses.

| Real-World Example | AWS Terminology |
|---|---|
| City | Region |
| Ward inside a city | Availability Zone |
| House inside a ward | Data Center |
| Room inside a house | Physical Server |
| Person inside a room | Application Instance |

```text
Mumbai (Region)
    |
    |-- Ward 1 (AZ 1)
    |     |-- House 1 (Data Center)
    |     |-- House 2 (Data Center)
    |
    |-- Ward 2 (AZ 2)
    |     |-- House 3 (Data Center)
    |     |-- House 4 (Data Center)
    |
    |-- Ward 3 (AZ 3)
          |-- House 5 (Data Center)
          |-- House 6 (Data Center)
```

If one house is damaged, other houses can
continue operating.

If one ward loses electricity, other wards
can continue operating.

If the entire city experiences a disaster,
another city can take over.

This is an analogy for understanding the concept.

An actual AWS Region may cover a geographical
area larger than a single city.

### Cloud Infrastructure Hierarchy

```text
Region
   |
Availability Zone
   |
Data Center
   |
Physical Server
   |
Application Instance
```

### Problem: Single-AZ Deployment

Suppose we deploy three Spring Boot instances
in the same Availability Zone.

```text
             Mumbai Region
                   |
                  AZ 1
                   |
        +----------+----------+
        |          |          |
     Server 1   Server 2   Server 3
```

If AZ 1 experiences a major power or network
failure, all three servers may become unavailable.

Even though we have multiple servers, the
Availability Zone is still a shared failure domain.

### Solution: Multi-AZ Deployment

Deploy application instances across different
Availability Zones within the same Region.

```text
                  Mumbai Region
                        |
                  Load Balancer
                        |
           +------------+------------+
           |            |            |
          AZ 1         AZ 2         AZ 3
           |            |            |
        Server 1     Server 2     Server 3
```

If AZ 1 fails:

```text
                  Mumbai Region
                        |
                  Load Balancer
                        |
           +------------+------------+
           |            |            |
          AZ 1         AZ 2         AZ 3
         (Down)      (Healthy)    (Healthy)
```

AZ 2 and AZ 3 can continue serving requests,
provided they have sufficient capacity and
their dependencies remain available.

### What if the Entire Region Goes Down?

Multi-AZ deployment protects against zone-level
failures but not necessarily regional failures.

For regional failures, we can implement
Multi-Region deployment.

```text
               Global Traffic Routing
                         |
             +-----------+-----------+
             |                       |
        Mumbai Region          Hyderabad Region
             |                       |
       +-----+-----+           +-----+-----+
       |           |           |           |
      AZ 1        AZ 2        AZ 1        AZ 2
       |           |           |           |
    Server 1    Server 2    Server 3    Server 4
```

If the Mumbai Region becomes unavailable,
traffic can be redirected to the Hyderabad Region.

The application and required data must also
be available in Hyderabad.

### Multi-AZ vs Multi-Region

| Multi-AZ | Multi-Region |
|---|---|
| Same geographical Region | Different geographical Regions |
| Protects against AZ failures | Protects against regional failures |
| Lower network latency | Higher cross-region latency |
| Lower complexity | Higher complexity |
| Generally less expensive | Generally more expensive |

### Which One Should We Prefer?

For most Spring Boot microservices, I would
start with Multi-AZ deployment.

If the business requires protection against
an entire regional outage, I would consider
Multi-Region deployment with global traffic
routing and cross-region data replication.

---

## Q10. How would you design a system with 99.99% Availability?

Suppose we have an e-commerce application
with the following architecture:

```text
             Client
                |
          Load Balancer
                |
        Spring Boot Service
                |
           Redis Cache
                |
          MySQL Database
```

Every layer contains a potential Single Point
of Failure.

To achieve high availability, we need redundancy
and recovery mechanisms at every layer.

### Highly Available Architecture

```text
                        Client
                           |
                  Redundant Routing
                           |
              +------------+------------+
              |                         |
        Load Balancer 1           Load Balancer 2
              |                         |
              +------------+------------+
                           |
             +-------------+-------------+
             |             |             |
        Spring Boot 1 Spring Boot 2 Spring Boot 3
           (AZ 1)        (AZ 2)        (AZ 3)
             |             |             |
             +-------------+-------------+
                           |
              +------------+------------+
              |                         |
         Redis Layer               MySQL Layer
              |                         |
        Redis Primary              MySQL Primary
              |                         |
        Redis Replicas             MySQL Standby
              |                         |
        Redis Sentinel           Automatic Failover
```

### 1. Load Balancer Layer

Deploy redundant load balancers with automatic
failover or use a highly available managed
load balancing service.

### 2. Application Layer

Deploy multiple stateless Spring Boot instances
across different Availability Zones.

Use Active-Active architecture to distribute
incoming requests.

Configure:

- Load balancing
- Health checks
- Auto-scaling
- Graceful shutdown

### 3. Redis Layer

Use Redis replication with Redis Sentinel
for automatic failover.

```text
               Redis Primary
                     |
           +---------+---------+
           |                   |
        Replica 1           Replica 2
```

Redis Sentinel monitors the primary and
promotes an eligible replica during failure.

Deploy Sentinel instances across independent
failure domains.

Redis uses asynchronous replication, so recent
updates may be lost during failover.

### 4. MySQL Layer

Use primary-standby replication with
automatic failover.

```text
              MySQL Primary
                    |
               Replication
                    |
              MySQL Standby
```

If the primary database fails, the standby
can be promoted to become the new primary.

Applications must reconnect to the new primary
through a highly available routing mechanism.

### 5. Infrastructure Layer

Deploy application instances, databases
and Redis across multiple Availability Zones.

This reduces the impact of infrastructure
and zone-level failures.

### 6. Monitoring

Use monitoring tools to detect failures
and measure system availability.

| Tool | Purpose |
|---|---|
| Spring Boot Actuator | Application health checks |
| Micrometer | Application metrics |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |
| Alertmanager | Failure notifications |

### Failure Recovery

| Component Failure | Recovery Mechanism |
|---|---|
| Load Balancer | Redundant load balancer |
| Application Instance | Route traffic to healthy instances |
| Physical Machine | Instances on other machines |
| Redis Primary | Redis Sentinel failover |
| MySQL Primary | Database failover |
| Availability Zone | Multi-AZ deployment |
| Region | Multi-Region deployment |

### Interview Answer

To achieve 99.99% availability, I would eliminate
single points of failure at every layer.

I would deploy redundant load balancers and
multiple stateless Spring Boot instances across
different Availability Zones with health checks.

For Redis, I would implement replication with
Redis Sentinel for automatic failover.

For MySQL, I would configure primary-standby
replication with automatic failover.

Finally, I would implement monitoring, auto-scaling
and failure testing to validate that the system
meets its availability target.

Adding redundancy does not automatically guarantee
99.99% availability.

We must measure actual availability and test
failure scenarios.

---

## Quick Revision

| Concept | Definition |
|---|---|
| Availability | Ability to remain operational and accessible |
| High Availability | Minimizing system downtime |
| Uptime | Time during which the system is operational |
| Downtime | Time during which the system is unavailable |
| SPOF | Component whose failure can make the system unavailable |
| Redundancy | Additional components that can handle failures |
| Server | Physical or virtual machine |
| Application Instance | Running copy of an application |
| Health Check | Checks whether a component is healthy |
| Liveness | Checks whether an application is alive |
| Readiness | Checks whether an application can serve requests |
| Active-Active | Multiple active servers handle traffic |
| Active-Passive | Active server with a standby server |
| Failover | Switching to a healthy standby |
| Failback | Switching back to the original primary |
| Split-Brain | Multiple components incorrectly act as primary |
| Fault Tolerance | Continuous operation despite tolerated failures |
| Region | Geographical area containing Availability Zones |
| Availability Zone | Isolated group of data centers |
| Data Center | Facility containing physical servers |
| Multi-AZ | Deployment across multiple Availability Zones |
| Multi-Region | Deployment across multiple geographical Regions |

---

## Key Takeaways

- Availability focuses on minimizing downtime.
- 99.99% availability allows approximately 52.56 minutes
  of downtime per year.
- Identify and eliminate Single Points of Failure.
- Multiple application instances on the same physical
  machine do not protect against machine failure.
- Use health checks to detect unhealthy instances.
- Prefer Active-Active for stateless microservices.
- Use automatic failover for primary-standby systems.
- Never perform failback without verifying synchronization.
- Prevent split-brain in single-primary architectures.
- Fault tolerance aims to prevent service interruption.
- Use Multi-AZ deployment for zone-level failures.
- Use Multi-Region deployment for regional failures.
- Replication alone does not guarantee high availability.
- Validate availability through monitoring and failure testing.
