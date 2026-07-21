# AWS Lambda EC2 Auto Scheduler using Terraform

A serverless, Infrastructure-as-Code solution to automatically start and stop
EC2 instances on a schedule using AWS Lambda, Amazon EventBridge, and Terraform.

## Problem Statement

Development and QA EC2 instances are often required only during business hours,
but are left running 24x7. This wastes compute cost on nights and weekends.

This project automates the process so that:

- EC2 instances automatically **stop every Friday at 8:00 PM IST**
- EC2 instances automatically **start every Monday at 8:00 AM IST**
- No manual intervention is required
- The solution is reliable, repeatable, and managed as Infrastructure as Code (IaC)

## Architecture

```text
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  EventBridge    │────▶│  AWS Lambda     │────▶│  EC2 API        │
│  Scheduled Rule │     │  (Python/Boto3) │     │  Start/Stop     │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐
                       │  CloudWatch     │
                       │  Logs           │
                       └─────────────────┘
```

## Technologies Used

- Terraform >= 1.5.0
- AWS Lambda (Python 3.12)
- Boto3 (AWS SDK for Python)
- Amazon EventBridge
- IAM Roles & Policies
- Amazon EC2
- Amazon CloudWatch Logs
- Amazon S3 (Terraform remote state backend)

## Solution Workflow

1. Terraform provisions all AWS resources.
2. EventBridge runs on a predefined schedule.
3. EventBridge invokes the AWS Lambda function.
4. Lambda reads the requested action (`start` or `stop`).
5. Using Boto3, Lambda calls the EC2 API.
6. The specified EC2 instances are started or stopped automatically.
7. CloudWatch Logs capture every execution for monitoring and troubleshooting.

## Prerequisites

- AWS account access via **IAM Identity Center (SSO)** or an IAM user with
  sufficient permissions. Do **not** use the AWS root account for daily work.
- Terraform >= 1.5.0 installed.
- AWS CLI installed (optional but recommended).
- An S3 bucket for Terraform remote state (update `backend.config`).
- EC2 instance IDs to manage (update `dev.tfvars`).

## AWS SSO Login (Recommended for Company Environments)

Most companies do **not** hand out root account credentials. Instead, they use
**AWS IAM Identity Center** (formerly AWS SSO). Follow these steps to log in:

1. **Open the AWS access portal URL** provided by your organization.
   Example: `https://mycompany.awsapps.com/start`
2. **Sign in** with your corporate identity provider credentials
   (e.g., Okta, Azure AD, Google Workspace, or IAM Identity Center).
3. **Choose the AWS account** you want to access (e.g., `dev`, `prod`).
4. **Choose a permission set** (role) such as `PowerUserAccess` or a custom
   CloudEngineering role. Click **Management console** for console access or
   **Command line or programmatic access** for CLI/API access.
5. **For CLI access**, click **Command line or programmatic access** and either:
   - Copy the export commands for `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
     and `AWS_SESSION_TOKEN`, then paste them into your terminal, or
   - Click **Mac/Linux** or **Windows** to download a CSV.
6. **Configure AWS CLI with SSO** (one-time setup):

   ```bash
   aws configure sso
   # SSO start URL: https://mycompany.awsapps.com/start
   # SSO region: us-east-1 (or your Identity Center region)
   # SSO registration scopes: sso:account:access
   # Choose account and role when prompted
   # Default region: eu-west-1 (or your target region)
   # Default output: json
   ```

7. **Log in from the CLI**:

   ```bash
   aws sso login --profile my-dev-profile
   ```

8. **Run Terraform with the profile**:

   ```bash
   export AWS_PROFILE=my-dev-profile
   terraform init -backend-config=backend.config
   terraform plan -var-file=dev.tfvars
   terraform apply -var-file=dev.tfvars -auto-approve
   ```

## Configuration

### 1. Update backend configuration

Edit `backend.config` with your S3 bucket and state key:

```hcl
bucket="your-terraform-state-bucket"
key="lambda-ec2-scheduler/terraform.tfstate"
region="eu-west-1"
encrypt=true
```

### 2. Update instance IDs

Edit `dev.tfvars` to add or remove EC2 instance IDs. The Lambda function
accepts any number of instance IDs:

```hcl
aws_region="eu-west-1"
project_name="ec2-scheduler"
environment="dev"
instance_ids=["i-0f3c3803eb195f39b","i-08520751c60e29e6e","i-0123456789abcdef0"]
```

### 3. Update the schedule (optional)

The current EventBridge rules in `main.tf` are configured with placeholder cron
expressions. Replace them with the correct IST schedule:

- **Stop**: Friday 8:00 PM IST = `cron(0 14 ? * FRI *)` (IST = UTC+5:30)
- **Start**: Monday 8:00 AM IST = `cron(30 2 ? * MON *)`

EventBridge cron uses UTC, so convert IST to UTC accordingly. Daylight Saving
Time does not apply to IST.

## Deployment Commands

```bash
terraform init -backend-config=backend.config
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars -auto-approve
```

## Destroy

```bash
terraform destroy -var-file=dev.tfvars -auto-approve
```

## Business Benefits

- Reduce AWS infrastructure costs by stopping idle instances outside business hours.
- Eliminate repetitive manual work.
- Improve operational efficiency.
- Use a serverless architecture with minimal maintenance.
- Manage infrastructure through Terraform.
- Follow Infrastructure as Code best practices.

## Security Best Practices

- **Never use the AWS root account** for deployments. Use IAM Identity Center (SSO)
  or a least-privilege IAM role.
- Scope the Lambda IAM policy to the specific EC2 instances when possible.
- Enable S3 bucket encryption and versioning for the Terraform state bucket.
- Use DynamoDB state locking for team environments.
- Store sensitive values in AWS Secrets Manager or SSM Parameter Store, not in
  plain-text `.tfvars` files.
- Review CloudTrail and CloudWatch Logs regularly.

## Monitoring and Troubleshooting

- View Lambda logs in **CloudWatch Logs** under the log group
  `/aws/lambda/<project_name>-scheduler`.
- Check the EventBridge rule metrics to confirm invocations.
- Verify the Lambda IAM role has `ec2:StartInstances` and `ec2:StopInstances`
  permissions.

## Limitations and Future Improvements

- The current schedule is hardcoded in `main.tf`. Consider making it a variable.
- The Lambda policy allows `Resource="*"`. In production, restrict it to specific
  EC2 instance ARNs.
- Add SNS or Slack notifications for failed executions.
- Add unit tests for `lambda_function.py`.
- Use DynamoDB for Terraform state locking in team environments.
- Support multiple environments (`dev`, `staging`, `prod`) with workspace or
  separate `.tfvars` files.

## License

This project is provided as-is for educational and internal use.
