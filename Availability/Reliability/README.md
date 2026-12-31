# Reliability in System Design

## Q1. What is Reliability?

Reliability is the ability of a system to perform its
intended functionality correctly and consistently over time.

### Availability vs Reliability

| Availability | Reliability |
|---|---|
| Is the system accessible? | Is the system working correctly? |
| Focuses on uptime | Focuses on correctness |
| Minimizes downtime | Minimizes failures |
| Ensures accessibility | Ensures consistent behavior |

### Example

Suppose an e-commerce application is available 24/7.

However, whenever a user places an order, sometimes
two orders are created instead of one.

- Availability: High
- Reliability: Poor

The application is accessible but is not performing
its intended functionality correctly.

### How to Achieve Reliability?

- Retry mechanism
- Exponential backoff
- Jitter
- Idempotency
- Circuit breaker
- Timeouts
- Bulkhead pattern
- Message queues
- Dead Letter Queue
- ACID transactions
- Database replication
- Backups
- Monitoring

---

## Q2. How do we measure Reliability?

There are three important metrics:

- MTBF
- MTTR
- MTTF

### MTBF — Mean Time Between Failures

MTBF represents the average operational time between
failures of a repairable system.

Formula:

```text
MTBF = Total Operational Time / Number of Failures
```

Example:

```text
Total Operational Time = 100 hours
Number of Failures     = 5

MTBF = 100 / 5
     = 20 hours
```

The application runs for an average of 20 hours
between failures.

Higher MTBF is better.

### MTTR — Mean Time To Repair

MTTR represents the average time required to repair
and recover a system after a failure.

Formula:

```text
MTTR = Total Repair Time / Number of Repairs
```

Example:

```text
Total Repair Time = 10 hours
Number of Repairs = 5

MTTR = 10 / 5
     = 2 hours
```

The application takes an average of 2 hours
to recover from a failure.

Lower MTTR is better.

### MTTF — Mean Time To Failure

MTTF represents the average lifetime of a
non-repairable component before it fails.

Formula:

```text
MTTF = Total Operating Lifetime / Number of Failed Units
```

Example:

```text
Device 1 = 1000 hours
Device 2 = 2000 hours
Device 3 = 3000 hours

MTTF = (1000 + 2000 + 3000) / 3
     = 2000 hours
```

### Comparison

| Metric | Meaning | Preferred Value |
|---|---|---|
| MTBF | Average operational time between failures | Higher |
| MTTR | Average recovery time | Lower |
| MTTF | Average lifetime before failure | Higher |

### Relationship with Availability

For a repairable system under a simplified
steady-state model:

```text
Availability = MTBF / (MTBF + MTTR) * 100
```

Example:

```text
MTBF = 20 hours
MTTR = 2 hours

Availability = 20 / (20 + 2) * 100
             = 90.91%
```

---

## Q3. What is a Retry Mechanism?

Retry is a mechanism that attempts to execute
a failed operation again.

It is mainly used to handle temporary failures.

### Example

```text
Order Service
      |
      | REST API
      v
Payment Service
```

Suppose the Payment Service fails because of
a temporary network issue.

```text
Attempt 1 --> Network Failure
Attempt 2 --> Network Failure
Attempt 3 --> Success
```

Instead of immediately returning an error,
we retry the operation a limited number of times.

### When Should We Retry?

- Temporary network failures
- Connection timeouts
- Temporary service unavailability
- Retryable HTTP 503 errors
- HTTP 429 errors, respecting Retry-After

### When Should We Not Retry?

- Invalid input
- Validation errors
- Permanent business failures
- Non-retryable authentication errors
- Non-idempotent operations without duplicate protection

### Spring Boot — Resilience4j

```java
@Retry(name = "paymentService")
public PaymentResponse processPayment(PaymentRequest request) {
    return paymentClient.processPayment(request);
}
```

Configuration:

```yaml
resilience4j:
  retry:
    instances:
      paymentService:
        maxAttempts: 3
        waitDuration: 2s
```

Here:

- Maximum attempts: 3, including the initial call.
- Waiting time between attempts: 2 seconds.

In production, configure which exceptions and
responses are eligible for retries.

### Retry vs Circuit Breaker

| Retry | Circuit Breaker |
|---|---|
| Handles temporary failures | Handles persistent failures |
| Sends requests again | Temporarily stops requests |
| Attempts to complete an operation | Protects the calling service |
| Limited retry attempts | Recovery after a waiting period |

---

## Q4. What is Exponential Backoff and Jitter?

### Problem with Fixed Interval Retry

Suppose 1000 requests fail simultaneously.

All requests retry after exactly one second.

```text
0 seconds --> 1000 requests --> Failed
1 second  --> 1000 retries  --> Failed
2 seconds --> 1000 retries  --> Failed
3 seconds --> 1000 retries  --> Failed
```

The Payment Service is already struggling.

Sending repeated requests increases the load
on the failing service.

This can cause a Retry Storm.

### Exponential Backoff

Exponential Backoff increases the waiting time
exponentially after each failed attempt.

Formula:

```text
Delay = BaseDelay * 2^(RetryNumber - 1)
```

Suppose the initial delay is 5 seconds.

| Retry | Calculation | Waiting Time |
|---|---|---|
| 1 | 5 * 2^0 | 5 seconds |
| 2 | 5 * 2^1 | 10 seconds |
| 3 | 5 * 2^2 | 20 seconds |
| 4 | 5 * 2^3 | 40 seconds |
| 5 | 5 * 2^4 | 80 seconds |

Execution:

```text
Initial Request --> Failed
       |
Wait 5 seconds
       |
Retry 1 --> Failed
       |
Wait 10 seconds
       |
Retry 2 --> Failed
       |
Wait 20 seconds
       |
Retry 3 --> Success
```

This gives the failing service more time to recover.

### What is Jitter?

Jitter means adding randomness to the retry
waiting time.

Even with exponential backoff, multiple clients
can retry at exactly the same time.

### Without Jitter

```text
Client 1 --> Retry after 5 seconds
Client 2 --> Retry after 5 seconds
Client 3 --> Retry after 5 seconds
Client 4 --> Retry after 5 seconds
```

All clients retry simultaneously.

### With Jitter

```text
Client 1 --> Retry after 5.2 seconds
Client 2 --> Retry after 6.5 seconds
Client 3 --> Retry after 5.8 seconds
Client 4 --> Retry after 6.1 seconds
```

Retry requests are distributed across different times.

### Java Example

```java
import java.util.concurrent.ThreadLocalRandom;

public class RetryDelay {

    public static long calculateDelay(int retryNumber) {

        if (retryNumber < 1) {
            throw new IllegalArgumentException(
                    "Retry number must be positive");
        }

        long baseDelay = 5000;
        long maxDelay = 60000;

        int exponent = Math.min(retryNumber - 1, 10);

        long delay = Math.min(
                baseDelay * (1L << exponent),
                maxDelay
        );

        long jitter = ThreadLocalRandom.current()
                .nextLong(0, 2000);

        return Math.min(delay + jitter, maxDelay);
    }
}
```

Here:

- Base delay: 5 seconds.
- Maximum delay: 60 seconds.
- Random jitter: 0 to less than 2 seconds.

This is a simplified additive jitter implementation.

### Best Practices

- Configure maximum retry attempts.
- Configure maximum waiting time.
- Use exponential backoff.
- Add jitter.
- Retry only temporary failures.
- Ensure idempotency.
- Respect the overall request deadline.

### Remember

```text
Retry               = Try again
Exponential Backoff = Increase waiting time
Jitter              = Randomize waiting time
```

---

## Q5. What is Idempotency?

Idempotency means executing the same operation
multiple times produces the same intended effect
as executing it once.

### Problem

Suppose a user makes a payment of Rs. 1000.

```text
Order Service --> Payment Service
                       |
                Deduct Rs. 1000
                       |
                Payment Successful
                       |
                Response Lost
```

The payment is successful, but the Order Service
does not receive the response due to a network issue.

The Order Service retries the request.

Without idempotency, another Rs. 1000 may be deducted.

### Solution: Idempotency Key

Generate a unique key for each payment operation
and reuse the same key during every retry.

### First Request

```http
POST /api/payments
Idempotency-Key: payment-123
Content-Type: application/json
```

```json
{
    "orderId": 101,
    "amount": 1000
}
```

The Payment Service processes the payment and
stores the result.

### Database Table

| Idempotency Key | Order ID | Amount | Status |
|---|---|---|---|
| payment-123 | 101 | 1000 | SUCCESS |

### Second Request

```http
POST /api/payments
Idempotency-Key: payment-123
```

The Payment Service finds the existing key
and returns the previous result.

The payment is not processed again.

### Execution Flow

```text
           Request Received
                   |
          Check Idempotency Key
                   |
              Key Exists?
              /         \
            Yes          No
             |            |
       Check Status    Reserve Key
             |            |
       Return Result   Process Payment
       or In Progress     |
                       Store Result
```

### Database Schema

```sql
CREATE TABLE payment_requests (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    idempotency_key VARCHAR(100) NOT NULL UNIQUE,
    order_id BIGINT NOT NULL,
    amount DECIMAL(12, 2) NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    status VARCHAR(30) NOT NULL,
    response_body TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### What if two requests arrive simultaneously?

Suppose two requests contain the same idempotency key.

```text
Request 1 --> Check Key --> Not Found
Request 2 --> Check Key --> Not Found
```

Both requests may attempt to process the payment.

This is a race condition.

### Solution

Use a database UNIQUE constraint and atomically
reserve the idempotency key before processing.

```text
Request 1 --> Reserve Key --> Success
Request 2 --> Reserve Key --> Duplicate Key
```

Only Request 1 is allowed to initiate payment processing.

Request 2 checks the existing payment status.

### Payment Status

| Status | Meaning |
|---|---|
| PROCESSING | Payment is currently being processed |
| SUCCESS | Payment completed successfully |
| FAILED | Payment definitively failed |
| UNKNOWN | Payment outcome requires reconciliation |

### Additional Considerations

- Reuse the same key during retries.
- Do not generate a new key for each retry.
- Store the original response.
- Validate that the same key has the same request payload.
- Reject reuse of a key with a different payload.
- Handle concurrent requests.
- Pass the idempotency key to the external payment provider.
- Reconcile payments whose outcomes are unknown.

A local database constraint alone cannot guarantee
that an external banking API will not charge twice.

The banking provider must also support idempotency
or reliable transaction reconciliation.

### Interview Answer

I would generate a unique idempotency key for each
payment operation and reuse it during retries.

The Payment Service would store the key along with
the transaction status and response.

If the same key is received again, it would return
the existing result instead of processing another payment.

I would also use a database unique constraint and
atomic operations to handle concurrent requests.

---

## Q6. What is a Circuit Breaker?

A Circuit Breaker is a design pattern that prevents
repeated requests to a failing dependent service.

It protects the calling service from cascading
failures and resource exhaustion.

### Circuit Breaker States

- CLOSED
- OPEN
- HALF-OPEN

### 1. CLOSED

Requests are allowed to reach the dependent service.

```text
Order Service --> Circuit Breaker --> Payment Service
                       CLOSED
```

The circuit breaker monitors failures.

If the failure rate reaches the configured threshold,
the circuit breaker moves to OPEN.

### 2. OPEN

Requests are temporarily blocked.

```text
Order Service --> Circuit Breaker -X-> Payment Service
                        OPEN
```

Requests fail immediately or execute a fallback
mechanism without calling the failing service.

### 3. HALF-OPEN

After a configured waiting period, the circuit breaker
allows a limited number of trial requests.

```text
Order Service --> Circuit Breaker --> Payment Service
                      HALF-OPEN
                   Limited Requests
```

- If the service has recovered, move to CLOSED.
- If the service continues failing, move to OPEN.

### State Transition Diagram

```text
              Failure Threshold Reached
     CLOSED ---------------------------> OPEN
        ^                                   |
        |                                   |
        |                            Wait Duration
        |                                   |
        |                                   v
        +------------------------------ HALF-OPEN
             Successful Trial Calls         |
                                            |
                                    Failed Trial Calls
                                            |
                                            v
                                           OPEN
```

### Spring Boot — Resilience4j

```java
@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "paymentFallback"
)
public PaymentResponse processPayment(PaymentRequest request) {
    return paymentClient.processPayment(request);
}

public PaymentResponse paymentFallback(
        PaymentRequest request,
        Throwable exception) {

    return new PaymentResponse("PAYMENT_PENDING");
}
```

A fallback must not return a false payment success.

If the payment outcome is uncertain, store the
pending status and reconcile it with the provider.

### Configuration

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        minimumNumberOfCalls: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
```

### Configuration Explanation

| Property | Meaning |
|---|---|
| slidingWindowSize | Monitor the last 10 calls |
| minimumNumberOfCalls | Evaluate after at least 10 calls |
| failureRateThreshold | Open when failure rate reaches 50% |
| waitDurationInOpenState | Wait 30 seconds before trial calls |
| permittedNumberOfCallsInHalfOpenState | Allow 3 trial calls |

### Example

```text
Total Calls  = 10
Failed Calls = 5

Failure Rate = (5 / 10) * 100
             = 50%

Circuit Breaker --> OPEN
```

### Quick Revision

| State | Behavior |
|---|---|
| CLOSED | Allow requests and monitor failures |
| OPEN | Block requests |
| HALF-OPEN | Allow limited trial requests |

---

## Q7. What are Timeouts and Cascading Failures?

### Cascading Failure

A cascading failure occurs when the failure of one
service causes other dependent services to fail.

### Example

```text
Order Service
      |
Payment Service
      |
Banking Service
```

Normally, the Banking Service responds within
200 milliseconds.

Suddenly, it starts taking 60 seconds.

```text
Banking Service becomes slow
             |
Payment Service keeps waiting
             |
Payment Service threads become exhausted
             |
Order Service keeps waiting
             |
Order Service threads become exhausted
             |
Entire system becomes unavailable
```

This is called a Cascading Failure.

### Solution 1: Timeout

A timeout defines the maximum time a service
should wait for an operation.

Instead of waiting for 60 seconds, configure
a timeout of 2 seconds.

```text
Payment Service --> Banking Service
                         |
                  No response in 2s
                         |
                   Timeout Exception
```

### Types of Timeouts

| Timeout | Meaning |
|---|---|
| Connection Timeout | Maximum time to establish a connection |
| Read Timeout | Maximum waiting time for response data |
| Request Timeout | Maximum duration of the complete request |

Timeout values should be based on actual service
latency and business requirements.

A timeout does not necessarily mean that the
remote operation failed.

The remote service may have completed the operation
even though the caller did not receive a response.

Therefore, payment retries require idempotency.

### Solution 2: Circuit Breaker

If the Banking Service continuously fails or times out,
open the circuit breaker.

```text
Payment Service --> Circuit Breaker -X-> Banking Service
```

This prevents unnecessary calls to the failing service.

### Solution 3: Message Queue

Use Kafka to decouple the Order Service
from the Payment Service.

```text
           Order Service
                 |
       Create PAYMENT_PENDING Order
                 |
          Publish Kafka Event
                 |
           Payment Topic
                 |
          Payment Consumer
                 |
           Banking Service
```

The Order Service does not need to wait
for payment completion.

The Payment Consumer processes the payment
asynchronously.

### Order Status Flow

```text
ORDER_CREATED
      |
PAYMENT_PENDING
      |
      +----> PAYMENT_SUCCESS
      |
      +----> PAYMENT_FAILED
      |
      +----> PAYMENT_UNKNOWN
```

If the Banking Service becomes unavailable,
the payment event can remain pending for
later processing.

However, Kafka alone does not solve the problem.

We still need:

- Timeouts
- Retries
- Circuit breakers
- Idempotency
- Dead Letter Topics
- Consumer lag monitoring
- Backpressure

### Solution 4: Bulkhead Pattern

The Bulkhead Pattern isolates resources so that
the failure of one operation does not consume
all available resources.

Suppose the Payment Service has 100 threads.

Without Bulkhead:

```text
Total Threads = 100

Banking API consumes all 100 threads.

Refund API and other operations cannot execute.
```

With Bulkhead:

| Operation | Allocated Threads |
|---|---|
| Banking API | 30 |
| Refund API | 30 |
| Other Operations | 40 |

Even if the Banking API consumes all 30 allocated
threads, the other operations can continue.

### Resilience4j Bulkhead Configuration

```yaml
resilience4j:
  bulkhead:
    instances:
      bankingService:
        maxConcurrentCalls: 30
        maxWaitDuration: 0ms
```

This example uses a semaphore bulkhead to limit
concurrent calls.

A thread-pool bulkhead can provide separate
thread pools for stronger resource isolation.

### Comparison

| Pattern | Purpose |
|---|---|
| Timeout | Limit waiting time |
| Retry | Recover from temporary failures |
| Circuit Breaker | Stop calling failing services |
| Bulkhead | Isolate resources |
| Kafka | Decouple services asynchronously |

### Interview Answer

I would configure timeouts to prevent indefinite
waiting, circuit breakers to stop calling unhealthy
services, and bulkheads to isolate resources.

For operations that support asynchronous processing,
I would introduce Kafka to decouple services and
reduce the risk of cascading failures.

---

## Q8. What is a Dead Letter Queue (DLQ)?

A Dead Letter Queue is a separate queue or topic
where messages are moved after they fail processing
even after the configured retry attempts.

In Kafka, it is commonly called a Dead Letter Topic (DLT).

### Problem

Suppose a Payment Consumer receives three messages.

| Message | Amount | Status |
|---|---|---|
| Payment 101 | 1000 | Success |
| Payment 102 | -500 | Failed |
| Payment 103 | 2000 | Success |

Payment 102 contains an invalid amount.

Even if we retry 100 times, it will continue failing.

Such a permanently failing message is sometimes
called a Poison Message.

### Solution

Move the failed message to a Dead Letter Topic
and continue processing other messages.

### Kafka Processing Flow

```text
             Payment Topic
                   |
            Payment Consumer
                   |
              Process Payment
                   |
              Successful?
              /         \
            Yes          No
             |            |
        Commit Offset   Retry
                          |
                    Retry Exhausted?
                      /         \
                    No           Yes
                     |            |
                  Retry      Dead Letter Topic
                                  |
                           Commit Original Offset
                                  |
                            Investigate Failure
                                  |
                         Reprocess When Appropriate
```

Non-retryable messages can be sent directly
to the Dead Letter Topic.

### Kafka Topics

```text
payment-topic
payment-retry-topic
payment-dlt
```

### Dead Letter Topic Message

```json
{
    "originalTopic": "payment-topic",
    "partition": 0,
    "offset": 101,
    "paymentId": "payment-123",
    "error": "Invalid payment amount",
    "retryCount": 3,
    "failedAt": "2026-12-31T10:30:00Z",
    "payload": {
        "orderId": 101,
        "amount": -500
    }
}
```

This is an illustrative message structure.

### Spring Kafka Example

```java
@Bean
public DefaultErrorHandler errorHandler(
        KafkaTemplate<String, Object> kafkaTemplate) {

    DeadLetterPublishingRecoverer recoverer =
            new DeadLetterPublishingRecoverer(
                    kafkaTemplate,
                    (record, exception) ->
                            new TopicPartition(
                                    record.topic() + "-dlt",
                                    record.partition()
                            )
            );

    recoverer.setFailIfSendResultIsError(true);

    FixedBackOff backOff = new FixedBackOff(2000L, 3L);

    DefaultErrorHandler errorHandler =
            new DefaultErrorHandler(recoverer, backOff);

    errorHandler.addNotRetryableExceptions(
            IllegalArgumentException.class
    );

    return errorHandler;
}
```

Here:

- Retry interval: 2 seconds.
- Maximum retries: 3 after the initial attempt.
- Failed messages are published to the DLT.
- Invalid arguments are not retried.

The DLT must have the required partitions.

This example uses fixed backoff for simplicity.
Exponential backoff can also be configured.

Consumer acknowledgment and recovery settings
must be configured appropriately.

### What if the Banking Service is completely down?

Instead of immediately moving every message to the DLT,
we can temporarily pause consumption.

```text
Banking Service Down
         |
Pause Kafka Consumption
         |
Wait for Service Recovery
         |
Resume Consumption
```

This is useful for temporary service-wide outages.

For permanently failing individual messages,
use the Dead Letter Topic.

### Offset Management

Commit the original message offset only after:

- Successful payment processing, or
- Successful publication to the Dead Letter Topic.

If DLT publishing fails, do not treat the original
message as successfully recovered.

A crash between DLT publishing and offset commit
may cause duplicate DLT messages.

Use idempotent processing or Kafka transactions
where appropriate.

### Reliable Kafka Processing

Kafka commonly provides at-least-once processing.

```text
Consume Message
       |
Process Payment
       |
Commit Offset
```

If the consumer crashes after processing the payment
but before committing the offset, Kafka may deliver
the message again.

Therefore, the consumer must be idempotent.

### Kafka Durability Configuration

Example producer configuration:

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true
    consumer:
      enable-auto-commit: false
```

Example topic configuration:

```text
Replication Factor  = 3
Minimum ISR         = 2
```

These settings improve Kafka message durability.

Kafka producer idempotence prevents certain duplicate
Kafka writes caused by producer retries.

It does not automatically prevent duplicate
business operations such as payments.

### When Should We Use Which Approach?

| Problem | Solution |
|---|---|
| Temporary network failure | Retry |
| Service continuously unavailable | Pause consumption / Circuit Breaker |
| Retry attempts exhausted | Dead Letter Topic |
| Invalid message | Directly move to DLT |
| Duplicate message | Idempotency |
| Kafka broker failure | Replication |
| Consumer crash | Offset management and idempotency |

---

## Q9. What is Data Durability?

Durability ensures that once a transaction is
successfully committed, its data survives
system crashes within the database's durability guarantees.

It is the D in ACID properties.

### Example

Suppose a user places an order.

```sql
START TRANSACTION;

INSERT INTO orders (id, amount)
VALUES (101, 1000);

COMMIT;
```

Immediately after the transaction is committed,
the database server crashes.

The committed order should not be lost.

### How Does MySQL Ensure Durability?

MySQL InnoDB uses a Redo Log.

### Execution Flow

```text
Insert Order
     |
Record Changes in Redo Log
     |
Flush Redo Log to Disk
     |
Transaction Committed
     |
Return Success
```

Even if the database crashes before modified
data pages are written to disk, MySQL can
recover committed changes using the redo log.

### MySQL Durability Configuration

```ini
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1
```

These settings provide stronger durability
for InnoDB commits and binary logs.

Actual durability also depends on the storage
system correctly honoring disk flush operations.

### What if the Entire Database Disk Is Damaged?

A redo log stored on the same damaged disk
cannot recover the lost data.

We need database replication.

```text
              Order Service
                    |
              MySQL Primary
                  AZ 1
                    |
               Replication
                    |
              MySQL Replica
                  AZ 2
```

If the primary disk fails, the replicated
data may still be available on the replica.

### Asynchronous vs Synchronous Replication

| Asynchronous | Synchronous |
|---|---|
| Primary does not wait for replica acknowledgment | Commit requires configured replica acknowledgment |
| Lower write latency | Higher write latency |
| Recent data may be lost during failover | Stronger durability guarantees |
| Replication lag is possible | Depends on acknowledgment and persistence guarantees |

Traditional MySQL replication is asynchronous by default.

Stronger replication mechanisms can reduce the risk
of losing committed transactions during failover.

### What if Someone Accidentally Deletes a Table?

```sql
DROP TABLE orders;
```

The deletion may also get replicated to the replica.

Therefore, replication alone is not enough.

We need:

- Regular database backups
- Binary log retention
- Point-in-time recovery
- Independent backup storage
- Backup restoration testing

### Point-in-Time Recovery (PITR)

Point-in-time recovery restores a database to
a specific point before a failure or accidental change.

Example:

```text
12:00 AM --> Full Backup
10:00 AM --> Orders Created
11:00 AM --> Table Accidentally Deleted
```

Restore the backup and replay binary logs
until immediately before the accidental deletion.

```text
Full Backup
     |
Replay Binary Logs
     |
Stop Before 11:00 AM Deletion
     |
Database Recovered
```

### Failure and Recovery Mechanisms

| Failure | Solution |
|---|---|
| Application crash | Database persistence |
| Database process crash | Redo log |
| Database disk failure | Replication and backups |
| Accidental data deletion | Backup and PITR |
| Availability Zone failure | Multi-AZ replication |
| Regional disaster | Cross-region backups or replication |

### Interview Answer

I would ensure data durability using ACID transactions
and durable redo logs.

Additionally, I would implement database replication
across multiple Availability Zones, regular backups
and point-in-time recovery to protect against
hardware failures and accidental data loss.

---

## Q10. How would you design a Reliable Payment System?

### Requirements

- Prevent duplicate payments.
- Handle temporary failures.
- Preserve failed Kafka messages.
- Protect committed payment records.
- Prevent cascading failures.
- Maintain consistency between orders and payments.

### Architecture

```text
                      Client
                         |
                   Order Service
                         |
              Order DB + Outbox Table
                         |
                   Outbox Publisher
                         |
                  Kafka Payment Topic
                         |
                  Payment Consumer
                         |
               +---------+---------+
               |                   |
         Idempotency Check      MySQL DB
               |                   |
         Retry Mechanism       Replication
               |                   |
      Exponential Backoff       Replica
               |                   |
             Jitter              Backups
               |
         Circuit Breaker
               |
            Timeout
               |
            Bulkhead
               |
           Banking API
               |
         Payment Result
               |
        Update Payment Status
               |
        Publish Result Event
               |
          Order Service
```

Failure Flow:

```text
Payment Consumer
       |
Processing Failed
       |
Retry with Backoff and Jitter
       |
Retry Attempts Exhausted
       |
Dead Letter Topic
       |
Monitoring and Investigation
       |
Reprocess When Appropriate
```

### 1. Prevent Duplicate Payments

Use an idempotency key for each payment operation.

```text
Idempotency-Key: payment-123
```

Store the key in the database with a UNIQUE constraint.

Reuse the same key during retries and pass it
to the external payment provider.

### 2. Handle Temporary Failures

Use:

- Limited retry attempts
- Exponential backoff
- Jitter
- Overall request deadlines

This prevents unnecessary load on failing services.

### 3. Preserve Failed Kafka Messages

Use a Dead Letter Topic.

```text
payment-topic
payment-retry-topic
payment-dlt
```

Messages that fail after the maximum retry attempts
are stored in the DLT for investigation.

Commit offsets only after successful processing
or successful recovery to the DLT.

### 4. Ensure Data Durability

Use:

- ACID transactions
- MySQL redo logs
- Durable commit configuration
- Database replication
- Multi-AZ deployment
- Regular backups
- Point-in-time recovery

### 5. Prevent Cascading Failures

Use:

- Circuit breaker
- Timeout
- Bulkhead pattern
- Asynchronous communication through Kafka

If the Banking Service becomes unavailable,
the Order Service can continue accepting orders
within the system's configured capacity.

Payment status remains PAYMENT_PENDING or
PAYMENT_UNKNOWN until the outcome is resolved.

### 6. Transactional Outbox Pattern

Suppose the Order Service performs two operations:

```text
1. Save Order in MySQL
2. Publish Payment Event to Kafka
```

### Problem

```text
Save Order --> Success
      |
Application Crashes
      |
Publish Kafka Event --> Failed
```

The order exists in the database, but the payment
event was never published.

This creates data inconsistency.

### Solution: Transactional Outbox

Store the order and the event in the same
database transaction.

```sql
START TRANSACTION;

INSERT INTO orders (id, amount, status)
VALUES (101, 1000, 'PAYMENT_PENDING');

INSERT INTO outbox_events (
    event_id,
    event_type,
    payload,
    status
)
VALUES (
    'event-101',
    'PAYMENT_REQUESTED',
    '{"orderId":101,"amount":1000}',
    'PENDING'
);

COMMIT;
```

Both records are committed together.

### Execution Flow

```text
             Order Service
                   |
           Database Transaction
                   |
          +--------+--------+
          |                 |
      Orders Table      Outbox Table
          |                 |
          +--------+--------+
                   |
                 COMMIT
                   |
            Outbox Publisher
                   |
                 Kafka
                   |
            Payment Consumer
```

An Outbox Publisher reads pending events
and publishes them to Kafka.

After successful publishing, it marks the
event as published.

### What if the Publisher Crashes After Publishing?

```text
Publish Event to Kafka --> Success
              |
       Publisher Crashes
              |
Update Outbox Status --> Not Completed
```

The publisher may publish the same event again
after restarting.

Therefore, the Payment Consumer must be idempotent.

The transactional outbox prevents the loss of
events caused by the database/Kafka dual-write problem.

It does not automatically eliminate duplicate events.

The Payment Service can also use an outbox when
publishing payment result events.

### 7. Payment Reconciliation

Suppose the Banking API deducts money, but
the Payment Service does not receive the response.

```text
Banking API --> Payment Successful
                     |
                Response Lost
                     |
          Payment Status UNKNOWN
```

We should not immediately mark the payment
as permanently failed.

Instead:

```text
Payment Status UNKNOWN
          |
Reconciliation Job
          |
Query Banking API using Payment Reference
          |
Determine Actual Payment Status
          |
Update Database
          |
Publish Payment Result
```

This helps resolve uncertain payment outcomes
without blindly creating another payment.

### 8. Monitoring

| Metric | Purpose |
|---|---|
| Payment Success Rate | Monitor payment reliability |
| Payment Failure Rate | Detect processing failures |
| Retry Count | Detect temporary failures |
| Circuit Breaker State | Monitor dependent service health |
| Kafka Consumer Lag | Detect message backlog |
| DLT Message Count | Detect permanently failing messages |
| Pending Payment Count | Detect incomplete payments |
| Database Replication Lag | Monitor replication health |
| MTBF | Measure operational time between failures |
| MTTR | Measure recovery time |

### Complete Interview Answer

I would design a reliable payment system using
Kafka for asynchronous communication and
idempotency keys to prevent duplicate payments.

I would implement retries with exponential backoff
and jitter to handle temporary failures.

Messages that fail after the maximum retry attempts
would be moved to a Dead Letter Topic.

I would use timeouts, circuit breakers and bulkheads
to prevent cascading failures.

For data durability, I would use ACID transactions,
database replication and regular backups.

Additionally, I would use the transactional outbox
pattern to maintain consistency between database
updates and Kafka event publishing.

For uncertain payment outcomes, I would implement
payment reconciliation with the banking provider.

Finally, I would monitor payment success rates,
Kafka consumer lag, failed messages and service health.

---

## Quick Revision

| Concept | Definition |
|---|---|
| Reliability | Correct and consistent system behavior |
| MTBF | Average operational time between failures |
| MTTR | Average time to repair a failure |
| MTTF | Average lifetime before failure |
| Retry | Reattempt a failed operation |
| Exponential Backoff | Increase retry waiting time exponentially |
| Jitter | Randomize retry waiting time |
| Retry Storm | Excessive simultaneous retry requests |
| Idempotency | Prevent duplicate business effects |
| Circuit Breaker | Temporarily block calls to failing services |
| CLOSED | Allow requests and monitor failures |
| OPEN | Block requests |
| HALF-OPEN | Allow limited trial requests |
| Timeout | Limit operation waiting time |
| Cascading Failure | Failure spreading across dependent services |
| Bulkhead | Isolate system resources |
| Kafka | Asynchronous event communication |
| DLQ / DLT | Store failed messages |
| Poison Message | Message that repeatedly fails processing |
| Durability | Preserve committed data |
| Redo Log | Recover committed database changes |
| Replication | Maintain copies of data |
| Backup | Independent recoverable copy of data |
| PITR | Restore data to a specific point in time |
| Transactional Outbox | Reliably publish database-related events |
| Reconciliation | Resolve uncertain transaction outcomes |

---

## Key Takeaways

- Availability ensures accessibility.
- Reliability ensures correctness and consistency.
- Higher MTBF and lower MTTR are desirable.
- Retry only temporary failures.
- Use exponential backoff and jitter to prevent retry storms.
- Use idempotency keys to prevent duplicate payments.
- Use database unique constraints to handle concurrent requests.
- Circuit breakers prevent repeated calls to failing services.
- Timeouts prevent excessive waiting.
- Bulkheads isolate resources.
- Kafka decouples services through asynchronous communication.
- Dead Letter Topics preserve failed messages for investigation.
- Commit Kafka offsets only after successful processing or recovery.
- Database replication does not replace backups.
- Redo logs help recover committed transactions.
- Transactional Outbox prevents dual-write inconsistencies.
- Kafka exactly-once semantics do not automatically guarantee
  exactly-once external payment processing.
- Use payment reconciliation for uncertain transaction outcomes.
- Reliability requires monitoring, testing and recovery mechanisms.
