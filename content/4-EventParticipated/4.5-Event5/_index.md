---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Event Report: MEET UP

The November meetup focused on what needs to change when an AI agent moves from a demo to something people use every day.

### Event Information

| Item     | Details                                             |
| -------- | --------------------------------------------------- |
| Date     | November 14, 2026                                   |
| Time     | 09:00–12:00 (UTC+7)                                 |
| Location | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role     | Attendee                                            |

### Event Objectives

- Identify the work that comes between an AI prototype and a service people can use in production.
- Understand how Strands and Bedrock AgentCore support application development, runtime, identity, tools, memory, and tracing.
- Learn how to define success and choose checks for both expected and difficult requests.

### Speakers

- **Khang Dương** – FCAJ member.
- **Nguyễn Lâm Anh** – AI Engineer at FCAJ.
- **Trần Phương Huyền** – AI Engineer Fresher at FPT Software.
- **Nguyễn Quốc Bảo** – Cloud Engineer at AWS First Cloud AI Journey.
- **Huỳnh An Khương** – AI Engineer at FPT Software.

### Notes from the four sessions

#### 1. What changes when a prototype goes live

Khang Dương compared a prototype to cooking at home and a production service to running a restaurant chain. The comparison worked for me because a service with real users has to manage changing demand, available resources, and the quality of its output at the same time. The production discussion covered data pipelines, access control, monitoring, recovery, and cost.

One example was how to assign work to models. A more capable model can handle a complicated decision while a smaller model handles a routine step. Reusing an answer may also help when the same request comes up again and the underlying data permits it. In both cases, the team needs a way to check that the saved time or cost still gives users a useful result.

#### 2. Building and running an agent on a shared platform

Nguyễn Lâm Anh used a shared-platform example to explain why teams may want common infrastructure for several agents. Strands is where the application connects a model to tools, such as a tool that retrieves an order. Bedrock AgentCore Runtime provides an environment to run it with isolated sessions and managed scaling.

I wrote down where the application team's responsibility starts. The team defines the business rules, decides what the agent may call, and checks data and outputs. Runtime hosts the agent, and the application team verifies whether an order lookup or customer reply follows the business rules.

#### 3. Evaluating agents against real work

Trần Phương Huyền's examples described how Cox Automotive used a common platform for several agents and how Mobileye kept its ticket data on premises while using a cloud agent to help handle tickets. Each case had a different starting point and task to evaluate.

The examples made it clear why a team should set a target before it runs a prototype. A response can sound complete even when the agent has misunderstood the request or called the wrong tool. Recording its steps and checking the result against the task give the team evidence for deciding when it is ready.

#### 4. Separating access, tools, memory, and traces

Nguyễn Quốc Bảo and Huỳnh An Khương walked through the roles of the main AgentCore components. Identity covers who can call an agent and what the agent can reach. Gateway connects tools to the agent. Memory can preserve details for later sessions. Observability lets a team follow tool and model calls and see usage when reviewing a run.

I could place those components against a single order lookup. There is a user who makes the request, a tool that reads order information, context that may be relevant, and a trace that records how those parts worked together.

### Takeaways for my own work

- Decide which user flow the agent should handle and how to measure a useful result before choosing services.
- Identify the data and tools it needs, then set access and review steps around the actions it can take.
- Keep enough evidence in traces to look into wrong answers, slow steps, and avoidable model calls.

### My Impressions

If I were preparing an agent for order lookup, I would test a request without an order number and another where the lookup tool times out. I want to see what the agent says, whether it makes a reasonable next move, and whether the trace explains that move. A working demo gives me a place to begin those tests.

I also came away with a clearer question to ask before handing over a feature. If the answer is wrong tomorrow, which part of the record will let the next person work out why? For me, a trace that answers that question is part of making the feature ready to use.

---

![Checked in at the event](/images/4-EventParticipated/4.5-Event5/check-in.webp)

_Checked in at the event_
