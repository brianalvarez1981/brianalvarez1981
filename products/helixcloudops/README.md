# HelixCloudOps

HelixCloudOps is HelixGuardian's AWS-native cloud operations platform, developed through the work begun at AgenticFlowPro. It brings incident response, security and compliance workflows, cost optimization, and observability into an operational workflow with human oversight.

## Status

The product has a public website and an AWS Marketplace listing. Implemented capabilities and tested release scopes differ by workflow and tier; a listing is not proof that every capability is accepted for production.

## Engineering work

- Operational agents and runbook-oriented workflows for investigating findings and preparing changes.
- Governance through HelixSpine: approval records, action context, execution evidence, and rollback support for supported actions.
- Cross-account AWS access using IAM roles and temporary STS credentials, with tenant-aware controls.
- Python/FastAPI services, a TypeScript/Next.js interface, and AWS infrastructure managed with Terraform and Kubernetes/EKS.
- Automated backend/frontend checks, dependency review, source-policy checks, and release safeguards.

Brian's contribution spans product direction, architecture, implementation, evaluation, and delivery. Collaborators contribute to business development, onboarding, and acceptance testing.

## Operating boundaries

Customer-facing changes require the applicable authorization and approval. Advice, an approved proposal, an executed action, and a verified outcome are separate states. Compliance workflows support evidence gathering and review; they do not confer compliance certification.

HelixPredict.dt experiments and HelixOS research are described separately and are not implied to be included features.

[Product website](https://helixcloudops.com/) · [AWS Marketplace listing](https://aws.amazon.com/marketplace/pp/prodview-hmoafn3bsrvm6)

[Back to Brian's profile](../../README.md) · [HelixGuardian](https://helixguardian.com/)
