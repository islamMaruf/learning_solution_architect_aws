# Chapter 8: Scalability
## Part 3: CDN & Edge Computing

### Introduction to CDN

```
┌────────────────────────────────────────────────────────────────┐
│                    CONTENT DELIVERY NETWORK (CDN)               │
└────────────────────────────────────────────────────────────────┘

CDN = Network of servers that cache content globally

REAL-WORLD ANALOGY:

Pizza Chain:
├─ Single kitchen (Origin): All pizzas made in one location
│  Problem: Far customers wait longer, get cold pizza
│
└─ Franchise locations (CDN): Local kitchens everywhere
   Solution: Fast delivery, hot pizza for everyone

WITHOUT CDN:
User in Tokyo → Request → Server in US (200ms latency)
User in London → Request → Server in US (150ms latency)
User in Sydney → Request → Server in US (250ms latency)

WITH CDN:
User in Tokyo → Edge in Tokyo (10ms latency)
User in London → Edge in London (5ms latency)
User in Sydney → Edge in Sydney (8ms latency)

BENEFITS:

1. LOWER LATENCY
   Serve from nearest location

2. REDUCED BANDWIDTH COST
   Origin serves less traffic

3. HIGHER AVAILABILITY
   Distributed across many servers

4. DDoS PROTECTION
   Traffic distributed globally

5. BETTER PERFORMANCE
   Cached content served instantly

CDN ARCHITECTURE:

                    ┌─────────────┐
                    │   ORIGIN    │
                    │   SERVER    │
                    │  (US-EAST)  │
                    └──────┬──────┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
    ┌──────▼──────┐ ┌─────▼──────┐ ┌─────▼──────┐
    │ Edge: Tokyo │ │Edge: London│ │Edge: Sydney│
    │             │ │            │ │            │
    │ [Cache]     │ │ [Cache]    │ │ [Cache]    │
    └──────┬──────┘ └─────┬──────┘ └─────┬──────┘
           │              │              │
     ┌─────▼────┐   ┌────▼─────┐  ┌────▼─────┐
     │ Users in │   │ Users in │  │ Users in │
     │  Japan   │   │  Europe  │  │ Australia│
     └──────────┘   └──────────┘  └──────────┘

HOW CDN WORKS:

1. User requests content
2. DNS routes to nearest edge location
3. Edge checks cache:
   - HIT: Return cached content (fast!)
   - MISS: Fetch from origin, cache, return
4. Future requests served from cache

CACHE HIT:
User → Edge (cached) → User
Response time: ~10ms

CACHE MISS:
User → Edge (not cached) → Origin → Edge → User
Response time: ~200ms first time, then 10ms

CDN USE CASES:

✓ Static assets (images, CSS, JavaScript)
✓ Video streaming
✓ Software downloads
✓ API responses
✓ Dynamic content with caching
✓ Entire websites

CLOUDFRONT EDGE LOCATIONS:

AWS CloudFront has 400+ edge locations worldwide
├─ North America: 100+
├─ Europe: 100+
├─ Asia: 100+
├─ South America: 20+
├─ Africa: 10+
└─ Australia: 10+

REGIONAL EDGE CACHES:

Origin → Regional Edge Cache → Edge Location → User

Regional Edge Cache = Mid-tier cache
├─ Larger cache than edge locations
├─ Serves multiple edge locations
└─ Reduces origin load further

CACHE BEHAVIOR:

TIME TO LIVE (TTL):
├─ How long content stays in cache
├─ Set via Cache-Control headers
├─ Default: 24 hours
└─ Can be 0 (no cache) to 1 year

CACHE INVALIDATION:
├─ Remove content before TTL expires
├─ Costs money on CloudFront
└─ Use versioned URLs instead when possible
```

### AWS CloudFront Setup

```
┌────────────────────────────────────────────────────────────────┐
│              AWS CLOUDFRONT                                     │
└────────────────────────────────────────────────────────────────┘

CloudFront = AWS CDN service

KEY CONCEPTS:

1. DISTRIBUTION
   CDN configuration

2. ORIGIN
   Source of content (S3, ALB, custom server)

3. BEHAVIOR
   Rules for different URL paths

4. CACHE POLICY
   How long to cache

5. ORIGIN REQUEST POLICY
   What to forward to origin

**Infrastructure as Code (Terraform):**

```hcl
# terraform/cloudfront.tf

# Data sources
data "aws_s3_bucket" "website" {
  bucket = var.website_bucket_name
}

data "aws_acm_certificate" "main" {
  domain   = var.domain_name
  statuses = ["ISSUED"]
  provider = aws.us_east_1  # CloudFront requires certs in us-east-1
}

data "aws_lb" "api" {
  name = var.alb_name
}

# S3 bucket for CloudFront logs
resource "aws_s3_bucket" "cloudfront_logs" {
  bucket = "${var.project_name}-cloudfront-logs"

  tags = {
    Name        = "CloudFront Logs"
    Environment = var.environment
  }
}

resource "aws_s3_bucket_ownership_controls" "cloudfront_logs" {
  bucket = aws_s3_bucket.cloudfront_logs.id

  rule {
    object_ownership = "BucketOwnerPreferred"
  }
}

resource "aws_s3_bucket_acl" "cloudfront_logs" {
  depends_on = [aws_s3_bucket_ownership_controls.cloudfront_logs]
  bucket     = aws_s3_bucket.cloudfront_logs.id
  acl        = "private"
}

# Origin Access Identity for S3
resource "aws_cloudfront_origin_access_identity" "website" {
  comment = "OAI for ${var.website_bucket_name}"
}

# S3 bucket policy to allow CloudFront OAI access
resource "aws_s3_bucket_policy" "website" {
  bucket = data.aws_s3_bucket.website.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowCloudFrontOAI"
        Effect = "Allow"
        Principal = {
          AWS = aws_cloudfront_origin_access_identity.website.iam_arn
        }
        Action   = "s3:GetObject"
        Resource = "${data.aws_s3_bucket.website.arn}/*"
      }
    ]
  })
}

# Custom cache policy
resource "aws_cloudfront_cache_policy" "short_cache" {
  name        = "short-cache-policy"
  comment     = "Cache for 5 minutes"
  default_ttl = 300
  min_ttl     = 0
  max_ttl     = 3600

  parameters_in_cache_key_and_forwarded_to_origin {
    enable_accept_encoding_gzip   = true
    enable_accept_encoding_brotli = true

    cookies_config {
      cookie_behavior = "none"
    }

    headers_config {
      header_behavior = "whitelist"
      headers {
        items = ["Accept-Language"]
      }
    }

    query_strings_config {
      query_string_behavior = "whitelist"
      query_strings {
        items = ["page", "size"]
      }
    }
  }
}

# Custom origin request policy
resource "aws_cloudfront_origin_request_policy" "custom" {
  name    = "custom-origin-request-policy"
  comment = "Forward specific headers to origin"

  cookies_config {
    cookie_behavior = "all"
  }

  headers_config {
    header_behavior = "whitelist"
    headers {
      items = [
        "Authorization",
        "CloudFront-Viewer-Country",
        "CloudFront-Is-Mobile-Viewer",
        "User-Agent",
        "Referer"
      ]
    }
  }

  query_strings_config {
    query_string_behavior = "all"
  }
}

# CloudFront distribution for S3 website
resource "aws_cloudfront_distribution" "s3_website" {
  enabled             = true
  is_ipv6_enabled     = true
  comment             = "CDN for ${var.website_bucket_name}"
  default_root_object = "index.html"
  price_class         = "PriceClass_All"
  http_version        = "http2and3"
  aliases             = [var.domain_name]

  origin {
    domain_name = data.aws_s3_bucket.website.bucket_regional_domain_name
    origin_id   = "S3-${var.website_bucket_name}"

    s3_origin_config {
      origin_access_identity = aws_cloudfront_origin_access_identity.website.cloudfront_access_identity_path
    }

    connection_attempts = 3
    connection_timeout  = 10

    origin_shield {
      enabled              = true
      origin_shield_region = "us-east-1"
    }
  }

  default_cache_behavior {
    target_origin_id       = "S3-${var.website_bucket_name}"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    compress               = true

    # Use AWS managed caching optimized policy
    cache_policy_id = "658327ea-f89d-4fab-a63d-7e88639e58f6"
  }

  custom_error_response {
    error_code         = 403
    response_code      = 200
    response_page_path = "/index.html"
    error_caching_min_ttl = 300
  }

  custom_error_response {
    error_code         = 404
    response_code      = 404
    response_page_path = "/404.html"
    error_caching_min_ttl = 300
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    acm_certificate_arn      = data.aws_acm_certificate.main.arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }

  logging_config {
    bucket          = aws_s3_bucket.cloudfront_logs.bucket_domain_name
    prefix          = "cdn-logs/"
    include_cookies = false
  }

  tags = {
    Name        = "S3 Website Distribution"
    Environment = var.environment
  }
}

# CloudFront distribution for API (ALB origin)
resource "aws_cloudfront_distribution" "api" {
  enabled         = true
  is_ipv6_enabled = true
  comment         = "CDN for API"
  price_class     = "PriceClass_100"  # US, Canada, Europe
  http_version    = "http2and3"

  origin {
    domain_name = data.aws_lb.api.dns_name
    origin_id   = "ALB-API"

    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
      origin_read_timeout    = 30
      origin_keepalive_timeout = 5
    }

    custom_header {
      name  = "X-Custom-Header"
      value = "from-cloudfront"
    }
  }

  # Default behavior - no caching for dynamic API
  default_cache_behavior {
    target_origin_id       = "ALB-API"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods         = ["GET", "HEAD", "OPTIONS"]
    compress               = true

    # Use AWS managed caching disabled policy
    cache_policy_id          = "4135ea2d-6df8-44a3-9df3-4b5a84be39ad"
    origin_request_policy_id = "216adef6-5c7f-47e4-b989-5492eafa07d3"
  }

  # Cache behavior for static API responses
  ordered_cache_behavior {
    path_pattern           = "/api/static/*"
    target_origin_id       = "ALB-API"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    compress               = true

    cache_policy_id = "658327ea-f89d-4fab-a63d-7e88639e58f6"

    min_ttl     = 0
    default_ttl = 86400    # 24 hours
    max_ttl     = 31536000 # 1 year
  }

  # Cache behavior for public API
  ordered_cache_behavior {
    path_pattern           = "/api/public/*"
    target_origin_id       = "ALB-API"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods         = ["GET", "HEAD", "OPTIONS"]
    compress               = true

    cache_policy_id = "658327ea-f89d-4fab-a63d-7e88639e58f6"

    min_ttl     = 0
    default_ttl = 300  # 5 minutes
    max_ttl     = 3600 # 1 hour
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }

  tags = {
    Name        = "API Distribution"
    Environment = var.environment
  }
}

# CloudWatch alarms for monitoring
resource "aws_cloudwatch_metric_alarm" "cloudfront_error_rate" {
  alarm_name          = "cloudfront-high-error-rate"
  alarm_description   = "CloudFront error rate is too high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "TotalErrorRate"
  namespace           = "AWS/CloudFront"
  period              = 300
  statistic           = "Average"
  threshold           = 5
  treat_missing_data  = "notBreaching"

  dimensions = {
    DistributionId = aws_cloudfront_distribution.s3_website.id
  }

  alarm_actions = [aws_sns_topic.cloudfront_alerts.arn]

  tags = {
    Name        = "CloudFront High Error Rate"
    Environment = var.environment
  }
}

resource "aws_cloudwatch_metric_alarm" "cloudfront_low_cache_hit" {
  alarm_name          = "cloudfront-low-cache-hit-rate"
  alarm_description   = "CloudFront cache hit rate is too low"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CacheHitRate"
  namespace           = "AWS/CloudFront"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  treat_missing_data  = "notBreaching"

  dimensions = {
    DistributionId = aws_cloudfront_distribution.s3_website.id
  }

  alarm_actions = [aws_sns_topic.cloudfront_alerts.arn]

  tags = {
    Name        = "CloudFront Low Cache Hit Rate"
    Environment = var.environment
  }
}

# SNS topic for CloudFront alerts
resource "aws_sns_topic" "cloudfront_alerts" {
  name = "cloudfront-alerts"

  tags = {
    Name        = "CloudFront Alerts"
    Environment = var.environment
  }
}

# Variables
variable "website_bucket_name" {
  description = "Name of the S3 bucket for the website"
  type        = string
}

variable "domain_name" {
  description = "Domain name for the website"
  type        = string
}

variable "alb_name" {
  description = "Name of the Application Load Balancer"
  type        = string
}

variable "project_name" {
  description = "Project name for resource naming"
  type        = string
}

variable "environment" {
  description = "Environment (dev, staging, production)"
  type        = string
}

# Outputs
output "s3_distribution_id" {
  description = "ID of the S3 CloudFront distribution"
  value       = aws_cloudfront_distribution.s3_website.id
}

output "s3_distribution_domain" {
  description = "Domain name of the S3 CloudFront distribution"
  value       = aws_cloudfront_distribution.s3_website.domain_name
}

output "api_distribution_id" {
  description = "ID of the API CloudFront distribution"
  value       = aws_cloudfront_distribution.api.id
}

output "api_distribution_domain" {
  description = "Domain name of the API CloudFront distribution"
  value       = aws_cloudfront_distribution.api.domain_name
}

output "oai_iam_arn" {
  description = "IAM ARN of the Origin Access Identity"
  value       = aws_cloudfront_origin_access_identity.website.iam_arn
}

output "cache_policy_id" {
  description = "ID of the custom cache policy"
  value       = aws_cloudfront_cache_policy.short_cache.id
}

output "origin_request_policy_id" {
  description = "ID of the custom origin request policy"
  value       = aws_cloudfront_origin_request_policy.custom.id
}
```

**Application Code (JavaScript):**

Cache Invalidation Operations:

```javascript
// cloudfront-operations/cache-invalidation.js
const AWS = require('aws-sdk');

const cloudfront = new AWS.CloudFront();

/**
 * Create cache invalidation for specific paths
 */
async function invalidateCache(distributionId, paths) {
    const params = {
        DistributionId: distributionId,
        InvalidationBatch: {
            CallerReference: Date.now().toString(),
            Paths: {
                Quantity: paths.length,
                Items: paths
            }
        }
    };
    
    const result = await cloudfront.createInvalidation(params).promise();
    console.log('Created invalidation:', result.Invalidation.Id);
    console.log('Status:', result.Invalidation.Status);
    
    return result.Invalidation;
}

/**
 * Get invalidation status
 */
async function getInvalidationStatus(distributionId, invalidationId) {
    const params = {
        DistributionId: distributionId,
        Id: invalidationId
    };
    
    const result = await cloudfront.getInvalidation(params).promise();
    return result.Invalidation.Status;
}

/**
 * List recent invalidations
 */
async function listInvalidations(distributionId) {
    const params = {
        DistributionId: distributionId,
        MaxItems: 20
    };
    
    const result = await cloudfront.listInvalidations(params).promise();
    return result.InvalidationList.Items.map(item => ({
        id: item.Id,
        status: item.Status,
        createTime: item.CreateTime
    }));
}

/**
 * Invalidate with versioned assets (best practice)
 */
function getVersionedPath(basePath, version) {
    const ext = basePath.substring(basePath.lastIndexOf('.'));
    const pathWithoutExt = basePath.substring(0, basePath.lastIndexOf('.'));
    return `${pathWithoutExt}.${version}${ext}`;
}

// Usage examples
async function examples() {
    const distributionId = process.env.CLOUDFRONT_DISTRIBUTION_ID;

    // Invalidate specific paths
    await invalidateCache(distributionId, [
        '/index.html',
        '/styles/*',
        '/scripts/*'
    ]);

    // Invalidate everything (expensive - avoid if possible!)
    // await invalidateCache(distributionId, ['/*']);

    // Check status
    const invalidations = await listInvalidations(distributionId);
    console.log('Recent invalidations:', invalidations);

    // Better approach: use versioned URLs instead of invalidations
    const versionedCss = getVersionedPath('/styles/main.css', 'v2.1.0');
    console.log('Versioned path:', versionedCss); // /styles/main.v2.1.0.css
}

module.exports = {
    invalidateCache,
    getInvalidationStatus,
    listInvalidations,
    getVersionedPath
};
```

CloudFront Monitoring:

```javascript
// cloudfront-operations/monitoring.js
const AWS = require('aws-sdk');

const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
const cloudfront = new AWS.CloudFront();

/**
 * Get CloudFront metrics from CloudWatch
 */
async function getCloudFrontMetrics(distributionId, hoursBack = 1) {
    const metrics = [
        'Requests',
        'BytesDownloaded',
        'BytesUploaded',
        '4xxErrorRate',
        '5xxErrorRate',
        'TotalErrorRate',
        'CacheHitRate'
    ];

    const endTime = new Date();
    const startTime = new Date(endTime - hoursBack * 3600000);
    const results = {};

    for (const metricName of metrics) {
        try {
            const params = {
                Namespace: 'AWS/CloudFront',
                MetricName: metricName,
                Dimensions: [
                    {
                        Name: 'DistributionId',
                        Value: distributionId
                    }
                ],
                StartTime: startTime,
                EndTime: endTime,
                Period: 300,
                Statistics: ['Sum', 'Average', 'Maximum']
            };

            const result = await cloudwatch.getMetricStatistics(params).promise();
            
            if (result.Datapoints.length > 0) {
                const latest = result.Datapoints.sort((a, b) => 
                    b.Timestamp - a.Timestamp
                )[0];

                results[metricName] = {
                    sum: latest.Sum,
                    average: latest.Average,
                    maximum: latest.Maximum,
                    timestamp: latest.Timestamp
                };
            }
        } catch (error) {
            console.error(`Error fetching ${metricName}:`, error.message);
        }
    }

    return results;
}

/**
 * Get CloudFront distribution details
 */
async function getDistributionInfo(distributionId) {
    const params = {
        Id: distributionId
    };

    const result = await cloudfront.getDistribution(params).promise();
    const dist = result.Distribution;

    return {
        id: dist.Id,
        domainName: dist.DomainName,
        status: dist.Status,
        enabled: dist.DistributionConfig.Enabled,
        priceClass: dist.DistributionConfig.PriceClass,
        httpVersion: dist.DistributionConfig.HttpVersion,
        origins: dist.DistributionConfig.Origins.Items.map(origin => ({
            id: origin.Id,
            domain: origin.DomainName,
            originShield: origin.OriginShield?.Enabled
        })),
        aliases: dist.DistributionConfig.Aliases?.Items || [],
        defaultRootObject: dist.DistributionConfig.DefaultRootObject
    };
}

/**
 * Calculate cache hit rate
 */
async function getCacheHitRate(distributionId, hoursBack = 24) {
    const endTime = new Date();
    const startTime = new Date(endTime - hoursBack * 3600000);

    const params = {
        Namespace: 'AWS/CloudFront',
        MetricName: 'CacheHitRate',
        Dimensions: [
            {
                Name: 'DistributionId',
                Value: distributionId
            }
        ],
        StartTime: startTime,
        EndTime: endTime,
        Period: 3600,
        Statistics: ['Average']
    };

    const result = await cloudwatch.getMetricStatistics(params).promise();
    
    if (result.Datapoints.length === 0) {
        return { averageHitRate: 0, datapoints: [] };
    }

    const datapoints = result.Datapoints.sort((a, b) => a.Timestamp - b.Timestamp);
    const averageHitRate = datapoints.reduce((sum, dp) => sum + dp.Average, 0) / datapoints.length;

    return {
        averageHitRate: averageHitRate.toFixed(2),
        datapoints: datapoints.map(dp => ({
            timestamp: dp.Timestamp,
            hitRate: dp.Average.toFixed(2)
        }))
    };
}

/**
 * Monitor CloudFront health
 */
async function monitorCloudFrontHealth(distributionId, intervalSeconds = 60) {
    console.log(`Starting CloudFront monitoring for ${distributionId}...`);

    const monitor = async () => {
        try {
            const [metrics, hitRate, distInfo] = await Promise.all([
                getCloudFrontMetrics(distributionId, 1),
                getCacheHitRate(distributionId, 1),
                getDistributionInfo(distributionId)
            ]);

            console.log('\n--- CloudFront Health Report ---');
            console.log(`Time: ${new Date().toISOString()}`);
            console.log(`Distribution: ${distributionId}`);
            console.log(`Status: ${distInfo.status}`);
            console.log(`Domain: ${distInfo.domainName}`);

            console.log('\nTraffic Metrics:');
            if (metrics.Requests) {
                console.log(`  Requests: ${metrics.Requests.sum?.toLocaleString() || 'N/A'}`);
            }
            if (metrics.BytesDownloaded) {
                const mb = (metrics.BytesDownloaded.sum / (1024 * 1024)).toFixed(2);
                console.log(`  Bytes Downloaded: ${mb} MB`);
            }

            console.log('\nError Rates:');
            if (metrics['4xxErrorRate']) {
                console.log(`  4xx Error Rate: ${metrics['4xxErrorRate'].average?.toFixed(2)}%`);
            }
            if (metrics['5xxErrorRate']) {
                console.log(`  5xx Error Rate: ${metrics['5xxErrorRate'].average?.toFixed(2)}%`);
            }
            if (metrics.TotalErrorRate) {
                console.log(`  Total Error Rate: ${metrics.TotalErrorRate.average?.toFixed(2)}%`);
            }

            console.log('\nCache Performance:');
            console.log(`  Cache Hit Rate: ${hitRate.averageHitRate}%`);

            // Alert on issues
            if (metrics.TotalErrorRate && metrics.TotalErrorRate.average > 5) {
                console.warn('  ⚠️  HIGH ERROR RATE');
            }
            if (parseFloat(hitRate.averageHitRate) < 80) {
                console.warn('  ⚠️  LOW CACHE HIT RATE');
            }

        } catch (error) {
            console.error('Monitoring error:', error.message);
        }
    };

    // Initial check
    await monitor();

    // Schedule periodic checks
    const intervalId = setInterval(monitor, intervalSeconds * 1000);

    // Return cleanup function
    return () => clearInterval(intervalId);
}

/**
 * Get top requested URLs from CloudFront logs
 */
async function analyzeCloudFrontLogs(bucketName, prefix, limit = 100) {
    // Note: This requires parsing S3 CloudFront logs
    // You would typically use AWS Athena or another log analysis tool
    console.log('CloudFront log analysis requires AWS Athena setup');
    console.log('See: https://docs.aws.amazon.com/athena/latest/ug/cloudfront-logs.html');
}

module.exports = {
    getCloudFrontMetrics,
    getDistributionInfo,
    getCacheHitRate,
    monitorCloudFrontHealth,
    analyzeCloudFrontLogs
};
```
            
            // Origin configuration
            Origins: {
                Quantity: 1,
                Items: [
                    {
                        Id: originId,
                        DomainName: `${bucketName}.s3.amazonaws.com`,
                        S3OriginConfig: {
                            OriginAccessIdentity: '' // Use OAI for security
                        },
                        ConnectionAttempts: 3,
                        ConnectionTimeout: 10,
                        OriginShield: {
                            Enabled: true,
                            OriginShieldRegion: 'us-east-1'
                        }
                    }
                ]
            },
            
            // Default cache behavior
            DefaultCacheBehavior: {
                TargetOriginId: originId,
                ViewerProtocolPolicy: 'redirect-to-https',
                AllowedMethods: {
                    Quantity: 2,
                    Items: ['GET', 'HEAD'],
                    CachedMethods: {
                        Quantity: 2,
                        Items: ['GET', 'HEAD']
                    }
                },
                Compress: true, // Enable compression
                CachePolicyId: '658327ea-f89d-4fab-a63d-7e88639e58f6', // Managed-CachingOptimized
                
                // Lambda@Edge associations (optional)
                LambdaFunctionAssociations: {
                    Quantity: 0,
                    Items: []
                }
            },
            
            // Alternate domain names (CNAMEs)
            Aliases: {
                Quantity: 1,
                Items: [domainName]
            },
            
            // SSL certificate
            ViewerCertificate: {
                ACMCertificateArn: 'arn:aws:acm:us-east-1:123456789:certificate/abc-123',
                SSLSupportMethod: 'sni-only',
                MinimumProtocolVersion: 'TLSv1.2_2021'
            },
            
            // Default root object
            DefaultRootObject: 'index.html',
            
            // Custom error responses
            CustomErrorResponses: {
                Quantity: 2,
                Items: [
                    {
                        ErrorCode: 403,
                        ResponsePagePath: '/index.html',
                        ResponseCode: '200',
                        ErrorCachingMinTTL: 300
                    },
                    {
                        ErrorCode: 404,
                        ResponsePagePath: '/404.html',
                        ResponseCode: '404',
                        ErrorCachingMinTTL: 300
                    }
                ]
            },
            
            // Geo restriction (optional)
            Restrictions: {
                GeoRestriction: {
                    RestrictionType: 'none',
                    Quantity: 0
                }
            },
            
            // Logging
            Logging: {
                Enabled: true,
                Bucket: 'my-cloudfront-logs.s3.amazonaws.com',
                Prefix: 'cdn-logs/',
                IncludeCookies: false
            },
            
            // Price class
            PriceClass: 'PriceClass_All', // All edge locations
            
            // HTTP version
            HttpVersion: 'http2and3',
            
            // IPv6
CLOUDFRONT BEST PRACTICES:

✓ Use Origin Shield to reduce origin load
✓ Enable compression
✓ Use HTTP/2 and HTTP/3
✓ Set appropriate cache policies
✓ Use versioned URLs instead of invalidations
✓ Enable access logs
✓ Use custom SSL certificate
✓ Configure custom error pages
✓ Use geo-restriction if needed
✓ Monitor cache hit ratio (aim for >80%)
✓ Use OAI for S3 origins
✓ Configure appropriate TTLs
✗ Don't cache user-specific content
✗ Don't invalidate frequently (costs money)
✗ Don't use cookies unnecessarily
```

### Cache-Control Headers

```
┌────────────────────────────────────────────────────────────────┐
│              CACHE-CONTROL HEADERS                              │
└────────────────────────────────────────────────────────────────┘

Control caching behavior with HTTP headers

CACHE-CONTROL DIRECTIVES:

1. max-age=<seconds>
   Cache for X seconds

2. s-maxage=<seconds>
   Cache for X seconds in shared caches (CDN)

3. public
   Can be cached by any cache

4. private
   Only cache in browser, not CDN

5. no-cache
   Must revalidate with origin

6. no-store
   Don't cache at all

7. must-revalidate
   Revalidate after expiration

8. immutable
   Content never changes

```javascript
const express = require('express');
const app = express();

// Static assets (long cache)
app.use('/static', express.static('public', {
    maxAge: '1y', // 1 year
    immutable: true
}));

// Manually set Cache-Control headers
app.get('/api/config', (req, res) => {
    // Cache for 1 hour in CDN, private in browser
    res.set('Cache-Control', 'public, max-age=3600, s-maxage=3600');
    res.json({ apiUrl: 'https://api.example.com' });
});

app.get('/api/user/profile', (req, res) => {
    // Private data - only cache in browser
    res.set('Cache-Control', 'private, max-age=300');
    res.json({ name: 'John', email: 'john@example.com' });
});

app.get('/api/realtime', (req, res) => {
    // Don't cache at all
    res.set('Cache-Control', 'no-store');
    res.json({ timestamp: Date.now() });
});

app.get('/images/:id', (req, res) => {
    // Cache forever (use versioned URLs)
    res.set('Cache-Control', 'public, max-age=31536000, immutable');
    res.sendFile(`images/${req.params.id}`);
});

app.get('/api/posts', (req, res) => {
    // Cache for 5 minutes, must revalidate
    res.set('Cache-Control', 'public, max-age=300, must-revalidate');
    res.json(posts);
});

app.listen(3000);
```

ETAG & CONDITIONAL REQUESTS:

```javascript
const crypto = require('crypto');

// Generate ETag from content
function generateETag(content) {
    return crypto
        .createHash('md5')
        .update(content)
        .digest('hex');
}

app.get('/api/data', async (req, res) => {
    const data = await getData();
    const content = JSON.stringify(data);
    const etag = generateETag(content);
    
    // Check if client has latest version
    if (req.headers['if-none-match'] === etag) {
        // Content hasn't changed
        return res.status(304).end();
    }
    
    // Set ETag header
    res.set('ETag', etag);
    res.set('Cache-Control', 'public, max-age=300');
    res.json(data);
});
```

LAST-MODIFIED & CONDITIONAL REQUESTS:

```javascript
app.get('/api/posts/:id', async (req, res) => {
    const post = await getPost(req.params.id);
    const lastModified = new Date(post.updated_at);
    
    // Check if client version is still valid
    const ifModifiedSince = req.headers['if-modified-since'];
    if (ifModifiedSince) {
        const clientDate = new Date(ifModifiedSince);
        if (lastModified <= clientDate) {
            // Not modified
            return res.status(304).end();
        }
    }
    
    // Set Last-Modified header
    res.set('Last-Modified', lastModified.toUTCString());
    res.set('Cache-Control', 'public, max-age=300');
    res.json(post);
});
```

VARY HEADER:

```javascript
// Cache different versions based on header
app.get('/api/data', (req, res) => {
    const acceptLanguage = req.headers['accept-language'];
    const data = getDataInLanguage(acceptLanguage);
    
    // Tell CDN to cache separate versions per language
    res.set('Vary', 'Accept-Language');
    res.set('Cache-Control', 'public, max-age=3600');
    res.json(data);
});

// Multiple Vary headers
app.get('/api/content', (req, res) => {
    // Cache separately for language, encoding, and mobile
    res.set('Vary', 'Accept-Language, Accept-Encoding, CloudFront-Is-Mobile-Viewer');
    res.set('Cache-Control', 'public, max-age=3600');
    res.json(content);
});
```

VERSIONED URLS:

```javascript
// Instead of invalidating cache, use versioned URLs

// Bad: Same URL, need to invalidate
// /styles.css

// Good: Version in filename
// /styles.v1.css
// /styles.v2.css

// Better: Hash in filename (automatic)
// /styles.a3f2bc1.css
// /styles.9d8e7f2.css

// Webpack example (automatically adds hash)
module.exports = {
    output: {
        filename: '[name].[contenthash].js',
        path: path.resolve(__dirname, 'dist')
    }
};

// Serve with long cache
app.use('/dist', express.static('dist', {
    maxAge: '1y',
    immutable: true
}));

// HTML references versioned files
// <link rel="stylesheet" href="/dist/styles.a3f2bc1.css">
// <script src="/dist/app.9d8e7f2.js"></script>
```

CACHE-CONTROL BEST PRACTICES:

Content Type | Cache-Control | TTL
-------------|---------------|-----
Static assets (versioned) | public, max-age=31536000, immutable | 1 year
Images (versioned) | public, max-age=31536000, immutable | 1 year
HTML | public, max-age=300, must-revalidate | 5 min
API (public) | public, max-age=300 | 5 min
API (private) | private, max-age=0, must-revalidate | 0
Real-time data | no-store | 0

✓ Use versioned URLs for static assets
✓ Cache static assets for 1 year
✓ Use shorter TTL for dynamic content
✓ Use ETag for conditional requests
✓ Use Vary for different content versions
✓ Set immutable for versioned content
✗ Don't cache user-specific data in CDN
✗ Don't use no-cache when you mean no-store
✗ Don't forget to set Cache-Control
```

### Lambda@Edge and CloudFront Functions

```
┌────────────────────────────────────────────────────────────────┐
│              LAMBDA@EDGE & CLOUDFRONT FUNCTIONS                 │
└────────────────────────────────────────────────────────────────┘

Run code at edge locations to modify requests/responses

LAMBDA@EDGE vs CLOUDFRONT FUNCTIONS:

CLOUDFRONT FUNCTIONS:
├─ Simpler, faster
├─ JavaScript only
├─ Sub-millisecond execution
├─ Millions of requests per second
├─ Max 10KB code size
├─ Max 2MB request/response
├─ No network access
└─ Cheaper

LAMBDA@EDGE:
├─ More powerful
├─ Node.js & Python
├─ ~10ms execution
├─ Thousands of requests per second
├─ Max 50MB code size
├─ Max 1MB response
├─ Network access allowed
└─ More expensive

WHEN TO USE:

CloudFront Functions:
✓ Header manipulation
✓ URL rewrites
✓ Request/response transformation
✓ A/B testing
✓ Simple authorization

Lambda@Edge:
✓ Call external services
✓ Complex processing
✓ Database queries
✓ Image manipulation
✓ Generate dynamic content

TRIGGER POINTS:

         ┌──────────┐
         │  Viewer  │
         └────┬─────┘
              │
    ┌─────────▼─────────┐
    │ Viewer Request     │ ◄── CloudFront Function or Lambda@Edge
    └─────────┬─────────┘
              │
    ┌─────────▼─────────┐
    │  CloudFront Edge  │
    │     (Cache)       │
    └─────────┬─────────┘
              │
    ┌─────────▼─────────┐
    │ Origin Request     │ ◄── Lambda@Edge only
    └─────────┬─────────┘
              │
    ┌─────────▼─────────┐
    │     Origin        │
    └─────────┬─────────┘
              │
    ┌─────────▼─────────┐
    │ Origin Response    │ ◄── Lambda@Edge only
    └─────────┬─────────┘
              │
    ┌─────────▼─────────┐
    │ Viewer Response    │ ◄── CloudFront Function or Lambda@Edge
    └─────────┬─────────┘
              │
         ┌────▼─────┐
         │  Viewer  │
         └──────────┘

```javascript
// CLOUDFRONT FUNCTIONS

// 1. Add security headers (Viewer Response)
function handler(event) {
    var response = event.response;
    var headers = response.headers;
    
    // Add security headers
    headers['strict-transport-security'] = { 
        value: 'max-age=63072000; includeSubdomains; preload'
    };
    headers['x-content-type-options'] = { value: 'nosniff' };
    headers['x-frame-options'] = { value: 'DENY' };
    headers['x-xss-protection'] = { value: '1; mode=block' };
    headers['referrer-policy'] = { value: 'same-origin' };
    
    return response;
}

// 2. URL rewrite (Viewer Request)
function handler(event) {
    var request = event.request;
    var uri = request.uri;
    
    // Add .html extension if missing
    if (!uri.includes('.')) {
        request.uri = uri + '.html';
    }
    
    // Redirect /about to /about/index.html
    if (uri.endsWith('/')) {
        request.uri = uri + 'index.html';
    }
    
    return request;
}

// 3. A/B testing (Viewer Request)
function handler(event) {
    var request = event.request;
    var cookies = request.cookies;
    
    // Check if user has variant cookie
    if (!cookies['ab-test']) {
        // Randomly assign variant
        var variant = Math.random() < 0.5 ? 'A' : 'B';
        
        // Set cookie
        request.cookies['ab-test'] = {
            value: variant,
            attributes: 'Max-Age=86400; Path=/; Secure; HttpOnly'
        };
    }
    
    var variant = cookies['ab-test'].value;
    
    // Route to different origin based on variant
    if (variant === 'B') {
        request.uri = '/variant-b' + request.uri;
    }
    
    return request;
}

// 4. Normalize query strings (Viewer Request)
function handler(event) {
    var request = event.request;
    var querystring = request.querystring;
    
    // Sort query parameters alphabetically
    var params = {};
    for (var key in querystring) {
        params[key] = querystring[key];
    }
    
    var sortedKeys = Object.keys(params).sort();
    var normalizedQuerystring = {};
    
    for (var i = 0; i < sortedKeys.length; i++) {
        var key = sortedKeys[i];
        normalizedQuerystring[key] = params[key];
    }
    
    request.querystring = normalizedQuerystring;
    return request;
}

// 5. Geo-based redirect (Viewer Request)
function handler(event) {
    var request = event.request;
    var headers = request.headers;
    
    // Get viewer country from CloudFront header
    var country = headers['cloudfront-viewer-country'] 
        ? headers['cloudfront-viewer-country'].value 
        : 'US';
    
    // Redirect to country-specific page
    if (country === 'JP') {
        return {
            statusCode: 302,
            statusDescription: 'Found',
            headers: {
                location: { value: '/jp' + request.uri }
            }
        };
    }
    
    return request;
}

// Deploy CloudFront Function
const AWS = require('aws-sdk');
const cloudfront = new AWS.CloudFront();
const fs = require('fs');

async function deployCloudFrontFunction(name, code) {
    // Create function
    const createResult = await cloudfront.createFunction({
        Name: name,
        FunctionConfig: {
            Comment: `CloudFront function: ${name}`,
            Runtime: 'cloudfront-js-1.0'
        },
        FunctionCode: Buffer.from(code)
    }).promise();
    
    const functionArn = createResult.FunctionSummary.FunctionMetadata.FunctionARN;
    const etag = createResult.ETag;
    
    console.log('Created function:', functionArn);
    
    // Publish function
    await cloudfront.publishFunction({
        Name: name,
        IfMatch: etag
    }).promise();
    
    console.log('Published function');
    
    return functionArn;
}

// Associate function with distribution
async function associateFunction(distributionId, functionArn) {
    // Get distribution config
    const dist = await cloudfront.getDistribution({
        Id: distributionId
    }).promise();
    
    const config = dist.Distribution.DistributionConfig;
    const etag = dist.ETag;
    
    // Add function association
    config.DefaultCacheBehavior.FunctionAssociations = {
        Quantity: 1,
        Items: [
            {
                FunctionARN: functionArn,
                EventType: 'viewer-response'
            }
        ]
    };
    
    // Update distribution
    await cloudfront.updateDistribution({
        Id: distributionId,
        DistributionConfig: config,
        IfMatch: etag
    }).promise();
    
    console.log('Associated function with distribution');
}
```

LAMBDA@EDGE:

```javascript
// Lambda@Edge functions (more powerful)

// 1. Authentication (Viewer Request)
exports.handler = async (event) => {
    const request = event.Records[0].cf.request;
    const headers = request.headers;
    
    // Check authorization header
    const authHeader = headers.authorization ? headers.authorization[0].value : '';
    
    if (!authHeader.startsWith('Bearer ')) {
        return {
            status: '401',
            statusDescription: 'Unauthorized',
            headers: {
                'www-authenticate': [{ value: 'Bearer' }]
            }
        };
    }
    
    const token = authHeader.substring(7);
    
    // Verify token (can make network call)
    const isValid = await verifyToken(token);
    
    if (!isValid) {
        return {
            status: '403',
            statusDescription: 'Forbidden'
        };
    }
    
    return request;
};

// 2. Image resizing (Origin Response)
const AWS = require('aws-sdk');
const Sharp = require('sharp');

exports.handler = async (event) => {
    const response = event.Records[0].cf.response;
    const request = event.Records[0].cf.request;
    
    // Check if image resize requested
    const params = new URLSearchParams(request.querystring);
    const width = parseInt(params.get('width'));
    const height = parseInt(params.get('height'));
    
    if (!width && !height) {
        return response; // No resize needed
    }
    
    // Only resize images
    const contentType = response.headers['content-type'][0].value;
    if (!contentType.startsWith('image/')) {
        return response;
    }
    
    // Get image from response body
    const body = Buffer.from(response.body, 'base64');
    
    // Resize image
    const resized = await Sharp(body)
        .resize(width, height, {
            fit: 'inside',
            withoutEnlargement: true
        })
        .toBuffer();
    
    // Update response
    response.body = resized.toString('base64');
    response.bodyEncoding = 'base64';
    response.headers['content-length'] = [{ 
        value: resized.length.toString() 
    }];
    
    return response;
};

// 3. Dynamic content generation (Origin Request)
exports.handler = async (event) => {
    const request = event.Records[0].cf.request;
    
    // Generate dynamic HTML
    const html = `
        <!DOCTYPE html>
        <html>
        <head>
            <title>Dynamic Page</title>
        </head>
        <body>
            <h1>Generated at ${new Date().toISOString()}</h1>
            <p>User-Agent: ${request.headers['user-agent'][0].value}</p>
            <p>Country: ${request.headers['cloudfront-viewer-country'][0].value}</p>
        </body>
        </html>
    `;
    
    // Return generated content
    return {
        status: '200',
        statusDescription: 'OK',
        headers: {
            'content-type': [{ value: 'text/html' }],
            'cache-control': [{ value: 'max-age=300' }]
        },
        body: html
    };
};

// 4. Redirect based on device (Viewer Request)
exports.handler = async (event) => {
    const request = event.Records[0].cf.request;
    const headers = request.headers;
    
    const isMobile = headers['cloudfront-is-mobile-viewer'] 
        && headers['cloudfront-is-mobile-viewer'][0].value === 'true';
    
    if (isMobile && !request.uri.startsWith('/mobile')) {
        return {
            status: '302',
            statusDescription: 'Found',
            headers: {
                location: [{ value: '/mobile' + request.uri }]
            }
        };
    }
    
    return request;
};

// 5. Custom caching logic (Origin Response)
exports.handler = async (event) => {
    const response = event.Records[0].cf.response;
    const request = event.Records[0].cf.request;
    
    // Set cache headers based on content
    if (request.uri.startsWith('/api/public')) {
        // Public API - cache for 5 minutes
        response.headers['cache-control'] = [
            { value: 'public, max-age=300' }
        ];
    } else if (request.uri.startsWith('/api/user')) {
        // User-specific - don't cache in CDN
        response.headers['cache-control'] = [
            { value: 'private, max-age=0' }
        ];
    } else if (request.uri.match(/\.(jpg|png|gif)$/)) {
        // Images - cache for 1 day
        response.headers['cache-control'] = [
            { value: 'public, max-age=86400' }
        ];
    }
    
    return response;
};

// Deploy Lambda@Edge
async function deployLambdaEdge(functionName, code) {
    const lambda = new AWS.Lambda({ region: 'us-east-1' }); // Must be us-east-1
    
    // Create Lambda function
    const result = await lambda.createFunction({
        FunctionName: functionName,
        Runtime: 'nodejs18.x',
        Role: 'arn:aws:iam::123456789:role/lambda-edge-role',
        Handler: 'index.handler',
        Code: {
            ZipFile: code
        },
        Timeout: 5,
        MemorySize: 128,
        Publish: true // Must publish for Lambda@Edge
    }).promise();
    
    const versionArn = result.FunctionArn;
    console.log('Created Lambda@Edge:', versionArn);
    
    return versionArn;
}

// Associate Lambda@Edge with distribution
async function associateLambdaEdge(distributionId, lambdaArn, eventType) {
    const dist = await cloudfront.getDistribution({
        Id: distributionId
    }).promise();
    
    const config = dist.Distribution.DistributionConfig;
    const etag = dist.ETag;
    
    // Add Lambda@Edge association
    config.DefaultCacheBehavior.LambdaFunctionAssociations = {
        Quantity: 1,
        Items: [
            {
                LambdaFunctionARN: lambdaArn,
                EventType: eventType, // 'viewer-request', 'origin-request', 'origin-response', 'viewer-response'
                IncludeBody: false
            }
        ]
    };
    
    await cloudfront.updateDistribution({
        Id: distributionId,
        DistributionConfig: config,
        IfMatch: etag
    }).promise();
    
    console.log('Associated Lambda@Edge');
}
```

EDGE COMPUTING BEST PRACTICES:

✓ Use CloudFront Functions for simple tasks
✓ Use Lambda@Edge for complex logic
✓ Keep functions lightweight
✓ Use viewer-request for earliest execution
✓ Use origin-response for content modification
✓ Monitor execution time and costs
✓ Test thoroughly (errors affect all users)
✓ Use environment variables sparingly
✓ Deploy Lambda@Edge in us-east-1
✓ Use versioned Lambda ARNs
✗ Don't do heavy computation
✗ Don't make unnecessary network calls
✗ Don't store state (stateless functions)
```

### Performance Optimization

```
┌────────────────────────────────────────────────────────────────┐
│              CDN PERFORMANCE OPTIMIZATION                       │
└────────────────────────────────────────────────────────────────┘

OPTIMIZATION STRATEGIES:

1. COMPRESSION
   Gzip/Brotli compression

2. IMAGE OPTIMIZATION
   WebP, AVIF formats

3. HTTP/2 & HTTP/3
   Multiplexing, header compression

4. PREFETCH & PRECONNECT
   Hint browser to load resources early

5. LAZY LOADING
   Load images when needed

6. MINIFICATION
   Remove whitespace and comments

7. CODE SPLITTING
   Load only needed JavaScript

8. CRITICAL CSS
   Inline above-the-fold CSS

```javascript
// 1. Compression
app.use(compression({
    level: 6, // Compression level (0-9)
    threshold: 1024, // Only compress files > 1KB
    filter: (req, res) => {
        // Only compress specific types
        if (req.headers['x-no-compression']) {
            return false;
        }
        return compression.filter(req, res);
    }
}));

// 2. Image optimization with Sharp
const sharp = require('sharp');

app.get('/images/:id', async (req, res) => {
    const imagePath = `images/${req.params.id}`;
    const acceptHeader = req.headers.accept || '';
    
    // Check if browser supports WebP
    const supportsWebP = acceptHeader.includes('image/webp');
    const supportsAVIF = acceptHeader.includes('image/avif');
    
    let format = 'jpeg';
    if (supportsAVIF) {
        format = 'avif';
    } else if (supportsWebP) {
        format = 'webp';
    }
    
    // Convert and optimize
    const optimized = await sharp(imagePath)
        .toFormat(format, {
            quality: 80
        })
        .toBuffer();
    
    res.set('Content-Type', `image/${format}`);
    res.set('Cache-Control', 'public, max-age=31536000, immutable');
    res.send(optimized);
});

// 3. Preload hints
app.get('/', (req, res) => {
    // Preload critical resources
    res.set('Link', [
        '</styles/main.css>; rel=preload; as=style',
        '</scripts/app.js>; rel=preload; as=script',
        '</fonts/roboto.woff2>; rel=preload; as=font; crossorigin',
        '<https://api.example.com>; rel=preconnect'
    ].join(', '));
    
    res.send(`
        <!DOCTYPE html>
        <html>
        <head>
            <title>Optimized Page</title>
            <link rel="stylesheet" href="/styles/main.css">
        </head>
        <body>
            <h1>Hello World</h1>
            <script src="/scripts/app.js"></script>
        </body>
        </html>
    `);
});

// 4. Service Worker for caching
// sw.js
self.addEventListener('install', (event) => {
    event.waitUntil(
        caches.open('v1').then((cache) => {
            return cache.addAll([
                '/',
                '/styles/main.css',
                '/scripts/app.js',
                '/images/logo.png'
            ]);
        })
    );
});

self.addEventListener('fetch', (event) => {
    event.respondWith(
        caches.match(event.request).then((response) => {
            // Return cached version or fetch
            return response || fetch(event.request);
        })
    );
});

// Register service worker
// main.js
if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('/sw.js')
        .then((registration) => {
            console.log('Service Worker registered:', registration);
        });
}

// 5. Resource hints in HTML
const html = `
<!DOCTYPE html>
<html>
<head>
    <title>Optimized Page</title>
    
    <!-- DNS prefetch -->
    <link rel="dns-prefetch" href="//cdn.example.com">
    <link rel="dns-prefetch" href="//api.example.com">
    
    <!-- Preconnect -->
    <link rel="preconnect" href="https://api.example.com">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    
    <!-- Preload critical resources -->
    <link rel="preload" href="/styles/critical.css" as="style">
    <link rel="preload" href="/scripts/app.js" as="script">
    <link rel="preload" href="/fonts/roboto.woff2" as="font" crossorigin>
    
    <!-- Prefetch future pages -->
    <link rel="prefetch" href="/about">
    <link rel="prefetch" href="/contact">
    
    <!-- Critical CSS inline -->
    <style>
        body { margin: 0; font-family: sans-serif; }
        h1 { color: #333; }
    </style>
    
    <!-- Non-critical CSS async -->
    <link rel="stylesheet" href="/styles/main.css" media="print" onload="this.media='all'">
</head>
<body>
    <h1>Hello World</h1>
    
    <!-- Lazy load images -->
    <img src="placeholder.jpg" data-src="real-image.jpg" loading="lazy" alt="Image">
    
    <!-- Async script -->
    <script src="/scripts/app.js" async></script>
</body>
</html>
`;

// 6. Code splitting with dynamic imports
// app.js
async function loadModule() {
    // Only load when needed
    const module = await import('./heavy-module.js');
    module.init();
}

// Load on user interaction
document.getElementById('button').addEventListener('click', loadModule);

// 7. HTTP/2 Server Push (with Express)
const http2 = require('http2');
const fs = require('fs');

const server = http2.createSecureServer({
    key: fs.readFileSync('key.pem'),
    cert: fs.readFileSync('cert.pem')
});

server.on('stream', (stream, headers) => {
    if (headers[':path'] === '/') {
        // Push critical resources
        stream.pushStream({ ':path': '/styles/main.css' }, (err, pushStream) => {
            pushStream.respondWithFile('public/styles/main.css');
        });
        
        stream.pushStream({ ':path': '/scripts/app.js' }, (err, pushStream) => {
            pushStream.respondWithFile('public/scripts/app.js');
        });
        
        // Send HTML
        stream.respondWithFile('public/index.html');
    }
});

server.listen(3000);
```

PERFORMANCE MONITORING:

```javascript
// Web Vitals
function measureWebVitals() {
    // Largest Contentful Paint (LCP)
    new PerformanceObserver((list) => {
        const entries = list.getEntries();
        const lastEntry = entries[entries.length - 1];
        console.log('LCP:', lastEntry.renderTime || lastEntry.loadTime);
    }).observe({ entryTypes: ['largest-contentful-paint'] });
    
    // First Input Delay (FID)
    new PerformanceObserver((list) => {
        const entries = list.getEntries();
        entries.forEach((entry) => {
            console.log('FID:', entry.processingStart - entry.startTime);
        });
    }).observe({ entryTypes: ['first-input'] });
    
    // Cumulative Layout Shift (CLS)
    let clsScore = 0;
    new PerformanceObserver((list) => {
        const entries = list.getEntries();
        entries.forEach((entry) => {
            if (!entry.hadRecentInput) {
                clsScore += entry.value;
            }
        });
        console.log('CLS:', clsScore);
    }).observe({ entryTypes: ['layout-shift'] });
}

// CloudFront performance metrics
async function analyzePerformance(distributionId) {
    const cloudwatch = new AWS.CloudWatch({ region: 'us-east-1' });
    
    // Cache hit rate
    const cacheHitRate = await cloudwatch.getMetricStatistics({
        Namespace: 'AWS/CloudFront',
        MetricName: 'CacheHitRate',
        Dimensions: [
            { Name: 'DistributionId', Value: distributionId }
        ],
        StartTime: new Date(Date.now() - 86400000),
        EndTime: new Date(),
        Period: 3600,
        Statistics: ['Average']
    }).promise();
    
    const avgHitRate = cacheHitRate.Datapoints.reduce((sum, dp) => 
        sum + dp.Average, 0) / cacheHitRate.Datapoints.length;
    
    console.log(`Average Cache Hit Rate: ${avgHitRate.toFixed(2)}%`);
    
    if (avgHitRate < 80) {
        console.warn('⚠️  Cache hit rate is low. Consider:');
        console.warn('  - Increasing TTL');
        console.warn('  - Reducing query string variations');
        console.warn('  - Using versioned URLs');
    }
}
```

PERFORMANCE BEST PRACTICES:

✓ Use CDN for all static assets
✓ Enable compression (Gzip/Brotli)
✓ Use WebP/AVIF for images
✓ Lazy load images below the fold
✓ Minify CSS, JavaScript
✓ Use code splitting
✓ Implement HTTP/2 or HTTP/3
✓ Use resource hints (preload, prefetch)
✓ Monitor Web Vitals
✓ Aim for >80% cache hit ratio
✓ Use versioned URLs
✓ Inline critical CSS
✗ Don't load unused JavaScript
✗ Don't use large images
✗ Don't block rendering
```

---

**Part 3 Summary:**

✅ **CDN Fundamentals** - How CDNs work, benefits, architecture  
✅ **CloudFront Setup** - Distributions, origins, cache policies, OAI  
✅ **Cache-Control** - Headers, ETags, versioned URLs  
✅ **Edge Computing** - Lambda@Edge, CloudFront Functions  
✅ **Performance** - Compression, image optimization, HTTP/2

**Next:** Chapter 8 Part 4 - Database Scaling
