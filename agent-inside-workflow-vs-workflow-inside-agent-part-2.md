# Agent Inside Workflow vs Workflow Inside Agent — Part 2: Code

**Author:** Drew Lewis
**Date:** Apr 15, 2026
**Tags:** Agents, AI, Microsoft Agent Framework, Workflows, Python

---

In a previous post I walked through the conceptual distinction between Agent Inside Workflow and Workflow Inside Agent. The short version: Agent Inside Workflow means the workflow controls execution and agents are called as steps. Workflow Inside Agent means the agent controls execution and workflows become tools the agent calls at its discretion. Both patterns are valid. The choice determines how predictable, testable, and recoverable your system is.

This post is the follow-up I promised. I am going to show both patterns side by side using Microsoft Agent Framework in Python, walk through what happens when things go wrong in each model, and discuss where the boundaries between agent authority and workflow authority become visible or invisible in your code.

---

## The Scenario

To keep this concrete, I will use a simplified loan processing workflow. A request comes in. The system needs to validate the borrower, generate a rate quote, check compliance, and confirm the lock. Four steps, each requiring some intelligence — parsing unstructured data, making eligibility judgments, assessing risk.

This is close to a real system I built, but stripped down so the patterns stand out.

---

## Pattern 1: Agent Inside Workflow

In this pattern, the workflow is explicit. Microsoft Agent Framework gives you first-class primitives for this — `WorkflowBuilder`, `Executor`, and edges. The workflow defines the order of operations, handles errors, and decides what to do when a step fails. Agents are executors within that workflow — discrete, bounded processing steps.

Here is the workflow:

```python
# workflow.py — Agent Inside Workflow

from agent_framework import Agent, Executor, WorkflowBuilder, WorkflowContext, handler
from agent_framework.foundry import FoundryChatClient
from azure.identity.aio import DefaultAzureCredential

client = FoundryChatClient(
    project_endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    model=os.environ["FOUNDRY_MODEL"],
    credential=DefaultAzureCredential(),
)

# Each agent contributes intelligence to a single, bounded task.
# Agents do NOT decide what happens next — the workflow does.

email_intake_agent = Agent(
    client=client,
    name="EmailIntake",
    instructions="""You are an email parser for loan rate lock requests.
    Extract the borrower name, loan application ID, and requested action.
    Respond with JSON: {"borrower_name": "...", "loan_application_id": "...", "action": "..."}
    If you cannot extract required fields, respond with {"error": "description"}.""",
)

loan_context_agent = Agent(
    client=client,
    name="LoanContext",
    instructions="""You are a loan eligibility analyst.
    Evaluate the loan application and determine eligibility.
    Consider credit score, debt-to-income ratio, income verification status,
    and documentation completeness. Use judgment — a low credit score with
    large down payment and substantial reserves may still qualify.
    Respond with JSON: {"status": "APPROVED"|"DECLINED"|"PENDING", "reason": "...", "blockers": [...]}""",
)

rate_quote_agent = Agent(
    client=client,
    name="RateQuote",
    instructions="You are a rate pricing analyst. Given a loan record, generate rate options...",
)

compliance_agent = Agent(
    client=client,
    name="Compliance",
    instructions="You are a compliance reviewer. Assess regulatory risk for the given loan and rate...",
)
```

The agents are simple — an `Agent` with a `FoundryChatClient`, a name, and instructions. No tools registered. They receive a prompt, return a structured response, and the workflow decides what to do with it.

Now the orchestration. This is where the workflow takes control. Each step is an `Executor` that calls an agent and makes routing decisions based on the result:

```python
# executors.py — Workflow-controlled orchestration

class EligibilityCheck(Executor):
    def __init__(self):
        super().__init__(id="eligibility_check")

    @handler
    async def check(self, loan_record: dict, ctx: WorkflowContext) -> None:
        """
        Call the loan context agent and route based on the result.
        The agent evaluates eligibility. The workflow decides the next step.
        """
        result = await loan_context_agent.run(json.dumps(loan_record))
        eligibility = json.loads(str(result))

        if eligibility["status"] == "DECLINED":
            await ctx.send_message(
                {"action": "decline", "loan_id": loan_record["id"], "reason": eligibility["reason"]}
            )
        elif eligibility["status"] == "PENDING":
            await ctx.send_message(
                {"action": "escalate", "loan_id": loan_record["id"], "blockers": eligibility["blockers"]}
            )
        else:
            await ctx.send_message(
                {"action": "continue", "loan_record": loan_record}
            )


class ComplianceCheck(Executor):
    def __init__(self):
        super().__init__(id="compliance_check")

    @handler
    async def check(self, data: dict, ctx: WorkflowContext) -> None:
        result = await compliance_agent.run(json.dumps(data["loan_record"]))
        compliance = json.loads(str(result))

        if compliance["result"] == "FAIL":
            await ctx.send_message(
                {"action": "compliance_failed", "issues": compliance["issues"]}
            )
        else:
            await ctx.send_message(
                {"action": "lock_confirmed", "loan_record": data["loan_record"]}
            )
```

And the workflow graph ties it together:

```python
# build_workflow.py

eligibility = EligibilityCheck()
rate_quote = RateQuoteStep()
compliance = ComplianceCheck()
confirmation = LockConfirmation()

workflow = (
    WorkflowBuilder(start_executor=eligibility)
    .add_edge(eligibility, rate_quote)
    .add_edge(rate_quote, compliance)
    .add_edge(compliance, confirmation)
    .build()
)

# Run it
events = await workflow.run(loan_record)
```

Notice what is not here. There is no LLM deciding what step comes next. There is no agent choosing whether to skip compliance or re-run the rate quote. The `WorkflowBuilder` defines the edges. The `Executor` handlers define the branching logic. Every error path is explicit. If compliance fails, the executor sends a `compliance_failed` message. The agent does not get to override that decision.

---

## What This Looks Like When Things Go Wrong

The advantage of Agent Inside Workflow becomes clear when you trace a failure.

Let's say the compliance agent returns `FAIL` because the borrower's loan-to-value ratio exceeds the threshold for this product type. In the workflow above, the path is deterministic:

1. `ComplianceCheck` executor calls `compliance_agent.run()` and gets `{"result": "FAIL", "issues": ["LTV exceeds 95% limit"]}`
2. The executor sends a `compliance_failed` message via `ctx.send_message()`
3. The downstream executor handles the failure — escalates to human, updates status
4. Execution follows the edges defined in the graph

There is no ambiguity about what happened. The audit trail shows the exact sequence. If you need to replay this in a month because a regulator asks, you can point to the executor code and the compliance agent's output. The system behaved the same way it would behave if you ran it again with the same inputs.

Now consider what happens if you want to add a new rule — say, loans over $1 million require a second compliance review. In this pattern, you add a new executor and a conditional edge:

```python
class SeniorComplianceCheck(Executor):
    def __init__(self):
        super().__init__(id="senior_compliance")

    @handler
    async def check(self, data: dict, ctx: WorkflowContext) -> None:
        result = await senior_compliance_agent.run(json.dumps(data["loan_record"]))
        review = json.loads(str(result))

        if review["result"] == "FAIL":
            await ctx.send_message({"action": "senior_compliance_failed"})
        else:
            await ctx.send_message(data)

# Updated workflow with conditional edge
senior = SeniorComplianceCheck()
workflow = (
    WorkflowBuilder(start_executor=eligibility)
    .add_edge(eligibility, rate_quote)
    .add_edge(rate_quote, compliance)
    .add_edge(compliance, senior,
              condition=lambda msg: msg.get("loan_amount", 0) > 1_000_000)
    .add_edge(compliance, confirmation,
              condition=lambda msg: msg.get("loan_amount", 0) <= 1_000_000)
    .add_edge(senior, confirmation)
    .build()
)
```

The change is visible, reviewable, and testable. You can write a test that passes a $1.2 million loan through the workflow and verify that `SeniorComplianceCheck` fires. You can write another test that passes a $400,000 loan and verify it does not. The graph structure makes the routing explicit — you can even visualize it with Agent Framework's built-in visualization support.

---

## Pattern 2: Workflow Inside Agent

In this pattern, the agent owns execution. The agent receives a goal, has access to tools, and the LLM decides which tools to call and in what order. The workflow exists as tool functions that the agent can invoke — but it is the LLM, not your code, that determines the sequence.

Here is what a Microsoft Agent Framework agent looks like in this model:

```python
# agent.py — Workflow Inside Agent

from agent_framework import Agent, tool
from agent_framework.foundry import FoundryChatClient
from azure.identity.aio import DefaultAzureCredential
from typing import Annotated
from pydantic import Field

client = FoundryChatClient(
    project_endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    model=os.environ["FOUNDRY_MODEL"],
    credential=DefaultAzureCredential(),
)

# Tools — the LLM decides which to call and in what order

@tool(approval_mode="never_require")
async def create_rate_lock(
    loan_application_id: Annotated[str, Field(description="The loan application ID")],
    borrower_name: Annotated[str, Field(description="Borrower's full name")],
    borrower_email: Annotated[str, Field(description="Borrower's email address")],
) -> str:
    """Create a new rate lock record in the database."""
    record = {
        "id": f"LL-{loan_application_id}",
        "loanApplicationId": loan_application_id,
        "borrower": {"name": borrower_name, "email": borrower_email},
        "status": "PendingRequest",
        "audit": {"createdBy": "agent:RateLockAgent"},
    }
    await cosmos_container.create_item(body=record)
    return json.dumps(record)

@tool(approval_mode="never_require")
async def fetch_loan_data(
    loan_application_id: Annotated[str, Field(description="The loan application ID")],
) -> str:
    """Get loan details from the origination system."""
    return json.dumps(await los_client.get_loan(loan_application_id))

@tool(approval_mode="never_require")
async def get_rates(
    loan_amount: Annotated[float, Field(description="Loan amount in dollars")],
    credit_score: Annotated[int, Field(description="Borrower credit score")],
    ltv: Annotated[float, Field(description="Loan-to-value ratio")],
) -> str:
    """Fetch current rate options from the pricing engine."""
    return json.dumps(await pricing_engine.quote(loan_amount, credit_score, ltv))

@tool(approval_mode="never_require")
async def assess_compliance(
    loan_record: Annotated[str, Field(description="JSON loan record")],
    rate_option: Annotated[str, Field(description="JSON selected rate option")],
) -> str:
    """Run compliance validation against regulatory rules."""
    return json.dumps(await compliance_service.assess(json.loads(loan_record), json.loads(rate_option)))

@tool(approval_mode="never_require")
async def send_workflow_event(
    message_type: Annotated[str, Field(description="The event type to publish")],
    payload: Annotated[str, Field(description="JSON payload for the event")],
) -> str:
    """Publish an event to Service Bus for the next agent in the pipeline."""
    await service_bus_sender.send_messages(ServiceBusMessage(body=payload, application_properties={"MessageType": message_type}))
    return f"Event {message_type} published"

# The agent — tools registered, LLM decides execution

rate_lock_agent = Agent(
    client=client,
    name="RateLockAgent",
    instructions="""You are the Rate Lock Processing Agent.

    Process the incoming rate lock request end-to-end.
    Parse the request, validate eligibility, generate rate options,
    check compliance, and confirm the lock.

    Use your judgment to determine the correct sequence of actions.
    If you encounter issues, escalate appropriately.
    Use tools autonomously to complete your task!""",
    tools=[create_rate_lock, fetch_loan_data, get_rates, assess_compliance,
           send_workflow_event, send_email],
)
```

The key difference is that the agent has `tools` registered and the LLM decides which to call. The `@tool` decorator makes each function discoverable. The `Field(description=...)` annotations tell the LLM what parameters it needs. When the LLM decides it needs to create a rate lock record, it calls `create_rate_lock` with the appropriate arguments. When it decides compliance is needed, it calls `assess_compliance`. No explicit orchestration exists in the code — you call `agent.run(message)` and the LLM takes it from there.

```python
# Run it — the LLM controls the entire execution
result = await rate_lock_agent.run(email_body)
```

---

## What This Looks Like When Things Go Wrong

Now trace the same failure. The borrower's LTV exceeds the limit. What happens?

It depends on what the LLM decides. Most of the time, the LLM will call `assess_compliance()`, receive the failure result, and take a reasonable action — call `send_workflow_event` with an escalation message. But there is no guarantee that this specific sequence occurs. The LLM might:

- Skip compliance entirely if its reasoning determined the loan was low-risk
- Call compliance but interpret the `FAIL` result as a warning and proceed anyway
- Call compliance, get a failure, then re-call `get_rates` with different parameters and try compliance again
- Produce different behavior on Tuesday than it produced on Monday with identical inputs

None of these outcomes are necessarily wrong in an absolute sense. The LLM is reasoning about the situation. But they are unpredictable, and for regulated processes, unpredictable is a problem.

Adding the jumbo loan second review is also different. Instead of adding a new executor and edge to a workflow graph, you update the instructions:

```
If the loan amount exceeds $1,000,000, run compliance validation twice:
once with the standard compliance tool, and once with the senior compliance
review. Both must pass before confirming the lock.
```

This might work. It probably will work most of the time. But you cannot write a deterministic test that verifies it will always work. You are relying on the LLM to consistently interpret and follow this instruction across all inputs, all model versions, and all edge cases.

---

## Where Agent Framework Makes the Boundaries Visible

This is the point I think matters most for teams choosing between these patterns. Microsoft Agent Framework does not force you into one model or the other. It gives you distinct primitives for each, and the boundary between them is structural — it is visible in which classes you use.

When you build with `WorkflowBuilder`, `Executor`, and `add_edge()`, you are in Agent Inside Workflow territory. The graph owns execution. Agents are nodes in the graph. Edges define routing. The workflow has authority.

When you build with `Agent`, `@tool`, and `agent.run()`, you are in Workflow Inside Agent territory. The agent owns execution. Tools are capabilities the LLM invokes at its discretion. The agent has authority.

The same tool functions work in both models. The same `@tool` decorated functions that the LLM discovers and calls autonomously in Pattern 2 can be called directly by your executor code in Pattern 1. This is what makes Agent Framework flexible — your business logic lives in tool functions regardless of which pattern you choose, and migrating between patterns does not require rewriting your integration layer.

But this flexibility also means the boundary can blur without anyone noticing. A team might start with an explicit workflow graph, then replace one executor with a tool-equipped agent because it needs more flexibility for a specific step. Now the system is a hybrid. The workflow controls most of the flow, but one step is agent-directed. If that step can trigger side effects — writing to a database, publishing events, sending emails — the predictability guarantees of the workflow pattern no longer hold for the entire graph.

---

## A Production System That Uses Both

My rate lock processing system uses Pattern 2 extensively. Seven specialized agents — email intake, loan context, rate quote, compliance, lock confirmation, audit, and exception handling — each own their execution within their domain. Each agent has tools registered and autonomously calls them. The LLM decides which tools to invoke, in what order, based on the loan state in Cosmos DB and the content of the incoming message.

But the system is not purely Workflow Inside Agent. The workflow between agents is not LLM-controlled. Azure Service Bus provides the routing infrastructure, and SQL subscription filters determine which agent receives which message. When the email intake agent finishes, it publishes a message with `MessageType='email_parsed'`. Service Bus delivers that message to the loan context agent. That routing is deterministic. It is defined in infrastructure code, not in a prompt.

So within each agent, the pattern is Workflow Inside Agent. Between agents, the pattern is closer to Agent Inside Workflow — the infrastructure controls sequencing, and agents do not get to skip steps or reorder themselves in the pipeline.

This hybrid works because each agent's blast radius is bounded. The email intake agent can call any of its registered tools in any order — but it can only publish to the Service Bus topic. It cannot directly invoke the compliance agent or skip ahead to lock confirmation. The infrastructure enforces those boundaries even though the LLM controls execution within each agent's scope.

If I were rebuilding this today with Agent Framework's workflow primitives, the Service Bus routing would become a `WorkflowBuilder` graph with agents as executors and conditional edges replacing the SQL subscription filters. The architecture would be the same — deterministic routing between agent-directed steps — but the orchestration would live in code instead of infrastructure configuration.

```
┌─────────────────────────────────────────────────────────┐
│    WorkflowBuilder Graph (or Infrastructure Routing)      │
│                                                           │
│   EmailIntake → LoanContext → RateQuote → Compliance      │
│       ↓              ↓            ↓           ↓           │
│   add_edge()    add_edge()   add_edge()  add_edge()       │
│                                                           │
│   (Deterministic. Defined in code. Not LLM-controlled.)   │
└─────────────────────────────────────────────────────────┘
        │              │              │              │
        ▼              ▼              ▼              ▼
   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
   │ Email   │   │ Loan    │   │ Rate    │   │ Lock    │
   │ Intake  │   │ Context │   │ Quote   │   │ Confirm │
   │ Agent   │   │ Agent   │   │ Agent   │   │ Agent   │
   │         │   │         │   │         │   │         │
   │ @tool   │   │ @tool   │   │ @tool   │   │ @tool   │
   │ run()   │   │ run()   │   │ run()   │   │ run()   │
   └─────────┘   └─────────┘   └─────────┘   └─────────┘
   (LLM-controlled within each agent's bounded scope)
```

This is probably the most common production pattern I see in organizations that have moved past prototyping. Pure Agent Inside Workflow is too rigid for tasks that benefit from LLM reasoning. Pure Workflow Inside Agent is too unpredictable for tasks that require audit trails and regulatory compliance. The hybrid gives you intelligence where it adds value and determinism where it is required.

---

## How to Choose

The previous post laid out the decision framework in conceptual terms. Now that you have seen the code, here is the practical version.

Use Agent Inside Workflow when the process defines the product. Loan origination, clinical trial workflows, financial reconciliation — any domain where the steps and their order are the thing you are accountable for. Use `WorkflowBuilder` with agents as executors and edges defining routing. The agents make each step smarter, but the graph itself must be reproducible.

Use Workflow Inside Agent when the task is exploratory and correctness is relative. Research synthesis, content generation, data exploration — domains where different paths to a result are acceptable and the agent's ability to adapt is more valuable than predictability. Use `Agent` with `@tool` functions and let `agent.run()` handle the rest.

Use the hybrid when you need both. Most production systems do. Let agents reason within bounded steps. Let the workflow graph control the routing between steps. Make the boundary explicit in your code so the team knows which parts are deterministic and which parts involve LLM judgment.

The most important thing is that the choice is intentional. Agent Framework will happily let you give every agent a full set of tools and call `agent.run()` for the entire process. Whether that is the right decision depends entirely on what you are building and who is accountable when it behaves differently than expected.

---

## Closing Thoughts

The distinction between these patterns is not about which one is better. It is about where authority lives and whether that is the right place for your use case. The code makes it concrete. A `WorkflowBuilder` graph with bounded agent executors is immediately testable and auditable. An autonomous agent with `@tool` functions and `agent.run()` is powerful and flexible but requires a different approach to verification.

If you are building regulated systems, start with Agent Inside Workflow — `WorkflowBuilder`, `Executor`, explicit edges — and introduce agent autonomy selectively, within bounded scopes, with graph-enforced boundaries between agents. If you are building exploration tools, start with Workflow Inside Agent and add deterministic guardrails as you discover which paths must be predictable.

The code for the full rate lock system is at [github.com/drewelewis/ai-rate-lock-system-sk](https://github.com/drewelewis/ai-rate-lock-system-sk).

As always, send me over any questions and let me know what you think.
