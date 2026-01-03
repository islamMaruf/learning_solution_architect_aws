# Chapter 5: Asynchronous Communication and Messaging Systems
## Part 3: AWS Messaging Services

### Introduction to AWS Messaging

```
┌────────────────────────────────────────────────────────────────┐
│              AWS MESSAGING SERVICES                             │
└────────────────────────────────────────────────────────────────┘

AWS offers multiple managed messaging services:

1. AMAZON SQS (Simple Queue Service)
   Message queue for decoupling applications
   
2. AMAZON SNS (Simple Notification Service)
   Pub/sub messaging and notifications
   
3. AMAZON EVENTBRIDGE
   Event bus for application integration

WHEN TO USE EACH:

SQS:
├─ Point-to-point messaging
├─ Work queues
├─ Job processing
├─ Decoupling microservices
└─ Buffering requests

SNS:
├─ Fan-out to multiple subscribers
├─ Mobile push notifications
├─ Email/SMS alerts
├─ Pub/sub patterns
└─ Broadcasting events

EVENTBRIDGE:
├─ Event-driven architectures
├─ SaaS integration (Stripe, Shopify, etc.)
├─ Schedule-based events (cron)
├─ Event routing and filtering
└─ Cross-account events

COMPARISON OVERVIEW:

┌──────────────┬──────────────┬──────────────┬──────────────┐
│   FEATURE    │     SQS      │     SNS      │  EVENTBRIDGE │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Pattern      │ Queue        │ Pub/Sub      │ Event Bus    │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Consumers    │ One          │ Multiple     │ Multiple     │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Pull/Push    │ Pull         │ Push         │ Push         │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Ordering     │ FIFO queue   │ No           │ No           │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Filtering    │ No           │ Limited      │ Advanced     │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Retention    │ 14 days      │ Immediate    │ 24 hours     │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Message Size │ 256 KB       │ 256 KB       │ 256 KB       │
└──────────────┴──────────────┴──────────────┴──────────────┘

ARCHITECTURAL PATTERN:

Simple Workflow:
Producer → SQS → Consumer

Fan-out Workflow:
Producer → SNS → Multiple Consumers

Event-Driven Workflow:
Event Source → EventBridge → Multiple Targets (with filtering)

Combined Pattern:
Producer → SNS → [SQS Queue 1, SQS Queue 2, Lambda]
                  ↓
                  Consumer 1 pulls from Queue 1
                  Consumer 2 pulls from Queue 2
                  Lambda processes immediately
```

### Amazon SQS (Simple Queue Service)

```
┌────────────────────────────────────────────────────────────────┐
│              AMAZON SQS                                         │
└────────────────────────────────────────────────────────────────┘

SQS = Fully managed message queue service

WHAT IS A MESSAGE QUEUE?

Queue: FIFO (First In, First Out) or Standard

┌──────────┐     ┌─────────────────────┐     ┌──────────┐
│ Producer │────→│  Queue              │────→│ Consumer │
└──────────┘     │  [Msg1]             │     └──────────┘
                 │  [Msg2]             │
                 │  [Msg3]             │
                 └─────────────────────┘

REAL-WORLD ANALOGY:

Restaurant Order System:
├─ Customer orders food (Producer)
├─ Orders go into queue
├─ Kitchen processes in order (Consumer)
├─ If kitchen busy, orders wait
└─ No orders lost

Benefits:
✓ Customers don't wait for kitchen
✓ Kitchen works at its own pace
✓ System handles rush hours
✓ No orders dropped

TWO TYPES OF QUEUES:

1. STANDARD QUEUE
   
   Characteristics:
   ├─ Unlimited throughput
   ├─ At-least-once delivery
   ├─ Best-effort ordering (not guaranteed)
   └─ Possible duplicates
   
   Use when:
   ✓ Need maximum throughput
   ✓ Order doesn't matter
   ✓ Can handle duplicates
   
   Example: Image processing
   - Resize 1000 images
   - Order doesn't matter
   - OK if image processed twice (idempotent)

2. FIFO QUEUE
   
   Characteristics:
   ├─ Up to 3,000 msg/sec (with batching: 30,000)
   ├─ Exactly-once delivery
   ├─ Strict ordering (FIFO)
   └─ No duplicates
   
   Use when:
   ✓ Order matters
   ✓ No duplicates allowed
   ✓ Moderate throughput
   
   Example: Bank transactions
   - Deposit $100
   - Withdraw $50
   - Order matters!
   - Can't process twice

KEY CONCEPTS:

MESSAGE:
├─ Body (payload, up to 256 KB)
├─ Attributes (metadata)
├─ Message ID (unique)
└─ Receipt handle (for deletion)

VISIBILITY TIMEOUT:
When consumer receives message:
├─ Message hidden from other consumers
├─ Consumer processes message
├─ Consumer deletes message (success)
├─ OR timeout expires → message visible again
└─ Prevents duplicate processing

Example:
Message received → 30 sec visibility timeout
Consumer processing takes 20 sec → Delete message ✓
Consumer crashes at 25 sec → Message reappears at 30 sec ✓

DEAD LETTER QUEUE (DLQ):
Failed messages go here after max retries

Main Queue → Consumer fails 3 times → DLQ
└─ Analyze failed messages
└─ Fix issues
└─ Reprocess manually

LONG POLLING:
Instead of constantly checking queue:
├─ Wait up to 20 seconds for messages
├─ Reduces empty responses
├─ Saves money
└─ Reduces latency

CREATING AND USING SQS:

// Create queue
const AWS = require('aws-sdk');
const sqs = new AWS.SQS();

async function createQueue() {
    const params = {
        QueueName: 'image-processing-queue',
        Attributes: {
            'VisibilityTimeout': '30',        // 30 seconds
            'MessageRetentionPeriod': '86400', // 1 day
            'ReceiveMessageWaitTimeSeconds': '20' // Long polling
        }
    };
    
    const result = await sqs.createQueue(params).promise();
    console.log('Queue URL:', result.QueueUrl);
    return result.QueueUrl;
}

// Create FIFO queue
async function createFifoQueue() {
    const params = {
        QueueName: 'transactions.fifo', // Must end with .fifo
        Attributes: {
            'FifoQueue': 'true',
            'ContentBasedDeduplication': 'true', // Auto dedup
            'VisibilityTimeout': '30'
        }
    };
    
    const result = await sqs.createQueue(params).promise();
    return result.QueueUrl;
}

SENDING MESSAGES:

// Send single message (Standard queue)
async function sendMessage(queueUrl, message) {
    const params = {
        QueueUrl: queueUrl,
        MessageBody: JSON.stringify(message),
        MessageAttributes: {
            'Priority': {
                DataType: 'String',
                StringValue: 'High'
            },
            'Timestamp': {
                DataType: 'Number',
                StringValue: Date.now().toString()
            }
        }
    };
    
    const result = await sqs.sendMessage(params).promise();
    console.log('Message sent:', result.MessageId);
}

// Usage
await sendMessage(queueUrl, {
    userId: 'user123',
    imageUrl: 'https://example.com/image.jpg',
    operations: ['resize', 'compress', 'watermark']
});

// Send batch (more efficient)
async function sendBatch(queueUrl, messages) {
    const entries = messages.map((msg, index) => ({
        Id: `msg_${index}`,
        MessageBody: JSON.stringify(msg)
    }));
    
    const params = {
        QueueUrl: queueUrl,
        Entries: entries
    };
    
    const result = await sqs.sendMessageBatch(params).promise();
    console.log(`Sent ${result.Successful.length} messages`);
    
    if (result.Failed.length > 0) {
        console.error('Failed messages:', result.Failed);
    }
}

// Send FIFO message (with deduplication and grouping)
async function sendFifoMessage(queueUrl, message, userId) {
    const params = {
        QueueUrl: queueUrl,
        MessageBody: JSON.stringify(message),
        MessageGroupId: userId,  // Same group = ordered
        MessageDeduplicationId: `${userId}_${Date.now()}` // Unique
    };
    
    await sqs.sendMessage(params).promise();
}

RECEIVING MESSAGES:

// Basic receive
async function receiveMessages(queueUrl) {
    const params = {
        QueueUrl: queueUrl,
        MaxNumberOfMessages: 10, // Max 10 per request
        WaitTimeSeconds: 20,      // Long polling
        MessageAttributeNames: ['All']
    };
    
    const result = await sqs.receiveMessage(params).promise();
    
    if (result.Messages) {
        for (const message of result.Messages) {
            console.log('Received:', message.Body);
            
            // Process message
            await processMessage(JSON.parse(message.Body));
            
            // Delete message (important!)
            await sqs.deleteMessage({
                QueueUrl: queueUrl,
                ReceiptHandle: message.ReceiptHandle
            }).promise();
        }
    }
}

// Consumer worker (continuous polling)
async function startWorker(queueUrl) {
    console.log('Worker started, polling queue...');
    
    while (true) {
        try {
            const params = {
                QueueUrl: queueUrl,
                MaxNumberOfMessages: 10,
                WaitTimeSeconds: 20,
                MessageAttributeNames: ['All']
            };
            
            const result = await sqs.receiveMessage(params).promise();
            
            if (result.Messages && result.Messages.length > 0) {
                console.log(`Processing ${result.Messages.length} messages`);
                
                // Process messages in parallel
                await Promise.all(result.Messages.map(async (message) => {
                    try {
                        const body = JSON.parse(message.Body);
                        await processMessage(body);
                        
                        // Success - delete message
                        await sqs.deleteMessage({
                            QueueUrl: queueUrl,
                            ReceiptHandle: message.ReceiptHandle
                        }).promise();
                        
                        console.log('Message processed:', message.MessageId);
                    } catch (error) {
                        console.error('Error processing message:', error);
                        // Message will reappear after visibility timeout
                    }
                }));
            } else {
                console.log('No messages, continuing polling...');
            }
        } catch (error) {
            console.error('Polling error:', error);
            await sleep(5000); // Wait before retry
        }
    }
}

async function processMessage(message) {
    // Business logic
    console.log('Processing image:', message.imageUrl);
    
    // Simulate processing
    await sleep(2000);
}

function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

VISIBILITY TIMEOUT EXTENSION:

// If processing takes longer than visibility timeout
async function processLongMessage(queueUrl, message) {
    let processing = true;
    
    // Extend visibility timeout every 20 seconds
    const extender = setInterval(async () => {
        if (processing) {
            await sqs.changeMessageVisibility({
                QueueUrl: queueUrl,
                ReceiptHandle: message.ReceiptHandle,
                VisibilityTimeout: 30 // Add 30 more seconds
            }).promise();
            console.log('Extended visibility timeout');
        }
    }, 20000);
    
    try {
        // Long processing
        await doLongOperation(message);
        
        // Success - delete
        await sqs.deleteMessage({
            QueueUrl: queueUrl,
            ReceiptHandle: message.ReceiptHandle
        }).promise();
    } finally {
        processing = false;
        clearInterval(extender);
    }
}

DEAD LETTER QUEUE SETUP:

// Create DLQ
const dlqResult = await sqs.createQueue({
    QueueName: 'image-processing-dlq'
}).promise();

const dlqUrl = dlqResult.QueueUrl;

// Get DLQ ARN
const dlqAttrs = await sqs.getQueueAttributes({
    QueueUrl: dlqUrl,
    AttributeNames: ['QueueArn']
}).promise();

const dlqArn = dlqAttrs.Attributes.QueueArn;

// Configure main queue with DLQ
await sqs.setQueueAttributes({
    QueueUrl: queueUrl,
    Attributes: {
        'RedrivePolicy': JSON.stringify({
            deadLetterTargetArn: dlqArn,
            maxReceiveCount: 3 // After 3 failures → DLQ
        })
    }
}).promise();

// Process DLQ messages (analyze failures)
async function processDLQ(dlqUrl) {
    const result = await sqs.receiveMessage({
        QueueUrl: dlqUrl,
        MaxNumberOfMessages: 10
    }).promise();
    
    if (result.Messages) {
        for (const message of result.Messages) {
            console.log('Failed message:', message.Body);
            // Analyze why it failed
            // Fix issue
            // Optionally reprocess
        }
    }
}

SQS PRICING:

REQUEST PRICING:
├─ Standard: $0.40 per 1M requests
└─ FIFO: $0.50 per 1M requests

64 KB chunks count as 1 request
Larger messages = multiple requests

Example:
- 10M requests/month (Standard)
- 10 × $0.40 = $4.00/month

DATA TRANSFER:
├─ Within same region: FREE
├─ Cross-region: $0.01 per GB
└─ Internet: Standard data transfer rates

COST OPTIMIZATION:
✓ Use batch operations (10 messages = 1 request)
✓ Long polling (reduces empty requests)
✓ Delete messages after processing
✓ Set appropriate retention (default 4 days, max 14)
```

### Amazon SNS (Simple Notification Service)

```
┌────────────────────────────────────────────────────────────────┐
│              AMAZON SNS                                         │
└────────────────────────────────────────────────────────────────┘

SNS = Pub/Sub messaging and notifications

WHAT IS PUB/SUB?

Publisher publishes once → Multiple subscribers receive

┌───────────┐
│ Publisher │
└─────┬─────┘
      ↓
┌─────────────────┐
│   SNS Topic     │
└─────┬───────────┘
      ├──────┬──────┐
      ↓      ↓      ↓
┌─────────┐ ┌─────────┐ ┌─────────┐
│  Sub 1  │ │  Sub 2  │ │  Sub 3  │
│ (Email) │ │  (SMS)  │ │(Lambda) │
└─────────┘ └─────────┘ └─────────┘

REAL-WORLD ANALOGY:

YouTube Channel:
├─ Creator publishes video (Publisher)
├─ Subscribers get notification (Topic)
├─ Each subscriber notified (Email, mobile app, etc.)
└─ One publish → Many receive

Newsletter:
├─ Author writes article (Publisher)
├─ Email list (Topic)
├─ All subscribers receive (Email)
└─ New subscriber? Automatically gets future articles

KEY CONCEPTS:

TOPIC:
Communication channel
Publishers send to topic
Subscribers receive from topic

SUBSCRIPTION:
Connection between topic and endpoint

Supported Endpoints:
├─ HTTP/HTTPS (webhooks)
├─ Email
├─ Email-JSON
├─ SMS
├─ SQS queue
├─ Lambda function
├─ Mobile push (iOS, Android)
└─ Kinesis Data Firehose

MESSAGE FILTERING:
Subscribers can filter which messages they receive

FANOUT PATTERN:
One message → Multiple queues (via SNS + SQS)

CREATING AND USING SNS:

const AWS = require('aws-sdk');
const sns = new AWS.SNS();

// Create topic
async function createTopic() {
    const params = {
        Name: 'order-events',
        Attributes: {
            'DisplayName': 'Order Events',
            'DeliveryPolicy': JSON.stringify({
                'http': {
                    'defaultHealthyRetryPolicy': {
                        'minDelayTarget': 1,
                        'maxDelayTarget': 60,
                        'numRetries': 10
                    }
                }
            })
        }
    };
    
    const result = await sns.createTopic(params).promise();
    console.log('Topic ARN:', result.TopicArn);
    return result.TopicArn;
}

// Subscribe email
async function subscribeEmail(topicArn, email) {
    const params = {
        Protocol: 'email',
        TopicArn: topicArn,
        Endpoint: email
    };
    
    const result = await sns.subscribe(params).promise();
    console.log('Subscription ARN:', result.SubscriptionArn);
    console.log('Check email for confirmation!');
}

// Subscribe Lambda
async function subscribeLambda(topicArn, lambdaArn) {
    const params = {
        Protocol: 'lambda',
        TopicArn: topicArn,
        Endpoint: lambdaArn
    };
    
    await sns.subscribe(params).promise();
    
    // Grant SNS permission to invoke Lambda
    const lambda = new AWS.Lambda();
    await lambda.addPermission({
        FunctionName: lambdaArn,
        StatementId: 'AllowSNSInvoke',
        Action: 'lambda:InvokeFunction',
        Principal: 'sns.amazonaws.com',
        SourceArn: topicArn
    }).promise();
}

// Subscribe SQS queue
async function subscribeSQS(topicArn, queueUrl) {
    const sqs = new AWS.SQS();
    
    // Get queue ARN
    const queueAttrs = await sqs.getQueueAttributes({
        QueueUrl: queueUrl,
        AttributeNames: ['QueueArn']
    }).promise();
    
    const queueArn = queueAttrs.Attributes.QueueArn;
    
    // Subscribe
    await sns.subscribe({
        Protocol: 'sqs',
        TopicArn: topicArn,
        Endpoint: queueArn
    }).promise();
    
    // Update queue policy to allow SNS
    await sqs.setQueueAttributes({
        QueueUrl: queueUrl,
        Attributes: {
            'Policy': JSON.stringify({
                Version: '2012-10-17',
                Statement: [{
                    Effect: 'Allow',
                    Principal: { Service: 'sns.amazonaws.com' },
                    Action: 'sqs:SendMessage',
                    Resource: queueArn,
                    Condition: {
                        ArnEquals: {
                            'aws:SourceArn': topicArn
                        }
                    }
                }]
            })
        }
    }).promise();
}

PUBLISHING MESSAGES:

// Simple publish
async function publishMessage(topicArn, message) {
    const params = {
        TopicArn: topicArn,
        Message: JSON.stringify(message),
        Subject: 'New Order Created'
    };
    
    const result = await sns.publish(params).promise();
    console.log('Message published:', result.MessageId);
}

// Usage
await publishMessage(topicArn, {
    orderId: 'ORD-12345',
    userId: 'user123',
    amount: 99.99,
    status: 'created',
    timestamp: Date.now()
});

// Publish with attributes (for filtering)
async function publishWithAttributes(topicArn, message) {
    const params = {
        TopicArn: topicArn,
        Message: JSON.stringify(message),
        MessageAttributes: {
            'event_type': {
                DataType: 'String',
                StringValue: 'order_created'
            },
            'amount': {
                DataType: 'Number',
                StringValue: message.amount.toString()
            },
            'priority': {
                DataType: 'String',
                StringValue: message.amount > 100 ? 'high' : 'normal'
            }
        }
    };
    
    await sns.publish(params).promise();
}

// Different message for different protocols
async function publishCustomMessages(topicArn, order) {
    const params = {
        TopicArn: topicArn,
        MessageStructure: 'json',
        Message: JSON.stringify({
            // Default message
            default: `Order ${order.orderId} created`,
            
            // Email format
            email: `
                New Order Created
                
                Order ID: ${order.orderId}
                Amount: $${order.amount}
                Customer: ${order.userId}
            `,
            
            // SMS format (short)
            sms: `Order ${order.orderId}: $${order.amount}`,
            
            // SQS/Lambda format (full data)
            sqs: JSON.stringify(order),
            lambda: JSON.stringify(order),
            
            // HTTP format
            http: JSON.stringify({
                event: 'order_created',
                data: order
            })
        })
    };
    
    await sns.publish(params).promise();
}

MESSAGE FILTERING:

// Create subscription with filter policy
async function subscribeWithFilter(topicArn, queueArn) {
    const params = {
        Protocol: 'sqs',
        TopicArn: topicArn,
        Endpoint: queueArn,
        Attributes: {
            'FilterPolicy': JSON.stringify({
                // Only high-value orders
                'amount': [{ 'numeric': ['>', 100] }],
                // Only certain event types
                'event_type': ['order_created', 'order_completed']
            })
        }
    };
    
    await sns.subscribe(params).promise();
}

// Another subscriber with different filter
async function subscribeHighPriority(topicArn, lambdaArn) {
    const params = {
        Protocol: 'lambda',
        TopicArn: topicArn,
        Endpoint: lambdaArn,
        Attributes: {
            'FilterPolicy': JSON.stringify({
                'priority': ['high']
            })
        }
    };
    
    await sns.subscribe(params).promise();
}

FANOUT PATTERN (SNS + SQS):

Architecture:
Order Service → SNS Topic → [Queue 1, Queue 2, Queue 3]
                             ↓        ↓        ↓
                         Inventory  Email   Analytics
                         Service    Service  Service

// Setup fanout
async function setupFanout() {
    // Create topic
    const topicResult = await sns.createTopic({
        Name: 'order-events'
    }).promise();
    const topicArn = topicResult.TopicArn;
    
    // Create queues
    const sqs = new AWS.SQS();
    
    const queues = [
        'inventory-queue',
        'email-queue',
        'analytics-queue'
    ];
    
    for (const queueName of queues) {
        // Create queue
        const queueResult = await sqs.createQueue({
            QueueName: queueName
        }).promise();
        
        const queueUrl = queueResult.QueueUrl;
        
        // Subscribe queue to topic
        await subscribeSQS(topicArn, queueUrl);
    }
    
    console.log('Fanout setup complete');
}

// Publisher
async function publishOrder(topicArn, order) {
    await sns.publish({
        TopicArn: topicArn,
        Message: JSON.stringify(order)
    }).promise();
    
    // One publish → All 3 queues receive
}

// Each service processes independently
async function inventoryWorker(queueUrl) {
    // Polls inventory-queue
    // Updates inventory
}

async function emailWorker(queueUrl) {
    // Polls email-queue
    // Sends confirmation email
}

async function analyticsWorker(queueUrl) {
    // Polls analytics-queue
    // Updates metrics
}

MOBILE PUSH NOTIFICATIONS:

// Create platform application (iOS)
async function createIOSApp() {
    const params = {
        Name: 'MyApp-iOS',
        Platform: 'APNS', // Apple Push Notification Service
        Attributes: {
            'PlatformCredential': 'APNS_PRIVATE_KEY',
            'PlatformPrincipal': 'APNS_CERTIFICATE'
        }
    };
    
    const result = await sns.createPlatformApplication(params).promise();
    return result.PlatformApplicationArn;
}

// Register device
async function registerDevice(appArn, deviceToken) {
    const params = {
        PlatformApplicationArn: appArn,
        Token: deviceToken // From mobile app
    };
    
    const result = await sns.createPlatformEndpoint(params).promise();
    return result.EndpointArn;
}

// Send push notification
async function sendPushNotification(endpointArn, message) {
    const params = {
        TargetArn: endpointArn,
        Message: JSON.stringify({
            APNS: JSON.stringify({
                aps: {
                    alert: message,
                    badge: 1,
                    sound: 'default'
                }
            })
        }),
        MessageStructure: 'json'
    };
    
    await sns.publish(params).promise();
}

SNS PRICING:

PUBLISH:
├─ First 1M requests: $0.50
├─ Next 99M: $0.30 per 1M
├─ Over 100M: $0.10 per 1M
└─ 64 KB chunks

DELIVERY:
├─ HTTP/HTTPS: FREE
├─ SQS: FREE
├─ Lambda: FREE
├─ Email: $2.00 per 100,000
├─ SMS: Varies by country ($0.00645 US)
└─ Mobile push: FREE

DATA TRANSFER:
├─ Within AWS: FREE
├─ To Internet: Standard rates
└─ Cross-region: $0.02 per GB

Example:
- 10M publishes: $2.50
- 5M to SQS: FREE
- 100K emails: $2.00
- Total: $4.50/month
```

### Amazon EventBridge

```
┌────────────────────────────────────────────────────────────────┐
│              AMAZON EVENTBRIDGE                                 │
└────────────────────────────────────────────────────────────────┘

EVENTBRIDGE = Serverless event bus for application integration

EVENT BUS:
Central hub for events from multiple sources

┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│ AWS Services│  │  SaaS Apps  │  │ Custom Apps │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────────────┴────────────────┘
                        ↓
              ┌─────────────────┐
              │   Event Bus     │
              └────────┬────────┘
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
    ┌─────────┐  ┌─────────┐  ┌─────────┐
    │ Rule 1  │  │ Rule 2  │  │ Rule 3  │
    │(filter) │  │(filter) │  │(filter) │
    └────┬────┘  └────┬────┘  └────┬────┘
         ↓            ↓            ↓
    ┌─────────┐  ┌─────────┐  ┌─────────┐
    │ Lambda  │  │   SQS   │  │ Step    │
    │         │  │         │  │Functions│
    └─────────┘  └─────────┘  └─────────┘

KEY CONCEPTS:

EVENT:
JSON document describing state change

Example:
{
    "version": "0",
    "id": "abc123",
    "detail-type": "Order Placed",
    "source": "myapp.orders",
    "account": "123456789012",
    "time": "2026-01-03T10:30:00Z",
    "region": "us-east-1",
    "resources": [],
    "detail": {
        "orderId": "ORD-12345",
        "userId": "user123",
        "amount": 99.99
    }
}

EVENT BUS:
Container for events
Types:
├─ Default (AWS events)
├─ Custom (your events)
└─ Partner (SaaS events)

RULE:
Filters events and routes to targets

Pattern matching:
├─ Exact match
├─ Prefix match
├─ Numeric comparison
├─ Exists/not exists
└─ Complex logic (AND, OR)

TARGET:
Destination for matched events
20+ AWS services supported

WHY EVENTBRIDGE vs SNS/SQS?

EVENTBRIDGE:
✓ Advanced filtering
✓ Schema registry
✓ SaaS integration
✓ Archive/replay events
✓ Multiple buses
✓ Event transformation

SNS/SQS:
✓ Simpler
✓ Lower latency
✓ Higher throughput
✓ More mature

CREATING EVENT BUS AND RULES:

const AWS = require('aws-sdk');
const eventbridge = new AWS.EventBridge();

// Create custom event bus
async function createEventBus() {
    const params = {
        Name: 'orders-bus'
    };
    
    const result = await eventbridge.createEventBus(params).promise();
    console.log('Event bus ARN:', result.EventBusArn);
    return result.EventBusArn;
}

// Create rule (filter high-value orders)
async function createRule(eventBusName) {
    const params = {
        Name: 'high-value-orders',
        EventBusName: eventBusName,
        EventPattern: JSON.stringify({
            'source': ['myapp.orders'],
            'detail-type': ['Order Placed'],
            'detail': {
                'amount': [{ 'numeric': ['>', 100] }]
            }
        }),
        State: 'ENABLED'
    };
    
    const result = await eventbridge.putRule(params).promise();
    return result.RuleArn;
}

// Add Lambda target to rule
async function addLambdaTarget(ruleName, lambdaArn) {
    const params = {
        Rule: ruleName,
        Targets: [{
            Id: '1',
            Arn: lambdaArn
        }]
    };
    
    await eventbridge.putTargets(params).promise();
    
    // Grant permission
    const lambda = new AWS.Lambda();
    await lambda.addPermission({
        FunctionName: lambdaArn,
        StatementId: 'AllowEventBridge',
        Action: 'lambda:InvokeFunction',
        Principal: 'events.amazonaws.com',
        SourceArn: `arn:aws:events:us-east-1:123456789012:rule/${ruleName}`
    }).promise();
}

PUBLISHING EVENTS:

// Put single event
async function publishEvent(eventBusName, event) {
    const params = {
        Entries: [{
            EventBusName: eventBusName,
            Source: 'myapp.orders',
            DetailType: 'Order Placed',
            Detail: JSON.stringify(event),
            Time: new Date()
        }]
    };
    
    const result = await eventbridge.putEvents(params).promise();
    
    if (result.FailedEntryCount > 0) {
        console.error('Failed:', result.Entries[0].ErrorMessage);
    } else {
        console.log('Event published:', result.Entries[0].EventId);
    }
}

// Usage
await publishEvent('orders-bus', {
    orderId: 'ORD-12345',
    userId: 'user123',
    amount: 150.00,
    items: [
        { productId: 'PROD-1', quantity: 2 },
        { productId: 'PROD-2', quantity: 1 }
    ]
});

// Batch publish (up to 10 events)
async function publishBatch(eventBusName, events) {
    const entries = events.map(event => ({
        EventBusName: eventBusName,
        Source: 'myapp.orders',
        DetailType: 'Order Placed',
        Detail: JSON.stringify(event),
        Time: new Date()
    }));
    
    const result = await eventbridge.putEvents({
        Entries: entries
    }).promise();
    
    console.log(`Published ${entries.length - result.FailedEntryCount} events`);
}

COMPLEX EVENT PATTERNS:

// Multiple conditions (AND)
const pattern1 = {
    'source': ['myapp.orders'],
    'detail-type': ['Order Placed'],
    'detail': {
        'amount': [{ 'numeric': ['>', 100] }],
        'status': ['pending'],
        'userId': [{ 'prefix': 'premium-' }]
    }
};

// OR condition
const pattern2 = {
    'source': ['myapp.orders'],
    'detail-type': ['Order Placed', 'Order Updated', 'Order Completed']
};

// Nested objects
const pattern3 = {
    'source': ['myapp.orders'],
    'detail': {
        'shippingAddress': {
            'country': ['US', 'CA']
        }
    }
};

// Exists/not exists
const pattern4 = {
    'detail': {
        'couponCode': [{ 'exists': true }]
    }
};

// Numeric ranges
const pattern5 = {
    'detail': {
        'amount': [
            { 'numeric': ['>=', 100] },
            { 'numeric': ['<', 500] }
        ]
    }
};

// Create rule with complex pattern
await eventbridge.putRule({
    Name: 'premium-large-orders',
    EventPattern: JSON.stringify(pattern1),
    State: 'ENABLED'
}).promise();

MULTIPLE TARGETS:

// Rule triggers multiple actions
async function createRuleWithMultipleTargets(ruleName) {
    await eventbridge.putRule({
        Name: ruleName,
        EventPattern: JSON.stringify({
            'source': ['myapp.orders'],
            'detail-type': ['Order Placed']
        }),
        State: 'ENABLED'
    }).promise();
    
    // Add multiple targets
    await eventbridge.putTargets({
        Rule: ruleName,
        Targets: [
            {
                Id: '1',
                Arn: 'arn:aws:lambda:us-east-1:123:function:ProcessOrder'
            },
            {
                Id: '2',
                Arn: 'arn:aws:sqs:us-east-1:123:analytics-queue'
            },
            {
                Id: '3',
                Arn: 'arn:aws:sns:us-east-1:123:order-notifications'
            },
            {
                Id: '4',
                Arn: 'arn:aws:states:us-east-1:123:stateMachine:OrderWorkflow'
            }
        ]
    }).promise();
}

INPUT TRANSFORMATION:

// Transform event before sending to target
await eventbridge.putTargets({
    Rule: 'my-rule',
    Targets: [{
        Id: '1',
        Arn: lambdaArn,
        InputTransformer: {
            InputPathsMap: {
                'orderId': '$.detail.orderId',
                'amount': '$.detail.amount',
                'user': '$.detail.userId'
            },
            InputTemplate: JSON.stringify({
                'order_id': '<orderId>',
                'total_amount': '<amount>',
                'customer': '<user>',
                'processed_at': new Date().toISOString()
            })
        }
    }]
}).promise();

SCHEDULED EVENTS (CRON):

// Run every day at 9 AM
await eventbridge.putRule({
    Name: 'daily-report',
    ScheduleExpression: 'cron(0 9 * * ? *)',
    State: 'ENABLED'
}).promise();

// Run every 5 minutes
await eventbridge.putRule({
    Name: 'health-check',
    ScheduleExpression: 'rate(5 minutes)',
    State: 'ENABLED'
}).promise();

ARCHIVE AND REPLAY:

// Create archive (save events)
await eventbridge.createArchive({
    ArchiveName: 'orders-archive',
    EventSourceArn: eventBusArn,
    Description: 'Archive all order events',
    RetentionDays: 365,
    EventPattern: JSON.stringify({
        'source': ['myapp.orders']
    })
}).promise();

// Replay events (for testing or recovery)
await eventbridge.startReplay({
    ReplayName: 'test-replay',
    EventSourceArn: archiveArn,
    EventStartTime: new Date('2026-01-01'),
    EventEndTime: new Date('2026-01-03'),
    Destination: {
        Arn: eventBusArn
    }
}).promise();

SCHEMA REGISTRY:

// Discover schemas automatically
await eventbridge.putRule({
    Name: 'discover-schemas',
    EventBusName: 'orders-bus',
    State: 'ENABLED'
}).promise();

// EventBridge discovers and registers schemas
// Can generate code bindings (TypeScript, Python, Java)

// Download schema
const schemas = new AWS.Schemas();
const schema = await schemas.describeSchema({
    RegistryName: 'discovered-schemas',
    SchemaName: 'myapp.orders@OrderPlaced'
}).promise();

console.log(schema.Content); // JSON Schema

SAAS PARTNER EVENTS:

// Connect to Shopify, Stripe, Zendesk, etc.
// Events appear automatically in EventBridge

Example: Stripe payment events
{
    "source": "aws.partner/stripe.com/...",
    "detail-type": "Charge Succeeded",
    "detail": {
        "id": "ch_123",
        "amount": 2000,
        "currency": "usd"
    }
}

EVENTBRIDGE PRICING:

CUSTOM EVENTS:
├─ $1.00 per million events
└─ 64 KB chunks

SCHEMA REGISTRY:
├─ FREE for discovered schemas
└─ $0.10 per 100K API calls

ARCHIVE:
├─ $0.023 per GB-month
└─ Replay: $0.10 per GB

Example:
- 10M events/month: $10.00
- 1 GB archive: $0.023
- Total: ~$10/month
```

### Real-World Example: E-Commerce Order Processing

```
┌────────────────────────────────────────────────────────────────┐
│         COMPLETE ORDER PROCESSING SYSTEM                        │
└────────────────────────────────────────────────────────────────┘

ARCHITECTURE:

┌──────────────┐
│   API        │ Customer places order
│   Gateway    │
└──────┬───────┘
       ↓
┌──────────────┐
│   Lambda     │ Create order
│  (Orders)    │
└──────┬───────┘
       ↓
┌──────────────────────────────────────┐
│         EventBridge                  │
│         orders-bus                   │
└──────┬───────────────────────────────┘
       │
       ├─────────────────┬──────────────┬───────────────┐
       ↓                 ↓              ↓               ↓
┌──────────┐      ┌──────────┐  ┌──────────┐   ┌──────────┐
│  Rule:   │      │  Rule:   │  │  Rule:   │   │  Rule:   │
│All Orders│      │High Value│  │Intl Order│   │ Daily    │
└────┬─────┘      └────┬─────┘  └────┬─────┘   └────┬─────┘
     ↓                 ↓              ↓               ↓
┌──────────┐      ┌──────────┐  ┌──────────┐   ┌──────────┐
│SNS Topic │      │  Lambda  │  │   SQS    │   │  Lambda  │
└────┬─────┘      │  (Fraud) │  │ (Ship)   │   │ (Report) │
     │            └──────────┘  └──────────┘   └──────────┘
     ├─────┬─────┬─────┐
     ↓     ↓     ↓     ↓
   Email  SMS  SQS  Lambda
                 ↓     ↓
            Inventory Email
            Update

IMPLEMENTATION:

// 1. Order Service (creates order)
const AWS = require('aws-sdk');
const eventbridge = new AWS.EventBridge();
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    const order = JSON.parse(event.body);
    
    // Save to database
    await dynamodb.put({
        TableName: 'Orders',
        Item: {
            orderId: order.orderId,
            userId: order.userId,
            amount: order.amount,
            items: order.items,
            status: 'pending',
            createdAt: Date.now()
        }
    }).promise();
    
    // Publish to EventBridge
    await eventbridge.putEvents({
        Entries: [{
            EventBusName: 'orders-bus',
            Source: 'ecommerce.orders',
            DetailType: 'Order Placed',
            Detail: JSON.stringify({
                orderId: order.orderId,
                userId: order.userId,
                amount: order.amount,
                items: order.items,
                shippingAddress: order.shippingAddress,
                isInternational: order.shippingAddress.country !== 'US'
            })
        }]
    }).promise();
    
    return {
        statusCode: 200,
        body: JSON.stringify({ orderId: order.orderId })
    };
};

// 2. Setup EventBridge Rules
async function setupRules() {
    const eb = new AWS.EventBridge();
    
    // Rule 1: All orders → SNS (fanout)
    await eb.putRule({
        Name: 'all-orders',
        EventBusName: 'orders-bus',
        EventPattern: JSON.stringify({
            'source': ['ecommerce.orders'],
            'detail-type': ['Order Placed']
        }),
        State: 'ENABLED'
    }).promise();
    
    await eb.putTargets({
        Rule: 'all-orders',
        Targets: [{
            Id: '1',
            Arn: 'arn:aws:sns:us-east-1:123:order-notifications'
        }]
    }).promise();
    
    // Rule 2: High value → Fraud detection
    await eb.putRule({
        Name: 'high-value-orders',
        EventBusName: 'orders-bus',
        EventPattern: JSON.stringify({
            'source': ['ecommerce.orders'],
            'detail-type': ['Order Placed'],
            'detail': {
                'amount': [{ 'numeric': ['>', 500] }]
            }
        }),
        State: 'ENABLED'
    }).promise();
    
    await eb.putTargets({
        Rule: 'high-value-orders',
        Targets: [{
            Id: '1',
            Arn: 'arn:aws:lambda:us-east-1:123:function:FraudDetection'
        }]
    }).promise();
    
    // Rule 3: International orders → Special queue
    await eb.putRule({
        Name: 'international-orders',
        EventBusName: 'orders-bus',
        EventPattern: JSON.stringify({
            'source': ['ecommerce.orders'],
            'detail-type': ['Order Placed'],
            'detail': {
                'isInternational': [true]
            }
        }),
        State: 'ENABLED'
    }).promise();
    
    await eb.putTargets({
        Rule: 'international-orders',
        Targets: [{
            Id: '1',
            Arn: 'arn:aws:sqs:us-east-1:123:international-shipping-queue'
        }]
    }).promise();
    
    // Rule 4: Daily report (scheduled)
    await eb.putRule({
        Name: 'daily-report',
        EventBusName: 'orders-bus',
        ScheduleExpression: 'cron(0 9 * * ? *)', // 9 AM daily
        State: 'ENABLED'
    }).promise();
    
    await eb.putTargets({
        Rule: 'daily-report',
        Targets: [{
            Id: '1',
            Arn: 'arn:aws:lambda:us-east-1:123:function:DailyReport'
        }]
    }).promise();
}

// 3. Setup SNS Fanout
async function setupSNSFanout() {
    const sns = new AWS.SNS();
    const sqs = new AWS.SQS();
    
    // Create topic
    const topicResult = await sns.createTopic({
        Name: 'order-notifications'
    }).promise();
    const topicArn = topicResult.TopicArn;
    
    // Subscribe email
    await sns.subscribe({
        Protocol: 'email',
        TopicArn: topicArn,
        Endpoint: 'admin@example.com'
    }).promise();
    
    // Subscribe SMS for high-value
    await sns.subscribe({
        Protocol: 'sms',
        TopicArn: topicArn,
        Endpoint: '+1234567890',
        Attributes: {
            'FilterPolicy': JSON.stringify({
                'amount': [{ 'numeric': ['>', 1000] }]
            })
        }
    }).promise();
    
    // Subscribe SQS for inventory updates
    const queueUrl = (await sqs.createQueue({
        QueueName: 'inventory-updates-queue'
    }).promise()).QueueUrl;
    
    await subscribeSQS(topicArn, queueUrl);
    
    // Subscribe Lambda for email sending
    await sns.subscribe({
        Protocol: 'lambda',
        TopicArn: topicArn,
        Endpoint: 'arn:aws:lambda:us-east-1:123:function:SendOrderEmail'
    }).promise();
}

// 4. Fraud Detection Lambda
exports.fraudDetectionHandler = async (event) => {
    const order = event.detail;
    
    console.log('Checking high-value order:', order.orderId);
    
    // Fraud check logic
    const isSuspicious = await checkFraud(order);
    
    if (isSuspicious) {
        // Alert team
        const sns = new AWS.SNS();
        await sns.publish({
            TopicArn: 'arn:aws:sns:us-east-1:123:fraud-alerts',
            Subject: 'Suspicious Order Detected',
            Message: `Order ${order.orderId} flagged for review. Amount: $${order.amount}`
        }).promise();
        
        // Update order status
        await dynamodb.update({
            TableName: 'Orders',
            Key: { orderId: order.orderId },
            UpdateExpression: 'SET #status = :status',
            ExpressionAttributeNames: { '#status': 'status' },
            ExpressionAttributeValues: { ':status': 'under_review' }
        }).promise();
    }
};

// 5. Inventory Worker (processes SQS)
exports.inventoryWorkerHandler = async (event) => {
    for (const record of event.Records) {
        const message = JSON.parse(record.body);
        const order = JSON.parse(message.Message); // SNS wraps in Message
        
        console.log('Updating inventory for order:', order.orderId);
        
        for (const item of order.items) {
            await dynamodb.update({
                TableName: 'Inventory',
                Key: { productId: item.productId },
                UpdateExpression: 'SET quantity = quantity - :qty',
                ExpressionAttributeValues: { ':qty': item.quantity }
            }).promise();
        }
        
        // Delete from queue
        await sqs.deleteMessage({
            QueueUrl: process.env.QUEUE_URL,
            ReceiptHandle: record.receiptHandle
        }).promise();
    }
};

BENEFITS OF THIS ARCHITECTURE:

✓ Decoupled: Services don't directly depend on each other
✓ Scalable: Each component scales independently
✓ Resilient: Failed processing doesn't block order creation
✓ Flexible: Easy to add new features (new rules/subscriptions)
✓ Observable: All events logged and traceable
✓ Cost-effective: Pay only for events processed

TESTING:

// Publish test event
await eventbridge.putEvents({
    Entries: [{
        EventBusName: 'orders-bus',
        Source: 'ecommerce.orders',
        DetailType: 'Order Placed',
        Detail: JSON.stringify({
            orderId: 'TEST-001',
            userId: 'user123',
            amount: 750.00,
            items: [{ productId: 'PROD-1', quantity: 3 }],
            shippingAddress: { country: 'US' },
            isInternational: false
        })
    }]
}).promise();

// Verify:
// ✓ Email sent
// ✓ Fraud check triggered (amount > 500)
// ✓ Inventory updated
// ✓ Order saved to database
```

---

## Part 3 Summary

You've learned about AWS messaging services for asynchronous communication:

**Key Takeaways:**

✅ **SQS** is a fully managed message queue for point-to-point messaging  
✅ **Standard queues** offer unlimited throughput, FIFO queues guarantee ordering  
✅ **Visibility timeout** prevents duplicate processing during message handling  
✅ **Dead Letter Queue** captures failed messages after max retries  
✅ **SNS** implements pub/sub pattern with multiple subscriber types  
✅ **Message filtering** lets subscribers receive only relevant messages  
✅ **Fanout pattern** (SNS + SQS) enables one-to-many messaging  
✅ **EventBridge** provides advanced event routing with pattern matching  
✅ **Schema Registry** auto-discovers event schemas for code generation  
✅ **Choose SQS** for queues, SNS for fan-out, EventBridge for complex routing

**Next in Chapter 5:**
- Part 4: WebSockets and Other Async Patterns
