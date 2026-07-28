# 17 - Platform 3 - Messaging

> Consolidated training documentation generated from the `Trainings/17 - Platform 3 - Messaging` folder.

## Source Files

- Article - Platform 3 -Messaging.docx
- Training Content Used.pptx
- Transcript.docx

---

## Article - Platform 3 -Messaging

# Understanding Messaging in Agentri: How Conversations Flow Between Users and AI Agents
## Introduction

Messaging is a foundational capability within Agentri. While users experience it as a simple chat interface, a sophisticated messaging layer operates behind the scenes to manage conversations, trigger agent workflows, store history, and deliver responses in real time.

This article explores the messaging architecture of Agentri, the different conversation patterns it supports, how messages travel through the platform, and how teams can troubleshoot common messaging issues.

## What Is Messaging?

Messaging serves as the platform's __conversation control layer__. It is not the AI agent itself; rather, it is the system responsible for carrying and managing conversations between users and agents.

The messaging layer:

- Receives user inputs
- Stores conversation history
- Triggers agent execution
- Stores agent responses
- Updates the chat interface

Without a dedicated messaging layer:

- Conversations would not survive server restarts or scaling events.
- The chat interface would not know when an agent has completed its work.
- Users could not be served consistently across web applications and integrations.
- Agents could not be triggered in a reliable and auditable manner.

## Conversation Patterns

Agentri supports two primary conversation patterns.

### *Reactive Messaging*

Reactive messaging is the traditional chat experience where the user initiates the conversation.

__Flow:__

1. User sends a message.
2. Agent processes the request.
3. Agent returns a response.

Example:

User: "What can you help me with?"

This is the most common interaction pattern used within chat applications.

### *Proactive Messaging*

In proactive messaging, the agent initiates the conversation.

Examples include:

- Scheduled reminders
- Status updates
- Notifications that a task has completed
- Report completion alerts

In this scenario, no user message is sent immediately before the communication. Instead, an agent or background process decides that the user should be notified and sends the message through the platform.

Although the trigger differs, proactive messaging follows the same delivery path as reactive messaging once the message enters the messaging system.

## How Proactive Messaging Works

A typical proactive messaging flow looks like this:

1. A scheduled task or background process completes.
2. An agent decides to notify the user.
3. The agent sends an outgoing message through the platform.
4. The Message Hub receives the message.
5. The message is stored in the conversation database.
6. A real-time event is pushed to the user interface.
7. The user immediately sees the notification.

Examples include:

- "Your report is ready."
- "Your scheduled task has completed."
- "Reminder: Your action is due today."

The key principle is that both reactive and proactive messaging share the same storage and delivery infrastructure.

## Message Types

Agentri supports three different message kinds.

### *Chat Messages*

These are standard text-based conversations between users and agents.

__User Experience:__

- Displayed as normal chat bubbles
- Used for everyday interactions

### *Data Messages*

Data messages contain structured information rather than plain text.

Examples include:

- Status objects
- Availability flags
- Agent metadata
- Rich UI information

__User Experience:__

The interface may render these as:

- Cards
- Indicators
- System notifications
- Rich visual components

### *Handoff Messages*

Handoff messages transfer the conversation to another agent or workflow.

__User Experience:__

The interface changes context, similar to being transferred from one specialist to another in a support environment.

## Message Transport

Every message consists of:

1. __Content__ – what is being sent.
2. __Transport__ – how it is delivered.

### *HTTP Request-Response*

HTTP is used when a client sends a request and receives a single response.

This is suitable for submitting messages and triggering actions.

### *Server-Sent Events (SSE)*

Agentri uses __Server-Sent Events (SSE)__ to deliver updates from the server to the client in real time.

SSE creates a long-lived connection between the browser and the server.

When a new message is available:

1. The platform saves the message.
2. An event is pushed through the SSE stream.
3. The user interface updates automatically.

This approach eliminates the need for polling.

### *Why Not Polling?*

Traditional polling repeatedly asks the server for updates at fixed intervals.

For example:

- Request updates every 5 seconds
- Check whether a new message exists
- Repeat continuously

This approach is slower and consumes unnecessary resources.

SSE provides a more efficient solution by pushing updates only when they occur.

## Topics and Scopes

Within Agentri, conversations are organized into __threads__ and __topics__ (also known as scopes).

### *Conversation Thread*

A thread represents the ongoing conversation between a user and an agent workflow.

### *Topics (Scopes)*

Sometimes multiple subjects exist within the same conversation.

For example:

- Billing questions
- Technical support requests
- Product inquiries

Instead of mixing all messages together, topics allow conversations to be grouped logically within the same thread.

Example:

- Scope: Billing
- Scope: Support

Messages are routed through the appropriate topic, making conversations easier to manage and organize.

## System Overview

The messaging architecture consists of several key components.

### *Chat UI*

The Chat UI is the interface where users interact with agents.

### *Message Hub*

The Message Hub is the central component of the messaging system.

Responsibilities include:

- Receiving messages
- Managing conversations
- Storing history
- Triggering workflows
- Delivering responses

### *Conversation Store*

All messages are stored in MongoDB, providing persistent conversation history.

### *Workflow Engine*

When a new message arrives, the Workflow Engine is notified and initiates the relevant agent workflow.

### *Agent Worker*

The Agent Worker executes agent processes.

Within the Agent Worker, a Main Route Agent acts as a central coordinator. It receives requests and can delegate work to specialized agents when necessary.

### *SSE Stream*

Once a response is generated, the Message Hub pushes updates to the user interface through SSE, ensuring real-time delivery.

## End-to-End Message Flow

The complete messaging lifecycle follows these steps:

1. User sends a message through the Chat UI.
2. UI submits the message using an HTTP request.
3. Message Hub validates permissions.
4. Incoming message is stored.
5. Workflow Engine is triggered.
6. Agent Worker processes the request.
7. Main Route Agent evaluates the task.
8. Specialist agents may be invoked.
9. Agent generates a response.
10. Response is sent back to the Message Hub.
11. Response is stored in the conversation database.
12. SSE event is published.
13. Chat UI receives the update.
14. User sees the response.

This cycle repeats for every message exchanged within Agentri.

## Progress Messaging

Some agent tasks take longer to complete.

Without feedback, users may believe the system is unresponsive.

To address this, Agentri supports __progress messaging__.

Progress messages inform users about ongoing work before the final response is available.

Examples include:

- Processing request
- Generating report
- Retrieving information

This improves transparency and enhances the overall user experience.

## File Upload Support

Agentri also supports file uploads as part of conversations.

When a user uploads a file:

- The file is encoded in Base64 format.
- Metadata such as file name and content type is included.
- The file can then be processed by agents as part of the workflow.

This enables document-based interactions between users and agents.

## Webhooks and External Triggers

Messaging is not limited to the Chat UI.

Through webhooks, external systems can trigger agents using HTTP requests.

Example scenarios include:

- Payment completion events
- Business workflow updates
- System-generated notifications

This allows Agentri to integrate with external platforms and business processes while leveraging the same messaging infrastructure.

## Troubleshooting Messaging Issues

Understanding the message flow makes troubleshooting significantly easier.

### *Message Send Fails*

__Likely Stages:__ 2–4

Possible causes:

- Network errors
- Permission issues
- Validation failures

### *Message Saved but No Reply Appears*

__Likely Stages:__ 5–9

Possible causes:

- Agent Worker is not running
- Workflow execution issues
- Handler errors

### *Reply Exists but UI Does Not Update*

__Likely Stages:__ 12–13

Possible causes:

- SSE connection disconnected
- UI subscribed to the wrong thread

### *Wrong Type of Response*

__Likely Stage:__ 8

Possible causes:

- Router configuration issues
- Specialist agent configuration problems
- Prompt or tool configuration errors

## Conclusion

Messaging is the backbone of conversation management within Agentri. It coordinates communication between users, workflows, and AI agents while ensuring that conversations remain persistent, auditable, and responsive.

By combining HTTP-based requests, Server-Sent Events, conversation storage, workflow orchestration, proactive notifications, and real-time delivery, Agentri provides a reliable messaging foundation that supports both simple chat interactions and advanced agent-driven workflows.

---

## Training Content Used

### Slide 1

Platform 3 - Messaging

Agentri.ai

Maleesha Rodrigo

### Slide 2

2

What is messaging?

Messaging is the platform’s 

conversation control layer

Without a dedicated messaging layer:

Conversations would not survive restarts or scaling.

The chat screen would not know when an agent finished work.

The same user could not be served reliably across web and integrations.

Agents could not be triggered in a consistent, auditable way.

### Slide 3

3

Conversation Patterns

Pattern

Who starts?

Typical use

Reactive

The user sends first

Chat: “What can you help me with?”

Proactive

The agent sends first

“Your report is ready” or scheduled notifications

### Slide 4

4

Proactive messaging

### Slide 5

5

Message kinds (content)

what

 is sent

Kind

Purpose

User-visible effect

Chat

Normal text conversation

Message bubbles with readable text

Data

Structured information (status objects, availability flags, rich UI data)

May render as cards, indicators, or system signals

Handoff

Transfer the user to another agent or workflow

UI switches context (“you are now talking to …”)

### Slide 6

6

Transport

how

 it is sent

HTTP (request–response)

Server-Sent Events — live stream

XiansAi

 uses 

Server-Sent Events (SSE)

 to push messages from the server to the client immediately as they occur. SSE is a lightweight, HTTP-based streaming standard.

### Slide 7

7

Topics (scopes)

Imagine an AI agent managing your IT support requests. You might have one thread, but within it, you are discussing "Printer Issues" and "Software Licenses" at the same time.

### Slide 8

8

System overview

### Slide 9

9

Sequence Diagram

### Slide 10

10

When something goes wrong

What you see

Likely stage

Likely cause

Send fails or message vanishes

2–4

HTTP error, permissions, validation

Message saved but no reply

5–9

Agent Worker not running; handler error

Reply exists but UI outdated

12–13

SSE disconnected; wrong thread stream

Wrong type of answer

8

Router or specialist configuration

---

## Transcript

__Agentri Training (Physical session)-20260605\_093225-Meeting Recording__

June 5, 2026, 4:02AM

23m 49s

__  
Claudia Dias __started transcription

__  
Maleesha Rodrigo   __0:04  
So, first of all, yeah.  
Uhh.\..  
So good morning everyone. And yeah.  
But.  
So, yeah, so today I'm gonna cover the.\..  
Under the topic of messaging.  
The messaging is simply how users talk to AI agents on agent tree, using agent tree, and how replies come back in real time. So I'm going to cover what messaging is, how message travels through the system, and what to check when something went wrong.  
So, yes.  
Moving to the, what is messaging? So one agent, messaging is the conversation control layer. That means it is not the airbn itself. It is the system that carries conversation.  
Simply, it receives user inputs, stores it, stores it, test the agent work, stores the reply, and updates the chat UI, and so on. It, yeah, this is the message, and so.\..  
So simply without the messaging.  
Uhh.\..  
The conversations would not survive, restart to a scaling node, and then the chat screen would not know when the agent finished work, and the same user could not be served reliably across web integration, and.\..  
Agents could not be triggered in a consistently audible way, so yeah.  
Moving to the conversation patterns, there are two main conversation patterns. First one is the reactive messaging, which means we usually do the user sends first, they type in chat and the agent response.  
Another thing is the proactive messaging means the agent sends first, for example, a notification that a job finished or a scheduled reminder.  
The user did not type anything just before the message, but to use the same platform and deliver the messages. The difference is simply who started the conversation turn.  
Yes, moving to the first start with the proactive messaging.  
So, simply, as I mentioned, nothing was typed just before this message.  
When it comes to practical messaging, let's see, schedule a background worker has started.  
And let's say it has been finished, right? That work completes and register agent worker.  
At.  
Which means the process.  
The running code, like example, the.  
Example, get workers, so.\..  
Then the agent decides to notify the user.  
It calls the platform with HTTP outgoing proactive send. The agent is not replying to a button press. It is starting a new outgoing messages.  
So step 3, the message hub, which is the main message brain in this operation. So this receives that all good messages and saves it in a conversation store, which is our MongoDB Mongo database.  
Same as any other message and history says competent auditable so.  
Then the hub pushes a chat or data event over SSC to the chat queue. The SSC means that server sent event, which I'm going to cover next. So.  
Yep, the.  
The last step is the finally using this SSC, the user sees a new message appear. Example, you are report is ready or a reminder or a status update without any refreshing or.\..  
The client side, \*\*\*\*\*, lipstick.  
The important thing is the proactive and reactive share the same delivery path, the hub.  
Hub, hub, store, and SSE. What change is what triggers is step two, right? So.\..  
Suren.  
Yeah.  
Yeah.  
So.  
Moving to the message kinds, which is what is sent in the message. So there are three kinds.  
So, first one is to chat is what we do usually normal test like normal messaging with agent.  
So, second one is the data.  
It is a structured information, for example, status of get a chart or flag that says, yeah, agent agent information and like that, the UI can render something richer than play plain test, so handoff means move the user to.  
Another agent workflow, the screen switches context like being transferred to a specialist in a typical flow, you send chat and get chat back, but the data in hand off show up in more advanced scenarios in the.  
In the system.  
Yeah.  
So yeah, transport, when it comes to transport, which means how it is sent, the message. So every message has content, but we just covered and transport, how it moves. So we  
We use two mechanism in the agent is 7.  
Simply everyone knows the HTTP request response. Once you ask, you get one answer.  
But there is a service and events, which is.\..  
At.  
Yeah, before that.  
Let's say pooling.  
Let's say we loading all messages.  
Adel.  
At.  
So, simply, service and event means that.  
a live stream from server to browser. The chat UI opens a long lived connection for that conversation thread. When a new reply is saved, the platform pushes an event down that stream. The user sees that reply without refreshing the page.  
The in the old on the old way, there's a pooling it, which means they has an interval like 5 seconds or 10 seconds, it requests get get get get endpoint and then check there is any new messages.  
Yeah, so.\..  
that was slow and wasteful. So the SSC concepts, it fixes that for incoming agent messages and yeah.  
So.  
Uh, yeah.  
There is a concept that Shehan server has using the topics.  
Simply names S.S. Scopes in the shared server.  
So simply a thread is 1 conversation bucket and one user talking to one agent workflow over time. Sometimes you need multiple subjects inside that same thread. That is what topics are for. Internally we also call them scopes. So yeah, as I mentioned.  
The picture, let's say.  
Uh, you have.\..  
Uh, empty scope.  
And you send messages to the.\..  
Conversation thread and it we have as a default default way.  
But scope of Billing.  
De.  
Next group.  
The Billing topic.  
And it manages the.  
Group by group in conversation, so.\..  
Likewise, the message is scope billing goes conversation thread, then it goes through the billing topic group. If the message is scope support parameter goes through the conversation thread, then it's.  
enter to the support topic group and so on. Yeah.  
This is how the topics uses in the she has a server.  
I will.  
See, I will show you real time.  
See.  
So, conversation, if you go to configure or send message, there you can set up the scope part.  
Topical, yeah, scope. This is where the scope is applied, or it.\..  
Uh, also default calculate default handling using this click, so yeah, uh, moving to the presentation and yeah.  
So.\..  
Okay.  
Let's see the whole system overview, so.\..  
This diagram represent the who talks to whom, the simply the user.  
You say interacts with the chat UI, the messaging screen in the application as I shown you.  
The chat UI then talks to the message hub.  
On the platform server, the hub is the center center in the operation.  
So, and the hub saves everything in the conversation is still in our database.  
It is the MongoDB, our database. It is in the database, then.  
When I used to send a message, the hub also tells the workflow engine to run the specific agent work, even if.\..  
The server get restart, so.  
Then they were pointing.  
Is the agent worker is running agent process they?  
Inside it, the main route agent, which is simply, yeah, think, think it is as a front desk of the agent worker, like, yeah, it is a simply we call it as a super agent, so.  
Then receives the messages and may call a specialized agent behind the scenes.  
Using this main route agent.  
So when the agent has an answer, it says reply back to the hub, not directly to the browser, the hub.  
How then the hub saves the outgoing messages to the conversation is slow.  
And it then using the SSC stream, they push us to the updated the chat UI.  
Uh, yep.  
Coming to the sequence cell diagram, this is the.\..  
Uh.\..  
Pro the.  
Yeah.  
First, that you said.  
This is the high level of the how a message goes in this systems.  
Let's the user first, the user types a message in the chat UI and sends it, then the UI sends to the chat message using HTTP post request.  
And they have checks permission and saves any incoming messages on the thread.  
Then, verifies the workflow engine.  
As an example, new work for this agent, so then the agent.  
Toolkit routes the message to the right chat handler and the agent worker runs it.  
Then the main route agent is the message things and may delegate to a specialist. This step often takes the, yeah, longest, but yeah.  
10.  
Step 9.  
The agent.  
says the reply to the hub with HTTP request.  
The hub saves and outgoing messages in.  
our database. Then the platform pushes a chat event over SSC, so it's sent event. The UI accept the bubble or UI detected the message has received and the user can read.  
The message, so yeah, that is the full loop repeats for every message in the in this conversation through agent Gentry.  
So, yes.  
So, simply to debug something with the messaging bugs, so if send send fails to the message never appears, look at the HTTP incoming path.  
Stages 2 to 4.  
Dev.  
the common causes is to either network error, login or permission problem or in a lead request. So if the message was saved but no reply ever comes, the problem is usually the agent processing. The stages 5 to 9 is the agent.  
Vikøren.  
So yeah, 5 to 9 this side.  
So.\..  
Then, if sees the reply in the database, but the UI looks old and has suspect SSC, which is stages pilot 13 sectors.  
The problem is something may have disconnected, stream may have disconnected, or UI may be listening to the wrong thread. So, yeah.  
If the answer is still wrong in contact or not missing, but in that look at look at the stage 8, the router own specialist configuration prompts or tools, not the transport layer.  
So, yeah.  
Yeah.  
So, simply.\..  
And also.  
See, there is a conversation you can send.  
Messages, and then behind the scenes, as I, as I mentioned the presentation, the whole conversation workflow is triggers, and that the user is directed like this message.  
So there is also proactive, which means that.\..  
Agent.  
Start the conversation, so.  
In the code base.  
Yeah, I used.\..  
The just tried out the proactive message concept in CS context, so yep.  
This is the reactive message.  
Uhh.\..  
Connect, right? So, and they are.  
And there is a new messaging.  
A concept.  
Call the progress, so which is simply shows the user.  
what the agent is doing while it works before the final last answer. Let's say the long task may run in but feel broken if the screen stays silent. So this progress message will  
That gap you can see they are progress it  
Information the user to uh, what he yes and.  
Yeah, this is the.\..  
Progressive message.  
Concepts and there is a file upload uses now the platform 3 the the file upload.  
Can also be have can be used, so simply users sends send users can send a file to the agent, so it handle how it handle is to it file is base 64 encoded.  
In the data field.  
Yeah, yeah.  
Yeah, with the file name and content type.  
You can use this.  
Yes, yep.  
There is also a concept called webhooks, which is.\..  
Except the chat UI involved this using this web webhooks, the external system trigger UI agent with then HTTP post request. So the simple use cases you can say I can say.  
Yeah, so let's say the payment complete or something can be triggered.  
From this agent to the internal systems.  
So.\..  
Yes.  
So, yep.  
Hope get things understand, so yeah.  
Hope I covered the everything related messaging, right? So yeah, moving to the.\..  
Yep, Claudia.

__  
Claudia Dias   __22:50  
Yeah, Team, do you all have any questions?

__  
Maleesha Rodrigo   __22:51  
Yep.

__  
Isanka Patabandige   __23:03  
Not from my side.

__  
Maleesha Rodrigo   __23:09  
The.

__  
Claudia Dias   __23:10  
Yeah, so if no one has questions, I guess we can wrap up. Thank you, Nadeesha.

__  
Maleesha Rodrigo   __23:16  
Yeah, thank you very much for participating. Yeah, conduct this.

__  
Diyanada Gunawardena   __23:18  
I got this.

__  
Uditha Bandara   __23:23  
Thank you very much.

__  
Isanka Patabandige   __23:24  
X.

__  
Maleesha Rodrigo   __23:25  
Yeah.  
Thank you.

__  
Claudia Dias __stopped transcription

---
