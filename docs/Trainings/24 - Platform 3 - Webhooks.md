# 24 - Platform 3 - Webhooks

> Consolidated training documentation generated from the `Trainings/24 - Platform 3 - Webhooks` folder.

## Source Files

- Article - Platform 3 - Webhooks.docx
- Training Content Used.pptx
- Transcript.docx

---

## Article - Platform 3 - Webhooks

# Webhooks in Agentri: Secure Event-Driven Communication with Agents
Modern applications often need to react instantly when something happens in another system. Instead of repeatedly checking an external application for updates, webhooks enable systems to notify each other automatically whenever an event occurs. This event-driven approach is more efficient, reduces unnecessary network traffic, and allows applications to respond in real time.

This session explored webhook fundamentals before diving into how Agentri (Xians CNS) implements webhooks securely and efficiently. It covered the overall architecture, the two supported webhook execution paths, security mechanisms, outbound webhooks, and a practical demonstration of implementing and testing webhook-enabled agents.

## Understanding Webhooks
A webhook can be thought of as a __reverse API call__.

With a traditional API integration, an application repeatedly polls another system to check whether something has changed. Webhooks reverse this model. Instead of continuously asking for updates, the external system sends an HTTP POST request to a predefined endpoint whenever a relevant event occurs.

This makes webhook-based integrations:

- Event-driven
- More efficient than polling
- Faster at reacting to changes

The receiving application simply exposes an endpoint, and the source system delivers event data whenever required.

## Core Considerations When Designing Webhooks
Every webhook implementation must address four fundamental concerns.

### Security

Webhook endpoints are publicly accessible to URLs. Since anyone could potentially attempt to invoke them, every request must be authenticated before any processing occurs.

### Idempotency

Networks are unreliable, and webhook providers often retry failed requests.

As a result, the same event may be delivered multiple times. Handlers must therefore be designed so that processing the same event repeatedly does not produce duplicate or inconsistent results.

### Timeouts

Webhook callers cannot wait indefinitely for a response.

Endpoints should process requests efficiently and return responses within an acceptable time limit. Long-running operations may require asynchronous processing depending on the implementation.

## Synchronous vs. Asynchronous Processing
Webhook handlers generally follow one of two models:

- __Synchronous__ – process the request immediately and return the final result.
- __Asynchronous__ – acknowledge receipt, queue the work, and process it later.

The correct approach depends entirely on business requirements.

## Anatomy of a Webhook
Although implementations vary, every webhook consists of five key elements:

- __URL__ – the public endpoint receiving events.
- __Trigger__ – the event that causes the webhook to fire.
- __Payload__ – data describing the event, typically in JSON format.
- __Authentication__ – credentials that verify the sender.
- __Response__ – an HTTP status indicating whether processing succeeded.

## Agentri Webhook Architecture
Within Agentri, webhook processing involves three primary components.

### External System

An external application sends an authenticated HTTP POST request whenever an event occurs.

### CNS Server

The CNS Server acts as a secure gateway.

Its responsibilities include:

- Authenticating incoming requests
- Determining the tenant associated with the request
- Routing the request to the correct workflow
- Passing execution to the appropriate worker

### Agent Worker

The Agent Worker contains the developer's business logic.

Built using the Agentri SDK, it processes the webhook, performs the required operations, and generates the response returned to the external caller.

Unlike a fire-and-forget model, Agentri supports a complete synchronous request-response cycle where the response flows back through the CNS Server to the originating system.

## Two Webhook Processing Paths
Agentri supports two approaches for handling inbound webhooks.

### Built-in Path

The Built-in Path is intended for standard workflows that are already running.

The external caller specifies:

- Agent Name
- Workflow Name
- Webhook (Event) Name

These values are supplied as query parameters.

Internally, the CNS Server converts the request into a webhook message, which is delivered to the registered webhook handler.

This is the recommended approach for the majority of webhook scenarios.

### Temporal Update Path
The Temporal Update Path is designed for custom workflow classes.

Instead of sending a webhook message, the request becomes a genuine Temporal Update Remote Procedure Call (RPC).

A significant advantage of this approach is that the workflow does not need to be running beforehand. If necessary, Agentri starts the workflow automatically before executing the update.

This makes it suitable for advanced scenarios requiring custom workflow implementations.

## Setting Up Webhooks
To configure webhook integration, three items are required:

- Server URL
- Agent Certificate
- Webhook API Key

The API key authenticates webhook callers, while the agent certificate is used by the worker itself. These credentials serve different purposes and should not be confused.

## How the Built-in Path Works
When a webhook reaches the CNS Server, processing occurs in three stages.

### Stage 1: Validation and Authentication

The server verifies:

- Required parameters
- API key validity
- Tenant identity
- Timeout configuration
- Activation information (when supplied)

Important information is derived from the authenticated API key rather than any information provided by the caller.

### Stage 2: Build and Dispatch

After validation:

- The raw request body is read.
- A workflow identifier is constructed.
- Incoming HTTP headers become message metadata.
- The request is synchronously dispatched to the agent.

A unique request identifier is generated to correlate the request and response.

### Stage 3: Response Handling

The webhook handler returns a WebhookResponse.

The CNS Server converts this into the outgoing HTTP response, including:

- Status code
- Response headers
- Response body

Standard error mappings are also applied:

- Timeout → HTTP 408
- Cancellation → HTTP 499
- Other failures → HTTP 500

## Implementing Webhooks in an Agent
Developers begin by initializing the Agentri platform using the server's URL and API key.

Next, they register an agent and define a built-in workflow.

Webhook handling is then implemented using the workflow's OnWebhook handler.

Within the handler, developers can access:

- Webhook event name
- Raw payload
- Participant ID
- Authorization token (if provided)
- Tenant ID
- Request ID
- Incoming HTTP headers

The payload arrives as a raw string, allowing developers to deserialize it into any required model before executing business logic.

## Returning Responses
Agentri provides multiple ways to return responses.

Developers can:

- Construct a complete WebhookResponse with full control over status codes, headers, and content.
- Use helper methods that automatically serialize response objects.
- Use predefined factory methods for common responses such as __OK__, __Bad Request__, __Not Found__, and __Internal Server Error__.

If an unhandled exception occurs, the server automatically returns an HTTP 500 response.

## Temporal Update Path
The Temporal Update Path allows developers to expose workflow update methods directly as webhook endpoints.

Unlike the Built-in Path, this approach supports:

- Custom workflow classes
- Automatic workflow startup
- Workflow update execution within a single atomic operation

The workflow update method receives:

- Query parameters
- Request body

and returns a WebhookResponse, giving developers the same level of response control as the Built-in Path.

## Routing and Tenant Isolation
Agentri enforces strict tenant isolation throughout webhook processing.

Workflow identifiers are rebuilt using the authenticated tenant rather than trusting caller-supplied values.

Routing information includes:

- Workflow ID
- Task Queue
- Metadata
- Search Attributes
- Conflict Policy

One particularly important setting is __UseExisting__.

Rather than creating duplicate workflow instances when identical webhook requests arrive, Agentri reuses the existing workflow instance, providing built-in idempotency.

## Security Features
Webhook security is implemented across multiple layers.

These protections include:

- Bearer token authentication
- Tenant isolation based on authenticated API keys
- Credential stripping before workflow execution
- Configurable request timeouts
- Built-in idempotency
- Rate limiting to prevent abuse
- Synchronous execution with guaranteed responses

These mechanisms ensure webhook endpoints remain secure even though they are publicly accessible.

## Outbound Webhooks
Agentri also supports outbound webhooks, allowing the platform to notify external systems whenever platform events occur.

This process consists of three stages.

### Subscribe

Applications register:

- Callback URL
- Workflow ID
- Event Type
- Secret
- Active status

This tells Agentri which events should trigger notifications.

### Publish and Queue

When an event occurs, the platform:

- Finds matching subscriptions
- Creates delivery records
- Places them into a durable queue

### Deliver

A background dispatcher processes queued deliveries by:

- Sending HTTP POST requests
- Retrying failed deliveries with backoff
- Limiting retry attempts
- Marking permanently failed deliveries

The platform supports more than twenty event types, including tenant creation, user creation, API key creation, agent registration, activation events, and certificate revocation.

Each outbound webhook includes an HMAC signature, allowing receiving systems to verify that the request genuinely originated from Agentri.

## Live Demonstration
The session concluded with a live demonstration showing the complete webhook lifecycle.

A sample agent was configured with a webhook handler and invoked using an external HTTP request. Successful requests returned an HTTP 200 response after passing through the CNS Server and reaching the agent.

Additional scenarios demonstrated common error handling:

- Missing payload resulting in a __400 Bad Request__
- Missing authentication resulting in an authentication error

These examples illustrate how webhook requests flow from an external system through the CNS Server into an Agentri agent before returning a structured HTTP response.

## Conclusion
Webhooks provide an efficient event-driven mechanism for integrating external systems with Agentri agents. Rather than relying on continuous polling, systems communicate only when meaningful events occur, enabling faster and more scalable integrations.

Agentri builds on this concept by providing secure routing, tenant isolation, idempotent processing, built-in workflow support, Temporal-based custom workflows, comprehensive authentication, and reliable outbound event delivery. Together, these capabilities offer a robust framework for building secure, reliable, and scalable webhook-driven integrations.

---

## Training Content Used

### Slide 1

DEVELOPER SESSION

Webhooks

How external systems talk to your agents

, 

 server, SDK, and Temporal, end to end.

PART 1  Concept     PART 2  Architecture, Two Paths & Setup     PART 3–4  Builtin & Temporal Update Paths     PART 5–6  Isolation, Security & Outbound Events     PART 7–9  Demo, Gotchas & Reference

### Slide 2

PART 1 — THE CONCEPT

A Webhook Is a “Reverse API Call”  and Every System Must Solve Four Problems

Instead of 

you

 polling an API, the event source calls 

you

: an event happens → it POSTs to a URL you exposed → your endpoint handles it. Everything else is detail.

Security

The URL is effectively public; you must authenticate every call.

Idempotency

The same event may be delivered more than once; handlers must be safe to re-run.

Timeouts

The caller won’t wait forever; slow handlers get cut off.

Sync vs. Async

Process inline and return a real result  or accept-and-queue and return 202?

THE CONCEPT

1

### Slide 3

PART 1 — ANATOMY

Five Things Every Webhook Has

1

A URL

Where the event gets delivered.

2

A Trigger

“payment.succeeded”, “order.completed”.

3

A Payload

Usually JSON describing what happened.

4

Authentication

API key, HMAC signature, or token.

5

A Response

A status code so the sender knows it landed.

WEBHOOKS IN GENERAL

2

### Slide 4

PART 2 — XIANS ARCHITECTURE

Three Actors, One Round Trip

The server exposes the public endpoint. The agent worker — your code, built on XiansAi.Lib — does the actual handling.

XIANS ARCHITECTURE

2

### Slide 5

PART 2 — TWO PATHS

Builtin vs. Temporal Update

Concern

Builtin path

Temporal Update path

URL

POST /api/user/webhooks/builtin

POST /api/user/webhooks/{workflow}/{methodName}

Target selection

agentName + workflowName + webhookName (query params)

workflow id/type + methodName (URL path)

Transport to agent

A message (MessageType.Webhook)

A Temporal Update RPC

Agent-side handler

workflow.OnWebhook(…) — SDK-provided

[WorkflowUpdate("name")] — you write it

Works on

Built-in workflows only

Custom workflow classes

Default timeout

60s (max 300), caller-set

30s, fixed

Rule of thumb:  

use Builtin for almost everything. Reach for Temporal Update only with a custom workflow class that needs a specific update method.

XIANS ARCHITECTURE

3

### Slide 6

PART 2 — SETUP

Two Credentials, One .env

Credential

What it is

Where to get it

Agent certificate

Base64 X.509 — runs the agent worker

Studio → Secrets → Agent Certificates → Generate (downloaded once)

API key (sk-Xnai-…)

The webhook caller’s bearer token

Studio → Admin API Keys → Create (shown once)

Server URL

Where both connect

https://api.agentri.ai (shown on the Secrets page)

XIANS_SERVER_URL=

https://api.agentri.ai

XIANS_API_KEY=

<agent certificate — Base64 X.509>

   # runs the worker

WEBHOOK_API_KEY=

sk-Xnai-...

                          # the curl / external caller

The certificate and the sk-Xnai- key are different credentials.  

The webhook endpoint accepts only the sk-Xnai- key (or a JWT) — not the certificate. And both are shown only once at creation, so copy them immediately.

SETUP & CREDENTIALS

4

### Slide 7

PART 3 — BUILTIN PATH

The HTTP Call

POST 

{SERVER_URL}/api/user/webhooks/builtin

    ?agentName={agentName}

    &workflowName={workflowName}

    &webhookName={eventName}

    &participantId={who-is-calling}

Authorization: 

Bearer {api-key}

Content-Type: 

application/json

{ "your": "payload" }

Required

agentName

workflowName

webhookName

Optional

participantId (default “webhook”)

scope

authorization (token forwarded to the handler)

activationName (target a specific activation)

timeoutSeconds (default 60, max 300)

Why query params, not a JSON envelope?  

So workflowName / webhookName / agentName can contain spaces and special characters (e.g. “My Integration Agent”) without URL-path encoding headaches.

BUILTIN PATH

5

### Slide 8

PART 3 — BUILTIN PATH

What the Server Does

STAGE 1

Validate & Authenticate

Validate required params (workflowName, webhookName, agentName)

Authenticate via API key 

-

 tenant is derived from it

Validate timeout is within 1

-

300s

Validate activation, if one was given

STAGE 2

Build & Send

Read the raw request body

Build the workflow id: tenant:agent:workflow[:activation]

Capture inbound headers → message Metadata

Send synchronously

, 

 blocks, correlated by a requestId

STAGE 3

Respond

Parse the reply into a WebhookResponse

Apply it to the HTTP response 

-

 status, headers, body pass straight through

Error handling:  

TimeoutException → 408   ·   cancellation → 499   ·   anything else → 500

BUILTIN PATH

6

### Slide 9

PART 3 — BUILTIN PATH

Agent Side: OnWebhook

var 

platform 

= 

await 

XiansPlatform.InitializeAsync(new () {

    ServerUrl = serverUrl, ApiKey = xiansApiKey

});

var 

agent 

= 

platform.Agents.Register(new () {

    Name = 

"WebhookTestAgent"

,

    IsTemplate = 

true

   

// system-scoped

});

var 

workflow 

= agent.Workflows.DefineBuiltIn(

    name: 

"Integrator"

);

workflow.OnWebhook(async (context) => {

    var name = context.Webhook.Name;

    var payload = context.Webhook.Payload;

    // … your logic — deserialize payload yourself

    context.Respond(new { message = 

"Success"

, name });

});

Key facts

OnWebhook only works on built-in workflows 

, 

 calling it on a custom workflow throws.

The worker’s MessageProcessor routes “webhook” messages to the registered handler.

No handler registered → the caller gets an error telling them to add OnWebhook().

BUILTIN PATH

7

### Slide 10

PART 3 — BUILTIN PATH

context.Webhook — What You Get

Property

Source

Name

webhookName query param 

-

 the event name

Payload

Raw request body 

-

 a string, you deserialize it

ParticipantId

participantId query param (default “webhook”)

Scope

scope query param

Authorization

authorization query param 

-

 a forwarded token

RequestId

Server-generated correlation id

TenantId

Resolved tenant

Metadata (on context)

Inbound HTTP headers 

-

 builtin path only

BUILTIN PATH

8

### Slide 11

PART 3 — BUILTIN PATH

Three Ways to Shape the Response

1. Full control

context.Response = new WebhookResponse {

  StatusCode = HttpStatusCode.OK,

  Content = 

"{\"ok\":true}"

,

  ContentType = 

"application/json"

,

  Headers = new() {

    [

"X-Custom"

] = new[]{

      

"value"

 }

  }

};

Status, body, content-type, and custom headers 

-

 fully explicit.

2. Context helper

context.Respond(new {

  status = 

"processed"

});

Serializes the object for you and returns 200 OK.

3. Static factories

WebhookResponse.Ok(obj);

WebhookResponse.BadRequest(

  "Payload is required");

WebhookResponse.NotFound();

WebhookResponse.InternalServerError(

  "...");

One-line shortcuts for the common status codes.

Whatever you set becomes the literal HTTP response.  

If your handler throws, the server automatically returns HTTP 500 with an error body.

BUILTIN PATH

9

### Slide 12

PART 4 — TEMPORAL UPDATE PATH

An HTTP POST Becomes an Update RPC

POST 

/api/user/webhooks/{workflow}/{methodName}

Authorization: 

Bearer <api-key>

<body>

workflow is a WorkflowId (tenant:Agent:Flow:postfix) or a WorkflowType (Agent:Flow)

methodName is the Temporal update method to invoke

All query params except apikey and access_token are forwarded to the handler — those two are stripped so workflow code never sees credentials

POST .../{workflow}/{methodName}

EndpointAuthPolicy (API key) + tenant

strip apikey / access_token

WebhookReceiverService.ProcessWebhook

UpdateService.SendWebhookUpdate

ExecuteUpdateWithStartWorkflowAsync

WebhookReceiverService re-checks the tenant match → 403 on mismatch. The reply flows back through ApplyToHttpContextAsync as the caller’s HTTP response.

TEMPORAL UPDATE PATH

10

### Slide 13

PART 4 — TEMPORAL UPDATE PATH

You Write the Handler

[Workflow(

"My Agent:My Flow"

)]

public class 

MyFlow

{

  [WorkflowUpdate(

"processOrder"

)]

  public async Task<WebhookResponse> ProcessOrder(

      IDictionary<string,string> queryParams,

      string body)

  {

    // … your logic

    return WebhookResponse.Ok(new { status = 

"ok"

 });

  }

  [WorkflowUpdateValidator(nameof(ProcessOrder))]

  public void ValidateProcessOrder(…) { /* reject bad input */ }

}

The mechanics

The arg order — queryParams, then body — must match what SendWebhookUpdate sends.

update-with-start is one atomic RPC: it starts the workflow if it isn’t already running, then applies the update.

Manual 30s timeout, Retry = false — surfaces as a 408 (“no workers available”) when nothing is polling the task queue.

The return type is deserialized as WebhookResponse, so the handler controls status/headers/body just like the builtin path.

TEMPORAL UPDATE PATH

11

### Slide 14

PART 5 — ROUTING & ISOLATION

NewWorkflowOptions: Five Fields

Field

Value

Purpose

Id

tenant:Agent:Flow[:postfix] — rebuilt from tenant context

Deterministic, tenant-safe target identity

TaskQueue

Agent:Flow (system-scoped) or tenant:Agent:Flow

Selects which worker pool handles it

Memo

tenant / agent / user / systemScoped / postfix

Non-indexed metadata

TypedSearchAttributes

tenant / agent / user / postfix (indexed)

Visibility / query support

IdConflictPolicy

UseExisting

Reuse the running instance → idempotent update-with-start

Tenant is always force-applied from the authenticated context — never trusted from the caller’s {workflow} string, even though that segment is attacker-controllable.

System-scoped (template) agents share one tenant-agnostic queue; regular agents get a tenant-prefixed queue for isolation.

IdConflictPolicy = UseExisting is what makes repeated webhooks idempotent: same target → same long-lived instance, no duplicates.

ROUTING & ISOLATION

12

### Slide 15

PART 6 — SECURITY & OPERATIONS

Cross-Cutting Concern

s

Authentication

Bearer header preferred. ?apikey= still works but logs a warning 

, 

 query creds leak into proxy/CDN logs and browser history.

Tenant isolation

Derived from the key, force-applied in routing, double-checked in WebhookReceiverService 

, 

 403 on mismatch.

Credential stripping

apikey / access_token are removed from query params before they reach workflow code.

Timeouts

Builtin: caller-set 60s, max 300. Temporal Update: fixed 30s → 408 when no workers.

Idempotency

IdConflictPolicy.UseExisting routes repeat calls to the same workflow instance.

Rate limiting

Both endpoints apply WithAgentUserApiRateLimit() to guard against enumeration / abuse.

Sync semantics

The caller’s HTTP request stays open until a real WebhookResponse comes back — not just a 202 Accepted.

SECURITY & OPERATIONS

13

### Slide 16

PART 6.5 — THE OTHER DIRECTION

Outbound: Xians Notifies You When Things Happen

Everything so far was 

inbound

 (external → agent). Xians also fires webhooks 

outbound

 

, 

 it POSTs to your URL when platform events occur, with delivery guarantees.

STAGE 1

Subscribe

Register a Webhook: { WorkflowId, CallbackUrl, EventType, Secret, IsActive }

You give Xians a URL and which event you care about

STAGE 2

Publish & Queue

WebhookEventPublisher.PublishAsync(…) finds active subscriptions for that event

Writes WebhookDelivery rows (status Pending) 

-

 a durable queue

STAGE 3

Deliver

WebhookDispatcherService (background worker) claims due deliveries with a lease

POSTs to your CallbackUrl, retries with backoff up to MaxAttempts, else marks failed

Event catalog (20+ types):  

tenant.created · user.created · api_key.created · agent.registered · activation.activated · certificate.revoked · integration.created …

High-volume telemetry (per-message writes, logs, metrics, heartbeats) is intentionally not emitted — it would overwhelm listeners.

Signed & reliable:  

each delivery carries 

X-Xians-Signature: sha256=<HMAC>

 over {timestamp}.{payload} using the subscription’s Secret — so your listener can verify it really came from Xians. Delivery is queued, leased, and retried — not fire-and-forget.

OUTBOUND WEBHOOKS

14

### Slide 17

PART 8 — LIVE DEMO

Live Demo

LIVE DEMO

15

### Slide 18

CLOSE

Questions?

CLOSE & Q&A

18

---

## Transcript

__Agentri Training (Physical session)-20260724\_093202-Meeting Recording__

July 24, 2026, 4:02AM

35m 10s

__  
Claudia Dias __started transcription

__  
Dilhani Gamhatha   __0:09  
Okay, hello everyone. So, today's session will be about webbooks. So, this will be covering general things about webbooks, like you know, general concepts and usage of webbooks, and also I will be going into the CN's concept of webbooks as well.  
So we'll be tracing the actual code and how it's used in the context of CNS and how we can use it in our projects. And also I will be doing a small demo on how it can be used. Yeah, so that's basically the agenda for today.  
I'll get started.  
Okay, so for the first thing, what is a webhook actually? So if you take a webhook, it is actually a reverse API call. So let's say that if you want to know something about from an external system, if you want to know something, if something has happened in that system, in general way, you'll have to poll it and you have to keep asking if.  
If something happened, if something happened, and if I mean you had to hit that point at that endpoint over and over again, and if they, if they like response back, no, you'll have to ask again and again, so that is the basic endpoint calling call.  
It works. So this webhook concept flips this around. So what happens here is, instead of you asking the source system whether if something has happened, the system will be telling you through an endpoint call. So when an event happens, it will be doing a post HTTP request to a URL that you have given in advance.  
And then your endpoint itself will be handling it. And so that is the whole idea of this webhook concept. So everything else, the specific fears, the Odd mechanism, situation shapes, everything will be the details of that endpoint call. So when we consider webhook, there are some.  
important parts that you have to be make, how to ensure that there is an event a book endpoint to make sure that everything works accordingly. So the main thing about the first thing about this is the security. So when you are exposing a web book URL to the public or to external systems, so it's.  
basically a public URL. Anyone can call it and anyone can call it and if they find it, I mean, they can use your endpoint. So in that case, you have to make sure that you have a proper authentication mechanism and you authenticate every call through your webhook call. And the other thing is idempotency.  
So when you get to that now, the external systems can call your system and if it fails, it can retry. Like it can retry a couple of times. So the networks can retry and the senders can retry. So the same event can show up within our URL.  
And it can show up like more than once. So in that case, you have to make sure that you handle those cases. So your endpoint is safe to handle maybe twice or thrice of this same input. And the other thing is the timeout. So when the caller does the call to our endpoint,  
They are not going to like sit there and wait forever waiting for your request to get a response. So in that case, you have to make sure that your timeouts are handled properly and there will be no slow handlers. And the fourth thing is the sync versus async. So when you are designing the webhook endpoint, you have to make sure that.  
You have to decide whether it's sync or async. So in that case, you have to decide if the process request, if the request is processed right there and hands back a real result, or you are just accepting the payload.  
and you are throwing it in the queue and sending back maybe a 202 result saying that this has happened. So in that case, these are the four things that you have to make sure that designing a endpoint to a webpool.  
And although these things are important because the network is really unreliable in the sense now this web book is something that we expose to the public. So in that case, you can't control the caller's behavior. So security exits, so because you can't trust the caller and idempotency.  
exists because you can't trust whether it will be called once or twice or you can't guarantee it and timeout because you can't control how long the caller will wait for your.  
endpoint call and async and sync based on the requirement that you are facing.  
Okay, so generally these are the five things that every web book has. So obviously you will have to have a URL, endpoint that is exposed to the public, and then the trigger. So this some kind of event will be triggering the call to this web book. So in that case, it can be something like payment succeeded or completed anything.  
So that kind of a trigger.  
And the payload, so generally you'll be getting a payload from the webhook endpoint. And the authentication, obviously, as I mentioned, there should be a proper authentication mechanism to make sure that your endpoint is secured and find the response that you are doing from your endpoint to the caller.  
Okay, so that's about the general concepts of webbooks that is used everywhere. So when it comes to CNs, this is the basic architecture of how CNs use webbooks in their system. So in this set.  
Say, here we have the external system, so this system is the one that will be that can that can be anything that can be maybe or anything that will be sending the post request server, so here it will be sending the HTTP.  
post request with an API key to the CNN server. So in the middle we have the CN server. So this CN service job is really specific. You have to authenticate the caller that is doing the request from the external system. And then we had to, they had to figure out which to which turn they are belonging and.  
Which route the request should be done, and the request should be right place. So, in that case, this will be the directing mark, and finally, underneath this server and the worker, that's we have the we have temporal in the CNS as well, so yeah, it will be.  
temporal that will be doing the execution within the underneath the CN server. And then on the right we have the agent worker. So this is our code that will be running by our end by using a CNS library, the SDK. And this is rather really the actual business search case.  
So the thing is, this arrow go both ways. The external callers can do a HTTP connection and then can stay open, and then requests can go all the way to the agent worker or agent code. And then results come all the way back from the agent worker, and then the caller sees what was the response, like, you know, the state.  
It is called the headers, the body, so this is a really a synchronous round trip round trip that is happening, not a fire and forgetting.  
Okay, so in the CN server, now we have like a request coming into the server. So there are two different kind of ways to get the request from the public endpoint into our agent code based on the thing methods that is defined in the CN server.  
So we had to pick the right method based on our requirement. So the first thing is the building path. So here, this is a building path actually. So you have this URL, the built in URL. We had to do a post request to that. And you can tell which agent you want to run.  
and which webhook you want to run, and then, and also the workflow name that you had to work with. So this is defined by using the query parameters. So then this will be turned into a message, which is called message dot message type dot webhook.  
Then, then that that get delivers to the handler you register with one line of SDK code in your code, so.\..  
This only works in building workflows so that the workflow has to already be running when the call comes in. So these are only for building workflows that is defined in the server. The second one is the temporal update path. So here the URL has to, I mean, we can encode the target of our endpoint call within the URL.  
So you can mention the workflow name and the method name here. So instead becoming a message, it will become a genuine temporal update RPC. And against that method, you will write yourself the tag using the workflow update attribute. So this one works on your own custom workflow process. So there's no.  
built in workflows, you can write your own custom workflows and then it can actually start the workflow for you if it's not running yet. In that case, you can define your own workflow and get it running through this temporal update path. So you can decide on what to use based on this, but.  
Mostly we are like 90% of the time we are using the building path because the workloads are defined already and that is the like go to path when it comes to using this. But you have the freedom to choose this temporal update path as well.  
Okay, now for setting up for, now this is more of a practical sense with the CN service or setting up for a web book, I mean a client project to call a web book, we need to have these credentials as most of you guys know. So we had to have the server URL which is not.  
Credential, but this is the URL that we'll be calling, and then we have to have the agent certificate and the API key for that with the webhook callers.  
OK, so.  
Now this is exactly what the HTTP code looks like in the building part. I'll first go into the building part and will be going deep into the building part. So this is a post request done to this webhooks, ABI user webhooks building part, the URL.  
And there are three required parameters as I mentioned. We have to have the agent name and the workflow name and the webhook name.  
So this webbook name actually is also called as the event name. I mean, you can define event name as the webbook name. So also you can also pass the participant ID as well. This makes sure like this identifies who is calling the webbook endpoint. And this has some.  
required parameters and on the optional side we can also have the authorization token that gets forward straight to the handler and the activation name if you want to target one specific evaluation activation instance and then the timeout seconds which usually defaults into 60 seconds.  
So.  
Again, we have to have the authorization, the tokens with the key that we have generated from the portal, and also the body of the body of the request, which is structured as a JSON payload. So, one thing about this is now these are sent as parameters to send data, because.\..  
This, I mean, this is not using JSON, this is the query parameters because the agent names and the workflow names can contain spaces and, you know, special characters. We can say like my integration agent or something like that, there can be like special characters. So if those lived in the URL part instead of the query parameters.  
We have to, you know, fight the URL path encoding as well, so that's why it has been added to the query parameters.  
OK, so.  
Now the call has been done from the endpoint. Now, when it.\..  
Gets to the CN server, so this is what happens. So, I have like there are some different steps that is defined in the code, so I have divided into like 3 stages based on what data. So, the first one is the stage one is validating and authentication. So, here.\..  
It will be checking the agent name or the workflow name on the webhook name, and if all are present, it authenticates the caller via the API key, and here the tenant is derived from that key, not from anything that caller claims, so it will be validating it properly, and it also it validates the.\..  
time out if it's somewhere between 1 and 300 seconds. And also if an activation name is given, it validates at 2. So that is the validation part. And then the stage two, which is the build and send. So here, after all the validation has happened, it will be reading the raw request body as a string.  
And then it will build a domestic flow ID in the shape of this tenant agent workflow activation. And this activation is actually optional. And this will capture all the inbound HTTP headers into what becomes the message metadata. And then it sends the whole thing synchronously.  
This mean this means like it, if a call has been made, this will be blocked waiting for reply and correlated by a generated request with ID.  
And then the third thing is the response stage. So this one passes whatever you handle return into a book response and it will be applying that directly into the HTTP response and it will be generated the status code or the header or body or everything that will go to the original caller.  
So something that can happen if there was a timeout exception needs, like there are some errors that had been handled. So timeout exception maps to 408 and then cancellation to 40499 and everything else will be mapped into 500.  
Okay, so now in our side, now in the agent side, this is how you have to build the webhook in the agent side. So you have to initialize by initialize the platform by with your server URL and the API key.  
Then you have to register the agent, so you can give out the name, and there is this flag that is called East template. So, what this does is now, if you make it true, this this webhook will be made system scope, meaning a single worker deployment handles this.  
Web book across every tenant and like every the whole system throughout, not just that, so then you can define this workflow by the name.  
And then we have this workflow on webhook. So in here, what this is, this has an AC lambda. So inside it, you have context dot webhook dot name and then the context dot webhook dot playload. So this gives the webhook event name.  
and this goes gives the robot. So you can do your own deserization and do your own logic. So anyway, you can finish it by calling context.response with whatever object you want, and it will be serialized at response. So one thing is this on webhook.  
Uh.  
only works on built-in workflows. So if you try to register your own workflow class, it will throw out an error immediately.  
Okay, so this is a quick reference that I have added. So this is everything that lands on the context web book. When you when you handle the runs, this will be this will be landing on your context web book. So the first thing is name, which is the web book name from the query string.  
the query parameters and then we have the payload, the payload that you'll be sending, it's a role stream.  
And participant ID is the way that you will be identified through the web book. So this defaults to the word web book if there was no past value. And the scope and the authorization are passed through from the query string. And authorization token.  
It's A token that you can use however you like inside your handler. And then the request ID is a service generated correlation ID. And the tenant ID is the resolved tenant and the metadata which lives in the context rather than the message itself. So this.  
is your inbound HTTP headers and I'll, so this is basically for the built-in path only.  
Okay, so.  
Now, we can have three ways to shape our response in the building part, so we can have like 3 levels of control over what the call actually sees back from a fully experienced to 1 linear shortcuts. The first one is the full control, so you can construct.  
That it took response object yourself with an explicit status code. You can define the response here with the status code, the content string, and the content type, and even the custom headers. So, anything you can have any any the custom headers here with the response you can send.  
own custom body response body to a caller and the second one is the context helper. So this is basically a context dot respond. This will be handling the plain object. So this will be serializing.  
We'll be doing the serializing for you and we'll be returning the 200 response. And the third one is.\..  
static factories. So here, the web boot response.ok or bad request not found, it does have error. So you can define any of these shortcuts here. So in that case, it will be handling everything for you by defining this shortcuts.  
So whatever you set becomes a literal HTTP response that will be going back to the caller. But if you throw any, throw your handler, I mean if your handler throws an unhandled exception and you don't have to catch it yourself here if you define it like this.  
OK, so.  
Now, from so far, what I have done was the building part. Now, I'll be like touching this temporal update part as well. So, here the call shape is like this. This is the endpoint that that will be calling the API user book.  
A workflow and the method name, so workflow segment can be either full workflow ID or just a workflow type. If you want CS to resolve or started, all your query parameters get forwarded to your handler with exactly 2 exceptions: the API key and the access token gets shipped out, because if there is anything touching your workflow code.  
You have to your code never even see the credentials, so that is why it's defined like this.  
And so this is the workflow actually that that is happening within this temporal update path. First, the request hits and it will be hitting this endpoint auth policy and the same API key authenticates as before and the tenant resource.  
it from the key. And then those two credentials parameters get stripped out. And then this webhook receiver service, this is second independent check that the tenant in the target actually matches the authentication tenant. And if it doesn't, you will get it 403 back. That's it.  
Defense in depth, and then we have the update service which will file the actual code. So, this will call this execute update with start workflow, which is the real temporal primitive underneath all of this, and.\..  
I will go through in detail on this one in the next slide.  
OK, so here.  
Now, this shows how you can write the handler in temporal update path. So, on a custom workflow class, you can write a method and tag it as workflow update with the name in quotes with the name that you can define as the method, the method name.  
And the signature here matters too, because it takes the string, the dictionary for the query parameters. So the string for the body should be in exact order, because the literal order of the server passes them. So this should be in the literal order.  
As it goes, as the server passes them in, so just like this, just like in the building part, your return value becomes the return HTTP response.  
So the concept of this is like now here.  
This is different from the building part because here it calls a workflow that is not already running. So in that case, when you make the call, it will be up and running and there will be no rest condition where you have to first check if it's running and then separate try to update it. So this can be really advanced.  
over the building path when you require workflow. Where it requires the workflow to be already running. Here you can define your own workflow and run it when you call it, call the webbook endpoint.  
Okay, so as I said, now webhook endpoint should be concerned about the security because this is a publicly available URL. So these are some options that CNC AI has implemented in order to make sure that the.\..  
Web books are really secured in our end, so here this every request that is done to the web book endpoint will be get routed through something called this new workflow options, so it says 5 fields: the first one is ID.  
This a built in, it's a built as tenant agent flow option with the post fix, and then we have the task queue. This is this will pick which pool of workers actually handles the request. Either it can be a shared or system scope queue, or maybe a tenant prefixed queue, and then we have the memo and the.\..  
Type search attributes; this carries metadata, so about this has has metadata about tenants, agent, user, postfix, and some index, some will be indexed for query.  
And then we have the ID conflict policy. This is set to use existing, so this is really important when it comes to idempotency. So, this makes sure that repeated webhook calls will be directed to, I mean, will be will be idempotent.  
If the same one endpoint was like same target and same one point was hit twice, this will be get routed to the same running backflow instance without creating duplicates. So here, even though the workflow segment in a temporal update URL is technically something.  
an attacker could try to manipulate. So this standard is never taken from that string. So it is always rebuilt from the API key that authenticate the context. And that's the actual defense that this implements against the public, the network.  
Okay, so.\..  
In the beginning, I told you that there are some like 5, four things that we have to make sure when implementing a web book. So this is how CNS has made sure that everything is up to the standard that is needed for a web book. The security, idempotency, and the timeouts and sync versus same things, everything is implemented here.  
So, first, when you can consider the authentication, so here it is preferred to have a bare header, but the older query string API key style is is still technically working, but it can log over only, but anyway, this has a proper authentication mechanism that can.  
That protects our endpoint from the external cores, and then the tenant isolation. So, this is from the key, and, like we saw, it will be like we saw earlier, it will be double checked, not just assumed ones, and then the credential stripping, so API key and the access token are physically removed.  
from what we are sending from the workflow, so that the workflow code will never see these two.  
And the third one is, the 4th one is the timeout. So this deferred based on the path. You can define it to default 60 seconds, so you can tap it until 300. So, but for building ones, it's fixed for 30, and it is.  
60 and cap to 300 for building. For temporal one, it's cap fixed 4.  
Thirty seconds.  
And for the item potency, like I said earlier, so if a webbook host target a workflow that's already running, CN's routed to the same existing instance instead of spinning up a duplicate. So this will be calling it once and when calling it again to the same target, so the same instance.  
It will be going to the use 16 method that I defined earlier, so this will be make this will make sure that accidental duplicates and deliveries if by default, and without you have you don't have to write any data logic yourself and the routing layer, and also the rate limiting, so both endpoints are protected with.  
rate limiting for against enumerations and abuses. And the final one is the sync semantics. So here the coreless connection stays open until you return a real completed computed result. So this will not be if I and forget which accept to.  
202.  
Okay, so another thing that I had to mention is now, so far I've been talking about the inbound webbooks that is in the CNS. Now I will be, there's another part in CNS server which handles outbound webbooks as well.  
So, here now, since the books can go both directions, so it can fire the books outbound, so that means, like, if something happens in our platform, it can call you, I mean, call you in your application as well. So, here, how it works is.\..  
We have 3 stages here. The first one is subscribe, subscribe. So you can register a book record here with the workflow ID, the callback URL, the event type, and the secret and this active flag. So here you are basically telling that CNC AI CN server that.  
This is my URL. You can call it whenever an event happens, when I want to hear about it. And the second one is the publish and queue. So this event actually fires somewhere in the platform. So webhook event publisher is the one that is getting fired. So this looks for every app.  
The subscription that is registered in our in the system, and it will be matching by the event type, and we'll be writing the web book delivery with status pending for each one, so there's a durable queue there, so once I mean the queue is.\..  
Working, it will be sending responses to the registered subscribers.  
And the third one is the dealer. So this is a background worker. So this work webhook dispatcher service will be claimed the deliveries using some multiple dispatcher instances and it will not double send because the post because of the mechanism that is.  
Introduced, and.\..  
It will be posting the payload to your callback URL that you have registered in the beginning. And if it falls, if it fails, it will be retrying the back off and there will be a maximum attempts count that will be retried. And finally, marking it as failed.  
So, here, from what I've seen, like there are around 20 plus event types that has been registered here, like the tenant creator, user creator, such, so and so on, which we can subscribe into, so.\..  
Based on this, we can get the request back from them saying that this has happened, and we can get the data from this outbound web.  
Yeah, so here also in outbound a book as well, they have a.\..  
Solve these four questions that I mentioned earlier: the security, idempotency, timeout, and the async. This will be sending on the this will be following on the sending side on the receiving side.  
Okay, so that's it for the content or the theory of this one. Now I will try to do a small demo on how we can.  
Use this actually, so I wrote a small demo like webhook tomorrow agent, so you can see that.  
The things that I mentioned earlier is.\..  
Configured here, now you can register the your the agent and you can add the like the names and the payload and the participant ID that you are be sending and then based we can we can like process this the request that we have.  
that we get and then send the response based on the request that we get. So this web application is up and running. I have it running. So what you have to do with now I'll be.  
Yeah.  
Doing a request for this agent, so this will be going. I mean, this is the external folder which will be going through the CN server, and it will be getting into my agent, so once it hits this, we can see that the web book or the complete, the web book was received.  
And we are getting a response, 200 response saying that it has been a hit and we can get the response from that. So that is the happy part that we can get a 200 request. There are like some other responses we can get.  
To know if we do a bad request.  
Yep.  
It will be processing it and sending that the payload is not there. So in that case, it will be returning the response saying that it is 400. The payload is missing. And also.  
Similarly, if you are not sending the authentication key, again, we can get the error saying that authentication is required. Like that. So this is how the webhook works. It will be going through the server, CN server, to our agent.  
And with the the external server will be getting the response.  
Yeah, so.  
That is.  
Basically, all I do, uh.  
Yeah, that is the end of my presentation, actually. If you have any questions, you can ask.  
Okay, then seems like no questions. We can wind up the session. Thank you for coming.

__  
Diyanada Gunawardena   __35:03  
Get in, Høivik.

__  
Hasini Ariyapperuma   __35:04  
Thank you, Dilhani.

__  
Dilhani Gamhatha   __35:05  
I.

__  
Yasanka Jayawardane   __35:06  
You need anybody?

__  
Dilhani Gamhatha   __35:06  
Hey.  
Right.

__  
Claudia Dias __stopped transcription

---
