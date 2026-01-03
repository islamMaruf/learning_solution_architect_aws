# Chapter 5: Asynchronous Communication and Messaging Systems
## Part 1: Apache Kafka Fundamentals

### Introduction to Asynchronous Communication

```
┌────────────────────────────────────────────────────────────────┐
│         SYNCHRONOUS vs ASYNCHRONOUS COMMUNICATION               │
└────────────────────────────────────────────────────────────────┘

SYNCHRONOUS (Blocking):
Service A calls Service B and WAITS for response

    Service A               Service B
       │                       │
       ├────[Request]─────────→│
       │                       │
       │      WAITING...       │ Processing
       │                       │
       │←────[Response]────────┤
       │                       │
    Continue                   │

Total time: Request time + Processing time + Response time

ASYNCHRONOUS (Non-blocking):
Service A sends message and continues immediately

    Service A          Queue         Service B
       │                │               │
       ├─[Send Msg]────→│               │
       │                │               │
    Continue         Message          │
    immediately      stored           │
       │                │               │
       │                │←─[Poll]───────┤
       │                │               │
       │                ├─[Deliver]────→│
       │                │          Process
       │                │          whenever
       │                │          ready

REAL-WORLD ANALOGY #1: Restaurant

SYNCHRONOUS (Fast Food):
├─ You order at counter
├─ Wait while food is prepared
├─ Get food
├─ Then leave
└─ You're BLOCKED waiting

ASYNCHRONOUS (Fine Dining):
├─ You order
├─ Get a buzzer/number
├─ Do other things (sit, chat)
├─ Buzzer rings when ready
└─ You're FREE while waiting

REAL-WORLD ANALOGY #2: Email vs Phone Call

PHONE CALL (Synchronous):
├─ You call someone
├─ Wait for them to answer
├─ Have conversation in real-time
└─ Both must be available simultaneously

EMAIL (Asynchronous):
├─ Send email anytime
├─ Recipient reads whenever convenient
├─ Reply comes later
└─ No need to be online together

WHY ASYNCHRONOUS?

Benefits:
✓ Better scalability (no waiting)
✓ Loose coupling (services independent)
✓ Fault tolerance (can fail temporarily)
✓ Handling traffic spikes (buffer in queue)
✓ Retry mechanism (automatic)
✓ Parallel processing (multiple consumers)

Challenges:
✗ More complexity
✗ Eventual consistency
✗ Harder to debug
✗ Message ordering challenges
✗ Duplicate message handling
```

### What is Apache Kafka?

```
┌────────────────────────────────────────────────────────────────┐
│              APACHE KAFKA EXPLAINED                             │
└────────────────────────────────────────────────────────────────┘

KAFKA = Distributed event streaming platform

Originally developed by LinkedIn (2011)
Now: Apache open source project

CORE PURPOSE:
High-throughput, low-latency platform for handling
real-time data streams

THINK OF KAFKA AS:
"A distributed commit log that applications can read and write to"

KEY CHARACTERISTICS:

1. DISTRIBUTED
   ├─ Runs on cluster of servers
   ├─ Data replicated across multiple nodes
   └─ No single point of failure

2. PERSISTENT
   ├─ Messages stored on disk
   ├─ Can replay messages
   └─ Configurable retention (days, weeks, forever)

3. REAL-TIME
   ├─ Millisecond latency
   ├─ Millions of messages per second
   └─ Streaming data processing

4. SCALABLE
   ├─ Horizontal scaling (add more brokers)
   ├─ Handle petabytes of data
   └─ Millions of messages per second

WHO USES KAFKA?

LinkedIn:
├─ 7+ trillion messages per day
├─ Activity tracking, monitoring, logging
└─ Real-time recommendations

Netflix:
├─ Real-time monitoring and analytics
├─ Content recommendations
└─ Viewing activity tracking

Uber:
├─ Real-time trip tracking
├─ Surge pricing calculations
└─ Location data streaming

Airbnb:
├─ Search ranking
├─ Pricing optimization
└─ Fraud detection

KAFKA USE CASES:

1. ACTIVITY TRACKING
   User clicks, page views, searches
   
2. METRICS AND LOGGING
   Application logs, system metrics
   
3. STREAM PROCESSING
   Real-time analytics, ETL
   
4. EVENT SOURCING
   Store state changes as events
   
5. COMMIT LOG
   Database replication, sync
   
6. MESSAGING
   Replace traditional message queues

KAFKA vs TRADITIONAL MESSAGE QUEUES:

TRADITIONAL QUEUE (RabbitMQ, SQS):
├─ Message deleted after consumed
├─ Single consumer per message
├─ Limited retention
└─ Good for: Task distribution

KAFKA:
├─ Messages persist (days, weeks, forever)
├─ Multiple consumers read same message
├─ Replay messages anytime
└─ Good for: Event streaming, analytics
```

### Kafka Architecture Overview

```
┌────────────────────────────────────────────────────────────────┐
│              KAFKA CORE COMPONENTS                              │
└────────────────────────────────────────────────────────────────┘

HIGH-LEVEL ARCHITECTURE:

┌─────────────────────────────────────────────────────────────┐
│                    KAFKA CLUSTER                            │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Broker 1   │  │   Broker 2   │  │   Broker 3   │    │
│  │              │  │              │  │              │    │
│  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │    │
│  │ │Topic A   │ │  │ │Topic A   │ │  │ │Topic B   │ │    │
│  │ │Partition0│ │  │ │Partition1│ │  │ │Partition0│ │    │
│  │ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│         ↑                  ↑                  ↑           │
│         └──────────────────┴──────────────────┘           │
│                            │                              │
│                    ┌───────────────┐                      │
│                    │  ZooKeeper    │                      │
│                    │  (Coordinator)│                      │
│                    └───────────────┘                      │
└─────────────────────────────────────────────────────────────┘
         ↑                                      ↓
    Producers                              Consumers
    (Write)                                (Read)

KEY COMPONENTS:

1. TOPIC
   Category or feed name for messages
   Similar to: Database table, folder
   
   Example topics:
   ├─ user-signups
   ├─ order-placed
   ├─ payment-processed
   └─ user-activity

2. PARTITION
   Topic split into partitions for parallelism
   
   Topic: "orders" (3 partitions)
   ├─ Partition 0: [msg1, msg4, msg7, ...]
   ├─ Partition 1: [msg2, msg5, msg8, ...]
   └─ Partition 2: [msg3, msg6, msg9, ...]
   
   Each partition is ordered sequence

3. BROKER
   Kafka server that stores data
   
   Cluster typically has 3+ brokers
   Each broker handles multiple partitions

4. PRODUCER
   Application that publishes messages to topics
   
   Decides which partition to send to

5. CONSUMER
   Application that reads messages from topics
   
   Can read from specific partition or all

6. CONSUMER GROUP
   Group of consumers working together
   
   Each partition consumed by ONE consumer in group
   Enables parallel processing

7. ZOOKEEPER
   Manages cluster metadata and coordination
   (Being replaced by Kafka's built-in Raft in newer versions)

MESSAGE FLOW:

Producer writes:
Producer → [Key: "user123", Value: "signup event"]
          → Topic: "user-events"
          → Partition: Based on key hash
          → Broker: Stores on disk
          → Replicates to other brokers

Consumer reads:
Consumer → Subscribe to "user-events"
        → Read from assigned partitions
        → Process messages
        → Commit offset (mark as read)
```

### Kafka Topics and Partitions

```
┌────────────────────────────────────────────────────────────────┐
│              TOPICS AND PARTITIONS IN DETAIL                    │
└────────────────────────────────────────────────────────────────┘

TOPIC STRUCTURE:

Topic: "user-activity" (3 partitions)

Partition 0:  [0][1][2][3][4][5][6][7][8][9] ← Offset
              [msg][msg][msg][msg][msg]...

Partition 1:  [0][1][2][3][4][5][6][7][8][9]
              [msg][msg][msg][msg][msg]...

Partition 2:  [0][1][2][3][4][5][6][7][8][9]
              [msg][msg][msg][msg][msg]...

Each message has:
├─ Offset: Position in partition (0, 1, 2, 3...)
├─ Timestamp: When message was written
├─ Key: Optional (for ordering/partitioning)
└─ Value: Actual message content

OFFSET:
Unique ID for each message in a partition
├─ Sequential, incremental
├─ Never reused
├─ Consumer tracks offset position
└─ Can replay from any offset

WHY PARTITIONS?

1. PARALLELISM
   Multiple consumers read different partitions simultaneously
   
   3 partitions = 3 consumers processing in parallel
   
2. SCALABILITY
   Add more partitions = Handle more throughput
   
   1 partition: 10 MB/s
   10 partitions: 100 MB/s

3. ORDERING
   Messages within partition are ordered
   (But not across partitions!)

PARTITION ASSIGNMENT:

When producer sends message, how does it choose partition?

1. WITH KEY:
   hash(key) % number_of_partitions
   
   Message with key "user123" always → Same partition
   Ensures ordering for that user
   
   Example:
   hash("user123") % 3 = 1 → Partition 1
   hash("user456") % 3 = 2 → Partition 2
   hash("user789") % 3 = 0 → Partition 0

2. WITHOUT KEY (Round-robin):
   Message 1 → Partition 0
   Message 2 → Partition 1
   Message 3 → Partition 2
   Message 4 → Partition 0 (back to start)

3. CUSTOM PARTITIONER:
   Write your own logic

CHOOSING NUMBER OF PARTITIONS:

Too few:
├─ Limited parallelism
├─ Lower throughput
└─ Can't utilize all consumers

Too many:
├─ More overhead
├─ Longer failover time
└─ More memory usage

RULE OF THUMB:
Start with: max(number_of_consumers, target_throughput / throughput_per_partition)

Example:
Target: 100 MB/s
Partition throughput: 10 MB/s
Partitions needed: 100 / 10 = 10 partitions

PARTITION REBALANCING:

Consumer joins or leaves → Partitions reassigned

Before (2 consumers, 4 partitions):
Consumer 1: [P0, P1]
Consumer 2: [P2, P3]

Consumer 3 joins:
Consumer 1: [P0]
Consumer 2: [P1, P2]
Consumer 3: [P3]

During rebalance:
├─ All consumers pause
├─ Partitions reassigned
├─ Consumers resume
└─ Takes few seconds
```

### Kafka Brokers and Replication

```
┌────────────────────────────────────────────────────────────────┐
│              BROKERS AND REPLICATION                            │
└────────────────────────────────────────────────────────────────┘

KAFKA BROKER = Kafka server instance

TYPICAL CLUSTER:
├─ 3-5 brokers (small)
├─ 10-100 brokers (medium)
└─ 100+ brokers (large/LinkedIn)

BROKER RESPONSIBILITIES:
├─ Receive messages from producers
├─ Store messages on disk
├─ Serve messages to consumers
├─ Manage partition replicas
└─ Participate in leader election

REPLICATION:

Each partition has multiple replicas for fault tolerance

Replication Factor = Number of copies

Topic: "orders" (3 partitions, replication factor = 3)

Partition 0:
├─ Leader: Broker 1 (handles reads/writes)
├─ Replica: Broker 2 (sync copy)
└─ Replica: Broker 3 (sync copy)

Partition 1:
├─ Leader: Broker 2
├─ Replica: Broker 1
└─ Replica: Broker 3

Partition 2:
├─ Leader: Broker 3
├─ Replica: Broker 1
└─ Replica: Broker 2

LEADER and FOLLOWERS:

LEADER:
├─ Handles all reads and writes
├─ Maintains In-Sync Replicas (ISR) list
└─ Coordinates with followers

FOLLOWERS:
├─ Replicate leader's data
├─ Pull new messages from leader
├─ Can become leader if leader fails
└─ Don't serve client requests (by default)

IN-SYNC REPLICAS (ISR):

ISR = Replicas that are caught up with leader

Broker 1 (Leader): offset 100
Broker 2 (Follower): offset 100 ✓ In-sync
Broker 3 (Follower): offset 95  ✗ Out-of-sync (lagging)

ISR list: [Broker 1, Broker 2]

WHY ISR MATTERS:
├─ Leader fails → New leader elected from ISR
├─ Ensures no data loss
└─ Out-of-sync replicas excluded

FAILURE SCENARIOS:

1. BROKER FAILURE

Broker 2 fails:
├─ Partitions with Broker 2 as leader
│  → Elect new leader from ISR
├─ Takes 1-2 seconds
├─ No data loss (replicas have data)
└─ Producers/consumers switch to new leader

2. LEADER FAILURE

Partition 0 leader (Broker 1) fails:
├─ Controller notices (via ZooKeeper)
├─ Selects new leader from ISR
├─ Broker 2 becomes new leader
├─ Updates metadata
└─ Clients reconnect to Broker 2

3. ALL REPLICAS FAIL (Worst case)
├─ Partition unavailable
├─ Data loss possible
├─ Wait for replica to recover
└─ Why replication factor ≥ 3 recommended

REPLICATION FACTOR GUIDELINES:

RF = 1: No redundancy (not recommended for production)
├─ Single broker fails → Data lost
└─ Use only for: Development, non-critical data

RF = 2: Minimal redundancy
├─ Can survive 1 broker failure
└─ Use for: Less critical data, cost concerns

RF = 3: Standard production (RECOMMENDED)
├─ Can survive 2 broker failures
├─ Good balance of cost and reliability
└─ Use for: Most production workloads

RF = 5+: High reliability
├─ Can survive multiple failures
├─ Higher cost (more storage)
└─ Use for: Mission-critical financial data

ACKNOWLEDGMENTS (acks):

Producer config: How many replicas must acknowledge write?

acks = 0 (Fire and forget):
├─ Don't wait for any acknowledgment
├─ Fastest
├─ Risk: Message loss if broker fails
└─ Use: Metrics, logs (ok to lose some)

acks = 1 (Leader only):
├─ Wait for leader to write to disk
├─ Fast
├─ Risk: Data loss if leader fails before replication
└─ Use: Balanced approach

acks = all (All ISR):
├─ Wait for all in-sync replicas to acknowledge
├─ Slowest
├─ Safest (no data loss)
└─ Use: Critical data (orders, payments)

EXAMPLE:

const { Kafka } = require('kafkajs');

const kafka = new Kafka({
    clientId: 'my-app',
    brokers: ['broker1:9092', 'broker2:9092', 'broker3:9092']
});

const producer = kafka.producer();

await producer.connect();

// Send with acks=all for reliability
await producer.send({
    topic: 'orders',
    messages: [
        {
            key: 'order123',
            value: JSON.stringify({ orderId: '123', amount: 99.99 })
        }
    ],
    acks: -1 // -1 means "all"
});

// Message replicated to all ISR before acknowledgment
```

### Consumer Groups and Parallel Processing

```
┌────────────────────────────────────────────────────────────────┐
│              CONSUMER GROUPS                                    │
└────────────────────────────────────────────────────────────────┘

CONSUMER GROUP = Set of consumers working together

KEY PRINCIPLE:
Each partition assigned to EXACTLY ONE consumer in group

EXAMPLE 1: Perfect Balance

Topic: "orders" (4 partitions)
Consumer Group: "order-processors" (4 consumers)

┌──────────────────────────────────────────────┐
│              Topic: "orders"                 │
├───────────┬───────────┬───────────┬──────────┤
│Partition 0│Partition 1│Partition 2│Partition3│
└─────┬─────┴─────┬─────┴─────┬─────┴────┬─────┘
      │           │           │          │
      ↓           ↓           ↓          ↓
┌──────────┐┌──────────┐┌──────────┐┌──────────┐
│Consumer 1││Consumer 2││Consumer 3││Consumer 4│
└──────────┘└──────────┘└──────────┘└──────────┘

Each consumer processes 1 partition
Maximum parallelism! ✓

EXAMPLE 2: Fewer Consumers

Topic: "orders" (4 partitions)
Consumer Group: "order-processors" (2 consumers)

┌──────────────────────────────────────────────┐
│              Topic: "orders"                 │
├───────────┬───────────┬───────────┬──────────┤
│Partition 0│Partition 1│Partition 2│Partition3│
└─────┬─────┴─────┬─────┴─────┬─────┴────┬─────┘
      │           │           │          │
      └────┬──────┘           └────┬─────┘
           │                       │
           ↓                       ↓
     ┌──────────┐            ┌──────────┐
     │Consumer 1│            │Consumer 2│
     │ [P0, P1] │            │ [P2, P3] │
     └──────────┘            └──────────┘

Each consumer processes 2 partitions
Still works! ✓

EXAMPLE 3: More Consumers Than Partitions

Topic: "orders" (2 partitions)
Consumer Group: "order-processors" (4 consumers)

┌─────────────────────────────┐
│      Topic: "orders"        │
├─────────────┬───────────────┤
│ Partition 0 │ Partition 1   │
└──────┬──────┴────────┬──────┘
       │               │
       ↓               ↓
┌──────────┐    ┌──────────┐
│Consumer 1│    │Consumer 2│
│   [P0]   │    │   [P1]   │
└──────────┘    └──────────┘

┌──────────┐    ┌──────────┐
│Consumer 3│    │Consumer 4│
│  (IDLE)  │    │  (IDLE)  │ ← Wasted!
└──────────┘    └──────────┘

Extra consumers sit idle! ✗
Partitions < Consumers = Waste

RULE:
Max useful consumers = Number of partitions

MULTIPLE CONSUMER GROUPS:

Different groups can read same topic independently

Topic: "user-activity"

┌────────────────────────────────────┐
│        Topic: "user-activity"      │
│    ┌──────┬──────┬──────┬──────┐  │
│    │  P0  │  P1  │  P2  │  P3  │  │
└────┴───┬──┴──┬───┴──┬───┴──┬───┴──┘
         │     │      │      │
    ┌────┴─────┴──────┴──────┴─────┐
    │                               │
    ↓                               ↓
┌─────────────────┐        ┌────────────────┐
│ Group: "analytics"│      │ Group: "email" │
│ ┌────┐  ┌────┐  │        │   ┌────┐       │
│ │ C1 │  │ C2 │  │        │   │ C1 │       │
│ └────┘  └────┘  │        │   └────┘       │
└─────────────────┘        └────────────────┘

Both groups read ALL messages independently
Analytics processes for dashboards
Email service sends notifications

OFFSET MANAGEMENT:

Each consumer tracks its offset per partition

Consumer 1 reading Partition 0:
├─ Last offset read: 1000
├─ Commits offset to Kafka
├─ If consumer restarts → Continue from 1001
└─ No duplicate/missing messages

COMMIT STRATEGIES:

1. AUTO COMMIT (Default)
   Automatically commit every 5 seconds
   
   const consumer = kafka.consumer({
       groupId: 'my-group',
       enableAutoCommit: true,
       autoCommitInterval: 5000
   });
   
   Pros: Simple
   Cons: Possible duplicates on crash

2. MANUAL COMMIT
   Commit after processing
   
   await consumer.run({
       eachMessage: async ({ message, partition, topic }) => {
           await processMessage(message);
           await consumer.commitOffsets([
               { topic, partition, offset: message.offset + 1 }
           ]);
       }
   });
   
   Pros: Exactly-once semantics
   Cons: Slower, more code

CONSUMER EXAMPLE:

const { Kafka } = require('kafkajs');

const kafka = new Kafka({
    clientId: 'order-processor',
    brokers: ['localhost:9092']
});

const consumer = kafka.consumer({
    groupId: 'order-processing-group'
});

await consumer.connect();
await consumer.subscribe({
    topic: 'orders',
    fromBeginning: false // Start from latest
});

await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
        const order = JSON.parse(message.value.toString());
        
        console.log({
            partition,
            offset: message.offset,
            orderId: order.orderId,
            amount: order.amount
        });
        
        // Process order
        await processOrder(order);
        
        // Manual commit (optional)
        // await consumer.commitOffsets([
        //     { topic, partition, offset: message.offset + 1 }
        // ]);
    }
});

async function processOrder(order) {
    // Business logic
    console.log(`Processing order ${order.orderId}`);
    
    // Update database
    await db.orders.update(
        { orderId: order.orderId },
        { status: 'processed' }
    );
    
    // Send notification
    await notificationService.send({
        userId: order.userId,
        message: `Order ${order.orderId} processed`
    });
}
```

### Ordering Guarantees

```
┌────────────────────────────────────────────────────────────────┐
│              MESSAGE ORDERING IN KAFKA                          │
└────────────────────────────────────────────────────────────────┘

KAFKA'S ORDERING GUARANTEE:

Messages within a SINGLE PARTITION are ordered
Messages ACROSS PARTITIONS have no ordering guarantee

SCENARIO 1: Single Partition (Ordered)

Producer sends:
1. "User logged in"
2. "User viewed product"
3. "User added to cart"
4. "User checked out"

All go to Partition 0:
[1] → [2] → [3] → [4]

Consumer reads in order: 1, 2, 3, 4 ✓
Perfect order maintained!

SCENARIO 2: Multiple Partitions (Not Ordered)

Producer sends (no key, round-robin):
1. "User logged in"     → Partition 0
2. "User viewed product" → Partition 1
3. "User added to cart"  → Partition 2
4. "User checked out"    → Partition 0

Partition 0: [1] [4]
Partition 1: [2]
Partition 2: [3]

Consumer Group (3 consumers):
Consumer 1 reads: [1] [4]
Consumer 2 reads: [2]
Consumer 3 reads: [3]

Possible order: 2, 3, 1, 4 ✗
Order NOT guaranteed across partitions!

SOLUTION: Use Message Keys

Producer sends with key (userId):
1. User 123: "logged in"     → hash(123) → P0
2. User 123: "viewed product"→ hash(123) → P0
3. User 123: "added to cart" → hash(123) → P0
4. User 123: "checked out"   → hash(123) → P0

All messages for User 123 → Same partition → Ordered! ✓

Partition 0 (User 123):
[logged in] → [viewed product] → [added to cart] → [checked out]

KAFKA PRODUCER WITH KEY:

await producer.send({
    topic: 'user-activity',
    messages: [
        {
            key: 'user123', // Same key = Same partition
            value: JSON.stringify({
                userId: 'user123',
                action: 'logged_in',
                timestamp: Date.now()
            })
        }
    ]
});

await producer.send({
    topic: 'user-activity',
    messages: [
        {
            key: 'user123', // Same key = Same partition
            value: JSON.stringify({
                userId: 'user123',
                action: 'viewed_product',
                productId: 'prod456',
                timestamp: Date.now()
            })
        }
    ]
});

Both messages go to same partition → Ordered ✓

KEY SELECTION STRATEGIES:

1. USER ID
   All events for a user → Ordered
   
   key: userId
   Use: User activity tracking, user state

2. ORDER ID
   All updates to an order → Ordered
   
   key: orderId
   Use: Order processing, order lifecycle

3. SESSION ID
   All events in a session → Ordered
   
   key: sessionId
   Use: Session tracking, analytics

4. DEVICE ID
   All events from a device → Ordered
   
   key: deviceId
   Use: IoT, mobile app events

PARTITION COUNT CONSIDERATIONS:

CAREFUL: Changing partition count breaks ordering!

Topic: 3 partitions
hash("user123") % 3 = 1 → Partition 1

Increase to 6 partitions:
hash("user123") % 6 = 4 → Partition 4 (different!)

Old messages in Partition 1
New messages in Partition 4
Order broken! ✗

SOLUTION:
Plan partition count upfront
Rarely change partition count
Use custom partitioner if needed
```

### Delivery Semantics

```
┌────────────────────────────────────────────────────────────────┐
│              DELIVERY GUARANTEES                                │
└────────────────────────────────────────────────────────────────┘

Kafka supports 3 delivery semantics:

1. AT-MOST-ONCE
   Message delivered 0 or 1 times (may be lost, never duplicated)
   
   Producer: acks = 0 (don't wait for acknowledgment)
   Consumer: Commit before processing
   
   Flow:
   1. Consumer reads message
   2. Consumer commits offset
   3. Consumer processes message
   4. → Crash before processing → Message lost!
   
   PROS:
   ✓ Fastest
   ✓ Lowest latency
   
   CONS:
   ✗ Data loss possible
   
   USE CASES:
   ├─ Metrics (ok to lose some)
   ├─ Logs (ok to lose some)
   └─ Low-value data

2. AT-LEAST-ONCE (Most Common)
   Message delivered 1 or more times (no loss, may duplicate)
   
   Producer: acks = all (wait for all replicas)
   Consumer: Commit after processing
   
   Flow:
   1. Consumer reads message
   2. Consumer processes message
   3. Consumer commits offset
   4. → Crash before commit → Reprocess message!
   
   PROS:
   ✓ No data loss
   ✓ Good balance
   
   CONS:
   ✗ Possible duplicates
   ✗ Must be idempotent
   
   USE CASES:
   ├─ Most production systems
   ├─ Order processing (with idempotency)
   └─ Payment processing (with deduplication)
   
   IDEMPOTENCY EXAMPLE:
   
   const processedMessages = new Set();
   
   await consumer.run({
       eachMessage: async ({ message }) => {
           const messageId = message.key.toString();
           
           // Check if already processed
           if (processedMessages.has(messageId)) {
               console.log('Duplicate, skipping');
               return;
           }
           
           // Process
           await processOrder(message.value);
           
           // Mark as processed
           processedMessages.add(messageId);
           await db.processed.insert({ messageId });
       }
   });

3. EXACTLY-ONCE (Hardest)
   Message delivered exactly once (no loss, no duplicates)
   
   Requires:
   ├─ Idempotent producer
   ├─ Transactions
   └─ Transactional consumer
   
   Producer Config:
   const producer = kafka.producer({
       idempotent: true,
       transactionalId: 'my-transactional-producer'
   });
   
   await producer.connect();
   
   // Begin transaction
   await producer.transaction(async (tx) => {
       await tx.send({
           topic: 'orders',
           messages: [{ key: 'order123', value: orderData }]
       });
       
       await tx.send({
           topic: 'inventory',
           messages: [{ key: 'item456', value: inventoryUpdate }]
       });
       
       // Both succeed or both fail (atomic)
   });
   
   PROS:
   ✓ No duplicates
   ✓ No data loss
   ✓ Strongest guarantee
   
   CONS:
   ✗ More complex
   ✗ Higher latency
   ✗ More overhead
   
   USE CASES:
   ├─ Financial transactions
   ├─ Critical business data
   └─ When duplicates unacceptable

COMPARISON TABLE:

┌──────────────┬─────────┬────────┬──────────┬──────────┐
│  Semantic    │ Lost?   │ Dup?   │ Latency  │ Use      │
├──────────────┼─────────┼────────┼──────────┼──────────┤
│ At-Most-Once │ Maybe   │ No     │ Lowest   │ Metrics  │
│ At-Least-Once│ No      │ Maybe  │ Medium   │ Most apps│
│ Exactly-Once │ No      │ No     │ Highest  │ Finance  │
└──────────────┴─────────┴────────┴──────────┴──────────┘

RECOMMENDATION:
Start with At-Least-Once + Idempotency
Upgrade to Exactly-Once if needed
```

### Kafka for Event Sourcing

```
┌────────────────────────────────────────────────────────────────┐
│              EVENT SOURCING WITH KAFKA                          │
└────────────────────────────────────────────────────────────────┘

EVENT SOURCING = Store all changes as immutable events

Perfect fit for Kafka (append-only log)

TRADITIONAL:
Store current state only

users table:
id | name  | balance
1  | John  | 100

EVENT SOURCING:
Store all events that led to state

events topic:
offset | event_type       | data
0      | account.created  | {userId:1, initialBalance:0}
1      | deposit          | {userId:1, amount:50}
2      | deposit          | {userId:1, amount:70}
3      | withdrawal       | {userId:1, amount:20}

Current balance = 0 + 50 + 70 - 20 = 100

BENEFITS:
✓ Complete audit trail
✓ Time travel (replay to any point)
✓ Debugging (see exactly what happened)
✓ Multiple views from same events
✓ Event replay for new services

EXAMPLE: Banking System

// Producer: Emit events
const kafka = new Kafka({ brokers: ['localhost:9092'] });
const producer = kafka.producer({ idempotent: true });

async function deposit(accountId, amount) {
    await producer.send({
        topic: 'account-events',
        messages: [{
            key: accountId,
            value: JSON.stringify({
                eventType: 'deposit',
                accountId,
                amount,
                timestamp: Date.now()
            })
        }]
    });
}

async function withdraw(accountId, amount) {
    await producer.send({
        topic: 'account-events',
        messages: [{
            key: accountId,
            value: JSON.stringify({
                eventType: 'withdrawal',
                accountId,
                amount,
                timestamp: Date.now()
            })
        }]
    });
}

// Consumer: Build state from events
const consumer = kafka.consumer({ groupId: 'account-state-builder' });

const accounts = new Map();

await consumer.subscribe({ topic: 'account-events', fromBeginning: true });

await consumer.run({
    eachMessage: async ({ message }) => {
        const event = JSON.parse(message.value.toString());
        const accountId = message.key.toString();
        
        let account = accounts.get(accountId) || { balance: 0, version: 0 };
        
        switch (event.eventType) {
            case 'account.created':
                account = {
                    accountId,
                    balance: event.initialBalance || 0,
                    createdAt: event.timestamp,
                    version: 0
                };
                break;
                
            case 'deposit':
                account.balance += event.amount;
                account.version++;
                console.log(`Deposit: ${event.amount} → Balance: ${account.balance}`);
                break;
                
            case 'withdrawal':
                account.balance -= event.amount;
                account.version++;
                console.log(`Withdrawal: ${event.amount} → Balance: ${account.balance}`);
                break;
        }
        
        accounts.set(accountId, account);
        
        // Persist to database for querying
        await db.accounts.upsert({ accountId }, account);
    }
});

// Query current state
function getBalance(accountId) {
    return accounts.get(accountId)?.balance || 0;
}

// Time travel: Get balance at specific time
async function getBalanceAtTime(accountId, timestamp) {
    const account = { balance: 0, version: 0 };
    
    // Replay events up to timestamp
    const events = await getEventsForAccount(accountId);
    
    for (const event of events) {
        if (event.timestamp > timestamp) {
            break; // Stop at target time
        }
        
        if (event.eventType === 'deposit') {
            account.balance += event.amount;
        } else if (event.eventType === 'withdrawal') {
            account.balance -= event.amount;
        }
    }
    
    return account.balance;
}

COMPACTION (Optional):

Kafka can compact topics to keep only latest value per key

Topic: "user-profile" (compacted)

Before compaction:
offset | key    | value
0      | user1  | {name:"John", v:1}
1      | user2  | {name:"Jane", v:1}
2      | user1  | {name:"John Smith", v:2}
3      | user1  | {name:"John Doe", v:3}

After compaction:
offset | key    | value
1      | user2  | {name:"Jane", v:1}
3      | user1  | {name:"John Doe", v:3}

Old versions removed, keeps latest per key
Saves storage while maintaining current state
```

---

## Part 1 Summary

You've learned Apache Kafka fundamentals - a powerful distributed streaming platform:

**Key Takeaways:**

✅ **Kafka** is a distributed event streaming platform for real-time data  
✅ **Topics** are categories of messages, split into **partitions** for parallelism  
✅ **Brokers** store data with replication for fault tolerance  
✅ **Consumer groups** enable parallel processing with automatic load balancing  
✅ **Ordering** guaranteed within partitions when using message keys  
✅ **Delivery semantics**: At-most-once, at-least-once, exactly-once  
✅ **Replication factor ≥ 3** recommended for production reliability  
✅ **Event sourcing** natural fit for Kafka's append-only log  
✅ Kafka powers real-time systems at LinkedIn, Netflix, Uber, Airbnb

**Next in Chapter 5:**
- Part 2: Data Streaming (Kafka vs Kinesis)
- Part 3: AWS Messaging Services (SQS, SNS, EventBridge)
- Part 4: WebSockets and Other Async Patterns
