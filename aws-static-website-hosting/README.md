# Secure Static Website Hosting on AWS

A static website hosting project using Amazon S3, Amazon CloudFront, Amazon Route 53,
AWS Certificate Manager (ACM), and CloudFront Origin Access Control (OAC).

**Live website:** https://cloudzyra.in

## Architecture

![AWS static website hosting architecture](architecture/aws-static-website-architecture.png)

Request flow: User → Route 53 (DNS) → CloudFront (CDN / HTTPS) → Private Amazon S3 bucket.

AWS Certificate Manager provides the TLS certificate used by CloudFront. CloudFront
Origin Access Control (OAC) restricts access to the private S3 origin.

## Technology Stack

- **Amazon S3** — static website asset storage
- **Amazon CloudFront** — content delivery network
- **Amazon Route 53** — DNS and domain routing
- **AWS Certificate Manager** — SSL/TLS certificate
- **CloudFront Origin Access Control** — private S3 origin access
- **GoDaddy** — domain registrar
- **HTML, CSS and JavaScript** — static website files

## Project Structure

```text
.
├── architecture/
│   └── aws-static-website-architecture.png
├── screenshots/
│   ├── 01-s3/
│   ├── 02-route53/
│   ├── 03-acm/
│   ├── 04-cloudfront/
│   ├── 05-deployment/
│   └── extracted-from-word/   # All original embedded images
├── website/                  # Add actual website source files here
├── docs/
│   └── AWS-Project-Report.docx
└── README.md
```

## Implementation Summary

1. Created an S3 bucket and uploaded the static website files.
2. Kept S3 Block Public Access enabled.
3. Created a public hosted zone in Route 53 for `cloudzyra.in`.
4. Updated the domain nameservers at GoDaddy to the Route 53 nameservers.
5. Requested an ACM public certificate for `cloudzyra.in` and `www.cloudzyra.in`.
6. Validated domain ownership using DNS validation.
7. Created a CloudFront distribution with the S3 bucket as its origin.
8. Configured Origin Access Control (OAC).
9. Set `index.html` as the CloudFront default root object.
10. Added the custom domain names and ACM certificate to CloudFront.
11. Created Route 53 A alias records for the root and `www` domains.
12. Tested the deployed website over HTTPS.

## Deployment

- https://cloudzyra.in
- https://www.cloudzyra.in

## Documentation

See `docs/-Hostinng site-CloudFront.docx` for the original project report.
All embedded images are preserved in `screenshots/all screenshots/` and grouped
by implementation stage in the other screenshot folders.

## Author

Rahul T Remanan
