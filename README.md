# 🚀 **VelocityFront — Global CDN Accelerator**

### 🌐⚡ **AWS CloudFront — Ultra-Modern, Powerful & Fully Diagrammatic Guide** — Ultra-Modern, Powerful & Fully Diagrammatic Guide**

> 🚀 *A next‑level, visually rich, highly polished CloudFront guide designed to impress GitHub readers, recruiters, DevOps engineers, and cloud learners.*
>
> This version includes advanced visuals, cleaner structure, icons, emojis, modern formatting, and a premium developer‑grade layout.

> Detailed, diagram-rich README for GitHub: how CloudFront works, architecture diagrams (Mermaid), and a step-by-step walkthrough to **create a CloudFront distribution** via Console and AWS CLI, plus advanced tips.

---

## 🔥 **Overview — Why This Guide Stands Out**

This guide isn’t just informational — it’s designed to be **engaging, modern, and LinkedIn/GitHub‑friendly**. You’ll find:

* Stunning **Mermaid diagrams**
* Clean ASCII architecture
* Professional **step-by-step creation guide**
* AWS CLI + CloudFormation examples
* Advanced optimization + security tips
* A premium‑look documentation style that boosts engagement
  AWS CloudFront is a Content Delivery Network (CDN) that caches and serves content from **Edge Locations** worldwide to reduce latency, improve performance, and increase security.

This guide covers:

* Diagrammatic architecture (Mermaid + ASCII)
* Detailed explanation of distribution components
* Step-by-step **Console** flow to create a distribution
* Step-by-step **AWS CLI** example
* Sample `distribution-config.json` and CloudFormation snippet
* Advanced settings: caching, OAC, signed URLs, invalidation, logging, WAF

---

## 🌐 Diagram: High-level Flow (Mermaid)

```mermaid
flowchart LR
    U[User]
    E[Edge Location]
    CF[CloudFront Distribution]
    O[Origin: S3 / ALB / EC2 / API Gateway / On-Prem]
    U --> E
    E -->|Cache Hit| E
    E -->|Cache Miss| CF
    CF --> O
    O --> CF
    CF --> E
    E --> U
    subgraph Origins
      O
    end
```

> Copy-paste this Mermaid into GitHub README — it will render on the repo page.

---

## 🧭 ASCII Architecture (simple)

```
     Internet Users
    /   |    \             (Nearest Edge Location)
   /    |     \                 |
UserA  UserB  UserC   <-- Edge Locations (Global Cache)
    \    |    /                 |
     ----|----            CloudFront Distribution
          |                       |
          |                   Origin (S3 / ALB / API)
          |                        |
       Secure connection      Backend Services / DB
```

---

## 🔧 CloudFront Distribution — Key Components Explained

* **Origin**: Where CloudFront fetches content when cache misses occur (S3, ALB, EC2, API Gateway, custom HTTP server).
* **Origin Access Control (OAC)** / Origin Access Identity (OAI): Restrict direct access to S3; CloudFront fetches securely.
* **Cache Behavior**: Rules mapping request paths to origins and behavior (allowed methods, viewer protocol policy, TTLs, headers/cookies forwarded).
* **Distribution Settings**: Price class, SSL/TLS, alternate domain names (CNAMEs), default root object.
* **Invalidation**: Force-edge objects to be removed before TTL expiry.
* **Signed URLs / Signed Cookies**: Control access to private content.
* **Geo-Restriction**: Allow or block requests from specific countries.
* **Logging / Real-time metrics**: Enable for analytics and troubleshooting.
* **WAF Integration**: Protect against common web attacks.

---

## ✅ Console: Step-by-step to Create a CloudFront Distribution

> **Assumption**: You have an AWS account and required IAM permissions (cloudfront:CreateDistribution, s3:GetBucketPolicy, iam:PassRole if needed).

1. **Login** to AWS Console → Services → **CloudFront**.
2. Click **Create distribution** → Choose **Web** (for HTTP/HTTPS static & dynamic) or **RTMP** (legacy) — use **Web**.
3. **Origin settings**:

   * Origin domain: select your S3 bucket (e.g., `my-bucket.s3.amazonaws.com`) or enter custom origin (e.g., `my-alb-123456.elb.amazonaws.com`).
   * If S3 origin: set **Origin access** to **Create a new OAC** (recommended). Keep the bucket private.
4. **Default cache behavior settings**:

   * Viewer protocol policy: **Redirect HTTP to HTTPS** or **HTTPS Only**.
   * Allowed HTTP methods: `GET, HEAD` (basic) or `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` (if APIs write).
   * Cache and origin request policy: choose **CachingOptimized** for static sites or **CORS-S3Origin** when you need CORS headers.
   * Forward headers/cookies/query strings only if needed (fewer forwarded values = better cache hit ratio).
5. **Distribution settings**:

   * Alternate domain names (CNAMEs): `www.example.com` — add here and configure DNS CNAME to CloudFront domain.
   * SSL Certificate: Choose **Default CloudFront certificate (*.cloudfront.net)** or **Custom ACM Certificate** (the recommended method for custom domain). For custom domain, request a certificate in ACM in N. Virginia (us-east-1).
   * Default root object: `index.html` (useful for static websites).
   * Price class: Select based on where your users are (Price Class All vs Limited regions).
6. **Logging & Security** (optional but recommended):

   * Enable **Standard Logging** to an S3 bucket for access logs.
   * Enable **AWS WAF** if you have a Web ACL to attach.
7. **Create distribution** → Wait for `Deployed` status (can take a few minutes).

**After creation**:

* Update your DNS: create a CNAME or ALIAS record (Route 53: create an A record — Alias to CloudFront distribution) for your domain.
* If using S3 with OAC, ensure the bucket policy allows CloudFront’s OAC to get objects.

---

## 🖥️ AWS CLI: Create Distribution (Example)

> Example uses a JSON config file (`distribution-config.json`). Replace placeholders with your own values.

`distribution-config.json` (simplified example):

```json
{
  "CallerReference": "example-distribution-2025-11-20",
  "Comment": "My CloudFront distribution",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "S3-my-bucket",
        "DomainName": "my-bucket.s3.amazonaws.com",
        "S3OriginConfig": { "OriginAccessIdentity": "" }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3-my-bucket",
    "ViewerProtocolPolicy": "redirect-to-https",
    "AllowedMethods": { "Quantity": 2, "Items": ["GET","HEAD"], "CachedMethods": {"Quantity":2, "Items":["GET","HEAD"]}},
    "Compress": true,
    "ForwardedValues": { "QueryString": false, "Cookies": { "Forward": "none" } },
    "MinTTL": 0,
    "DefaultTTL": 86400,
    "MaxTTL": 31536000
  },
  "Enabled": true
}
```

**CLI command**:

```bash
aws cloudfront create-distribution --distribution-config file://distribution-config.json
```

> The CLI returns the distribution object including `DomainName` (e.g., `d1234abcd.cloudfront.net`) and `Id`.

---

## 🧾 CloudFormation Snippet (Minimal)

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyCloudFrontDistribution:
    Type: AWS::CloudFront::Distribution
    Properties:
      DistributionConfig:
        Enabled: true
        Origins:
          - Id: S3Origin
            DomainName: my-bucket.s3.amazonaws.com
            S3OriginConfig: {}
        DefaultCacheBehavior:
          TargetOriginId: S3Origin
          ViewerProtocolPolicy: redirect-to-https
          AllowedMethods:
            - GET
            - HEAD
          ForwardedValues:
            QueryString: false
        Comment: "My CloudFront Dist"
```

> Expand this template to add OAC, custom error responses, logging, and WAF associations.

---

## 🔁 Common Post-Setup Tasks

* **Update DNS**: Point your domain to the CloudFront domain. If using Route 53, create an `A` Alias record pointing to the distribution.
* **Invalidate Cache**: `aws cloudfront create-invalidation --distribution-id <ID> --paths "/index.html"` to purge specific objects.
* **Enable Logging**: Configure an S3 bucket to receive CloudFront access logs.
* **Configure WAF**: Attach AWS WAF Web ACL for protection.

---

## ⚙️ Advanced Configuration Tips

* **Cache keys / Origin Request Policies**: Minimize forwarded headers/cookies/query params for better cache hit ratios.
* **Compression**: Enable `Compress` to save bandwidth for text-based objects.
* **Lambda@Edge / CloudFront Functions**: Use CloudFront Functions for light-weight request/response manipulation (A/B testing, header rewrites). Lambda@Edge for heavier logic.
* **Signed URLs / Cookies**: Use for private content (e.g., paid downloads).
* **Geo-Blocking**: Block or allow traffic from specific countries.
* **Cost control**: Use Price Class setting and log frequently to understand traffic & costs.

---

## 🛡️ Security Example: OAC + S3 Bucket Policy (High-level)

1. Create OAC via CloudFront console for your distribution.
2. Update S3 bucket policy to allow only the OAC principal to `s3:GetObject`.

**Bucket policy (template)**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::cloudfront:user/CloudFront Origin Access Identity E3EXAMPLE" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

> When using OAC, replace the principal ARN accordingly (console will help create it and provide the ARN).

---

## 🔍 Troubleshooting Checklist

* **Website still shows old content**: Check cache TTL, perform invalidation.
* **403 Access Denied for S3 files**: Confirm OAC/OAI & bucket policy.
* **HTTPS certificate not working**: Ensure ACM cert in `us-east-1` and associated with distribution.
* **High origin load**: Check cache hit ratio and cache behavior settings.

---

## 📁 Useful Commands Summary

* Create distribution (CLI): `aws cloudfront create-distribution --distribution-config file://distribution-config.json`
* Invalidate cache: `aws cloudfront create-invalidation --distribution-id <ID> --paths "/*"`
* Get distribution details: `aws cloudfront get-distribution --id <ID>`

---

## 🎯 Next Steps / Add-ons (Optional)

* Add a Mermaid sequence diagram for request flow (I can add on request).
* Create a CloudFormation template with OAC, Logging, and WAF attached.
* Convert this README to a polished PDF with diagrams.

---

## ✍️ **Author & Attribution**

👤 **Author:** *Arkan Tandel*
🔗 **GitHub:** [https://github.com/arkantandel](https://github.com/arkantandel)
🔗 **LinkedIn:** [https://linkedin.com/in/arkan-tandel-81709b360](https://linkedin.com/in/arkan-tandel-81709b360)
📣 *If you like this guide, please ⭐ star the repo and share it!*

