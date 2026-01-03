# Chapter 9: Reliability
## Part 2: Monitoring & Observability

### Introduction to Monitoring

```
┌────────────────────────────────────────────────────────────────┐
│                    MONITORING & OBSERVABILITY                   │
└────────────────────────────────────────────────────────────────┘

MONITORING = Track system health and performance

REAL-WORLD ANALOGY:

Car Dashboard:
├─ Speedometer (metrics): Current speed
├─ Fuel gauge (metrics): Remaining fuel
├─ Check engine light (alerts): Something wrong
├─ GPS (tracing): Where you've been
└─ Black box (logs): Detailed history

WITHOUT MONITORING:
├─ Don't know when system is down
├─ Users report problems before you
├─ No idea what caused the issue
└─ Can't optimize performance

WITH MONITORING:
├─ Detect issues immediately
├─ Fix before users notice
├─ Understand root causes
└─ Optimize based on data

THREE PILLARS OF OBSERVABILITY:

1. METRICS (What happened?)
   Numerical measurements over time
   
   Examples:
   ├─ CPU usage: 45%
   ├─ Response time: 250ms
   ├─ Request rate: 1000/sec
   └─ Error rate: 0.5%

2. LOGS (What exactly happened?)
   Event records with details
   
   Examples:
   ├─ "User 123 logged in"
   ├─ "Database query took 2.5s"
   └─ "Error: Connection timeout"

3. TRACES (Where did time go?)
   Request path through system
   
   Example:
   API Request → Load Balancer (5ms) 
              → App Server (100ms)
              → Database (80ms)
              → App Server (15ms)
              → Response (200ms total)

MONITORING VS OBSERVABILITY:

MONITORING:
├─ "Is the system working?"
├─ Predefined dashboards
├─ Known failure modes
└─ Answer expected questions

OBSERVABILITY:
├─ "Why is the system failing?"
├─ Ad-hoc queries
├─ Unknown failure modes
└─ Answer unexpected questions

WHAT TO MONITOR:

1. INFRASTRUCTURE
   ├─ CPU, Memory, Disk, Network
   ├─ Server health
   └─ Resource utilization

2. APPLICATION
   ├─ Request rate
   ├─ Response time
   ├─ Error rate
   └─ Throughput

3. BUSINESS
   ├─ Revenue
   ├─ Active users
   ├─ Conversions
   └─ Feature usage

4. USER EXPERIENCE
   ├─ Page load time
   ├─ API latency
   ├─ Error messages
   └─ Success rate

GOLDEN SIGNALS (Google SRE):

1. LATENCY
   How long requests take
   
2. TRAFFIC
   How much demand
   
3. ERRORS
   Rate of failures
   
4. SATURATION
   How full the system is

USE Method (Infrastructure):

1. UTILIZATION
   % of resource used
   
2. SATURATION
   Amount of queued work
   
3. ERRORS
   Error count/rate

RED Method (Services):

1. RATE
   Requests per second
   
2. ERRORS
   Failed requests
   
3. DURATION
   Request latency
```

### CloudWatch Metrics

```
┌────────────────────────────────────────────────────────────────┐
│              AWS CLOUDWATCH METRICS                             │
└────────────────────────────────────────────────────────────────┘

CloudWatch = AWS monitoring service

METRIC TYPES:

1. STANDARD METRICS (Free)
   AWS services automatically publish
   5-minute granularity
   
   Examples:
   ├─ EC2: CPU, Network, Disk
   ├─ RDS: Connections, Queries
   ├─ Lambda: Invocations, Duration
   └─ ALB: Request count, Target health

2. DETAILED METRICS (Paid)
   1-minute granularity
   More frequent updates

3. CUSTOM METRICS (Paid)
   Your application metrics
   1-second to 1-minute granularity

```javascript
const AWS = require('aws-sdk');
const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });

// Publish custom metric
async function publishMetric(namespace, metricName, value, unit) {
    const params = {
        Namespace: namespace,
        MetricData: [
            {
                MetricName: metricName,
                Value: value,
                Unit: unit, // 'Seconds', 'Bytes', 'Count', 'Percent', etc.
                Timestamp: new Date(),
                Dimensions: [
                    {
                        Name: 'Environment',
                        Value: 'production'
                    },
                    {
                        Name: 'Service',
                        Value: 'api'
                    }
                ]
            }
        ]
    };
    
    await cloudwatch.putMetricData(params).promise();
}

// Publish multiple metrics at once (more efficient)
async function publishMetrics(namespace, metrics) {
    const params = {
        Namespace: namespace,
        MetricData: metrics.map(metric => ({
            MetricName: metric.name,
            Value: metric.value,
            Unit: metric.unit,
            Timestamp: new Date(),
            Dimensions: metric.dimensions || []
        }))
    };
    
    await cloudwatch.putMetricData(params).promise();
}

// Application metrics middleware
const express = require('express');
const app = express();

// Track request metrics
app.use(async (req, res, next) => {
    const start = Date.now();
    
    // Continue processing
    res.on('finish', async () => {
        const duration = Date.now() - start;
        const statusCode = res.statusCode;
        
        // Publish metrics
        await publishMetrics('MyApp', [
            {
                name: 'RequestDuration',
                value: duration,
                unit: 'Milliseconds',
                dimensions: [
                    { Name: 'Path', Value: req.path },
                    { Name: 'Method', Value: req.method }
                ]
            },
            {
                name: 'RequestCount',
                value: 1,
                unit: 'Count',
                dimensions: [
                    { Name: 'StatusCode', Value: statusCode.toString() }
                ]
            }
        ]);
    });
    
    next();
});

// Business metrics
app.post('/orders', async (req, res) => {
    const order = await createOrder(req.body);
    
    // Track business metric
    await publishMetric('MyApp', 'OrderCreated', 1, 'Count');
    await publishMetric('MyApp', 'OrderValue', order.total, 'None');
    
    res.json(order);
});

// Error tracking
app.use((err, req, res, next) => {
    console.error(err);
    
    // Track error metric
    publishMetric('MyApp', 'ErrorCount', 1, 'Count').catch(console.error);
    
    res.status(500).json({ error: 'Internal server error' });
});

app.listen(3000);
```

METRIC STATISTICS:

```javascript
// Get metric statistics
async function getMetricStats(namespace, metricName, startTime, endTime) {
    const params = {
        Namespace: namespace,
        MetricName: metricName,
        StartTime: startTime,
        EndTime: endTime,
        Period: 300, // 5 minutes
        Statistics: ['Average', 'Sum', 'Maximum', 'Minimum', 'SampleCount'],
        Dimensions: [
            {
                Name: 'Environment',
                Value: 'production'
            }
        ]
    };
    
    const result = await cloudwatch.getMetricStatistics(params).promise();
    
    console.log(`${metricName} statistics:`);
    result.Datapoints.forEach(point => {
        console.log(`  ${point.Timestamp}: avg=${point.Average}, max=${point.Maximum}, min=${point.Minimum}`);
    });
    
    return result.Datapoints;
}

// Get EC2 CPU utilization
async function getEC2CPU(instanceId) {
    const params = {
        Namespace: 'AWS/EC2',
        MetricName: 'CPUUtilization',
        Dimensions: [
            {
                Name: 'InstanceId',
                Value: instanceId
            }
        ],
        StartTime: new Date(Date.now() - 3600000), // Last hour
        EndTime: new Date(),
        Period: 300,
        Statistics: ['Average']
    };
    
    const result = await cloudwatch.getMetricStatistics(params).promise();
    return result.Datapoints;
}

// Get RDS metrics
async function getRDSMetrics(dbInstanceId) {
    const metrics = [
        'CPUUtilization',
        'DatabaseConnections',
        'FreeableMemory',
        'ReadLatency',
        'WriteLatency',
        'ReadIOPS',
        'WriteIOPS'
    ];
    
    for (const metricName of metrics) {
        const params = {
            Namespace: 'AWS/RDS',
            MetricName: metricName,
            Dimensions: [
                {
                    Name: 'DBInstanceIdentifier',
                    Value: dbInstanceId
                }
            ],
            StartTime: new Date(Date.now() - 3600000),
            EndTime: new Date(),
            Period: 300,
            Statistics: ['Average', 'Maximum']
        };
        
        const result = await cloudwatch.getMetricStatistics(params).promise();
        console.log(`${metricName}:`, result.Datapoints);
    }
}

// Usage
(async () => {
    // Publish custom metrics
    await publishMetric('MyApp', 'ActiveUsers', 1543, 'Count');
    await publishMetric('MyApp', 'APIResponseTime', 234, 'Milliseconds');
    
    // Get metrics
    await getMetricStats('MyApp', 'RequestDuration', 
        new Date(Date.now() - 86400000), 
        new Date()
    );
    
    // Get AWS service metrics
    await getEC2CPU('i-0123456789');
    await getRDSMetrics('mydb-instance');
})();
```

METRIC MATH:

```javascript
// Create calculated metrics using metric math
async function createMetricMath() {
    // Calculate error rate: errors / total requests
    const params = {
        MetricDataQueries: [
            {
                Id: 'errorRate',
                Expression: 'm1 / m2 * 100',
                Label: 'Error Rate %'
            },
            {
                Id: 'm1',
                MetricStat: {
                    Metric: {
                        Namespace: 'MyApp',
                        MetricName: 'ErrorCount',
                        Dimensions: []
                    },
                    Period: 300,
                    Stat: 'Sum'
                },
                ReturnData: false
            },
            {
                Id: 'm2',
                MetricStat: {
                    Metric: {
                        Namespace: 'MyApp',
                        MetricName: 'RequestCount',
                        Dimensions: []
                    },
                    Period: 300,
                    Stat: 'Sum'
                },
                ReturnData: false
            }
        ],
        StartTime: new Date(Date.now() - 3600000),
        EndTime: new Date()
    };
    
    const result = await cloudwatch.getMetricData(params).promise();
    console.log('Error Rate:', result.MetricDataResults[0].Values);
}
```

CLOUDWATCH DASHBOARDS:

```terraform
# cloudwatch-dashboard.tf

resource "aws_cloudwatch_dashboard" "main" {
  dashboard_name = "${var.environment}-MyApp-Dashboard"

  dashboard_body = jsonencode({
    widgets = [
      {
        type = "metric"
        x    = 0
        y    = 0
        width = 12
        height = 6
        properties = {
          metrics = [
            ["AWS/EC2", "CPUUtilization", { stat = "Average" }]
          ]
          period = 300
          stat   = "Average"
          region = "us-east-1"
          title  = "EC2 CPU Utilization"
          yAxis = {
            left = {
              min = 0
              max = 100
            }
          }
        }
      },
      {
        type = "metric"
        x    = 12
        y    = 0
        width = 12
        height = 6
        properties = {
          metrics = [
            ["MyApp", "RequestDuration", { stat = "Average" }],
            [".", ".", { stat = "p99" }]
          ]
          period = 300
          stat   = "Average"
          region = "us-east-1"
          title  = "API Response Time"
        }
      },
      {
        type = "metric"
        x    = 0
        y    = 6
        width = 12
        height = 6
        properties = {
          metrics = [
            ["MyApp", "ErrorCount", { stat = "Sum", color = "#d62728" }],
            ["MyApp", "RequestCount", { stat = "Sum", color = "#2ca02c" }]
          ]
          period = 300
          stat   = "Sum"
          region = "us-east-1"
          title  = "Requests and Errors"
        }
      },
      {
        type = "log"
        x    = 12
        y    = 6
        width = 12
        height = 6
        properties = {
          query  = "SOURCE '/aws/lambda/my-function' | fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 20"
          region = "us-east-1"
          title  = "Recent Errors"
        }
      }
    ]
  })
}

output "dashboard_arn" {
  description = "ARN of the CloudWatch dashboard"
  value       = aws_cloudwatch_dashboard.main.dashboard_arn
}
```

CLOUDWATCH BEST PRACTICES:

✓ Use custom metrics for business KPIs
✓ Add dimensions for filtering
✓ Use metric math for calculations
✓ Create dashboards for key metrics
✓ Monitor golden signals (latency, traffic, errors, saturation)
✓ Set up alarms (covered next section)
✓ Use high-resolution metrics for critical services
✗ Don't publish too many metrics (cost)
✗ Don't use unique dimension values (cardinality)
✗ Don't forget to monitor business metrics
```

### CloudWatch Alarms

```
┌────────────────────────────────────────────────────────────────┐
│              CLOUDWATCH ALARMS                                  │
└────────────────────────────────────────────────────────────────┘

Alarms = Automated notifications when metrics cross thresholds

ALARM STATES:

OK: Metric within threshold
ALARM: Metric breached threshold
INSUFFICIENT_DATA: Not enough data

```terraform
# cloudwatch-alarms.tf

# Variables
variable "instance_id" {
  description = "EC2 instance ID for monitoring"
  type        = string
}

variable "alert_email" {
  description = "Email address for CloudWatch alerts"
  type        = string
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "production"
}

# SNS Topic for Alerts
resource "aws_sns_topic" "cloudwatch_alerts" {
  name = "${var.environment}-cloudwatch-alerts"

  tags = {
    Purpose     = "CloudWatch Alarms"
    Environment = var.environment
  }
}

resource "aws_sns_topic_subscription" "email_alerts" {
  topic_arn = aws_sns_topic.cloudwatch_alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

# High CPU Alarm
resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "High-CPU-${var.instance_id}"
  alarm_description   = "Alert when CPU exceeds 80%"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  treat_missing_data  = "notBreaching"

  dimensions = {
    InstanceId = var.instance_id
  }

  alarm_actions = [aws_sns_topic.cloudwatch_alerts.arn]
  ok_actions    = [aws_sns_topic.cloudwatch_alerts.arn]

  tags = {
    Environment = var.environment
  }
}

# High Error Rate Alarm (using metric math)
resource "aws_cloudwatch_metric_alarm" "high_error_rate" {
  alarm_name          = "High-Error-Rate"
  alarm_description   = "Alert when error rate exceeds 5%"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  threshold           = 5
  treat_missing_data  = "notBreaching"

  metric_query {
    id          = "errorRate"
    expression  = "m1 / m2 * 100"
    label       = "Error Rate"
    return_data = true
  }

  metric_query {
    id = "m1"
    metric {
      metric_name = "ErrorCount"
      namespace   = "MyApp"
      period      = 300
      stat        = "Sum"
    }
    return_data = false
  }

  metric_query {
    id = "m2"
    metric {
      metric_name = "RequestCount"
      namespace   = "MyApp"
      period      = 300
      stat        = "Sum"
    }
    return_data = false
  }

  alarm_actions = [aws_sns_topic.cloudwatch_alerts.arn]

  tags = {
    Environment = var.environment
  }
}

# High Latency Alarm (P99)
resource "aws_cloudwatch_metric_alarm" "high_latency_p99" {
  alarm_name          = "High-Latency-P99"
  alarm_description   = "Alert when p99 latency exceeds 1 second"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 3
  metric_name         = "RequestDuration"
  namespace           = "MyApp"
  period              = 300
  extended_statistic  = "p99"
  threshold           = 1000
  treat_missing_data  = "notBreaching"

  alarm_actions = [aws_sns_topic.cloudwatch_alerts.arn]

  tags = {
    Environment = var.environment
  }
}

# Low Disk Space Alarm
resource "aws_cloudwatch_metric_alarm" "low_disk_space" {
  alarm_name          = "Low-Disk-Space-${var.instance_id}"
  alarm_description   = "Alert when disk usage exceeds 85%"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "disk_used_percent"
  namespace           = "CWAgent"
  period              = 300
  statistic           = "Average"
  threshold           = 85

  dimensions = {
    InstanceId = var.instance_id
    path       = "/"
  }

  alarm_actions = [aws_sns_topic.cloudwatch_alerts.arn]

  tags = {
    Environment = var.environment
  }
}

# Composite Alarm (High CPU AND High Error Rate)
resource "aws_cloudwatch_composite_alarm" "critical_system_health" {
  alarm_name          = "Critical-System-Health"
  alarm_description   = "High CPU AND High Error Rate"
  actions_enabled     = true
  alarm_rule          = "ALARM(${aws_cloudwatch_metric_alarm.high_cpu.alarm_name}) AND ALARM(${aws_cloudwatch_metric_alarm.high_error_rate.alarm_name})"
  
  alarm_actions = [aws_sns_topic.cloudwatch_alerts.arn]

  tags = {
    Environment = var.environment
  }
}

# Anomaly Detection for Request Count
resource "aws_cloudwatch_metric_alarm" "request_count_anomaly" {
  alarm_name          = "Request-Count-Anomaly"
  alarm_description   = "Alert on unusual request patterns"
  comparison_operator = "LessThanLowerOrGreaterThanUpperThreshold"
  evaluation_periods  = 2
  threshold_metric_id = "ad1"
  treat_missing_data  = "notBreaching"

  metric_query {
    id          = "m1"
    return_data = true
    metric {
      metric_name = "RequestCount"
      namespace   = "MyApp"
      period      = 300
      stat        = "Sum"
    }
  }

  metric_query {
    id          = "ad1"
    expression  = "ANOMALY_DETECTION_BAND(m1, 2)"
    label       = "RequestCount (expected)"
    return_data = true
  }

  alarm_actions = [aws_sns_topic.cloudwatch_alerts.arn]

  tags = {
    Environment = var.environment
  }
}

# Outputs
output "sns_topic_arn" {
  description = "ARN of the CloudWatch alerts SNS topic"
  value       = aws_sns_topic.cloudwatch_alerts.arn
}

output "alarm_names" {
  description = "Names of created CloudWatch alarms"
  value = [
    aws_cloudwatch_metric_alarm.high_cpu.alarm_name,
    aws_cloudwatch_metric_alarm.high_error_rate.alarm_name,
    aws_cloudwatch_metric_alarm.high_latency_p99.alarm_name,
    aws_cloudwatch_metric_alarm.low_disk_space.alarm_name,
    aws_cloudwatch_composite_alarm.critical_system_health.alarm_name,
    aws_cloudwatch_metric_alarm.request_count_anomaly.alarm_name
  ]
}
```

```javascript
const AWS = require('aws-sdk');
const sns = new AWS.SNS({ region: 'us-east-1' })

// Handle alarm notifications with Lambda
exports.handleAlarm = async (event) => {
    const message = JSON.parse(event.Records[0].Sns.Message);
    
    const alarmName = message.AlarmName;
    const newState = message.NewStateValue;
    const reason = message.NewStateReason;
    const timestamp = message.StateChangeTime;
    
    console.log(`Alarm: ${alarmName}`);
    console.log(`State: ${newState}`);
    console.log(`Reason: ${reason}`);
    console.log(`Time: ${timestamp}`);
    
    if (newState === 'ALARM') {
        // Send to Slack, PagerDuty, etc.
        await sendToSlack({
            text: `🚨 *ALARM*: ${alarmName}`,
            attachments: [
                {
                    color: 'danger',
                    fields: [
                        { title: 'Reason', value: reason, short: false },
                        { title: 'Time', value: timestamp, short: true }
                    ]
                }
            ]
        });
        
        // Create incident ticket
        await createIncident({
            title: `CloudWatch Alarm: ${alarmName}`,
            description: reason,
            severity: 'high'
        });
    }
    
    if (newState === 'OK') {
        // Notify resolution
        await sendToSlack({
            text: `✅ *RESOLVED*: ${alarmName}`,
            attachments: [
                {
                    color: 'good',
                    text: 'Alarm returned to normal state'
                }
            ]
        });
    }
};

ALARM BEST PRACTICES:

✓ Alert on symptoms, not causes
✓ Set meaningful thresholds
✓ Use multiple evaluation periods (avoid flapping)
✓ Separate notification channels (critical vs warning)
✓ Test alarms regularly
✓ Document response procedures
✓ Use composite alarms for complex conditions
✓ Enable anomaly detection for dynamic thresholds
✗ Don't create too many alarms (alert fatigue)
✗ Don't use same threshold for all environments
✗ Don't ignore alarms
✗ Don't alert on every metric
```

### CloudWatch Logs

```
┌────────────────────────────────────────────────────────────────┐
│              CLOUDWATCH LOGS                                    │
└────────────────────────────────────────────────────────────────┘

Logs = Detailed event records

LOG STRUCTURE:

Log Group: /aws/lambda/my-function
├─ Log Stream: 2024/01/01/[$LATEST]abc123
│  ├─ Log Event: "START RequestId: 123"
│  ├─ Log Event: "User 456 logged in"
│  └─ Log Event: "END RequestId: 123"
└─ Log Stream: 2024/01/01/[$LATEST]def456

```terraform
# cloudwatch-logs.tf

variable "log_retention_days" {
  description = "Number of days to retain CloudWatch logs"
  type        = number
  default     = 30
}

# Log Group for Application
resource "aws_cloudwatch_log_group" "myapp_api" {
  name              = "/myapp/api"
  retention_in_days = var.log_retention_days

  tags = {
    Environment = var.environment
    Application = "myapp"
  }
}

# Metric Filter for 500 Errors
resource "aws_cloudwatch_log_metric_filter" "error_500" {
  name           = "500-errors"
  log_group_name = aws_cloudwatch_log_group.myapp_api.name
  pattern        = "[time, request_id, level = ERROR, status_code = 500, ...]"

  metric_transformation {
    name          = "500Errors"
    namespace     = "MyApp/Errors"
    value         = "1"
    default_value = 0
    unit          = "Count"
  }
}

# Metric Filter for Request Duration
resource "aws_cloudwatch_log_metric_filter" "request_duration" {
  name           = "request-duration"
  log_group_name = aws_cloudwatch_log_group.myapp_api.name
  pattern        = "[time, request_id, level, type = request, duration, ...]"

  metric_transformation {
    name      = "RequestDuration"
    namespace = "MyApp/Performance"
    value     = "$duration"
    unit      = "Milliseconds"
  }
}

# Outputs
output "log_group_name" {
  description = "Name of the CloudWatch log group"
  value       = aws_cloudwatch_log_group.myapp_api.name
}

output "log_group_arn" {
  description = "ARN of the CloudWatch log group"
  value       = aws_cloudwatch_log_group.myapp_api.arn
}
```

```javascript
const AWS = require('aws-sdk');
const cloudwatchlogs = new AWS.CloudWatchLogs({ region: 'us-east-1' });

// Write logs to CloudWatch
class CloudWatchLogger {
    constructor(logGroupName, logStreamName) {
        this.logGroupName = logGroupName;
        this.logStreamName = logStreamName;
        this.sequenceToken = null;
        this.buffer = [];
        this.flushInterval = 5000; // Flush every 5 seconds
        
        this.initialize();
    }
    
    async initialize() {
        // Create log stream (log group created by Terraform)
        try {
            await cloudwatchlogs.createLogStream({
                logGroupName: this.logGroupName,
                logStreamName: this.logStreamName
            }).promise();
        } catch (error) {
            if (error.code !== 'ResourceAlreadyExistsException') {
                throw error;
            }
        }
        
        // Start flush timer
        setInterval(() => this.flush(), this.flushInterval);
    }
    
    log(message, level = 'INFO') {
        const logEvent = {
            message: JSON.stringify({
                timestamp: new Date().toISOString(),
                level: level,
                message: message
            }),
            timestamp: Date.now()
        };
        
        this.buffer.push(logEvent);
        
        // Flush if buffer is large
        if (this.buffer.length >= 100) {
            this.flush();
        }
    }
    
    async flush() {
        if (this.buffer.length === 0) {
            return;
        }
        
        const events = this.buffer.splice(0, this.buffer.length);
        
        try {
            const params = {
                logGroupName: this.logGroupName,
                logStreamName: this.logStreamName,
                logEvents: events
            };
            
            if (this.sequenceToken) {
                params.sequenceToken = this.sequenceToken;
            }
            
            const result = await cloudwatchlogs.putLogEvents(params).promise();
            this.sequenceToken = result.nextSequenceToken;
        } catch (error) {
            console.error('Failed to write logs:', error);
            // Re-add events to buffer
            this.buffer.unshift(...events);
        }
    }
    
    info(message) {
        this.log(message, 'INFO');
    }
    
    warn(message) {
        this.log(message, 'WARN');
    }
    
    error(message) {
        this.log(message, 'ERROR');
    }
}

// Usage with Express
const express = require('express');
const app = express();

const logger = new CloudWatchLogger('/myapp/api', 'production');

// Request logging middleware
app.use((req, res, next) => {
    const start = Date.now();
    
    res.on('finish', () => {
        const duration = Date.now() - start;
        
        logger.info({
            type: 'request',
            method: req.method,
            path: req.path,
            statusCode: res.statusCode,
            duration: duration,
            ip: req.ip,
            userAgent: req.headers['user-agent']
        });
    });
    
    next();
});

// Application logs
app.get('/users/:id', async (req, res) => {
    const userId = req.params.id;
    
    logger.info({ message: 'Fetching user', userId });
    
    try {
        const user = await getUser(userId);
        res.json(user);
    } catch (error) {
        logger.error({
            message: 'Failed to fetch user',
            userId,
            error: error.message,
            stack: error.stack
        });
        
        res.status(500).json({ error: 'Internal server error' });
    }
});

app.listen(3000);
```

STRUCTURED LOGGING:

```javascript
// Winston logger with CloudWatch transport
const winston = require('winston');
const WinstonCloudWatch = require('winston-cloudwatch');

const logger = winston.createLogger({
    level: 'info',
    format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.errors({ stack: true }),
        winston.format.json()
    ),
    defaultMeta: {
        service: 'api',
        environment: 'production'
    },
    transports: [
        // Console transport
        new winston.transports.Console({
            format: winston.format.combine(
                winston.format.colorize(),
                winston.format.simple()
            )
        }),
        
        // CloudWatch transport
        new WinstonCloudWatch({
            logGroupName: '/myapp/api',
            logStreamName: () => {
                const date = new Date().toISOString().split('T')[0];
                return `${date}/production`;
            },
            awsRegion: 'us-east-1',
            jsonMessage: true
        })
    ]
});

// Usage
logger.info('User logged in', { userId: 123, email: 'user@example.com' });
logger.warn('High memory usage', { usage: 85 });
logger.error('Database connection failed', { 
    error: 'Connection timeout',
    host: 'db.example.com',
    port: 5432
});

// Request context logging
app.use((req, res, next) => {
    // Add request ID
    req.id = require('crypto').randomUUID();
    
    // Create child logger with request context
    req.logger = logger.child({
        requestId: req.id,
        method: req.method,
        path: req.path,
        ip: req.ip
    });
    
    req.logger.info('Request started');
    next();
});

app.get('/users/:id', async (req, res) => {
    req.logger.info('Fetching user', { userId: req.params.id });
    
    const user = await getUser(req.params.id);
    
    req.logger.info('User fetched successfully');
    res.json(user);
});
```

LOG INSIGHTS QUERIES:

```javascript
// Query logs using CloudWatch Insights
async function queryLogs(logGroupName, queryString, startTime, endTime) {
    // Start query
    const startQueryResult = await cloudwatchlogs.startQuery({
        logGroupName: logGroupName,
        startTime: Math.floor(startTime.getTime() / 1000),
        endTime: Math.floor(endTime.getTime() / 1000),
        queryString: queryString
    }).promise();
    
    const queryId = startQueryResult.queryId;
    
    // Wait for query to complete
    let status = 'Running';
    let results;
    
    while (status === 'Running' || status === 'Scheduled') {
        await new Promise(resolve => setTimeout(resolve, 1000));
        
        const result = await cloudwatchlogs.getQueryResults({
            queryId: queryId
        }).promise();
        
        status = result.status;
        results = result.results;
    }
    
    return results;
}

// Example queries
async function runLogQueries() {
    const logGroup = '/myapp/api';
    const startTime = new Date(Date.now() - 3600000); // Last hour
    const endTime = new Date();
    
    // 1. Count errors
    const errorCount = await queryLogs(
        logGroup,
        `fields @timestamp, @message
         | filter level = "ERROR"
         | stats count() as errorCount`,
        startTime,
        endTime
    );
    console.log('Error count:', errorCount);
    
    // 2. Top 10 slowest requests
    const slowRequests = await queryLogs(
        logGroup,
        `fields @timestamp, path, duration
         | filter type = "request"
         | sort duration desc
         | limit 10`,
        startTime,
        endTime
    );
    console.log('Slowest requests:', slowRequests);
    
    // 3. Error rate by endpoint
    const errorsByEndpoint = await queryLogs(
        logGroup,
        `fields path, statusCode
         | filter statusCode >= 500
         | stats count() as errors by path
         | sort errors desc`,
        startTime,
        endTime
    );
    console.log('Errors by endpoint:', errorsByEndpoint);
    
    // 4. P99 latency
    const p99Latency = await queryLogs(
        logGroup,
        `fields duration
         | filter type = "request"
         | stats pct(duration, 99) as p99`,
        startTime,
        endTime
    );
    console.log('P99 latency:', p99Latency);
    
    // 5. Find specific error
    const specificErrors = await queryLogs(
        logGroup,
        `fields @timestamp, @message, userId, error
         | filter message like /database connection/
         | sort @timestamp desc
         | limit 20`,
        startTime,
        endTime
    );
    console.log('Database connection errors:', specificErrors);
}
```

CLOUDWATCH LOGS BEST PRACTICES:

✓ Use structured logging (JSON)
✓ Include correlation IDs
✓ Set retention policies
✓ Use metric filters for alerts
✓ Query with Log Insights
✓ Buffer logs before sending
✓ Include context (user, request ID, etc.)
✓ Log errors with stack traces
✗ Don't log sensitive data (passwords, tokens)
✗ Don't log too verbosely (cost)
✗ Don't forget to rotate logs
✗ Don't use unstructured messages
```

### AWS X-Ray Distributed Tracing

```
┌────────────────────────────────────────────────────────────────┐
│              AWS X-RAY                                          │
└────────────────────────────────────────────────────────────────┘

X-Ray = Distributed tracing service

TRACING CONCEPTS:

TRACE: End-to-end request path
├─ SEGMENT: Work done by single service
│  ├─ SUBSEGMENT: Work within segment (DB call, HTTP call)
│  └─ ANNOTATIONS: Indexed key-value pairs
└─ METADATA: Non-indexed data

Example trace:
API Request (200ms total)
├─ API Gateway (5ms)
├─ Lambda Function (195ms)
│  ├─ DynamoDB Query (50ms)
│  ├─ External API Call (120ms)
│  └─ S3 GetObject (20ms)
└─ Response (5ms)

```javascript
const AWSXRay = require('aws-xray-sdk');
const AWS = AWSXRay.captureAWS(require('aws-sdk'));
const express = require('express');
const http = require('http');

// Enable X-Ray for Express
const app = express();
app.use(AWSXRay.express.openSegment('MyApp'));

// Database calls automatically traced
const { Pool } = require('pg');
const pool = new Pool({
    host: 'localhost',
    database: 'myapp'
});

app.get('/users/:id', async (req, res) => {
    const userId = req.params.id;
    
    // Create subsegment for database query
    const segment = AWSXRay.getSegment();
    const subsegment = segment.addNewSubsegment('database-query');
    
    try {
        subsegment.addAnnotation('userId', userId);
        subsegment.addAnnotation('query', 'getUser');
        
        const result = await pool.query(
            'SELECT * FROM users WHERE id = $1',
            [userId]
        );
        
        subsegment.addMetadata('rowCount', result.rows.length);
        subsegment.close();
        
        res.json(result.rows[0]);
    } catch (error) {
        subsegment.addError(error);
        subsegment.close();
        throw error;
    }
});

// HTTP calls automatically traced
app.get('/user-posts/:id', async (req, res) => {
    const userId = req.params.id;
    
    // Call another service
    const subsegment = AWSXRay.getSegment().addNewSubsegment('posts-service');
    
    try {
        const response = await new Promise((resolve, reject) => {
            http.get(`http://posts-service/users/${userId}/posts`, (res) => {
                let data = '';
                res.on('data', chunk => data += chunk);
                res.on('end', () => resolve(JSON.parse(data)));
            }).on('error', reject);
        });
        
        subsegment.close();
        res.json(response);
    } catch (error) {
        subsegment.addError(error);
        subsegment.close();
        throw error;
    }
});

// AWS SDK calls automatically traced
const s3 = new AWS.S3();

app.get('/files/:key', async (req, res) => {
    // S3 call is automatically traced
    const result = await s3.getObject({
        Bucket: 'my-bucket',
        Key: req.params.key
    }).promise();
    
    res.send(result.Body);
});

app.use(AWSXRay.express.closeSegment());

app.listen(3000);
```

CUSTOM TRACING:

```javascript
// Manual segment creation
async function processOrder(orderId) {
    const segment = new AWSXRay.Segment('process-order');
    
    segment.addAnnotation('orderId', orderId);
    segment.addAnnotation('service', 'order-processor');
    
    try {
        // Validate order
        const validateSub = segment.addNewSubsegment('validate-order');
        await validateOrder(orderId);
        validateSub.close();
        
        // Charge payment
        const paymentSub = segment.addNewSubsegment('charge-payment');
        paymentSub.addAnnotation('paymentProvider', 'stripe');
        const charge = await chargePayment(orderId);
        paymentSub.addMetadata('chargeId', charge.id);
        paymentSub.close();
        
        // Send notification
        const notifySub = segment.addNewSubsegment('send-notification');
        await sendNotification(orderId);
        notifySub.close();
        
        segment.close();
        return { success: true };
    } catch (error) {
        segment.addError(error);
        segment.close();
        throw error;
    }
}

// Capture async operations
AWSXRay.captureAsyncFunc('process-batch', async (subsegment) => {
    const items = await fetchItems();
    
    subsegment.addAnnotation('itemCount', items.length);
    
    for (const item of items) {
        await processItem(item);
    }
    
    subsegment.close();
});
```

X-RAY SAMPLING:

```javascript
// Custom sampling rules
const samplingRules = {
    version: 2,
    default: {
        fixed_target: 1,      // Always sample 1 req/sec
        rate: 0.1             // Sample 10% of additional requests
    },
    rules: [
        {
            description: 'High priority endpoints',
            service_name: 'MyApp',
            http_method: '*',
            url_path: '/api/orders/*',
            fixed_target: 1,
            rate: 1.0          // Sample 100%
        },
        {
            description: 'Health checks',
            service_name: 'MyApp',
            http_method: 'GET',
            url_path: '/health',
            fixed_target: 0,
            rate: 0.0          // Don't sample
        }
    ]
};

// Apply sampling rules
AWSXRay.middleware.setSamplingRules(samplingRules);
```

X-RAY SERVICE MAP:

Service map shows how services connect:

```
[Client] → [ALB] → [API Service]
                        ↓
                    [DynamoDB]
                        ↓
                   [Lambda Function]
                        ↓
                    [S3 Bucket]
```

QUERY TRACES:

```javascript
const xray = new AWS.XRay({ region: 'us-east-1' });

// Get trace summaries
async function getTraceSummaries(startTime, endTime) {
    const params = {
        StartTime: startTime,
        EndTime: endTime,
        FilterExpression: 'service("MyApp") AND responsetime > 1' // Traces over 1 second
    };
    
    const result = await xray.getTraceSummaries(params).promise();
    
    console.log('Slow traces:');
    for (const summary of result.TraceSummaries) {
        console.log(`  ${summary.Id}: ${summary.Duration}s`);
        console.log(`    HTTP: ${summary.Http.HttpStatus}`);
        console.log(`    Errors: ${summary.ErrorRootCauses.length}`);
    }
    
    return result.TraceSummaries;
}

// Get trace details
async function getTraceDetails(traceId) {
    const result = await xray.batchGetTraces({
        TraceIds: [traceId]
    }).promise();
    
    const trace = result.Traces[0];
    
    console.log('Trace segments:');
    for (const segment of trace.Segments) {
        const doc = JSON.parse(segment.Document);
        console.log(`  ${doc.name}: ${doc.end_time - doc.start_time}s`);
        
        if (doc.subsegments) {
            for (const sub of doc.subsegments) {
                console.log(`    ${sub.name}: ${sub.end_time - sub.start_time}s`);
            }
        }
    }
}

// Find error traces
async function findErrorTraces(startTime, endTime) {
    const params = {
        StartTime: startTime,
        EndTime: endTime,
        FilterExpression: 'error = true OR fault = true'
    };
    
    const result = await xray.getTraceSummaries(params).promise();
    return result.TraceSummaries;
}

// Usage
(async () => {
    const startTime = new Date(Date.now() - 3600000);
    const endTime = new Date();
    
    const slowTraces = await getTraceSummaries(startTime, endTime);
    
    if (slowTraces.length > 0) {
        await getTraceDetails(slowTraces[0].Id);
    }
    
    const errorTraces = await findErrorTraces(startTime, endTime);
    console.log(`Found ${errorTraces.length} traces with errors`);
})();
```

X-RAY BEST PRACTICES:

✓ Enable X-Ray on all services
✓ Use annotations for searchable data
✓ Use metadata for context
✓ Configure sampling rules
✓ Monitor service map for dependencies
✓ Investigate slow traces
✓ Track error traces
✓ Use trace IDs for correlation
✗ Don't sample everything (cost)
✗ Don't forget to capture subsegments
✗ Don't ignore throttling errors
```

---

**Part 2 Summary:**

✅ **Monitoring Fundamentals** - Three pillars, golden signals, USE/RED methods  
✅ **CloudWatch Metrics** - Custom metrics, statistics, metric math, dashboards  
✅ **CloudWatch Alarms** - Threshold alarms, anomaly detection, composite alarms  
✅ **CloudWatch Logs** - Structured logging, Log Insights queries, metric filters  
✅ **AWS X-Ray** - Distributed tracing, segments, service maps, trace analysis

**Next:** Chapter 9 Part 3 - Chaos Engineering
