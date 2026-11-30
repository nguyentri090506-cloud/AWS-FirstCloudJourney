---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: MEET UP

The October meetup started with a Vietnamese voice interview demo and moved into AWS account sharing, security review, and how agents manage context.

### Event Information

| Item     | Details                                             |
| -------- | --------------------------------------------------- |
| Date     | October 24, 2026                                    |
| Time     | 09:00–12:00 (UTC+7)                                 |
| Location | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role     | Attendee                                            |

### Event Objectives

- Follow a Vietnamese voice AI conversation from incoming audio to the spoken reply and interview record.
- Learn how AWS accounts can share network resources and how security review fits into the development process.
- See how AgentCore and Kiro Crew handle sessions, memory, context, and permissions.

### Speakers

- **Kiệt Trần** – AI Engineer at Revve AI.
- **Long Huỳnh** – DevSecOps at Styl Solution.
- **Thịnh Nguyễn** – Styl Solution.
- **Xuân An** – Leader of the AWS Student Builder Group at HCMUTE.
- **Khoa Kiều** – Tech Lead at ACB.
- **Nghi Danh** – AWS Community Builder.

### Notes from the meetup sessions

#### 1. A phone interview with Vietnamese voice AI

In the demo, the agent called a candidate for a short Cloud Engineer interview. It asked about experience, moved through technical questions, left time for the candidate's questions, and produced a transcript, a summary, and a score. That output let me see what came out of the conversation after it ended.

The pipeline had three stages. It converted speech into text, used a language model to decide what to say, and rendered its reply as speech. Pauses and interruptions make each stage visible to the caller. An incorrect transcription can also affect the next question and the final summary.

#### 2. Reusing network resources across AWS accounts

The AWS Resource Access Manager session used subnets, Transit Gateways, and Resolver rules to illustrate resource sharing. An owner account can manage the shared resource while teams in other accounts use it for their work. I noted the need to identify the resource owner and check the permissions that apply to the account using it.

#### 3. Reviewing changes and checking fixes

The Security Agent session showed how security feedback can be attached to infrastructure and code changes during review. The discussion also covered testing in a designated environment. The part I kept in my notes was the follow-up. A finding, the fix, and the result of a repeat check should all be traceable to the change under review.

#### 4. Keeping context with Bedrock AgentCore

AgentCore Runtime illustrated how sessions can run separately. The memory discussion split the record of a current interaction from information that is kept for future sessions. The examples included short summaries, user preferences, and facts that could be useful when the next conversation begins.

#### 5. Reviewing context and token use in Kiro Crew

Kiro Crew showed work ranging from code review to producing a chart from job-market information. In the discussion, Auto Compact was used to condense context, and the context breakdown showed where tokens were being used. I also noted why an agent needs a clear boundary around the resources and credentials it can access.

### What I took away

- Review speech recognition, response time, and the interview record as parts of the same voice AI flow.
- When multiple accounts share infrastructure, identify who owns it and who can use it.
- Keep enough context to continue a task, and retain the results of checks people may need to review later.

### My Impressions

The transcript was the part of the interview demo I most wanted to look at again. If the agent gives a candidate a low score, the transcript offers a place to start checking whether it heard and understood the answer correctly. I would read it before trying to interpret the number.

I also found the Kiro discussion practical. When an agent starts losing track of a task, I would first look at what context it is carrying and where its tokens are going. That gives me two concrete things to look at before changing the prompt.

---

![Checked in at the event](/images/4-EventParticipated/4.3-Event3/check-in.png)

_Checked in at the event_
