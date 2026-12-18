# Yunchen Li

**AI agent platforms · cloud infrastructure · engineering leadership**

I'm a Staff Engineer building production LLM agent platforms on AWS for enterprise clients. Before that I led a cross-border IoT and cloud team at BeeInventor. In open source I work on Amazon Bedrock support in [Floci](https://github.com/floci-io/floci), the open-source local AWS emulator.

---

## Open-source contributions

### Floci — AWS emulation

[**17 merged upstream pull requests**](https://github.com/floci-io/floci/pulls?q=is%3Apr+is%3Amerged+author%3Alibterty), mostly in Bedrock Runtime and Bedrock.

- **A cli backend for Bedrock Runtime.** Added a [cli backend](https://github.com/floci-io/floci/pull/10593) that answers Converse and ConverseStream through a local command, then extended it to [InvokeModel](https://github.com/floci-io/floci/pull/10763) and [InvokeModelWithResponseStream](https://github.com/floci-io/floci/pull/10948). Apps can call Bedrock locally through a signed-in Claude Code or Codex, with no AWS account. First shipped in Floci 2.7.0.
- **Behaving like AWS.** [Retry headers when the command throttles](https://github.com/floci-io/floci/pull/10764), [token count and latency headers](https://github.com/floci-io/floci/pull/11342), and [application inference profiles](https://github.com/floci-io/floci/pull/11149) looked up [in the request's Region](https://github.com/floci-io/floci/pull/11156).
- **Bedrock control plane.** Stored [model invocation logging configuration](https://github.com/floci-io/floci/pull/11148) and added [guardrail policy validation](https://github.com/floci-io/floci/pull/11403).
- **Tested end to end.** A [tool-use round trip through the AWS SDK](https://github.com/floci-io/floci/pull/11256).

### Around Floci

- [**floci-bedrock-cli-demo**](https://github.com/libterty/floci-bedrock-cli-demo): Terraform and boto3 against a local Floci, answered by your own Claude Code. Develop against Bedrock before you have AWS permissions.
- [**agent-cli-adapters**](https://github.com/maxkuo-gc/agent-cli-adapters): [mapped Bedrock model IDs to CLI models](https://github.com/maxkuo-gc/agent-cli-adapters/pull/33) and [reported the real stop reason](https://github.com/maxkuo-gc/agent-cli-adapters/pull/32).

---

## 🚀 Featured Projects

### [Infra Platform](https://github.com/libterty/infra-platform)

A Terraform monorepo of 94 reusable AWS modules, versioned per module and published to an HCP Terraform private registry.

### [Career Analyst KB](https://github.com/libterty/career-analyst-kb)

An AI career analysis platform I built to experiment with **RAG, multi-agent workflows, and evidence-based decision making**.

### [Engineering Management Shared Skills](https://github.com/libterty/lib11-shared-skills)

A collection of reusable AI skills built from engineering management problems I've encountered in practice.

---

## 📈 Selected Experience

### AI Agent Platforms

- Led architecture and delivery of production LLM agent platforms on AWS (Bedrock AgentCore, Terraform IaC)
- Wrote operations runbooks, architecture decision records, and handover packages so client teams can run the platforms on their own
- Built the team's tech-sharing practice and designed its new-hire onboarding and hiring process

### IoT & Cloud Platforms

- Helped scale an IoT product portfolio by approximately **10×** while keeping infrastructure growth under control
- Reduced AWS OpenSearch costs by approximately **50%** through data lifecycle and storage architecture redesign
- Built and operated systems for telemetry, alerts, location tracking, video streaming, and device integration
- Established CI/CD, automated testing, observability, and production operation practices across multiple product lines

### Engineering Leadership

- Led cross-functional engineering teams across backend, frontend, firmware, DevOps, and UI/UX
- Worked across architecture, delivery, hiring, mentoring, and stakeholder alignment
- Stayed hands-on with architecture reviews, production issues, and difficult technical problems

---

## 🛠️ Tech Stack

**Backend**  
Node.js · TypeScript · Python · Golang

**Cloud & Infrastructure**  
AWS · GCP · Kubernetes · Helm · Ansible · Terraform · Pulumi

**Data & Messaging**  
PostgreSQL · Redis · Kafka · NSQ · OpenSearch

**AI Engineering**  
Amazon Bedrock · AgentCore · RAG · Agent Systems · Vector Search · Hybrid Retrieval · Ollama · VoltAgent

**Observability**  
OpenTelemetry · Grafana · Loki · Tempo

**Architecture**  
Distributed Systems · Event-Driven Architecture · DDD · Microservices · Multi-Tenant Platforms

---

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/yunchen-li-53980ab7/) · [Medium](https://medium.com/@lib11)
