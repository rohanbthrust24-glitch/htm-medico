# 0006 Hosting and delivery
Status: Accepted · Date: 21/12/2026 · Decider: project owner
## Context
Owner chose EC2 everywhere, AWS CodeCommit/CodeBuild/CodePipeline, Cloudflare in front.
## Decision
Docker on EC2 ASGs behind ALB; Cloudflare edge; Dev/UAT/Prod in one AWS account with strict separation; baked AMIs; rolling deploys; SSM only (no SSH).
## Consequences
One account is weaker isolation: separate VPCs, KMS keys, IAM roles; no prod data in lower envs.
## Alternatives considered
Fargate/EKS (declined).
