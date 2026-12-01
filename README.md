# How to Master AWS: The Complete 2027 Roadmap and Certification Path

> Learn AWS from zero to architect level: a staged roadmap, the current AWS certification lineup with prices and best order, free labs, projects, cost-safety rules and verified links.

**Last reviewed: December 2026**

Independent community guide; not affiliated with or endorsed by Amazon Web Services (AWS).

If you want to learn AWS or pass an AWS certification in 2026 or 2027, this guide gives you an order to learn things in, honest time estimates, and the resources worth your hours. It covers the core services (IAM, VPC, EC2, S3, RDS, Lambda), architecture, infrastructure as code, security, cost control, and the full certification path from Cloud Practitioner to Professional, including the new AI certifications.

Paid resources are marked **(paid)**. Exam details change often, so always confirm on the official exam page before booking.

---

## Table of contents

- [Before you start: cost safety](#before-you-start-cost-safety)
- [The roadmap at a glance](#the-roadmap-at-a-glance)
- [Stage 0: Prerequisites](#stage-0-prerequisites)
- [Stage 1: Cloud fundamentals and the console](#stage-1-cloud-fundamentals-and-the-console)
- [Stage 2: Core services](#stage-2-core-services)
- [Stage 3: Architecture on AWS](#stage-3-architecture-on-aws)
- [Stage 4: Infrastructure as code and automation](#stage-4-infrastructure-as-code-and-automation)
- [Stage 5: Serverless, containers and data](#stage-5-serverless-containers-and-data)
- [Stage 6: Security, governance and multi-account](#stage-6-security-governance-and-multi-account)
- [Stage 7: Operations, cost and mastery](#stage-7-operations-cost-and-mastery)
- [AWS certifications in 2026-2027](#aws-certifications-in-2026-2027)
- [Which certification path should you take?](#which-certification-path-should-you-take)
- [Study plans](#study-plans)
- [Service decision tables](#service-decision-tables)
- [Best free resources](#best-free-resources)
- [Best paid resources](#best-paid-resources)
- [Books](#books)
- [Projects to build](#projects-to-build)
- [Common mistakes](#common-mistakes)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## Before you start: cost safety

Do these on day one. Every year people get surprise bills from learning accounts.

1. **Turn on MFA for the root user** and stop using root for daily work.
2. **Create an IAM Identity Center user (or IAM user) with admin rights** for yourself and use that.
3. **Create a budget with email alerts** in [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html), for example at $5 and $20.
4. **Understand the Free Tier.** AWS changed its Free Tier for new accounts in July 2025 to a credit-based model with a free account plan. Read the current terms on the [AWS Free Tier page](https://aws.amazon.com/free/) instead of trusting old blog posts.
5. **Know the usual bill surprises:** NAT Gateways, idle load balancers, unattached Elastic IPs, RDS instances left running, large EBS snapshots, data transfer out, and anything in a region you forgot about.
6. **Tear down after every lab.** Use infrastructure as code (Stage 4) so destroying is one command.

---

## The roadmap at a glance

| Stage | Focus | Time estimate | Milestone |
|---|---|---|---|
| 0 | Linux, networking, one programming language | 2-4 weeks | Comfortable in a shell, understand IP/DNS/HTTP |
| 1 | Cloud concepts, account setup, console | 1-2 weeks | Cloud Practitioner level |
| 2 | IAM, VPC, EC2, S3, RDS, Route 53, CloudWatch | 4-6 weeks | Can build a two-tier app by hand |
| 3 | Well-Architected, HA, scaling, decoupling | 3-5 weeks | Solutions Architect Associate level |
| 4 | CloudFormation/CDK/Terraform, CI/CD | 3-4 weeks | Everything you build is code |
| 5 | Lambda, API Gateway, DynamoDB, ECS/EKS, data and AI services | 4-6 weeks | Developer Associate level |
| 6 | Security, Organizations, Control Tower, identity | 3-4 weeks | Can design a secure multi-account setup |
| 7 | Observability, cost optimisation, migration, DR | ongoing | Professional level |

Realistic total: **4-6 months** to Associate level at 8-10 hours per week; **12-18 months** with real project work to Professional level.

---

## Stage 0: Prerequisites

**Time: 2-4 weeks** (skip what you know).

- **Linux basics:** SSH, files and permissions, packages, `systemd`, logs.
- **Networking:** IP addressing and CIDR (you must be able to split a `/16` into subnets), DNS, TCP/UDP, HTTP/HTTPS, TLS, NAT, firewalls.
- **One language:** Python or TypeScript are the most useful on AWS (Lambda, CDK, SDKs, scripting).
- **Git** and the command line.

| Resource | Type |
|---|---|
| [The Linux Command Line](https://linuxcommand.org/tlcl.php) by William Shotts | Free book (author-hosted) |
| [Computer Networking: a Top-Down Approach, author resources](https://gaia.cs.umass.edu/kurose_ross/index.php) | Free lectures and labs; book is **(paid)** |
| [Subnet calculator (by Mark Lowe)](https://www.subnet-calculator.com/cidr.php) | Free tool |

---

## Stage 1: Cloud fundamentals and the console

**Time: 1-2 weeks.**

### Learn

- What the cloud is: on-demand, pay-as-you-go, elasticity, the shared responsibility model.
- **Global infrastructure:** Regions, Availability Zones, edge locations. Most services are regional; IAM, Route 53, CloudFront are global.
- Pricing models: On-Demand, Savings Plans, Reserved Instances, Spot.
- Support plans, the AWS Management Console, the AWS CLI (`aws configure sso`), and CloudShell.

### Resources

| Resource | Type | Notes |
|---|---|---|
| [AWS Skill Builder](https://skillbuilder.aws/) | Free tier + **(paid)** subscription | Official training; the free tier includes Cloud Practitioner Essentials and official practice question sets |
| [AWS Cloud Practitioner exam page](https://aws.amazon.com/certification/certified-cloud-practitioner/) | Official | Exam guide and sample questions |
| [Overview of Amazon Web Services whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html) | Free | One-stop tour of the service catalogue |
| [AWS Educate](https://aws.amazon.com/education/awseducate/) | Free | Labs for students and learners without a credit card |
| [freeCodeCamp YouTube channel](https://www.youtube.com/@freecodecamp) (search "AWS Cloud Practitioner") | Free video | Full-length exam courses by experienced instructors |

**Exercise:** Create your account safely (cost safety list above), install the AWS CLI, configure SSO login, and run `aws sts get-caller-identity`.

---

## Stage 2: Core services

**Time: 4-6 weeks.** These services appear in nearly every architecture and every exam.

| Service | What to master |
|---|---|
| **IAM** | Users vs roles vs Identity Center, policies (identity vs resource), the policy evaluation logic, least privilege, role assumption, `iam:PassRole` |
| **VPC** | CIDR planning, public vs private subnets, route tables, Internet Gateway, NAT Gateway, security groups (stateful) vs NACLs (stateless), VPC endpoints, peering, Transit Gateway basics |
| **EC2** | Instance families, AMIs, user data, EBS volume types, instance profiles, Auto Scaling groups, launch templates, Spot |
| **Elastic Load Balancing** | ALB (HTTP, path/host routing) vs NLB (TCP/UDP, static IPs), target groups, health checks |
| **S3** | Storage classes, lifecycle rules, versioning, encryption, bucket policies, Block Public Access, presigned URLs, static hosting with CloudFront |
| **RDS and Aurora** | Multi-AZ vs read replicas, backups, snapshots, parameter groups, Aurora Serverless |
| **Route 53** | Hosted zones, record types, alias records, routing policies (weighted, latency, failover, geolocation) |
| **CloudWatch** | Metrics, alarms, Logs, Logs Insights queries, dashboards |
| **KMS** | Customer managed keys, key policies, envelope encryption |

### Resources

- [IAM User Guide: policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [AWS Workshops](https://workshops.aws/) (free, hands-on; you pay for resources in your own account unless run at an event)
- [AWS re:Post](https://repost.aws/) for questions and knowledge-center articles

**Best pick:** read the "What is" and "How it works" pages of each service guide while building by hand in the console. Then rebuild with code in Stage 4.

**Exercise (classic two-tier app):** VPC with two public and two private subnets across two AZs, an ALB in public subnets, an Auto Scaling group of EC2 instances in private subnets, an RDS Multi-AZ database, and an S3 bucket for uploads accessed via an instance role. No access keys on the instances.

---

## Stage 3: Architecture on AWS

**Time: 3-5 weeks.**

### The AWS Well-Architected Framework

Read the [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html). Its six pillars structure every Solutions Architect exam:

| Pillar | Ask yourself |
|---|---|
| Operational Excellence | How do we deploy, observe and improve safely? |
| Security | Who can do what, and how is data protected? |
| Reliability | What happens when an AZ or dependency fails? |
| Performance Efficiency | Are we using the right resource types and caching? |
| Cost Optimization | Are we paying only for what delivers value? |
| Sustainability | Can we do the same work with fewer resources? |

### Patterns to know cold

- **High availability:** multi-AZ everything, stateless app tier, health checks.
- **Decoupling:** SQS queues, SNS fan-out, EventBridge buses, Step Functions workflows.
- **Caching:** CloudFront at the edge, ElastiCache (Valkey/Redis OSS/Memcached), DynamoDB Accelerator.
- **Disaster recovery strategies:** backup and restore, pilot light, warm standby, multi-site active-active, with RTO/RPO trade-offs.
- **Hybrid connectivity:** Site-to-Site VPN vs Direct Connect.
- **Storage choice:** S3 vs EBS vs EFS vs FSx.

### Resources

| Resource | Type |
|---|---|
| [AWS Architecture Center](https://aws.amazon.com/architecture/) | Free reference architectures and diagrams |
| [Disaster Recovery of Workloads on AWS whitepaper](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html) | Free |
| [AWS Prescriptive Guidance](https://aws.amazon.com/prescriptive-guidance/) | Free patterns and strategies |
| [The Amazon Builders' Library](https://aws.amazon.com/builders-library/) | Free essays on how Amazon builds systems (timeouts, retries, backoff, shuffle sharding) |
| [AWS Events YouTube channel](https://www.youtube.com/@AWSEventsChannel) | Free re:Invent talks; search for "deep dive" sessions |

**Exercise:** Draw (with [draw.io](https://www.drawio.com/) and the official [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)) your Stage 2 app, then redesign it for: 10x traffic, a regional outage with 1-hour RTO, and a 40% cost cut. Write down each trade-off.

---

## Stage 4: Infrastructure as code and automation

**Time: 3-4 weeks.**

| Tool | Language | Strengths | Best for |
|---|---|---|---|
| [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) | YAML/JSON | Native, StackSets, drift detection; appears in exams | Exam prep, AWS-only shops |
| [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html) | TypeScript, Python, Java, C#, Go | Real programming languages, high-level constructs, synthesises CloudFormation | **Best pick** for developers on AWS |
| [Terraform](https://developer.hashicorp.com/terraform/docs) | HCL | Multi-cloud, huge provider ecosystem, most job listings | Multi-cloud or platform teams (note: Business Source License) |
| [OpenTofu](https://opentofu.org/docs/) | HCL | Open-source (MPL) fork of Terraform | Teams wanting an open license |
| [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) | YAML | Serverless shortcuts, local testing | Lambda-heavy projects |

**Recommendation:** learn enough CloudFormation to read it (exams use it), then use CDK or Terraform day to day. Terraform has the broadest job demand; CDK is the most productive if you live only in AWS.

### CI/CD

- GitHub Actions with OIDC federation to AWS (no long-lived keys): [Configuring OpenID Connect in AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services).
- AWS-native: CodeBuild and CodePipeline.

**Exercise:** Rebuild the Stage 2 app entirely in CDK or Terraform, deploy it from a pipeline using OIDC, then destroy it with one command.

---

## Stage 5: Serverless, containers and data

**Time: 4-6 weeks.**

### Serverless

- **Lambda:** handlers, execution role, concurrency, cold starts, layers, environment variables, event sources, destinations, SnapStart.
- **API Gateway:** HTTP APIs vs REST APIs, authorisers (Cognito, JWT, Lambda).
- **DynamoDB:** partition and sort keys, single-table design basics, GSIs, on-demand vs provisioned, Streams, TTL.
- **Event-driven:** SQS, SNS, EventBridge, Step Functions.

| Resource | Type |
|---|---|
| [Serverless Land](https://serverlessland.com/) | Free patterns, workshops and videos from AWS serverless teams |
| [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) | Official |
| [DynamoDB Developer Guide: best practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html) | Official |
| [The DynamoDB Book](https://www.dynamodbbook.com/) by Alex DeBrie | **(paid)** | The standard deep dive on data modelling |

### Containers

| Option | When |
|---|---|
| **App Runner** | Simplest: give it a container or repo |
| **ECS on Fargate** | **Best pick** for most container apps on AWS: no nodes to manage |
| **ECS on EC2** | Need GPUs, specific instance types or cost tuning |
| **EKS** | You want Kubernetes and its ecosystem; see the [EKS Best Practices Guides](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html) |

### Data and AI

- **Analytics:** S3 data lakes, Glue, Athena, Redshift, Kinesis, Lake Formation.
- **Generative AI:** Amazon Bedrock (foundation models, knowledge bases for RAG, agents, guardrails), SageMaker AI for training and hosting your own models. See the [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html).

**Exercise:** Build a serverless URL shortener: API Gateway HTTP API + Lambda + DynamoDB, deployed with SAM or CDK, with a CloudWatch alarm on errors. Then add an EventBridge rule that writes click events to S3 and query them with Athena.

---

## Stage 6: Security, governance and multi-account

**Time: 3-4 weeks.**

- **Multi-account:** AWS Organizations, organizational units, Service Control Policies (SCPs), resource control policies, [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) landing zones.
- **Identity:** IAM Identity Center with an external IdP, permission sets, permission boundaries, IAM Access Analyzer.
- **Detection:** CloudTrail (organisation trail), GuardDuty, Security Hub, AWS Config rules, Inspector, Macie.
- **Network security:** WAF, Shield, Network Firewall, security group design, private connectivity with PrivateLink.
- **Data protection:** KMS, Secrets Manager vs Parameter Store, S3 Object Lock, backup with AWS Backup.

| Resource | Type |
|---|---|
| [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) | Free |
| [Organizing Your AWS Environment Using Multiple Accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) | Free whitepaper |
| [flaws.cloud](http://flaws.cloud/) and [flaws2.cloud](http://flaws2.cloud/) | Free security challenge games |
| [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) | Free "vulnerable by design" AWS lab |
| [AWS Security Blog](https://aws.amazon.com/blogs/security/) | Free |

---

## Stage 7: Operations, cost and mastery

- **Observability:** CloudWatch metrics, logs, alarms, composite alarms, X-Ray / OpenTelemetry via the [AWS Distro for OpenTelemetry](https://aws-otel.github.io/).
- **Cost:** Cost Explorer, Cost and Usage Reports with Athena, tagging strategy, Savings Plans, Compute Optimizer, Graviton instances, S3 Intelligent-Tiering.
- **Migration:** the "7 Rs" (retire, retain, rehost, relocate, repurchase, replatform, refactor), Application Migration Service, DMS.
- **Resilience:** Resilience Hub, Fault Injection Service, game days.
- **Keep current:** [What's New with AWS](https://aws.amazon.com/new/) and [AWS News Blog](https://aws.amazon.com/blogs/aws/). Watch re:Invent launch recaps each December.

---

## AWS certifications in 2026-2027

AWS has reshaped its lineup a lot since 2024. As of December 2026 (from the official [AWS Certification exams page](https://aws.amazon.com/certification/exams/)):

| Level | Certification | Code | Price (USD) | Notes |
|---|---|---|---|---|
| Foundational | [Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/) | CLF-C02 | $100 | 90 min, 65 questions |
| Foundational | [AI Practitioner](https://aws.amazon.com/certification/certified-ai-practitioner/) | AIF-C01 | $100 | AI/ML and generative AI concepts |
| Associate | [Solutions Architect - Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/) | SAA-C03 | $150 | 130 min, 65 questions; the most popular AWS exam |
| Associate | [Developer - Associate](https://aws.amazon.com/certification/certified-developer-associate/) | DVA-C03 | $150 | 130 min, 65 questions; recently updated from DVA-C02 |
| Associate | [CloudOps Engineer - Associate](https://aws.amazon.com/certification/certified-cloudops-engineer-associate/) | SOA-C03 | $150 | Replaced SysOps Administrator (SOA-C02) in September 2025 |
| Associate | [Data Engineer - Associate](https://aws.amazon.com/certification/certified-data-engineer-associate/) | DEA-C01 | $150 | Pipelines, Glue, Redshift, Kinesis |
| Associate | [Machine Learning Engineer - Associate](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/) | MLA-C01 | $150 | Being updated: a new version is in beta; check the page for dates |
| Professional | [Solutions Architect - Professional](https://aws.amazon.com/certification/certified-solutions-architect-professional/) | SAP-C03 | $300 | SAP-C03 replaced SAP-C02 in November 2026 |
| Professional | [DevOps Engineer - Professional](https://aws.amazon.com/certification/certified-devops-engineer-professional/) | DOP-C02 | $300 | CI/CD, automation, monitoring |
| Professional | [Generative AI Developer - Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/) | AIP-C01 | $300 | New in 2026; Bedrock, RAG, agents, guardrails |
| Specialty | [Security - Specialty](https://aws.amazon.com/certification/certified-security-specialty/) | SCS-C03 | $300 | Updated version |
| Specialty | [Advanced Networking - Specialty](https://aws.amazon.com/certification/certified-advanced-networking-specialty/) | ANS-C01 | $300 | **Retires December 31, 2026** |
| Business | AI Business Strategist | beta | see site | New non-technical certification, in beta in late 2026 |

Retired in recent years: Machine Learning - Specialty (last exam March 31, 2026), Data Analytics - Specialty, Database - Specialty and SAP on AWS - Specialty (2024).

**General facts:** certifications are valid for 3 years. Passing an exam gives you a 50% discount voucher for your next exam. Scores are scaled 100-1000; the passing score is 700 for Cloud Practitioner, 720 for Associate and 750 for Professional and Specialty. Exams are delivered by Pearson VUE online or at test centres. Non-native English speakers can request 30 extra minutes (ESL +30) before booking.

**Exam version tip:** when an exam changes version, third-party courses lag behind. If a new version just launched, prefer AWS's own exam guide and Skill Builder material, or sit the old version if it is still available and your materials match it.

### Domain weights for the most common exams

**Cloud Practitioner (CLF-C02)**

| Domain | Weight |
|---|---|
| Cloud Concepts | 24% |
| Security and Compliance | 30% |
| Cloud Technology and Services | 34% |
| Billing, Pricing, and Support | 12% |

**Solutions Architect - Associate (SAA-C03)**

| Domain | Weight |
|---|---|
| Design Secure Architectures | 30% |
| Design Resilient Architectures | 26% |
| Design High-Performing Architectures | 24% |
| Design Cost-Optimized Architectures | 20% |

Always download the current exam guide from the exam page; it lists every in-scope service.

---

## Which certification path should you take?

| Your goal | Path |
|---|---|
| Non-technical, sales, management | Cloud Practitioner → AI Practitioner (or AI Business Strategist) |
| Brand-new to cloud, aiming for a cloud job | Cloud Practitioner (optional) → **Solutions Architect Associate** → one more Associate |
| Developer | Solutions Architect Associate or Developer Associate → DevOps Engineer Professional |
| Ops / SRE / sysadmin | CloudOps Engineer Associate → DevOps Engineer Professional |
| Architect | Solutions Architect Associate → Solutions Architect Professional |
| Data engineer | Data Engineer Associate → (Solutions Architect Associate) |
| ML / AI engineer | AI Practitioner → ML Engineer Associate → Generative AI Developer Professional |
| Security | Solutions Architect Associate → Security Specialty |

**Best pick for most people:** **Solutions Architect - Associate**. It covers the widest set of services, is the most requested AWS certification in job listings, and is a good base for every other path. Skip Cloud Practitioner if you already work in tech; it adds little beyond confidence.

---

## Study plans

### Cloud Practitioner in 3-4 weeks (5-6 h/week)

| Week | Focus |
|---|---|
| 1 | Cloud concepts, global infrastructure, shared responsibility, pricing models |
| 2 | Core services tour: compute, storage, databases, networking |
| 3 | Security, IAM, compliance, billing and support plans |
| 4 | Official practice question set on Skill Builder, review weak areas |

### Solutions Architect Associate in 8-10 weeks (8-10 h/week)

| Week | Focus | Hands-on |
|---|---|---|
| 1 | IAM, accounts, Organizations basics | Roles, policies, cross-account access |
| 2 | VPC deep dive | Build a 3-tier VPC by hand |
| 3 | EC2, EBS, ASG, ELB | Auto-scaled web tier |
| 4 | S3, CloudFront, storage choices (EFS, FSx, Storage Gateway) | Static site with CloudFront + OAC |
| 5 | Databases: RDS, Aurora, DynamoDB, ElastiCache | Multi-AZ RDS failover test |
| 6 | Decoupling: SQS, SNS, EventBridge, Kinesis, Step Functions | Queue-based worker |
| 7 | Security: KMS, Secrets Manager, WAF, Shield, GuardDuty | Encrypt everything in your lab |
| 8 | DR, migration, hybrid, cost optimisation | DR strategy write-up |
| 9-10 | Practice exams (aim for 80%+ consistently), review every explanation | |

### Professional exams (3-4 months)

Professional exams are long (around 3 hours) with long scenario questions. Most people need hands-on work experience plus 100-150 hours of study. Read whitepapers, do many practice exams, and train your reading stamina.

---

## Service decision tables

### Compute

| Need | Choose |
|---|---|
| Event-driven, short tasks, spiky traffic | Lambda |
| Containers without managing servers | ECS on Fargate |
| Kubernetes | EKS |
| Full control, long-running, special hardware | EC2 |
| Batch jobs | AWS Batch |
| Simple web app from code or image | App Runner or Elastic Beanstalk |

### Databases

| Need | Choose |
|---|---|
| Relational, standard engine | RDS (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) |
| Relational, higher performance/availability | Aurora |
| Key-value at any scale, single-digit ms | DynamoDB |
| In-memory cache | ElastiCache |
| Data warehouse / analytics | Redshift, or Athena on S3 |
| Graph | Neptune |
| Document (MongoDB-compatible) | DocumentDB |
| Vector search | OpenSearch Service, Aurora PostgreSQL with pgvector, S3 Vectors |

### Messaging

| Need | Choose |
|---|---|
| Queue between producer and consumer | SQS (FIFO if order matters) |
| Fan-out to many subscribers | SNS |
| Event routing between services and SaaS | EventBridge |
| Ordered real-time streams, replay | Kinesis Data Streams or Amazon MSK (Kafka) |
| Multi-step workflows with retries | Step Functions |

---

## Best free resources

| Resource | Why |
|---|---|
| [AWS Skill Builder](https://skillbuilder.aws/) (free content) | Official courses and free official practice question sets for each exam |
| [AWS Documentation](https://docs.aws.amazon.com/) | The source of truth; exam questions follow the docs |
| [AWS Workshops](https://workshops.aws/) | Hundreds of guided labs |
| [AWS Well-Architected Labs and framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) | How AWS thinks about architecture |
| [The Amazon Builders' Library](https://aws.amazon.com/builders-library/) | Distributed systems wisdom |
| [Serverless Land](https://serverlessland.com/) | Serverless patterns |
| [AWS Educate](https://aws.amazon.com/education/awseducate/) | No-credit-card labs for learners |
| [AWS re:Post](https://repost.aws/) | Q&A and knowledge centre |
| [AWS Events YouTube](https://www.youtube.com/@AWSEventsChannel) | re:Invent and Summit talks |
| [Last Week in AWS newsletter](https://www.lastweekinaws.com/) | Weekly news with commentary |
| [awesome-aws](https://github.com/donnemartin/awesome-aws) | Community list of tools and libraries |
| [The Cloud Resume Challenge](https://cloudresumechallenge.dev/docs/the-challenge/aws/) | Free project brief that ties together many services |

---

## Best paid resources

| Resource | Type | Notes |
|---|---|---|
| [Adrian Cantrill's courses](https://learn.cantrill.io/) **(paid)** | Video + labs | Very deep, architecture-first; longest but most thorough |
| [Stephane Maarek's Udemy courses](https://www.udemy.com/user/stephane-maarek/) **(paid)** | Video | Concise, exam-focused, frequent sales |
| [Tutorials Dojo practice exams](https://tutorialsdojo.com/) **(paid)** | Practice tests | Detailed explanations; widely used |
| [AWS Skill Builder subscription](https://skillbuilder.aws/) **(paid)** | Official labs, exam prep, AWS Jam | Official exam-style practice exams |
| [A Cloud Guru / Pluralsight](https://www.pluralsight.com/cloud-guru) **(paid)** | Video + sandboxes | Cloud sandboxes save you from bills |

**Best pick:** one video course (Cantrill for depth, Maarek for speed) + one practice-exam set + hands-on in your own account. Do not buy more than that.

---

## Books

| Book | Author(s) | Cost | Notes |
|---|---|---|---|
| [AWS whitepapers and guides](https://aws.amazon.com/whitepapers/) | AWS | Free | Treat the key whitepapers as your free textbooks |
| [Amazon Web Services in Action, 3rd ed.](https://www.manning.com/books/amazon-web-services-in-action-third-edition) | Andreas Wittig, Michael Wittig | **(paid)** | Practical, code-driven tour of core services |
| [The DynamoDB Book](https://www.dynamodbbook.com/) | Alex DeBrie | **(paid)** | DynamoDB data modelling |
| [Designing Data-Intensive Applications](https://dataintensive.net/) | Martin Kleppmann | **(paid)** | Not AWS-specific, but the best foundation for architecture decisions |
| [Terraform: Up and Running](https://www.terraformupandrunning.com/) | Yevgeniy Brikman | **(paid)** | IaC on AWS with Terraform |

---

## Projects to build

1. **Static website** on S3 + CloudFront + Route 53 + ACM certificate, deployed from GitHub Actions with OIDC.
2. **Cloud Resume Challenge** ([AWS edition](https://cloudresumechallenge.dev/docs/the-challenge/aws/)): visitor counter with Lambda + DynamoDB, IaC, CI/CD.
3. **Highly available web app**: ALB + ASG + RDS Multi-AZ in a custom VPC, built with Terraform or CDK.
4. **Serverless REST API** with Cognito auth, API Gateway, Lambda, DynamoDB single-table design.
5. **Event-driven image pipeline**: S3 upload → EventBridge → Step Functions → Lambda thumbnails → notification via SNS.
6. **Container service**: ECS Fargate service behind an ALB with blue/green deploys.
7. **Data lake**: raw events in S3, Glue crawler and catalogue, Athena queries, QuickSight or Grafana dashboard.
8. **RAG chatbot** on Amazon Bedrock with a knowledge base over your own documents, guardrails enabled, and cost alarms.
9. **Multi-account landing zone**: Control Tower (or Organizations by hand) with SCPs, centralised CloudTrail, GuardDuty and Security Hub.
10. **Cost dashboard**: Cost and Usage Report into Athena, with alerts on anomalies (Cost Anomaly Detection).

For each, keep an architecture diagram, an IaC repo, and a short write-up of costs and trade-offs.

---

## Common mistakes

1. **Collecting certifications without building.** Interviewers ask "what did you build and why?"
2. **Using root or long-lived access keys.** Use Identity Center and roles; never commit keys to Git.
3. **No budget alerts.** One forgotten NAT Gateway costs real money each month.
4. **Studying from outdated materials.** Exams changed in 2025-2026; check the exam code matches your course.
5. **Everything in one account.** Separate at least prod and non-prod accounts.
6. **Public S3 buckets.** Keep Block Public Access on; serve public content through CloudFront.
7. **Single-AZ "production".** Multi-AZ is the baseline for anything important.
8. **Ignoring data transfer costs** between AZs, regions and to the internet.

---

## FAQ

**How long does it take to learn AWS?**
Associate-level skills take most people 2-4 months at 8-10 hours per week. Professional-level competence usually needs a year or more of real work.

**Which AWS certification should I get first?**
Solutions Architect - Associate for most technical people. Cloud Practitioner is fine as a first step if you are non-technical or completely new.

**Is AWS Cloud Practitioner worth it?**
For non-technical roles or absolute beginners, yes. For working engineers it is usually better to go straight to an Associate exam.

**How much do AWS certifications cost?**
Foundational $100, Associate $150, Professional and Specialty $300 (USD, before tax). Passing gives a 50% voucher for the next exam.

**Can I learn AWS for free?**
Mostly. Documentation, Skill Builder's free tier, workshops, whitepapers and the Free Tier cover a lot. Set budgets: some services cost money even in the Free Tier period.

**Do AWS certifications expire?**
Yes, after 3 years. You recertify by passing the current version or a higher-level exam in the same path.

**Do I need to know programming for AWS?**
Not for Cloud Practitioner or Solutions Architect Associate. For Developer Associate, DevOps, serverless and IaC work, basic Python or TypeScript helps a lot.

**AWS vs Azure vs Google Cloud: which should I learn?**
AWS has the largest market share and most job listings in many regions. Concepts transfer well, so learning one deeply makes the others much faster. Check job listings in your area.

**Is the AWS Solutions Architect Associate exam hard?**
It is a broad exam with scenario questions. With hands-on practice and consistent 80%+ scores on good practice exams, most candidates pass.

**Can I get a job with only AWS certifications?**
Certifications help get interviews; projects and experience get offers. Pair certificates with public projects and infrastructure-as-code repos.

---

## Where to go next

- **Kubernetes on AWS:** the [EKS Best Practices Guides](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html) and [EKS Workshop](https://www.eksworkshop.com/).
- **Infrastructure as code depth:** Terraform or CDK patterns, testing IaC, policy as code.
- **Platform engineering:** internal developer platforms on top of AWS accounts and EKS.
- **Data and AI:** Bedrock, SageMaker AI and the AI certification track.
- **Community:** your local AWS User Group via [AWS Community](https://aws.amazon.com/developer/community/usergroups/), and the [AWS Community Builders](https://aws.amazon.com/developer/community/community-builders/) program.

---

## Contributing

Pull requests welcome, especially for outdated exam details, which change often.

- Cite the official AWS page for any exam fact.
- Mark paid resources **(paid)**; no affiliate or referral links.
- Keep additions practical and explain in one line why they belong.

If this helped you, a star helps others find it.

## License

Content is licensed under [CC BY 4.0](LICENSE). AWS and related marks are trademarks of Amazon.com, Inc. or its affiliates; used here only to identify the services discussed.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
