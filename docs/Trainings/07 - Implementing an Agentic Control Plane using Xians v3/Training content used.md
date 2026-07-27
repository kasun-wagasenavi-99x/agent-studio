# Implementing an Agentic Control Plane using Xians v3

## Slide 1: Title
**Implementing an Agentic Control Plane using Xians v3**  
Enterprise-grade management for AI agents: visibility, governance, security, and orchestration.

Speaker notes: In this deck, we'll connect the 'what' (control plane concepts) to the 'how' (v3 setup + implementing a simple agent).

---

## Slide 2: What is an Agent Control Plane?
An **agent control plane** is a centralized, enterprise-grade layer that helps you **monitor, govern, secure, and orchestrate** a fleet of AI agents across tenants and workflows.

In Xians, the control plane is implemented by **Xians Server** and sits as a dedicated **microservice between your web server and your agents**. It provides a single point of governance and coordination for your entire agent fleet.  
Source: [Where Does it Fit?](https://xiansaiplatform.github.io/XiansAi.Docs/introduction/where-does-it-fit/)

What you get (the four pillars):

1. **Visibility**
   - Track health, performance, and cost signals across agents and tenants.
   - Correlate technical events (tokens, tool calls) to business outcomes.
2. **Governance**
   - Central policy enforcement with auditability and lifecycle management.
   - Centralized prompt/knowledge management and template rollouts.
3. **Security**
   - Strong multi-tenant isolation and scoping.
   - Encryption at rest for stored conversation messages.
4. **Orchestration**
   - Durable, fault-tolerant workflows for business process automation.
   - Horizontal scalability with workers in private subnets (pull-based).

---

## Slide 3: How to Setup Xians AI Agent Control Plane (v3)
Xians supports two deployment paths:

1. **SaaS Platform** (hosted)
   - Fastest way to start via [agentri.ai](https://agentri.ai)
2. **Community Edition** (self-hosted, Docker-based)
   - Includes: Xians Server, Xians UI, Temporal, Keycloak, and database components
   - Source: [Installation](https://xiansaiplatform.github.io/XiansAi.Docs/getting-started/installation/)

Minimum prerequisites (typical):

- For agent runtime: **.NET 9 SDK**
- For LLM demos: an **OpenAI API key**
- For community edition: **Docker + Docker Compose** and sufficient system resources (minimum 8GB RAM recommended)
  - Source: [Quick Start](https://xiansaiplatform.github.io/XiansAi.Docs/getting-started/quick-start/)

What to expect from the "control plane" components:

1. **Xians Server**
   - Core control plane engine (web APIs + orchestration services)
2. **Xians UI**
   - Management console: view metrics, configure policies, manage lifecycles
3. **Xians Lib**
   - Your agent-side library used to register/communicate with the server
4. **Xians Agent Studio** (optional)
   - Standalone UI for human onboarding and human-in-the-loop collaboration
   - Source: [Where Does it Fit?](https://xiansaiplatform.github.io/XiansAi.Docs/introduction/where-does-it-fit/)

---

## Slide 4: Presentation Topics (Roadmap)
We'll follow the same topic order as the original HTML slides, but expand each topic into a learning path:

1. **What we had previously - v2**
   - The ideas were there (Temporal-based workflows + agent concepts), but the experience was less "control-plane-first" and more framework-coupled.
2. **Why v3 and what's new**
   - v3 is explicitly a **control plane** you can operate at enterprise scale.
   - v3 supports building agents with the framework of your choice, and centralizing governance and observability.
   - Source (framework of your choice): [Xians.ai Documentation (root)](https://xiansaiplatform.github.io/XiansAi.Docs/)
3. **How v3 works**
   - Durable orchestration with Temporal
   - Pull-based worker architecture
   - Context-aware messaging + scoped conversations
4. **Implementing a simple agent with v3**
   - Initialize platform, register agent, define a built-in workflow, handle `OnUserChatMessage`, run workers
   - Source: [Quick Start](https://xiansaiplatform.github.io/XiansAi.Docs/getting-started/quick-start/)
5. **Difference between v2 and v3**
   - Focus on framework integration, SDK design, and centralized governance/observability

---

## Slide 5: v2 Recap (What you typically used it for)
This slide matches the transcript's "previous version" narrative: v2 enabled working agent workflows, but with architectural constraints that made advanced fleet governance harder.

Common v2 characteristics (based on the transcript and typical v2 wiring patterns):

1. Temporal workflow concepts were present
2. Agent logic often routed through an "init conversation" layer where the orchestrator wiring lived
3. Framework/tool orchestration could be tightly coupled to a specific orchestration approach (for example Semantic Kernel in the transcript)
4. Message context handling was more "back and forth" than "single entry point with explicit ownership"

Learning point: v2 was solid for building flows, but v3 improves the "operability" story for managing many agents safely and consistently.

---

## Slide 6: Why v3? What Needed to Improve
v3 focuses on giving you more control and making it easier to manage a growing agent fleet.

In practice, teams usually need:

1. **Framework-agnostic adoption**
   - You should be able to build agents with your existing stack (MAF, LangGraph, Azure AI, etc.) and still get centralized governance.
   - Source: [Xians.ai Documentation (root)](https://xiansaiplatform.github.io/XiansAi.Docs/)
2. **Centralized, consistent observability**
   - Token usage + tool execution + workflow outcomes should be reportable in one place.
   - Source: [Metrics](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/metrics/) and [Logging](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/logging/)
3. **Security and isolation that works at scale**
   - Multi-tenant lifecycle + scoping + encryption at rest.
   - Source: [Multitenancy](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/) and [Encryption](https://xiansaiplatform.github.io/XiansAi.Docs/server/encryption/)
4. **Durable orchestration**
   - Long-running workflows should be fault-tolerant and retryable without losing state.
   - Source: [Where Does it Fit?](https://xiansaiplatform.github.io/XiansAi.Docs/introduction/where-does-it-fit/) and [Temporal Workflows](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/workflows/)

---

## Slide 7: What's New in v3 (Key Concept Shifts)
v3 introduces a set of design choices that make the platform feel like a true control plane.

1. **Agent control plane is the center**
   - Centralized governance, orchestration, and monitoring across tenants.
   - Source: [Where Does it Fit?](https://xiansaiplatform.github.io/XiansAi.Docs/introduction/where-does-it-fit/)
2. **SDK design around explicit ownership (less "guessing")**
   - v3 uses four access patterns so each operation has a clear "owner".
   - Source: [SDK Patterns](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/sdk-patterns/)
3. **Messaging is structured and context-aware**
   - Replying to user messages provides rich metadata (thread, tenant, participant, scope).
   - Source: [Replying to User Messages](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/messaging-replying/)
4. **Metrics and logs are first-class**
   - Token usage and business outcomes can be tracked with automatic context population.
   - Source: [Metrics](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/metrics/) and [Logging](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/logging/)

---

## Slide 8: How v3 Works (End-to-End Mental Model)
Think of v3 as a pipeline:

1. **Your agent instance starts**
   - It registers with Xians and connects to the control plane.
2. **Xians orchestrates the lifecycle**
   - Registration, deployment, activation, and conversation routing happen centrally.
   - Source: [Multitenancy lifecycle](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/)
3. **User messages arrive**
   - Built-in workflows listen for messages and trigger your handlers.
4. **Your handler executes business/agent logic**
   - You call your framework of choice (LLM SDK, MAF, LangChain, etc.).
5. **You return output through the correct messaging method**
   - Use message context (`context.ReplyAsync`, `SendDataAsync`, `SendHandoffAsync`).
   - Source: [Replying to User Messages](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/messaging-replying/)
6. **Control plane tracks metrics and logs**
   - Automatically correlates tenant/workflow/user context.
   - Source: [Metrics](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/metrics/) and [Logging](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/logging/)

---

## Slide 9: Orchestration Core: Temporal + Durable Workflows
Xians is built on Temporal to provide reliable orchestration.

What that means for you:

1. **Fault tolerance**
   - Timeouts and retries are built in.
2. **Long-running stateful processes**
   - Workflows can span minutes, hours, days, or longer.
3. **Horizontal scalability**
   - Add workers; Temporal distributes execution.
4. **Audit trail / history**
   - Every execution is recorded for debugging and compliance.
   - Source: [Where Does it Fit?](https://xiansaiplatform.github.io/XiansAi.Docs/introduction/where-does-it-fit/)

Xians SDK guidance:

- When starting child workflows, use `XiansContext.Workflows` instead of direct Temporal SDK calls to keep scoping and UI discoverability consistent.
  - Source: [Temporal Workflows](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/workflows/)

---

## Slide 10: Governance, Security, and Multi-tenancy
In enterprise deployments, you need strict isolation and clear lifecycle management.

Multitenancy lifecycle in Xians:

1. **Registration** (system admin)
   - Create agents as templates (`IsTemplate=true`) that are reusable across tenants.
2. **Deployment** (tenant admin)
   - Deploy templates into a tenant space.
3. **Activation** (tenant users)
   - Activate an agent workflow with a unique identity and configuration.
   - Source: [Multitenancy](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/)

Security:

- Conversation messages stored in the database are encrypted at rest using AES with dual-key protection.
- Encryption is mandatory and configured via environment variables.
  - Source: [Encryption](https://xiansaiplatform.github.io/XiansAi.Docs/server/encryption/)

---

## Slide 11: Visibility in Practice (Metrics + Logging)
Visibility answers: "What is happening?" and "Why did it happen?"

Metrics:

1. Track LLM token usage and business outcomes
2. Use the same API in message handlers and custom workflows
3. Context is automatically populated (tenant/user/workflow)
   - Source: [Metrics](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/metrics/)

Logging:

1. Workflows use Temporal's `Workflow.Logger`
2. Activities use `ILogger` obtained via `XiansLogger`
3. Logs can be routed to console and/or uploaded to the Xians server
   - Source: [Logging](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/logging/)

---

## Slide 12: Implementing a Simple v3 Agent (High-Level Steps)
This slide is the transcript's "how version three works" followed by "implement a simple agent".

1. Initialize the platform with your server URL and agent certificate (API key)
2. Register the agent
3. Define a built-in conversational workflow
4. Handle `OnUserChatMessage` and send back replies
5. Start the agent and all workflows

All of the above is demonstrated in the official v3 [Quick Start](https://xiansaiplatform.github.io/XiansAi.Docs/getting-started/quick-start/).

---

## Slide 13: Simple Agent Code (What you implement)
Source basis: [Quick Start](https://xiansaiplatform.github.io/XiansAi.Docs/getting-started/quick-start/)

### Program flow (conceptual)

- Build your sub-agent using your chosen agent framework
- In the built-in workflow message handler:
  - call your sub-agent with `context.Message.Text`
  - reply using `context.ReplyAsync`

### Representative skeleton (C#)

```csharp
using DotNetEnv;
using Xians.Lib.Agents.Core;

Env.Load();

var openAiApiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY")
    ?? throw new InvalidOperationException("OPENAI_API_KEY not found in environment variables");
var serverUrl = Environment.GetEnvironmentVariable("XIANS_SERVER_URL")
    ?? throw new InvalidOperationException("XIANS_SERVER_URL not found in environment variables");
var xiansApiKey = Environment.GetEnvironmentVariable("XIANS_API_KEY")
    ?? throw new InvalidOperationException("XIANS_API_KEY not found in environment variables");

var xiansPlatform = await XiansPlatform.InitializeAsync(new()
{
    ServerUrl = serverUrl,
    ApiKey = xiansApiKey
});

var xiansAgent = xiansPlatform.Agents.Register(new()
{
    Name = "My Conversational Agent",
    IsTemplate = false
});

var conversationalWorkflow = xiansAgent.Workflows.DefineBuiltIn(name: "Conversational");

var mafSubAgent = new MafSubAgent(openAiApiKey);

conversationalWorkflow.OnUserChatMessage(async (context) =>
{
    var response = await mafSubAgent.RunAsync(context.Message.Text);
    await context.ReplyAsync(response);
});

await xiansAgent.RunAllAsync();
```

---

## Slide 14: Framework-agnostic integration (How v3 avoids coupling)
One of the biggest practical shifts in v3 is that you can build your "AI logic" using different frameworks while Xians provides the governance/orchestration wrapper.

Why it matters:

1. Your runtime remains flexible
2. You still get:
   - consistent messaging
   - consistent scoping for tenant/user/workflow
   - centralized metrics + logs

This matches the quick-start guidance: "You can use any framework that supports .NET Core to create your agent."  
Source: [Quick Start](https://xiansaiplatform.github.io/XiansAi.Docs/getting-started/quick-start/)

---

## Slide 15: Using v3 SDK Access Patterns (Explicit Ownership)
v3's SDK uses four access patterns so the "right API" is obvious and correct.

Access patterns:

1. **UserMessageContext**
   - message-specific operations in message handlers
2. **CurrentAgent**
   - agent-level data (knowledge, documents, etc.)
3. **CurrentWorkflow**
   - workflow-level operations (workflow identity, schedules, etc.)
4. **XiansContext**
   - cross-cutting orchestration (messaging, sub-workflows, discovery)
   - Source: [SDK Patterns](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/sdk-patterns/)

This design reduces "mystery wiring" where an orchestrator is hidden inside a special conversation layer.

---

## Slide 16: Difference between v2 and v3 (Practical Comparison)
The transcript highlights pain points in v2; this slide turns them into an actionable comparison.

| Aspect | v2 (as experienced in the transcript) | v3 |
|---|---|---|
| Framework integration | Orchestration/wiring could be coupled to a specific approach (e.g., Semantic Kernel) | Framework-agnostic: build with frameworks you already use; Xians provides control-plane governance/orchestration |
| Agent operations model | "Init conversation" routing with tighter coupling to orchestrators | Explicit SDK ownership via access patterns (`UserMessageContext`, `CurrentAgent`, `CurrentWorkflow`, `XiansContext`) |
| Centralized context | More back-and-forth handling of message context | Context is structured (tenant/user/workflow + threads/scopes) and consistently available in the right handler |
| Observability | Present, but less "control plane first" | Metrics and logging are central to fleet management |

Sources for v3 aspects:

- Framework choice & control plane positioning: [Xians.ai Documentation (root)](https://xiansaiplatform.github.io/XiansAi.Docs/)
- SDK access patterns: [SDK Patterns](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/sdk-patterns/)
- Messaging context: [Replying to User Messages](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/messaging-replying/)
- Metrics: [Metrics](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/metrics/)
- Logging: [Logging](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/logging/)

---

## Slide 17: Recap (What to Remember)
If you remember nothing else:

1. Xians is an **Agent Control Plane**: governance, orchestration, and monitoring.
2. v3 improves operator experience with explicit SDK ownership and better fleet-scale visibility.
3. Build your agent logic with your preferred framework; use Xians to run it safely and observably.

---

## Slide 18: Thank You
Questions?

Helpful links:

- Xians documentation: https://xiansaiplatform.github.io/XiansAi.Docs/
- GitHub organization: https://github.com/XiansAiPlatform

---

## Sources (for further reading)

V2 background:

- [Why Agentic Platforms (Xians PublicDocs)](https://xiansaiplatform.github.io/XiansAi.PublicDocs/0-architecture/1-why-xians-platform/)

V3 documentation:

- [Where Does it Fit?](https://xiansaiplatform.github.io/XiansAi.Docs/introduction/where-does-it-fit/)
- [Installation](https://xiansaiplatform.github.io/XiansAi.Docs/getting-started/installation/)
- [Quick Start](https://xiansaiplatform.github.io/XiansAi.Docs/getting-started/quick-start/)
- [SDK Patterns](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/sdk-patterns/)
- [Metrics](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/metrics/)
- [Logging](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/logging/)
- [Multitenancy](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/)
- [Encryption](https://xiansaiplatform.github.io/XiansAi.Docs/server/encryption/)
- [Replying to User Messages](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/messaging-replying/)
- [Temporal Workflows](https://xiansaiplatform.github.io/XiansAi.Docs/concepts/workflows/)
- [Scaling](https://xiansaiplatform.github.io/XiansAi.Docs/server/scaling/)

