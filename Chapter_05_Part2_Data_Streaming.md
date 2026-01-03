# Chapter 5: Asynchronous Communication and Messaging Systems
## Part 2: Data Streaming

### Introduction to Data Streaming

```
┌────────────────────────────────────────────────────────────────┐
│              WHAT IS DATA STREAMING?                            │
└────────────────────────────────────────────────────────────────┘

DATA STREAMING = Continuous flow of data processed in real-time

BATCH PROCESSING vs STREAM PROCESSING:

BATCH PROCESSING (Traditional):
├─ Collect data over time (hours, days)
├─ Process all at once
├─ Wait for results
└─ High latency

Timeline:
00:00 - Data collection begins
01:00 - More data...
02:00 - More data...
03:00 - Start processing batch
04:00 - Results available (4 hour delay!)

Example: Daily sales report
├─ Collect all day's transactions
├─ Process at midnight
└─ Report ready next morning

STREAM PROCESSING (Real-time):
├─ Process data as it arrives
├─ Continuous processing
├─ Immediate results
└─ Low latency (milliseconds)

Timeline:
00:00:001 - Event arrives → Process → Result
00:00:002 - Event arrives → Process → Result
00:00:003 - Event arrives → Process → Result
(Continuous, no waiting)

Example: Fraud detection
├─ Transaction happens
├─ Check for fraud immediately
├─ Block if suspicious
└─ All within 100ms

REAL-WORLD ANALOGY #1: News Delivery

BATCH (Newspaper):
├─ Collect stories all day
├─ Print at night
├─ Deliver in morning
└─ News is hours old

STREAM (Twitter/News Apps):
├─ Story breaks → Publish immediately
├─ Readers see instantly
└─ Real-time updates

REAL-WORLD ANALOGY #2: Factory Assembly

BATCH (Traditional):
├─ Build 100 cars
├─ Test all 100 at end
├─ Find issues late
└─ Expensive to fix

STREAM (Modern):
├─ Test each car as built
├─ Catch issues immediately
├─ Fix before next car
└─ Cheaper, faster

CHARACTERISTICS OF STREAMING:

1. UNBOUNDED DATA
   No end to data stream
   Unlike batch (fixed dataset)

2. LOW LATENCY
   Process in milliseconds
   Not hours/days

3. CONTINUOUS PROCESSING
   Always running
   Not start/stop

4. EVENT-DRIVEN
   React to events as they occur
   Not scheduled jobs

5. TIME SENSITIVITY
   Recent data matters most
   Old data less relevant

STREAMING USE CASES:

REAL-TIME ANALYTICS:
├─ Website traffic dashboards
├─ Active user counts
├─ Sales metrics
└─ System monitoring

FRAUD DETECTION:
├─ Credit card transactions
├─ Login attempts
├─ Suspicious patterns
└─ Immediate blocking

IOT/SENSOR DATA:
├─ Temperature sensors
├─ GPS tracking
├─ Smart home devices
└─ Industrial monitoring

RECOMMENDATION ENGINES:
├─ Netflix (what to watch next)
├─ Amazon (product recommendations)
├─ Spotify (music suggestions)
└─ Based on recent activity

OPERATIONAL MONITORING:
├─ Application logs
├─ Error tracking
├─ Performance metrics
└─ Alert systems

SOCIAL MEDIA FEEDS:
├─ Twitter timeline
├─ Facebook feed
├─ Instagram stories
└─ Real-time updates

LOGISTICS TRACKING:
├─ Uber/Lyft driver location
├─ Package delivery tracking
├─ Fleet management
└─ Real-time ETAs
```

### Stream Processing Concepts

```
┌────────────────────────────────────────────────────────────────┐
│              STREAM PROCESSING FUNDAMENTALS                     │
└────────────────────────────────────────────────────────────────┘

KEY CONCEPTS:

1. PRODUCERS (Sources)
   Generate events/data
   
   Examples:
   ├─ Mobile apps (user clicks)
   ├─ Web servers (logs)
   ├─ IoT devices (sensor readings)
   └─ Databases (change data capture)

2. STREAM
   Continuous flow of events
   
   Properties:
   ├─ Ordered sequence
   ├─ Unbounded (no end)
   ├─ Immutable events
   └─ Time-stamped

3. PROCESSORS (Transformers)
   Process/transform events
   
   Operations:
   ├─ Filter (keep certain events)
   ├─ Map (transform events)
   ├─ Aggregate (sum, count, average)
   ├─ Join (combine streams)
   └─ Window (group by time)

4. CONSUMERS (Sinks)
   Destination for processed data
   
   Examples:
   ├─ Databases (store results)
   ├─ Dashboards (visualize)
   ├─ Alert systems (notify)
   └─ Other streams (downstream)

STREAM PROCESSING PIPELINE:

┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│ Producer │──→│  Stream  │──→│Processor │──→│ Consumer │
└──────────┘   └──────────┘   └──────────┘   └──────────┘
 (Generate)    (Transport)    (Transform)    (Store/Act)

Example: E-commerce Click Stream

┌───────────────┐
│ Web App       │ Produces click events
└───────┬───────┘
        ↓
    Click Events Stream
    [{page: "home", time: 10:00:01},
     {page: "product", time: 10:00:05},
     {page: "cart", time: 10:00:10}]
        ↓
┌───────────────┐
│ Processor     │ Count pages per minute
└───────┬───────┘
        ↓
    Aggregated Stream
    [{minute: "10:00", home: 1500, product: 2300, cart: 800}]
        ↓
┌───────────────┐
│ Dashboard     │ Display real-time charts
└───────────────┘

WINDOWING:

Group events by time windows

TUMBLING WINDOW:
Fixed-size, non-overlapping

00:00-00:05 |[events]|
00:05-00:10           |[events]|
00:10-00:15                     |[events]|

Each event in exactly one window

Example: Count clicks per 5 minutes
Window 1 (0-5 min): 1,234 clicks
Window 2 (5-10 min): 1,456 clicks
Window 3 (10-15 min): 1,189 clicks

SLIDING WINDOW:
Fixed-size, overlapping

00:00-00:05 |[events]|
00:01-00:06   |[events]|
00:02-00:07     |[events]|

Event appears in multiple windows

Example: Moving average over last 5 minutes
Every minute, calculate average of last 5 minutes

SESSION WINDOW:
Based on activity gaps

User active |[events]| gap |[events]| gap |[events]|
           Session 1      Session 2      Session 3

New session starts after inactivity timeout

Example: User browsing sessions
├─ User clicks pages: Session active
├─ 30 min no activity: Session ends
└─ Next click: New session

STATEFUL vs STATELESS PROCESSING:

STATELESS:
Each event processed independently
No memory of previous events

Example: Convert temperature Celsius → Fahrenheit
Input: 25°C
Output: 77°F
(No state needed)

STATEFUL:
Maintains state across events
Remembers previous events

Example: Running total of sales
Event 1: $100 → Total: $100
Event 2: $50  → Total: $150
Event 3: $200 → Total: $350
(State: current total)

Example: Count unique users
Event 1: user123 → Count: 1, State: {user123}
Event 2: user456 → Count: 2, State: {user123, user456}
Event 3: user123 → Count: 2, State: {user123, user456} (duplicate)
(State: set of seen users)

EXACTLY-ONCE PROCESSING:

Challenge: Ensure each event processed exactly once
├─ Network failures
├─ Process restarts
├─ Duplicate events
└─ Out-of-order events

Solutions:
├─ Idempotent operations
├─ Deduplication
├─ Transactional processing
└─ Checkpoint/watermarks
```

### AWS Kinesis Overview

```
┌────────────────────────────────────────────────────────────────┐
│              AMAZON KINESIS                                     │
└────────────────────────────────────────────────────────────────┘

KINESIS = AWS managed streaming service

Similar to Kafka but fully managed by AWS
No servers to manage, auto-scaling

KINESIS FAMILY:

1. KINESIS DATA STREAMS
   Core streaming service
   
   Use: Real-time data ingestion and processing
   
   Similar to: Kafka

2. KINESIS DATA FIREHOSE
   Load streams to data stores
   
   Use: ETL, data lakes
   
   Destinations: S3, Redshift, Elasticsearch, Splunk

3. KINESIS DATA ANALYTICS
   SQL queries on streams
   
   Use: Real-time analytics with SQL
   
   Example: SELECT * FROM stream WHERE temperature > 80

4. KINESIS VIDEO STREAMS
   Video streaming and processing
   
   Use: Security cameras, live video processing

KINESIS DATA STREAMS (Focus):

ARCHITECTURE:

┌─────────────────────────────────────────────────┐
│         Kinesis Data Stream                     │
│                                                 │
│  ┌────────┐  ┌────────┐  ┌────────┐           │
│  │Shard 1 │  │Shard 2 │  │Shard 3 │           │
│  │        │  │        │  │        │           │
│  │[data]  │  │[data]  │  │[data]  │           │
│  └────────┘  └────────┘  └────────┘           │
└─────────────────────────────────────────────────┘
      ↑                                  ↓
   Producers                         Consumers
   (Write)                           (Read)

KEY CONCEPTS:

SHARD:
├─ Unit of capacity (like Kafka partition)
├─ 1 MB/sec input, 2 MB/sec output
├─ 1,000 records/sec input
└─ Can add/remove shards (scale)

STREAM:
├─ Collection of shards
├─ Ordered sequence of records
├─ Retention: 24 hours - 365 days
└─ Named (e.g., "click-stream")

RECORD:
├─ Data blob (up to 1 MB)
├─ Partition key (determines shard)
├─ Sequence number (unique ID)
└─ Timestamp (when added)

PRODUCER EXAMPLE:

const AWS = require('aws-sdk');
const kinesis = new AWS.Kinesis();

// Send record to Kinesis
async function sendEvent(event) {
    const params = {
        StreamName: 'user-activity-stream',
        Data: JSON.stringify(event),
        PartitionKey: event.userId // Determines shard
    };
    
    try {
        const result = await kinesis.putRecord(params).promise();
        console.log('Record sent:', result.SequenceNumber);
    } catch (error) {
        console.error('Error:', error);
    }
}

// Send event
await sendEvent({
    userId: 'user123',
    action: 'page_view',
    page: '/products',
    timestamp: Date.now()
});

// Batch send (more efficient)
async function sendBatch(events) {
    const records = events.map(event => ({
        Data: JSON.stringify(event),
        PartitionKey: event.userId
    }));
    
    const params = {
        StreamName: 'user-activity-stream',
        Records: records
    };
    
    await kinesis.putRecords(params).promise();
}

CONSUMER EXAMPLE:

const AWS = require('aws-sdk');
const kinesis = new AWS.Kinesis();

async function processStream() {
    // Get shard iterator
    const iteratorParams = {
        StreamName: 'user-activity-stream',
        ShardId: 'shardId-000000000000',
        ShardIteratorType: 'LATEST' // Or TRIM_HORIZON for beginning
    };
    
    const iteratorResponse = await kinesis.getShardIterator(iteratorParams).promise();
    let shardIterator = iteratorResponse.ShardIterator;
    
    // Continuously read records
    while (true) {
        const params = {
            ShardIterator: shardIterator,
            Limit: 100
        };
        
        const data = await kinesis.getRecords(params).promise();
        
        // Process records
        for (const record of data.Records) {
            const event = JSON.parse(record.Data.toString());
            console.log('Processing:', event);
            await processEvent(event);
        }
        
        // Update iterator for next batch
        shardIterator = data.NextShardIterator;
        
        // No records? Wait before next poll
        if (data.Records.length === 0) {
            await sleep(1000);
        }
    }
}

async function processEvent(event) {
    // Business logic
    console.log(`User ${event.userId} viewed ${event.page}`);
}

KINESIS CLIENT LIBRARY (KCL):

Easier consumer management with automatic:
├─ Shard discovery
├─ Load balancing across consumers
├─ Checkpointing
└─ Failover

const { KinesisClient } = require('@aws-sdk/client-kinesis');
const { Consumer } = require('@aws-sdk/kinesis-client-node');

const consumer = new Consumer({
    streamName: 'user-activity-stream',
    region: 'us-east-1',
    shardId: 'shardId-000000000000',
    checkpointIntervalMillis: 60000
});

consumer.on('data', (record) => {
    const event = JSON.parse(record.data.toString());
    console.log('Received:', event);
});

consumer.on('error', (err) => {
    console.error('Error:', err);
});

consumer.run();

KINESIS DATA FIREHOSE (ETL):

Automatically deliver stream data to destinations

const AWS = require('aws-sdk');
const firehose = new AWS.Firehose();

// Create delivery stream
await firehose.createDeliveryStream({
    DeliveryStreamName: 'user-activity-to-s3',
    S3DestinationConfiguration: {
        BucketARN: 'arn:aws:s3:::my-data-lake',
        Prefix: 'user-activity/',
        BufferingHints: {
            SizeInMBs: 5,
            IntervalInSeconds: 300 // 5 minutes
        },
        CompressionFormat: 'GZIP'
    }
}).promise();

// Send records (automatically batched and delivered to S3)
await firehose.putRecord({
    DeliveryStreamName: 'user-activity-to-s3',
    Record: {
        Data: JSON.stringify(event)
    }
}).promise();

KINESIS PRICING:

DATA STREAMS:
├─ Shard Hour: $0.015/hour
├─ PUT Payload Unit: $0.014 per 1M units
├─ Extended Retention: $0.023 per shard-hour
└─ Enhanced Fan-Out: $0.015 per consumer-shard-hour

Example:
3 shards × 24 hours × 30 days = 2,160 shard-hours
2,160 × $0.015 = $32.40/month

10M PUT requests:
10 × $0.014 = $0.14

Total: ~$33/month

DATA FIREHOSE:
├─ Data Ingested: $0.029 per GB
├─ Format Conversion: $0.018 per GB
└─ No shard management!

Example:
100 GB/day × 30 days = 3,000 GB
3,000 × $0.029 = $87/month
```

### Kafka vs Kinesis Comparison

```
┌────────────────────────────────────────────────────────────────┐
│         APACHE KAFKA vs AWS KINESIS                             │
└────────────────────────────────────────────────────────────────┘

DETAILED COMPARISON:

┌──────────────────┬─────────────────┬─────────────────┐
│    FEATURE       │     KAFKA       │    KINESIS      │
├──────────────────┼─────────────────┼─────────────────┤
│ Management       │ Self-managed    │ Fully managed   │
│                  │ (EC2/k8s)       │ (serverless)    │
├──────────────────┼─────────────────┼─────────────────┤
│ Setup Time       │ Hours/Days      │ Minutes         │
├──────────────────┼─────────────────┼─────────────────┤
│ Scaling          │ Manual          │ Auto/Manual     │
│                  │ (add brokers)   │ (add shards)    │
├──────────────────┼─────────────────┼─────────────────┤
│ Throughput       │ Very High       │ High            │
│ (per unit)       │ Unlimited       │ 1MB/s per shard │
├──────────────────┼─────────────────┼─────────────────┤
│ Latency          │ Single-digit ms │ Sub-second      │
├──────────────────┼─────────────────┼─────────────────┤
│ Retention        │ Forever         │ 24h - 365 days  │
│                  │ (configurable)  │                 │
├──────────────────┼─────────────────┼─────────────────┤
│ Message Size     │ 1 MB default    │ 1 MB max        │
│                  │ (configurable)  │                 │
├──────────────────┼─────────────────┼─────────────────┤
│ Ordering         │ Per partition   │ Per shard       │
├──────────────────┼─────────────────┼─────────────────┤
│ Replication      │ Multi-replica   │ 3 AZs           │
│                  │ (configurable)  │ (automatic)     │
├──────────────────┼─────────────────┼─────────────────┤
│ Consumer Groups  │ Yes (native)    │ Via KCL         │
├──────────────────┼─────────────────┼─────────────────┤
│ Replay           │ Yes             │ Yes             │
├──────────────────┼─────────────────┼─────────────────┤
│ Ecosystem        │ Large           │ AWS-centric     │
│                  │ (open source)   │                 │
├──────────────────┼─────────────────┼─────────────────┤
│ Multi-Cloud      │ Yes             │ AWS only        │
├──────────────────┼─────────────────┼─────────────────┤
│ Operational      │ High            │ Low             │
│ Overhead         │ (manage cluster)│ (managed)       │
├──────────────────┼─────────────────┼─────────────────┤
│ Cost Model       │ Infrastructure  │ Pay-per-use     │
│                  │ (EC2, storage)  │ (shards, data)  │
└──────────────────┴─────────────────┴─────────────────┘

DETAILED ANALYSIS:

1. MANAGEMENT & OPERATIONS

KAFKA:
├─ Install and configure cluster
├─ Manage ZooKeeper (or KRaft)
├─ Monitor brokers
├─ Handle failures
├─ Apply patches/updates
├─ Capacity planning
└─ Requires DevOps expertise

Example Setup:
- Provision EC2 instances
- Install Kafka
- Configure brokers
- Set up monitoring (Prometheus, Grafana)
- Configure backups
- Set up alerts
Time: Days to weeks

KINESIS:
├─ Create stream via console/API
├─ AWS handles infrastructure
├─ Automatic scaling
├─ Built-in monitoring (CloudWatch)
├─ No patching needed
└─ Minimal operations

Example Setup:
aws kinesis create-stream \
  --stream-name my-stream \
  --shard-count 3

Time: Seconds

VERDICT: Kinesis wins for ease of management

2. PERFORMANCE & THROUGHPUT

KAFKA:
├─ Extremely high throughput
├─ Millions of messages/second
├─ Low latency (< 10ms)
├─ Horizontal scaling (add brokers)
├─ No limits per partition
└─ Optimized for performance

Benchmarks:
- 2 million writes/second (single broker)
- Sub-millisecond latency
- Can handle petabytes

KINESIS:
├─ 1 MB/s per shard (input)
├─ 2 MB/s per shard (output)
├─ 1,000 records/s per shard
├─ Need more shards for higher throughput
├─ Typically sub-second latency
└─ Good for most use cases

Benchmarks:
- 200,000 writes/second (100 shards)
- ~100-200ms latency

VERDICT: Kafka wins for extreme throughput

3. COST COMPARISON

KAFKA (Self-managed on AWS):

Small Cluster:
- 3 × m5.large EC2 ($0.096/hour each)
- 3 × 500 GB EBS ($0.10/GB-month)
- Data transfer
Monthly Cost:
EC2: 3 × $0.096 × 24 × 30 = $207
EBS: 3 × 500 × $0.10 = $150
Total: ~$400/month

Medium Cluster:
- 10 × m5.xlarge
- 10 × 2 TB EBS
Monthly Cost: ~$2,500/month

KINESIS:

Small Usage:
- 3 shards × 24 × 30 = 2,160 shard-hours
- 2,160 × $0.015 = $32.40
- 10M PUT requests: $0.14
Total: ~$33/month

Medium Usage:
- 50 shards
- 50 × 24 × 30 = 36,000 shard-hours
- 36,000 × $0.015 = $540
- 100M PUT requests: $1.40
Total: ~$550/month

COST ANALYSIS:

Low Throughput: Kinesis cheaper
Medium Throughput: Similar cost
High Throughput: Kafka cheaper (economies of scale)

KAFKA MANAGED (Confluent Cloud / Amazon MSK):

Amazon MSK:
- t3.small: $0.13/hour (broker)
- 3 brokers: ~$280/month
- Storage: $0.10/GB-month

Eliminates operational overhead
More expensive than self-managed
Cheaper than dedicated DevOps team

4. USE CASE SUITABILITY

CHOOSE KAFKA WHEN:

✓ Need maximum throughput (millions msg/sec)
✓ Sub-millisecond latency required
✓ Long retention (months, years, forever)
✓ Complex stream processing (Kafka Streams)
✓ Multi-cloud or on-premises deployment
✓ Large ecosystem/integrations needed
✓ Have Kafka expertise in team
✓ Already using Kafka elsewhere

Examples:
├─ LinkedIn activity streams (7 trillion msgs/day)
├─ Netflix monitoring and analytics
├─ Uber trip processing
└─ Large-scale event sourcing

CHOOSE KINESIS WHEN:

✓ Want fully managed service
✓ AWS-native architecture
✓ Quick setup needed
✓ Don't want operational overhead
✓ Moderate throughput requirements
✓ Integration with AWS services (Lambda, S3, etc.)
✓ Small team, no Kafka expertise
✓ Variable traffic (auto-scaling)

Examples:
├─ Click stream analytics
├─ Log aggregation
├─ IoT data collection
├─ Real-time dashboards
└─ Data lake ingestion (via Firehose)

5. INTEGRATION & ECOSYSTEM

KAFKA:
├─ Kafka Connect (300+ connectors)
├─ Kafka Streams (stream processing)
├─ ksqlDB (SQL on streams)
├─ Schema Registry
├─ Many open-source tools
└─ Language support: Java, Python, Node.js, Go, etc.

KINESIS:
├─ Native AWS integration
├─ Lambda (serverless processing)
├─ Kinesis Analytics (SQL)
├─ Kinesis Firehose (ETL)
├─ CloudWatch (monitoring)
└─ SDK support: All AWS SDK languages

6. MIGRATION PATH

KAFKA → KINESIS:
├─ Kinesis Connector for Kafka
├─ Mirror Maker (replication)
├─ Application rewrite (different APIs)
└─ Moderate effort

KINESIS → KAFKA:
├─ Custom connectors
├─ Application rewrite
└─ More effort (less tooling)

HYBRID APPROACH:
├─ Use both for different workloads
├─ Kafka for core streaming
├─ Kinesis for AWS-specific tasks
└─ Bridge between them if needed

DECISION TREE:

AWS-only architecture?
├─ YES → Kinesis
└─ NO ↓

Need > 10 GB/sec throughput?
├─ YES → Kafka
└─ NO ↓

Have Kafka expertise?
├─ YES → Kafka (or MSK)
└─ NO ↓

Want zero operational overhead?
├─ YES → Kinesis
└─ NO ↓

Need long retention (> 1 year)?
├─ YES → Kafka
└─ NO → Either works, choose based on team preference
```

### Real-World Architecture Example

```
┌────────────────────────────────────────────────────────────────┐
│         E-COMMERCE REAL-TIME ANALYTICS                          │
└────────────────────────────────────────────────────────────────┘

ARCHITECTURE WITH KINESIS:

                    ┌──────────────┐
                    │  Web App     │
                    │  Mobile App  │
                    └──────┬───────┘
                           ↓
                    ┌──────────────┐
                    │ API Gateway  │
                    │   + Lambda   │
                    └──────┬───────┘
                           ↓
        ┌──────────────────┴──────────────────┐
        ↓                  ↓                   ↓
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│Kinesis Stream │ │Kinesis Stream │ │Kinesis Stream │
│ "click-events"│ │   "orders"    │ │  "payments"   │
└───────┬───────┘ └───────┬───────┘ └───────┬───────┘
        │                  │                  │
        └──────────────────┴──────────────────┘
                           ↓
        ┌──────────────────┴──────────────────┐
        ↓                  ↓                   ↓
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│Lambda         │ │Kinesis        │ │Lambda         │
│Real-time      │ │Analytics      │ │Fraud          │
│Metrics        │ │SQL            │ │Detection      │
└───────┬───────┘ └───────┬───────┘ └───────┬───────┘
        ↓                  ↓                  ↓
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│DynamoDB       │ │Dashboard      │ │SNS            │
│(hot data)     │ │(Grafana)      │ │(alerts)       │
└───────────────┘ └───────────────┘ └───────────────┘
        ↓
┌───────────────┐
│Firehose       │
│  ↓            │
│  S3           │ Long-term storage
│  (data lake)  │
└───────────────┘

IMPLEMENTATION:

// Producer (API Gateway + Lambda)
const AWS = require('aws-sdk');
const kinesis = new AWS.Kinesis();

exports.handler = async (event) => {
    const clickEvent = JSON.parse(event.body);
    
    // Enrich event
    const enrichedEvent = {
        ...clickEvent,
        timestamp: Date.now(),
        ip: event.requestContext.identity.sourceIp,
        userAgent: event.requestContext.identity.userAgent
    };
    
    // Send to Kinesis
    await kinesis.putRecord({
        StreamName: 'click-events',
        Data: JSON.stringify(enrichedEvent),
        PartitionKey: clickEvent.userId
    }).promise();
    
    return { statusCode: 200 };
};

// Consumer (Lambda - Real-time Metrics)
exports.handler = async (event) => {
    const dynamodb = new AWS.DynamoDB.DocumentClient();
    
    for (const record of event.Records) {
        const data = JSON.parse(
            Buffer.from(record.kinesis.data, 'base64').toString()
        );
        
        // Update real-time counter
        await dynamodb.update({
            TableName: 'Metrics',
            Key: { metricId: `page_views_${data.page}` },
            UpdateExpression: 'ADD #count :inc',
            ExpressionAttributeNames: { '#count': 'count' },
            ExpressionAttributeValues: { ':inc': 1 }
        }).promise();
    }
};

// Kinesis Analytics SQL
CREATE OR REPLACE STREAM "DESTINATION_SQL_STREAM" (
    page VARCHAR(64),
    page_views INTEGER
);

CREATE OR REPLACE PUMP "STREAM_PUMP" AS
INSERT INTO "DESTINATION_SQL_STREAM"
SELECT STREAM
    page,
    COUNT(*) as page_views
FROM "SOURCE_SQL_STREAM_001"
GROUP BY
    page,
    FLOOR(("SOURCE_SQL_STREAM_001".ROWTIME - TIMESTAMP '1970-01-01 00:00:00') SECOND / 60 TO SECOND);

BENEFITS:
✓ Real-time insights (< 1 second)
✓ Scalable (auto-scales with traffic)
✓ Cost-effective for this use case
✓ Easy AWS integration
✓ No infrastructure management
```

---

## Part 2 Summary

You've learned about data streaming and compared AWS Kinesis with Apache Kafka:

**Key Takeaways:**

✅ **Stream Processing** handles unbounded data in real-time vs batch processing  
✅ **Windowing** (tumbling, sliding, session) groups events for aggregation  
✅ **Stateful processing** maintains state across events for complex operations  
✅ **AWS Kinesis** is fully managed streaming service with auto-scaling  
✅ **Kinesis Data Firehose** automates ETL to S3, Redshift, Elasticsearch  
✅ **Kafka vs Kinesis**: Kafka for extreme throughput, Kinesis for ease of use  
✅ **Cost**: Kinesis cheaper at low scale, Kafka cheaper at high scale  
✅ **Choose Kinesis** for AWS-native, low-ops, moderate throughput needs  
✅ **Choose Kafka** for maximum throughput, multi-cloud, long retention

**Next in Chapter 5:**
- Part 3: AWS Messaging Services (SQS, SNS, EventBridge)
- Part 4: WebSockets and Other Async Patterns
