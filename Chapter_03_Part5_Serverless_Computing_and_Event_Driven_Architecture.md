# Chapter 3.6: Serverless Computing

## AWS Lambda Concepts, Pricing, and Functions

### What is Serverless?

```
┌────────────────────────────────────────────────────────────────┐
│              SERVERLESS COMPUTING EXPLAINED                     │
└────────────────────────────────────────────────────────────────┘

"SERVERLESS" DOESN'T MEAN NO SERVERS!
It means: YOU don't manage servers, AWS does.

TRADITIONAL (EC2):
├─ You provision server (EC2 instance)
├─ You install runtime (Node.js, Python)
├─ You deploy code
├─ Server runs 24/7
├─ You pay for: All hours server runs
└─ You manage: Scaling, patching, monitoring

SERVERLESS (LAMBDA):
├─ AWS provisions compute automatically
├─ You just upload code
├─ Code runs only when triggered
├─ Auto-scales from 0 to millions
├─ You pay for: Execution time (milliseconds)
└─ AWS manages: Everything else

REAL-WORLD ANALOGY:

EC2 = Owning a car
├─ Buy car ($20,000)
├─ Pay insurance ($100/month)
├─ Pay parking ($50/month)
├─ Car sits idle 95% of time
└─ You maintain it

Lambda = Uber/Lyft
├─ No upfront cost
├─ Pay only when you ride
├─ No maintenance
├─ Available when needed
└─ Someone else drives
```

### What is AWS Lambda?

```
AWS LAMBDA = Function as a Service (FaaS)
             Upload code, AWS runs it automatically

KEY CHARACTERISTICS:

1. EVENT-DRIVEN
   └─ Runs in response to events (HTTP, file upload, schedule, etc.)

2. STATELESS
   └─ Each invocation is independent
   └─ No memory between runs

3. SHORT-LIVED
   └─ Max execution: 15 minutes
   └─ Use for: Quick tasks, not long-running processes

4. AUTO-SCALING
   └─ 0 to 1,000+ concurrent executions automatically
   └─ No configuration needed

5. PAY-PER-USE
   └─ Charged per invocation and duration
   └─ No charges when not running

ARCHITECTURE VISUALIZATION:

Traditional:
    User Request
         ↓
    Load Balancer
         ↓
    EC2 Instance (always running)
         ↓
    Process request
         ↓
    Return response
    
    Cost: $50/month (running 24/7)

Serverless:
    User Request
         ↓
    API Gateway
         ↓
    Lambda (spins up when needed)
         ↓
    Process request
         ↓
    Return response
         ↓
    Lambda shuts down
    
    Cost: $0.20/month (1M requests)
```

### Lambda Pricing Model

```
┌────────────────────────────────────────────────────────────────┐
│                  LAMBDA PRICING BREAKDOWN                       │
└────────────────────────────────────────────────────────────────┘

FREE TIER (MONTHLY):
├─ 1 Million requests
├─ 400,000 GB-seconds compute time
└─ Never expires! (Always free)

PAID PRICING:

1. REQUESTS
   $0.20 per 1 million requests
   
2. COMPUTE TIME (Duration)
   $0.0000166667 per GB-second
   
   GB-second = Memory × Duration
   Example: 1 GB RAM for 1 second = 1 GB-second

PRICING EXAMPLES:

EXAMPLE 1: Simple API (Low traffic)
├─ Requests: 100,000/month
├─ Memory: 128 MB (0.125 GB)
├─ Duration: 200ms average (0.2 seconds)
├─ Compute: 100,000 × 0.125 × 0.2 = 2,500 GB-seconds
│
├─ Request cost: (100,000 - 1,000,000 free) = $0 (within free tier)
├─ Compute cost: (2,500 - 400,000 free) = $0 (within free tier)
└─ Total: $0/month ✅

EXAMPLE 2: Medium API
├─ Requests: 5 million/month
├─ Memory: 512 MB (0.5 GB)
├─ Duration: 500ms (0.5 seconds)
├─ Compute: 5M × 0.5 × 0.5 = 1,250,000 GB-seconds
│
├─ Request cost: (5M - 1M free) × $0.20 / 1M = $0.80
├─ Compute cost: (1.25M - 400K free) × $0.0000166667 = $14.17
└─ Total: $14.97/month

EXAMPLE 3: High Traffic API
├─ Requests: 100 million/month
├─ Memory: 1024 MB (1 GB)
├─ Duration: 300ms (0.3 seconds)
├─ Compute: 100M × 1 × 0.3 = 30,000,000 GB-seconds
│
├─ Request cost: (100M - 1M) × $0.20 / 1M = $19.80
├─ Compute cost: (30M - 400K) × $0.0000166667 = $493.33
└─ Total: $513.13/month

COST OPTIMIZATION TIPS:

1. RIGHT-SIZE MEMORY
   ├─ More memory = More CPU power
   ├─ Sometimes faster execution = lower cost
   ├─ Test different memory settings
   └─ Use Lambda Power Tuning tool

2. REDUCE EXECUTION TIME
   ├─ Optimize code
   ├─ Use caching
   ├─ Minimize cold starts
   └─ Avoid unnecessary processing

3. USE ARM GRAVITON2
   ├─ 20% better price/performance
   └─ Select ARM architecture

4. ENABLE PROVISIONED CONCURRENCY CAREFULLY
   ├─ Eliminates cold starts
   ├─ But costs $0.015/hour per provisioned instance
   └─ Only for latency-critical functions
```

### Supported Runtimes

```
LAMBDA SUPPORTS MANY LANGUAGES:

OFFICIALLY SUPPORTED:
├─ Node.js (18, 20)
├─ Python (3.9, 3.10, 3.11, 3.12)
├─ Java (8, 11, 17, 21)
├─ .NET (6, 8)
├─ Go (1.x)
├─ Ruby (3.2, 3.3)
└─ Rust (via custom runtime)

CUSTOM RUNTIMES:
├─ Any language via Lambda Runtime API
├─ Use container images
└─ Examples: PHP, C++, Elixir, Haskell

CHOOSING RUNTIME:

Node.js/Python:
├─ Fast cold starts (~100ms)
├─ Great for REST APIs
├─ Large ecosystem
└─ Recommended for beginners

Java/.NET:
├─ Slower cold starts (~1-2 seconds)
├─ Better for complex business logic
├─ Enterprise codebases
└─ Use Provisioned Concurrency to mitigate cold starts

Go/Rust:
├─ Very fast execution
├─ Small deployment packages
├─ Minimal cold starts
└─ Great for performance-critical functions
```

### Creating Your First Lambda Function

```
STEP 1: Navigate to Lambda Console
    AWS Console → Search "Lambda" → Lambda

STEP 2: Create Function
    Click: "Create function"
    
    Options:
    ○ Author from scratch
    ○ Use a blueprint (templates)
    ○ Container image
    ○ Browse serverless app repository
    
    Choose: Author from scratch

STEP 3: Basic Information
    Function name: my-first-function
    
    Runtime: Node.js 20.x
    
    Architecture:
    ○ x86_64 (standard)
    ○ arm64 (Graviton2, 20% better price/performance)
    
    Choose: arm64

STEP 4: Permissions
    Execution role:
    ○ Create new role with basic Lambda permissions
    ○ Use an existing role
    ○ Create new role from AWS policy templates
    
    Choose: Create new role with basic Lambda permissions
    
    This creates IAM role allowing:
    ├─ CloudWatch Logs (for logging)
    └─ Basic Lambda execution

STEP 5: Advanced Settings (Optional)
    ☐ Enable VPC (if need to access RDS in VPC)
    ☐ Enable function URL (direct HTTP access)
    
    Skip for now

STEP 6: Create Function
    Click: "Create function"
    
    ✅ Function created in ~5 seconds!

STEP 7: Function Code (Default)
    The console shows default code:
    
    exports.handler = async (event) => {
        const response = {
            statusCode: 200,
            body: JSON.stringify('Hello from Lambda!'),
        };
        return response;
    };
    
    This is a simple function that returns "Hello from Lambda!"

STEP 8: Test Function
    Click: "Test" button
    
    Configure test event:
    ├─ Event name: test
    ├─ Event JSON: {} (empty object)
    └─ Click: "Save"
    
    Click: "Test" again
    
    Result:
    ┌──────────────────────────────────────┐
    │ Execution result: succeeded          │
    │ Duration: 1.23 ms                    │
    │ Billed duration: 2 ms                │
    │ Memory used: 38 MB                   │
    │ Max memory: 128 MB                   │
    │                                      │
    │ Response:                            │
    │ {                                    │
    │   "statusCode": 200,                 │
    │   "body": "\"Hello from Lambda!\""   │
    │ }                                    │
    └──────────────────────────────────────┘
    
    ✅ Function executed successfully!

STEP 9: View Logs
    Click: "Monitor" tab → "View CloudWatch logs"
    
    You'll see:
    ├─ START RequestId: xxx
    ├─ END RequestId: xxx
    ├─ REPORT RequestId: xxx
    │  Duration: 1.23 ms
    │  Billed Duration: 2 ms
    └─ Memory Size: 128 MB
```

### Lambda Function Anatomy

```
BASIC LAMBDA FUNCTION (Node.js):

exports.handler = async (event, context) => {
    // event = Input data (API request, S3 event, etc.)
    // context = Runtime information
    
    console.log('Event:', JSON.stringify(event));
    console.log('Request ID:', context.requestId);
    console.log('Memory limit:', context.memoryLimitInMB);
    
    // Your business logic here
    const result = processData(event);
    
    // Return response
    return {
        statusCode: 200,
        body: JSON.stringify(result)
    };
};

function processData(event) {
    return {
        message: 'Data processed',
        input: event
    };
}

EVENT OBJECT:
Contains input data, varies by trigger:
├─ API Gateway: HTTP request details
├─ S3: Bucket/object information
├─ CloudWatch: Scheduled event
└─ SQS: Message content

CONTEXT OBJECT:
Runtime information:
├─ requestId: Unique request ID
├─ functionName: Lambda function name
├─ functionVersion: Version number
├─ memoryLimitInMB: Allocated memory
├─ getRemainingTimeInMillis(): Time left
└─ logGroupName: CloudWatch log group

RETURN VALUE:
For synchronous invocations (API Gateway):
├─ statusCode: HTTP status
├─ headers: Response headers
├─ body: Response body (must be string)
└─ isBase64Encoded: Binary data flag
```

### Real-World Lambda Examples

```
EXAMPLE 1: Image Thumbnail Generator

Trigger: File uploaded to S3
Action: Create thumbnail and save

const AWS = require('aws-sdk');
const sharp = require('sharp'); // Image processing
const s3 = new AWS.S3();

exports.handler = async (event) => {
    // Get uploaded file info from S3 event
    const bucket = event.Records[0].s3.bucket.name;
    const key = event.Records[0].s3.object.key;
    
    console.log(`Processing ${bucket}/${key}`);
    
    // Download original image
    const originalImage = await s3.getObject({
        Bucket: bucket,
        Key: key
    }).promise();
    
    // Create thumbnail (200x200)
    const thumbnail = await sharp(originalImage.Body)
        .resize(200, 200)
        .toBuffer();
    
    // Upload thumbnail
    const thumbnailKey = `thumbnails/${key}`;
    await s3.putObject({
        Bucket: bucket,
        Key: thumbnailKey,
        Body: thumbnail,
        ContentType: 'image/jpeg'
    }).promise();
    
    console.log(`Thumbnail created: ${thumbnailKey}`);
    
    return {
        statusCode: 200,
        body: JSON.stringify({
            message: 'Thumbnail created',
            thumbnail: thumbnailKey
        })
    };
};

EXAMPLE 2: REST API Endpoint

Trigger: API Gateway HTTP request
Action: CRUD operations on DynamoDB

const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    const method = event.httpMethod;
    const path = event.path;
    const body = JSON.parse(event.body || '{}');
    
    try {
        let result;
        
        // GET /users
        if (method === 'GET' && path === '/users') {
            result = await dynamodb.scan({
                TableName: 'Users'
            }).promise();
            
            return response(200, result.Items);
        }
        
        // GET /users/{id}
        if (method === 'GET' && path.startsWith('/users/')) {
            const id = path.split('/')[2];
            result = await dynamodb.get({
                TableName: 'Users',
                Key: { userId: id }
            }).promise();
            
            return response(200, result.Item);
        }
        
        // POST /users
        if (method === 'POST' && path === '/users') {
            const user = {
                userId: generateId(),
                ...body,
                createdAt: new Date().toISOString()
            };
            
            await dynamodb.put({
                TableName: 'Users',
                Item: user
            }).promise();
            
            return response(201, user);
        }
        
        // PUT /users/{id}
        if (method === 'PUT' && path.startsWith('/users/')) {
            const id = path.split('/')[2];
            await dynamodb.update({
                TableName: 'Users',
                Key: { userId: id },
                UpdateExpression: 'SET #name = :name, email = :email',
                ExpressionAttributeNames: { '#name': 'name' },
                ExpressionAttributeValues: {
                    ':name': body.name,
                    ':email': body.email
                }
            }).promise();
            
            return response(200, { message: 'User updated' });
        }
        
        // DELETE /users/{id}
        if (method === 'DELETE' && path.startsWith('/users/')) {
            const id = path.split('/')[2];
            await dynamodb.delete({
                TableName: 'Users',
                Key: { userId: id }
            }).promise();
            
            return response(200, { message: 'User deleted' });
        }
        
        return response(404, { error: 'Not found' });
        
    } catch (error) {
        console.error(error);
        return response(500, { error: error.message });
    }
};

function response(statusCode, body) {
    return {
        statusCode,
        headers: {
            'Content-Type': 'application/json',
            'Access-Control-Allow-Origin': '*'
        },
        body: JSON.stringify(body)
    };
}

function generateId() {
    return 'user_' + Date.now() + Math.random().toString(36).substr(2, 9);
}

EXAMPLE 3: Scheduled Task (Cron Job)

Trigger: CloudWatch Events (every day at 2 AM)
Action: Cleanup old records

const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    console.log('Starting cleanup job');
    
    const thirtyDaysAgo = new Date();
    thirtyDaysAgo.setDate(thirtyDaysAgo.getDate() - 30);
    const cutoffDate = thirtyDaysAgo.toISOString();
    
    // Scan for old records
    const result = await dynamodb.scan({
        TableName: 'Sessions',
        FilterExpression: 'createdAt < :cutoff',
        ExpressionAttributeValues: {
            ':cutoff': cutoffDate
        }
    }).promise();
    
    console.log(`Found ${result.Items.length} old sessions`);
    
    // Delete old records
    for (const item of result.Items) {
        await dynamodb.delete({
            TableName: 'Sessions',
            Key: { sessionId: item.sessionId }
        }).promise();
    }
    
    console.log('Cleanup complete');
    
    return {
        statusCode: 200,
        body: JSON.stringify({
            deleted: result.Items.length
        })
    };
};
```

## Lambda Triggers with S3 and CloudWatch

### S3 Trigger

```
┌────────────────────────────────────────────────────────────────┐
│              LAMBDA S3 TRIGGER FLOW                             │
└────────────────────────────────────────────────────────────────┘

User uploads file
      ↓
   S3 Bucket
      ↓ (triggers)
  Lambda Function
      ↓ (processes)
 Result (new S3 file, DB entry, etc.)

USE CASES:
├─ Image/video processing
├─ File format conversion
├─ Data validation
├─ Virus scanning
└─ Extract metadata

SETTING UP S3 TRIGGER:

STEP 1: Create S3 Bucket
    S3 Console → Create bucket
    Name: my-upload-bucket

STEP 2: Create Lambda Function
    (Already created: my-first-function)

STEP 3: Add S3 Trigger
    Lambda Console → my-first-function
    → Add trigger
    
    Select: S3
    Bucket: my-upload-bucket
    Event type: All object create events
    (Or specific: PUT, POST, COPY)
    
    Prefix: (optional) images/
    Suffix: (optional) .jpg
    
    ☑ I acknowledge that using the same S3 bucket...
    
    Add

STEP 4: Update Lambda Code
    exports.handler = async (event) => {
        // S3 event contains file info
        const record = event.Records[0];
        const bucket = record.s3.bucket.name;
        const key = decodeURIComponent(
            record.s3.object.key.replace(/\+/g, ' ')
        );
        
        console.log(`File uploaded: ${bucket}/${key}`);
        console.log(`File size: ${record.s3.object.size} bytes`);
        
        // Process file here
        // ...
        
        return { statusCode: 200 };
    };

STEP 5: Test
    Upload file to S3:
    aws s3 cp test.jpg s3://my-upload-bucket/
    
    Check Lambda logs:
    → Function automatically triggered!
    → Log: "File uploaded: my-upload-bucket/test.jpg"

S3 EVENT STRUCTURE:
{
  "Records": [{
    "eventName": "ObjectCreated:Put",
    "s3": {
      "bucket": {
        "name": "my-upload-bucket"
      },
      "object": {
        "key": "test.jpg",
        "size": 123456,
        "eTag": "abc123"
      }
    }
  }]
}
```

### CloudWatch Events Trigger (Scheduled)

```
┌────────────────────────────────────────────────────────────────┐
│         LAMBDA CLOUDWATCH SCHEDULED TRIGGER                     │
└────────────────────────────────────────────────────────────────┘

CloudWatch Events (EventBridge) can trigger Lambda on schedule

CRON EXPRESSIONS:
rate(5 minutes)    → Every 5 minutes
rate(1 hour)       → Every hour
rate(1 day)        → Every day

cron(0 12 * * ? *) → Every day at noon UTC
cron(0 0 * * MON *) → Every Monday at midnight
cron(0/15 * * * ? *) → Every 15 minutes

SETTING UP SCHEDULED TRIGGER:

STEP 1: Lambda Console → Add trigger

STEP 2: Select Source
    EventBridge (CloudWatch Events)

STEP 3: Rule Type
    ○ Create a new rule
    Rule name: daily-cleanup
    Rule description: Run cleanup every day at 2 AM

STEP 4: Schedule Expression
    ○ rate expression
    ○ cron expression
    
    Choose: cron expression
    Expression: cron(0 2 * * ? *)
    (Every day at 2 AM UTC)

STEP 5: Add

STEP 6: Lambda Code
    exports.handler = async (event) => {
        console.log('Scheduled job running');
        console.log('Event:', JSON.stringify(event));
        
        // Run your scheduled task
        await performCleanup();
        
        return { statusCode: 200 };
    };

REAL-WORLD EXAMPLES:

Daily Reports:
cron(0 8 * * ? *)  → 8 AM daily
Generate and email daily sales report

Hourly Data Sync:
rate(1 hour)
Sync data from external API

Weekly Cleanup:
cron(0 0 ? * SUN *) → Sunday midnight
Delete old temporary files

Every 5 Minutes:
rate(5 minutes)
Check service health, send alerts
```

## Amazon API Gateway

### What is API Gateway?

```
┌────────────────────────────────────────────────────────────────┐
│               API GATEWAY EXPLAINED                             │
└────────────────────────────────────────────────────────────────┘

API GATEWAY = Front door for your APIs

WITHOUT API GATEWAY:
Lambda function is isolated, no HTTP access

WITH API GATEWAY:
HTTP Request → API Gateway → Lambda → Response

FEATURES:
├─ RESTful and WebSocket APIs
├─ Request/response transformation
├─ Authentication (API keys, Cognito, IAM)
├─ Rate limiting and throttling
├─ Caching
├─ Request validation
├─ CORS configuration
└─ Custom domain names

REAL-WORLD ANALOGY:

Lambda = Restaurant kitchen (does the work)
API Gateway = Front desk (takes orders, handles customers)

Customer (User) → Front Desk (API Gateway) → Kitchen (Lambda)
                                            ↓
Customer ← Front Desk ← Kitchen (food ready)

API Gateway handles:
├─ Authentication ("Do you have a reservation?")
├─ Rate limiting ("Only 100 customers per hour")
├─ Routing ("This order goes to kitchen A")
└─ Response formatting ("Plate the food nicely")
```

### API Gateway Types

```
┌────────────────────────────────────────────────────────────────┐
│              API GATEWAY TYPES                                  │
└────────────────────────────────────────────────────────────────┘

TYPE               USE CASE           LATENCY    COST
────               ────────           ───────    ────

REST API           Standard APIs      Medium     $$
(v1)               Full features      

HTTP API           Simple APIs        Low        $
(v2)               70% cheaper        

WebSocket API      Real-time          Low        $$
                   Chat, gaming       

COMPARISON:

REST API (v1):
├─ Full feature set
├─ Request/response transformation
├─ Usage plans and API keys
├─ Request validation
├─ Cost: $3.50 per million requests
└─ Use: Complex APIs with many features

HTTP API (v2):
├─ Simpler, faster
├─ JWT authentication built-in
├─ CORS simplified
├─ Cost: $1.00 per million requests (70% cheaper!)
└─ Use: Most new APIs (recommended)

WebSocket API:
├─ Bidirectional communication
├─ Persistent connections
├─ Cost: $1.00 per million messages
└─ Use: Chat apps, live updates, gaming

RECOMMENDATION:
For new REST APIs: Use HTTP API (v2)
Only use REST API if you need advanced features
```

### REST API Creation with API Gateway

```
COMPLETE EXAMPLE: Building a User API

Architecture:
    Internet
       ↓
   API Gateway (REST API)
       ↓
   Lambda Function
       ↓
   DynamoDB Table

STEP 1: Create DynamoDB Table
    (Already covered in previous section)
    Table name: Users
    Partition key: userId

STEP 2: Create Lambda Function
    Name: user-api
    Runtime: Node.js 20.x
    
    Code: (See EXAMPLE 2 from earlier - CRUD operations)

STEP 3: Create API Gateway
    API Gateway Console → Create API
    
    Choose: HTTP API (cheaper, simpler)
    
    Name: User Management API
    
    Add integration:
    ├─ Integration type: Lambda
    ├─ Lambda function: user-api
    └─ Grant API Gateway permission: Yes

STEP 4: Configure Routes
    Routes:
    ├─ GET /users         → List all users
    ├─ GET /users/{id}    → Get specific user
    ├─ POST /users        → Create user
    ├─ PUT /users/{id}    → Update user
    └─ DELETE /users/{id} → Delete user
    
    All routes → Integration: user-api

STEP 5: Configure CORS
    CORS settings:
    ├─ Access-Control-Allow-Origin: *
    ├─ Access-Control-Allow-Methods: GET, POST, PUT, DELETE
    └─ Access-Control-Allow-Headers: *

STEP 6: Deploy
    Stage: $default (auto-deploy)
    
    Invoke URL generated:
    https://abc123.execute-api.us-east-1.amazonaws.com

STEP 7: Test API
    # Create user
    curl -X POST \
      https://abc123.execute-api.us-east-1.amazonaws.com/users \
      -H 'Content-Type: application/json' \
      -d '{
        "name": "John Doe",
        "email": "john@example.com"
      }'
    
    Response:
    {
      "userId": "user_1704277200123abc",
      "name": "John Doe",
      "email": "john@example.com",
      "createdAt": "2026-01-03T10:00:00.123Z"
    }
    
    # Get all users
    curl https://abc123.execute-api.us-east-1.amazonaws.com/users
    
    Response:
    [
      {
        "userId": "user_1704277200123abc",
        "name": "John Doe",
        "email": "john@example.com",
        "createdAt": "2026-01-03T10:00:00.123Z"
      }
    ]
    
    # Get specific user
    curl https://abc123.execute-api.us-east-1.amazonaws.com/users/user_1704277200123abc
    
    # Update user
    curl -X PUT \
      https://abc123.execute-api.us-east-1.amazonaws.com/users/user_1704277200123abc \
      -H 'Content-Type: application/json' \
      -d '{"name": "John Smith", "email": "johnsmith@example.com"}'
    
    # Delete user
    curl -X DELETE \
      https://abc123.execute-api.us-east-1.amazonaws.com/users/user_1704277200123abc
    
    ✅ Full CRUD API working!
```

### API Gateway Advanced Features

```
1. AUTHENTICATION

API Keys (Simple):
    API Gateway → API Keys → Create
    ├─ Name: mobile-app-key
    ├─ Auto-generate key
    └─ Associate with usage plan
    
    Usage:
    curl -H "x-api-key: abc123xyz" https://api.example.com/users

JWT Authorizers (Recommended):
    Validate JWT tokens from Cognito or Auth0
    
    exports.handler = async (event) => {
        const token = event.headers.authorization;
        const decoded = verifyJWT(token);
        
        if (!decoded) {
            return { statusCode: 401, body: 'Unauthorized' };
        }
        
        event.userId = decoded.sub; // Add user ID to event
        return processRequest(event);
    };

IAM Authorization:
    AWS SigV4 signed requests
    Use for service-to-service communication

2. RATE LIMITING

Throttling Settings:
├─ Rate: 1000 requests/second
├─ Burst: 2000 requests
└─ Per API key or per route

Usage Plans:
    Create tiers:
    ├─ Free tier: 1,000 requests/day
    ├─ Basic tier: 100,000 requests/day
    └─ Premium tier: Unlimited

3. CACHING

Enable caching:
├─ Cache size: 0.5 GB to 237 GB
├─ TTL: 0 to 3600 seconds
├─ Cost: $0.020/hour (0.5 GB)
└─ Reduces Lambda invocations

Example:
    GET /users → Cached for 300 seconds
    Next 10,000 requests → Served from cache
    Savings: 10,000 Lambda invocations

4. REQUEST VALIDATION

Define request models:
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100
    },
    "email": {
      "type": "string",
      "format": "email"
    }
  },
  "required": ["name", "email"]
}

API Gateway validates before calling Lambda!

5. CUSTOM DOMAIN

Instead of: https://abc123.execute-api.us-east-1.amazonaws.com
Use: https://api.yourdomain.com

Steps:
1. Request SSL certificate (ACM)
2. Create custom domain in API Gateway
3. Create DNS record (Route 53)

6. REQUEST/RESPONSE TRANSFORMATION

Transform incoming request:
    $input.json('$.data')
    
Transform response:
    #set($inputRoot = $input.path('$'))
    {
      "count": $inputRoot.Items.size(),
      "items": $inputRoot.Items
    }
```

### API Gateway Pricing

```
┌────────────────────────────────────────────────────────────────┐
│              API GATEWAY COST                                   │
└────────────────────────────────────────────────────────────────┘

HTTP API (v2):
├─ $1.00 per million requests
└─ First 12 months: 1M requests/month free

REST API (v1):
├─ $3.50 per million requests
└─ No free tier

WebSocket API:
├─ $1.00 per million messages
├─ $0.25 per million connection minutes
└─ First 1M messages free (12 months)

CACHING:
├─ 0.5 GB: $0.020/hour = $14.40/month
├─ 1.6 GB: $0.038/hour = $27.36/month
└─ 237 GB: $3.800/hour = $2,736/month

DATA TRANSFER:
├─ First 1 GB: Free
├─ Up to 10 TB: $0.09/GB
└─ 10 TB+: $0.085/GB

COST EXAMPLE:

Small API:
├─ 100,000 requests/month
├─ HTTP API
├─ No caching
└─ Cost: $0.10/month (within free tier first year)

Medium API:
├─ 10 million requests/month
├─ HTTP API
├─ 0.5 GB cache
├─ 10 GB data transfer
└─ Cost: $10 + $14.40 + $0.90 = $25.30/month

Large API:
├─ 100 million requests/month
├─ REST API
├─ 1.6 GB cache
├─ 1 TB data transfer
└─ Cost: $350 + $27.36 + $90 = $467.36/month
```

### Serverless Best Practices

```
1. KEEP FUNCTIONS SMALL
   ✅ Do: One function = one purpose
   ❌ Don't: Monolithic function doing everything

2. MINIMIZE COLD STARTS
   ├─ Use lighter runtimes (Node.js, Python, Go)
   ├─ Keep deployment packages small
   ├─ Reuse connections (database, HTTP clients)
   └─ Use Provisioned Concurrency for critical functions

3. USE ENVIRONMENT VARIABLES
   Store configuration, not in code:
   ├─ Database connection strings
   ├─ API keys (use Secrets Manager for sensitive data)
   ├─ Feature flags
   └─ Region settings

4. IMPLEMENT PROPER ERROR HANDLING
   try {
       await processData();
   } catch (error) {
       console.error('Error:', error);
       // Log to CloudWatch
       // Send alert (SNS, Slack)
       // Return error response
       return { statusCode: 500, body: 'Internal error' };
   }

5. OPTIMIZE MEMORY SETTINGS
   ├─ More memory = more CPU
   ├─ Sometimes higher memory = lower cost (faster execution)
   ├─ Use Lambda Power Tuning tool
   └─ Monitor CloudWatch metrics

6. USE LAYERS FOR DEPENDENCIES
   Instead of packaging dependencies in each function:
   ├─ Create Lambda Layer with common dependencies
   ├─ Attach layer to multiple functions
   ├─ Smaller deployment packages
   └─ Faster deployments

7. IMPLEMENT IDEMPOTENCY
   Ensure function can be called multiple times safely:
   ├─ Use idempotency keys
   ├─ Check if operation already completed
   └─ Prevent duplicate processing

8. MONITOR AND ALERT
   ├─ CloudWatch Logs for debugging
   ├─ CloudWatch Metrics for performance
   ├─ X-Ray for distributed tracing
   ├─ Alarms for errors and throttles
   └─ Custom metrics for business logic

9. USE DEAD LETTER QUEUES
   For async invocations:
   ├─ Configure SQS or SNS as DLQ
   ├─ Failed invocations sent to DLQ
   ├─ Review and reprocess failures
   └─ Don't lose important events

10. IMPLEMENT GRACEFUL DEGRADATION
    If downstream service fails:
    ├─ Return cached data
    ├─ Return partial results
    ├─ Use fallback logic
    └─ Don't fail entire request
```

---

## Chapter 3.6 Summary

**Key Takeaways:**

1. **Serverless** means no server management, pay only for execution time

2. **Lambda** supports many runtimes, auto-scales, and has generous free tier (1M requests/month)

3. **Lambda pricing**: $0.20 per million requests + compute time

4. **Triggers**: S3, CloudWatch Events, API Gateway, and 20+ other services

5. **API Gateway** provides HTTP endpoints for Lambda functions

6. **HTTP API** is 70% cheaper than REST API and recommended for new projects

7. **Best practices**: Small functions, proper error handling, monitoring, and optimization

---

## Chapter 3 Complete Summary

Congratulations! You've completed Chapter 3: AWS Fundamentals and Cloud Infrastructure Basics.

**What You've Learned:**

✅ **3.1**: AWS account setup, IAM, MFA, budgets, and cost management  
✅ **3.2**: EC2 instances, types, pricing models, and compute options  
✅ **3.3**: Storage services (EBS, S3, EFS) and their use cases  
✅ **3.4**: Networking (VPCs, subnets, load balancers)  
✅ **3.5**: Databases (RDS, Aurora, DynamoDB)  
✅ **3.6**: Serverless computing (Lambda, API Gateway)

**Total Chapter 3**: ~28,000 words of comprehensive, hands-on content!

---

**What's Next?**

**Chapter 4: Core Architecture Principles** covers:
- Stateful vs Stateless Architecture
- Load Balancing Patterns
- Decoupling Systems
- Fault Tolerance and Redundancy
- Failure Detection and Recovery

Ready to move beyond AWS services into architectural patterns! 🚀
