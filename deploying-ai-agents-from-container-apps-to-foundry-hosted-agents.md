5# Deploying AI Agents: From Azure Container Apps to Foundry Hosted Agents

**Author:** Drew Lewis
**Date:** Apr March 25, 2026
**Tags:** Azure AI Foundry, Hosted Agents, Microsoft Agent Framework, Bicep, azd

---

In this post I will walk you through an approach to deploying code-based AI agents using Microsoft Foundry hosted agents. I had been deploying agents to Azure Container Apps for a while, and while that approach works, I found that the infrastructure overhead grew quickly, especially when working with more than one agent. Foundry hosted agents simplify things considerably, and I wanted to share what the experience looks like end to end.

We will cover what the Container Apps approach involved, what changes with Foundry hosted agents, and then build and deploy a working agent from scratch using `azd up`.

The full code is available at [github.com/drewelewis/ai-foundry-hosted-agent](https://github.com/drewelewis/ai-foundry-hosted-agent).

---

## Deploying Agents with Azure Container Apps

To set the context, the typical agent is a Python application that listens on an HTTP port, takes user input, calls an LLM, invokes some tools, and returns a response. You might be using LangChain, Semantic Kernel, or the Microsoft Agent Framework. Regardless of the framework, when it comes time to deploy, the infrastructure requirements are similar.

### Infrastructure Requirements

For a single agent deployed to Azure Container Apps, you need to provision and configure the following:

- **Azure Container Registry** to store the Docker image
- **Container Apps Environment** as the hosting platform, plus a Log Analytics workspace it depends on
- **Container App** for the running application, with ingress rules, scaling configuration, and health probes
- **Managed Identity** so your agent can authenticate to Azure AI services without API keys
- **Role Assignments** to grant the identity access to your AI Services account, Key Vault, or other resources
- **Environment Variables** manually configured with your model endpoint, deployment name, and connection strings
- **Networking** including ingress rules, CORS if you have a frontend, and VNet integration for enterprise scenarios

That adds up to seven or more categories of configuration for a single agent.

### Multiple Agents

The overhead grows further when you need to deploy multiple agents. For example, a travel booking workflow with a flight agent, a hotel agent, and an orchestrator would require three separate Container Apps, each with their own scaling rules, health probes, and environment configurations. You would also need to configure service discovery so the agents can find each other, decide on shared versus per-agent managed identities and RBAC, aggregate logs from three containers to debug cross-agent failures, and coordinate deployments when one agent's interface changes. Container Apps has no concept of an "agent" as a resource type, so you end up building all the agent lifecycle management yourself, including versioning, testing, and rollback.

I have deployed agents this way and it works fine. But I found myself spending a significant amount of time on infrastructure plumbing that had nothing to do with the agents' actual capabilities.

### What the Bicep Looked Like

To give a sense of the scale, here is a simplified version of what I used to need just for the Container Apps Environment and a single agent:

```bicep
resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: 'logs-${resourceToken}'
  location: location
  properties: { sku: { name: 'PerGB2018' } }
}

resource containerAppsEnv 'Microsoft.App/managedEnvironments@2023-05-01' = {
  name: 'env-${resourceToken}'
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'log-analytics'
      logAnalyticsConfiguration: {
        customerId: logAnalytics.properties.customerId
        sharedKey: logAnalytics.listKeys().primarySharedKey
      }
    }
  }
}

resource hotelAgent 'Microsoft.App/containerApps@2023-05-01' = {
  name: 'hotel-agent'
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {
    managedEnvironmentId: containerAppsEnv.id
    configuration: {
      ingress: { external: false, targetPort: 8088 }
      registries: [{ server: acr.properties.loginServer, identity: 'system' }]
    }
    template: {
      containers: [{
        name: 'hotel-agent'
        image: '${acr.properties.loginServer}/hotel-agent:latest'
        resources: { cpu: '1.0', memory: '2Gi' }
        env: [
          { name: 'PROJECT_ENDPOINT', value: projectEndpoint }
          { name: 'MODEL_DEPLOYMENT_NAME', value: modelDeployment }
          // ... more env vars
        ]
      }]
      scale: { minReplicas: 1, maxReplicas: 3 }
    }
  }
}
```

That is roughly 40 lines of Bicep for one agent, and I am not showing the role assignments, ACR pull configuration, health probes, or the second and third agents. In a real multi-agent system, the Bicep files would easily reach 300 or more lines of infrastructure management.

---

## Foundry Hosted Agents

Microsoft Foundry introduced hosted agents, and this is where the deployment experience becomes much simpler for code-based agents. The key difference is that Foundry understands what an agent is as a first-class concept. It is not just running a container. The platform manages agent protocols, versions, environment variables, and container lifecycle on your behalf.

### What Changes

The following table compares what you need to manage in each approach:

| Container Apps | Foundry Hosted Agents |
|---|---|
| Container Apps Environment + Log Analytics | Managed by the capability host |
| Per-agent Container App definitions | Agent versions with an image and config |
| Ingress rules, CORS, networking | Built-in Responses protocol endpoint |
| Custom health probes | Platform-managed container lifecycle |
| Manual service discovery between agents | Agents live in the same project with shared context |
| DIY log aggregation | Integrated with the Foundry portal |
| No agent versioning | First-class version management |
| No testing playground | Built-in Playground in the portal |
| Manual scaling rules | Platform-managed |

Every row in that table represents infrastructure code you do not need to write, configuration you do not need to debug, and operational overhead that goes away.

### Multiple Agents

This is where the difference matters most. With Container Apps, three agents means three Container Apps with networking between them, coordinated deployments, and nothing shared. With Foundry, three agents means three agent definitions in the same project. They share the same capability host, the same identity, and the same model deployments. Adding a new agent to the system means deploying a new image and calling `create_version`. There is no new infrastructure to provision.

---

## Building the Agent

With that context in mind, I will walk you through building a code-based hosted agent and deploying it to Foundry.

We are building a Seattle Hotel Agent. It is deliberately simple because the point is the deployment pattern, not the business logic. The agent has a tool called `get_available_hotels` that accepts check-in and check-out dates and a budget, then returns matching hotels. The important thing to note is that this tool is a Python function running on the server. It is actual Python code executing inside the agent's container, not an external API call or plugin.

```python
def get_available_hotels(
    check_in_date: Annotated[str, "Check-in date in YYYY-MM-DD format"],
    check_out_date: Annotated[str, "Check-out date in YYYY-MM-DD format"],
    max_price: Annotated[int, "Maximum price per night in USD (optional)"] = 500,
) -> str:
    """
    Get available hotels in Seattle for the specified dates.
    This simulates a call to a fake hotel availability API.
    """
    check_in = datetime.strptime(check_in_date, "%Y-%m-%d")
    check_out = datetime.strptime(check_out_date, "%Y-%m-%d")
    nights = (check_out - check_in).days

    available_hotels = [
        hotel for hotel in SEATTLE_HOTELS if hotel["price_per_night"] <= max_price
    ]
    # ... build and return formatted results
```

This is a simulated dataset, but you could swap in a database query, an internal REST call, or any Python library and the pattern would be the same. This is one of the key advantages of code-based agents over prompt agents.

## The Stack

For this project we are using the following tools:

- **Microsoft Agent Framework** the SDK for building agents
- **Azure AI AgentServer SDK** hosts the agent as a REST endpoint compatible with the OpenAI Responses protocol
- **Azure AI Foundry** the cloud platform that runs the agent container
- **Azure Developer CLI (`azd`)** infrastructure-as-code provisioning and deployment
- **Bicep** Azure's declarative infrastructure language, generated for you but worth understanding

## Running Locally

Before deploying to the cloud, I recommend running the agent locally first. You will need Python 3.10 or higher, the Azure CLI (run `az login` first), and a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1   # Windows
# or: source .venv/bin/activate  # macOS/Linux

pip install -r requirements.txt
```

### The Agent Code

The full agent lives in `main.py`. Here is the core of it:

```python
from agent_framework import Agent
from agent_framework.azure import AzureAIAgentClient
from azure.ai.agentserver.agentframework import from_agent_framework

async def main():
    async with (
        DefaultAzureCredential() as credential,
        AzureAIAgentClient(
            project_endpoint=PROJECT_ENDPOINT,
            model_deployment_name=MODEL_DEPLOYMENT_NAME,
            credential=credential,
        ) as client,
    ):
        agent = Agent(
            client,
            name="SeattleHotelAgent",
            instructions="You are a helpful travel assistant...",
            tools=[get_available_hotels],
        )

        server = from_agent_framework(agent)
        await server.run_async()
```

There are a few things to notice in this code:

1. **`DefaultAzureCredential`** uses your `az login` session locally and a managed identity in the cloud, so there are no API keys to manage.
2. **`tools=[get_available_hotels]`** allows you to pass Python functions directly. The framework handles schema generation, argument parsing, and response formatting.
3. **`from_agent_framework(agent)`** wraps the agent in an HTTP server that speaks the Responses protocol.

### Running It

If you are in VS Code with the AI Toolkit extension, you can press F5. This starts the server with debugging enabled and opens the Agent Inspector so you can chat with the agent and set breakpoints.

You can also run it from the terminal:

```bash
python main.py
```

Then you can test it with the following command:

```bash
curl -sS -H "Content-Type: application/json" -X POST http://localhost:8088/responses \
  -d '{"input": "Find me hotels in Seattle for March 20-23, 2025 under $200","stream":false}'
```

The agent calls `get_available_hotels`, filters by your budget, and returns formatted results. You can step through the tool function in your debugger to see how it works.

## Deploying to Microsoft Foundry

Now for the deployment. Compared to the Container Apps approach described earlier, the resources you need for a Foundry hosted agent are:

- An **AI Services account** as the Foundry backbone
- A **Foundry Project** with a system-assigned managed identity
- A **model deployment** (gpt-4.1 in our case)
- An **Azure Container Registry** to host the agent's Docker image
- **RBAC role assignments** including Azure AI User for the project's MSI and AcrPull for container access
- A **capability host** which is the Foundry infrastructure that runs hosted agent containers

You will notice that there is no Container Apps Environment, no Log Analytics workspace, no ingress configuration, no health probes, and no scaling rules. The capability host handles all of that. The entire deployment runs with `azd up`.

### What azd up Does

The project includes a full Bicep infrastructure-as-code setup under `infra/`. When you run `azd up`, here is the sequence:

1. **Preprovision hook** validates your region supports hosted agents (only 25 regions do) and generates a resource suffix for unique naming
2. **Bicep deployment** creates the resource group, AI Services account, Foundry Project, ACR, model deployment, and RBAC role assignments
3. **Postprovision hook** builds the Docker image in ACR, creates the capability host, creates an agent version via the Python SDK, and starts the container

The Bicep is modular:

```
infra/
├── main.bicep                 # Orchestrator (subscription-scoped)
├── main.parameters.json       # Maps azd env vars to Bicep params
├── abbreviations.json         # Resource naming prefixes
├── supported-regions.json     # 25 valid hosted agent regions
└── modules/
    ├── ai-services.bicep      # Foundry account + model deployment
    ├── ai-project.bicep       # Project with managed identity
    ├── acr.bicep              # Container registry
    └── role-assignments.bicep # RBAC for MSI + deployer
```

### Deploying

```bash
azd env new my-agent-dev
azd up
```

You will be prompted for the following:

- **Subscription** to deploy to
- **Location** which must be a region that supports hosted agents, such as West US 3, East US 2, Sweden Central, or UK South
- **Resource suffix** a 3-character string like `abc` used to generate unique resource names

The first deployment takes approximately 15 to 20 minutes. Most of that time is spent on Bicep provisioning and the container build. When it finishes, you will see output similar to the following:

```
(✓) Done: Resource group: rg-my-agent-dev
(✓) Done: Container Registry: acr<token>
(✓) Done: Foundry: ai-<token>
(✓) Done: Foundry project: ai-<token>/ai-project-<token>
```

And you will see the postprovision hook output showing your agent container starting up.

### Testing in the Portal

Once deployment is complete, open the [Azure AI Foundry portal](https://ai.azure.com), navigate to your project, and you will see your hosted agent listed. Open the Playground, ask it about hotels in Seattle, and you can watch it call your Python tool in the cloud. The agent is running in a container on Azure's infrastructure, executing your `get_available_hotels` function server-side without any external API needed.

## Things to Watch Out For

Building this was not completely smooth. Here are a few things worth knowing about.

### Region Support

Not all Azure regions support hosted agents. If you pick an unsupported region, you will get a cryptic error during capability host creation. The preprovision hook validates this for you, but it is worth paying attention to the region notice it displays.

### Capability Host

Before your agent container can run, the Foundry project needs a capability host, which is infrastructure that Microsoft provisions in the background. It takes a minute or two to create and you have to poll for it. The AI Toolkit extension handles this silently. The `azd` hooks in this project do it explicitly via an ARM REST call.

### RBAC

When the agent runs in the cloud, it authenticates using the project's managed identity rather than your personal credentials. That identity needs the **Azure AI User** role on the project itself. If this is missing you will get a `PermissionDenied` error that does not tell you much. The Bicep handles this automatically, but if you are deploying via the AI Toolkit extension, you will need to assign the role manually in the portal.

### ACR Build on Windows

If you are running `azd up` on Windows, the Azure CLI's `az acr build` command can crash with a character encoding error related to `charmap` and `cp1252`. The postprovision hook works around this with the `--no-logs` flag.

## Redeploying and Tearing Down

If you change your agent code, you can run `azd up` again. It will skip provisioning if nothing changed in the Bicep and rebuild and redeploy the container.

When you are done experimenting, you can clean up everything with the following command:

```bash
azd down --purge
```

The `--purge` flag is important. Without it, the AI Services account sits in a soft-deleted state for 48 hours, which can cause naming conflicts if you redeploy.

## What This Means for Multi-Agent Systems

I started this post by describing the infrastructure overhead of running multiple agents on Container Apps. To make this comparison concrete, consider a travel booking system with three agents: a flight agent, a hotel agent, and an orchestrator that coordinates them.

With Container Apps, you would need 3 Container App definitions at roughly 40 lines of Bicep each, 3 sets of environment variables to keep in sync, internal service discovery configuration, per-agent scaling rules and health probes, Log Analytics queries scoped per container for debugging, and coordinated redeployments when one agent's interface changes. In total that comes to 300 or more lines of infrastructure code, plus ongoing operational overhead.

With Foundry hosted agents, you need 1 Foundry Project which already exists after your first agent, 3 agent images pushed to the same ACR, 3 `create_version` calls, and everything else is shared: the capability host, identity, model deployments, and portal. All three agents are visible and testable in the same Playground. The infrastructure is the same whether you have one agent or three. Adding agents 2 and 3 is just code and a Docker image.

The marginal cost of adding an agent to your system drops to nearly zero. You are not provisioning new infrastructure, you are deploying new code inside infrastructure that already exists. For anyone building multi-agent systems on Azure, this simplifies things significantly.

## Next Steps

Code-based agents give you the full power of Python in your agent's tool chain, including database queries, custom algorithms, internal APIs, and anything else you can write in Python. Foundry gives you a deployment model that scales from one agent to many without scaling your infrastructure complexity. The `azd up` approach puts every resource, every role assignment, and every configuration in code, so you can spin up a dev environment, tear it down, and spin up another without portal drift or manual steps.

If you want to try this yourself, the full source code is available at [github.com/drewelewis/ai-foundry-hosted-agent](https://github.com/drewelewis/ai-foundry-hosted-agent). Clone it, run `azd up`, and you will have a hosted agent running in Foundry in about 20 minutes. Once that is working, try adding a second agent and notice how little changes.

As always, send me over any questions and let me know what you think.
