---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: The Thinking Behind Building the Bot

The talkshow presented an AI agent through a concrete problem. How could a business team pass work to developers who would only see the request hours later?

### Event Information

| Field      | Details                                                                                |
| ---------- | -------------------------------------------------------------------------------------- |
| Date       | Saturday, September 26, 2026                                                           |
| Time       | 09:00–12:00 (UTC+7)                                                                    |
| Location   | 26th Floor, Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City |
| Organizers | CMC Global × VietAWS                                                                   |
| Role       | Attendee                                                                               |

### Event Objectives

- Follow how an AI agent receives a request, chooses a tool, and works toward a result a developer can review.
- Examine what the agent should pass back when the business and development teams are working in different time zones.
- Use the challenge and career discussion to connect prompts, retrieval, and tool use with the skills needed for practical Cloud and AI work.

### Speakers

- **Bùi Nhật Trường** – Technical Leader at CMC Global.
- **Nguyễn Gia Hưng** – Head of Solutions Architect at AWS.

### What happened during the talkshow

#### 1. From the buildathon kickoff to the AI Agent Challenge

The morning began with the challenge objectives, judging criteria, and an overview of AWS Cloud and generative AI. After a short introduction among participants, the career talk covered what developers can learn from projects and how to build experience in Cloud and AI. The Q&A brought up AWS, certifications, and the challenge itself.

The AI Agent Challenge then moved to prompts, retrieval-augmented generation (RAG), and knowledge bases. I noted how these parts relate to a task. A prompt states what the agent is expected to do, while retrieval gives it relevant material for that request. The session closed with learning resources and community activities. There was also time to talk with people from other teams and learn about interview opportunities.

#### 2. How an agent decides what to do next

The examples started with a request someone would normally hand to a developer. The agent has to identify the goal, use the available context, select a tool it has permission to call, and interpret the result before proceeding. The team building the agent has to decide where that process stops and what counts as completion.

For QA, the useful output is a record of the check and what it found. A simple status update can tell the team where things stand. The check result gives the next person enough information to review that update or continue investigating.

#### 3. Demo of a ticket handover across time zones

In the demo, the business team submitted a ticket after the development team had gone offline. The agent picked up the request, recorded progress and issues, and left a notification for the developers. At the start of the next shift, the developer could read the original request and the agent's notes together.

What made this a handover was the way the information carried forward. If the agent had reached a step it could not complete, the open issue could still be passed to a person with the context needed to continue.

### What I took from the demo

#### 1. Define the scope and the finish line

An agent needs a specific task, known permissions, and a clear stopping condition. For the ticket example, a sensible finish line includes enough evidence for a developer to judge the result.

#### 2. Keep task history and reference material available

The state of a ticket records what happened in that case. A knowledge base can supply guidelines or examples that apply to the work. I would want to be able to check both when reading the agent's handover.

#### 3. Decide which actions need review

A status update and a change to important data carry different consequences. The application should define which actions can run on their own, which need approval, and what information a reviewer will see.

### My Impressions

I would start with the ticket the developer sees when they come online. I want it to show the original request, the checks the agent ran, and the first thing I should look at next. The second part matters most to me because a note can sound convincing even when the check behind it is incomplete.

The demo gave me a practical way to judge whether an agent helps a team. I would try one ordinary ticket and one where the agent gets stuck, then read the two handovers as if I were picking up the next shift. If I can see where to continue in both cases, the agent has saved me time.

### References

- [CMC Global Careers recap in the LinkedIn updates feed](https://jp.linkedin.com/company/cmc-global-careers#:~:text=THE%20THINKING%20BEHIND%20BUILDING%20THE%20BOT)

---

![Checked in at the event](/images/4-EventParticipated/4.1-Event1/check-in.png)

_Checked in at the event_
