# 22 - Platform 3 - Agent-to-Agent (A2A) Communication

> Consolidated training documentation generated from the `Trainings/22 - Platform 3 - Agent-to-Agent (A2A) Communication` folder.

## Source Files

- Article - Platform 3 - Agent-to-Agent (A2A) Communication.docx
- Training Content Used.pptx
- Transcript.docx

---

## Article - Platform 3 - Agent-to-Agent (A2A) Communication

# Agent-to-Agent Communication in Xians
As AI systems become more capable, a single agent is often expected to perform many different responsibilities—from understanding product knowledge and retrieving information to calling APIs, interacting with databases, handling workflows, and obtaining human approvals. While this approach may work initially, it becomes increasingly difficult to scale, maintain, and govern in production environments.

To address this challenge, Xians adopts an __Agent-to-Agent (A2A)__ communication model that enables specialized agents to collaborate while remaining independent. This session explored the concepts behind A2A, how it is implemented within Xians, common collaboration patterns, design considerations, and a practical demonstration of the protocol in action.

## Why a Single Agent Is Not Enough
Early AI systems typically consisted of a single chatbot responsible for handling every aspect of a user's request. As production systems evolved, these agents were expected to:

- Understand multiple business domains
- Access tools and APIs
- Retrieve information from databases
- Execute workflows
- Manage permissions
- Obtain human approvals
- Interact with other systems

Although placing all of these responsibilities into one agent appears simple at first, it eventually creates what can be described as a "god-agent"—an agent that becomes difficult to trust, debug, scale, and maintain.

Instead of continuously expanding one agent's responsibilities, Xians promotes specialization by dividing responsibilities across multiple focused agents.

## Specialization Through Independent Agents
Rather than one agent owning every responsibility, Xians encourages a collection of specialized agents, each responsible for a clearly defined area.

Typical responsibilities include:

- __Coordinator Agent__ – Receives the user's request, understands the intent, and manages the overall flow.
- __Knowledge Agent__ – Retrieves platform, product, or documentation knowledge.
- __Action Agent__ – Executes APIs, tools, and system operations.
- __Approval Agent__ – Handles workflows requiring human review.
- __Scheduler Agent__ – Manages delayed, recurring, or long-running work.

Each specialist maintains its own:

- System prompt
- Knowledge base
- Tools
- Data
- Reasoning process

This separation makes systems easier to build, test, replace, and maintain. Individual agents can evolve independently without requiring the entire solution to be redesigned.

## The Need for a Communication Standard
Splitting responsibilities introduces a new challenge: how do independent agents collaborate?

A coordinator agent must be able to:

- Discover available specialist agents.
- Determine which agent is capable of completing a task.
- Pass only the relevant context.
- Track delegated work.
- Receive responses in a standardized format.
- Observe the complete execution flow.

Without a standard communication boundary, every interaction between agents becomes a custom integration.

This is the problem that the __Agent-to-Agent (A2A) protocol__ is designed to solve.

## What Is the A2A Protocol?
The A2A protocol provides a standardized communication boundary that allows one agent to delegate work to another while allowing both agents to remain completely independent.

The coordinator agent is responsible for understanding the user's request and determining which specialist should perform the required work. The specialist then executes its own reasoning using its own prompts, tools, and knowledge before returning the result.

Importantly, A2A does __not__ merge agents into one larger agent. Instead, it enables independent agents to collaborate through a common protocol.

## A2A vs APIs vs MCP
Although A2A, APIs, and MCP all enable integrations, they solve different problems.

An __API call__ represents a traditional service-to-service interaction. A fixed request is sent to a predefined endpoint, which returns a predictable response.

__Model Context Protocol (MCP)__ enables an agent to access external tools, plugins, or application resources.

__A2A__, however, delegates responsibility to another autonomous agent. Rather than invoking a tool, the requesting agent asks another intelligent agent to complete part of the work. The receiving agent performs its own reasoning and uses its own tools before returning the result.

## Core Concepts of A2A
Several concepts form the foundation of the protocol.

### Agent Card
An Agent Card defines the identity and capabilities of an agent, including:

- What the agent does
- When it should be used
- Expected inputs and outputs
- Sample prompts
- Workflow information

This allows other agents to understand when delegation is appropriate.

### Message
Messages carry communication between agents and may contain text or structured information.

### Task
A task represents the specific piece of work delegated to another agent.

### Status
Delegated work progresses through statuses such as:

- Submitted
- Running
- Completed
- Failed

Tracking status allows the coordinating agent to understand the progress of delegated work.

### Artifact
Artifacts represent the output returned by the specialist. Responses may be free text or follow predefined schemas.

### Context
Only the necessary context is transferred between agents, allowing each specialist to work independently while maintaining continuity.

## The User Experiences a Single Assistant
One of the most important characteristics of the A2A model is that the user never interacts directly with specialist agents.

From the user's perspective, there is only one assistant.

Behind the scenes:

1. The coordinator receives the request.
2. The coordinator determines whether specialists are required.
3. Requests cross the A2A boundary.
4. Specialists perform their work independently.
5. Results return to the coordinator.
6. The coordinator composes a single response for the user.

This hides the complexity of multi-agent collaboration while providing a seamless user experience.

## A2A Within Xians
Within Xians, A2A is integrated into the wider Platform 3 architecture rather than existing as an isolated protocol.

Agents first register themselves with the platform, exposing information such as:

- Agent descriptors
- Workflow names
- Supervisor workflows
- Sample prompts

Delegation can occur in two ways:

- Between workflows running within the same runtime using __XiansContext.A2A__
- Between independently running agents through the __Converse API__

Every delegated interaction is observable through reasoning traces, conversation logs, execution logs, and response tracking.

Because A2A integrates with the rest of Platform 3, delegated workflows can also leverage capabilities such as messaging, document retrieval, scheduling, Temporal workflows, human-in-the-loop processes, webhooks, observability, and shared tenant-scoped data.

## Common Collaboration Patterns
Several collaboration patterns can be implemented using A2A.

### Direct Delegation
A coordinator sends one focused task directly to a specialist and receives a response.

### Manager–Worker
A coordinator breaks a larger task into multiple smaller tasks that can be delegated to several workers.

### Sequential Handoff
One specialist completes its work before passing the result to the next agent in the workflow.

### Human-Gated Flow
Execution pauses until a human reviews or approves the work before the workflow continues.

## Design Guardrails
Although multi-agent systems offer flexibility, they introduce new architectural considerations.

Important guardrails include:

- Avoiding circular delegation where agents repeatedly call each other.
- Preventing unnecessary creation of many tiny agents.
- Defining clear ownership boundaries between agents.
- Passing only the context required for each task.
- Considering the cost of multiple reasoning operations across agents.
- Maintaining comprehensive logging and traceability to simplify debugging.

These practices help ensure that multi-agent systems remain maintainable and observable in production.

## Demonstration
The session concluded with a practical demonstration of A2A implemented within Xians.

The demo consisted of:

- A __Support Coordinator__ responsible for understanding user intent.
- A __Billing Specialist__ responsible for billing-related requests.
- A __Policy Resolution Specialist__ responsible for policy decisions.

Each specialist registered its own Agent Card, exposing its capabilities, descriptions, sample prompts, and workflow information.

The coordinator first identified user intent using a simple keyword-based approach. Based on the detected intent, it delegated work to the appropriate specialist through the Converse API. Specialists performed their own reasoning using their own mock datasets and services before returning structured responses.

Several scenarios were demonstrated:

- A billing inquiry delegated to the Billing Specialist.
- A request requiring both billing validation and policy evaluation, demonstrating sequential delegation across multiple specialists.
- An ambiguous user request where the specialist requested clarification rather than providing an incorrect response.

Throughout the demonstration, reasoning steps, delegation decisions, execution traces, and composed responses were visible, illustrating how Xians provides full observability across agent interactions.

## Conclusion
Agent-to-Agent communication enables complex AI systems to scale by replacing large, monolithic agents with specialized collaborators. Through standardized delegation, independent reasoning, and comprehensive observability, Xians allows multiple agents to work together while presenting users with a single, unified conversational experience.

By combining specialization with standardized communication, the platform makes multi-agent systems easier to develop, maintain, and extend while supporting production-ready workflows across Platform 3.

---

## Training Content Used

### Slide 1

Agent-to-Agent Communication in 

Xians

How specialized agents collaborate across protocol boundaries

PLATFORM 3 KNOWLEDGE SHARING • UVINDU PATHIRANA

### Slide 2

One agent cannot own the whole system

In production, responsibilities multiply faster than one agent can manage.

01 / KNOWLEDGE

Domain knowledge

Support, billing, policies, documents, product knowledge

02 / EXECUTION

Actions & tools

APIs, databases, workflows, external systems

03 / CONTROL

Control concerns

Permissions, tenant context, logs, approvals, retries

PLATFORM 3 KNOWLEDGE SHARING • UVINDU PATHIRANA

SYSTEM OUTCOME

Result: a god-agent that is hard to scale, debug, govern, and trust.

### Slide 3

The better model is specialization

Each agent owns a focused responsibility, with clear boundaries.

01 / ORCHESTRATION

Coordinator Agent

Routes the request and manages the overall flow

02 / KNOWLEDGE

Knowledge Agent

Retrieves platform, product, or document knowledge

03 / EXECUTION

Action Agent

Executes tools, APIs, and system operations

04 / APPROVAL

Approval Agent

Handles human review and decision points

05 / SCHEDULING

Scheduler Agent

Manages delayed, recurring, or long-running work

### Slide 4

Specialization creates a new problem

Once agents are separated, they need a clean way to work together.

01 / DISCOVERY

Find the right agent

Which agent can handle this part of the task?

02 / CONTEXT

Send the right context

What does the other agent need to know?

03 / STATE

Track the work

Is the task pending, running, or waiting?

04 / OUTPUT

Return results

How does the specialist return an answer?

05 / OBSERVABILITY

Stay observable

Can we see which agent called which, and why?

INTEGRATION BOTTLENECK

Without a standard boundary, every agent integration becomes a custom integration.

### Slide 5

A2A is the communication boundary between agents

It lets one agent delegate work to another agent through a standard protocol.

AGENT 01

Coordinator Agent

Identifies what needs to be delegated

Request

Request

Response

Response

AGENT 02

Specialist Agent

Performs focused agentic work

CORE PHILOSOPHY

A2A is not about merging agents together. It is about letting agents collaborate while staying independent.

THE BOUNDARY

A2A Protocol

Standard boundary for agent communication

Discover

Delegate

Coordinate

Return output

Interoperate

### Slide 6

A2A is not MCP. It is not just an API call either.

They solve different integration problems.

01 / ENDPOINT

API call

Service

Service

02 / RESOURCES

MCP

Agent

Tool / Data

03 / DELEGATION

A2A

Agent

Agent

Fixed system operation

Tool and data access

Agentic delegation

### Slide 7

A2A is built around a few simple concepts

You do not need the full protocol spec to understand the flow.

01 / ENTITY

Agent Card

What the agent is and what it can do

02 / PROTOCOL

Message

Communication between agents

03 / EXECUTION

Task

Work delegated to another agent

04 / LIFECYCLE

Status

Submitted, running, completed, or failed

05 / OUTPUT

Artifact

Output from the remote agent

06 / CONTEXT

Context

Continuity across interactions

### Slide 8

A simple A2A flow

The user sees one assistant, but multiple agents may collaborate behind the scenes.

01 / USER EXPERIENCE

1. User Request

A request enters through the main assistant.

06 / RESPONSE

6. User Answer

The final answer is shaped into one user-facing response.

02 / COORDINATION

2. Identify Need

Coordinator decides the task requires a specialist.

05 / INTEGRATION

5. Return Result

A response, status, or artifact comes back.

03 / A2A BOUNDARY

3. Call Specialist 

The request crosses the A2A boundary.

04 / EXECUTION

4. Perform Task

Specialist uses its own prompt, tools, and data.

A2A BOUNDARY

### Slide 9

Where A2A sits inside Xians

In Xians, agent collaboration is shaped by workflow, conversation, and descriptor layers.

01 / AGENT REGISTRATION

Registered agent workflows

Agents expose descriptors, supervisor workflows, sample prompts, and workflow names that can be targeted by the platform.

02 / COMMUNICATION PATH

Workflow or conversation routing

Same-runtime workflows use 

XiansContext.A2A

. Separate running agents use platform conversation routing through the Converse API.

03 / OBSERVABILITY LAYER

Traceable delegation

Reasoning steps, tool execution logs, conversation traces, and responses make cross-agent delegation debuggable.

### Slide 10

A2A is connected to the rest of Platform 3

Agent collaboration depends on the surrounding platform capabilities.

Messaging

Requests, responses, and task updates

Knowledge

Platform, product, and document retrieval

Human-in-the-loop

Review, approval, and decision points

Document DB

Shared state and tenant-scoped records

A2A Communication

Agent collaboration boundary

Scheduling

Delayed, recurring, or resumed tasks

Webhooks

External events that trigger agent flows

Temporal workflows

Durable long-running processes

Observability

Trace and debug cross-agent interactions

### Slide 11

Common ways agents collaborate

Most A2A use cases follow a few simple patterns.

01 / PATTERN

Direct delegation

One agent calls one specialist for a focused task.

Support Agent → Billing Agent

Agent A

Agent B

02 / PATTERN

Manager-worker

One coordinator breaks a larger task into smaller parts.

Research Manager → Search, Summary, Report

Coord

Worker 1

Worker 2

Worker 3

03 / PATTERN

Sequential handoff

One agent completes its part, then passes the result forward.

Intake → Verification → Action

Agent A

Agent B

Agent C

04 / PATTERN

Human-gated flow

The process pauses for review before continuing.

Agent → Approval Agent → Human Review

Agent

Approve

Human

### Slide 12

A2A needs guardrails

Without clear design rules, multi-agent systems can become harder to debug than single-agent systems.

01 / DESIGN RISK

Circular calls

Agent A calls Agent B, then B calls A again.

02 / DESIGN RISK

Too many tiny agents

Every small task becomes a separate agent.

03 / DESIGN RISK

Context leakage

Agents receive more data than they actually need.

04 / DESIGN RISK

Weak ownership

No clear boundary for which agent owns a decision.

05 / DESIGN RISK

Hidden cost multiplication

One user request can trigger many model calls.

06 / DESIGN RISK

Poor tracing

Teams cannot see where the flow failed.

### Slide 13

Demo: one agent delegates to another

We will use the simplest useful A2A pattern: direct delegation.

XIANS TELEMETRY & EXECUTION TRACE

Logs, task visibility, and real-time execution trace

The platform monitors and records all communication across the boundary below.

USER REQUEST

User Request

COORDINATOR

Decides Needs

A2A BOUNDARY

SPECIALIST

Specialist Task

Flow:

 User enters task 

→

 Coordinator evaluates 

→

 Delegates via A2A Boundary 

→

 Specialist executes 

→

 Output returns back to user.

DEMO STEPS

Start both agents

Send request to coordinator

Delegate through A2A

Return specialist result

Inspect logs / telemetry

### Slide 14

Questions?

Specialized agents are useful only when their communication is 

standardized, observable, and controlled.

---

## Transcript

__Agentri Training (Physical session)-20260710\_093204-Meeting Recording__

July 10, 2026, 4:02AM

48m 5s

__  
Claudia Dias __started transcription

__  
Uvindu Pathirana   __0:35  
Oh yeah, just let me know if you can.  
See this.

__  
Claudia Dias   __0:42  
Nancy.

__  
Uvindu Pathirana   __0:45  
Okay.  
Okay, so team, basically today going to talk about this agent to agent protocol and how that sits inside of the CNS platform. This is not particularly going to be a deep.  
protocol specification work through. I think I will keep it more practical. I will explain the concepts 1st and then show you a small demo at the end.  
Aam.  
So, yeah.  
So, before we go into this protocol, Dev.  
you know, came into the industry lately, we need to understand what actually made the need for this protocol in the 1st place, right? So we know that in the previous couple of years.  
agents start becoming more than just one chat bot sitting in front of a user, right? So especially once we start building agents for actual systems, they will need to work with tools, work, and then workflows.  
Maybe get human approvals, get, and they will have allowed permission scope, and then also maybe with other agents as well, right, so.\..  
So, it's when we when we build a system, first we we sort of go in to put everything into one agent, we will give it the product knowledge, maybe some tool access, and maybe we'll ask it to call some API calls and also give it database access.  
And if there is any human approval needed, we will add this as well to the same agent. So at the very beginning, this feels simple because there's only one agent to sort of think about.  
But we, when we go into a production environment, it does not scale very well, and it also becomes a lot messy, right? So it's not just answering inside of a specific scope, it will have, now we will expect it to sort of understand the domain and.  
You know, decide what action to take and maybe respect the boundaries, permissions, and everything.  
So this is what I have meant here as a.\..  
good agent. So it's not that one agent is weak, but the problem is that it becomes too, it becomes like very hard to trust and too many responsibilities are hidden inside one place. So instead of making one agent bigger, we, the.\..  
The best thing we can do is actually split the responsibilities.  
So then we will have a specialized model. There will be some sort of a coordinator agent who will not know everything in the app, but its main responsibility will be to actually manage the flow once it receives the request.  
it will understand what needs to happen and it will understand what other agent to actually talk to to get things done.  
Um.\..  
So now when we divide these responsibilities, there will be another agent specifically having the platform knowledge and documentation knowledge that will handle that part. And if anyone needs to call tools, APIs, and system operations.  
on another agent will be there if some part of in the workflow needs human approval, there will be another agent to handle that part. So likewise. So, you know, this makes the systems easier to build, easier to test, and maybe easier to replace as well.  
Right, if, if some of the logic inside of 1 agent changes, I need, I don't need to actually rewrite the entire agent system, maybe I can just replace that agent.  
But even though this is simple, I think this creates a new problem that.\..  
Is that how?  
how do they coordinate, right? There should be a standardized way for them to coordinate because the coordinate agent has to 1st discover what agents it has under it, right? And then it, when it gets a receives a request, it will have.  
to know what the user's intent is and which agent to delegate that to, or maybe a multiple set of agents. And then there will be context when one agent calls another one, you know, it should not send everything. It should send a specific prompt to that.  
And also, it has to sort of, you know, track the state, especially to know everything might not complete immediately, so it need to track what the other agent is doing.  
And there should be, we should expect the output in a standardized way, and also everything, everything has to be observable in the end, otherwise.  
If you don't have way to actually observe what's going on, then you know it becomes hard in a production in order, right? So, this boundary that that when agents talk with each other, that boundary is the.\..  
The protocol, so.\..  
So, this A2A protocol, which.\..  
which Google and also with I think the Linux Foundation, they have created a standardized protocol for this exact issue.  
Right, so I have shown in the flow that on the left, we have a coordinate agent. It does not do every task by itself. Its job is to understand the request and then decide what needs to be delegated. So in the middle, we have the.\..  
Boundary, this is the standard way coordinator sends work to another agent, and on the right side we have the specialized agent.  
So this agent will have its own knowledge base, will have its own system prompt, will have its own tools and data, and it will reason independently from other agents.  
So.\..  
We are not merging these agents together, they stays independent. The protocol only acts as sort of a boundary to just send and get information back, right?  
So then it might.  
become a bit confusing since there are also some other keywords that gets used like MCP and API calls. So the main.  
Main difference between these and.\..  
This agent to agent delegation is that, so if you take an API call, it's sort of something that is only from service to service, right? You call an endpoint and you pass a fixed input and then you will get a fixed output.  
Right, so that is something that an API call. An API call would not understand what your intent. You cannot be vague. There should be a certain way you have to pass data and get something back. MCP is a bit different. MCP is sort of a tool.  
It it when an agent calls an MCP, it will actually.  
you know, get some information from an app or a plugin. So that is what MCP is. But A2A is basically that.  
You are not just calling a tool, you are just you are asking another agent to take responsibility for part of the work, so.\..  
And that agent will, as I said, it will have its own reasoning and its own tools, and it will completely live independent. Does not have any dependency between other agents, so it does not have to be like everything.  
Hard-coded like an API code, so.\..  
Oh.  
Now this protocol has basically a few concepts we need to understand. So this, the first one is something called an agent card.  
An agent card is what defines the agent's identity and what it's capable of, right? Sort of something like, what is this agent? What can it do? And when should it call another agent, right? So this.\..  
And the second thing is the message. So it can have been communicating between agent, it will.  
It can contain text or structured data, whatever the protocol supports. And then there should be a task, an actual task that is being delegated for the other agent to do a piece of the work.  
And then it also we have to track the status of it. So it will have a couple of statuses like maybe a running state, a completed, or maybe it failed. So it matters because the agent who delegated the.\..  
work needs to know what's going on. So then we have the artifact and context. So artifact is basically what it returned and we can define how the output should be like. Is it just going to be free text or maybe you can.  
Provide A schema via the agent has to reply, so likewise.  
So to show the flow in a simple diagram.  
Something to say, something to understand is that the user will.  
Actually, the user should not know the complexity behind this system at all.  
Right, it will, so for the user, it should feel like it's talking to only one agent and it should feel like only one agent is replying it back.  
But behind the scenes, the request may go through multiple agents and  
the coordinator has to decide that, right? It can be one agent, it can be a multiple set of agents to come to the conclusion. But however, the user only connects to one agent. So when all those specialists finishes their work,  
The result comes back to the coordinator and the coordinator should actually shape the answer in a way that is good for the use. So we do not let the specialist get connected. They don't get connected to the chat.  
The user will only be connected to 1 coordinate agent. So that is 1 important.  
Thing to understand.  
So, if you guys have any questions until now, we can ask Spacekit.  
We can go to the next slide.  
So.  
So in CNS, we.\..  
That this protocol is actually, yeah, so the in CNS, this is not just a protocol between two agents, so it it it sits in the it sits inside the way that agents are actually registered and how.  
Um.\..  
the workflow sites post. So first agent.  
The agent has to get registered in the system and then it has a multiple set of paths available to connect to another agent.  
O.  
In CNC, as we know, there are two ways that another agent can be created. One is as a built-in workflow, or else it'll be entirely separate.NET container.  
So, in CNS, there are you can actually delegate in both ways. The SDK level, SDK level path you have to connect to a built-in workflow is the.\..  
CNS context dot agent to agent is the SDK level path, but if the agents are running in a separate.  
entirely separate.NET workflow,.NET process, then you will have to use the Converse API to make an HTTP call to that agent. So I will show the second one in my demo.  
And then third is the traceable layer where you should use the CN slip and every agent can stream their logs into CN whatever is necessary.  
So, so what we need to realize is that this is not something that is independent to sit side isolated, it can.  
It is pretty much the same context as other usual agent. We are just letting them delegate. So they are pretty much connected and they can use pretty much every other feature in the platform 3. So those things are not very different.  
This uh, it we implementation as well.  
Oh.  
So, now we we now that we have an understanding about the protocol and it's fine, so we can.  
We can talk about the common ways that you know they can delegate. So one first one is the most basic way you can delegate that is the direct delegation just.  
The agent just directly delegates into another agent and gets a response.  
Aam.  
Another pattern would be a managed worker.  
Um, the the coordinator will break it down to smaller um parts, and then.\..  
delegate them to the relevant agent. It might run a search agent to get some searches and.  
another software agent so it can parallelize this as well. Or we can have the sequential handoff pattern. This, you know, when one agent completes it, it can also sequentially hand off to another agent without coming back to the coordinate.  
And then we have a whole human-gated workflow, if.\..  
If you need any human review in the middle, we can do this as well.  
So before we go into the demo, I will.  
Say the main guardrails we had to put.  
Um, before we actually.\..  
These are the risks that we can face when creating these. So the first one is the circular calls, right? The circular calls is.\..  
Basically, when agent A calls another agent B, and if the agent B also calls A again, they might be stuck in a reasoning loop that is some sort of risk.  
And the other thing might be having too many agents. So we might get, like, we might create many, many agents for very small responsibilities. So that also need to be thought before designing a system.  
And then there's other things like when we have no clear boundary and if we have two agents doing pretty much the same thing, then that might also be an issue.  
So there should be a clean boundary between the coordinator to understand, okay, what this agent does and what it does not, likewise.  
And also, we have to keep in mind that, as I said, every agent can.  
Reason on its own.  
So depending on how many agents we call the.\..  
Cost factor should be thought about as well, so they will make their own LLM calls, do reasoning and come to conclusions, so that is something to keep in mind, and then we have, if we do the poor traceability, so a logging.  
Should be done properly to.  
Um.\..  
So I will show that in the demo how logging has been set up. So.  
That is one thing to keep in mind.  
So that is pretty much the concept of A2A. I can actually move.  
Into the demo now, so yeah, yeah.

__  
Sameer Basil   __20:25  
interrupt. Are there any alternatives to the A2A protocol? Oh, is that the go-to one?

__  
Uvindu Pathirana   __20:35  
So that being a protocol, pretty much everything is, I think, getting adhered to that. Simon, I maybe there is a.\..  
Maybe there are, but it's created by Google, and I think also the Linux Foundation is also supporting that, so that.\..

__  
Sameer Basil   __20:53  
Okay, I was just, I was just curious because MCP, I remember during the early stages and Tropic came out with it, but there were also other competing ways to do it. I was just wondering. Okay.

__  
Uvindu Pathirana   __21:04  
Yeah.  
Yeah, so but basically MCP was also given to the Linux Foundation and they are, I think, maintaining that. So that, yeah.

__  
Sameer Basil   __21:12  
Okay, okay.

__  
Poornima Kahatapitiya   __21:14  
But.  
Just to add on that, there's this protocol called ECP, same Linux foundation maintains it, but that's a different purpose, like same same thing, but for a different purpose.

__  
Uvindu Pathirana   __21:27  
Okay.  
Okay, same thing as MCP.

__  
Poornima Kahatapitiya   __21:32  
No, same thing as A to A, but A to A is like agent to agent, but ACP is like you can have agent to agent plus agent to other system boundaries as well, yeah.

__  
Uvindu Pathirana   __21:34  
Oh, okay, okay.  
Okay.

__  
Poornima Kahatapitiya   __21:45  
That's also done by the Linux Foundation; you can just.

__  
Sameer Basil   __21:49  
Okay.

__  
Uvindu Pathirana   __21:49  
Okay.

__  
Sameer Basil   __21:51  
Alright, thank you, Uvindu.

__  
Uvindu Pathirana   __21:53  
Yeah, yeah. So I can actually share my screen and show you guys the demo here.  
Yeah, so I will first demonstrate on the code level how everything is set up and then I will show in the agent studio.  
What it looks like?  
Hope you can see the screen and just let me know.  
Odd.  
Hope you can see, but let me know if not, okay.

__  
Sameer Basil   __22:47  
Maybe increase the font by like a little bit if you can.

__  
Uvindu Pathirana   __22:48  
So basically.  
Oh yeah.  
Is that enough?

__  
Sameer Basil   __22:54  
All right, much better, yeah.

__  
Uvindu Pathirana   __22:57  
Yeah.  
Um.\..  
So, basically, I.\..  
I have a Docker compose running, and that is running CNS temporal and agents to do in Docker, and I have three agents running in as processes in terminals, and those two.  
are connected to the CNS and they're streaming their logs into the server.  
And this is a code base, so.\..  
Basically, the interesting part is this agents folder. So in here, I have three agents set up.  
One is a support coordinator and.  
So this one is the main coordinator that will delegate and.  
pretty much will handle all of the users request. And then we have two specialists. One is a specialist in billing. The other one is a specialist in policy related stuff.  
So in the main program, CS in the coordinator, I have actually registered the agent in CNS with those agent with a similar one for the agent card.  
So you can see we have set up a name here and a summary of what this agent does and also a description of how to contact these agents which elements to actually pass through the so this will actually be seen by so this is a coordinator so.  
It will.  
it will show. So again, then we have set up some sample prompts as well.  
And, um, I have.\..  
Define this as the supervisor workflow.  
for this.NET process. Again, for this demo purpose, I'm actually not using the inbuilt workflows. I'm using entirely separate containers and the Converse API to talk with the other agents, right?  
So this same way the.  
The billing agent will also have an agent card.  
Saying what is its name and description, so.  
It will show what it gets as the inputs, outputs, and what are the limitations, and it will also have some sample prompts if here.  
So the same way the resolution specialist is also set up.  
It will register the system, and.\..  
The support coordinator in the.\..  
In the example, I can show you that we have we have to specify the workflow names, so this is a supervisor workflow, and we have set the billing specialist as well.  
So this, if this changes frequently, you can move it to an environment or you can keep it hard-coded as well.  
So here in the coordinator options I have set up.  
Um.\..  
You know, the two things to actually get this workflow type.  
specialized since we have saved it in here. So this function will invoke this and it will combine the agent name with the workflow name and return it to the supervisor agent, the support coordinate. So that is how it gets to know where each agent sits.  
It, it, it, it just not finds the other agent from natural language, it will.  
actually see what are the possible workflow types for it to actually delegate.  
Um.\..  
So then we have the.  
Support coordinate agent basically set up here.  
So in this, it will have something called an intent pass. So what this basically does is.\..  
Sorry.  
Yeah.  
So what this basically does is when it receives a message from the user, it will actually try to see what is the intent of this by actually passing it here. Now for the demo purpose, I have actually hard-coded the intent system. It will.  
try to match with keywords. It will try to see if it has invoice in it, if it has billing or something related to some policy or else to understand the intent. But in a production environment, if this is not sufficient, if this thing cannot find the intent properly, we might.  
send it to an MLM to understand if the message is vague. But for this purpose, one of these keywords actually have to stay in the prompt for the coordinator to understand the intent. Once it does.  
The intent pass will say which agents are needed for this, and then.\..  
It will.  
Hand it, hand it over and get a response, so we have the delegate.  
Method that will delegate it, sending the context and request ID and participant, and they will send the replies, so I will.  
Move through these quickly since we're running out of time, so.\..  
Basically.  
Then we have the converse delegate method, which is what basically delegates this as a HTTP request to another agent, and it will have these things, and then we have the when the specialized.  
returns response we will also trace the response with the logging and everything.  
So I will now show the billing specialist agent.  
So this agent basically has its own.  
mock data set. I have not connected it to a database, but it have this billing data. So this billing data is where it acts as a database to get this and only this specific agent has access to this data set. And then we have a mock data set.  
Billing service set up to.  
Just do the basic.  
It will act as a basic service if it has to reinvestigate or something, it will act as a basic service.  
For this agent.  
So in here, when it receives a request, it will pretty much do the reasoning, call the services, and handles the data. And once it's done, it will reply to the coordinate agent.  
So that is how it works and in the data set I have some entries.  
with a couple of invoices for the agent to handle. Then we have the policy resolution specialist, which is, again, pretty much the same thing. It has its own JSON file to access, which it.  
Only can access, and it will have a policy decision service to.  
You know, this.  
To get data from the, and yeah, Erik.  
Yeah, good.

__  
Poornima Kahatapitiya   __32:12  
Well, you know, this one question for this for A2A, we don't necessarily, it's not mandatory to have a coordinator, right? There can be a decentralized approach where each agent has all of the agent cards visible and then it picks the respective agent to handle, right?

__  
Uvindu Pathirana   __32:30  
Yeah.

__  
Poornima Kahatapitiya   __32:32  
We don't have.

__  
Uvindu Pathirana   __32:33  
Yeah, that is also possible. For this specific demo, I think I chose that because it can understand the intent and show how things get delegated. But that is also possible.

__  
Poornima Kahatapitiya   __32:34  
Yeah.  
Mhm.  
Okay, okay, cool, cool, cool. Because why I asked that is if we have a coordinator, we might need to, because it's like a routing, then if you have a lot of agents, we might need to overload the intent numbers with all of that routing, right?

__  
Uvindu Pathirana   __32:48  
Poornima, yeah.  
Hmm.  
Yeah.

__  
Poornima Kahatapitiya   __33:07  
In that, in that case.

__  
Uvindu Pathirana   __33:08  
Yeah, so.\..

__  
Poornima Kahatapitiya   __33:10  
What's better, like to have centralized or decentralized? What's normally the recommendation?  
That they give.

__  
Uvindu Pathirana   __33:17  
Um.\..  
Yeah, so normally there should be a centralized agent facing the user, right? So, in a chat, we usually don't like, so I think if you remember, the early versions in had you sort of delegate that to another agent, and that agent gets connected to the chat. I think we had some version like that.  
in the early days, but this new protocol will basically try to keep one agent facing user to avoid current. So it's the same thread. It will have the user's cut text and everything when it replies.  
But yeah, I think the agent.  
necessarily does not have to have all of the agents like this. If you have 10 agents in the system, maybe the support coordinator might not need to know about all of the 10. It might need to know about three of the agents, but then the policy specialist can know about another three sub-agents under it.  
So that might be an answer to avoid the.  
avoid actually spoiling its context.

__  
Poornima Kahatapitiya   __34:31  
Mhm.  
Understood, understood. So like coordinator, what he does is it.

__  
Uvindu Pathirana   __34:35  
Yeah.

__  
Poornima Kahatapitiya   __34:38  
Maps, right? It categorizes maps, that kind of thing, go go.

__  
Uvindu Pathirana   __34:40  
Yeah.  
Yeah, so again, the policy also can act, sorry, think of it as a hierarchy, so the policy agent might also have some patients. I think I have not designed something, some system that is that weak. I think that might be the way to go.  
Aam.  
So, De.  
Policy edition service is also pretty much the same. It has a set of rule sets that we have set here and it will try to see if a user's request.  
aligns with the rules, it will do LLM calls and it will do reasoning itself and it will come up with an answer.  
Oh.  
So then we have a.\..  
Basically, to support functions here, one is to, you know, support for response composing, and maybe if if if if these agents fail, if maybe the API key is wrong or something, we have a deterministic response fallback as well.  
So that is pretty much the thing from the code level. I can show you the demo in the agent studio now.

__  
Poornima Kahatapitiya   __35:59  
One thing before we go on the agent card, we mentioned like what it can do, and Nadun also mentioned the, I mean, the authentication principle there as well, how to authenticate things.

__  
Uvindu Pathirana   __36:00  
Yeah.  
Yeah.  
Yeah, so, so for this purpose, I have not set, like, what stage and authentications at the moment, but.\..

__  
Poornima Kahatapitiya   __36:27  
I mean, like, generally, is that something we can put in the agent?

__  
Uvindu Pathirana   __36:27  
Yeah, we.  
Yeah, that is something actually I also don't know that much. I think there should be, maybe after the meeting, I think I can hit to that.

__  
Poornima Kahatapitiya   __36:42  
Suren.

__  
Uvindu Pathirana   __36:44  
Yeah, yeah, but that is a concern, right? Otherwise, how do we, yeah, so this purpose, I'll show.\..  
Oh.  
Yeah, so from the agent studio.  
I will show that.  
So I have basically three.NET processes running in three terminals.  
So we have and then those three are seeding data to this. So we have registered. I have only registered 2 regions in here, but we have the.  
Policy resolution agent as well. I, since it will call it, converse it in from the terminal. I have not registered here, but.\..  
Now we can try to.\..  
Make a conversation with one.  
So.  
So it will show the sample prompts that I have set up here. But the more important one is to actually talk with the agent and see how it will actually then get these responses.  
So I have a question we can ask from the agent like we can say this.  
ACME Corporation says that this specific invoice is much higher than last month. Can you check what happened and draft the response?  
So first, the supervisor will have to find the intent of this since we have these keywords, it will find that, okay, this is something related to billing. And it will not fully ask, hey, what happened in this, but it will ask the agent.  
in a way that the agent can respond and then finally compose an answer.  
So, when I send this, the reasoning steps are shown, I can.  
Yeah.  
So here you can see it has gone through pretty much 10 steps. So it has analyzed the request. It has directed that this is a billing related issue.  
and it has delegated it to the specialized agent.  
So it will, and then the specialized agent has returned a.\..  
sort of a summary of what the actual reason for that increase is. It will say due to API usage exceeding the included quota. Is it a duplicate chart? No. And then once it receives the result, it will compose the final answer and it will say like.  
increase from 500 to 680 due to 180 increase. So this final message is actually composed from the coordinator.  
And to return this, and then it had created a.  
draft response to be sent in an e-mail.  
So yeah, that is the idea here. And I can show you another one that involves 2 agents to get to a conclusion. Like, you can just delegate one, but you need two agents.  
So, one question would be.\..  
Like, so we have here this, this had been has a duplicate charge, and then.\..  
The question is, can we refund or credit? So this requires 2 agents to.\..  
Work together to actually come to an answer, and then yeah, isn't quite respond.  
So basically, if you go into the steps here, you can see that first it detected it as a billing related issue, and then it got an answer from the billing related billing specialist.  
And then it again has delegated to the resolution specialist to get an expert opinion of this specific answer, and then this specialist also has returned the.\..  
return what can be done in this specific case. And then finally, the coordinator has got the answers from both the specialists and it has composed a final answer here.  
So I have another couple of questions as well, but for the time being, I will finally show you an ambiguous answer as an ambiguous question as well to see how this agent will behave if we ask something ambiguous.  
So we can see that if we.\..  
Ask it in a vague manner, then the agent will say, hey, there are multiple invoices. I still don't get the question. So what exactly do we need?  
Likewise, so.\..  
From the user perspective, as you can see, I only talk with one agent. I really don't know unless I see what the reason is. I really don't know if, yeah.

__  
Poornima Kahatapitiya   __42:42  
Where is ambiguous one? Have you prompted it to say to re-prompt a question or it because it it it to do re-prompting? Have you said it on the prompt?

__  
Uvindu Pathirana   __42:49  
Yeah.  
Yeah, so I have basically said that if things are ambiguous, I can.  
Yeah, wait, Dag.  
So, in the.\..  
Coordinators from.  
So, not this one.  
Um.\..  
So, the billing agent will the the the intent pass when it can it cannot decide on a sorry, so the.  
Billing specialist as this.  
So it has said that this, if we cannot decide a contig, I don't exactly remember where we had it configured, but.\..

__  
Poornima Kahatapitiya   __43:53  
Cool, could I get like it if it since then do return a reprompt.

__  
Uvindu Pathirana   __43:55  
Yeah, so.  
Yeah, yeah, so basically, yeah, if it like in the in the service call, if it finds 2 invoices or something, it will sort of re-prompt that to the user, and.\..

__  
Poornima Kahatapitiya   __44:16  
Okay, so it calls the sub-agents and out of the response from the sub-agents, so it will not do it or does it figure out, is it done?

__  
Uvindu Pathirana   __44:20  
Great, great.  
No, in this case, the sub-agent has to say, like, it's not, it's vague, so I can't answer.

__  
Poornima Kahatapitiya   __44:30  
Okay.  
Right.  
And also mention like the multiple agent calls, does the coordinate identify if those have to be called sequentially or parallelly? Is it intelligent enough to do it or we have to programmatically define it?

__  
Uvindu Pathirana   __44:37  
Likewise.  
Yeah.  
Yeah, so in this specific demo, I have only done it like sequentially. I don't do parallel process, but we can do parallel processes like if, so in this case, if that's actually not a valid invoice, then we can't actually ask for a policy response. It will be a waste.

__  
Poornima Kahatapitiya   __45:09  
Mhm.  
Yeah.

__  
Uvindu Pathirana   __45:11  
So we need to get a response from the invoice specialist first to see if it's a valid concern.  
But a sequence parallel ones, I have not actually found a use case for that, but maybe, you know, we need to write an e-mail at the same time or something. Maybe we can utilize something like that.

__  
Poornima Kahatapitiya   __45:31  
Mm-hmm.  
Mhm.  
Yeah.

__  
Uvindu Pathirana   __45:37  
Yeah.

__  
Poornima Kahatapitiya   __45:39  
Cool, cool.  
So, that will be a coordinate is to apply to decide if it needs to be in the coordinate is prompt to decide if it's a parallel.

__  
Uvindu Pathirana   __45:44  
Yeah.  
Yes.

__  
Poornima Kahatapitiya   __45:52  
S.

__  
Uvindu Pathirana   __45:52  
Ohh.  
So, any other questions, Steve?  
If not, I think we can in this session like.  
If you want any of these demos source code to any questions, just drop me a DM so I will I can assist you with that.  
But yeah, that is it for the demo. So thank you everyone for joining.  
Of.

__  
Poornima Kahatapitiya   __46:33  
Thanks again, great session.

__  
Uvindu Pathirana   __46:36  
Yep, okay. Thank you. Bye bye.

__  
Roshan Panditha   __46:37  
Yeah.

__  
Claudia Dias __stopped transcription

---
