# Building an AI Production Support Agent with Semantic Kernel

**Author:** Drew Lewis
**Date:** Jul 15, 2025
**Tags:** AI, Semantic Kernel, Agents, Azure OpenAI, ServiceNow, GitHub, Elasticsearch, Production Support

---

In this post I will walk through how I built a conversational AI assistant that handles production support tasks across three different systems: GitHub, Elasticsearch, and ServiceNow. The assistant is a single agent that can browse repositories, search logs, create issues, and manage incidents through natural language. You talk to it, and it figures out which tools to use.

The full code is available at [github.com/drewelewis/ai-prod-support-assistant](https://github.com/drewelewis/ai-prod-support-assistant).

---

## The Problem

Production support engineers spend a lot of time switching between tools. You check logs in Elasticsearch, look at the relevant code in GitHub, create or update an incident in ServiceNow, and then go back to logs to verify a fix. Each of these tools has its own interface, its own query language, and its own context. The cognitive overhead of context-switching between them slows down incident response.

I wanted to build something where an engineer could stay in one conversation and say things like "search the logs for errors in the last hour", "show me the open high priority incidents", or "create an issue in the drewelewis/api-service repo for this bug" and have the assistant handle the rest.

---

## Architecture Overview

The system follows what I have been calling the Workflow Inside Agent pattern. There is a single Semantic Kernel agent with `FunctionChoiceBehavior.Auto()` enabled. This means the LLM itself decides which tools to call, in what order, and with what parameters based on the conversation. There is no external orchestrator, no hardcoded routing, and no workflow graph. The LLM handles all of it.

The architecture has three layers:

1. **Chat layer** — the Semantic Kernel setup, system prompt, and conversation loop
2. **Plugin layer** — `@kernel_function` decorated methods that define the tool interface the LLM can call
3. **Operations layer** — plain Python classes that handle the actual API calls to GitHub, Elasticsearch, and ServiceNow

This separation is the most important design decision in the project, and I will explain why.

---

## The Chat Layer

The core of the system is in `chat_sk.py`. Here is the setup:

```python
from semantic_kernel import Kernel
from semantic_kernel.connectors.ai.open_ai import AzureChatCompletion
from semantic_kernel.connectors.ai.function_choice_behavior import FunctionChoiceBehavior
from semantic_kernel.contents.chat_history import ChatHistory

class SemanticKernelChat:
    def __init__(self):
        self.kernel = Kernel()
        self.chat_history = ChatHistory()
        self.chat_history.add_system_message(SYSTEM_MESSAGE)
        self.setup_ai_service()
        self.setup_plugins()

    def setup_ai_service(self):
        self.chat_service = AzureChatCompletion(
            deployment_name=os.getenv('AZURE_OPENAI_CHAT_DEPLOYMENT_NAME'),
            endpoint=os.getenv('AZURE_OPENAI_ENDPOINT'),
            api_key=os.getenv('AZURE_OPENAI_API_KEY'),
        )
        self.kernel.add_service(self.chat_service)
```

The key line is in the `chat()` method where execution settings are configured:

```python
execution_settings = AzureChatPromptExecutionSettings(
    function_choice_behavior=FunctionChoiceBehavior.Auto(auto_invoke=True)
)
```

`FunctionChoiceBehavior.Auto(auto_invoke=True)` is what makes the agent autonomous. The LLM can look at all registered plugins, decide which functions to call, pass the right parameters, and then use the results to formulate a response. Setting `auto_invoke=True` means Semantic Kernel will automatically execute the functions the LLM selects rather than just returning the function call for you to handle manually.

Plugins are registered in `setup_plugins()`:

```python
def setup_plugins(self):
    self.kernel.add_plugin(GitHubPlugin(), plugin_name="GitHubPlugin")
    self.kernel.add_plugin(ElasticsearchPlugin(), plugin_name="ElasticsearchPlugin")
    self.kernel.add_plugin(ServiceNowPlugin(), plugin_name="ServiceNowPlugin")
```

That is the entire orchestration layer. Three lines of plugin registration and one execution setting. The LLM handles all the routing.

---

## The Plugin Layer

Plugins define the interface between the LLM and your business logic. Each plugin is a class with methods decorated by `@kernel_function`. The function name and description are what the LLM uses to decide whether to call that function, so getting the descriptions right is critical.

Here is a simplified version of the GitHub plugin:

```python
from semantic_kernel.functions import kernel_function
from operations.github_operations import GitHubOperations

github_operations = GitHubOperations()

class GitHubPlugin:
    @kernel_function(
        name="get_repos_by_user",
        description="Get all repositories for a specific GitHub user."
    )
    def get_repos_by_user(self, user_name: str) -> str:
        try:
            repos = github_operations.get_repo_list_by_username(user_name)
            return "\n".join(repos) if repos else "No repositories found."
        except Exception as e:
            return f"Error: {str(e)}"

    @kernel_function(
        name="get_files_by_repo",
        description="Get all files in a GitHub repository."
    )
    def get_files_by_repo(self, repo: str) -> str:
        try:
            files = github_operations.get_file_list_by_repo(repo)
            return "\n".join(files) if files else "No files found."
        except Exception as e:
            return f"Error: {str(e)}"

    @kernel_function(
        name="create_issue",
        description="Create a new issue in a GitHub repository."
    )
    def create_issue(self, repo: str, title: str, body: str) -> str:
        try:
            result = github_operations.create_issue(repo, title, body)
            return result if result else "Failed to create issue."
        except Exception as e:
            return f"Error: {str(e)}"
```

Each method delegates to the operations layer. The plugin itself does not know how to talk to the GitHub API. It just knows how to translate between the LLM and the operations class.

---

## Why the Operations Layer Matters

This is the pattern I want to emphasize because it paid for itself immediately. The operations layer is a set of plain Python classes that handle API calls. `GitHubOperations` uses PyGithub to talk to the GitHub API. `ServiceNowOperations` uses the REST Table API. `ElasticsearchPlugin` wraps Elasticsearch queries.

Here is a portion of the GitHub operations class:

```python
from github import Github

class GitHubOperations:
    def get_repo_list_by_username(self, user_name: str) -> str:
        try:
            g = Github(pat, per_page=100)
            user = g.get_user(user_name)
            repo_list = [repo.full_name for repo in user.get_repos()]
            g.close()
            return repo_list
        except Exception as e:
            print(f"An error occurred: {e}")
            return []
        finally:
            g.close()
```

And here is a portion of the ServiceNow operations class that handles incident queries with paging:

```python
class ServiceNowOperations:
    def __init__(self, table_name: str = "incident"):
        self.base_url = f"https://{SERVICENOW_INSTANCE}/api/now"
        self.case_table = table_name

    def query_incidents(self, query=None, limit=20, offset=0, order_by=None):
        url = f"{self.base_url}/table/incident"
        params = {
            "sysparm_limit": limit,
            "sysparm_offset": offset,
            "sysparm_display_value": "false"
        }
        if query:
            params["sysparm_query"] = query
        if order_by:
            params["sysparm_orderby"] = order_by

        response = requests.get(url, headers=self.headers, auth=self.auth, params=params, timeout=30)
        response.raise_for_status()

        results = response.json().get("result", [])
        return {
            "success": True,
            "count": len(results),
            "has_more": len(results) == limit,
            "incidents": results
        }
```

The reason this separation matters is that the project originally used LangGraph. When I decided to migrate to Semantic Kernel, the operations layer did not change at all. Not a single line. The only things that changed were the plugin interfaces and the chat orchestration. LangGraph tools became Semantic Kernel plugins. The `@tool` decorator became `@kernel_function`. The underlying API integration code stayed exactly the same.

If I ever want to try another framework, or if I need to use these integrations in a non-agent context like a scheduled job or a REST API, the operations classes are ready to go with no refactoring needed.

---

## The ServiceNow Plugin and Incident Lifecycle

The ServiceNow integration is the most involved plugin because it covers the full incident lifecycle. Here is a subset of the functions it exposes:

```python
class ServiceNowPlugin:
    @kernel_function(
        name="create_incident",
        description="Create a new ServiceNow incident for internal IT support."
    )
    def create_incident(self, short_description: str, description: str = "",
                        priority: str = "3", urgency: str = "3", impact: str = "3",
                        caller_id: str = "", assignment_group: str = "",
                        category: str = "") -> str:
        result = servicenow_operations.create_incident(
            short_description=short_description,
            description=description,
            priority=priority,
            urgency=urgency,
            impact=impact
        )
        if result.get("success"):
            return (f"Incident created successfully!\n"
                    f"Incident Number: {result.get('incident_number')}\n"
                    f"Sys ID: {result.get('sys_id')}\n"
                    f"URL: {result.get('url')}")
        return f"Failed to create incident: {result.get('error')}"

    @kernel_function(
        name="query_open_incidents",
        description="Get all open ServiceNow incidents with paging support."
    )
    def query_open_incidents(self, page_number: str = "1", page_size: str = "20") -> str:
        page_num = int(page_number)
        page_sz = int(page_size)
        offset = (page_num - 1) * page_sz
        result = servicenow_operations.query_incidents(
            query="state!=6^state!=7",
            limit=page_sz,
            offset=offset
        )
        # Format results with paging guidance...

    @kernel_function(
        name="resolve_incident",
        description="Resolve a ServiceNow incident."
    )
    def resolve_incident(self, incident_sys_id: str,
                         resolution_notes: str = "") -> str:
        result = servicenow_operations.resolve_incident(
            incident_sys_id=incident_sys_id,
            resolution_notes=resolution_notes if resolution_notes else None
        )
        # ...
```

The plugin also includes `assign_incident`, `close_incident`, `add_incident_comment`, `search_incidents`, and `query_high_priority_incidents`. Each one follows the same pattern: take parameters, delegate to the operations layer, format the result as a string for the LLM to use.

One detail worth noting is paging. ServiceNow returns paginated results, so the plugin accepts `page_number` and `page_size` as strings (because they come from the LLM) and converts them to integers internally. The system prompt tells the LLM about paging defaults and how to request subsequent pages.

---

## The Elasticsearch Plugin and Log Analysis

The Elasticsearch plugin is interesting because of how much work the `@kernel_function` description does. The LLM needs to know the available log fields so it can construct meaningful queries:

```python
class ElasticsearchPlugin:
    @kernel_function(
        name="search_logs",
        description=(
            "Search application logs stored in Elasticsearch. "
            "Available log fields include: levelname, message, host, "
            "timestamp, logger_name, path, func_name, thread_name, "
            "process_id, environment, service_name, correlation_id. "
            "Accepts a JSON string query using KQL syntax."
        )
    )
    def search_logs(self, query: str) -> str:
        # Validate JSON
        json.loads(query)
        results = elastic_operations.search_logs(query)
        # Format and return top 10 results
```

Without those field names in the description, the LLM would have to guess what fields exist or ask the user. By putting the schema directly in the function description, the LLM can generate accurate queries on its own. If a user says "show me all errors from the payment service in the last hour", the LLM knows to filter on `levelname`, `service_name`, and `timestamp` because those fields are listed right in the tool description.

This is one of the most underappreciated aspects of building agent systems. The quality of your tool descriptions directly controls how well the LLM selects and parameterizes its function calls. It is the contract between the LLM's reasoning and your code.

---

## System Prompt Design

The system prompt is the other half of that contract. Here is the structure:

```
You are an AI Production Support Assistant that helps engineers
manage incidents, investigate issues, and coordinate responses
across GitHub, Elasticsearch, and ServiceNow.

Available tools:
- GitHub: Browse repositories, view files, create issues
- Elasticsearch: Search application logs using KQL queries
- ServiceNow: Full incident lifecycle management

Paging:
- ServiceNow queries support paging. Default page size is 20.
- Use page_number='1' for the first page, page_number='2' for the next.

Defaults:
- Default GitHub user: drewelewis
- Default ServiceNow priority: 3 (Moderate)

When investigating an issue:
1. Search relevant logs in Elasticsearch
2. Check related code in GitHub
3. Create or update the ServiceNow incident
4. Summarize findings and next steps

Think step by step before responding.
```

A few things to call out. The prompt tells the LLM about paging defaults because without that guidance the LLM will sometimes forget to paginate or will try to retrieve all records at once. The default values reduce the back-and-forth when the user does not specify them. The step-by-step investigation workflow gives the LLM a template for complex multi-tool queries, but it is guidance, not a rigid requirement. The LLM can still handle simple one-tool requests without going through all four steps.

---

## What a Conversation Looks Like

Here is an example of what the agent does when you ask it to investigate an issue:

**User:** "There are reports of 500 errors in the checkout service. Can you check the logs and create an incident?"

The LLM processes this and autonomously makes two function calls:

1. Calls `search_logs` with a query filtering for `levelname: ERROR` and `service_name: checkout-service`
2. Takes the log results and calls `create_incident` with a short description summarizing the errors, a detailed description including the log entries, and priority 2 since 500 errors affect users

It then responds with a summary of what it found in the logs and the incident number it created.

No code told the agent to do these two calls in this order. The LLM figured it out from the conversation, the system prompt, and the tool descriptions.

---

## Adding a New Integration

One of the things I wanted to validate with this project was how easy it is to extend the agent with new capabilities. Adding ServiceNow as a third integration after GitHub and Elasticsearch required three steps:

1. Create `operations/servicenow_operations.py` with the REST API client
2. Create `plugins/servicenow_plugin.py` with `@kernel_function` decorated methods
3. Add one line to `setup_plugins()`: `self.kernel.add_plugin(ServiceNowPlugin(), plugin_name="ServiceNowPlugin")`

That is it. No changes to the chat loop, no changes to the other plugins, and no changes to the orchestration logic. The LLM immediately starts offering ServiceNow functions because Semantic Kernel exposes all registered plugins to the model.

This is the practical benefit of the Workflow Inside Agent pattern. The agent's capabilities are additive. You add a plugin and the LLM gains new tools without any wiring changes.

---

## Running It

The project includes a Docker Compose setup with PostgreSQL and Adminer for any persistence needs. The main prerequisites are:

- Python 3.12+
- Azure OpenAI deployment (GPT-4o or similar)
- GitHub Personal Access Token
- Elasticsearch instance
- ServiceNow instance (developer instances work fine)

Configuration is handled entirely through environment variables. Copy the `.env.example`, fill in your credentials, and run:

```bash
pip install -r requirements.txt
python chat_sk.py
```

The chat loop supports `/q` to quit and `/clear` to reset the conversation history.

---

## Lessons Learned

A few things I took away from building this.

**Tool descriptions are your most important prompt engineering.** The @kernel_function descriptions are what the LLM reads when deciding which tool to call. If the description is vague, the LLM will pick the wrong tool or pass bad parameters. Be specific about what each function does, what the parameters mean, and what the return value looks like.

**The operations layer is not optional.** Skipping it and putting API calls directly in your plugins couples your agent framework to your integrations. When I migrated from LangGraph to Semantic Kernel, having that separation saved significant rework. It also makes unit testing straightforward since you can test the operations classes independently of the agent framework.

**Paging needs explicit guidance.** LLMs do not naturally understand pagination. If your tools return paginated data, tell the LLM in both the system prompt and the tool description how paging works, what the defaults are, and how to request the next page.

**FunctionChoiceBehavior.Auto works well for broad tool sets.** I was initially concerned that giving the LLM access to 15+ functions across three integrations would confuse it. In practice, GPT-4o handles this reliably as long as the function descriptions are clear and non-overlapping.

---

I will follow this post up by looking at how the same agent could be rebuilt using the Microsoft Agent Framework's `@tool` decorator and `Agent` class, which simplifies the setup further while maintaining the same plugin and operations layer separation.

As always, send me over any questions and let me know what you think.
