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

## SSO Configuration (Using AWS IAM Identity Center)

This project uses **AWS IAM Identity Center** (SSO) for secure, credential-free access
instead of long-lived IAM access keys or the root account.

### 1. First-time Setup — Configure the AWS CLI with SSO

Run this command once to link your AWS CLI to your organization's SSO portal:

```bash
aws configure sso
```

You will be prompted interactively:

| Prompt | What to enter |
|---|---|
| SSO session name | `lamda-automation` (or any name you choose) |
| SSO start URL | `https://d-1234567890.awsapps.com/start` (from your admin) |
| SSO region | `ap-south-1` (where your Identity Center is enabled) |
| SSO registration scopes | `sso:account:access` |
| Default client region | `ap-south-1` (your deployment region) |
| Default output format | `json` |
| Profile name | `lamda-automation` |

This creates a profile in `~/.aws/config` that references your SSO session.

### 2. Log In to Get Temporary Credentials

Each time your session expires (typically every 8-12 hours), re-authenticate:

```bash
aws sso login --profile lamda-automation
```

A browser window opens. Sign in with your corporate credentials (Google Workspace,
Okta, Azure AD, or whatever your org uses). When the CLI says "Successfully logged
in", you're authenticated.

### 3. Export the Profile — Tell Terraform Which Session to Use

```bash
export AWS_PROFILE=lamda-automation
```

This sets the active profile for all subsequent AWS SDK and Terraform calls.

### 4. Initialize Terraform with the Backend

```bash
terraform init -backend-config=backend.config
```

Terraform reads your SSO session credentials via `export AWS_PROFILE`. The backend
config points to your S3 bucket for remote state storage.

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

### 3. Schedule Configuration

The EventBridge rules in `main.tf` use the following recurring schedules:

| Action | Day | Time (IST) | Time (UTC) | Cron Expression |
|---|---|---|---|---|
| Stop | Friday | 6:00 PM | 12:30 UTC | `cron(30 12 ? * FRI *)` |
| Start | Monday | 8:00 AM | 02:30 UTC | `cron(30 2 ? * MON *)` |

**IST to UTC conversion:**
- Friday 6:00 PM IST = 18:00 - 05:30 = 12:30 UTC
- Monday 8:00 AM IST = 08:00 - 05:30 = 02:30 UTC

EventBridge cron runs on UTC. IST does not observe Daylight Saving.

## Deployment Commands (Full Workflow)

```bash
# 1. Log in with SSO
aws sso login --profile lamda-automation

# 2. Set the active profile
export AWS_PROFILE=lamda-automation

# 3. Initialize Terraform (downloads providers + connects to S3 backend)
terraform init -backend-config=backend.config

# 4. Preview the changes
terraform plan -var-file=dev.tfvars

# 5. Apply the infrastructure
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
