# Week 9: AWS Fundamentals

Phase 3 begins. General knowledge; AWS consoles and free-tier terms change → check current AWS docs and pricing.

## Goal

Learn the few AWS services an AI backend needs; deploy a "hello" container by week's end.

## Cost safety first

1. New account; **MFA on root**.
2. **Budget with email alert** at a small amount, before anything else.
3. Never use root for daily work → IAM user or IAM Identity Center.
4. Never commit access keys. Delete resources after practising.
5. One region only.

## Services to learn

| Service | What it is | You use it for |
| --- | --- | --- |
| IAM | Users, roles, policies | Who and what may do what |
| VPC | Private network | Isolating services |
| EC2 | Virtual machines | Simplest place to run Docker |
| ECR | Container registry | Storing your images |
| ECS + Fargate | Containers without managing servers | The API in production |
| S3 | Object storage | Documents, model files, logs |
| RDS | Managed PostgreSQL | App data, pgvector |
| Secrets Manager / Parameter Store | Secret storage | API keys |
| CloudWatch | Logs, metrics, alarms | Monitoring |
| Application Load Balancer | HTTP entry point | HTTPS, routing, health checks |
| Lambda | Functions on demand | Small event-driven jobs |
| Bedrock | Managed foundation models | Calling models inside AWS |

## IAM in one page

- **User**: person or long-lived identity.
- **Role**: identity assumed temporarily by a service or person. Prefer roles over users with keys.
- **Policy**: JSON allowing/denying actions on resources.
- **Least privilege**: only the actions and resources needed.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::my-docs-bucket/*"
  }]
}
```

ECS task roles:

- **Task role** → what your code may call.
- **Execution role** → what ECS needs to pull the image and write logs.

## Networking basics

- VPC: **public subnets** (internet-reachable) and **private subnets** (not).
- Load balancer → public subnets; containers and databases → private.
- **Security group** = firewall on a resource:
  - port 443 to the load balancer from anywhere;
  - app port only from the load balancer;
  - database port only from the app.

## Do

1. Account, MFA, budget alert, admin user.
2. Install and configure the AWS CLI. Run `aws sts get-caller-identity`.
3. Create an S3 bucket; upload and download a file from the CLI and from Python with `boto3`.
4. Launch a small EC2 instance, SSH in, install Docker, run your FastAPI container, open it in the browser.
5. Store an API key in Secrets Manager; read it from Python.
6. Send app logs to CloudWatch; find them in the console.
7. **Terminate the instance** at the end.

## Checkpoint

- [ ] You can explain user, role and policy.
- [ ] You can explain public and private subnets and security groups.
- [ ] Your container ran on EC2.
- [ ] A budget alert exists.

## Interview questions

1. What is the difference between an IAM user and a role?
2. Why put a database in a private subnet?
3. Where do you keep an LLM API key on AWS?
4. EC2, ECS Fargate or Lambda for a streaming chat API, and why?
