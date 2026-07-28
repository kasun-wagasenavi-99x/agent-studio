# 16 - Platform 3 - Web SDK

> Consolidated training documentation generated from the `Trainings/16 - Platform 3 - Web SDK` folder.

## Source Files

- Article - Platform 3 - Web SDK.docx
- Training Content Used.pdf
- Transcript.docx

---

## Article - Platform 3 - Web SDK

# Mastering the XiansAI Web SDK: Managing Agents Through APIs
As organizations increasingly automate business processes using AI agents, managing those agents efficiently becomes just as important as building them. The XiansAI Web SDK provides a comprehensive set of APIs that expose the same capabilities available through the platform UI, enabling developers and administrators to automate agent management, monitoring, integrations, and operational workflows programmatically.

This article explores the core concepts and capabilities of the XiansAI Web SDK, including multi-tenant management, agent lifecycle operations, messaging, knowledge management, integrations, and monitoring.

## Understanding the Multi-Tenant Architecture
At the heart of the XiansAI platform is a multi-tenant architecture. Each customer is assigned to a dedicated tenant, ensuring clear separation of data, configurations, and operations.

Every API transaction operates within a tenant context, providing secure isolation between customers. This architecture allows administrators to create, manage, and scale agent deployments while maintaining strict data boundaries across tenants.

The platform's agent lifecycle revolves around three key components:

- __Templates__ – Reusable blueprints that define agent configurations.
- __Deployments__ – Instances of templates allocated to specific tenants.
- __Activations__ – Runtime instances that execute live workflows and tasks.

This lifecycle forms the foundation of agent management within the XiansAI ecosystem.

## Securing API Access
The Web SDK exposes administrative functionality through secured APIs protected using JSON Web Tokens (JWT).

All requests require an authorization header in the following format:

Authorization: Bearer <token>  

Access tokens are tied to tenant contexts, ensuring that requests remain within their authorized boundaries. Invalid, expired, or cross-tenant requests are rejected through standard authorization controls.

API access begins by generating an API key within tenant settings. This key is then used to authenticate requests and obtain the required bearer token for API interactions.

## Discovering APIs with Swagger
To simplify development, XiansAI provides integrated Swagger documentation.

The Swagger interface offers:

- Interactive endpoint exploration
- Request and response testing
- Authentication support through bearer tokens
- OpenAPI specifications that can be imported directly into tools such as Postman

This provides developers with a convenient way to understand available APIs and accelerate implementation.

## Managing Templates, Deployments, and Activations
One of the most powerful capabilities of the Web SDK is the ability to manage the complete agent lifecycle.

### Templates

Templates serve as reusable blueprints for agent configurations. Administrators can browse, create, update, and manage templates through API endpoints instead of relying solely on the platform UI.

The global template catalog provides centralized governance over agent specifications and supports deployment directly into target tenant environments.

### Deployments

Deployments represent agent configurations assigned to a tenant.

Through deployment APIs, administrators can:

- List deployments
- Retrieve deployment details
- Update deployment configurations
- Modify attached prompts
- Delete deployments

The training session demonstrated how deployment metadata, such as descriptions, can be modified using PATCH operations without requiring UI access.

### Activations

Deployments become operational only after activation.

Activations represent running instances of an agent and define the workflows executed within that agent. A single deployment can be activated multiple times using different activation names, allowing organizations to create multiple operational environments from the same template.

Using activation APIs, administrators can:

- Create activations
- Retrieve activation details
- Update activations
- Delete activations

Together, templates, deployments, and activations provide a complete lifecycle model for agent management.

## Ownership Management
The Web SDK also supports ownership management.

Administrators can inspect ownership information and transfer control of agents through dedicated endpoints. This mirrors the ownership-sharing functionality available in the platform UI while enabling automation through APIs.

## Logging and Observability
Monitoring agent activity is critical in production environments.

The platform provides centralized logging capabilities through administrative logging endpoints.

These APIs support:

- Tenant-wide log retrieval
- Filtering by agent name
- Filtering by activation name
- Workflow-based filtering
- Log-level filtering
- Date-range filtering
- Pagination controls

### Log Streaming

In addition to traditional log retrieval, XiansAI provides log streaming endpoints.

The difference is significant:

- Standard log endpoints return existing records immediately.
- Log stream endpoints maintain a connection for a configurable period and return new log entries generated during that time window.

This makes stream endpoints particularly useful for live monitoring dashboards and operational troubleshooting.

## Real-Time Messaging and Conversation Management
The messaging subsystem enables administrators to interact directly with active agents.

Available capabilities include:

### Sending Messages

Messages can be injected into active workflows through dedicated messaging APIs.

### Listening to Conversations

Administrators can establish monitoring streams to observe ongoing interactions and runtime behavior.

### Topic Management

The SDK provides endpoints to:

- Browse conversation topics
- Retrieve topic-specific history
- Access message history
- Filter chat-specific interactions

### Message Cleanup

Messages and topics can also be deleted to clear runtime caches or remove unnecessary conversation data without affecting the running agent instance.

This messaging infrastructure enables real-time interaction and operational control across active workflows.

## Secret Management
Managing sensitive credentials securely is a critical operational requirement.

The platform includes a secure secret vault that allows administrators to:

- Create secrets
- List secrets
- Update secrets
- Delete secrets

Secret values remain encrypted and are not exposed through standard retrieval operations.

The secret management system is designed to centralize API keys, credentials, and integration settings while supporting hierarchical resolution across tenant, agent, user, and activation contexts.

## Knowledge Management
The XiansAI knowledge management system enables administrators to manage contextual information that agents use during execution.

The platform supports three knowledge scopes:

### System Scope

Global knowledge shared across the entire platform.

### Tenant Scope

Knowledge isolated to a specific tenant.

### Activation Scope

Knowledge associated with a specific activation or environment.

The SDK allows administrators to:

- Create knowledge entries
- Retrieve knowledge entries
- Update knowledge content
- Create new versions
- Delete knowledge versions
- Override knowledge across scopes

Versioning follows an append-only model, ensuring historical versions remain available for auditing and rollback purposes.

This hierarchical structure allows organizations to combine global standards with tenant-specific and environment-specific customizations.

## Integration Management
XiansAI supports a growing integration ecosystem, including platforms such as Slack and Microsoft Teams.

Using the Web SDK, administrators can:

- List integrations
- Configure integrations
- Enable integrations
- Disable integrations
- Test integrations
- Generate webhook configurations

This allows integration management to be automated alongside agent lifecycle operations.

## Monitoring and Operational Health
For operational monitoring, the platform exposes dedicated health and telemetry endpoints.

### Heartbeat Monitoring

Heartbeat endpoints provide visibility into system health and execution status by evaluating key platform dependencies.

### Data APIs

Data endpoints enable administrators to query operational data using time-based filters and pagination controls.

These capabilities support production monitoring, diagnostics, and data lifecycle management activities.

## Error Handling and API Standards
The Web SDK follows standard REST conventions and returns predictable HTTP responses, including:

- 200 OK
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 500 Internal Server Error

These standardized responses simplify client-side implementation and error handling while ensuring consistency across the platform.

## Conclusion
The XiansAI Web SDK extends the full power of the platform beyond the UI, enabling developers and administrators to automate every aspect of agent management. From template governance and activation management to messaging, secret storage, knowledge management, integrations, and monitoring, the SDK provides a comprehensive administrative interface for operating AI agents at scale.

By exposing the platform's core capabilities through secure, well-structured APIs, XiansAI empowers teams to build automated operational workflows while maintaining the governance, security, and observability required for enterprise deployments.

---

## Training Content Used

XiansAI API Overview
Core Administration & Multi-Tenant Agent
Management Architecture

-- 1 of 15 --

Structural Overview
Overview: The XiansAI Control Plane API (v1) serves as the administrative backbone of
the platform, managing multi-tenant AI agents, system data pipelines, third-party
application integrations, and hierarchical knowledge bases.
● Multi-Tenant Architecture: Secure data segregation using a mandatory {tenantId}
context path parameter across all administrative routing.
● The Core Lifecycle Pipeline:
○ Templates: Reusable system-wide blueprints for agent configurations.
○ Deployments: Instantiated agent profiles securely allocated to specific tenants.
○ Activations: Dynamic operational runtime instances executing live production tasks.

-- 2 of 15 --

API Security & Authentication Flow
Securing the XiansAI Control Plane
● Authentication Standard: Secure token-based
access utilizing JSON Web Tokens (JWT) passed via
standard HTTP headers.
● The Authorization Layer:
○ All administrative requests require an
Authorization: Bearer <token>
header payload.
○ Access tokens are tied directly to tenant
contexts, ensuring strict data boundaries.
Security Note: Attempting to execute cross-tenant
requests or passing an expired/malformed token
immediately triggers a standard 401 Unauthorized or
403 Forbidden response pipeline.
HTTP
GET: /api/v1/admin/tenants
Authorization: Bearer <Token>
Content-Type: application/json

-- 3 of 15 --

API Discovery & Interactive Documentation
Exploring Endpoints via Swagger UI
● Live Interactive Sandbox: The server hosts an integrated OpenAPI compiler,
transforming the specification into an interactive web interface for rapid testing.
● Local Access Endpoint:
1. URL: http://localhost:5005/swagger/index.html (or
{{baseUrl}}/swagger)
● Developer Workflow in Swagger:
1. Click the "Authorize" lock button at the top right of the page.
2. Enter the administrative bearer token format: Bearer
<your_jwt_token>.
3. Locate the global tenant provisioning route (POST
/api/v1/admin/tenants).
4. Click "Try it out", fill out the JSON payload body, and click "Execute" to
view real-time HTTP response cycles directly in your local browser
window.

-- 4 of 15 --

Global Blueprints & Governance
Templates and Ownership Transfer
● Global Template Catalog (/agentTemplates)
○ System-scoped repository to browse, update, and
manage core agent specifications.
○ Supports a fast basicDataOnly flag for lightweight
UI rendering.
○ Features a direct route to deploy templates directly
to targeted customer environments
(/deploy?tenantId=...).
● Agent Ownership Management (/ownership)
○ Explicit endpoints (GET, PATCH) to inspect and
execute transfers of agent control.
HTTP
GET: /api/v1/admin/agentTemplates
Authorization: Bearer <Token>
Content-Type: application/json
HTTP
GET:
/api/v1/admin/tenants/99x/agents/69f820510f4206806
e77960f/ownership
Authorization: Bearer <Token>
Content-Type: application/json

-- 5 of 15 --

Agent
Deployment vs.
Activation
Understanding the Operational
States
Component 	Agent Deployments
(/agentDeployments)
Agent Activations
(/agentActivations)
Purpose 	Manages the
presence of an agent
configuration in a
tenant.
Manages the runtime
lifecycle of a
configured agent.
Actions 	List (with
pagination), Get
Details, Update
(“PATCH”), Delete.
Create (“POST”),
Get, Update (“PUT”),
Delete.
Execution 	Static configuration
allocation.
Create (“POST”),
Get, Update (“PUT”),
Delete.

-- 6 of 15 --

Centralized Administrative Logging & Auditing
Observability Across Tenant Agent Pipelines (/logs)
● Multi-Tenant Log Aggregation: Cross-references deep execution data under strict admin control via the
/api/v1/admin/tenants/{tenantId}/logs interface.
● Granular Structural Filters: Exposes precision query routing to parse vast event histories across multi-agent setups:
○ Identity Matrix: Isolate behavior by agentName, activationName, or targeted participantId.
○ Execution Scopes: Track processing context by filtering individual workflowId, bulk workflowIds, or
workflowType.
○ Operational Metrics: Sift historical noise using traditional logLevel strings and high-performance
startDate/endDate time ranges.
● Stream-Based Diagnostics vs. Plain-Text Blocks:
○ /logs/streams: Exposes structured channel streams optimized for live UI log viewer rendering.
○ Pagination Pattern: Avoids pipeline congestion using standard page and pageSize index boundaries rather than
tokenized cursors.

-- 7 of 15 --

Messaging Interceptor & Pipeline Control
Real-Time Interactivity & Event Bus Orchestration (/messaging)
● Bi-Directional Agent Interception: Enables platform administrators to monitor, inject, and manage the message bus for
active runner workflows under /api/v1/admin/tenants/{tenantId}/messaging/*.
● The Interception Routing Engine:
○ GET /listen (Reactive Streaming): Establishes a persistent monitoring stream into runtime agents. Features a
customizable connection maintenance guard (heartbeatSeconds, defaults to 60).
○ POST /send (Command Injection): Dispatches asynchronous administration messages directly into tenant
runtimes using structured payload maps (AdminSendMessageRequest).
● Topic Browsing & Historical Audits:
○ GET /topics: Evaluates active message channel trees using targeted scope matrices (agentName,
activationName, participantId) via lightweight pagination.
○ GET /history: Pulls transactional historical payloads. Includes an explicit operational optimization toggle
(chatOnly=true/false) to strip system event noise from raw user chat trails.
● Pipeline Housekeeping:
○ DELETE /messages: Clears runtime cache barriers or flushes stuck topics cleanly across isolated execution
contexts without resetting agent instances.

-- 8 of 15 --

Secret Vault & Credentials Management
Secure Variable Storage & Hierarchical Access Resolution
● Isolated Infrastructure Keys (/admin/secrets)
○ Centralizes external tool integrations, API variables, and sensitive tenant credentials safely away from plain text
configuration databases.
● Hierarchical Resolution Engine (GET /secrets/fetch)
○ Supports fallback lookup algorithms by evaluating an explicit context chain when scanning for an administrative
secret string (key):
○ Global/Tenant Fallbacks: Resolves configurations downward from high-level scopes down to specific operational
sandboxes via tenantId, agentId, userId, or an active activationName.
● Direct Resource Operations (/secrets/{id})
○ GET /{id}: Fetches metadata profiles or encrypted reference links for isolated credential instances.
○ PUT /{id}: Updates active payload payloads safely via explicit SecretVaultUpdateRequest models to
execute hot key-rotations without bringing down pipelines.
○ DELETE /{id}: Immediately evicts the credential asset from the cryptographic vault memory pool.

-- 9 of 15 --

Multi-Tier Agent Knowledge Management
Hierarchical Context Infusion & Fallback Engine (/knowledge)
● Contextual Knowledge Abstraction: Centralizes domain prompts, templates, and reference variables securely under
/api/v1/admin/tenants/{tenantId}/knowledge.
● The Three-Tier Scoping Architecture:
○ System-Scoped (systemScoped=true): Global configurations shared by all tenants across the platform infrastructure.
Restricted entirely to SysAdmin actors.
○ Tenant-Scoped (systemScoped=false): Isolated knowledge sets dedicated strictly to a single tenant workspace
boundary.
○ Activation-Scoped (activationName="prod"): Environment-specific injection strings tailored for localized agent
runtimes (e.g., dev, staging, prod).
● Deterministic Fallback Resolution (GET /latest):
○ When an agent requests a knowledge block, the engine processes an automated cascade priority loop.
● Downstream Scope Overrides (POST /override/{level}):
○ Empowers admins to clone a broad parent block into a tight, specialized child scope (e.g., pulling down a System
template to customize it for an individual tenant activation) without altering the source template.
● Immutable Append-Only Versioning Engine (PATCH):
○ Modifying a document never performs an in-place mutation. Instead, it behaves as an append-only transaction ledger.
○ Generates a structural version string calculated via a unique compound index format.
○ Prior revisions remain untouched to enable immediate rollbacks and full administrative auditing.
● Targeted Structural Pruning (DELETE /{name}/{level}/versions):

-- 10 of 15 --

The Integration
Ecosystem
Third-Party Extensibility
● Unified Application Bindings (/integrations)
○ Connects external platforms to specific tenants, agents, or
activations.
● Robust Verification & Pipeline Controls:
○ /test: Immediate path connectivity verification.
○ /enable & /disable: Micro-toggles to pause execution
without breaking OAuth or credential structures.
○ /webhook-url: Generates unique webhook routes
dynamically for incoming event pipelines.
Detailed Integration Resources
📚 Official Integration Deep Dive: > For production
deployment templates, step-by-step channel setup guides,
and structural JSON mappings, refer to the official platform
docs:
● slack-integration
● teams-integration

-- 11 of 15 --

Layered Knowledge Base
Architecture
How Agents Access Data
● Hierarchical Resolution Tree (/knowledge)
○ Aggregates and overlays content groups from
three structural access tiers:
1. System-Scoped: Global reference
frameworks.
2. Tenant-Default: Organization-specific
guidelines.
3. Activation-Specific: Highly dynamic
context unique to a single runner instance.
● Security & Optimization:
○ Strict 403 Forbidden verification contexts.
○ Flexible query options allowing targeted filtering
by agent and activation names.

-- 12 of 15 --

Diagnostics, Monitoring, & Telemetry
Production Operations & High-Throughput Data Engines
● System Vital Checks (/heartbeat)
○ Real-time monitoring checking specific execution threads with custom time tolerances (timeoutSeconds).
○ Evaluates downstream dependencies (e.g., database connection health, broker accessibility) before returning an
engineering greenlight status.
● Transactional Data Engine (/data)
○ Time-Series Query Boundaries: Enforces mandatory, indexed startDate and endDate boundaries to optimize
execution speeds over massive runtime logs.
○ Data Spill Control: Implements rigid cursor pagination via explicit skip and limit rules (hard-capped at 100 records
per trip to prevent memory starvation).
● Pruning and Data Lifecycle Management:
○ Selective Eviction: Granular maintenance pathways via individual record removal (DELETE /data/{recordId}).
○ Bulk Pruning: Allows bulk purging within time-range parameters to ensure automated compliance with tenant
data-retention agreements.

-- 13 of 15 --

Technical Architecture & Error Standards
Enterprise Integration and Resiliency Blueprint
● Unified API Response Matrices
○ Strict adherence to deterministic REST codes: 200 OK, 400 Bad Request
(Validation Failures), 401/403 (Identity Obstacles), and 500 Internal
Error.
● Standardized Error Envelope Structure
○ All fault pathways output a predictable JSON envelope for clean client-side
exceptions handling
● Developer Implementation Checklist:
○ Isolation: Map distinct administrative IAM routing profiles on the network
layer.
○ Local Mocking: Direct staging and development environments to the
gateway profile at http://localhost:5005.
○ Rate Throttling: Ensure clients handle transient response blocks by
backing off safely when encountering rate limits.

-- 14 of 15 --



-- 15 of 15 --

---

## Transcript

__Agentri Training (Physical session)-20260529\_100221-Meeting Recording__

May 29, 2026, 4:32AM

35m 23s

__  
Claudia Dias __started transcription

__  
Diyanada Gunawardena   __0:31  
Yeah.  
So, hope everyone can see my screen, so.\..

__  
Chamindu Appuhamy   __0:39  
Yep.

__  
Diyanada Gunawardena   __0:40  
Yeah, so to the topic is the Excel Web SDK API set of API, so basically for the Excel server.  
We all know the functionality of the Exchange server. So these functional representing this functionality, we have a web based DK using throughout the API set of API endpoint. So today's session is.  
is describe or getting know the basics of this with SDK.  
So.  
First of all, let's.\..  
Have.  
We consider about the structure structure of the the CNS as well as the web SDK, so we are based on the multi-tenant architecture.  
And we all know that. And so if anyone here did not have idea about the multi-technical architecture, the CL is able to create a new architecture for the, like when we are inbound.  
When we are.  
When we achieve a new customer, we can create a tenant for that particular customer. So likewise, we have a tenant-based architecture.  
So each and every endpoint or API transaction based on this tenant-based architecture. So when we consider in the core things in the sense, that's templates, deployments, and activations.  
etc. So that's the normal behavior of the.\..  
Seance.  
So, so for access the API, the web SDK, we must generate a token. This is a.\..  
Secured set of endpoints, so.\..  
So, I will show you how, how do we.\..  
generate the token for this, so.\..  
No.  
Yeah, so for that.  
This, I use the VIF HANS to do both as well, so in here we have tenant settings, under tenant settings we have API keys, so basically we have to create a new API key in here.  
So this is the key. So I have set up some endpoints in my postman. So I'm going to update this.  
Key in here and save it.  
So, once we fetch the tenants available tenants on the using the API, it receive the tenants once.  
Yeah, we can do, can do something like.\..  
Delete K., and once we try to get.\..  
The the authorize the attendance, it's not authorized because the key is mandatory for the transactions, so API transactions, so.\..  
So, hope you all get the idea, uh, so basically, uh.\..  
We have.  
Yeah, so basically the SDK is secure by secure using.  
AWT token, no JWT token using the rate offers in here, we let me show that as well.  
We said it has a header under headers.  
I see.  
We said it has a barrier to, so basically, uh, it's execute, it's it's uh.\..  
Uhh.\..  
Send that, send, uh, send as a uh, battery program in the header, so yeah, that's the uh.  
authentication part in the web API set. So web SDK. So next we have inbuilt documentation using Swagger. So we all know about the Swagger and we can.  
Ahh.  
I will show the task field here.  
Here is the stagger documentation.  
Uhh.\..  
Once you run the server CN server application, you can go to CN slash API docs. So under the API docs, we have the CNC API fully full documentation.  
Sugar documentation side that, so for the like a tip, you can have a.\..  
You can take this JSON, here the JSON and you can update it to your postman, like import to your postman as well. So yeah, that's the basic update of the Saga.  
documentation. Yeah, that's the.\..  
And also, you can.\..  
Use your API token in this saga, saga here.  
In this Ranga, as well, you can about.  
Act.  
Nice, likewise, so hope you all can get the understanding about that. OK, let's dive into the.  
Let's dive into the blueprints, like templates. We all know we have templates, we have like when we are deploying an agent, we are deploying the agent as a template and.\..  
We can use that template inside our tenants or agents, tenants like agents, so that's the architecture of the CNS, so the web-based DK also allow to manipulate or control.  
create, delete those templates and activate those templates. So I will do some example as well before we dig into more. So we know there is a two type of.  
Like, so before we deploying an agent or we activate the agent, it's a template, so we the template it's like this, so we can activate the agent using that template into our.  
Our tenant, so.\..  
OK, so yeah.  
Uh, so, uh.\..  
Yes, so we do stop, so in here.  
In here we can go to the deployments. We can check on the, we can fetch the deployments, the current deployments of the CMS that we have. So we have, so in my local environment, we have CMS AIDLC.  
Local template, it's running, running, that's all that that is the the deployments that I have deployed already, the only one, so using the.\..  
Agent deployments get endpoint, we can list down those things and also we are able to edit those things and so the basic functionality of the like deployments like 11 we have a.  
deployed template or deployments into the CNS. So we are not, we do not have UI to edit it, but using this endpoints, we are able to do that as well. So I will show example as well for that.  
So, in here.\..  
In the studio.  
It's good with that.  
In here, so in here that the description is test file, so I am going to, so I'm going to patch the deployments, so the name of the template is.\..  
The ideas at the other local and and change the description for the for like test demo.  
So, in here.\..  
Yeah, the leafish.  
I'm here.  
In here, it's changed. Likewise, we are able to change the the attach.  
Attach prompts. We can change the attach prompts and.  
plenty of things can do with these endpoints. So basically in here we have patch endpoint in here.  
So, yeah, and also we are able to delete, delete deployments. Yeah, that's the basic things. So, as I mentioned in earlier, the things that.\..  
We are able to do in the studio the manual process can handle using this web SDK, so I'm not going to go, I'm not, I do not have a plan to go each and every endpoint because this is a big, this is a huge list.  
So, but as I guess you got, you got, yeah, I mean, you got the idea about the deployment. So, yeah, so then the activation, as I mentioned earlier, the deployments needs to be activated to use like as an agent.  
in your particular tenant. So the agents in here, we have to, we can create.  
Alright, David.  
Yeah, and yeah, this is the activation. So, so in here, inside my activation, I have a full activation as I guess, yes, so we can fetch down the activation. So, in here, this is the name of the activation.  
and this is the agent. So under this agent, I have four different activations. Likewise, in here, it's described the template, whole template mapping between agent, the deployments, and the activation.  
Deviation, like here, show.  
This is the agent, so basically, in in my AIDLC, there on the local agent, how to four four activations, so definitions for activation, this is these are the these are the.\..  
The, the.  
The workflows that runs inside that particular template, so.\..  
Yes.  
So, so yeah, so that's.  
Yeah, basically, that's the deployments, templates, and activations, same as the UI explained. We are able to manipulate, to handle, manage activations, agents, plus.\..  
templates throughout the web based DK as well. Yeah, ownership, we can change the ownership ownership as well. We can patch the ownership in here as same as the functionality of the sharing the ownership.  
In the UI, yeah, so that's the that's the basic idea of the.  
Deployments, agents, deployments, activations, and the templates. So, next is.\..  
Yeah, yeah, global template catalogue, yeah, and the object ownership management. Yeah, I think we have covered those whole points. In here also the same, so  
As I explained, we have two major components. One is deployments, one we deploy an agent, we have to activate it. So we can activate the agent.  
Multiple time using different different names, so so I have showed the how the how the how it's work, so next thing is logs, we all know.  
Studio and the UI both has features to fetch the logs particular particular particular agent, so likewise in here as well in the web SDK as well, we are able to get logs.  
Like, so in here I am now getting like the total lock of the the tenant ninety-nine X, so, but it's it's.\..  
We can filter as well.  
Yeah.  
Yeah, yeah, we can filter as well. There is a plenty of, and also we can give a, we can get a chunk like giving a page size and the page. If you want like filter, there is a plenty of filtering criteria.  
For the logs as well, yeah, so.  
I guess the logs.  
Part also covered.  
Sorry, yes, yeah, logs activation names, yes.  
Yes, okay. So the next one is, and also there is a endpoint for this stream as well. We can define a time. So basically, I will explain what the difference between log and log stream endpoints. So.  
The logs is basically when we are hitting.  
When we are hitting the request, it's filtering the database and get back, send back the response. But in the stream, once we create the request, there's a time. So we wait.  
the server will wait until like 60 seconds or minute, we will wait. The logs entries that generate on that time period will return as a response. So basically, that was the difference between.  
Street, Alley Locks.  
So, yeah, so we all know we are.  
We all know we can, so I will, there is a conversations between the agents and they are in the studio.  
There is a, like, in here, studio in here, we can.  
Uh.\..  
Yeah, in here we can, we can have the discussions in here, so, uh, so.\..  
So.\..  
So for this, the conversation as well, we have the set of endpoints that.  
That facilitate that these functionality as well, so I will show I will show some.  
Some.  
So, first of all, I will show the endpoint list of endpoint for that, yeah, in here.  
Yes.  
Yes, so in here we can send the message using this post request, and also there is an endpoint to listen, get, get, and also there is an endpoint to get the topic, topic-wise result, and this.  
Three, and also we are able to delete the messages as well, so I will send the message first of all.  
This is the messages, so this is the messages list that I have I can fetch from using this using this endpoints, so.\..  
So, and also I'm able to create a message like, I will text.  
Just.  
We will create a new like topic cache well, so I will send it.  
So it's sent in here.  
Here.  
Don't don't consider about this message; this is this message get due to a my key is not working well, so that's why this message getting, so basically the the the.  
request and response like in the conversations like chat he's working with the this web API. Yeah, so that's about the.  
Messaging endpoints, messaging message related endpoints, yes, yes, I guessed your cover, yeah, send, listen, yes, yeah, so in the studio, they.\..  
CNS version three, we have a keystroke or a secret store inside our server, CL server, so, so.\..  
Can you hear?  
Ohh.  
In here, you can go to the secret sign here, so.\..  
For cut operation of this secret keystroke, store as also.  
Uhh.\..  
also can done using this be done using this endpoints as well.  
Yeah, secret value, so, so basically, uh, uh, in here.  
We can create, we can list down, we can alter it, and we can delete it, those secrets, so, so as a first step, I will show how.  
I will show how to list down these secrets. So we have a get endpoint for that. So once we get that endpoint, we can list down.  
Yeah, but yes, of course, the encrypted values is not sure, however, in here, but you can get the key likewise, and also we can create a key, like we will test the, like.\..  
This, Dev.  
Let's get something like this, yeah, so in here.  
I need to refresh.  
Yeah, yeah. Yeah, Daddy.  
So, so I guess the secret also.  
Odd.  
Secret part, also.  
Done.  
Next, the thing is the knowledge, knowledge, so we know we have a we have a advanced functionality for the knowledge in the in the science platform, so the web SDK.  
also provide the every functionality of that the knowledge based.  
In here, so I will show.  
So, this knowledge as well.  
Yeah, any knowledge management here. Here we have set of endpoints. We have agent endpoints, plus we have knowledge admin endpoints. So for easier for the explanation, I will use the admin endpoints. So  
So we can list down knowledges, we can list down latest knowledges, and also we can edit, and also we can delete, and also we can edit the version, and also we can edit, delete a particular version.  
Of this, these things, so basically.\..  
Let's go with fetching all all knowledges, like I have, I guess, three or four knowledges as updated. I will show those things in using the the this one as well. Let's go to the studio.  
Okay.  
Yeah.  
Let's build this, yeah, we have, I have three in here, so we'll create one as well.  
Yeah, so I will create a new one called Test Team of.  
And, uh, for the content, just email as well.  
Bye.  
So it's created.  
Now, when we refresh this page.  
Yeah.  
Yes, this, uh, did this, it's not demo demo something, I don't know. OK, so basically.\..  
We can create a new version, delete it, like basic card operation can handle using the SDK as well. Yeah. So that's the system scope explained, tenant scope, activation scope, yes.  
We all know we have a scope for the knowledge, so we are able to set the scope as well, and I guess, yes, I guess the knowledge management is.  
you have the basic idea, how do you manage the knowledge throughout the web-based DK. So as we all know in the platform three, actually we got.  
Web hooks and shocks before platform three, but in the platform three we are, we are get, we are, we have like we got these integrations like Slack and the Teams integration, so basically Slack and the Teams integrations.  
In here.  
In here, so this is the official documentation of that, so Slack and Teams integration also and password books are that these are supported throughout the web-based DK as well. So, in here, in the documentation as the document documentation.  
Explain, we are able to handle like these integration in the web-based DK using the web-based DK as well.  
Yeah, so that's the basic about the I will show example as well for the integration, so I'm not go I'm not going in deep on the in deep on this.  
Integration, so, so basically we can list down all integrations using the get endpoints, and here we have.  
Yeah, in here we have integration we can edit and also we are able to enable, disable, and test this integration using the web SDK. Yeah, so that's the pretty much about the.  
Integrations, the books, teams, slack, so.  
Yeah.  
Yeah, so knowledge bases, as we discussed earlier, the knowledge bases, there is a three-level actually system scope, tenant scope, and the activation scope. So those are  
As I shown that those all levels can be implemented, can manage using using the web SDK. So, so, so for the monitoring purpose, we have a heartbeat endpoint and the data endpoint for the.  
For the monitoring things, and also.\..  
So, basically, the basic HTTP response are supported on this SDK, like 400, 500, and likewise, so, so I will show the how, how do you how?  
When you need to use in the UN implementation, so the development, we can use that API docs and the these.  
Um.\..  
I don't have it called API documentation for the purposes, so yeah.  
So, I guess that's the that is the basic idea of the web SDK. Hope you got.\..  
idea about the API set of APIs. So yeah, if you have any questions, this is the time for that. If not, we are able to wind up, I guess.  
Yeah.

__  
Claudia Dias   __34:52  
Do you have any questions?

__  
Diyanada Gunawardena   __35:01  
This is a simple answer that there is no question I know.

__  
Claudia Dias   __35:01  
Thank you.  
Okay, I guess we can wrap up the call then, yeah. Thank you, Diyanada.

__  
Chamindu Appuhamy   __35:07  
I'm good.  
Thank you, Diyanada.

__  
Kamalika Seneviratne   __35:12  
Thank you, Diyanada.

__  
Povindu Samarasekara   __35:14  
And get another.

__  
Diyanada Gunawardena   __35:14  
Yeah. Bye bye. Have a nice day, guys.

__  
Chamindu Appuhamy   __35:19  
That is the guys.

__  
Claudia Dias __stopped transcription

---
