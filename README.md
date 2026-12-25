### Hi, I'm Mubashir 👋

**Site Reliability / DevOps Engineer.** I run production AWS for a healthcare SaaS platform (60+ client environments, HIPAA and SOC 2): Terraform, ECS, PostgreSQL on RDS, CI/CD and observability, plus automation that cuts manual work.

[![Portfolio](https://img.shields.io/badge/Portfolio-mfused07.github.io-0a0a0c?style=flat-square)](https://mfused07.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mfused07-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mfused07/)
[![Medium](https://img.shields.io/badge/Medium-@mubashir1998-12100E?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@mubashir1998)
[![AWS DevOps Pro](https://img.shields.io/badge/AWS_Certified-DevOps_Engineer_Professional-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)](https://www.credly.com/badges/2d5688e1-7d15-4875-85cd-b52bcc95b583)

#### What I work on
- **Infrastructure as code:** shared Terraform module library, version pinning and lockfile standards, importing live resources with zero downtime.
- **Platform:** standard ECS / Fargate hosting, tag-based CodePipeline releases, a live multi-site network moved onto Transit Gateway in Terraform.
- **Reliability:** PostgreSQL tuning with Performance Insights, Multi-AZ and read replicas, automated scrubbed restores.
- **Observability:** Prometheus and Grafana, CloudWatch, PagerDuty with owner routing, Fluent Bit to OpenSearch.
- **Automation and AI:** a Slack ChatOps platform and Amazon Bedrock agents for alert triage and cost anomalies.

#### Open source
- [hashicorp/terraform-provider-aws#52041](https://github.com/hashicorp/terraform-provider-aws/pull/52041): `ip_address_type` for dual-stack Grafana workspaces, acceptance tested
- [kubernetes-sigs/external-dns#7097](https://github.com/kubernetes-sigs/external-dns/pull/7097): Route 53 weighted / failover / geo routing for the pod source
- [hashicorp/terraform-provider-aws#52035](https://github.com/hashicorp/terraform-provider-aws/pull/52035): document required fields for the Bedrock AgentCore gateway JWT authorizer
- [terraform-aws-modules/terraform-aws-elasticache#84](https://github.com/terraform-aws-modules/terraform-aws-elasticache/pull/84): write-only auth token, so the secret stays out of state
- [terraform-aws-modules/terraform-aws-alb#445](https://github.com/terraform-aws-modules/terraform-aws-alb/pull/445): post-quantum TLS policies for listeners

#### Built solo
- [**tf-iam-diff**](https://github.com/Mfused07/tf-iam-diff): shows what IAM permissions a Terraform PR actually grants. Semantic before/after policy diff from the plan, wildcard expansion against the full AWS action catalog, privilege-escalation and cross-account trust checks, sticky PR comment and SARIF.
- [**tf-pin-check**](https://github.com/Mfused07/tf-pin-check): Go CLI and GitHub Action that fails a PR when Terraform versions, providers or modules aren't pinned. SARIF output for code scanning, pre-commit hook, release binaries with provenance.
- [**AccessPeek**](https://www.accesspeek.com/): European Accessibility Act compliance scanner for online stores (Next.js, TypeScript, Supabase).

#### Writing
- [What can this Terraform PR do after merge? Building an IAM permission diff](https://medium.com/@mubashir1998/every-terraform-pr-that-touches-iam-leaves-the-reviewer-with-the-same-question-b927f6f71a98)
- [Private ECS Fargate service-to-service communication with Service Connect](https://medium.com/@mubashir1998/connecting-ecs-fargate-services-privately-using-aws-service-connect-d0625dbeb134)
- [Deploying a Node.js app on Kubernetes locally with Minikube](https://medium.com/@mubashir1998/deploying-a-node-js-application-on-kubernetes-locally-with-minikube-51590108ed9b)

#### Toolbox
AWS · Terraform · ECS / Fargate · PostgreSQL · Redis · Python · Go · Bash · GitHub Actions · CodePipeline · Prometheus · Grafana · OpenSearch · Docker
