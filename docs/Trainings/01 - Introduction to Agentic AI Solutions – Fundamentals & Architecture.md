# 01 - Introduction to Agentic AI Solutions – Fundamentals & Architecture

> Consolidated training documentation generated from the `Trainings/01 - Introduction to Agentic AI Solutions – Fundamentals & Architecture` folder.

## Source Files

- Article - Introduction to Agentic AI Solutions – Fundamentals & Architecture.docx
- Transcript.docx

---

## Article - Introduction to Agentic AI Solutions – Fundamentals & Architecture

#  Introduction to Agentic AI Solutions - Fundamentals & Architecture
## Overview
Agentic AI is often presented through impressive demos, systems that schedule meetings, write emails, scrape websites, and seemingly “think” on behalf of users. However, building enterprise-grade agentic solutions is fundamentally different from building experimental AI applications. This article consolidates the key concepts, architectural principles, and practical insights from the *Introduction to Agentic Applications* training session, combining both presentation material and real-world implementation discussions. The central theme being __Enterprise AI is not about maximum autonomy - it is about safety, predictability, and control.__

In environments such as 99x-style delivery, where solutions integrate with real customer systems and business-critical workflows, design discipline matters more than novelty.

## Why Agentic Applications Matter for Enterprises
Agentic systems represent a shift from passive intelligence to active participation. Unlike traditional AI systems that merely classify, predict, or summarize, agentic applications can take action on behalf of users, interact with enterprise systems, and influence real business outcomes.

This increased capability introduces increased risk. Public incidents where AI systems performed unintended destructive actions serve as a reminder of a fundamental principle:

Just because AI can act does not mean it should.

In enterprise contexts, predictable outcomes matter more than clever demonstrations. AI freedom must be deliberately constrained, and accountability cannot be delegated to a probabilistic system. Every action taken by an agent must be explainable, traceable, and reversible where possible.

## The Evolution of AI Systems
To understand agentic architecture, it helps us to understand how we arrived here.

AI systems evolved in stages. Early rule-based systems relied on deterministic if/else logic. Machine learning systems introduced predictive capability, enabling classification, and forecasting. Large Language Models (LLMs) brought reasoning over unstructured text, allowing systems to interpret and generate language in sophisticated ways.

Agentic systems extend this progression by placing an LLM inside an action loop: the model reasons, selects tools, takes actions, evaluates results, and continues toward a goal.

However, each increase in capability increases risk. As systems move from suggestion to execution, governance and architectural discipline become mandatory rather than optional.

## What Defines an Enterprise Agentic Application
An important misconception is that agentic systems replace traditional software. In reality, they are built on top of it.

At their core, enterprise agentic applications remain in traditional software systems. They rely on APIs and services, databases, authentication and authorization mechanisms, logging, monitoring, and operational safeguards. These foundations do not disappear simply because an LLM is introduced.

On top of this foundation sit AI-specific layers. The LLM provides reasoning and decision support. A knowledge layer supplies contextual enterprise information. Memory enables the system to recall prior interactions. State tracks workflow progress. Tools allow the agent to act. An orchestration layer enforces process constraints and ensures that actions occur within predefined boundaries.

The key principle is simple:

__AI does not replace software - it extends it.__

## Memory and State: The Backbone of Control
In enterprise agentic systems, the distinction between memory and state is critical.

Memory refers to what the system remembers across interactions: summaries, extracted facts, prior outcomes, and contextual knowledge. State refers to the current position within a workflow-what has already happened, what is pending, and what conditions must be met before proceeding.

State enables control. It allows workflows to pause, resume, recover from failure, and avoid repeating actions. In long-running enterprise processes, state management is not optional-it is the backbone of reliability.

## Orchestration and Deterministic Workflows
Enterprise workflows often run for hours, days, or even weeks. They may involve human approvals, external APIs, and multiple dependent steps. They must survive infrastructure failures and resume safely without data corruption.

This is where workflow orchestration engines become essential. Durable workflow systems provide explicit state handling, retry mechanisms, pause-and-resume capabilities, and deterministic execution.

A critical insight from real-world implementation is that __developers orchestrate workflows - not agents__. Agents operate within clearly defined steps of a larger, coded workflow. The workflow defines the boundaries; the LLM assists inside those boundaries.

This inversion of control-where the workflow controls the agent rather than the agent controlling the workflow-is what makes enterprise AI stable.

## Tools: Power with Constraints
Agents act through tools. These tools might perform web searches, scrape content, call APIs, read databases, interact with CRMs, or draft emails.

Tools are powerful because they connect reasoning to real-world action. But they are also the primary source of unpredictability if not carefully controlled.

In enterprise environments, tools must align strictly with the intended workflow. Only necessary tools should be exposed. Each tool should perform one clear and well-defined responsibility.

Over-exposing tools increases unpredictability, cost, and security risk. Even a single unnecessary tool can cause an agent to deviate from the expected execution path, breaking determinism.

In practice, restricting tool access is one of the most effective ways to maintain architectural discipline.

## Static and Predictable Agent Workflows
Despite the “agentic” label, most enterprise implementations rely on static, predictable workflows.

Multi-agent setups may exist, but their interactions are predefined. Routing rules are explicit. The order of operations is coded. The system does not allow agents to freely explore arbitrary paths.

The LLM is primarily used where traditional coding struggles: interpreting unstructured data, extracting structured information from free text, summarizing content, or classifying information.

Everything else remains explicit and deterministic.

LLMs handle what cannot be reliably coded; workflows govern everything else.

## Guardrails, Error Handling, and Auditing
As agentic systems gain the ability to act, guardrails become essential.

Guardrails limit what AI can do, how much it can spend (in terms of tokens or API calls), and how many steps it may execute. These constraints can be enforced at multiple levels: model configuration, system prompts, and explicit code checks.

Error handling must also be deliberate. Retries, fallback mechanisms, and explicit failure states prevent corrupted data from propagating downstream. Without proper handling, systems may continue workflows using invalid outputs, leading to human approvals of incorrect or incomplete results.

Auditing completes the picture. Every meaningful action must answer three questions: Who triggered it? What decision was made? Why did it happen?

If you cannot audit it, you cannot run it in production.

## Observability in Agentic Systems
Observability in agentic systems goes beyond traditional logging.

It must be possible to trace what input the AI received, how it reasoned (at least at a decision boundary level), what tool it selected, and what action followed. Structured logging, telemetry, and workflow-level tracing are critical for diagnosing unexpected behavior.

LLM decisions are probabilistic. Observability is what turns probabilistic reasoning into operationally manageable systems.

## Human-in-the-Loop (HITL)
Human-in-the-Loop (HITL) design ensures that humans remain accountable for high-impact decisions.

AI can be wrong. Some actions carry financial, legal, or reputational consequences. In such cases, automation must pause for review.

HITL is not a sign of mistrust in AI; it is a mechanism for control.

Common triggers for human review include financial operations, data creation or modification, compliance-sensitive actions, or low-confidence outputs. A useful rule of thumb is simple:

__High risk → human review.__

## Designing HITL Workflows
A typical HITL flow begins with the AI analyzing input and proposing an action. A human then reviews, approves, edits, or rejects that proposal. The workflow resumes only after an explicit decision.

Workflow engines are critical here. They allow systems to pause while waiting for user input, persist state during delays, and resume safely even after infrastructure interruptions.

In more advanced implementations, HITL introduces agent “modes.” During review, the agent may operate in a restricted state where user input updates drafts without triggering final actions. Only an explicit approval transitions the workflow forward.

This separation of review mode and execution mode prevents accidental commits and preserves predictability.

## Managing Consistency and Concurrency
Enterprise systems must handle concurrent workflows and avoid inconsistent states.

Duplicate actions, stale approvals, and conflicting executions are real risks in distributed systems. These challenges are not solved by making the agent “smarter.” They are solved through workflow design.

Common strategies include validating state before committing changes, re-checking external systems before inserts, and treating the workflow engine as the single source of truth.

Consistency is achieved through deterministic design, not agent intelligence.

## Key Takeaways
Agentic applications are software-first systems enhanced by LLM reasoning. Predictability consistently outweighs autonomy in enterprise contexts. Tools, memory, and state must be tightly controlled. Human-in-the-Loop is essential for accountability. Observability and auditing are non-negotiable.

Ultimately, good enterprise AI systems are not flashy-they are stable, safe, and trusted.

That is the true architecture of responsible agentic solution

---

## Transcript

__Agentri Training (Physical session)-20260206\_093546-Meeting Recording__

February 6, 2026, 4:05AM

1h 20m 43s

__  
Claudia Dias __started transcription

  
__Chatura De Silva   __0:03  
Hyperscale, you know, sort of agentic enablement they but they also have. And then finally what we are trying to do is whatever the technology Xeon's like.  
Platform with control plane capabilities, how we can build a more durable, robust solution and also we can actually record all of these sessions so that whenever new.  
Your son joins the group. We can infect them with this knowledge. So that's an idea. And so it's my privilege to welcome all of you and Isanka to do the honors first one.

__  
Isanka Patabandige   __0:47  
Message.

__  
Chatura De Silva   __0:59  
OK, Santo, over to you.

  
__Isanka Patabandige   __1:01  
Yes, I don't want to lie because I was not ready and I'm still not ready but so but based on what we did for the super office and some ChatGPT prompts I should be able to.

__  
Chatura De Silva   __1:13  
Yeah.

  
__Isanka Patabandige   __1:16  
Explain something so I'll this screen is already shared the.

__  
Chatura De Silva   __1:25  
Yeah, we can see.

  
__Isanka Patabandige   __1:35  
Can I close this?  
Right. Introduction to agentic applications. So this is something actually I put together today morning, so.  
So I'll try to touch the basics, very basics and you know, include it, include some context from the super office and the CN's platform.

__  
Chatura De Silva   __2:05  
OK.

  
__Isanka Patabandige   __2:08  
That we've been working for last couple of months basically.  
So why this matters for us at 99 Mix is basically like we are the team that is building agentic solutions to our customers.  
So um.  
A good day sample. I think this is, uh, Asitha back then.

  
__Chatura De Silva   __2:49  
Am I the only one? Can't hear, actually.

__  
Isanka Patabandige   __2:54  
Yes.

  
__Poornima Kahatapitiya   __2:55  
Yeah, I.

__  
Chatura De Silva   __3:01  
Isanka.

  
__Isanka Patabandige   __3:02  
Yeah.  
Hey, you can hear me? No.

  
__Chatura De Silva   __3:04  
Oh yeah, yeah, no, it's.

  
__Isanka Patabandige   __3:08  
Something is so give us a second some technical.

__  
Chatura De Silva   __3:12  
Sure.

  
__Isanka Patabandige   __3:17  
That is Christian. Yes, yes. So I'll go to this link, so.  
One thing we need to be mindful is like we are not just building AI applications, we are actually building applications for enterprises. So it's not just like, you know, building a regular AI application where you expose a lot of tools to the agent and hoping for the best.  
Where agent will decode everything and we'll be able to figure out the path and do something so that is not we are headed. So when it comes to enterprises what they want is like they want predictable flows. So this is a this is not an enterprise example as I could not find one so have any.  
I want to use.  
So we click we did some POCS when for the innovations then this guy actually asked to forward it then we were pretty much able to build a one end to end application within like less than an hour. So we were really amazed that that.  
Back I mean like we were new to the agentic stuff actually. So we were working solver and solver didn't like AI. Because of that we didn't even had a AI ID, so we were like regular developers doing coding.  
Using our brain 100% and then this thing kind of like open us to the agentic, what do you call the exposed to agentic stuff basically.  
So loud.  
Fast forward then there was a news that while testing out with Replit, it was able to delete a whole entire production database, wipes out everything and messing things up. So that is.  
That's that's not the enterprise, but if we don't don't design our applications well, this could happen to us as well. And if this happens to us at 99 next, think about the consequences that we have to face.  
Not just us, the organization company, I mean the whole organization. So that being said, the.  
Right.  
Just automatically goes back to.  
Yeah.  
So yes, so, so we are designing and implementing system that's not just answering questions but also work working on behalf of us, so.  
When the agentic revolution for LL for AI revolution started, I think it was like my timings might be off like 1 1/2 years back when they introduced Cat GPT.  
Uh.  
We all use that, right? That was kind of a testing, but we got to know very recently. They were actually testing it and we thought like this is a production and we were actually using it, but actually what they were doing is they were testing it so.  
Now see.  
From that inception.  
Now comparing now where we are at right now, number of things have happened. Imagine like now I mean like back then for us when we're doing the white coding sessions and.  
What do you call the sessions that we did for us to build the application and ship it to the customer. It took us years basically. Now if you take like using this IDs and stuff, we are able to like ship it in days now basically.  
We we can do one end to end complete flows, coding, testing, releasing and stuff within like weeks in time. We are back then it took us years, right?  
So world is moving really fast now.  
So short history if you take it all started with rule based systems. So that is at least myself I'm familiar with fixed tool based applications, micro services, monoliths and stuff. That is where I come through.  
Then machine learning models. If you see Netflix suggestions, Google suggestions, prediction stuff, those comes from the machine learning stuff. Then large language models, then the what do you call?  
Large language models means some actually I might is kind of like becoming black. So anyway agentic systems.  
That we are all familiar with because I'm 100% sure the audience here has used has used some sort of AI enabled IDE and.  
There's 100% or 8090% sure that we all have worked on CX or any sort of sort of agentic application building. We have that experience, right? So that is where we, I mean like from the history it was rule base. Now we our applications basically can.  
Talk to us. You know our applications are agentic. They can do work on behalf of us.  
So.  
Now.  
If we take uh there are if you go to YouTube or if you read articles the.  
There are a lot of innovations and new applications that coming up and we can see that a lot of amazing stuff we can do with AI, right? There are like numerous applications. I can't think of any examples, but there were some.  
What's that application version tasklet AI, right? Yeah, tasklet AI. If you see that it should be. I mean, if you go and you know, sign up, it'll be basically able to do pretty much anything like you can schedule meetings, you can send emails, you can actually.  
Watch for a web page for something and then once it founds that whatever the things that we intend, it will basically e-mail it back. So we can pretty much do anything right now, but you see what the enterprises want.  
So when we started, when I started, I don't like writing a application. There's like you you plug a LLM, you code some tools, so you plug some tools, MCP or whatever.  
Then we'll tune up the system prompt, then they'll be able to figure out things based on the system prompt. So that was my understanding when I actually stepped into this space.  
But when I checked the first POC that we did for that was actually for super office, but we did it using HubSpot when I got exposed to the code base called LE and LE.  
Myself and Asita was, this thing was completely coded the workflow. There was nothing agentic about that application from from our point of view, right? The whole workflow is predictable. It was like a lot of if you do this, do that, then given a little, there's an LLM code.  
They get the result and there's another clue. And I was like thinking, what is this? Perhaps these guys must have coded it wrong and Hasithaya must have didn't know about this and he's doing this to customers without knowing that this is not an agentic.  
Application. That is how I thought. Then I had couple of discussions with Hasid and he mentioned that no, no no, you are not supposed to give out all the tools and you know who everything using an LL apps.  
What enterprises want is they want the predictability because they have workflows. So when we design applications for customers like Super Office, it could be Solmo or whatever they are large.  
Established enterprises. So they have workflows. They want the predictability, so.  
When we design applications, we should be cater those requirements so.  
The system should be stable, the outcomes should be predictable, so the.  
From my personal experience.  
Working with what do you call the CN's platform and the Super office, we use AI not for the whole business process, but to decode unstructured data summarizing stuff. What do you call the?  
Getting something out of extracted from a, you know, random chunk of text. So that sort of stuff. LLM is the best because we can't write if there's on top of like constructed set of data, right?  
So if I go back to the slide, So what makes an AI application? So it's it's the same microservices. They have the APIs, databases, authentication, logging.  
Obserability or whatnot. Everything is there. On top of that it has an LLL. It should have an LLL.  
Then uh, it should have knowledge.  
Memory state to sofa station layer. So I think you already know about this. So basically an application with LLM toolings and knowledge, you can consider it as an intelligent application because it is able to do stuff.  
Take decisions, do reasoning based using the LLF basically.  
So.  
Orchestration engine and the other thing is like when when the agentic applications came to the picture. So everyone was like building agents using an LLM. So then came Landgraf semantic kernel.  
Microsoft agentic framework. There are a lot of frameworks came in and those were like, it was like building an application using using an LLM, right? So the hype was to, you know, getting things done on behalf of a human.  
Then.  
Like after a while I think first thing that came was like the workflows because we had to solve some problems. One is low running workflows.  
So if you take enterprises, enterprises have workflows that can be run for, I don't know, yes, could be yes, it could have pauses and it should withstand the breakdowns, you know, server failures, whatever.  
You know, it should be resilient, basically.  
Then came the human in the loop where human in the loop. Basically it's it is where I think you already have experience if you if you use cursor.  
Whatever the ID is, the new prompt that can you do this, it will basically create a plan and basically it will present it to us for our input for us to proceed in the acceptance.  
So that is the heat human in the loop. Why it came to picture was like so that we know the work that LLM is doing is basically.  
Mm.  
What do you call the?  
It is what is what the human is expect expecting from the agent or the LLM.  
So I have some sections related to a human in the low pass bill here. So if we take basic things that makes an AI agentic, not an AI agentic application.  
So we need an LLM, we need rollate, we need memory tools and orchestration layer. So let's take 1 by 1. So memory.  
So basically, uh.  
The application or the agent needs to have a memory layer. It could be 4 different things like it could be if you're building an application with the you know RAC based functionalities there there should be a layer to persist.  
Those data.  
Right. Then if they want to kind of like access some knowledge articles and stuff that is relevant to that enterprise context, you should have somewhere to, you know, preserve those and those should be available to the agent.  
Right. So that when it takes decisions, agent has that knowledge with it so that the decisions will be more aligned with the what do you call the workflow?  
Then agent needs tools. So tools could be basically tools will enable the agent to do stuff, right? So in terms of so office this link discovery agent, so it has the inner policy also because this was actually inspired from the.  
Percy. So if we take common work tools, so Percy has the capability of getting user's e-mail address, you know, drafting an e-mail, sending an e-mail on behalf of a user and if we ask the Percy to the the discovery agent.  
To do a research on a some sort of a prospect, it is able to access the web, go to, you know, define, I mean like given sources and scrape the data. So those sort of tools.  
Basic tools will require when we are, I mean like building an agent. So the tool set will depend on the context of the agent. So if you're building a web agent, obviously we it needs web-based tools.  
So if we if we are building an agent which integrates into the enterprise or existing enterprise, it needs to have API capabilities. So it depends on the context.  
Tools depend on the workflow, give only the tools that are needed. So this is something that I have learned from my experience. So when we designing this super office POC if I show you.  
This is the front end.  
We take the back end uh.  
Agents. So we have this multi agent flow that I'll explain later. So there was a tool. Yeah, I have commented out. So there was a tool to perform web operation. So this is a super agent.  
Agent Super agent's task is to coordinate and get things done from the other agents. So that's a multi orchestrated workflow. So the.  
What happens was like since I have exposed an unwanted tool to the super agent which is supposed to have in the web agents when I ask about the prospect. So there's a tool if you can see a research company here.  
So it is actually supposed to invoke that tool, but since it has the web capability, it goes like doing a research on its own.  
So this if you can see now with that one tool enabled, my application is not predictable now.  
Because agent, I mean the application can do to do things on its own. This is this an enterprise setup so that is not good. So after like debugging and realizing the formats are wrong, I was able to commit it out and.  
See whether it makes the workflow more predictable. But two things. One is like if you if you expose expose only what is needed for the workflow.  
Like if if the agent is working on APIs and you don't need to expose web-based capabilities to that agent, right? If you do that, the agent will behave in a way that you will not be able to predict. So predictability will be broken.  
And uh.  
Basically, yes.  
So that's an example. Uh.  
Each tool should do one clear job. So these things are like basics. I think you already know guardrails, errors and audits. So this is an area that we are still exploring the guardrails. I believe that nowadays.  
What you call platforms like AI Foundry, Azure or AWS. When you configure an LLM you should be able to send guardrails as will.  
So that is how most of the.  
I mean like I think that is the way to do when it comes to enterprise applications because if you take frameworks like Microsoft Agent framework, it has direct integrations with this guardrails from the AI foundry so.  
For example, while we were doing the research, there was a specific what do you call the set up for the PII identification. So that is you can do it using the agentic framework, Microsoft map framework.  
So guard race basically limit what AI can do limit cost and steps. So we we it is not just setting up guard when we say guard race.  
We can set up guardrails from the LLMs and we can set up guardrails using the system prompts and we can set up guardrails using coding as well. So we can set limits, rate limits, API code limits, tool limits and stuff.  
We can set using our code, so that's that's the basic idea about guardrails then error handling so.  
This is very important because since we are testing this application.  
If you don't have handle errors correctly, chances are I mean like since this is a fixed workflow, if one workflow fails or I mean one node for a step fails.  
Depends on the workflow. Two things can happen. Either you can continue with the default value or you can break the flow. So that is a predictable way of doing things as based on my knowledge. So if you don't handle errors properly.  
What will happen is like it will go to the next level with a value that is not supposed to, you know, be with the NLA for example while you're testing. So I think.  
I should be able to show it here as well. Uh, don't know XYZ.  
Alright.  
Have we shut down the last time? No.  
I think later. I think yeah. So while we were testing, we found that. So this agent is supposed to go to the Internet.  
Look for leads. Create a summary.  
And create a task for the user to review that summary and once the user user can basically approve it or reject it or propose modifications once the user approves it that.  
Record will be inserted into the CRM. If it's rejected, that will be basically it is supposed to archive, but we are not doing anything right now. Or changes also like with the changes, we'll be able to save it to the CRM. So what happened is like we saw tasks.  
For the human to approve with error messages like can you approve company name dot not found and you know I review this. This is a beautiful crafted beautifully crafted summary of company of.  
Company name dot not found and it was trying to select for a company that is not found because I did not handle the error properly. So these sort of things are basics that we need to handle. If you use temporal and stuff you might know that in the activities you can.  
Kind of like pretty much handle these scenarios, setting the retry policies, what to do when something happens. More more than that, if you are decoding a value, if you are getting a value out of a LLM goal.  
And you need to be able to like instruct the agent in the system prompt or whatever. Maybe I should be able to show you set the clear value. Say if if the agent is encountering an error, there should be a knowledge.  
Yeah, if you take ideal customer profile, so this actually resolve the issue. If it fails, return error description of the error. Now in the court there's a check to see whether it returns an error constant.  
So these are some, you know, very basic stuff. I think you will get to know. There's 100% chance that you already know this. But anyway, I'm explaining for these sort of subtle things actually make the workflows a bit more predictable.  
Where I am I? I need to open that document again. Give me a second. Any questions?  
That is Christian, by the way.

  
__Poornima Kahatapitiya   __28:01  
It's under one question. This for the implementation for discovery, what type of patterns did you use for discovery? Was it like a magnetic one kind of a pattern or like a semantic registry kind of pattern? Like how? How?  
You said that the tool was the orchestrator was using the wrong tool, but that might be because the discovery is wrong. So what's that? Just wanted to know what the discovery pattern is.

  
__Isanka Patabandige   __28:31  
Uh, this is um.  
I'll be honest, I have not thought of. I don't. I don't think we have thought of implementing pattern here. Implicitly we might have implemented something here, but basically Purna this is a.  
Orchestrated workflow where you have configured the flow using. How can I say show you so program CS if you can see.

  
__Poornima Kahatapitiya   __28:59  
Hmm.

  
__Isanka Patabandige   __29:07  
So I should be able to show you. So it's more of a predictable workflow where you have three agents, super agent, web agent and the prospect agent. And each agent has a specific tool set and each agent is able to talk to other.  
The agent using A to A. It's more like an orchestrated flow.  
Where one agent can talk to another agent, but that agent calls also where and what places that the X agent need to contact. Y agent is also ordered in the floor.

  
__Poornima Kahatapitiya   __29:32  
Mhm.  
OK, OK.

  
__Isanka Patabandige   __29:48  
OK, so it's small. I mean like more than a pattern. I think it's a fixed workflow.

  
__Poornima Kahatapitiya   __29:54  
Right. Have you said?

  
__Isanka Patabandige   __29:55  
So that is what I'm saying, yes.  
2.  
OK.

  
__Poornima Kahatapitiya   __30:14  
Routing rules kind of thing. Is that implemented or it's just anything, any any user query that comes it first will go to the research agent. If the research agent doesn't have information to go to web scraping agent, is it? Is it a defined?  
Static workflow like that or it's standard.

  
__Isanka Patabandige   __30:32  
This is more of a static workflow, so the super agent is basically the fund facing agent where all the chats are routed through.

  
__Poornima Kahatapitiya   __30:35  
Right.  
OK.

  
__Isanka Patabandige   __30:42  
So then super agent has if I show you this is small into the code itself. Actually you will be able if tell me what we have done here. So super agent has a set of tools that we have exposed.  
And these these are basically Microsoft agent framework. These are just basically methods no function calls. So within these function calls there are other calls to the agents basically. So if I take research company if we go into here.

  
__Poornima Kahatapitiya   __31:05  
Hmm.

  
__Isanka Patabandige   __31:16  
Uh.  
Find company website URL. This is sorry extract page content async. So this is actually this is actually play right?  
There should be more API. I mean the agent calls as well calling.  
We won't need it.  
Yeah.  
Yeah, so basically Pooh makes of.  
Fully coded static workflow.

  
__Poornima Kahatapitiya   __31:52  
Hmm, got it, got it. We tell in the meeting.

  
__Isanka Patabandige   __31:54  
Yeah, yeah. Actually we are the and developer is the one who is orchestrating the workflow here more than the agent. So that because when we went into the discussions with the Super office.

  
__Poornima Kahatapitiya   __32:01  
Right.

  
__Isanka Patabandige   __32:10  
Straight up what they said was like we don't want agents running around doing things that we didn't ask for.

  
__Poornima Kahatapitiya   __32:20  
Mhm.

  
__Isanka Patabandige   __32:20  
They want, they want static workflows. They are, they are like they know the outcome. They know what it's supposed to do that this workflow, if it's a lead discovery workflow, it is supposed to.  
Look for leads in a given from a given set of sources.  
And basically.  
Uh, present it to the user so that user can review and accept nothing else.

  
__Poornima Kahatapitiya   __32:53  
Got it.

  
__Isanka Patabandige   __32:53  
In the chat also if someone ask about a company or a lead, it is able to go to the basically able to run the whole complete workflow, same workflow and you know send something for the approval.  
So this is a a predictable workflow.  
Yes, the chats are actually going through the super agent, super agent. I mean the super agent tool set is also we have coded in a way that it that the workflow guys, I mean like super agent doesn't have the freedom to like.

  
__Poornima Kahatapitiya   __33:14  
Got it.

  
__Isanka Patabandige   __33:31  
Two things without calling. I mean that going off from that workflow that is not possible for the agent. So yes, system prompt and the tool set and everything is like they it can only do that workflow.  
The idea is that it's sort of this micro, yes. So for example, if you got a bunch of things, it's one that exposed a bunch of micro. Yes, I don't believe that. So it's more of that high level that like fascinating.  
That's like just uses again like bunch of micro tasks and yes, everything is predictable, yes. Deterministic flows, yes.  
Yes, now if you see these workflows.  
You can say that yes, this is which is like writing. If there's no to be honest, that is half the code is like written like that, but the difference is we are using LLM to.  
Decode the unstructured data. For example, can we in the in the traditional microservices or applications? Can we write the code to? Yes, we can write the code code to go to a certain web page.

  
__Poornima Kahatapitiya   __34:52  
Mm.

  
__Isanka Patabandige   __35:07  
Can we write a code to extract a company profile and let's say product offerings by reading that page without intelligent? Can we do that? No. So that is where we are using the LL AI capabilities for the whole workflow is coded.  
But if you want to do that sort of a intelligent or extractions sort of a task, it could be anything.  
Then we are using the power of LLA because we basically can't write differences for that, no?  
So that's the difference. That's that's the difference when it comes to workflows. I mean the enterprise workflows, everything is coded when you encounter unstructured stuff.  
He called LLL and the responses also be structure in a way that it it is more predictable like you can't set the system from saying extract product information from this the given.  
Sort of marked out content we are providing you. We can't do that. We have to give the exact format. This is what you this is what we are giving. This is what you have to give us.  
The parameter I mean like if I show something company name extraction here this is this need to be refined further but.  
From the given article, find the European product or service company in focus. Extract the company name in the content. If the company's global tech guy exclude, do not return any other text. If it fails, return error. Now if you don't do that, then it can pretty much like extract anything and send out to say.  
Some of the articles I think in the codes that we are mentioning the written formats as well, whether it's a JSON, it's a markdown contest. So those sort of things which we can do using because like practically it is impossible for us to code.  
We have to open that again.  
Yeah. So here we are using providing into the agenda and ask it to do that. But earlier as I remember in my we have need something we have so we wanted to we have some several new he wanted to.  
Summarize it. We are this. We want to categorize it by the location and then use category. So what we did was we trained it. We don't have, we don't have problems, but we use the yeah, yes, it's that is.  
I think at least we are basically moving to the stuff that wasn't the. Yeah, so that is before the foundation models I think. So the difference between that is like where are you?  
Get a LL for a large language model a model where you training the model. Then you feed the data and get the result out of it. Now then came the LLX and the what do you call large large language models.  
What's the word that I mentioned earlier?  
Foundation models. Foundation model is where the that is when the breakthrough happens. No foundation models. What is foundation model is like? It's a basically a model trade on Internet scale data, freely available unstructured data.  
So yes, so it is able to do things based on that whatever the knowledge it was fed during the training process. So back when if if you may have notice we can't test it right now when we.  
CPT was first introduced. When you ask for the current date or time or something, it is not able to do anything now because the data set it had was like kind of like there's a gap like 2-3 months gap because of that.  
It could not, you know, do anything related to the current states, so.  
LLM without tools is basically dumb. No it it can't do anything basically. So it needs tools, it needs knowledge. So now what happened is like since the LLMS foundation models we have are already trained with those data we can.  
Basically expose some tools and get the same thing back. Opposed to what we were earlier like we have to train the agent, not the agent.  
So that is more like in mail, right? Machine learning?  
Uh, yeah.  
Yes. So reality in enterprises, agent demos look smart. Real systems must be stable. Companies limit their freedom. Yeah, so simple terms. We need to be predictable when it goes, when it comes to.  
Uh.  
Enterprises.  
Yes, so.  
This is a concept I think not that new, but earlier human with the loop is something that was not there and if we take CS also CS V3V2 do not does not have human in the loop.  
Because we as humans thought that we can quote everything and basically the LLL will be able to do anything on behalf of human. But the reality was like it was not doing that. So there was like there are.  
We have most need to actually for a human intervention so that human can go and correct. So that is where HITL comes in. So in the super office also we are using HITL. HITL is basically.  
Agent is or LLM is doing working towards a goal set by a human and it is basically prompting it back to the user.  
Whether have I accomplished the goal? This is what you want. Should I proceed or do you want any modifications or do you want to discard basically?  
So in the CLS version three we have the HITLSI know like if you use IDs we we might have HITL like every.  
Every 2-3 minutes it will, you know, prompt us saying where this is what you want, right? So has any one of you I know you might have has anyone of you coded HITL workflows?  
In agentic applications they are the agent basically prompts to the users.  
Yeah, but we need, yes. So this is an interesting area. It's a it's a vast area on its own. We had like we had discussions for days and days on how we can implement this in the CS.  
Not I think the concerns are valid for any agentic application as well. So basically like if we are to wire human in the loop functionality in an agentic application, there's a good possibility that you need a workflow engine.  
Why you need a workflow engine means like?  
Let's say that my agent wants to send a mail and the agent is for sending me the draft for a user to approve for me to approve.  
So when we naturally when we go think, yes, there's a prompt. I mean like we have to send this to the user.  
And next minute user will approve origin. But in reality that is not what happens. You send that, what do you call the approval task to the user? A user might have gone to a tea or something for lunch.  
So the user is off for the day, then it will take good two or three days for the user to approve. Then when when the user comes back to the work, the user will obviously have other work to do. So so the idea is like it will takes.  
Hi.  
To get the response back from a user and during that time.  
There could be issues as well. Now there could be a server outage. You know, API endpoints might not respond. There could be breakdowns, failures. So these sort of scenarios also we need to handle now.  
So that is where the workflow engines come in. So if you take temporal, temporal can uh pose.  
And what do you call basically post for like yes if you want and within that time period if server or something goes down, it will be able to restart and recover the workflow and you know start from where it was post.  
So that is where if you have designing HITL workflow engines comes as a requirement when it comes to enterprises, not just enterprises I think.  
If we are building HITL, workflow will be a must. Just one question that regarding this need for, yes, I think the need comes from.  
Yes, state that it could be. Yes, that is also one capability. There's mainly the fact that like the any left left off, yes, are you the previous mistake?  
Yes, while being resilient, while being resilient to the, yes, at least the the problems I placed. So then I think it's not a big deal because anything like the the sales there. OK, that will be like you know, training because we know it.  
The like the world of the the agent, yes, that's signal and say that some people, but the the main need that I'm just taking a signal from where you left off. Yes, basically the agent need to know.  
They are. It was, you know, once it gets a response from the user to basically, yes, what you mentioned is correct, yes.

  
__Poornima Kahatapitiya   __46:52  
Isanka, I have a question on this. Now when we are doing a human in the loop on a flow, basically we need to maintain the current like current execution state as well as now if you are taking natural language text we need to.

__  
Isanka Patabandige   __47:00  
Yes.

  
__Poornima Kahatapitiya   __47:11  
Decrypt the text as well. Is that the way you're doing like any yes, no or something like that or on the chat it says someone can type. I use allowing them to select a certain thing because if you if it's yes, first thing is you need to take the previous execution state.

__  
Isanka Patabandige   __47:20  
Uh.

  
__Poornima Kahatapitiya   __47:28  
And then like the fluent start from there and also you need you need an intelligence like an LLM to understand what yes means, no means what if yes.

  
__Isanka Patabandige   __47:28  
Yes.  
In users intent test.  
So how we have done it is much of the much of I mean like most of the complexity is already handled from the temporal because temporal where you can post a workflow and send an input.  
As a signal to work to that workflow that you can receive right? That is one part then the identifying the user's intent. So basically what we have do is what we have done is like.  
When a task is prompted to the user, you can define one is like you can define what are the actions it is supposed to be shown. One is approval, rejection, modification stuff that is we have ordered on top of that we have actually.  
This agent is able to decode the user's intent from the regular chat as well. If for an example I can go to the chat and say approve this. Can you change that this name to that and?  
Or modify the draft as will and that decision taking. I mean like identifying that users intent is actually decoded from the LLM itself. So it's like a.  
We have kind of an expose that capability to the agent as a tool where the user input will be decoded and mapped to that whatever the functionality approval or rejection.  
So it's it's a what do you call a very complex implementation where we have done. I think there will be some refinements in the future as well, but basic things is like we need workflow and.  
Kind of like we need a kind of like a LLM where you we need to identify the user's intent as well. We can just like the easier ways like we can prompt with task with the actions as well. That's that's.

  
__Poornima Kahatapitiya   __49:52  
Hmm.

  
__Isanka Patabandige   __49:54  
That's way easier to do. So if you get the approval, they basically insert the data into the system versus when we say approving the chat, you need to decode that and all that saving to based on the data as well. So it depends.  
I hope I under answered your question.

  
__Poornima Kahatapitiya   __50:14  
Yeah, it. So that means there's a decision agent at every step of the workflow, right? Yeah.

  
__Isanka Patabandige   __50:19  
Yeah, it's the same major. We are using the same major to take that decision as the same LLL.

  
__Poornima Kahatapitiya   __50:22  
I'll get up.  
Right.

  
__Isanka Patabandige   __50:29  
So then like that discussion like on and actually through that. So one if something didn't work and then we have a.  
See, even we are, then that's something like you. Well, you mentioned now it's still that is required at the agent level. So it's not something that has nothing to it's basically like part of the conversation.  
So then now that.  
It is now things that you have workflow, right? So it's paid fine and then you have a predefined in the new factor. Fine. Now in case something else you would say yes and the other looks like something in the agent level.  
So you mean, for example, you need to take a closer that you could do something and like ask if you get to see. OK, that point like there's something that's like the big holding in. Hmm, it's not like the.  
Yes.  
Then you said that you don't then you get protocol. It says that you are talking to the agent. The agent also need to respond and say I want to get something and then the two options like you know.  
Then I'm just saying about themselves again. So he will answer and convictions of that, then at that time the agent prompts you. Is this located to workplace like that? Yes, at that point.  
Uh, you can repeat. You are really sending the consent to whatever your response to the agent. It's then it will be again.  
We're not that that that's how you can match that again STM protocol I'm just going to so but they want to use the the team's close to the age and that's new basic work. So what we have done is.  
Yeah, I have this points. Yeah, it's going to multiple checkpoints. I see. I will check the points. We need to get, like, just like, the one. Yeah, but on this, this is asking some questions.  
Right, right. But the it could be a agent, agent itself. We're all working, then you can.  
So how we handle that history is like what we do is like when the workflow is running we are creating the message thread actually. So each checkpoint agent is sending a message to that that conversation saying hey I found this article in the link.  
So that when the when it comes to the HID and when it proceeds, let's say it has agent has some sort of a history how it came from and one other thing is like while we were doing the research.  
Only implementing HIT. I remember that like when the agent is prompting a task for the user to approve in the system prompt, we can decide.  
That based on a variable agent will go into a certain mode so that within in that mode this enabled and when the agent has a LL AI sorry HIT task is available that agent will whatever the chat we do with that agent basically will update.  
That task so in that it's like an update mode in that flag is enabled so we can directly converse with that agent and you know get the details draft updated in that mode and finally when we give the approval.  
So how we do is like we have this conversation but the task history is basically saved in the temporal side. The draft if you if you have X e-mail draft and user is conversing to the agent and change it the X to the Y that draft detail is currently saved in the temporal side right now but once you give.  
With the approval, we can kind of like change that flat to force then the agent will come back to the normal mode. So it will go out of that, you know, HIT task and continue with the rest of the floor. So like.  
One is like you can give action buttons where you can, you know, proceed to reject. Other ways like you can flag the LLN so that LLN will become a intent engine where it will converse with the user and you know, negotiate the changes.  
Then it will only do that part without. I mean like one challenge we had was like when the agent has a task to approve, so user has a task to approve. So when we trying to like have a chat with the agent and try to change that.  
So update the draft. Sometimes the agent was like what do you call misreading the user's intent and directly entering the data into the system. So how how we fix that process using that flag?  
It's all just like spinning up a subpage and are they that mode is like, you know, yes, yes, exactly subpage. Yeah. So I'm saying it's the same agent, different mode.  
Getting more. So is that great. That's the screen training. We still do that lower there. We do the talking that you know things just so I just wanted to make some of this at the IT area so.  
That humans become a rule. Yes, one way or not I say so even but it's a something and he wants to know if there's a tool to that if you just call it yes.  
That but then at this point then you want this.

  
__Poornima Kahatapitiya   __57:31  
Uh.

  
__Isanka Patabandige   __57:39  
Yeah, no, sorry, I'm just speaking.  
To this mix, yeah. So when that's special, it would fall us special you components should pop up under the agents that so that should take the intent. That's all if you enable thinking.  
Based model see and you should be able to see that it is like thinking thinking should I call the notify user. It's like a tool code. Basically it's IDL is just another tool code for the agent.  
We must be giving something like bunch of answers. That is that we have done also, right? We give the I mean not the answers. It's the same as like rendering a set of buttons, right? Yeah, same.  
Poorna was going to say something.

  
__Poornima Kahatapitiya   __58:43  
Yeah, so I have a small question on handing this off to offline mode on temporal. So let's say we're executing something and if our state is dirty, how can how are we handling that dirty state? Let's say we're executing something and the old approval is a.  
30 state it's inconsistent.  
Are we handing that? Are we doing like a check to see if the state is dirty or inline?

  
__Isanka Patabandige   __59:10  
Then dirty state.  
I I think about the state of the business application being dirty. I think draft being dirty.

  
__Poornima Kahatapitiya   __59:36  
The yeah, draft being that we are handing over to an offline mode and executing something else, right? And then we get some, let's say we are doing, we are after they're doing a web scraping and then the data has got updated.

__  
Isanka Patabandige   __59:45  
Yeah.

  
__Poornima Kahatapitiya   __59:52  
Then the approval that is pending. If it's approved, it's a inconsistent state, right?

  
__Isanka Patabandige   __1:00:01  
Depends on the context, right? So.  
We can you give me an example if possible, Poorna?

  
__Poornima Kahatapitiya   __1:00:14  
So for let's say we are doing a lead discovery and then we found a lead and then we are waiting for an approval and someone has updated it, updated the leads in this and then now we are what we are doing is we are not waiting until the approval happens. We are executing something else also let's say we are.

__  
Isanka Patabandige   __1:00:15  
Thank you.  
Yes.  
Yes.

  
__Poornima Kahatapitiya   __1:00:34  
We are doing another lead discovery. Now that lead discovery also gets the same customer and that previous customer the edited lead is also there. But let's say now this one for some reason it gets approved by another proven ghost and that one is also proved in the same.

__  
Isanka Patabandige   __1:00:35  
Uh huh.  
Um.

  
__Poornima Kahatapitiya   __1:00:51  
Customers leads have two different data, right? There's a data inconsistent.

  
__Isanka Patabandige   __1:00:56  
Yeah, that it's good. So that is actually, yeah, yes. So that's it's definitely we validate basically, yes. So how we do that is like I think it has nothing like.

  
__Poornima Kahatapitiya   __1:01:00  
Yeah.  
All right.

  
__Isanka Patabandige   __1:01:11  
You know, in a very, very, very crude way. What we do is like we we send an API code to the superbly side checking whether this there's a entity available for this website you are.

  
__Poornima Kahatapitiya   __1:01:21  
Custom exists. Hmm. Right, right, right.

  
__Isanka Patabandige   __1:01:28  
There's been more, yes, and the rules are making I mean two agents were making traveler. Yes, yes, decision. Thank God. And that point something needs to be there like.  
Yeah, I think these things we can handle without the IT depicts. Yes, this thing recently.

  
__Poornima Kahatapitiya   __1:01:59  
Yeah.

  
__Isanka Patabandige   __1:02:06  
And in one of the we do like the validation for the last section of field and they have been like inserted to give a line. It's it's only we just stay with that case what's happening certain but this one will take you because they are already there. Yes Sir. I did something because the media came up and we we discussed.  
OK, not just insert, but insert that insert. At that point you get a two or three checks. It's about how you design the workflow, right? How descriptive or how?  
How many subtasks you have within a given local? You can integrate everything into a single activity or something, or you can have you know, specific task as well. The good point is that like when you have a patient doing it for you.  
That you all that I will, that we, so you know that's it. Yes. So that is why we code the workflow at that is why we have.  
Right. Yeah, right. One question regarding the task, I feel it. Yes, yes, actually within the.  
They like uh we can try this one from like parameter. Yeah we are going to the agent going to uh draft the e-mail. So the agent is not going to send it to otherwise the user is comfort. Yes it's he he owes so much of the basically.  
Invoke from the workflow schedule. Basically we have the lead generation schedule running and once before it inserts that data into the super office only, it creates a task and for us to so it will basically relay that task to the chat agent.  
Let's pay them to send it to us.  
So the regular tech based conversing method, yes, we might not need we can.  
We sign it in a way that we can like when you ask for a certain information from an agent, they will create something and we'll send it for app to work, but it's like redundant.  
Maybe bits.  
Because I have tested that I mean like while I was testing I exposed JTL task as a tool to the agent and I in the description I have mentioned whenever you saw ask for approval call this tool and I was like can you do a research on 99 next and send me for approval.  
Then it will create the IT created HIT task and save for my approval. So then like it was like more for testing but that is also possible like if you expose a tool, expose anything as a tool to the agent.  
And if you put a well enough description, it will be intelligent enough to invoke based on a scenario. So everything will depend on how we code the the the idea is like we should be very predictable.  
When we call these agents and the workflows, one make aspect I think I could not touch is the observability because that is also very crucial area that we need to touch because with the LLMs.  
These workflows like since we code the workflows and we have what you call structured static workflows.  
One might can say that putting the correct logging and stuff will be enough to debug the workflow, but I think for the decisions that LLM is taking, let's say it is decoding some sort of a.  
Summary from a even website article though there is a property here saying like extract news articles from a even source and we have given instructions not to you know, I mean to extract advertisements and stuff.  
And for an example, let's say we have a company that's of office that has nothing to do with our criteria. So we are looking for leads in technology domain and we have let's say some sort of a food based company. If there's of office that means something must have gone wrong then we need.  
With the capability to identify they are actually it went wrong so that set of so it becomes it. So if you I think.  
Read about open telemetry and stuff for now these sort of protocols are natively available in the frameworks.  
And we have up to some level worked on or tell implementation as well in the CN site. So if you enable open telemetry metrics, I think it you can configure whether to send them into the HRP inside. So whatever the places so you can have.  
Your own containers and set up as will. So that's an area that we are still discovering. That's why why I did not including it here, but I just put it.

  
__Poornima Kahatapitiya   __1:07:40  
Maya, what's the model that we are using?

__  
Isanka Patabandige   __1:07:41  
7.  
What budget?

  
__Poornima Kahatapitiya   __1:07:44  
The LLM model is GME.

  
__Isanka Patabandige   __1:07:47  
This is 4.1 mini but that is going to they are going to transit the 4.1 I think on 13th February.

  
__Poornima Kahatapitiya   __1:07:55  
So how are we handling context window sizes?

  
__Isanka Patabandige   __1:08:02  
We are not doing uh.  
What do you call the the contexts are not that large at the moment. Yes, yes, yes.

  
__Poornima Kahatapitiya   __1:08:09  
Make all right input opens are OK.  
Good.

  
__Isanka Patabandige   __1:08:16  
Oh.  
For the moment we do not have any issues with the context windows, but CNS and in the chat history and stuff we are saving it in the CNS side. Then for every LLM call we are attaching those information as well and we are.  
Truncating based on a certain limit test will, but so far we did not encountered any issues with the context window size.  
But we have observed issues with the token usage though that we we have to look into.

  
__Poornima Kahatapitiya   __1:08:57  
Right.  
Right, right now the functionality is just getting leads, right? We are not allowing users to ask a question about a lead or something, right?

  
__Isanka Patabandige   __1:09:00  
Right.  
It is a capable, it is capable, but the in if if if the agent, I mean like the user ask about certain lead details, there's a fixed part that the Super super agent has to execute to get that lead information. So it's it it is similar to that workflow.

  
__Poornima Kahatapitiya   __1:09:22  
Mhm.

  
__Isanka Patabandige   __1:09:25  
So basically it will pass that company name as input to that workflow and it will execute the same workflow.

  
__Poornima Kahatapitiya   __1:09:32  
Right, right, right. On web scraping, I like are we saving the raw content as it is or are we structuring it out using an LLM code programmatically structuring?

  
__Isanka Patabandige   __1:09:41  
No, we.  
We are, we are, we are getting markdown data. So in the in the system prompt we have instructed it how they and how we expect from the from the API.

  
__Poornima Kahatapitiya   __1:09:50  
OK.

  
__Isanka Patabandige   __1:10:01  
But the problem that we are facing is like we were using a fire crawl for the scraping, but we decided to go with the playwright instead, which is non intelligent. Basically it will scrape the database on JavaScripts.

  
__Poornima Kahatapitiya   __1:10:18  
Hmm.

  
__Isanka Patabandige   __1:10:18  
And we had issues with that because it's not intelligent enough to extract the correct information. That is one sometimes. Then we had memory issues like opposed to using a service, then that memory stuff will be handled by that API service that we don't have to worry about that and if you take fire roll, the fire roll is.

  
__Poornima Kahatapitiya   __1:10:28  
Hmm.

  
__Isanka Patabandige   __1:10:38  
Underneath it is running a a what do you call intelligent LLM. I think it is Gemini something. So it is the result we are getting back is more accurate some of the services.

  
__Poornima Kahatapitiya   __1:10:50  
Hmm.  
Have you tried crawl for AI? Check that out.

  
__Isanka Patabandige   __1:10:53  
OK.  
Not yet. So this cast it since it's for a POC where we went with the playwright, but we might go into a service actually when it comes to actual implementation. So we play that just.

  
__Poornima Kahatapitiya   __1:11:07  
Hmm.

  
__Isanka Patabandige   __1:11:12  
That's fine. OK, so you said like the it was happening inside the the define work group and finally we need to like another agent.  
Playwrite is basically it's it's how it's coded right now. It's like a.net function. So so inside that function there's a playwrite basically playwrite MCB servers we are using with all the capabilities.  
And when the when we we want to scrape something, we basically send that URL into the playwright function and it will basically invoke and get the things done. It's not a it's.  
And then if you said like, well then post a license, it's not gonna give you. Yes, yes, yes, I lot of errors. Yeah, like there's so much to do. I'll give me the.  
That was like we can just like probably at least agent things sort of things inside the work fixer and then you have to work. But then maybe now this like for example, but that has to be agent. Yes, if you use fire call, it's agentic.  
I mean, fire crawl itself is intelligent. OK, yes, yes, they take care of it. But playwright is, yes, we are actually facing challenges right now with the playwright. It is able to get the things done like 80% of the time, but now and then we see errors.  
He is probably.  
Yes. So why we use Playwright currently to extract the links from articles. Then what we do is we go to that link, can extract the content, then we send that content back to an LL to extract the company name.  
So it's a by step flow.  
So in terms of that, since it's just extracting the content, not a big issue, but now and then I have seen errors where I may have mainly is the memory I think amount of memory.

  
__Poornima Kahatapitiya   __1:13:34  
Also Isanka like.  
When when I use playwright in one of my projects, when it encounters authenticated website or 400 bad requests, it it scrapes that as a 400 bad requests and also gives.

__  
Isanka Patabandige   __1:13:46  
Yes.  
I.

  
__Poornima Kahatapitiya   __1:13:52  
Did you all have that tissue?

  
__Isanka Patabandige   __1:13:53  
No, at the moment we are just creating for news articles, so we didn't have that issue, but yes.

  
__Poornima Kahatapitiya   __1:13:55  
Mm.  
Oh.

__  
Isanka Patabandige   __1:14:02  
Yes.

  
__Poornima Kahatapitiya   __1:14:03  
Take it just scrapes and give 500 data scale, scrape color content as 500.

  
__Isanka Patabandige   __1:14:11  
Yes, yes, yes.  
So yeah, since it's just a POC, we are OK. But if we are to build a, you know, a production grade enterprise application, player ID is not the solution. The simple stuff, yes.  
It was like, yes, mainly the cost and we we actually requested the key from the client, but somehow we did not received it, so we went with playwright instead.  
What's that? Firefox we had, but the subscription was, uh, I don't know, expired, I think.  
Pilot one is like 99%, 99 accurate. Never had issues. Only thing is like the price those things.

  
__Poornima Kahatapitiya   __1:15:01  
I have this. I had a question on playwright this this this is a deployment question. So playwright it runs a browser so it takes a lot of memory headless.

  
__Isanka Patabandige   __1:15:10  
Yes, headless. Yes, yes, head. Even in the headless mode, it requires a lot of help.

  
__Poornima Kahatapitiya   __1:15:17  
Ravi spinning up a new pod just today. Do play right or up a existing application container.

  
__Isanka Patabandige   __1:15:24  
At the moment Marcang, it is in the container as it is a problem for Asitha. So he he scares based on the network usage.

  
__Poornima Kahatapitiya   __1:15:29  
Mm.  
Right.

  
__Isanka Patabandige   __1:15:41  
It's getting on. So guys, as we saw, it went up to.  
I need to also just for for one. So this is very high. Yeah there is point because like it is loading this and that that everything being we were talking like something similar just to isolate this like.  
That's going to see them more than that. Maybe it's finding the separate. We don't have something to do. We hear that that's something to be used to be.  
Yeah, I said we spoke that it's. I can choose the destination and then if we just ask and just get back the result.  
Assuming assume there is a so we can have fun let's say and we would just express to that and wait for the agent.  
Yeah, we have some jobs, but we haven't thought about but we do something because like in our scenario we have we have.  
I have multiple users. I mean the each of those like if you like several layers of link generation. So there's a lot of activated instances of this so if it needs.  
It's saying signal to be a let's let's let's do the manage service. It's very easy so that we don't have to manage all these complexities. Yes, that's that.  
Yeah, right. I think we went of course a bit, right. So that's actually that's I have for the day. Hope I covered.  
So hope you'll be able to you were able to learn something and miss no any questions I assume.

  
__Chatura De Silva   __1:18:37  
Thank you. Thank you. Yeah, that was very useful. Thank you, Isanka. I think you're talking with experience also, right, having to do a solution for super office.

__  
Isanka Patabandige   __1:18:39  
If that.

  
__Chatura De Silva   __1:18:55  
At this time, any any other questions guys? Uh.  
Any any areas that we need to cover in the future sessions that you foresee apart from the stuff that we saw in the plan?  
If you have any ideas, maybe later just sync up offline and we can update the plan also.

  
__Isanka Patabandige   __1:19:25  
Perhaps Sir, we'll perhaps we'll have the session in the future on how to designing workflows for the customer. What do you call the problems that customer is facing?

  
__Chatura De Silva   __1:19:34  
Hmm.  
Yeah. So I think, yeah, that's a good one. Even identifying the use case, how to prioritize, yeah.

__  
Isanka Patabandige   __1:19:50  
Yes.  
Yes.

  
__Chatura De Silva   __1:19:57  
All right, let's save the recording.  
Claudia, anything else that we need to cover?

__  
Isanka Patabandige   __1:20:10  
Anything.

  
__Chatura De Silva   __1:20:13  
I can't hear you.

__  
Isanka Patabandige   __1:20:15  
It.

__  
Chatura De Silva   __1:20:16  
Alright.

__  
Isanka Patabandige   __1:20:25  
Oh, now we can.  
It's sold, it's.  
It.

  
__Chatura De Silva   __1:20:32  
OK. So then we wrap up, OK.

__  
Isanka Patabandige   __1:20:34  
But.  
Have a good day.

__  
Chatura De Silva   __1:20:38  
All right. Thank you. Bye.

__  
Claudia Dias __stopped transcription

---
