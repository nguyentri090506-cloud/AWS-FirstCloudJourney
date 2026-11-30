---
title: "Event 2"
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Report: AWS Cloud Day and AI

**Location:** Floor 26, Bitexco Financial Tower, Ho Chi Minh City.

**Time:** 09:00–17:00 (UTC+7), September 29, 2026.

**Role:** Attendee.

At AWS Cloud Day and AI, I paid most attention to the keynote on architecture decisions and the sessions that showed how companies review and operate their systems.

### Event Objectives

- Understand how workload requirements and failure modes affect architecture decisions.
- Compare the ways different teams use data platforms, AI-assisted development, and cloud infrastructure in production.
- Record the checks I would use to judge reliability, security, and cost after a release.

### Speakers

- **Dr. Werner Vogels** – CTO and Vice President at Amazon, keynote speaker.
- **Thai Hong Pham** and **Yen Trinh** – Enterprise data architecture and application platform engineering at VPBank.
- **Đoàn Thế Long** – Senior Manager, Software Engineering at Techcom Securities (TCBS).
- **Vu Bui** – Technical Director at Katalon.
- **Nguyễn Trung Trực** and **Huỳnh Văn Toán** – Platform engineering and platform leadership at GoTymeX.
- The program also included AWS Solutions Architects and speakers from organizations including VIB, TechX, and Techcom Life.

### Notes from the keynote

#### 1. Choose the data store around the queries

Dr. Vogels used a database failure at Amazon to explain how a system can outgrow a technology chosen for several different workloads. Looking up a value by key and joining related data place different demands on a database. The example made it easier to see how query patterns, consistency, and failure behavior influence the decision.

#### 2. Look beyond the average response time

A system can have a good average while some users still wait much longer. P99.9 gives a view of the slower end of observed requests. I also noted the role of GameDays and tested failover. Breaking a dependency in a controlled exercise lets a team observe the impact and check whether its recovery instructions are usable.

#### 3. Keep responsibility for the system

The Renaissance Developer discussion covered understanding the business goal, checking dependencies, and explaining trade-offs. AI can speed up implementation. The developer still has to review what changed, how the change was tested, and what might break once it is deployed.

### Examples from the program

#### 1. Data that teams can share and trust

VPBank presented a Redshift example that brought data from legacy warehouses into a shared analytics platform. The session made me think about who owns each dataset and who is allowed to use it. The S3 and Apache Iceberg sessions raised related questions about data freshness, cataloging, and permissions before a system relies on that information for a decision.

#### 2. AI in the software development process

TCBS described using Kiro and AI-DLC across requirements, design, testing, and delivery. Katalon's example emphasized independent checks on generated work. The common point I wrote down was that a reviewer needs clear acceptance criteria and a record of which checks passed.

#### 3. How an agent is put together

The sessions on Strands, LangGraph, and Bedrock AgentCore covered how an agent chooses a tool, holds state, and makes actions visible later. MCP and tools for retrieving reference material were ways to connect the agent to external context. Each extra step also adds something the team has to trace when a request takes longer or produces the wrong result.

#### 4. Infrastructure changes through Git

The EKS and GitOps examples used Git as the record of infrastructure changes. I noted the different roles of pull request review, temporary access, and rollback. A reviewed change shows who approved it and what it affects. A rollback path gives the team something to use if the deployed version behaves differently from the one it tested.

#### 5. Identity and permissions in production

The talks on workload identity covered IAM, STS, and short-lived sessions. A team also needs to understand which service is calling each resource and which changes require human approval. In the agent examples, those decisions affected what data a tool could read and which actions it could perform.

#### 6. What drives the cost of an AI request

The cost sessions pointed to long prompts, repeated tool calls, and sudden traffic increases. I noted the idea of matching the model to the task and tracking usage along with latency and errors. Knowing which step is expensive makes it easier to decide what to change and what to measure again afterward.

#### 7. Tracing an incident across services

GoTymeX showed how traces, Datadog metrics, and infrastructure signals can be brought together when investigating an incident. The workflow gave teams a way to narrow down the cause and check the outcome after recovery. Other sessions took a similar approach to business data, including combining sources for fraud investigation and manufacturing analytics.

### Takeaways for my own work

- Write down the workload and its most important queries before choosing a database or a model.
- Review AI-generated changes against acceptance criteria, test results, and a rollback plan.
- Check a release using a user flow, operational metrics, and cost so each observation has a context.

### My Impressions

The keynote changed the question I would ask when a dashboard shows a good average. I would ask which users are still waiting and which part of the request is taking the time. For a flow like checkout, I would start with one slow request and trace it through the API and its dependencies. Following one request gives me a clear starting point.

The company examples also gave me a way to read architecture diagrams. When I see a service in a diagram now, I want to know what work it handles, who can access it, and what the team will look at if it fails. Those are the questions I want to bring to the next project discussion.

---

![Checked in at the event](/images/4-EventParticipated/4.2-Event2/check-in.png)

_Checked in at the event_
