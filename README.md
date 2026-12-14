# ☁️ AWS CloudWatch Logs to Amazon S3 Automation

<p align="center">
  <img src="https://img.shields.io/badge/AWS-CloudWatch%20Logs-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/AWS-Lambda-orange?logo=awslambda" />
  <img src="https://img.shields.io/badge/AWS-EventBridge-purple?logo=amazonaws" />
  <img src="https://img.shields.io/badge/AWS-S3-green?logo=amazons3" />
  <img src="https://img.shields.io/badge/Automation-Python-blue?logo=python" />
</p>

## 📌 Project Overview

This project demonstrates automated exporting of application logs from Amazon CloudWatch Logs to Amazon S3 using AWS Lambda and Amazon EventBridge.

Application logs generated on an EC2 instance are collected and stored in CloudWatch Logs. Amazon EventBridge triggers a Lambda function based on a configured schedule. The Lambda function initiates a CloudWatch Logs export task, and the exported log files are stored in an S3 bucket.

This automation reduces manual log backup activities and supports long-term log storage.

## 🎯 Project Objectives

- Collect application logs from EC2 instances.
- Monitor and store logs using Amazon CloudWatch Logs.
- Automate log export using AWS Lambda and Python.
- Schedule automated execution using Amazon EventBridge.
- Store exported log files in Amazon S3.
- Understand AWS IAM roles and service permissions.

## 🛠️ AWS Services and Tools

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Generates application logs |
| Amazon CloudWatch Logs | Collects and stores logs |
| Amazon EventBridge | Schedules Lambda execution |
| AWS Lambda | Initiates automated log export |
| Amazon S3 | Stores exported log files |
| AWS IAM | Manages permissions between services |
| Python / Boto3 | Automates AWS operations |

---

## 🔄 Project Architecture & Workflow

The project follows this five-stage workflow:

| Stage | AWS Service | Responsibility |
|:---:|---|---|
| 1 | 🖥️ **EC2 / Application Logs** | Log generation |
| ⬇️ | | |
| 2 | ☁️ **Amazon CloudWatch Logs** | Log collection and storage |
| ⬇️ | | |
| 3 | ⏰ **Amazon EventBridge** | Scheduled trigger |
| ⬇️ | | |
| 4 | ⚡ **AWS Lambda** | Automated log export |
| ⬇️ | | |
| 5 | 🪣 **Amazon S3** | Exported log storage |

**Workflow:** EC2 → CloudWatch Logs → EventBridge → Lambda → S3

---

## ⚙️ Step-by-Step Implementation

### Step 1: Launch an EC2 Instance

1. Open the AWS Management Console.
2. Navigate to Amazon EC2.
3. Launch an EC2 instance.
4. Select an Amazon Linux or Ubuntu AMI.
5. Configure the required security group.
6. Connect to the instance using SSH.

Generate a sample application log:

```bash
sudo mkdir -p /var/log/myapp

echo "Application started successfully" | sudo tee -a /var/log/myapp/application.log

echo "Application is running" | sudo tee -a /var/log/myapp/application.log

cat /var/log/myapp/application.log
```

### Step 2: Configure Amazon CloudWatch Logs

1. Open Amazon CloudWatch.
2. Navigate to Logs → Log groups.
3. Create a log group.

Example:

```text
/ec2/application/logs
```

4. Configure the CloudWatch Agent on the EC2 instance to collect the application log file.
5. Configure the agent to send logs to the CloudWatch Log Group.
6. Start the CloudWatch Agent.
7. Verify that application logs are appearing in CloudWatch Logs.

Example CloudWatch Agent configuration:

```json
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/myapp/application.log",
            "log_group_name": "/ec2/application/logs",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
```

### Step 3: Create an Amazon S3 Bucket

1. Open the Amazon S3 console.
2. Create a bucket.
3. Choose a globally unique bucket name.
4. Select the same AWS Region as the CloudWatch Log Group.
5. Keep Block Public Access enabled.
6. Create the bucket.

Example:

```text
my-cloudwatch-logs-backup-bucket
```

The S3 bucket will be used as the destination for exported CloudWatch Logs.

### Step 4: Configure S3 Bucket Permissions

CloudWatch Logs requires permission to write exported log data into the destination S3 bucket.

Add a bucket policy similar to the following. Replace the placeholders with your actual values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CloudWatchLogsExport",
      "Effect": "Allow",
      "Principal": {
        "Service": "logs.REGION.amazonaws.com"
      },
      "Action": [
        "s3:GetBucketAcl",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR_BUCKET_NAME",
        "arn:aws:s3:::YOUR_BUCKET_NAME/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "YOUR_ACCOUNT_ID"
        }
      }
    }
  ]
}
```

Replace `REGION`, `YOUR_BUCKET_NAME`, and `YOUR_ACCOUNT_ID` with your AWS values. Follow the CloudWatch Logs export documentation for the appropriate source ARN restrictions for your configuration.

### Step 5: Create an IAM Role for Lambda

1. Open IAM.
2. Navigate to Roles.
3. Create a new role.
4. Select AWS Lambda as the trusted entity.
5. Attach the required permissions.

Example inline permissions policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateExportTask",
        "logs:DescribeLogGroups",
        "logs:DescribeExportTasks"
      ],
      "Resource": "*"
    }
  ]
}
```

Also attach the basic Lambda execution permissions policy so that the function can write its execution logs to CloudWatch.

### Step 6: Create the AWS Lambda Function

1. Open AWS Lambda.
2. Click Create function.
3. Select Author from scratch.
4. Enter a function name.

Example:

```text
CloudWatchLogsToS3
```

5. Select Python as the runtime.
6. Choose the IAM execution role created earlier.
7. Create the function.

#### Python Lambda Code

The function below starts an export task for the previous one-hour period. Replace the configuration values with your actual AWS resources.

```python
import boto3
import os
import time

logs = boto3.client("logs")

LOG_GROUP_NAME = os.environ["LOG_GROUP_NAME"]
S3_BUCKET_NAME = os.environ["S3_BUCKET_NAME"]
S3_PREFIX = os.environ.get("S3_PREFIX", "cloudwatch-logs")

def lambda_handler(event, context):

    end_time = int(time.time() * 1000)
    start_time = end_time - (60 * 60 * 1000)

    response = logs.create_export_task(
        logGroupName=LOG_GROUP_NAME,
        fromTime=start_time,
        to=end_time,
        destination=S3_BUCKET_NAME,
        destinationPrefix=S3_PREFIX
    )

    print("CloudWatch export task created:")
    print(response["taskId"])

    return {
        "statusCode": 200,
        "message": "CloudWatch Logs export task initiated",
        "taskId": response["taskId"]
    }
```

#### Configure Lambda Environment Variables

Navigate to Lambda → Configuration → Environment variables.

Add:

| Variable | Example |
|---|---|
| LOG_GROUP_NAME | /ec2/application/logs |
| S3_BUCKET_NAME | my-cloudwatch-logs-backup-bucket |
| S3_PREFIX | cloudwatch-logs |

Deploy the Lambda function.

**Note:** CloudWatch Logs export tasks run asynchronously. The Lambda function starts the export; it does not directly upload the log files. Only one active export task per account and Region can run at a time, so schedule executions accordingly.

### Step 7: Configure Amazon EventBridge

1. Open Amazon EventBridge.
2. Navigate to Rules or Scheduler.
3. Create a schedule.
4. Configure the required schedule expression.

Example: Run every hour.

```text
rate(1 hour)
```

5. Select AWS Lambda as the target.
6. Choose the `CloudWatchLogsToS3` function.
7. Configure the required invocation permissions.
8. Create the schedule.

EventBridge now invokes the Lambda function automatically according to the configured schedule.

### Step 8: Test the Complete Automation

1. Generate application logs on the EC2 instance.
2. Verify the logs in Amazon CloudWatch Logs.
3. Test the Lambda function.
4. Check the Lambda execution logs in CloudWatch.
5. Verify the export task status.
6. Open the S3 bucket.
7. Confirm that the exported log files are available.

Useful AWS CLI commands:

Check log groups:

```bash
aws logs describe-log-groups \
  --log-group-name-prefix "/ec2/application/logs"
```

Check export tasks:

```bash
aws logs describe-export-tasks
```

Check files in S3:

```bash
aws s3 ls s3://YOUR_BUCKET_NAME/cloudwatch-logs/ --recursive
```

---

## 📂 Expected S3 Output Structure

The exported files are stored under the configured S3 destination prefix.

Example:

```text
my-cloudwatch-logs-backup-bucket/
│
└── cloudwatch-logs/
    └── exported-log-files/
```

The exact object names and folder structure are generated by the CloudWatch Logs export process.

## ✅ Project Outcome

Successfully implemented a scheduled log export automation workflow using Amazon CloudWatch Logs, Amazon EventBridge, AWS Lambda, and Amazon S3.

The solution demonstrates how AWS serverless services can automate log export operations and store application logs for long-term retention.

## 📚 Key Learnings

- Configuring EC2 application log collection.
- Working with CloudWatch Log Groups and Log Streams.
- Creating scheduled triggers using EventBridge.
- Automating AWS services using Lambda and Python Boto3.
- Exporting CloudWatch Logs to Amazon S3.
- Configuring IAM roles and S3 bucket policies.

## 👩‍💻 Author

**Vyshnavi Srikakulam**

Cloud & DevOps Engineer

[GitHub Profile](https://github.com/Vyshnavi132005)

[Project Repository](https://github.com/Vyshnavi132005/AWS-CloudWatch-Logs-to-S3-Automation-Project)
