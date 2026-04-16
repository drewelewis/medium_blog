# How AI Agents Should Talk to Each Other

**Author:** Drew Lewis
**Date:** Sep 21, 2025
**Tags:** Agents, AI, Microsoft Agent Framework, Azure Service Bus, Semantic Kernel

---

In my previous post I discussed two patterns for structuring agent systems, Agent Inside Workflow and Workflow Inside Agent, and why the choice between them matters more than most teams realize. That post was intentionally abstract. In this one I want to get concrete and walk through an approach to agent communication that I have been building and testing with a real mortgage processing system.

The question I kept running into when building multi-agent systems was not whether agents could reason well. They can. The question was how agents should coordinate with each other without creating a tangle of dependencies that becomes impossible to debug, scale, or trust with production workloads.

The answer I landed on is a pattern I call decoupled intelligent routing, and it combines three things that do not normally show up together: a message bus, a shared state store, and LLM-driven message selection. The result is a system where agents communicate reliably without knowing each other exist, and where the AI itself decides what message to publish next rather than following a hardcoded routing table.

---

## The Problem with Direct Agent Communication

The most natural first instinct when connecting agents is to have them call each other directly. Agent A finishes its work and invokes Agent B. This is simple, and it works fine in demos.

In production it falls apart quickly. Direct coupling means that if Agent B is slow, Agent A blocks. If Agent B crashes, Agent A needs retry logic. If you want to add Agent C between them, you have to change Agent A's code. If you want two agents to receive the same output, you need to modify the sender. Every change to the communication flow requires changes to the agents themselves.

This is the same problem that service-oriented architectures solved years ago with message queues, and the solution is the same. Agents should not talk to each other directly. They should talk through infrastructure.

---

## The Architecture

The system I built processes mortgage rate lock requests using seven specialized AI agents. Each agent has a narrow responsibility: one parses incoming emails, one validates loan eligibility, one generates rate quotes, one runs compliance checks, one executes the lock, one handles audit logging, and one manages exceptions that need human attention.

These agents coordinate through two mechanisms.

**Azure Service Bus** handles all message routing. There is a single topic called `loan-lifecycle-events` with subscription filters that route messages to the correct agent based on message properties. There are also point-to-point queues for email integration and exception escalation.

**Azure Cosmos DB** holds the shared state. Every agent reads from and writes to the same loan lock record. This is the single source of truth for where a request stands in the process.

The agents themselves have no knowledge of each other. An agent receives a message, queries Cosmos DB to understand the current state, does its work, updates the state, and publishes a new message. It does not know or care which agent picks up that message next.

---

## Why the LLM Chooses the Message Type

Here is where this approach diverges from a traditional message-driven architecture.

In a conventional setup, you would hardcode the routing. The email intake step always publishes a message with type `email_parsed`, which always routes to the loan context agent, which always publishes `context_retrieved`, and so on. The routing is fixed in code.

In this system, the LLM decides which message type to publish based on its analysis of the current situation. The agent's system prompt describes the available message types and the conditions under which each is appropriate. The LLM reads the loan state from Cosmos DB, reasons about what it found, and autonomously selects the correct next step.

This means the same agent can produce different routing outcomes depending on context. If the Email Intake Agent detects that a loan is already locked, it does not publish `email_parsed` at all. Instead it responds to the customer with the existing lock details and publishes only an `audit_log` message. No other agents wake up. No unnecessary processing occurs.

If the Compliance Agent finds that a compliance check was already performed within the last 24 hours and nothing has changed, it can fast-track approval without running the full validation again.

If any agent encounters an issue it cannot resolve, it publishes a message with `Priority = 'high'` and the Exception Handler Agent picks it up for human escalation.

The routing is intelligent and adaptive rather than static.

---

## How Service Bus Subscription Filters Enable This

The mechanism that makes this work is straightforward. Azure Service Bus supports SQL-like filters on topic subscriptions. Each agent subscribes to the `loan-lifecycle-events` topic with a filter that matches the message types relevant to its role.

```
loan-context-sub:       MessageType = 'email_parsed'
rate-quote-sub:         MessageType = 'context_retrieved' OR TargetAgent = 'rate_quote'
compliance-sub:         MessageType = 'rate_quoted'
lock-confirmation-sub:  MessageType = 'compliance_passed'
audit-sub:              MessageType IS NOT NULL
exception-sub:          Priority = 'high' OR Priority = 'critical'
```

The Audit Agent receives every message because its filter matches on `MessageType IS NOT NULL`. This gives you a complete audit trail without any agent needing to explicitly log its actions to an audit system. The Exception Handler only wakes up when something is flagged as high priority.

When an LLM decides to publish with `MessageType = 'rate_quoted'`, Service Bus routes that message to the compliance subscription. When it publishes with `MessageType = 'exception'` and `Priority = 'high'`, Service Bus routes to the exception handler. The LLM does not know about subscriptions or filters. It just sets message properties based on its reasoning, and the infrastructure handles delivery.

---

## TargetAgent Override for Non-Linear Flows

Not every workflow is a straight line. Customers change their minds after a lock is confirmed. Missing documents get uploaded hours after the workflow paused. Issues get resolved and processing needs to resume from a specific point.

To handle these cases, agents can set a `TargetAgent` property on their messages. Subscription filters include an OR condition that matches on this property, allowing direct routing to a specific agent regardless of the normal sequential flow.

For example, when an exception is resolved and the workflow should resume at the Rate Quote stage, the Exception Handler publishes a message with `TargetAgent = 'rate_quote'`. The Rate Quote subscription filter matches on this condition and picks up the message directly, skipping the earlier stages that have already been completed.

This gives the system the ability to loop back, skip forward, and re-enter the workflow at any point, all without modifying any agent code. The intelligence is in the message properties, not in the routing infrastructure.

---

## Shared State Instead of Message Payloads

A common pattern in message-driven systems is to pass all relevant data in the message payload. Agent A does its work and packs the results into the message body for Agent B to consume.

This approach creates problems when the data is large, when multiple agents need the same data, or when an agent needs to see the full history of what has happened so far.

Instead, agents in this system use Cosmos DB as the shared state store. The message contains only coordination metadata: the loan application ID, the message type, and any routing properties. The actual loan data, all of it, lives in Cosmos DB.

When an agent receives a message, it queries Cosmos DB using the loan application ID to get the current state of the request. It makes its decisions based on that state, updates the record, and publishes a lightweight coordination message.

This design has several practical benefits. Messages stay small, which keeps Service Bus costs low and throughput high. Any agent can see the full picture at any time by querying the database. Optimistic concurrency control in Cosmos DB prevents conflicts when multiple agents process related requests. And if an agent crashes and restarts, it can query the current state and pick up where it left off without any lost context.

---

## What This Means for Agent Design

This communication model has a direct impact on how you write agents. Because the infrastructure handles routing, state, and delivery, agents become remarkably simple. Each agent in this system is roughly 50 to 100 lines of code. The agent defines a system prompt that describes its role and the tools available to it. The LLM, through Semantic Kernel's automatic function calling, autonomously decides which plugin functions to invoke to complete its task.

All the business logic lives in plugins. Database operations, API integrations, message publishing, and external system calls are all implemented as kernel functions that the LLM can discover and call on its own. The agent code itself contains no explicit calls to these functions.

This separation makes agents easy to test, easy to replace, and easy to reason about. If you want to change how compliance checks work, you modify the compliance plugin. If you want to change what the Compliance Agent considers when making decisions, you update its system prompt. Neither change affects any other agent.

---

## Resilience You Get for Free

Building on Service Bus and Cosmos DB gives you operational resilience that would take significant effort to build from scratch.

If an agent crashes while processing a message, the message is not lost. Service Bus holds it and redelivers it once the agent restarts or another instance picks it up. The agent queries Cosmos DB to see what work was already done and continues from there.

If a message fails processing repeatedly, it moves to a dead letter queue where it can be inspected and reprocessed manually. This prevents a single bad message from blocking the entire pipeline.

Multiple instances of the same agent can run simultaneously. Service Bus distributes messages across them automatically, giving you horizontal scaling with no code changes.

And because all state lives in Cosmos DB with continuous backup enabled, you have point-in-time recovery for every loan record and audit log in the system.

---

## When This Pattern Makes Sense

This level of infrastructure is not necessary for every agent system. If you are building a conversational assistant or an internal tool where the stakes are low and the workflow is simple, direct agent communication or an in-memory approach may be perfectly fine.

But when agents are performing state-changing operations in a production environment, when actions need audit trails, when failures need to be recoverable, and when the system needs to scale beyond a single process, this pattern earns its place.

For the mortgage rate lock system, where each request involves financial transactions, regulatory compliance, and customer-facing communications, the reliability and traceability this architecture provides is not optional. It is a requirement.

---

## Try It Yourself

The full implementation is available at [github.com/drewelewis/ai-rate-lock-system-sk](https://github.com/drewelewis/ai-rate-lock-system-sk). It uses Semantic Kernel, Azure OpenAI GPT-4o, Azure Service Bus, and Azure Cosmos DB. The infrastructure deploys with a single `azd up` command and the entire agent system starts with `python main.py`.

If you read my previous post on Agent Inside Workflow versus Workflow Inside Agent, this system is a concrete example of the Agent Inside Workflow pattern applied to a real domain. The workflow controls execution order through Service Bus routing. The agents contribute intelligence through LLM reasoning. And the boundary between the two is clear and intentional.

As always, send me over any questions and let me know what you think.
