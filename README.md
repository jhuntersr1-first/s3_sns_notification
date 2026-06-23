# S3 → Lambda → SNS Upload Notification Pipeline

![Terraform](https://img.shields.io/badge/IaC-Terraform-844FBA?logo=terraform)
![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)
![S3](https://img.shields.io/badge/Storage-Amazon%20S3-569A31?logo=amazons3)
![Lambda](https://img.shields.io/badge/Compute-AWS%20Lambda-FF9900?logo=awslambda)
![SNS](https://img.shields.io/badge/Messaging-Amazon%20SNS-FF4F00)
![Python](https://img.shields.io/badge/Runtime-Python%203.12-blue?logo=python)
![IAM](https://img.shields.io/badge/Security-Least%20Privilege-red?logo=amazonaws)
![Serverless](https://img.shields.io/badge/Architecture-Event%20Driven-blueviolet)
![License](https://img.shields.io/badge/License-MIT-blue)

## Overview

This module provisions a fully automated, event-driven notification pipeline on AWS: any object created in an S3 bucket triggers a Lambda function, which publishes a formatted message to an SNS topic for delivery to a subscribed email address. Common real-world applications include upload auditing, ingestion-pipeline alerting, and lightweight monitoring for buckets that receive infrequent or business-critical files.

Every resource in this stack — the bucket, the function, the topic, and the IAM roles connecting them — is defined and deployed through Terraform. There are no manual console steps required to provision the infrastructure.

## Architecture

```
S3 Bucket
    │  s3:ObjectCreated:*
    ▼
Lambda Function  ──►  SNS Topic  ──►  Email Subscription
(S3ToSNSLambda)        (upload_notifications)
```

The S3 bucket notification triggers the Lambda function on any object-creation event (`Put`, `Post`, `Copy`, or multipart upload completion). The Lambda function parses the S3 event payload, formats a human-readable message, and publishes it to the SNS topic, which fans it out to the confirmed email subscription.

## Skills Demonstrated

- Event-driven serverless architecture on AWS (S3 → Lambda → SNS)
- Infrastructure as Code with modular, single-responsibility Terraform files
- IAM least-privilege role design — the Lambda execution role is scoped to `sns:Publish` on a single topic ARN, not a managed full-access policy
- Defense-in-depth resource policies — both the IAM role and the SNS topic policy independently restrict who can publish, with the topic policy further conditioned on the exact Lambda function ARN via `aws:SourceArn`
- S3 bucket hardening via `aws_s3_bucket_public_access_block`
- Structured error handling and CloudWatch logging in the Lambda function, including per-record exception isolation so one malformed event doesn't fail the entire batch
- Terraform-managed Lambda packaging (`archive_file` + `local_file`) without committing build artifacts to source control

## Repository Structure

```
.
├── main.tf            # Provider, version constraints, data sources
├── variables.tf        # Input variable definitions
├── s3.tf               # S3 bucket, public access block, event notification
├── lambda.tf           # Lambda source, IAM role/policies, function resource
├── sns.tf              # SNS topic, topic policy, email subscription
├── outputs.tf          # Output values (bucket name, ARNs, subscription reminder)
├── .gitignore
└── README.md
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= 1.3.0
- AWS CLI configured with credentials that have permission to create S3, Lambda, SNS, and IAM resources
- A valid email address to receive notifications

## Usage

1. Clone the repository and navigate into it.

2. Initialize Terraform:
   ```bash
   terraform init
   ```

3. Review the plan, supplying your notification email (required — there is no default):
   ```bash
   terraform plan -var="notification_email=you@example.com"
   ```

4. Apply:
   ```bash
   terraform apply -var="notification_email=you@example.com"
   ```

5. **Confirm the SNS subscription.** After `apply` completes, AWS sends a confirmation email to the address you provided. The subscription remains in `PendingConfirmation` status — and no notifications will be delivered — until you click the confirmation link. The `subscription_note` output will remind you of this every time you run `terraform apply` or `terraform output`.

> To avoid passing the email on the command line every time, create a `terraform.tfvars` file (already excluded via `.gitignore`):
> ```hcl
> notification_email = "you@example.com"
> ```

## Inputs

| Name | Description | Type | Default |
|---|---|---|---|
| `aws_region` | AWS region to deploy resources into | `string` | `"us-east-1"` |
| `bucket_name` | Globally unique name for the S3 bucket | `string` | `"s3snslambda-project"` |
| `sns_topic_name` | Name for the SNS topic | `string` | `"s3-email-notification"` |
| `notification_email` | Email address to receive upload notifications | `string` | *(required, no default)* |
| `lambda_function_name` | Name of the Lambda function | `string` | `"S3ToSNSLambda"` |

## Outputs

| Name | Description |
|---|---|
| `s3_bucket_name` | Name of the S3 upload bucket |
| `sns_topic_arn` | ARN of the SNS notification topic |
| `lambda_function_name` | Name of the Lambda function |
| `lambda_function_arn` | ARN of the Lambda function |
| `subscription_note` | Reminder to confirm the SNS email subscription |

## Testing

1. Confirm the SNS email subscription (see Usage, step 5) — notifications won't deliver until this is done.
2. Get the bucket name from Terraform output:
   ```bash
   terraform output s3_bucket_name
   ```
3. Upload a test file:
   ```bash
   aws s3 cp ./test-file.txt s3://$(terraform output -raw s3_bucket_name)/
   ```
4. Within 15–30 seconds, check the inbox for the configured `notification_email`. The message includes the bucket name, object key, size, region, event type, and a direct console link to the file.

For troubleshooting, inspect Lambda execution logs in **CloudWatch → Log groups → `/aws/lambda/S3ToSNSLambda`**.

| Symptom | Likely Cause | Resolution |
|---|---|---|
| No email received | Subscription not confirmed | Check the inbox/spam folder for the AWS confirmation email and click the link |
| No email received | `SNS_TOPIC_ARN` not passed to Lambda | Verify `terraform apply` completed successfully and the environment variable is set on the function |
| Lambda execution error | IAM permissions issue | Confirm `aws_iam_role_policy_attachment.lambda_basic` and `aws_iam_role_policy.lambda_sns_publish` applied without error |
| Lambda not triggered | Event notification misconfigured | Confirm `aws_s3_bucket_notification.trigger_lambda` applied and `aws_lambda_permission.allow_s3_invoke` exists before it |
| SNS publish error | Topic policy too restrictive | Verify the `aws:SourceArn` condition in `sns.tf` matches the deployed Lambda function ARN |

## Cleanup

```bash
terraform destroy -var="notification_email=you@example.com"
```

This removes all resources provisioned by this module, including the S3 bucket. Note that `aws_s3_bucket` will fail to delete if the bucket still contains objects — empty it first if you uploaded test files:
```bash
aws s3 rm s3://$(terraform output -raw s3_bucket_name)/ --recursive
```

## Future Improvements

- Add a dead-letter queue (DLQ) for failed Lambda invocations
- Move the SNS topic ARN and other identifiers to AWS Systems Manager Parameter Store or Secrets Manager rather than plain environment variables
- Support multiple notification protocols (SMS, Slack webhook via a second Lambda) in addition to email
- Add a remote state backend (S3 + DynamoDB locking) for team use
- Wrap `terraform plan`/`apply` in a CI/CD pipeline with `tflint` and `checkov` security gates

## Acknowledgments

Lambda notification logic originally adapted from [Derrick](https://github.com/derrickSh43/SNSfromS3withLambda/blob/main/SNS.py).
