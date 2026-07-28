# 08 - Platform 3 - Multitenancy

> Consolidated training documentation generated from the `Trainings/08 - Platform 3 - Multitenancy` folder.

## Source Files

- Article - Platform 3 - Multitenancy.docx
- Training Content Used.pdf
- Transcript.docx

---

## Article - Platform 3 - Multitenancy

# Multitenancy in Platform 3: Beyond Just a Tenant ID
As agent-based systems evolve, one architectural principle becomes critical for scalability and enterprise adoption: multitenancy. While the term is widely used, it is often misunderstood as simply adding a tenantId column to a database. In reality, true multitenancy is far more foundational; it shapes how platforms handle isolation, reuse, customization, and lifecycle management.

This article explores how multitenancy is implemented in Xians Platform 3, specifically across agents, workflows, and knowledge systems, and why it matters for building scalable, production-grade AI systems.

## The Core Idea: One Platform, Many Isolated Worlds
At its essence, multitenancy is an architecture where a single platform serves multiple organizations (tenants) while ensuring strict separation across:

- Data – Each tenant’s data remains isolated
- Configuration – Behavior can be customized per tenant
- Access Control – Permissions are scoped per tenant
- Operations – Each tenant operates independently

A useful analogy is an apartment building:

- The building = the platform
- Shared utilities (elevators, security) = shared infrastructure
- Apartments = tenants
- Interior customization = tenant-specific configuration

Just like residents cannot access each other’s apartments, tenants in a system must remain fully isolated, even while sharing the same underlying infrastructure.

## The Xians Model: Three Roles, Three Phases
Xians structures multitenancy through a clear lifecycle and ownership model, built around three roles:

- System Admin → Publishes reusable agent templates
- Tenant Admin → Deploys and configures agents within a tenant
- Tenant User → Activates and runs workflows

This maps to a three-phase lifecycle:

### 1. Registration (System Scope)
The System Admin registers an agent as a template (IsTemplate = true).

This acts as a reusable blueprint available across all tenants.

### 2. Deployment (Tenant Scope)
The Tenant Admin deploys the template into their tenant:

- Applies tenant-specific configurations
- Adapts routing and behavior
- Creates a tenant-scoped version of knowledge

Importantly, deployment does not start execution.

### 3. Activation (Runtime)
Tenant Users activate workflows:

- Each activation creates a unique workflow instance
- Configurations (schedule, credentials, rules) are applied
- Multiple independent executions can run simultaneously

This separation ensures clear ownership, governance, and flexibility.

## Isolation by Design: Not by Convention
A key strength of the platform is that tenant isolation is enforced at multiple layers, not left to developers.

### 1. Workflow Identity
Every workflow follows a structured format:

\{tenantId\}:\{AgentName\}:\{FlowName\}:\{IdPostfix\}

It is important to distinguish between two related concepts:

- WorkflowType = \{AgentName\}:\{FlowName\} — a 2-part identifier with no tenant; used for routing and registration
- WorkflowId = \{tenantId\}:\{AgentName\}:\{FlowName\}:\{IdPostfix\} — the full 4-part identifier that carries tenant identity

Tenant isolation validation specifically checks that the WorkflowId starts with the correct tenantId. A WorkflowType alone carries no tenant identity and cannot be used for isolation checks.

This ensures:

- Every execution is tied to a tenant
- Misrouted workflows are automatically rejected

### 2. Task Queue Partitioning
Workloads are separated at the infrastructure level:

- Tenant-specific queues prevent cross-tenant execution
- No task from one tenant can land in another tenant’s worker

### 3. Inbound Validation
Before any logic executes:

- Tenant identity is extracted and validated
- Invalid or mismatched requests are rejected

Together, these layers make cross-tenant contamination virtually impossible.

## Knowledge Scoping: Shared Foundations, Custom Intelligence
Multitenancy extends beyond execution into knowledge management:

- System-scoped knowledge → Shared baseline (e.g., prompts, logic)
- Tenant-scoped knowledge → Customized per tenant after deployment

This enables a powerful pattern:

- Start with a common intelligence layer
- Allow tenants to adapt it to their context

The result is reuse without rigidity.

## Workflow Design: Built-In vs Custom
Xians supports two types of workflows:

### Built-in Workflows
- Triggered by events (e.g., webhooks)
- No activation parameters required
- Ideal for reactive systems

### Custom Workflows
- Activated manually or via schedules
- Accept tenant-specific inputs (rules, APIs, timing)
- Ideal for business processes
- Custom workflows have an additional flag — Activable — which controls whether the workflow is user-activable from the portal or API:
	- Activable = true — Exposed to tenant users/admins for manual activation with parameters
	- Activable = false — Internal workflow; programmatically triggered, not exposed for user activation

Each activation runs independently, enabling parallel, tenant-specific operations at scale.

## Why This Matters
This architecture delivers several critical advantages:

### Reusability
Build once, deploy across tenants via templates.

### Isolation
Strict boundaries enforced at identity, execution, and validation layers.

### Flexibility
Tenants customize behavior without affecting others.

### Governance
Clear separation of responsibilities across roles.

### Scalability
Multiple tenants and workflows run concurrently without interference.

## From Concept to Practice
A simple example - a __News Reader Agent, __demonstrates this in action:

- Registered as a template with shared knowledge
- Deployed into a tenant with localized configuration
- Activated multiple times with different parameters (e.g., country, interval, topic)

Each activation runs independently, with its own identity and lifecycle.

## Final Takeaways
- Multitenancy is not a database design choice—it’s a system-wide architecture
- Xians achieves this through a 3-phase lifecycle and 3-role model
- Isolation is enforced at workflow, infrastructure, and validation layers
- Knowledge and workflows are both reusable and customizable
- A single agent can power many independent tenant-specific executions

---

## Training Content Used

Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	1
Multitenancy-
Xians Platform 3
Agents, knowledge, workflows

-- 1 of 29 --

Contents
1. Multitenancy: core idea & system design components
2. Xians Multitenancy Model: roles & lifecycle
3. Phase 1–3: Registration → Deployment → Activation
4. SDK internals: IDs, queues, validation, knowledge scoping
5. Quick demo
6. Q&A
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	2

-- 2 of 29 --

It is not just "adding a tenantId column."
Multitenancy: The Core Idea
Multitenancy is an architecture where a single platform serves multiple tenant
organizations while preserving strong separation of:
Concern 	What it means
Data
Configuration
Access control
Operations
Each tenant's data is isolated
Per-tenant settings and behavior
Scoped administration per tenant
Independent lifecycle per tenant
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	3

-- 3 of 29 --

Technical Analogies
Xians
Analogy
GitHub
Containers
Template 	Deploy 	Activate
Run with own
settings
Running Pods (with
config)
Workflow
activation
Fork / create from
template
Kubernetes
Deployment
Template repo
Docker image
Agent template
( IsTemplate=true ) Deploy to tenant
Xians combines reuse, isolation, and flexibility through a clear lifecycle.
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	4

-- 4 of 29 --

Core Components (System Design)
Area 	What it covers
Tenant management
Authentication & authorization
Data management
Scalability & performance
Security & compliance
Customization
Operations
Provisioning, isolation, tenant metadata
Identity and access per tenant Isolation,
protection, lifecycle
Fair sharing, load distribution
Monitoring, policy, audit
Per-tenant configuration & extensions
Monitoring, automation, admin surfaces
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	5

-- 5 of 29 --

Xians Multitenancy Model
Three phases, three roles:
System Admin
Tenant Admin
Tenant User
Register template (IsTemplate = true) → 	Platform
Tenant space	Deploy template to tenant
Activate workflow (+ identity, config) →
→
Running instance(s)
→
→
→
Platform 3 — Xians Multitenancy
Role
System administrator
( SysAdmin )
Tenant administrator
( TenantAdmin )
Tenant user (
Responsibility
Publishes agent
templates
Deploys & configures
agents
Activates workflow
instances
Platform question
What templates exist for
everyone?
What is available in our
tenant?
Which workflow is running,
with which config?	TenantUser ) 7

-- 6 of 29 --

Xians Multitenancy Model
Three phases, three roles:
System Admin
Tenant Admin
Tenant User
Register template (IsTemplate = true) → 	Platform
Tenant space	Deploy template to tenant
Activate workflow (+ identity, config) →
→
Running instance(s)
→
→
→
Platform 3 — Xians Multitenancy
7
Diagram: [Multitenancy lifecycle]
(https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/)

-- 7 of 29 --

Phase 1 — Registration (System-Scoped Template)
Who: System administrator (typically via agent code on startup)
tenants.
→ the agent becomes a reusable template deployable across	IsTemplate = true
var agent = xiansPlatform.Agents.Register(new XiansAgentRegistration
{
Name 	= "LeadDiscoveryAgent",
Description = "Discovers leads from a company",
});
Version
Author
IsTemplate = true
= "1.0.0",
= "YourOrg",
// template available to all tenants
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	8

-- 8 of 29 --

Phase 2 — Deployment (Tenant)
Who: Tenant administrator
How: Portal UI or deployment API
What happens:
The agent becomes available and configurable in the tenant
Tenant-specific routing and configuration is applied
Knowledge baseline may be copied to a tenant-scoped copy
Activation remains user-driven — deployment does not start any workflow.
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	9

-- 9 of 29 --

Phase 3 — Activation (Workflow Instance)
Who: Tenant users (or admins)
What: Activate a workflow with a unique identity and configuration:
Important: One deployed agent → many activations per tenant (different schedules,
regions, credentials).
{
"workflowType": "LeadDiscoveryAgent:ScheduledSync",
"idPostfix": "client-abc-daily",
"inputs": { "schedule": "0 9 * * *", "region": "US" }
}
POST /api/v1/admin/tenants/{tenantId}/workflows/activate
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	10

-- 10 of 29 --

SDK Internals: Workflow Identifier Format
The server standardizes a 4-part workflow ID structure:
Example:
(server-side):
Validates the ID starts with the correct
Extracts WorkflowType (
Throws on malformed IDs
) and
WorkflowIdentifier
{tenantId}:{AgentName}:{FlowName}:{IdPostfix}
tenantId
AgentName:FlowName 	AgentName
default:LeadDiscoveryAgent:Scheduled Sync:ebbb57bd-8428-458f-9618
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	11

-- 11 of 29 --

SDK Internals: Task-Queue Partitioning
Tenant isolation is enforced via Temporal task queue naming:
Scope
System-scoped
Tenant-scoped
HITL tasks
Task queue format
WorkflowType (shared worker pool)
{TenantId}:{WorkflowType} (partitioned per tenant)
hitl_task:{TenantId}:{WorkflowType}
This means messages and work items for one tenant never land in another tenant's
queue.
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	12

-- 12 of 29 --

SDK Internals: Inbound Tenant Validation
When messages arrive, the runtime validates tenant identity before executing any
handler:
1. Extract tenantId from incoming workflowId
2. Validate via MessageValidator → TenantContext.ValidateTenantIsolation(...)
3. Reject if validation fails — handler does not execute
Webhooks also enforce this: POST /api/user/webhooks/{workflow}/{methodName}?
tenantId={tenantId}&apikey={apikey}
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	13

-- 13 of 29 --

SDK Internals: Knowledge Scoping
Knowledge APIs are tenant-aware at both client and request layers:
model carries 	and
Uploading system-scoped (template) knowledge:
flag
reads 	from
injects HTTP header:
After deploy, the platform can create a tenant-scoped copy the tenant admin can customize.
KnowledgeCollection
ServerKnowledgeProvider
WorkflowConstants.Headers.TenantId
tenantId
Knowledge 	TenantId
await agent.Knowledge.UploadEmbeddedResourceAsync(
resourcePath: "knowledge/system-prompt.md",
knowledgeName: "system-prompt",
knowledgeType: "markdown");
SystemScoped
XiansContext.TenantId
Platform 3 — Xians Multitenancy
14

-- 14 of 29 --

Workflow Types
Built-in 	Custom
Typical input
Triggered by
Examples
None from user at activation
External event / webhook
Parameters at activation
Manual activation or schedule
Webhook handler, conversationScheduled jobs, integrations
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	15

-- 15 of 29 --

Built-in Workflow (Webhook Example)
var w = agent.Workflows.DefineBuiltIn(name: "Integrator");
w.OnWebhook(async (context) =>
{ Console.WriteLine($"Webhook received: {context.Webhook.Name}");
context.Respond(new { status = "ok" });
});
await agent.RunAllAsync();
workflowId
Event arrives → the registered handler executes.
No activation parameters needed — the tenant routes events via
webhook URL.
in the
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	16

-- 16 of 29 --

Custom Workflow (Activable Example)
var orderWorkflow = agent.Workflows.DefineCustom<OrderExtractionWorkflow>(
new WorkflowOptions { Activable = true });
Users (or admins) activate custom workflows with tenant-specific parameters:
Schedules (e.g., cron expressions)
Credentials and API keys
Business rules and filters
Each activation gets its own workflowId and runs independently within the tenant.
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	17

-- 17 of 29 --

Benefits Summary
Benefit 	How Xians delivers it
Reusability
Isolation
Flexibility
Governance
Scalability
One template, many tenants
Tenant boundaries enforced by IDs, queues & validation
Multiple independent workflow activations per tenant
Clear responsibilities: SysAdmin → TenantAdmin → TenantUser
Central template updates; tenant instances run independently
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	18

-- 18 of 29 --

Quick Demo
Project: Xians.Examples/NewsReaderAgent
1. IsTemplate = true registration (publishing the template)
2. Embedded knowledge upload (system-scoped baseline)
3. Built-in webhook + activable custom workflow + 	RunAllAsync
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	19

-- 19 of 29 --

Key Takeaways
# 	Takeaway
Multitenancy = isolation + reuse + flexibility — not just a tenantId column
2
3
Xians uses a 3-phase lifecycle: Register → Deploy → Activate
Three roles own each phase: SysAdmin → TenantAdmin → TenantUser
Isolation is enforced at 3 layers: Workflow ID format, Task queues, Inbound
validation
Knowledge can be system-scoped (baseline) or tenant-scoped (customized)
One deployed agent → many independent workflow activations per tenant
4
5
6
1

-- 20 of 29 --

Q&A — Quick Check Point
React with the emoji for your answer!

-- 21 of 29 --

Q1: What should be system-scoped vs tenant-scoped knowledge?
A)
B)
C)
D)
System-scoped = agent logic baseline; Tenant-scoped = tenant customizations
System-scoped = billing data; Tenant-scoped = workflow code
Both should always be system-scoped for consistency
It doesn't matter — knowledge is shared automatically

-- 22 of 29 --

Answer: 	A — System-scoped knowledge is the baseline (e.g., system
prompts) published with the template. After deployment, tenants get their own
copy they can customize without affecting others.

-- 23 of 29 --

Q3: Which workflows should be built-in vs custom?
A) 	Built-in = event/webhook triggered, no activation params needed; Custom =
user-activated with config
B)
C)
D)
Built-in = all workflows; Custom = only scheduled jobs
Custom = everything; built-in workflows are deprecated
It depends only on the programming language used

-- 24 of 29 --

Answer: 	A — Built-in workflows react to external events automatically.
Custom (Activable) workflows are started intentionally with tenant-specific
parameters like schedules and credentials.

-- 25 of 29 --

Q4: How does tenant isolation hold when agents communicate across
workflows?
A)
B)
C)
It doesn't — cross-agent calls bypass tenant checks
Developers must manually add tenantId checks in every call
The workflowId carries the tenantId — the platform validates it at every inbound
message
D) 	Cross-workflow communication is not supported

-- 26 of 29 --

Answer: 	C — The 4-part workflowId (tenantId:Agent:Flow:Id) is validated
at every inbound message boundary. Even cross-agent signals go through
WorkflowIdentifier validation, so tenant isolation holds automatically.

-- 27 of 29 --

References
Multitenancy — Xians.ai Docs Multi-Tenancy
Architecture — GeeksforGeeks
Demo: Xians.Examples/MultitenancyRunningExample
Platform 3 — Xians Multitenancy
https://xiansaiplatform.github.io/XiansAi.Docs/concepts/multitenancy/ 	21

-- 28 of 29 --

Thank you

-- 29 of 29 --

---

## Transcript

__Agentri Training (Physical session)-20260327\_093152-Meeting Recording__

March 27, 2026, 4:01AM

30m 50s

__  
Claudia Dias __started transcription

__  
Vieronicka Kanesamoorthy   __0:03  
Good evening everyone. Thank you for joining today and the topic I'm going to discuss in today's session is multi-tenancy on Axion's platform 3, specifically on how agents knowledge and workflows are organized across tenants.  
And if if in any case you have questions, or if you feel that I missed anything, please feel free to interrupt and add your insights so.  
This shows the road map of what is going to be covered in the session. Like first we'll start with the the core concept of multi tenancy, what it is and why it matters and then with the examples following with the how XCN specific.  
Models multi tenancy with the specific roles and three phased life cycle and then we'll look into the technical internals of how SDK supports this multi tenancy and then.  
We'll have a quick demo and I'll wrap up with the two or three MCQ questions. So let's see. So multi tenancy is not something new concept for us. So everyone of us had heard that concept and.  
Most of us have worked on it, so but let me frame on an example like think of a building apartment building so.  
It can be considered as A1 infrastructure. So there are there are the elevators, security services, electricity services and those can be considered as shared structures and we have families living independently in the buildings. They have their own.  
Flats and on front door keys and their own interior decorations customized by themselves and their own rules like to decide how for how long the TV should be switched on and all.  
So based on this concept, I think multi tenancy concept also mapped with these. So the definition comes as the IT is an architecture where a single platform serves multiple tenant organization.  
While preserving some main domains, like each tenant's data should be isolated and per tenant settings and behavior should be correctly configured and should be scoped administration.  
Per tenant should be controlled for access and they should have independent life cycle for per tenant. So if we map the example we talked with the multi tenancy concept so building can be considered as a platform and.  
Family families living there can be considered as tenants. So since they are allowed to customize their interior decorations, this can be mapped with the per tenant configurations and the shared services like elevator security services, those can be considered as.  
As a shared platform services in the much tenancy concept and most importantly family A cannot share the spaces and private resources from family B since they are space and everything are.  
Isolated and also they have their specific billing as per their usage. So based on the discussion so far, it is clear for us that just adding a tenant ID column as primary key for each tenants does not mean.  
That it is a multi tenancy. So multi tenancy actually covers most of the areas of the system.  
So yeah, here as I said earlier, as engineers and product builders, we are familiar with this concept. So if you take GitHub as example and one person creates template repo and the other team member folks who creates from the template that can be.  
Considered as deploying and that forked the the report created from the template can be run with their own environment variables and their personal settings. So this is considered as activating.  
The second example is like cloud service and also Exience also mapped mapped with this mental model. This is not the exact internal infrastructure development. This is these examples are just to convey the mental model ID.  
How Exience also following right before going deeply into the how Exience specifically models multi tenancy. I'll go through the seven core components.  
Of multi tenancy system design so that this can be considered as a checklist for validating XCM. So here tenant management in the sense.  
How tenants are provisions and identified and how they are isolated and then authentication and authorizations can be said like making sure every request actions and.  
Scope to the right tenant and right role. So data management can be the datas of each tenant should be isolated, protected and for each data they should have a different lifecycle, scalability and performance in the sense.  
We should enable fair resource sharing. So we should not allow one tenant to starve another tenant while using a shared resource and security and compliance is obvious one and customization like we discussed earlier per tenant configurations and if.  
Anything extension needed, those should be made available and operation should be monitored. Dashboards and automations and admin services should be considered under operation. So with this checkpoint.  
As we go through the rest of the slides, you will see how these concepts are addressed in each of concepts are addressed by Xians platform 3, so.  
If we start with how specifically Xience model implemented for multi tenancy. So everything in Xience multi tenancy revolves around 3 phases and three roles. So in the top level we have system administrator.  
Comes tenant administrator at last tenant user. So system administrator's special responsibility is to publish a agent and make it available as a system scoped one so that others it's kind of a blueprint one. So tenant administrator.  
Um finds that template and deploys and configures uh that agent relevant to.  
Their current tenant and tenant user special responsibilities to activate the workflow instance of the of the agent which is available inside the specific tenant.  
So.  
So in the documentation.  
Sorry, in the documentation there is a sorry lifecycle diagram shared. So here the important main role actors are system admin, tenant admin and tenant user. So a system admin can register an agent.  
And make it available as system scoped one like across all tenants. It is available as a template and tenant admin comes and browse the available agent templates and deploys it to the current template here.  
So and then the tenant user of the current template sees the available deployed agents and activates workflow for that. So one workflow instance can be.  
Made available as running and then at the same time several workflows can be workflow instances can be activated by the user. It is kind of one to many relationship like with the one deployed agent there are several workflow instances can be activated.  
Now if we go deeply into the each phases of life cycle like registration, deployment and then activation. So registration is done by the system administrator. So here in the code that you can see in the screen is template is the flag which.  
Specifically says that this agent is a template one which is available to all tenants and also it has the other metadata like name, description, version and author of the agent. So it becomes a blueprint like reusable across tenants.  
And so the phase two is deployment. It is done by the tenant administrator. It can be done using the portal UI or deployment through API. So once the tenant becomes.  
Deployed it is available and configurable within the tenant so that tenant specific routing and configuration can be done because the agent now knows the tenant context which it belongs. Based on this only the knowledge baseline also can be copied from the template and.  
Made available in the tenant scoped copy. So we'll discuss this knowledge concept in brief in the in detail in upcoming slides. So here still the activation part is remaining user driven, so deployment doesn't mean like.  
That the agent is activated. So now here comes the phase three. It is activation done by the tenant users.  
So when whenever an agent is activated, it has a separate workflow, unique workflow ID. It can be activated with a workflow type and then ID post week of the.  
Relevant workflow instance. As I said earlier, one deployed agent can have many activations per tenant.  
Right. So those are the three main phases of a agent multi tenancy lifecycle, registration, deployment and then activation. Now let's see how this.  
SDK supports this multi tenancy. So first play is through workflow identifier format. So first it's for every workflow. As I said earlier we have a standard unique workflow ID which follows a standard naming.  
Pattern as shown in the screen, it is first comes tenant ID, then agent name, then floor name and then ID postfix. With the example shown here we can identify that it belongs to the default tenant ID and the agent name is lead discovery agent.  
A flow name, respective flow name is scheduled sync and ID postfix given by the user is listed here. On the server side, the workflow identify a class does three things. First it validates.  
That the ID starts with correct tenant ID and then it extracts the. If it's correct then it extracts the workflow type and agent name and then if it's not matching it will be considered as malformed IDs. So with this it's clear that.  
Every piece of work messages or every actions carries the tenant ID information, so it is not possible to accidentally process one workflow.  
In the wrong tenant O each workflow ID is isolated with this concept with this layer.  
And the second layer of isolation is task or partitioning are temporals, so task queue partitioning. So temporal uses task queues to route works to the right workers.  
When it is system scoped, the task queue format is like only considering workflow type. If it is tenant scope workflow, it considers tenant ID workflow type to make it as partitioned per tenant so.  
Human in the loop tasks in the sense it comes as the task queue format comes with the task HITL task and tag and tenant ID and workflow type. So here also it it is confirmed that one work item.  
For one tenant never will land on another tenant's queue worker queue. So if it is a system scope 1A shared workflow shared work, it will be assigned to the correct queue. If it is tenant scope, it only assigned to the.  
Uh, respective tenants worker queue.  
And then here comes when a actually when a message or event arrives, what happens? So before any agent coding starts running, the platform first performs the inbound validation.  
Like it extracts the tenant ID from the incoming workflow ID. So workflow ID is unique to every workflow instance and it's validate via message validator which calls tenant context tenant isolation.  
And if it is not from the correct tenant, it will be the validation considered as failed and this applies to webhook also if you look at the URL of the webhook, the tenant ID and API key parameters.  
Are considered as both required, so there is no way to call a webhook without proving you're belonging to the correct tenant. So I think it's clear like with the three layers like first one is.  
ID workflow identifier formatting for tenant isolation and then task queue partitioning and then inbound tenant validation. With these three layers we can say together that they make.  
Cross tenant contaminations essentially impossible.  
And here comes the knowledge scoping in SDK. So first the knowledge collection reads tenants ID from exchange context and then it pass to the server knowledge provider and then it injects that tenant ID to the.  
To every HTTP header request and also the knowledge already has the model carries the tenant ID and system scoped flat code. So after deploying if you consider the if the system admin deploys an agent as a.  
Agent as available as template then that with the knowledge also it will be copied to the deployment in the specific tenant. So with that on on on top of the shared baseline knowledge the tenant is.  
Tenant is free to the tenant user or tenant is free to customize the knowledge based on their current requirements. That is the idea of this one.  
So, so far we were discussing about we came across this workflow terminology also. So when when designing workflow of an agent, we can have two types like built in and custom.  
Like if it's a built-in one, it is it responses to the external events and or web hook and there it is. There's no need to have a input parameters if it's a built-in workflow and then if it's a custom one.  
It triggered by manual activation of schedules and the user can give input parameters when user activating the workflow. So if we see the built in workflow concept, first it it the code looks simple. First we define and register.  
The the in workflow with web hook and then we run it. So this code made simpler because the isolation parts and most are covered in the SDK platform. So when an event arrives the registered handler executes.  
No activation parameters needed and then the tenant routes even we have workflow ID in the webhook URL.  
And if you see the custom flow it is.  
Executed with activable as true. So when activating the user can give tenant specific parameters like schedules or credential and API keys or business rules and filters. These types of parameters can be given as.  
Given when activating. So as we discussed earlier, each activation gets its own workflow ID with the correct format, standard format and runs independently within the.  
Bin it.  
So.  
These are the listed benefits like reusability since the template acts as a blueprint and then isolation for each tenant is there flexibility governance like clear responsibilities defined here.  
And then scalability without affecting the operations of the current tenants. So with the checkpoint checkpoint like 7 core components I listed, they also can be considered as benefits if they are implemented properly.  
8.  
So.  
I will walk you through a quick demo.  
So here I have worked on a news reader agent like so this is the program file which has the entry point like registration and definitions of workflows. For this news reader agent I have registered a supervisor workflow integrator workflow.  
Workflow and a feed monitor workflow which displays a headlines in a user defined periodic time interval and supervisor workflow is defined to be built in one integrator workflow also built in and feed monitor.  
We'll close a custom one and.  
So this news sorry feed monitor workflow has the workflow logic for periodic execution of the headlines as per the tenants as per the user entered parameters like.  
Uh, in time interval and all and then new switch activities as the logic for fetching news from the internally external API and returns heading safely from the workflow. And this is the knowledge base. We are the agent references the.  
Specific knowledge so when I'm deploying.  
Right, so since I have uh.  
Register the.  
Agent with this template as true. So now the this template as true. Now the deployed sorry registered agent will appear in the template section, not under the deployed one. So here in the template section my current tenant is default.  
So if I change the tenant also the templates will be available. So my current tenant is default and if I'm deploying it.  
This will be made available only for the deployed, sorry only for the selected default tenant. So since I said earlier supervisor workflow is written to be a built in one, so it doesn't need any parameters to be given workflow identity for now I'm giving us.  
This.  
Please bear with me.  
Excellence examples.  
And the news reader agent.  
So I think I can go with the previously activated workflows. I will test with the feed monitor workflow like I'm giving input parameters as Sri Lanka, one minute interval and focus topic is going to be climate.  
Oh, this looker is running.  
Sorry about this. So the demo I plan to show that for each agent we can have different workflow types and for each activation.  
You will be able to see with a different unique identifier.  
Maybe the API is not working?

__  
Kasun Gunathilaka   __27:45  
And uh, don't worry about that we got the ID.

__  
Vieronicka Kanesamoorthy   __27:48  
OK. Thank you. And then.  
So the key takeaways are going to be multi-tenancy is not just a tenant ID column, it has the isolation, reuse and flexibility which covers all system wise areas and then exchange uses a three-phase lifecycle like register, deploy and activate.  
And also three roles are defined to own each phase like system admin, tenant admin and tenant user. Isolation is enforced at three layers in SDK, workflow ID format, task queues and inbound validation.  
So knowledge can be system scoped or tenant scoped. One deployed agent can have many independent workflow activations per tenant. So some quick questions like what should get tenant scoped was tenant scoped knowledge.  
Like it's like the system scope is the agent logic baseline knowledge. Tenant scope uses the tenant customizations. Next question which workflow should be built in was custom.  
Correct answer is built in. So built in is equal to event to trigger trigger, no activation parameter needed. Customer custom workflows is equal to use activator with configurations. How does tenant isolation hold when agents communicate across?  
Work close.  
The workflow ID carries the tenant ID. The platform validates it at every inbound message. So that's how tenant isolation hold it during age communication across workflows. These are my references, the multi-tenant documentations of CNCI.  
Thank you for listening patiently.  
Any questions?  
So I hope the concept is clear.  
Then if it's if there's no any more questions, then Claudia over to you.

__  
Claudia Dias   __30:24  
Sudim, are there any questions or?  
OK.  
Um, seems not. Then probably we can wrap up the call. Thank you, Veronica, for the session.

__  
Vieronicka Kanesamoorthy   __30:41  
Thank you. See you all. Bye.

__  
Harshana Batagalla   __30:43  
Thank you, Arunika.

__  
Claudia Dias   __30:43  
Thank you. Bye.

__  
Sameer Basil   __30:44  
Thank you, Veronica.

__  
Harshana Batagalla   __30:46  
Fixation.

__  
Claudia Dias __stopped transcription

---
