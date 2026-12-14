# AWS CloudWatch Logs to S3 Automation Project

## 📌 Project Overview

This project automates the process of exporting AWS CloudWatch Logs to an Amazon S3 bucket using AWS Lambda and Amazon EventBridge.

Instead of manually exporting logs, Amazon EventBridge triggers an AWS Lambda function on a scheduled basis. The Lambda function initiates the CloudWatch Logs export process, and the exported logs are stored in an Amazon S3 bucket.

This project demonstrates serverless automation, scheduled execution, centralized log storage, and AWS service integration.

## 🏗️ Architecture

### AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Generates application or system logs |
| Amazon CloudWatch | Collects and stores log events |
| AWS Lambda | Automates the log export process |
| Amazon EventBridge | Triggers Lambda on a schedule |
| Amazon S3 | Stores exported log files |
| AWS IAM | Manages permissions between AWS services |


## 🔄 Project Workflow

mermaid
flowchart TD
    A["🖥️ EC2 / Application Logs<br/>Log generation"]
    B["☁️ Amazon CloudWatch Logs<br/>Log collection and storage"]
    C["⏰ Amazon EventBridge<br/>Scheduled trigger"]
    D["⚡ AWS Lambda<br/>Automated log export"]
    E["🪣 Amazon S3<br/>Exported log storage"]

    A --> B
    B --> C
    C --> D
    D --> E

    style A fill:#FFF0DC,stroke:#C65B16,color:#333
    style B fill:#FCE7F3,stroke:#BE185D,color:#333
    style C fill:#EDE9FE,stroke:#6D28D9,color:#333
    style D fill:#FEF3C7,stroke:#B45309,color:#333
    style E fill:#DCFCE7,stroke:#15803D,color:#333



### Workflow Explanation

1. EC2 instances or applications generate logs.
2. CloudWatch collects and stores the logs in a Log Group.
3. EventBridge triggers the Lambda function according to the configured schedule.
4. Lambda executes the Python automation logic.
5. Lambda calls the CloudWatch Logs `CreateExportTask` API.
6. CloudWatch Logs exports the selected log data to the destination S3 bucket.
7. The exported log files are available in S3.

**Note:** EventBridge triggers Lambda, but CloudWatch Logs performs the actual export to S3. The export operation is asynchronous.

---

# 🚀 Step-by-Step Implementation

## Step 1: Configure AWS CLI

Install and configure AWS CLI.

Check the AWS CLI version:

```bash
aws --version
```

Configure AWS credentials:

```bash
aws configure
```

Enter:

- AWS Access Key ID
- AWS Secret Access Key
- Default region
- Output format

Verify the AWS account:

```bash
aws sts get-caller-identity
```

## Step 2: Create a CloudWatch Log Group

Create a CloudWatch Log Group:

```bash
aws logs create-log-group \
  --log-group-name /aws/ec2/application-logs
```

Verify the Log Group:

```bash
aws logs describe-log-groups
```

Check the available log streams:

```bash
aws logs describe-log-streams \
  --log-group-name /aws/ec2/application-logs
```

Ensure that the Log Group contains log events before attempting an export.

## Step 3: Create an Amazon S3 Bucket

Create an S3 bucket to store exported CloudWatch Logs.

For the `us-east-1` region:

```bash
aws s3api create-bucket \
  --bucket your-unique-log-bucket-name \
  --region us-east-1
```

Verify the bucket:

```bash
aws s3 ls
```

Check bucket details:

```bash
aws s3api head-bucket \
  --bucket your-unique-log-bucket-name
```

### Configure S3 Bucket Permissions

CloudWatch Logs needs permission to deliver exported objects to the bucket.

Create a file named `bucket-policy.json` with the required CloudWatch Logs service permissions.

Example policy structure:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CloudWatchLogsBucketAccess",
      "Effect": "Allow",
      "Principal": {
        "Service": "logs.us-east-1.amazonaws.com"
      },
      "Action": [
        "s3:GetBucketAcl"
      ],
      "Resource": "arn:aws:s3:::your-unique-log-bucket-name",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "YOUR_AWS_ACCOUNT_ID"
        }
      }
    },
    {
      "Sid": "CloudWatchLogsObjectAccess",
      "Effect": "Allow",
      "Principal": {
        "Service": "logs.us-east-1.amazonaws.com"
      },
      "Action": [
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::your-unique-log-bucket-name/*",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "YOUR_AWS_ACCOUNT_ID"
        }
      }
    }
  ]
}
```

Replace the bucket name, account ID, and region with your actual values. For production, also restrict access using the appropriate source ARN conditions.

Apply the bucket policy:

```bash
aws s3api put-bucket-policy \
  --bucket your-unique-log-bucket-name \
  --policy file://bucket-policy.json
```

## Step 4: Create an IAM Role for Lambda

Create a trust policy file named `trust-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Create the IAM role:

```bash
aws iam create-role \
  --role-name CloudWatchLogsExportLambdaRole \
  --assume-role-policy-document file://trust-policy.json
```

Attach the basic Lambda execution policy:

```bash
aws iam attach-role-policy \
  --role-name CloudWatchLogsExportLambdaRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

Create a custom IAM policy for the CloudWatch Logs export operation.

Example permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateExportTask",
        "logs:DescribeExportTasks",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ],
      "Resource": "*"
    }
  ]
}
```

Save this as `lambda-logs-policy.json` and create the policy:

```bash
aws iam create-policy \
  --policy-name CloudWatchLogsExportPolicy \
  --policy-document file://lambda-logs-policy.json
```

Attach the policy to the Lambda role using its ARN:

```bash
aws iam attach-role-policy \
  --role-name CloudWatchLogsExportLambdaRole \
  --policy-arn YOUR_POLICY_ARN
```

## Step 5: Create the AWS Lambda Function

Create a Python Lambda function to initiate the CloudWatch Logs export operation.

Example Python structure:

```python
import boto3
import os
import time

logs = boto3.client("logs")

def lambda_handler(event, context):

    log_group = os.environ["LOG_GROUP_NAME"]
    bucket = os.environ["S3_BUCKET_NAME"]

    end_time = int(time.time() * 1000)
    start_time = end_time - (24 * 60 * 60 * 1000)

    response = logs.create_export_task(
        logGroupName=log_group,
        fromTime=start_time,
        to=end_time,
        destination=bucket,
        destinationPrefix="cloudwatch-logs"
    )

    print("Export task created:", response["taskId"])

    return {
        "statusCode": 200,
        "body": "CloudWatch Logs export task initiated successfully"
    }
```

Save the file as `lambda_function.py`.

Package the Lambda function:

```bash
zip function.zip lambda_function.py
```

Create the Lambda function:

```bash
aws lambda create-function \
  --function-name CloudWatchLogsToS3 \
  --runtime python3.12 \
  --role YOUR_LAMBDA_ROLE_ARN \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip \
  --timeout 60
```

Configure environment variables:

```bash
aws lambda update-function-configuration \
  --function-name CloudWatchLogsToS3 \
  --environment "Variables={LOG_GROUP_NAME=/aws/ec2/application-logs,S3_BUCKET_NAME=your-unique-log-bucket-name}"
```

Replace the example values with your actual configuration.

## Step 6: Configure Amazon EventBridge

Create a scheduled EventBridge rule.

Example: Run once every day.

```bash
aws events put-rule \
  --name CloudWatchLogsDailyExport \
  --schedule-expression "rate(1 day)" \
  --state ENABLED
```

Add the Lambda function as the EventBridge target:

```bash
aws events put-targets \
  --rule CloudWatchLogsDailyExport \
  --targets "Id"="1","Arn"="YOUR_LAMBDA_FUNCTION_ARN"
```

Allow EventBridge to invoke Lambda:

```bash
aws lambda add-permission \
  --function-name CloudWatchLogsToS3 \
  --statement-id AllowEventBridgeInvoke \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn YOUR_EVENTBRIDGE_RULE_ARN
```

Now EventBridge can automatically invoke the Lambda function according to the configured schedule.

## Step 7: Test the Lambda Function

Invoke the Lambda function manually:

```bash
aws lambda invoke \
  --function-name CloudWatchLogsToS3 \
  response.json
```

View the response:

```bash
cat response.json
```

Check the Lambda logs:

```bash
aws logs describe-log-groups
```

Check export task status:

```bash
aws logs describe-export-tasks
```

The export task may take time to complete because CloudWatch Logs processes exports asynchronously.

## Step 8: Verify Exported Files in Amazon S3

List the S3 bucket contents:

```bash
aws s3 ls s3://your-unique-log-bucket-name/ --recursive
```

Download exported logs if required:

```bash
aws s3 cp s3://your-unique-log-bucket-name/ ./downloaded-logs/ --recursive
```

Verify that the exported log files are available in the destination bucket.

---

# 📂 Project Structure

```text
AWS-CloudWatch-Logs-to-S3-Automation-Project/
│
├── lambda_function.py
├── trust-policy.json
├── lambda-logs-policy.json
├── bucket-policy.json
├── function.zip
├── response.json
└── README.md
```

*Adjust the structure to match the actual files in your repository.*

# 🔍 Important Considerations

- The destination S3 bucket must be in the same AWS Region as the CloudWatch Logs being exported.
- The Lambda execution role needs permission to initiate export tasks.
- The S3 bucket policy must allow CloudWatch Logs to write exported objects.
- CloudWatch Logs export tasks are asynchronous.
- Only one active CloudWatch Logs export task is allowed per account per Region at a time.
- Configure appropriate time ranges to avoid unnecessary repeated exports.
- Avoid overlapping scheduled export tasks.
- Use least-privilege IAM permissions and protect AWS credentials.

# 📊 Expected Results

- CloudWatch Logs are collected and stored.
- EventBridge automatically triggers Lambda.
- Lambda initiates the log export process.
- CloudWatch Logs exports the selected log data.
- Exported files are stored in Amazon S3.
- The process reduces manual log export operations.

# 🎯 Key Learnings

- Amazon CloudWatch Logs management.
- AWS Lambda automation using Python and Boto3.
- EventBridge scheduled execution.
- CloudWatch Logs to Amazon S3 integration.
- IAM roles and permissions.
- AWS CLI commands and serverless automation.
- Centralized log storage and management.

# 👩‍💻 Author

**Vyshnavi Srikakulam**

Cloud & DevOps Engineer

GitHub: https://github.com/Vyshnavi132005

Project Repository: https://github.com/Vyshnavi132005/AWS-CloudWatch-Logs-to-S3-Automation-Project
