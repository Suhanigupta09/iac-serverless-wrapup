# Serverless ETL Pipeline with AWS CloudFormation

This project deploys a serverless ETL (Extract, Transform, Load) pipeline on AWS using CloudFormation. The pipeline automatically processes CSV files uploaded to S3 and converts them into structured JSON.

## What I Did

I built and deployed the entire infrastructure using CloudFormation (Infrastructure as Code), then tested the pipeline end-to-end to confirm it works.

## Architecture / Data Flow

```mermaid
flowchart LR
    A[CSV File] -->|Upload| B[Raw S3 Bucket<br/>incoming/]
    B -->|S3 Event Trigger| C[Lambda Function<br/>ETL Processing]
    D[Secrets Manager<br/>DB Credentials] -.->|Read Secret| C
    C -->|Write JSON| E[Processed S3 Bucket<br/>processed/]
    C -->|Logs| F[CloudWatch Logs]
```

## Resources Deployed

- **Raw S3 Bucket** – where CSV files are uploaded
- **Processed S3 Bucket** – where transformed JSON output lands
- **Secrets Manager Secret** – stores database credentials securely
- **IAM Role** – least-privilege permissions for the Lambda function
- **Lambda Function** – runs the ETL logic
- **CloudWatch Log Group** – captures Lambda logs
- **Lambda Invoke Permission** – allows S3 to trigger the Lambda

## Steps I Followed

1. Set up AWS CLI credentials and authenticated using `aws configure`
2. Packaged the Lambda code into a zip file (used PowerShell's `Compress-Archive` since `zip` wasn't available in Git Bash)
3. Created an S3 artifact bucket and uploaded the Lambda zip
4. Validated the CloudFormation template for errors
5. Deployed the stack using `aws cloudformation deploy`
6. Manually configured the S3 → Lambda trigger (using `lambda add-permission` and `put-bucket-notification-configuration`)
7. Tested the pipeline by uploading a sample CSV and confirming a processed JSON file appeared in the output bucket

## Proof / Screenshots

| # | Step | Screenshot |
|---|------|-----------|
| 1 | AWS Authentication | `screenshots/01-aws-auth.png.jpeg` |
| 2 | Lambda ZIP Created | `screenshots/02-lambda-zip-created.png.jpeg` |
| 3 | S3 Upload | `screenshots/03-s3-upload.png.jpeg` |
| 4 | Template Validation | `screenshots/04-template-validate.png.jpeg` |
| 5 | Deploy Success | `screenshots/05-deploy-success.png.jpeg` |
| 6 | Stack Outputs | `screenshots/06-stack-outputs.png.jpeg` |
| 7 | CloudFormation Console | `screenshots/07-cloudformation-console.png.jpeg` |

## Result

- Stack Status: **CREATE_COMPLETE**
- Pipeline Test: CSV upload → Lambda trigger → Processed JSON output — **Working**

**Raw Bucket:** `suhani-de-2026-orders-raw`
**Processed Bucket:** `suhani-de-2026-orders-processed`
**Lambda Function:** `suhani-de-2026-etl-orders`
