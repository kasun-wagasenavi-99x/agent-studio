# 07 - Implementing an Agentic Control Plane using Xians v3

> Consolidated training documentation generated from the `Trainings/07 - Implementing an Agentic Control Plane using Xians v3` folder.

## Source Files

- Article - Implementing an Agentic Control Plane using Xians v3.docx
- Training content used.md
- Transcript.docx

---

## Article - Implementing an Agentic Control Plane using Xians v3

# Implementing an Agentic Control Plane with Xians v3
### From Framework-Coupled Agents to Scalable, Governed AI Systems
As organizations move from experimenting with AI agents to operationalizing them at scale, a new challenge emerges: how do you manage, govern, and orchestrate a growing fleet of agents across systems, teams, and tenants?

This is where the concept of an agentic control plane becomes critical.

## The Shift: From Building Agents to Managing Them
An agent control plane is not just another layer - it is the central nervous system of your agent ecosystem. It provides a unified interface to:

- Monitor performance and token usage
- Enforce governance and security policies
- Orchestrate workflows across agents
- Manage lifecycle and deployments across tenants

In earlier implementations (v2), these capabilities existed, but they were fragmented and tightly coupled to specific frameworks and orchestration patterns.

What teams really needed was not just the ability to build agents, but to operate them reliably on scale.

## Why Xians v3 Changes the Game
Xians v3 represents a fundamental shift: it is designed as a true agentic control plane, not just an agent framework.

### 1. Framework-Agnostic by Design
One of the biggest limitations in previous versions was tight coupling, especially to specific orchestrators like Semantic Kernel.

With v3:

- You can build agents using any framework (e.g., MAF, LangChain)
- The control plane integrates and manages them centrally
- No need to rewrite logic to fit platform constraints

This decoupling is a major unlock, it separates:

Agent intelligence (your framework) from agent governance (the control plane)

### 2. Fine-Grained Control Through Context
v3 introduces structured SDK access patterns, giving developers precise control over where and how data is accessed:

- UserMessageContext → message-level data (tenant, user, thread)
- CurrentAgent → agent-level data (knowledge, configuration)
- CurrentWorkflow → workflow-level operations (scheduling, execution)
- XiansContext → cross-agent orchestration

This eliminates the “hidden orchestration” problem seen in v2, where logic was buried inside conversational flows.

The result: clear ownership, better debugging, and more flexible design.

### 3. Built for Observability and Governance
In v3, observability is no longer an afterthought:

- Track LLM token usage, performance, and metrics per interaction
- Correlate technical signals to business outcomes
- Centralize logs and monitoring across all agents

This enables teams to move from:

“What did the agent say?” → “How is the agent performing and why?”

## A Simpler, More Powerful Programming Model
Despite the added power, the developer experience is actually simpler.

A typical flow in v3 looks like:

1. Initialize the platform
2. Register your agent
3. Define a conversational workflow
4. Handle incoming messages
5. Call your agent logic and return a response

Instead of complex, tightly coupled workflows, everything is handled in a clean entry point like:

- OnUserChatMessage becomes the core interaction handler
- You directly invoke your agent (MAF, LangChain, etc.)
- Return responses via context

This reduces boilerplate and gives developers full control over execution flow.

## From Deterministic Workflows to Flexible Orchestration
v2 relied heavily on:

- Deterministic workflows (Temporal-based)
- Non-deterministic flows via “init conversation”

In v3, this evolves into:

- Built-in workflows → conversational, non-deterministic behavior
- Custom workflows → structured, deterministic processes

This separation provides flexibility without sacrificing control.

## True Multi-Agent Orchestration
One of the most powerful capabilities in v3 is its ability to orchestrate across agents:

- Trigger workflows from other workflows
- Enable agent-to-agent communication
- Integrate with external microservices

All of this is handled through the control plane using centralized orchestration APIs, rather than manual wiring.

This turns your system into:

A coordinated ecosystem of agents - not isolated bots

## Real-World Flexibility: Polyglot Agent Development
Another major advancement is language and framework flexibility:

- C\# agents using MAF
- Python agents using LangChain
- Future support for LangGraph, CrewAI, and more

Even across languages, the architecture remains consistent:

- Same control plane
- Same context model
- Same observability

This enables organizations to standardize operations without restricting innovation.

## Rethinking the Agent Lifecycle
Xians v3 also introduces a clearer lifecycle model:

1. Template (system-level)
2. Deployment (tenant-level)
3. Activation (runtime instance)

Activated agents are not just database entries—they become live workflow instances, with full lifecycle control and observability.

This is a subtle but powerful shift: Agents are no longer static configurations—they are living systems.

## The Bigger Picture
Xians v3 signals a broader evolution in AI systems:

- From single agents → agent ecosystems
- From building → operating
- From experimentation → enterprise-scale governance

The control plane becomes the foundation that enables:

- Safe scaling
- Cross-team collaboration
- Reliable automation

## Final Thought
If v2 was about proving that agent workflows work, v3 is about making them production-ready at scale.

The real innovation is not just in building smarter agents, but in creating the infrastructure to manage them intelligently.

---

## Training content used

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

---

## Transcript

__Agentri Training (Physical session)-20260320\_093441-Meeting Recording__

March 20, 2026, 4:04AM

1h 1m 14s

__  
Claudia Dias __started transcription

__  
Kavish Nanayakkara   __0:29  
Um.  
OK, so to start off, the topic I'm going to discuss today is implementing an agentic control plane using CN's version 3. So to begin it, we need to know what an agentic.  
Uh agent control plane is right. So it's a a layer that we use to uh monitor control a centralized place where we can monitor control and uh like have a matrix like uh.  
LLM token usages, performance logs and do many things on top of an agent so it behaves as a control plane for managing agents. So under considering these.  
Things like visibility, governance, security and orchestration. So CNS initially was not an was not. It was slightly not a fully agentic control plane because.  
It was also a framework that we can use to implement agents, but now it can be considered as a full agency control plane.  
Going ahead like to like as prerequisites like to start working with the version three as we all have worked with the version two, we need to have these components set up the community edition.  
And also we can have the CNC Agents Studio also introduced. So this would actually CNC Agent Studio would be a place where we can see how agent control plane works than the CNC one. So these.  
Things are needed in order to set up the agent control plane.  
And today I'll be discussing these five areas under my topic. So what we had previously and which was version two of CN's and why we needed a version three and what's new in it and then.  
How version three works and then implementing a simple agent with version three and also differences between the version two and the version 3, comparing them and how we can even switch to.  
Version 3 from version two. So from here onwards I'll be using the documentations that CN's provide as it has a good context. So to go go ahead.  
So we had the previous version right which is CN's version two. So CN's version two we we had we needed to have these components and then we have we had this setting like to set up agents. We just created a CN dotnet application.  
And then we registered the agent to the server through the server URL and the API keys and everything. And then we have this deterministic and on deterministic concepts bound with it. So like conversational flows, then adding capabilities.  
And so you see that these these conversational flows and everything was tightly bound with the temporal workflows. So within the workflow itself it had init conversation and these init conversations were part of the library itself.  
And we didn't have much control and on the other hand, the unique conversation, the orchestrator, the LLM orchestrator, the tool orchestrator used here was tightly coupled to the init conversation where it was semantic kernel.  
So in that case we couldn't switch between different agentic development frameworks. So this was one of the drawbacks in the version 2 and and we can we were able to implement the business processes like workflows.  
Likewise, but they were well very solid and we see that it's so couple to tempo and so these were few of the things that we had in version two and when it comes to messages we had.  
Message like these message types and we didn't have a proper context where we can get the user, user message and attach to user message having all these tenant IDs and everything attributes centralized to a user message or to the context of the participant or the see entire CNS.  
Context or to the agent. We didn't have several different context context where we can access these parameters along so in version 2. So it was back and forth communication.  
Through the init conversation which was routing to the semantic kernel and the other things like webhooks, these were there. So when when we move on to the our new Lib which is version 3.  
Version 3 differs more from the version 2 because it has this ability of being framework agnostic, meaning that we can have multiple frameworks, we can build agents with different frameworks and then we can incorporate them.  
Have them within the within integrated within with into the CN's platform and then we can actually monitor these agents, whereas in version 2 if we had to do that we will have to use our library.  
Or if some agent was introduced using line chain, we we will have to turn the logic into the CN's way of doing it. But now we don't need to do that. So that's one of the differences. I would say that major differences we have in version two and version 3.  
And another thing what I experienced was the simplicity. Everything is so simple that we can actually do almost pretty much anything like we can access any attribute easily that through the tenant like the things in the tenant context in the message level.  
And each and everything. So that's also another enhancement in the version 3. So then why we have the version three was the reason for that so.  
Where we needed more control on agents and also being able such that the such that any agent build using any framework can be introduced and CN scan.  
Have control of all those agents. So then comes how version three works so.  
So here, so I'll go to the getting started. So let's move on to the agent. So here we have several concepts in when it comes to version 3.  
Compared to version 2, so one is the SDK patterns we see. OK, so till here this point everything works pretty similar, like from server UI to server everything was same as the version 2.  
That supports all the services like all the knowledge, document DBS and scheduling. Everything uses the same APIs, but what differs is the SDK that we have, so the lip version.  
So here there is this SDK access pattern that is being defined. So I said that we have more fine grained control and we have more access well in a much more organized manner than the version to it's through these access patterns. So we have.  
Have this user message context where we can get the tenant IDs and participant IDs and everything related to that user message. So whatever the message that comes from the front end to the Lib library, we can access those parameters through the user message context.  
And then we have the current agent context where from whatever they are in the agent level could be accessed through this context and so as the current workflow and next the CN's context which means the entire CN's platform to which we are going to register our agent so we can access.  
Because the attributes there through the CN's context like knowledge, while previously it was not having such an organized way and because of that there were certain complexities so.  
I'll just go through how how these these were like how these parameters are like access. Like for an example if I had to get the user ID and thread ID, I can easily call the context and this context is going to be the user message context.  
So before going here to give a slide idea.  
In in the version three I said it's framework agnostic, meaning that we can actually build agents using any framework out the agentic framework. So in this case Microsoft Agent framework is used to build a agent.  
So this agent uses MAF and it creates a async where the agent is given with the instruction and when a message comes it returns with the response. So and this is a MAF agent and now we can.  
You like integrate this map agent into the platform. So how we would be doing that would be.  
We set up the CNC server URL and CNC API key as we do in version two, getting the agent from the agent settings, getting the CNC API key and also the servers.  
URL and then we set the open API key for math.  
And then we configure that map agent into the.  
CN's platform. So to begin with we have the CN's platform and then we initialize it with this URL and the API CN's API key and then we can register our agent so we can give a.  
Agent name we can set whether it is going to be a template or not, meaning that if I set this as false, it's going to be like directly deployed to that tenant and not present as a template in a global level.  
Or system scope setting it through would make this agent whatever I'm registering would be available as a system scope agent. So other than that we can also set other attributes like descriptions.  
And even knowledge, list of knowledge workflows, so many things and even version. So to this we can register the agent giving the name and everything and then in when it comes to.  
The current version 3, right? Previously we had this deterministic and nondeterministic flows, right? So the deterministic flows, they were just like temporal workflows and nondeterministic workflows were powered by this init conversation.  
Where whatever the message come would be first processed within the init conversation and then that's how the init conversation runs within the work temporal work. So in in what the difference in version three is that we have this defined built in.  
Type of workflows and custom workflows. The built-in workflows act as that conversational workflows mimicking the non deterministic behavior and then the custom workflows would be mimicking the deterministic workflows that we had in version 2.  
So for now I'll just go ahead with this. So we define a built in workflow. This built in workflow is going to be the workflow that we use to converse. So usually in the current agent control plane we name this as we can have any name.  
Name to this conversational agent, but for it to be acting as a supervisor level agent where we will always turn to do conversations, we name it as Supervisor Workflow.  
So I'll show it as well. So for now this would be named as conversational and then we we set the open AI API key to the map agent. So which was this powered by GPT for omni and then.  
We use that map agent within the on user chat message. So for this conversational workflow we have several methods defined and one of those is the on user chat message, meaning that any when an.  
Chat. When a chat message hit the server, the server would be routing it to the proper specific agent and the Lib within the Lib this is handled inside the on user chat message.  
So when it happens from temporal we get this context. So the context here is this the user message context I discussed previously. So this this context has everything related to the message.  
The tenant ID, participant ID and everything and then we use the message dot text easily. So I I said that we have more control which meaning that we can actually use this context inside here to do anything like we can actually read the text and even without having a conversational.  
Workflow like this, we can have it as we want and pass it to several agents and get the response if we want. So we just pass this text message to the map agent, run async where it returns the response and then we reply to the context back with the response.  
So it's very simple, no need to write separate workflows that has any conversation or semantic kernel hardly bound to it. Whereas here we can use any of these agent framework to introduce to develop the agent and then.  
Use within the on user call within the on user user chat message to invoke it. So this is pretty much a simple implementation of the current version 3 library so.  
Going ahead like to obtain the like I'll more on to that as well like in here visualizing with custom workflows. So I before I I just talked with like talked about building work workflows which were.  
Mimicking the non deterministic workflows we had in the version 2 and when it comes to the version three, I also said we have custom workflows. So this is how we can define a custom workflow. So in here we.  
Again a conversational workflow but defined in a custom way. So we create this. We have this my agent, the agent class that we defined previously and that conversational workflow and then we.  
Get the tenant ID from the through the certificate and then we set up and upload. We can also upload the workflow definition.  
So being the conversational workflow definition could be uploaded, but in version 2 this upload happens. The workflop definitions and flow definition uploads happens with through the Lib and we didn't have much control of it so.  
And then we write that my agent workflow that we define here as as we did in like like previously in version 2 as a normal temporal sort of workflow.  
So we have the workflow decorator defined and the workflow run. Within that we run the implement the logic. So that's basically how the for the visualization then we can actually visualize. So without this.  
The visualization won't work. So this was how the version 3 implements an agent into the agent control plane and going ahead.  
So I hope you guys had a idea about what this user message context was. So through the user message context we can actually access anything like user message, like message, text content and different things related to the message.  
And then I'll when moving ahead I'll speak about what CN's context is. So in here like on user chat message. So to that conversational workflow we can actually pass the context and we can get the user ID, thread ID, all these things that are coming with the message.  
So the beauty of this is that now for an example we know that people or like the tenants that have this agent would not be the tenant that the certificate we use. So for an example we might be building an agent on default tenant and using the.  
Certificate or the API key should from the default end, but this can be a system scope agent that we are going to deploy and then publish and then would be deployed in many other tenants as well and many other users would be interacting with this agent.  
So by having a user message context, we can actually get the participant ID, thread ID, even the tenant ID related to that message. So if tenant B user is conversing with that agent, we can get the related information of that tenant B.  
And then we can proceed the so on and here in the previous version within version two within the init conversation inside init conversation we are getting the.  
Chat history and we didn't have much control of it. But in this through the context we can actually get the chat history easily and we can do anything with that with this chat history as we want. If we want, we can. If it is lengthy, we can.  
Truncate it, do pre process it, do anything. But in the previous Lib we didn't have that controller and so on. Then we can pass it like we can have A to a sort of conversations within the.  
On user chat message itself and yes so this is how the the power of user message context comes into play. Then the current agent context so so in in here for an example the knowledge of an.  
Agent is bound to that agent, right? I mean, different agents have different knowledges, so the current agent is within the CN's context. The current agent and the current workflow both sits within the CN's context and.  
Through current agent we can get the knowledge and several attributes that are attached to the agent level. Like for an example the search like the query we can get it through the knowledge searching it.  
And then we can use that somewhere when we are doing several things. So even we can store documents into that current agent and then we can use it as.  
Needed. So the same goes with the current workflow. We have for an example schedules. So if we are to introduce like scheduling, self scheduling, different sort of scheduling mechanisms we can easily.  
Use the current workflow context and then if a schedule is not there we can actually create a schedule to that workflow and then we can start it and also we can get the workflow ID task queue. These things can be accessed to that specific.  
We workflow through these attributes easily and here comes the SO CN's context. So where we can perform the cross cutting operations across tenants across different scopes so.  
For an example, here the CN's context provides the workflows and we can start a workflow directly through the CN's context. So another workflow could be started easily through the CN's context, but previously it needed temporal signaling and different stuff.  
To wire it up within another workflow and we had to face several issues with when working with activities and so that complexity is hidden here and the proactiveness of it like we can send messages proactively to that specific.  
Workflow we had and can trigger A to A communication and even discover agents. So this is the power of what version three of CN's.  
Agent control plane brings that actually behaves as a agent control plane and so I'll so we discussed why version three and what's new in it and how version three works.  
So the uh the pay version three works is that uh.  
Like we have this like for an example like let's say I'm building a agent with version three and we have this architecture like where we can have our web server the.  
The UI supporting it and then we can have it as a microservice, the CN server and also other agents and even other microservices related to that specific client would be running in different servers and our agent can see 10.  
Have the like connect with the other agent microservice and also even plug into other microservices as well through this control plane easily as it has more control.  
So um.  
So these are the things that how the version three and how it works like like centralized governance and orchestration like lifecycle management like these these things. So these things are they are.  
Previous last well like knowledge management, even the lifecycle hooks and everything but not in a more fine fine grain control manner as in the version 3. So then we have our CN agent studio which actually behaves as a.  
Agent control plane where we can actually have agents, agent templates from the agent templates. We can deploy agents to a tenant and we can also have agent instances to that specific tenant that from that agent store.  
And then naming these agent instances. So previously in version two we didn't have that sort of a pattern where we we only had a database level pattern where we.  
We have a template and from the template we we bring it to the deployment for an example.  
OK, so previously we had these templates and these templates lies in the system scope. So if I move across different like different tenants, we can observe these templates across all the.  
Tenants and deploying A agent would be deploying that specific agent to the given tenant. So these these deployments are actually.  
Database level. So we deploying here would be creating a a database entry for this specific agent to that specific tenant, whereas template would hold the agent to the a system scope across all.  
The tenants and what's new in the Agent Studio is that we actually can activate this and this would be available in runs and in the concept in Agent Studio is that by activating an agent so actual store would be the agents store would be this deployed.  
Agents to that tenant. So these these agents are actually database level and by activating it we actually create a temporal workflow instance and then each of these agents that get activated which are also running here are temporal workflow instances. So these.  
These instances, uh.  
So these instances that are that would be running here would be not in the database level but but in temporal work as workflow instances and in Agent Studio whatever the agents that we name and have would be considered as a temporal.  
Workflows rather uh they being in the database level. So it's something new in this uh uh the current uh agent control plane and the and when we use CN's agent studio which means that uh the.  
The agent is really available and we can actually handle its lifecycle as we have a real living agent as a instance. So then we.  
Have this the layered architecture that we have in the control plane. So the control plane is there where we can communicate back and forth with different agents and they can communicate to different tools and.  
So on and another cool thing is that in the previous setup like previous V2 version two, we to introduce tools we need to have capabilities.  
But in here actually we don't need to have separate capabilities, just like whatever the framework we use, we can introduce the tools associated into that framework. For an example, if I use Langchain, I can use Langchain tools.  
Not CN so this CN's wrapped capability sort of tools that we had previously in the version 2. If I'm using the MAF sub agent, I can actually use the this MAF way of introducing a tools.  
So these tools would be bound to the MAF Orchestrator directly and the MAF sub agent only would be called within the on usage at async method. So this gives more control and fall fall backs and like.  
Going back and forth, even not moving the entire logic to the CNS platform, making this CNS platform compatible and easy to integrate with any of those frameworks so.  
This is an example where the tool integration is being done. So we write a map agent tool class with the the tools described and then associating tools with.  
The agent so we can associate those tools to the map sub agent like this as AI functions. So we plug those tools that we build here and then we can actually.  
Execute instance of this map agent in the within the conversational workflow. So this is a another cool way of doing things in.  
Uh, version 3.  
So.  
So so here we can see now the running instances. So this these running instances in Agent Studio would be available as real agent agents that are being deployed to the platform working agents so.  
Now I'll show another thing that currently I'm working on and also would be cool ahead. So we are also introducing a Python version of the same C library, making it framework agnostic across other languages.  
Languages as well like and many other frameworks like preview AI, Langchain, Langraph and all those. So I'll just show how the how we have implemented agents using the Python.  
Library as well, so.  
Uh, give me a SEC.  
Can guys, uh, my laptop seems big stock?  
So it the Python Lib also covers the same architecture and the pattern as the C\# Lib and what's different in that a way of doing it in Pythonic is that.  
There are several things when it comes to C\#, like for an example we can have the knowledge embedded within the DLL that we are going to like have it inside a know anything but in Python scenario we don't.  
Have such DLLS so knowledge would be sitting within the specific directory itself if it is local knowledge. So other than that everything would like the Python library would be mirroring each and everything as the C\# library so.  
Um Dima.  
I'll just drop from the call and get.  
That to the call.

__  
Isanka Patabandige   __38:48  
You seem to be a bit lagging, Kavish.

__  
Claudia Dias   __40:49  
Uh, team seems like Kavish's laptop is stuck. He said. Uh, to give him 5 minutes.

__  
Kavish Nanayakkara   __40:59  
OK.  
Team, sorry for the trouble. Laptop good stuff.  
So I'll share this screen. Um.  
So hope you all can see my screen. Um.  
So as I discussed like now we have idea for how the C\# library works like the V3 version. So it's very simple it the Lib of implemented using Python also exposed the same methods and mirrors the same.  
Way of doing things as we did it in AC sharp so but the way we do things in Python is bit different. So in here we I'm going to build a I have build a web search agent.  
So for this I use the lang chain. So previously in C\# we saw that we used the the map to implement the agent. So whereas here my web search agent is using lang chain.  
So to go into the agent I'll just show like so here here are the tools that I have introduced to the web search agent and the web web search agent.  
Use a doc doc go search to do the search in the web and also it can take the a custom function is written to get the current date time and the build tools are returning both of these.  
Search a search tool and the current date time tool uh from the function so um.  
How the web search agent is set up is that I said the instructions so as we so in the version 3C sharp library to get the knowledge. Actually the knowledge is set into a directory.  
So here is the system knowledge or system prompt for the web search agent and we can plug the knowledge and also upload the knowledge. I'll show how the uploading happens so we can.  
Get the knowledge once it is uploaded or it will be directing it like loading it from the local DB so local direct. So this is how the knowledge is loaded and then we set the knowledge to the agent. So in langchain we can have different chat clients like chat open.  
AI that generative for Gemini likewise different LLM provider for different LLM providers. We can have chat plans to which the model name is set which is I'm using GPT for O and the temperature and the so on the other attributes.  
And then I create a react reacting and acting sort of agent which is a a built in agent that the blank chain provides. So to that I pass the LLM and the tool set that.  
I am building here.  
And then the system prompt to that I obtained from here. So calling gate or create a agent I can create this specific agent using language so then.  
Within the run async what happens is that it get the context and then from the context it gets the text. So this context passed to the run async of the langchain agent is that is the user message context of CN's.  
So the context I mentioned. So from that context I can get the text of that message and then I can do the processing on top of that message. So I said the system instruction create a agent.  
And then I invoke that agent to that I set the user message as the user text and then I can get the results out of it just running it. So and also another cool thing is that we can also have matrix.  
So LLM matrix to the in the as well. So the above are how the LLM matrix was introduced. So here this function is used to extract the tokens out of the so usage metadata and response.  
On the response metadata in the response of the language response, I capture the token usage and other attributes as matrix and the count and then within the report LM matrix I can actually set this matrix so.  
For the context, which is the agent user like the CNC agent context. So I can actually set the matrix for that specific model. I can say the tokens and for the prompt completion and all these things, whatever the things I calculated in here.  
So likewise we can set matrix also for each of these messages that we send and we can report like report these matrices and we can fetch these matrices and display it in the UI as well.  
So this is a a simple line chain web agent, web search agent that also have have the CN's methods and CN's APIs integrated.  
So how we are going to use this Langian web search agent integrated into the agent control plane is that we define the CN's platform, initialize it with the CN's options set in the URL and API keys as previous.  
And then to that CNC agent, I'm going to register the CNC agent as web search agent with description and setting it as a template through agent and.  
So this is how we can add the knowledge files. So in the previous like in the C\# Lib also we add the knowledge files through by defining it as a list. So for an example I have this knowledge directory in that I have this empty file.  
And then I give what what this is knowledge about and what type it is and this information about the knowledge files and then I can actually.  
Each of for each of these I have written this for loop one to upload this knowledge on start. So this by doing this I can upload all the knowledge files in my local environment into the CN's agent control plane and where then I can manage it in that control plane.  
So I can have multiple files here and then uh each each of them would be read and would be uploaded the.  
Likewise so then and this Lib also supports MD files, text files, Jason and YAML files and and also then we define the conversational workflow as we had it in the CN's.  
A version three of way of doing in C\# library defining a built in workflow and here I name it as a supervisor workflow so that the agents to for you to like.  
Point to an agent in a conversational agent in the agent studio. You will need to have this name in the conversational workflow. So when we have let's say a web search agent, this web search agent might have many.  
The conversational agents as well and in such a scenario in order to point to that the specific conversation agent we'll need a like a tag like this naming it as a supervisor workflow so that always the conversation.  
Would be routed to this specific agent then.  
We can like we use this hand chat method to bring the context into it and within that we have this like this search sub agent that I created the instance of that web search agent to that.  
I pass the on user chat message context so the user chat message context and then I await for the reply and all. So I pass this entire handler into the on user message.  
Chat. So in AC sharp we show it like we do it in a sort of a Lambda function where within the on user chat message we write the entire.  
Block of code with into the function. But here we can define the function separately and then pass it here so we can actually do it in the Lambda way of as well in Python. But this seems clean and yeah.  
It behaves the same way as in the C\# library. So this is how a Python like agent was created using line chain and use the agent control plane to manage that agent and also converse with that agent.  
So unlikely I won't be able to show that working agent due to my laptop being stuck. So so I'll finish the.  
My presentation.  
I'm here, so this is a walkthrough of how V3 works and how V3 implements a agent control plane in seance.  
And thank you.  
I so um.  
Any questions from your?

__  
Diyanada Gunawardena   __57:06  
Garish.

__  
Kavish Nanayakkara   __57:10  
Uh, yes.

  
__Diyanada Gunawardena   __57:12  
Yeah, uh, it's it's barely related to this. Uh, so, so if you can uh.  
If you're able to a little bit describe, explain to us how the version 3 the web books are work. It's a it's a it's a I mean basics things.  
Uh, web books and the integrations. Uh, how it's work. It's really nice.

__  
Kavish Nanayakkara   __57:48  
So the web hooks are also attached to the context, so if I can show it, give me a second.  
Um.  
Hi.

__  
Diyanada Gunawardena   __1:00:02  
Mhm.  
Looks like we did.  
OK.

  
__Claudia Dias   __1:00:48  
I think his laptop has got turned off. Tim, do we have any more questions? So I think it'll take a while for him to sort it out. Yeah.

  
__Diyanada Gunawardena   __1:01:02  
I will. I will contact the.  
Yeah, yeah.

__  
Claudia Dias   __1:01:07  
OK. OK. Thank you, team.

__  
Uditha Bandara   __1:01:10  
Thank you.

__  
Claudia Dias   __1:01:10  
OK. Bye.

__  
Claudia Dias __stopped transcription

---
