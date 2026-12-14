# AI Growth Officer · Customer Insights and Follow-Up for Small Business Banking

[中文](README.md)　|　[Official product overview in Chinese](https://mp.weixin.qq.com/s/mjJY5U0JmnYld7M0JfECgQ)

**Two business owners have approved credit lines. Neither has drawn funds. One is waiting for a call, and the other would prefer a pause in contact. How can the bank tell them apart?**

AI Growth Officer helps bank operations teams identify customers who need attention. It also helps relationship managers prepare for a visit by highlighting recent changes, opportunities worth checking and practical next steps.

**My role and delivery** · I led product design for the first release of a small business customer insights tool and worked directly with the bank. We brought customer profiles, ranked opportunities, suggested actions and a concise briefing into the bank’s existing workspace. Relationship managers can accept individual suggestions and create tasks. **The product went live and passed the bank’s acceptance review.**

## One customer segment, two different responses

In the [public product example](https://mp.weixin.qq.com/s/mjJY5U0JmnYld7M0JfECgQ), a branch sees a change in the share of approved customers drawing funds. The operations team reviews customers with unused credit lines and compares their questions with the bank’s replies. Two people in the same segment need very different follow-up.

| Latest customer message, paraphrased | Need identified by AI | Team response |
| --- | --- | --- |
| “I read the instructions but still can’t find where to start. Could you call me?” | The question remains open. The customer wants a call. | A relationship manager calls, explains where to start and records the answer for colleagues. |
| “We have enough cash for now. I’ll get in touch if that changes.” | No current need for funds. | Record the preference and pause outreach for this round. |

The unanswered question deserves immediate attention. To determine whether missed replies explain the branch-wide change, the team would need to check how many customers were affected and what happened next.

### How operations teams plan follow-up

| Capability | Decision it supports |
| --- | --- |
| **Performance analysis** | Where should we look first? Narrow a change in branch metrics to a customer segment, then check for unanswered questions. |
| **Customer tagging** | What does the customer need today? Track credit status and service needs separately. Update the latter as replies arrive. |
| **AI-assisted prioritization** | Who needs help first? Use the latest request and response history to prioritize customers still waiting for assistance. |
| **Workflow design and AI routing** | Who takes the next step? Operations teams define available actions. AI matches replies to a callback, written guidance or a pause in outreach. |

The trigger varies by use case. A maturity date can prompt a renewal reminder. Recent feedback can help a bank decide whether to reconnect with an existing customer.

## The release I led · Preparing for a customer visit

The public example shows how an operations team coordinates follow-up across a group. For our first release, the bank and I focused on preparing for one customer visit at a time. A relationship manager opening the workspace needs to know **what to discuss, what supports the suggestion and what remains unclear**.

> **Fictional example · A wholesaler preparing to restock**
>
> **Known facts** · The owner mentioned buying inventory next month. The business has an unused credit line. The supplier’s payment date is unknown, and there is no evidence yet of a funding gap.
>
> **Briefing** · Ask when payment is due and whether available cash will cover the purchase. If the owner needs financing, check timing and drawdown requirements.
>
> **Suggested task** · Meet with the owner to confirm the payment date and funding arrangements for the next order. Record whether the owner would like further guidance.

### Three product decisions

1. **Show the conclusion first and make the supporting facts easy to check.** The system compiles the customer profile and recent changes, merges duplicate opportunities and generates suggestions for the current lending stage. It produces the briefing last and displays it first.
2. **Adapt suggestions to the lending stage.** The design covers **seven stages**. During an application, check for missing documents. After approval, check drawdown requirements. When a payment is overdue, prioritize repayment support and pause new marketing. Turn missing facts into questions.
3. **Leave task creation to the relationship manager.** Accepting a suggestion sends a request to the bank’s task system. The workspace flags an existing open task or offers a retry if creation fails. The existing system handles reminders, rescheduling and completion.

## How to tell whether a suggestion helped

The following evaluation plan separates recommendation quality, adoption and customer outcomes. The confirmed delivery milestones are launch and acceptance by the bank.

| Evaluation question | How to check |
| --- | --- |
| Is the suggestion grounded in facts? | Compare it with the source records. Check whether it assumes a funding gap from a restocking plan or suggests an action inappropriate for the current stage. |
| Do relationship managers use it? | Measure the share of distinct displayed suggestions that managers accept. Count new tasks, existing tasks and creation failures separately. |
| Was the customer’s question resolved? | Review task and service records to establish whether the customer received an answer. Measure resolution separately from any subsequent drawdown. |

This personal product portfolio adapts the operations example from [奇富数科’s public product overview](https://mp.weixin.qq.com/s/mjJY5U0JmnYld7M0JfECgQ). The bank’s identity is withheld. This repository contains no customer records, internal documents or source code.
