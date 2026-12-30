# DevOps Project: Automated Deployment to AWS

A small Python web app, packaged with Docker and deployed to AWS EC2 through a CI/CD pipeline.

## Architecture

```mermaid
flowchart LR
  A[git push] --> B[GitHub Actions: build and test]
  B --> C[Temporary AWS access via OIDC]
  C --> D[AWS Systems Manager]
  D --> E[EC2: pull, build, run container]
  F[Terraform] -.creates.-> E
```

## Tools
Python, Docker, GitHub Actions, Terraform, AWS (EC2, IAM, Systems Manager, CloudWatch, SNS)

## How it works
1. A push to `main` builds the image and checks that the app responds.
2. If the test passes, GitHub gets temporary AWS access (no stored access keys).
3. Systems Manager tells the server to pull the code and restart the container.

## Run locally
```bash
docker build -t devops-app .
docker run --rm -p 8000:8000 devops-app
```

## Create the infrastructure
```bash
cd terraform
terraform init
terraform apply
```
Then add the `deploy_role_arn` output as a GitHub secret named `AWS_ROLE_ARN`.
Run `terraform destroy` when finished.

## Screenshot
![App running on AWS](screenshot.png)

## Next improvements
Application logs, HTTPS, and remote Terraform state.
