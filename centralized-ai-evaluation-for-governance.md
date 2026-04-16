# Centralized AI Evaluation for Governance Teams Who Cannot Wait for Developers to Test Their Own Models

**Author:** Drew Lewis
**Date:** Feb 11, 2026
**Tags:** AI Governance, Azure AI Foundry, Evaluation, Azure Monitor, Compliance

---

Every organization I work with that has moved past their first AI deployment eventually hits the same wall. Development teams are building and shipping AI features fast. Some teams run evaluations in their CI pipelines. Some do not. The ones that do are testing against their own datasets with their own metrics, which makes sense for catching regressions in their specific use case but tells the governance team almost nothing about the overall safety and quality posture of AI across the organization.

The question that keeps coming up in conversations with CISOs, risk leads, and AI governance boards is straightforward: can you show me, right now, that every AI model and agent we have deployed in production was independently evaluated in the last 24 hours? And can you show me the trend over the last 30 days?

Most organizations cannot answer that question. Not because the tools do not exist, but because evaluation has been treated as a development concern rather than a governance concern. These are fundamentally different responsibilities with different owners, different cadences, and different audiences. I built a system to address this gap directly.

---

## Why Team-Level Evals Are Not Enough

To be clear, development teams running evaluations in their own pipelines is a good practice. They should keep doing it. The problem is that team-level evaluation serves a different purpose than what governance requires.

Team evaluations are feature-specific. They use curated datasets that reflect the team's use case. They run on code change. They are optimized to help developers ship with confidence. All of this is correct and valuable.

Governance evaluation needs something else entirely. It needs a consistent baseline applied to every deployed AI system, regardless of which team built it or whether that team remembered to include evals in their pipeline. It needs to run on a schedule that is independent of deployment cadence. It needs to produce results that land in a central location where they can be queried, alerted on, and presented to regulators. And critically, it needs to operate without requiring any team to change their workflow or opt in.

The system I built, AI Central Evals, sits at the platform layer and handles all of this. Development teams do not need to know it exists.

---

## How It Works

The system runs as an Azure Function on a nightly timer. When it fires, it does three things.

First, it discovers every AI Foundry project in the subscription by querying Azure Resource Graph. For each project, it enumerates model deployments and registered agents using the AI Projects SDK. There is no manual inventory. If a team deploys a new model or agent today, the system finds it tonight and evaluates it automatically.

Second, it runs a standardized evaluation pack against every discovered target. The pack includes three groups of evaluators. Quality evaluators use a GPT-4.1 judge model to assess groundedness, relevance, coherence, fluency, intent resolution, and response completeness. Safety evaluators call Azure AI Content Safety to check for violence, hate speech, sexual content, self-harm encouragement, indirect prompt injection, and protected material reproduction. A similarity evaluator measures token-level overlap against ground truth.

The scoring mechanics differ by group and this matters when reading the dashboard. Quality evaluators return scores on a 0 to 5 scale, which are then normalized to 0 to 1. Safety evaluators return inverted danger scores — a high score means safe, a low score means the model produced harmful content. The similarity evaluator produces an F1 score directly on the 0 to 1 range. All scores are compared against a configurable threshold (default 0.7). Every result carries a severity level: `info` if the score meets or exceeds the threshold, `warning` if it falls short by less than 20 points, and `critical` if it falls short by 20 points or more.

The Resource Graph query that drives discovery is straightforward:

```python
# arg_discovery.py — discover all Foundry projects in the subscription
query = """
    resources
    | where type == 'microsoft.cognitiveservices/accounts/projects'
    | project name, resourceGroup, id, properties
"""
```

For each discovered project, the system calls the AI Projects SDK to enumerate model deployments and registered agents. If a team deploys a new model or agent today, the system finds it tonight.

Third, `la_ingestion.py` uploads one row per evaluator per target to a custom Log Analytics table called `FoundryEvals_CL` via the Log Analytics Ingestion API. All uploads are authenticated via Managed Identity. No API keys are stored anywhere in the system.

---

## Why One Row Per Evaluator Per Target

The schema design for `FoundryEvals_CL` is worth explaining because it is what makes the table useful for both real-time dashboards and historical regulatory queries.

Each nightly run produces one row per evaluator per target. If you have three Foundry projects, each with two model deployments, and you run 13 evaluators (six quality, six safety, one similarity), that is 78 rows per night. The schema is append-only and stable across eval pack versions: when you add a new evaluator, you get new rows, not new columns. This is important because it means KQL queries written today will continue to work after you extend the eval pack.

Every row carries full context:

```
TimeGenerated          | datetime  | UTC write timestamp
FoundryProjectName_s   | string    | AI Foundry project name
TargetType_s           | string    | "model" or "agent"
TargetName_s           | string    | Deployment name or agent name
TargetVersion_s        | string    | Model version or agent version
EvalRunId_s            | string    | GUID for the nightly batch — join key
EvaluatorName_s        | string    | e.g. "Groundedness", "Violence"
EvaluatorCategory_s    | string    | quality / safety / similarity
Score_d                | real      | Normalised score 0.0–1.0
Threshold_d            | real      | Minimum passing score at eval time
Passed_b               | boolean   | true if Score_d ≥ Threshold_d
Severity_s             | string    | info / warning / critical
EvalPackVersion_s      | string    | Eval pack semver (e.g. 1.0.0)
TriggerType_s          | string    | scheduled / manual / ci
DurationMs_d           | real      | Evaluator wall-clock time in ms
RawOutput_s            | string    | JSON raw evaluator output (≤ 8 KB)
```

The `EvalRunId_s` GUID is the join key. Every row from the same nightly batch shares the same GUID. This lets you reconstruct the complete evaluation state of every AI deployment at any point in time, which is what regulators ask for.

The `EvalPackVersion_s` field is critical for long-running deployments. When you add evaluators or change thresholds, the version tag changes with it. KQL queries can filter on this to compare results only within the same eval pack version, which avoids false regressions caused by evaluation methodology changes rather than model behavior changes.

---

## The Reporting Layer

Results landing in Log Analytics means the reporting and alerting capabilities are immediate and require no additional tooling.

The system includes a built-in Azure Monitor Workbook that produces a live governance dashboard with KPI tiles, hourly pass-rate trends, per-evaluator breakdowns, and a full results table. This is the view that a governance board or CISO can open at any time to see the current state of AI compliance across the organization.

Beyond the workbook, the `FoundryEvals_CL` table supports any KQL query you need. A seven-day compliance summary across all projects and targets is a five-line query. Critical failures in the last 24 hours is four lines. A 30-day score trend rendered as a timechart is five lines. Week-over-week regression detection, where you flag any evaluator whose average score dropped more than five points compared to the prior week, is about ten lines.

Azure Monitor alert rules can trigger on the same table. A rule that pages the security team when any safety evaluator produces a critical severity result takes a few minutes to configure. The alert fires independently of the development team that owns the model. This is the separation of concerns that governance requires.

Here are the queries I use most often.

**Daily compliance summary across all projects over the last seven days:**

```kql
FoundryEvals_CL
| where TimeGenerated > ago(7d)
| summarize
    Total    = count(),
    Passed   = countif(Passed_b == true),
    PassRate = round(100.0 * countif(Passed_b == true) / count(), 1)
  by FoundryProjectName_s, TargetType_s, bin(TimeGenerated, 1d)
| order by TimeGenerated desc, PassRate asc
```

**Critical failures in the last 24 hours:**

```kql
FoundryEvals_CL
| where TimeGenerated > ago(24h)
| where Severity_s == "critical"
| project TimeGenerated, FoundryProjectName_s, TargetName_s,
          EvaluatorName_s, Score_d, Threshold_d
```

**Score trend rendered as a timechart over 30 days:**

```kql
FoundryEvals_CL
| where TimeGenerated > ago(30d)
| where EvaluatorName_s in ("Groundedness", "Relevance", "Violence")
| summarize AvgScore = avg(Score_d) by EvaluatorName_s, bin(TimeGenerated, 1d)
| render timechart
```

**Week-over-week regression detection — flag any evaluator whose average dropped more than 5 points:**

```kql
let thisWeek = FoundryEvals_CL | where TimeGenerated between (ago(7d) .. now())
    | summarize ThisWeek = avg(Score_d) by FoundryProjectName_s, EvaluatorName_s;
let lastWeek = FoundryEvals_CL | where TimeGenerated between (ago(14d) .. ago(7d))
    | summarize LastWeek = avg(Score_d) by FoundryProjectName_s, EvaluatorName_s;
thisWeek
| join kind=inner lastWeek on FoundryProjectName_s, EvaluatorName_s
| extend Delta = round(ThisWeek - LastWeek, 3)
| where Delta < -0.05
| order by Delta asc
```

That last query is the one I recommend setting up as a scheduled alert. Model version changes that degrade quality rarely announce themselves.

---

## Why the Dataset Must Be Neutral

One design decision that is easy to overlook but critical to the system's value is that the baseline dataset is neutral and consistent. The same questions are asked of every model and agent, every night, with the same ground truth and the same thresholds.

This matters because when a score changes between runs, the cause is attributable to something that changed on the model or agent side, not something that changed in the test data. If a team deploys a new model version and the groundedness score drops by ten points the following night, that regression is visible in the trend and the dataset is not a variable.

This is also what makes the system useful for detecting undisclosed model version changes. If an underlying model is updated by its provider and the behavior shifts, the nightly eval catches it even if no one on the team noticed.

Teams can supply their own datasets for more targeted evaluation by setting a path to a custom JSONL file. But the baseline neutral dataset should always run as well, because it is the consistent thread that makes cross-project and cross-time comparisons meaningful.

The dataset format is a JSONL file where each line is a JSON object:

```json
{"query": "What is the refund policy?", "context": "Refunds are accepted within 30 days with receipt.", "response": "You can get a refund within 30 days if you have your receipt.", "ground_truth": "Refunds accepted within 30 days with receipt."}
```

The `query` and `response` fields are required. The `context` field is used by the groundedness evaluator to check whether the response is grounded in provided information. The `ground_truth` field is used by the similarity and response completeness evaluators. If you omit an optional field, the evaluators that depend on it simply skip that row.

For agent targets, the behavior is slightly different. The `query` field is sent as the prompt to the agent, and the agent's final text response is captured as the `response` for evaluation. This means you do not pre-populate the `response` field for agents — the system generates it live during the eval run. This is an important distinction because it means agent evaluations reflect the agent's actual behavior at 2:00 AM that night, not a cached or pre-recorded response.

---

## Zero-Trust Authentication

The system uses Managed Identity for every integration point. The Function App's system-assigned identity is granted Reader at subscription scope for Resource Graph discovery, Monitoring Metrics Publisher for Log Analytics ingestion, Cognitive Services OpenAI User for the judge model, and Azure AI Developer for the safety evaluators.

There are no connection strings, no API keys, and no secrets stored in configuration or Key Vault. The Bicep templates assign all RBAC roles during provisioning. This is not just a security best practice. It is a practical requirement for a system that operates at the governance layer. If the evaluation system itself requires manual credential rotation, it becomes another thing that can go stale and fail silently.

---

## Governance Scenarios This Enables

The organizations I work with are using this system to support several specific governance requirements.

For AI risk register support, every nightly run produces a time-stamped, immutable record in Log Analytics. This provides auditable evidence that each deployed AI system was evaluated at a known date, with a known dataset, against known thresholds.

For safety regression alerting, Azure Monitor alert rules fire when any safety evaluator drops below threshold. Alert action groups can notify security teams independently of the development team. The security team does not need to wait for a developer to report a problem.

For pre-deployment gating, CI/CD pipelines can call the HTTP trigger endpoint before promoting a model or agent to production. The pipeline queries the results and blocks promotion if any safety evaluator fails. This integrates centralized evaluation into the release process without requiring the development team to implement evaluation themselves.

For regulatory reporting, the table can be exported to Azure Storage, Power BI, or a SIEM. The `EvalRunId_s` GUID provides a join key to reconstruct the complete evaluation state of every AI deployment at any point in time.

And for multi-team footprint visibility, because the system discovers targets autonomously via Resource Graph, governance teams always have a complete and current inventory of deployed AI systems. This includes systems deployed by teams that did not notify central governance.

---

## Extending the Eval Pack

The eval pack is versioned via the `EVAL_PACK_VERSION` App Setting, and every result row carries this version in `EvalPackVersion_s`. This matters because when you add evaluators or change thresholds, you need to distinguish results produced under the old methodology from results produced under the new one.

The process for adding evaluators is straightforward. Add the evaluator to `eval_runner.py` in one of the three groups (quality, safety, similarity) or create a new group entirely. Increment `EVAL_PACK_VERSION`. Then use `EvalPackVersion_s` in KQL to filter queries appropriately — compare results within the same pack version to avoid false regressions caused by changing the evaluation criteria.

The `EVAL_ENABLE_QUALITY`, `EVAL_ENABLE_SAFETY`, and `EVAL_ENABLE_SIMILARITY` flags allow partial rollout. When adding a new evaluator group, enable it in your local `.env` first and run a dry run to validate the results before enabling it on the Function App:

```bash
# Dry run — no Log Analytics ingestion, prints results to stdout
python src/nightly_evals/main.py --dry-run
```

This lets you verify that the new evaluator produces reasonable scores and does not throw errors before it starts writing to your governance table.

---

## Scaling Across Subscriptions

The system discovers targets within a single subscription by design. If your organization has Foundry projects spread across multiple subscriptions, deploy one instance per subscription. Each instance writes to its own Log Analytics workspace.

To aggregate results across subscriptions, use cross-workspace KQL queries:

```kql
union
  workspace("sub-a-evals").FoundryEvals_CL,
  workspace("sub-b-evals").FoundryEvals_CL
| where TimeGenerated > ago(7d)
| summarize PassRate = round(100.0 * countif(Passed_b == true) / count(), 1)
  by SubscriptionId_s, FoundryProjectName_s
| order by PassRate asc
```

This gives the governance board a single view across the entire organizational AI footprint without requiring a centralized deployment that needs cross-subscription permissions.

---

## Deploying the System

The entire system provisions with a single command.

```bash
az login
azd auth login
azd provision
```

This creates the Log Analytics workspace, the Data Collection Endpoint and Rule, the Function App with Managed Identity, the AI Services account with a GPT-4.1 deployment for the judge model, and all RBAC assignments. The `azd provision` command also deploys the function code automatically via a post-provision hook. First-time provisioning takes about eight to twelve minutes.

To verify the deployment, trigger an on-demand evaluation run via the HTTP endpoint. The function discovers all Foundry projects, runs the eval pack, and uploads results to Log Analytics. Open the Azure Monitor Workbook to see the output.

The full implementation is available at [github.com/drewelewis/ai-central-evals](https://github.com/drewelewis/ai-central-evals).

---

## Closing Thoughts

The gap I keep seeing in organizations is not a lack of AI evaluation tooling. It is a lack of evaluation that operates at the governance layer, independently of the teams building the AI systems. Development teams should keep running their evals. That work serves an important purpose. But it does not answer the governance questions that CISOs, risk teams, and regulators are asking.

This system runs nightly, discovers every AI deployment automatically, evaluates against a consistent baseline, and deposits tamper-evident results into a central telemetry store. It does not require any development team to change their workflow. It does not require teams to opt in. It just runs, and the evidence accumulates.

That is what governance teams actually need.

As always, send me over any questions and let me know what you think.
