# Chapter 6: Architectural Styles and Microservices
## Part 6: Serverless Architecture

### Introduction to Serverless

```
┌────────────────────────────────────────────────────────────────┐
│              SERVERLESS ARCHITECTURE                            │
└────────────────────────────────────────────────────────────────┘

SERVERLESS = Run code without managing servers

Misleading name:
├─ Servers still exist!
├─ You just don't manage them
└─ Cloud provider handles infrastructure

Traditional vs Serverless:

TRADITIONAL (Microservices):
┌─────────────────────────────────────┐
│ Your Responsibility:                │
│ ├─ Provision servers                │
│ ├─ Install runtime                  │
│ ├─ Deploy application               │
│ ├─ Configure auto-scaling           │
│ ├─ Manage OS updates                │
│ ├─ Monitor servers                  │
│ └─ Pay for running servers          │
└─────────────────────────────────────┘

SERVERLESS:
┌─────────────────────────────────────┐
│ Your Responsibility:                │
│ └─ Write function code              │
│                                     │
│ Provider Handles:                   │
│ ├─ Server provisioning              │
│ ├─ Scaling                          │
│ ├─ OS management                    │
│ ├─ Runtime management               │
│ └─ Pay only when code runs          │
└─────────────────────────────────────┘

KEY CHARACTERISTICS:

1. NO SERVER MANAGEMENT
   Focus on code, not infrastructure

2. EVENT-DRIVEN
   Functions triggered by events
   
   Events:
   ├─ HTTP request
   ├─ Database change
   ├─ File upload
   ├─ Queue message
   └─ Scheduled time

3. AUTO-SCALING
   Scales automatically
   
   1 request → 1 instance
   1000 requests → 1000 instances
   0 requests → 0 instances (pay nothing!)

4. PAY-PER-USE
   Only pay for execution time
   
   Traditional: Pay for 24/7 server
   Serverless: Pay for milliseconds used

5. STATELESS
   Functions don't maintain state
   State stored externally (database, S3, etc.)

REAL-WORLD ANALOGY:

Traditional: Owning a Car
├─ Buy the car
├─ Pay insurance
├─ Pay maintenance
├─ Pay parking
├─ Pay even when not driving
└─ Handle repairs

Serverless: Uber/Taxi
├─ Pay only when you ride
├─ No maintenance
├─ No parking costs
├─ Someone else handles everything
└─ More expensive per ride, but cheaper overall if rarely used

SERVERLESS USE CASES:

Perfect for:
✓ Sporadic workloads
✓ Event processing
✓ APIs with variable traffic
✓ Batch jobs
✓ Webhooks
✓ Data transformation
✓ Scheduled tasks
✓ Real-time file processing

Not ideal for:
✗ Long-running processes (>15 min)
✗ Stateful applications
✗ High-frequency, consistent load
✗ Complex dependencies
✗ Low latency requirements (cold starts)

SERVERLESS PROVIDERS:

AWS Lambda (most popular)
Google Cloud Functions
Azure Functions
Cloudflare Workers
```

### AWS Lambda Fundamentals

```
┌────────────────────────────────────────────────────────────────┐
│                    AWS LAMBDA                                   │
└────────────────────────────────────────────────────────────────┘

AWS Lambda = Run code without servers

LAMBDA FUNCTION BASICS:

Function:
├─ Code (JavaScript, Python, Java, Go, C#, Ruby)
├─ Trigger (what invokes it)
├─ Configuration (memory, timeout)
└─ Permissions (IAM role)

ANATOMY OF LAMBDA FUNCTION:

```javascript
// handler.js
exports.handler = async (event, context) => {
    // event: Input data (request, S3 event, etc.)
    // context: Runtime information
    
    console.log('Event:', JSON.stringify(event));
    console.log('Function name:', context.functionName);
    console.log('Request ID:', context.requestId);
    
    // Your business logic here
    const result = {
        message: 'Hello from Lambda!',
        input: event
    };
    
    // Return response
    return {
        statusCode: 200,
        body: JSON.stringify(result)
    };
};
```

LAMBDA EXECUTION MODEL:

Request → AWS Lambda → Container (warm or cold)
                         ↓
                    Run Function
                         ↓
                    Return Response

COLD START vs WARM START:

COLD START (First invocation):
1. AWS provisions container
2. Downloads function code
3. Initializes runtime
4. Runs initialization code
5. Executes handler
Time: 100ms - 5 seconds

WARM START (Subsequent):
1. Reuses existing container
2. Executes handler immediately
Time: 1-10ms

Optimization: Keep code outside handler to reuse
```javascript
// Keep code outside handler to reuse
const AWS = require('aws-sdk');
const db = new AWS.DynamoDB.DocumentClient();

// This runs once (during cold start)
console.log('Initializing...');

exports.handler = async (event) => {
    // This runs every invocation
    console.log('Handling request');
    
    const result = await db.get({
        TableName: 'Users',
        Key: { id: event.userId }
    }).promise();
    
    return {
        statusCode: 200,
        body: JSON.stringify(result.Item)
    };
};
```

LAMBDA TRIGGERS:

1. API GATEWAY (HTTP Requests)
```javascript
// Lambda triggered by HTTP request
exports.handler = async (event) => {
    const { httpMethod, path, body, queryStringParameters } = event;
    
    if (httpMethod === 'GET' && path === '/users') {
        const users = await getUsers();
        return {
            statusCode: 200,
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(users)
        };
    }
    
    if (httpMethod === 'POST' && path === '/users') {
        const userData = JSON.parse(body);
        const user = await createUser(userData);
        return {
            statusCode: 201,
            body: JSON.stringify(user)
        };
    }
    
    return {
        statusCode: 404,
        body: JSON.stringify({ error: 'Not found' })
    };
};
```

2. S3 EVENTS (File Uploads)
```javascript
// Lambda triggered when file uploaded to S3
exports.handler = async (event) => {
    for (const record of event.Records) {
        const bucket = record.s3.bucket.name;
        const key = record.s3.object.key;
        
        console.log(`File uploaded: ${bucket}/${key}`);
        
        // Process file
        if (key.endsWith('.jpg')) {
            await createThumbnail(bucket, key);
        }
    }
};

async function createThumbnail(bucket, key) {
    const s3 = new AWS.S3();
    
    // Download image
    const image = await s3.getObject({ Bucket: bucket, Key: key }).promise();
    
    // Resize image (using sharp library)
    const sharp = require('sharp');
    const thumbnail = await sharp(image.Body)
        .resize(200, 200)
        .toBuffer();
    
    // Upload thumbnail
    await s3.putObject({
        Bucket: bucket,
        Key: `thumbnails/${key}`,
        Body: thumbnail
    }).promise();
    
    console.log(`Thumbnail created: thumbnails/${key}`);
}
```

3. SQS MESSAGES
```javascript
// Lambda triggered by SQS message
exports.handler = async (event) => {
    for (const record of event.Records) {
        const message = JSON.parse(record.body);
        
        console.log('Processing message:', message);
        
        try {
            await processOrder(message);
            // Message automatically deleted if function succeeds
        } catch (error) {
            console.error('Failed to process:', error);
            // Message goes back to queue or DLQ
            throw error;
        }
    }
};

async function processOrder(order) {
    // Send confirmation email
    await sendEmail(order.customerEmail, 'Order confirmed');
    
    // Update inventory
    await updateInventory(order.items);
    
    // Notify warehouse
    await notifyWarehouse(order);
}
```

4. DYNAMODB STREAMS
```javascript
// Lambda triggered by DynamoDB changes
exports.handler = async (event) => {
    for (const record of event.Records) {
        if (record.eventName === 'INSERT') {
            const newItem = record.dynamodb.NewImage;
            console.log('New item:', newItem);
            
            // Sync to Elasticsearch for search
            await indexInElasticsearch(newItem);
        }
        
        if (record.eventName === 'MODIFY') {
            const oldItem = record.dynamodb.OldImage;
            const newItem = record.dynamodb.NewImage;
            console.log('Updated from', oldItem, 'to', newItem);
            
            // Update cache
            await updateCache(newItem);
        }
        
        if (record.eventName === 'REMOVE') {
            const deletedItem = record.dynamodb.OldImage;
            console.log('Deleted item:', deletedItem);
            
            // Clean up related data
            await cleanup(deletedItem);
        }
    }
};
```

5. EVENTBRIDGE (SCHEDULED)
```javascript
// Lambda triggered every hour
// EventBridge rule: rate(1 hour)
exports.handler = async (event) => {
    console.log('Running scheduled task');
    
    // Clean up old data
    await cleanupOldOrders();
    
    // Generate report
    await generateHourlyReport();
    
    // Send notifications
    await checkAndNotify();
};
```

LAMBDA CONFIGURATION:

Memory:
├─ 128 MB to 10,240 MB
├─ CPU scales with memory
└─ More memory = faster but more expensive

Timeout:
├─ Default: 3 seconds
├─ Max: 15 minutes
└─ Choose based on function needs

Environment Variables:
```javascript
// Access environment variables
const DB_HOST = process.env.DB_HOST;
const API_KEY = process.env.API_KEY;

exports.handler = async (event) => {
    console.log('Connecting to:', DB_HOST);
    // Use API_KEY
};
```

Layers:
Shared code across functions
├─ Common libraries
├─ Custom runtimes
└─ Configuration files

Concurrency:
├─ Reserved concurrency (guaranteed capacity)
├─ Provisioned concurrency (keep warm)
└─ Unreserved concurrency (default)

COMPLETE REST API EXAMPLE:

```javascript
// users/create.js
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();
const { v4: uuidv4 } = require('uuid');

exports.handler = async (event) => {
    try {
        const body = JSON.parse(event.body);
        
        // Validation
        if (!body.email || !body.name) {
            return {
                statusCode: 400,
                body: JSON.stringify({ error: 'Email and name required' })
            };
        }
        
        // Create user
        const user = {
            id: uuidv4(),
            email: body.email,
            name: body.name,
            createdAt: new Date().toISOString()
        };
        
        await dynamodb.put({
            TableName: process.env.USERS_TABLE,
            Item: user
        }).promise();
        
        return {
            statusCode: 201,
            headers: {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            body: JSON.stringify(user)
        };
    } catch (error) {
        console.error('Error:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Internal server error' })
        };
    }
};

// users/get.js
exports.handler = async (event) => {
    try {
        const userId = event.pathParameters.id;
        
        const result = await dynamodb.get({
            TableName: process.env.USERS_TABLE,
            Key: { id: userId }
        }).promise();
        
        if (!result.Item) {
            return {
                statusCode: 404,
                body: JSON.stringify({ error: 'User not found' })
            };
        }
        
        return {
            statusCode: 200,
            body: JSON.stringify(result.Item)
        };
    } catch (error) {
        console.error('Error:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Internal server error' })
        };
    }
};

// users/list.js
exports.handler = async (event) => {
    try {
        const result = await dynamodb.scan({
            TableName: process.env.USERS_TABLE
        }).promise();
        
        return {
            statusCode: 200,
            body: JSON.stringify({
                users: result.Items,
                count: result.Count
            })
        };
    } catch (error) {
        console.error('Error:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Internal server error' })
        };
    }
};

// users/update.js
exports.handler = async (event) => {
    try {
        const userId = event.pathParameters.id;
        const body = JSON.parse(event.body);
        
        const result = await dynamodb.update({
            TableName: process.env.USERS_TABLE,
            Key: { id: userId },
            UpdateExpression: 'set #name = :name, email = :email, updatedAt = :updatedAt',
            ExpressionAttributeNames: {
                '#name': 'name'
            },
            ExpressionAttributeValues: {
                ':name': body.name,
                ':email': body.email,
                ':updatedAt': new Date().toISOString()
            },
            ReturnValues: 'ALL_NEW'
        }).promise();
        
        return {
            statusCode: 200,
            body: JSON.stringify(result.Attributes)
        };
    } catch (error) {
        console.error('Error:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Internal server error' })
        };
    }
};

// users/delete.js
exports.handler = async (event) => {
    try {
        const userId = event.pathParameters.id;
        
        await dynamodb.delete({
            TableName: process.env.USERS_TABLE,
            Key: { id: userId }
        }).promise();
        
        return {
            statusCode: 204
        };
    } catch (error) {
        console.error('Error:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Internal server error' })
        };
    }
};
```

TERRAFORM INFRASTRUCTURE SETUP:

Complete infrastructure as code for the REST API

```hcl
# terraform/main.tf
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    archive = {
      source  = "hashicorp/archive"
      version = "~> 2.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# Variables
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}

variable "project_name" {
  description = "Project name"
  type        = string
  default     = "user-api"
}

# DynamoDB Table
resource "aws_dynamodb_table" "users" {
  name           = "${var.project_name}-users-${var.environment}"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "id"
  
  attribute {
    name = "id"
    type = "S"
  }
  
  attribute {
    name = "email"
    type = "S"
  }
  
  global_secondary_index {
    name            = "EmailIndex"
    hash_key        = "email"
    projection_type = "ALL"
  }
  
  tags = {
    Name        = "${var.project_name}-users-${var.environment}"
    Environment = var.environment
  }
}

# IAM Role for Lambda
resource "aws_iam_role" "lambda_role" {
  name = "${var.project_name}-lambda-role-${var.environment}"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "lambda.amazonaws.com"
        }
      }
    ]
  })
}

# IAM Policy for Lambda - CloudWatch Logs
resource "aws_iam_role_policy" "lambda_logs" {
  name = "${var.project_name}-lambda-logs-${var.environment}"
  role = aws_iam_role.lambda_role.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "logs:CreateLogGroup",
          "logs:CreateLogStream",
          "logs:PutLogEvents"
        ]
        Resource = "arn:aws:logs:*:*:*"
      }
    ]
  })
}

# IAM Policy for Lambda - DynamoDB
resource "aws_iam_role_policy" "lambda_dynamodb" {
  name = "${var.project_name}-lambda-dynamodb-${var.environment}"
  role = aws_iam_role.lambda_role.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "dynamodb:GetItem",
          "dynamodb:PutItem",
          "dynamodb:UpdateItem",
          "dynamodb:DeleteItem",
          "dynamodb:Scan",
          "dynamodb:Query"
        ]
        Resource = [
          aws_dynamodb_table.users.arn,
          "${aws_dynamodb_table.users.arn}/index/*"
        ]
      }
    ]
  })
}

# CloudWatch Log Groups
resource "aws_cloudwatch_log_group" "create_user" {
  name              = "/aws/lambda/${var.project_name}-create-user-${var.environment}"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "get_user" {
  name              = "/aws/lambda/${var.project_name}-get-user-${var.environment}"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "list_users" {
  name              = "/aws/lambda/${var.project_name}-list-users-${var.environment}"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "update_user" {
  name              = "/aws/lambda/${var.project_name}-update-user-${var.environment}"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "delete_user" {
  name              = "/aws/lambda/${var.project_name}-delete-user-${var.environment}"
  retention_in_days = 7
}

# Package Lambda functions
data "archive_file" "create_user" {
  type        = "zip"
  source_file = "${path.module}/../lambda/users/create.js"
  output_path = "${path.module}/lambda_packages/create_user.zip"
}

data "archive_file" "get_user" {
  type        = "zip"
  source_file = "${path.module}/../lambda/users/get.js"
  output_path = "${path.module}/lambda_packages/get_user.zip"
}

data "archive_file" "list_users" {
  type        = "zip"
  source_file = "${path.module}/../lambda/users/list.js"
  output_path = "${path.module}/lambda_packages/list_users.zip"
}

data "archive_file" "update_user" {
  type        = "zip"
  source_file = "${path.module}/../lambda/users/update.js"
  output_path = "${path.module}/lambda_packages/update_user.zip"
}

data "archive_file" "delete_user" {
  type        = "zip"
  source_file = "${path.module}/../lambda/users/delete.js"
  output_path = "${path.module}/lambda_packages/delete_user.zip"
}

# Lambda Functions
resource "aws_lambda_function" "create_user" {
  filename         = data.archive_file.create_user.output_path
  function_name    = "${var.project_name}-create-user-${var.environment}"
  role            = aws_iam_role.lambda_role.arn
  handler         = "create.handler"
  source_code_hash = data.archive_file.create_user.output_base64sha256
  runtime         = "nodejs18.x"
  timeout         = 10
  memory_size     = 256
  
  environment {
    variables = {
      USERS_TABLE = aws_dynamodb_table.users.name
      ENVIRONMENT = var.environment
    }
  }
  
  depends_on = [
    aws_cloudwatch_log_group.create_user,
    aws_iam_role_policy.lambda_logs,
    aws_iam_role_policy.lambda_dynamodb
  ]
}

resource "aws_lambda_function" "get_user" {
  filename         = data.archive_file.get_user.output_path
  function_name    = "${var.project_name}-get-user-${var.environment}"
  role            = aws_iam_role.lambda_role.arn
  handler         = "get.handler"
  source_code_hash = data.archive_file.get_user.output_base64sha256
  runtime         = "nodejs18.x"
  timeout         = 10
  memory_size     = 256
  
  environment {
    variables = {
      USERS_TABLE = aws_dynamodb_table.users.name
      ENVIRONMENT = var.environment
    }
  }
  
  depends_on = [
    aws_cloudwatch_log_group.get_user,
    aws_iam_role_policy.lambda_logs,
    aws_iam_role_policy.lambda_dynamodb
  ]
}

resource "aws_lambda_function" "list_users" {
  filename         = data.archive_file.list_users.output_path
  function_name    = "${var.project_name}-list-users-${var.environment}"
  role            = aws_iam_role.lambda_role.arn
  handler         = "list.handler"
  source_code_hash = data.archive_file.list_users.output_base64sha256
  runtime         = "nodejs18.x"
  timeout         = 10
  memory_size     = 256
  
  environment {
    variables = {
      USERS_TABLE = aws_dynamodb_table.users.name
      ENVIRONMENT = var.environment
    }
  }
  
  depends_on = [
    aws_cloudwatch_log_group.list_users,
    aws_iam_role_policy.lambda_logs,
    aws_iam_role_policy.lambda_dynamodb
  ]
}

resource "aws_lambda_function" "update_user" {
  filename         = data.archive_file.update_user.output_path
  function_name    = "${var.project_name}-update-user-${var.environment}"
  role            = aws_iam_role.lambda_role.arn
  handler         = "update.handler"
  source_code_hash = data.archive_file.update_user.output_base64sha256
  runtime         = "nodejs18.x"
  timeout         = 10
  memory_size     = 256
  
  environment {
    variables = {
      USERS_TABLE = aws_dynamodb_table.users.name
      ENVIRONMENT = var.environment
    }
  }
  
  depends_on = [
    aws_cloudwatch_log_group.update_user,
    aws_iam_role_policy.lambda_logs,
    aws_iam_role_policy.lambda_dynamodb
  ]
}

resource "aws_lambda_function" "delete_user" {
  filename         = data.archive_file.delete_user.output_path
  function_name    = "${var.project_name}-delete-user-${var.environment}"
  role            = aws_iam_role.lambda_role.arn
  handler         = "delete.handler"
  source_code_hash = data.archive_file.delete_user.output_base64sha256
  runtime         = "nodejs18.x"
  timeout         = 10
  memory_size     = 256
  
  environment {
    variables = {
      USERS_TABLE = aws_dynamodb_table.users.name
      ENVIRONMENT = var.environment
    }
  }
  
  depends_on = [
    aws_cloudwatch_log_group.delete_user,
    aws_iam_role_policy.lambda_logs,
    aws_iam_role_policy.lambda_dynamodb
  ]
}

# API Gateway
resource "aws_apigatewayv2_api" "api" {
  name          = "${var.project_name}-api-${var.environment}"
  protocol_type = "HTTP"
  
  cors_configuration {
    allow_origins = ["*"]
    allow_methods = ["GET", "POST", "PUT", "DELETE", "OPTIONS"]
    allow_headers = ["content-type", "authorization"]
    max_age       = 300
  }
}

# API Gateway Stage
resource "aws_apigatewayv2_stage" "api" {
  api_id      = aws_apigatewayv2_api.api.id
  name        = var.environment
  auto_deploy = true
  
  access_log_settings {
    destination_arn = aws_cloudwatch_log_group.api_gateway.arn
    format = jsonencode({
      requestId      = "$context.requestId"
      ip             = "$context.identity.sourceIp"
      requestTime    = "$context.requestTime"
      httpMethod     = "$context.httpMethod"
      routeKey       = "$context.routeKey"
      status         = "$context.status"
      protocol       = "$context.protocol"
      responseLength = "$context.responseLength"
    })
  }
}

resource "aws_cloudwatch_log_group" "api_gateway" {
  name              = "/aws/apigateway/${var.project_name}-${var.environment}"
  retention_in_days = 7
}

# Lambda Permissions for API Gateway
resource "aws_lambda_permission" "create_user" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.create_user.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.api.execution_arn}/*/*"
}

resource "aws_lambda_permission" "get_user" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.get_user.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.api.execution_arn}/*/*"
}

resource "aws_lambda_permission" "list_users" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.list_users.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.api.execution_arn}/*/*"
}

resource "aws_lambda_permission" "update_user" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.update_user.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.api.execution_arn}/*/*"
}

resource "aws_lambda_permission" "delete_user" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.delete_user.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.api.execution_arn}/*/*"
}

# API Gateway Integrations
resource "aws_apigatewayv2_integration" "create_user" {
  api_id           = aws_apigatewayv2_api.api.id
  integration_type = "AWS_PROXY"
  
  connection_type      = "INTERNET"
  description          = "Create user integration"
  integration_method   = "POST"
  integration_uri      = aws_lambda_function.create_user.invoke_arn
  payload_format_version = "2.0"
}

resource "aws_apigatewayv2_integration" "get_user" {
  api_id           = aws_apigatewayv2_api.api.id
  integration_type = "AWS_PROXY"
  
  connection_type      = "INTERNET"
  description          = "Get user integration"
  integration_method   = "POST"
  integration_uri      = aws_lambda_function.get_user.invoke_arn
  payload_format_version = "2.0"
}

resource "aws_apigatewayv2_integration" "list_users" {
  api_id           = aws_apigatewayv2_api.api.id
  integration_type = "AWS_PROXY"
  
  connection_type      = "INTERNET"
  description          = "List users integration"
  integration_method   = "POST"
  integration_uri      = aws_lambda_function.list_users.invoke_arn
  payload_format_version = "2.0"
}

resource "aws_apigatewayv2_integration" "update_user" {
  api_id           = aws_apigatewayv2_api.api.id
  integration_type = "AWS_PROXY"
  
  connection_type      = "INTERNET"
  description          = "Update user integration"
  integration_method   = "POST"
  integration_uri      = aws_lambda_function.update_user.invoke_arn
  payload_format_version = "2.0"
}

resource "aws_apigatewayv2_integration" "delete_user" {
  api_id           = aws_apigatewayv2_api.api.id
  integration_type = "AWS_PROXY"
  
  connection_type      = "INTERNET"
  description          = "Delete user integration"
  integration_method   = "POST"
  integration_uri      = aws_lambda_function.delete_user.invoke_arn
  payload_format_version = "2.0"
}

# API Gateway Routes
resource "aws_apigatewayv2_route" "create_user" {
  api_id    = aws_apigatewayv2_api.api.id
  route_key = "POST /users"
  target    = "integrations/${aws_apigatewayv2_integration.create_user.id}"
}

resource "aws_apigatewayv2_route" "get_user" {
  api_id    = aws_apigatewayv2_api.api.id
  route_key = "GET /users/{id}"
  target    = "integrations/${aws_apigatewayv2_integration.get_user.id}"
}

resource "aws_apigatewayv2_route" "list_users" {
  api_id    = aws_apigatewayv2_api.api.id
  route_key = "GET /users"
  target    = "integrations/${aws_apigatewayv2_integration.list_users.id}"
}

resource "aws_apigatewayv2_route" "update_user" {
  api_id    = aws_apigatewayv2_api.api.id
  route_key = "PUT /users/{id}"
  target    = "integrations/${aws_apigatewayv2_integration.update_user.id}"
}

resource "aws_apigatewayv2_route" "delete_user" {
  api_id    = aws_apigatewayv2_api.api.id
  route_key = "DELETE /users/{id}"
  target    = "integrations/${aws_apigatewayv2_integration.delete_user.id}"
}

# Outputs
output "api_endpoint" {
  description = "API Gateway endpoint"
  value       = aws_apigatewayv2_stage.api.invoke_url
}

output "dynamodb_table_name" {
  description = "DynamoDB table name"
  value       = aws_dynamodb_table.users.name
}

output "lambda_functions" {
  description = "Lambda function names"
  value = {
    create_user = aws_lambda_function.create_user.function_name
    get_user    = aws_lambda_function.get_user.function_name
    list_users  = aws_lambda_function.list_users.function_name
    update_user = aws_lambda_function.update_user.function_name
    delete_user = aws_lambda_function.delete_user.function_name
  }
}
```

DEPLOYMENT INSTRUCTIONS:

```bash
# 1. Create project structure
mkdir -p lambda/users
mkdir -p terraform

# 2. Create Lambda function files
# Place the JavaScript code in:
# - lambda/users/create.js
# - lambda/users/get.js
# - lambda/users/list.js
# - lambda/users/update.js
# - lambda/users/delete.js

# 3. Install Node.js dependencies (if needed)
cd lambda/users
npm init -y
npm install uuid
cd ../..

# 4. Initialize Terraform
cd terraform
terraform init

# 5. Review the plan
terraform plan

# 6. Deploy infrastructure
terraform apply

# 7. Get API endpoint
terraform output api_endpoint
# Output: https://abc123.execute-api.us-east-1.amazonaws.com/dev

# 8. Test the API
export API_ENDPOINT=$(terraform output -raw api_endpoint)

# Create user
curl -X POST $API_ENDPOINT/users \
  -H "Content-Type: application/json" \
  -d '{"email": "john@example.com", "name": "John Doe"}'

# List users
curl $API_ENDPOINT/users

# Get user
curl $API_ENDPOINT/users/{user-id}

# Update user
curl -X PUT $API_ENDPOINT/users/{user-id} \
  -H "Content-Type: application/json" \
  -d '{"email": "john.doe@example.com", "name": "John Doe Updated"}'

# Delete user
curl -X DELETE $API_ENDPOINT/users/{user-id}

# 9. Monitor logs
aws logs tail /aws/lambda/user-api-create-user-dev --follow

# 10. View metrics in CloudWatch
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Invocations \
  --dimensions Name=FunctionName,Value=user-api-create-user-dev \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 3600 \
  --statistics Sum

# 11. Clean up (when done)
terraform destroy
```

ALTERNATIVE: SERVERLESS FRAMEWORK

For simpler deployment, use Serverless Framework:

```yaml
# serverless.yml
service: user-api

provider:
  name: aws
  runtime: nodejs18.x
  region: us-east-1
  environment:
    USERS_TABLE: ${self:service}-users-${sls:stage}
  iam:
    role:
      statements:
        - Effect: Allow
          Action:
            - dynamodb:GetItem
            - dynamodb:PutItem
            - dynamodb:UpdateItem
            - dynamodb:DeleteItem
            - dynamodb:Scan
            - dynamodb:Query
          Resource:
            - arn:aws:dynamodb:${aws:region}:${aws:accountId}:table/${self:provider.environment.USERS_TABLE}
            - arn:aws:dynamodb:${aws:region}:${aws:accountId}:table/${self:provider.environment.USERS_TABLE}/index/*

functions:
  createUser:
    handler: users/create.handler
    events:
      - httpApi:
          path: /users
          method: post
  
  getUser:
    handler: users/get.handler
    events:
      - httpApi:
          path: /users/{id}
          method: get
  
  listUsers:
    handler: users/list.handler
    events:
      - httpApi:
          path: /users
          method: get
  
  updateUser:
    handler: users/update.handler
    events:
      - httpApi:
          path: /users/{id}
          method: put
  
  deleteUser:
    handler: users/delete.handler
    events:
      - httpApi:
          path: /users/{id}
          method: delete

resources:
  Resources:
    UsersTable:
      Type: AWS::DynamoDB::Table
      Properties:
        TableName: ${self:provider.environment.USERS_TABLE}
        BillingMode: PAY_PER_REQUEST
        AttributeDefinitions:
          - AttributeName: id
            AttributeType: S
          - AttributeName: email
            AttributeType: S
        KeySchema:
          - AttributeName: id
            KeyType: HASH
        GlobalSecondaryIndexes:
          - IndexName: EmailIndex
            KeySchema:
              - AttributeName: email
                KeyType: HASH
            Projection:
              ProjectionType: ALL

plugins:
  - serverless-offline

# Deploy with:
# npm install -g serverless
# serverless deploy

# Test locally:
# serverless offline
```

MONITORING AND DEBUGGING:

```bash
# View Lambda logs
aws logs tail /aws/lambda/user-api-create-user-dev --follow --format short

# Get function metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Duration \
  --dimensions Name=FunctionName,Value=user-api-create-user-dev \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average,Maximum

# Invoke function directly (for testing)
aws lambda invoke \
  --function-name user-api-create-user-dev \
  --payload '{"body": "{\"email\":\"test@example.com\",\"name\":\"Test User\"}"}' \
  response.json

cat response.json

# Check DynamoDB items
aws dynamodb scan --table-name user-api-users-dev

# Enable X-Ray tracing (add to Terraform)
resource "aws_lambda_function" "create_user" {
  # ... existing config
  
  tracing_config {
    mode = "Active"
  }
}

# View X-Ray traces
aws xray get-trace-summaries \
  --start-time $(date -u -d '1 hour ago' +%s) \
  --end-time $(date -u +%s)
```

LAMBDA BEST PRACTICES:

✓ Keep functions small and focused
✓ Initialize outside handler (cold start optimization)
✓ Reuse connections (database, HTTP)
✓ Use environment variables for configuration
✓ Handle errors gracefully
✓ Set appropriate timeouts
✓ Use dead letter queues for failures
✓ Monitor with CloudWatch
✓ Enable X-Ray for tracing
✓ Minimize dependencies
✓ Optimize memory allocation

LAMBDA PRICING:

Charges based on:
├─ Number of requests
├─ Duration (GB-seconds)
└─ Data transfer

Example:
├─ 1M requests/month: $0.20
├─ 128MB memory, 200ms duration
├─ 1M requests = 25,000 GB-seconds
└─ Cost: ~$0.20 + $0.42 = $0.62/month

Free tier:
├─ 1M requests/month
└─ 400,000 GB-seconds/month
```

### Serverless Patterns and Best Practices

```
┌────────────────────────────────────────────────────────────────┐
│         SERVERLESS PATTERNS & BEST PRACTICES                    │
└────────────────────────────────────────────────────────────────┘

COMMON SERVERLESS PATTERNS:

1. API BACKEND
   API Gateway → Lambda → DynamoDB
   
   Use for:
   ✓ REST APIs
   ✓ GraphQL APIs
   ✓ Mobile backends
   ✓ Single Page App backends

2. EVENT PROCESSING
   S3 → Lambda → Process → S3
   
   Use for:
   ✓ Image processing
   ✓ Video transcoding
   ✓ File transformation
   ✓ ETL pipelines

3. STREAM PROCESSING
   Kinesis → Lambda → Process → DynamoDB
   
   Use for:
   ✓ Real-time analytics
   ✓ Log processing
   ✓ IoT data processing
   ✓ Click stream analysis

4. SCHEDULED TASKS
   EventBridge → Lambda → Task
   
   Use for:
   ✓ Cron jobs
   ✓ Cleanup tasks
   ✓ Report generation
   ✓ Data backups

5. ASYNC WORKFLOWS
   API → SQS → Lambda → Process
   
   Use for:
   ✓ Order processing
   ✓ Email sending
   ✓ Batch jobs
   ✓ Long-running tasks

6. FAN-OUT PATTERN
   SNS → Lambda 1
       → Lambda 2
       → Lambda 3
   
   Use for:
   ✓ Notification systems
   ✓ Event broadcasting
   ✓ Parallel processing

SERVERLESS BEST PRACTICES:

1. FUNCTION DESIGN
   ✓ Single responsibility
   ✓ Stateless
   ✓ Idempotent (can retry safely)
   ✓ Small deployment package
   ✓ Fast cold start

2. ERROR HANDLING
   ✓ Use try-catch
   ✓ Log errors
   ✓ Dead letter queues
   ✓ Retry with exponential backoff
   ✓ Circuit breakers for external calls

3. PERFORMANCE
   ✓ Optimize memory allocation
   ✓ Reuse connections
   ✓ Initialize outside handler
   ✓ Use provisioned concurrency for critical functions
   ✓ Minimize dependencies

4. SECURITY
   ✓ Least privilege IAM roles
   ✓ Encrypt environment variables
   ✓ Use Secrets Manager for sensitive data
   ✓ Validate input
   ✓ Enable X-Ray tracing

5. COST OPTIMIZATION
   ✓ Right-size memory
   ✓ Reduce cold starts
   ✓ Use reserved concurrency wisely
   ✓ Clean up old logs
   ✓ Monitor costs with CloudWatch

6. MONITORING
   ✓ CloudWatch Logs
   ✓ CloudWatch Metrics
   ✓ X-Ray for distributed tracing
   ✓ Custom metrics
   ✓ Alarms for errors

SERVERLESS CHALLENGES:

✗ Cold starts (can be 100ms-5s)
✗ Debugging difficulty
✗ Vendor lock-in
✗ Local testing complexity
✗ 15-minute max execution
✗ Limited control over infrastructure
✗ Eventual consistency

WHEN TO USE SERVERLESS:

Use serverless when:
✓ Variable/unpredictable workload
✓ Event-driven architecture
✓ Fast time to market
✓ Small team
✓ Cost optimization important
✓ Don't want to manage servers

Don't use serverless when:
✗ Consistent heavy load (cheaper to use containers)
✗ Long-running processes
✗ Need full control
✗ Complex dependencies
✗ Strict latency requirements
✗ Vendor lock-in concern

HYBRID APPROACH:

Many organizations use both:
├─ Serverless for event processing
├─ Containers for core APIs
└─ Servers for databases

Example:
Core API (ECS) ←→ Lambda (image processing)
              ←→ Lambda (scheduled tasks)
              ←→ Lambda (webhooks)
```

---

## Chapter 6 Complete Summary

**Architectural Styles and Microservices - Full Review**

### **Part 1: Traditional Styles**
✅ Client-Server architecture (thin/thick/hybrid clients)  
✅ Layered/N-Tier patterns with separation of concerns  
✅ Monolithic architecture and when it makes sense  
✅ Service-Oriented Architecture (SOA) with ESB

### **Part 2: Microservices Fundamentals**
✅ Microservices principles and characteristics  
✅ Domain-Driven Design (bounded contexts, aggregates)  
✅ Service interaction (synchronous vs asynchronous)  
✅ Choreography vs orchestration

### **Part 3: Core Components**
✅ Service Discovery (AWS Cloud Map, Consul, Kubernetes)  
✅ Load Balancing algorithms and patterns  
✅ API Gateway for routing and management  
✅ API Gateway vs Load Balancer comparison

### **Part 4: Design Patterns**
✅ Database per Service pattern  
✅ Circuit Breaker for fault tolerance  
✅ SAGA pattern for distributed transactions  
✅ CQRS for read/write separation  
✅ Event Sourcing for audit trails  
✅ Aggregator and BFF patterns

### **Part 5: Migration**
✅ SOA vs Microservices comparison  
✅ Monolith to microservices migration process  
✅ Decomposition strategies  
✅ Strangler Pattern for gradual replacement

### **Part 6: Serverless**
✅ Serverless concepts and AWS Lambda  
✅ API Gateway integration  
✅ Event-driven patterns  
✅ Serverless best practices and use cases

**Key Architectural Decisions:**
- **Monolith** → Small team, MVP, unclear requirements
- **Microservices** → Large team, need independent deployment, complex domain
- **Serverless** → Variable workload, event-driven, minimal ops overhead
- **Hybrid** → Use multiple approaches based on specific needs

**Next Chapter:**
Chapter 7: Security - Authentication, Authorization, and Data Protection
