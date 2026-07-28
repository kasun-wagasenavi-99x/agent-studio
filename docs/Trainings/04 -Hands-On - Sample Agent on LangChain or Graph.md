# 04 -Hands-On - Sample Agent on LangChain or Graph

> Consolidated training documentation generated from the `Trainings/04 -Hands-On - Sample Agent on LangChain or Graph` folder.

## Source Files

- Article  - Hands-On- Sample Agent on LangChain or Graph.docx
- Transcript.docx

---

## Article  - Hands-On- Sample Agent on LangChain or Graph

# Building Agents with LangChain: From Simple Tools to Multi-Agent Systems
Agentic AI is no longer just a concept-it is rapidly becoming a practical engineering discipline. In a recent training session, we explored how to build intelligent agents using LangChain, how they differ from traditional chatbots, how Model Context Protocol (MCP) extends their capabilities, and when to move toward orchestration frameworks like LangGraph.

This article captures the key technical foundations and architectural insights from that session.

## From Chatbots to Agents
The starting point for understanding agents is recognizing how they differ from chatbots.

Early large language model (LLM) systems behaved purely as chatbots. They responded to user prompts but had no access to tools, no persistent state, and no ability to act beyond text generation. Over time, tool usage-such as search or code execution-was introduced.

An __agent__, however, goes further:

- It can use tools autonomously
- It can access structured knowledge bases
- It can maintain memory or state
- It can plan and execute multi-step reasoning

Traditional bots (pre-LLM automation) were workflow-driven but not intelligent. Modern agents combine reasoning \+ tools \+ context. That combination is what makes them powerful.

## The LangChain Ecosystem
The LangChain ecosystem today consists of three major layers:

### 1. LangChain
High-level framework to build agents quickly using:

- Models
- Tools
- Prompts
- Memory

This is ideal for rapid agent prototyping.

### 2. LangGraph
A lower-level orchestration framework that enables:

- Deterministic workflows
- Conditional routing
- Cycles
- State-driven execution
- True multi-agent collaboration

This is suited for production-grade, structured orchestration.

### 3. Deep Agents
A more abstracted approach for building agents using composable building blocks with minimal orchestration logic.

In the training session, the focus was primarily on LangChain fundamentals before exploring orchestration patterns.

## Creating a Simple Agent in LangChain
At its core, building an agent in LangChain is straightforward:

- Choose a model
- Define tools
- Provide a system prompt
- Inject optional context
- Initialize the agent

A simple example demonstrated a weather agent. Even with mock tools, the key concept was clear: the agent decides when to call a tool and how to use its output to respond.

The important components in LangChain are:

- __Agents__
- __Tools__
- __Messages__
- __Prompts__

In most simple implementations, agents and tools are the primary building blocks.

LangChain’s documentation provides extensive references, but the session emphasized hands-on understanding over theory.

## Model Context Protocol (MCP): Connecting Agents to the Real World
One of the most powerful extensions discussed was __Model Context Protocol (MCP)__.

MCP enables agents to connect to external systems, APIs, or services in a standardized way. Instead of embedding logic directly inside the agent, MCP acts as a bridge between agents and real-world tools.

Key highlights:

- MCP servers can be local or remote
- Supports multiple transport mechanisms (e.g., studio, HTTP)
- Can expose automation services to agents
- Enables integration with web automation, scraping, or enterprise systems

A demonstration showed:

- A math MCP server
- A weather MCP server
- A remotely hosted MCP server
- Integration with external documentation sources

Even if a base LLM does not “know” something (e.g., specific service capabilities), the agent can retrieve that information through MCP tools.

This is how agents evolve from text generators into system operators.

## Real-World Challenge: Bypassing Web Protection
In a real project scenario, an automation agent needed to download tender documents. Traditional browser automation (e.g., Playwright-based MCP) failed due to Cloudflare protection.

The solution involved using a remote web automation MCP service that supports:

- IP rotation
- CAPTCHA handling
- Remote hosted browsers

This highlights an important lesson: agent capability is often constrained not by reasoning but by infrastructure constraints. Production-grade agent systems must consider operational realities like bot protection, authentication, and network security.

## Multi-Agent Systems: Clarifying the Confusion
One of the most important discussions during the session was about “multi-agent systems” in LangChain.

In LangChain:

- Sub-agents are often defined as tools.
- These tools may internally call LLMs.
- However, the final response always flows through the primary agent.

This is not true for multi-agent communication.

A genuine multi-agent system requires:

- Independent agents
- Each capable of producing outputs
- Direct coordination or routing between agents
- Shared state

This is where LangGraph becomes necessary.

## LangGraph: True Orchestration
LangGraph introduces:

- Nodes (agents or processing units)
- Edges (conditional transitions)
- State objects (shared memory across execution)
- Subgraphs
- Cycles
- Human-in-the-loop support

Unlike LangChain’s tool-based composition, LangGraph enables:

- Conditional routing
- Execution loops
- Stateful workflows
- Agent-to-agent collaboration
- Node-level response streaming

LangGraph also integrates with:

- __LangSmith__ for monitoring and observability
- __LangServe__ for exposing chains/graphs as REST endpoints

This makes it production-ready for enterprise systems requiring transparency and auditability.

## Skills vs Multi-Agent Systems
A new concept discussed was __Skills__.

Skills allow dynamic loading of instruction sets based on context. Instead of spinning up multiple agents:

- A single agent loads different instruction modules
- Skills act like specialized behavioral overlays
- Tool selection becomes context-aware

This simplifies orchestration while preserving modularity.

Skills are particularly useful when:

- You want domain-specific reasoning modes
- You want runtime prompt switching
- You want to avoid complex graph orchestration

## Advanced Concepts in Agent Design
The session also touched on advanced capabilities:

- Human-in-the-loop validation
- Long-term memory
- Deterministic workflows
- Scheduler-driven background agents
- Hosted agents (e.g., Azure Foundry integration)
- Using hosted models inside LangChain
- Connecting externally deployed agents as tools

These are essential when transitioning from demo agents to production systems.

## Case Study: Vulnerability Monitoring Agent
To demonstrate a more realistic implementation, a vulnerability monitoring agent was built.

### Architecture Overview
The system included:

- CVE fetching skill
- Risk analysis skill
- Team notification skill
- SQLite database for tracking processed vulnerabilities
- CLI interface
- Scheduler running every 30 minutes

### Workflow
1. Fetch latest vulnerabilities from an API
2. Filter by relevance (e.g., tech stack constraints)
3. Analyze severity
4. Check if already notified
5. Send alerts to Microsoft Teams
6. Repeat periodically

This demonstrated:

- Skill-based modular architecture
- Persistent storage integration
- Scheduled autonomous execution
- Enterprise notification integration

It also showed how agent systems can operate continuously, not just interactively.

## Key Takeaways
1. Agents differ from chatbots through tool use, memory, and autonomy.
2. LangChain is ideal for rapid agent development.
3. MCP connects agents to real-world systems.
4. Skills provide modular specialization within a single agent.
5. LangGraph enables true multi-agent orchestration.
6. Production agents require observability (LangSmith) and deployment strategies (LangServe).
7. Real-world constraints (CAPTCHA, network policies, hosting) are critical design factors.

## Final Reflection
Agent development is moving from experimentation to engineering discipline. The shift is not just about using LLMs-it is about designing structured, observable, stateful systems that integrate deeply with enterprise workflows.

LangChain gives us speed.  
 LangGraph gives us control.  
 MCP gives us connectivity.

Together, they form the foundation of modern agentic architecture.

As agent systems grow more complex, understanding these distinctions is what separates simple demos from scalable, production-grade AI solutions.

---

## Transcript

__Agentri Training (Physical session)-20260227\_093432-Meeting Recording__

February 27, 2026, 4:04AM

55m 32s

__  
Claudia Dias __started transcription

__  
Uditha Bandara   __0:11  
Today we go through with how to create a agent easily using Langchain. Actually Langchain is a Python and TypeScript supported agent framework. We can easily.  
Create agents some of might be familiar with this. Actually let's check what is the main different of chatbot and agent first in the.  
Like starting stage of the chat GBD, it's only chatbot. They it don't have any tools in first stage, but now it has some tools with search capabilities and some other tools actually.  
When compare compare with normal chatbot and autonomous agent agent agent has intelligent when when compare with chatbot chatbot also has intelligent but agent has.  
Their own tools and we can give you specific knowledge base using Rex and we can maintain state also when compare chatbot and the agent main different of.  
Agent is agent has own tools and knowledge base also and when talk about bot before come before arriving that agent or chatbot concept they are.  
Previously also that bot concept that we can use automate workflows. When we talk about bots, I don't have any intelligent actually and.  
We can connect various tools, but both with the intelligent actually is a agent, yeah.  
Yeah, when talk about the Lang chain, there actually are three different like frameworks actually. Yeah, the Lang chain, Lang graph and deep agent.  
Deep agent is I think newly arrived concept. In the previous it only had length channel and length graph concept when talk about those different of those three.  
Deep agent is actually very abstract. Yeah definition. We can create agent easily and simplest way and like we can create some custom agent.  
Like it's like building building blocks and create a custom agent easily. But when talk about land graph it has a low level orchestration like we can create deterministic workflows.  
Like heavy customization also, yeah, and let's go through how we can easily create agent using length chain. I will show some.  
Code demo how how we can create a agent simple agent using link chain.  
This is some simple weather then actually.  
What he can do is yeah, tell the weather prediction of when user given prompts, I will.  
Start and show you how it's working.  
Yeah.  
Actually it use some tool, but it's not actual tool. Uh, it is uh uh.  
Some demo tool we can ask what's the weather and I I give some from user prompt what is weather in San Francisco then it.  
You response like that then you can see how we can create agent actually very simple way using.  
Thanks Chen. We can use any model, we can custom any model and we can give any tools and pass and give any tool and we can give any system prompt also. Then they can we can give context of that agent also.  
And I will show some other example some advance mean.  
In India we gave some system prompt also.  
And define more than one tools, but it's not actual tool. It is demo only. There are there are few concept in I will show.  
These are core components of Lancher. It's there are there are agents, models, messages and more stuff, but mainly we are using agents and tools.  
These are the most important concept we can create.  
Easily using those concept. Uh actually long chain document also uh very helpful to create.  
Agent initially you can go through and understand those concept.  
I will learn and show how it's working.  
Yeah, it gave a response like it's some. It used some demo tools actually, not real tools, but you can see how it responding.  
Yeah.  
Any questions so far?  
Any question I will continue. Then I'll show you how we connect MCP. You know, I think some of may not hear about MCP, but all of I think most of.  
Then heard about MCP. MCP is a model contest protocol. That mean we can connect like different application or real world things to agent. Then agent can communicate with them and.  
Yeah, then automate those stuff. I will go through some example how we can connect MCP.  
Yeah.  
I created some uh custom MCB service actually in there. Uh you can see uh.  
This is actually a demo agent that can agent in a MCP that can calculate the math operations. So this is tailored using fast MCP. We can create custom MCP servers using fast MCP.  
And I created some weather server also with the custom MCP. This is actually a demo, not not a real one, yeah.  
This is how we are using model context protocol inside applications like there are two different ways we can connect those.  
Two, I think three different ways. So I think there are some there's a transform method, three different transport method in there. One is studio IO and HTTP and I think yeah might be other one SSC.  
As I remember also.  
In Studio method we can give actually MCP path. I give SMI match MTP server path in here using Studio transfer method and it can connect that MCP.  
And whether MCPI I'm using that HTTP. We need to run that first and post it.  
And I used some remote MCP server also. That mean we can use local MCP server and also we can use hosted MCP servers also in in here I use some.  
Uh.  
That we can use the length chain documentation. We can, yeah, connect length chain documentation via MCP. I use that in here. I will run and show.  
How this working?  
I asked several question you can see from agent I asked first question answer math operation then that asked about the current weather and also.  
I have some custom knowledge that mean actually GPDR 4.4 G 44.1 don't know about MCP service actually but using the these.  
Hosted NCP Sir, we can get the knowledge. You can see it responded.  
Correctly as we expected.  
And also I need to share my some my NRC tender agent related knowledge. Also we faced a struggle when using.  
Actually there was a task to down download tender documents. Then we face struggle. We we first use playwrite NCP but.  
Some of tender providers enabled cloud protection. Then we actually we couldn't use playwright that cannot bypass that challenge, therefore.  
I research and uh found uh some uh.  
Service that we can use this and bypass those challenges when we face in a web automation related task when we use when we creating agents.  
Actually you can sign up and agree get seven days free trial for testing purpose. I will show how we can use this service.  
With our yeah agent development actually there there is MCP also we can configure and it has to different different tools.  
Actually this is the important tool set we use in our.  
Project that's to bypass that Cloudflare protection window download documents. Uh.  
We can uh connect it with the HDVOSSC any method.  
I will show some demo using that.  
Yes, got Co Violet.

__  
Akila Weeratunga   __15:55  
We need one quick question. So the website you like data like does it allow to like host MCP service like?

__  
Uditha Bandara   __16:04  
No, no, no, no. They're not allowed to host MCP servers. They already have web automation MCP server. Actually I actually it's remotely hosted. Then we can use that.

__  
Akila Weeratunga   __16:15  
Mhm.

__  
Uditha Bandara   __16:19  
To perform web automation task that mean that browser hosted in their server actually then when do web automation task remote browser running in their environment.

__  
Akila Weeratunga   __16:29  
Oh.

__  
Uditha Bandara   __16:36  
And there are, yeah.  
They they support that IP rotation and capture capture auto capture. So also that mean we don't need to care about anything, we need to get this service and use the MCP server.

__  
Akila Weeratunga   __16:56  
OK.  
Hello.

__  
Uditha Bandara   __16:58  
Actually we need to 1st we need to enable that browser API and web API. Then we have the full access to automate.  
Uh easy easily using uh their uh capture bypass and uh IP rotation. Also I I will add those uh APIs.

__  
Akila Weeratunga   __17:14  
OK.

__  
Uditha Bandara   __17:30  
You can see that it's uh enabled capsule also.

__  
Akila Weeratunga   __17:42  
Thanks.

__  
Uditha Bandara   __17:43  
OK.  
I sure.  
I think it needs some payment method, but previously it didn't need any payment method when I use it.  
This way.  
OK, we need the mainly this scraping browser thing. Using this we can easily automate everything using this scraping browser. This is remotely hosted in the server actually.  
I will try to show some demo.  
I'm using client as a this VS code copilot in here.  
Sorry guys, face on connection issue. Hope I am audible.

__  
Sameer Basil   __20:00  
Yeah, we can hear you, Uditha.

__  
Uditha Bandara   __20:10  
I will add the MCP server to BS code.  
This code.

__  
Sameer Basil   __20:19  
But it's I think Poornima has a question.

__  
Uditha Bandara   __20:21  
Yeah, you can ask.

__  
Poornima Kahatapitiya   __20:23  
Who did the value of building stuff with the like? I mean I saw that you build a certain line chain work for the weather API. Did you try to orchestrate such with line graph as well and then also because line chain comes with the package?

__  
Uditha Bandara   __20:34  
Yeah.

__  
Poornima Kahatapitiya   __20:43  
The Langsmith, Langraf and Langtin like you can have callbacks to Langsmith to observe also. Did you try those?

__  
Uditha Bandara   __20:43  
Yeah.  
Uh.  
Yeah, I didn't go through many with land graph actually, because I didn't more time to explore, but I go through. Yeah, we can orchestrate easily using those land graph.  
Yeah, but I didn't go go through many because this is the some simple agent demo. That's why I used only land chain.

__  
Poornima Kahatapitiya   __21:12  
Welcome.  
Right. Cool, cool, cool.

__  
Uditha Bandara   __21:19  
If you, yeah, if you can share your you can share with Langraph also. I think you have some experience with right, right in Langraph, yeah.

__  
Poornima Kahatapitiya   __21:31  
Um, yeah, maybe after your session is done, we can, yeah.

__  
Uditha Bandara   __21:34  
Oh, yeah, yeah. OK, yeah.  
I'll connect the right data in CP. Uh.  
Yeah, I think it's TTP. Uh.

__  
Poornima Kahatapitiya   __22:25  
Oh, did you did these MCP servers? Did you use this MCP servers dot org or MCP servers that repository to find this bright data thing or you just randomly found?

__  
Uditha Bandara   __22:39  
Uh, sorry.

__  
Poornima Kahatapitiya   __22:40  
This this bright data MCP server you found it randomly or did you use that MCP that repository to find this?

__  
Uditha Bandara   __22:49  
Actually I used that bright data service previously in my some projects but in that stage there is there was no NCB. This NCB thing come up with new thing.

__  
Poornima Kahatapitiya   __22:54  
All right.

__  
Uditha Bandara   __23:04  
Yeah.

__  
Poornima Kahatapitiya   __23:09  
Yeah, I'll share a link. So there's this repository called awesome MCP service that that sometimes I use too. So there you have like open source and paid all these MCP servers.

__  
Uditha Bandara   __23:23  
OK.  
OK, it connect that wided MCP server. Actually it is remotely hosted you can see.  
But I think we need to pass some extra parameters to access browser that it's scraping browser.  
Let me check.  
But let's also do some simple demo how it connect that MCP server.  
Let's do some sample query. So it's about particular.  
Actually we can do many advanced tasks using this, but I think there's some issue in payment. I think it need payment now, but previously it didn't need.  
We can uh test that in uh free trial also.  
Yeah it use that MCV server remote remote host at MCV server you can see but we can do advanced step also but I didn't I cannot go it now that.  
Because that problem is.  
Is there any other questions?  
OK, let's go to the next flight. Yeah.  
Yeah, a concept called a multi agent system also in this Lang chain and Lang graph. We can like when we using one agent it can like when using a lot of tools.  
Actually it's overhead and overload to agent. It can cannot identify exact tools what what it need. Therefore we need be using that multi agent system we can divide.  
Responsible responsible to different agents. Then they can perform separately and collaborate and perform task using multi agent system in.  
Actually I'm currently only focusing that land chain, not land graph. In land graph there are some concepts. These are sub-agent, handle, frout and custom workflow. Actually when I go through this I figure out actually.  
This is not actually multi agent like I will show.  
Yeah.  
These are the patterns using in language. Those are sub agent that is it use main coordinate agent and actually the sub agent mean it use sub agent as a tools not.  
Actually agents and hand off also and skills. Also I I created some application using this skills pattern.  
But it not actually using multi agent, it use actually like it's separate things and give skills to those.  
Uh.  
Tools actually to use actually tools, not actual.  
Multi agent in land graph it actually using a multi agent.  
A section called Uh Workflows and Agents Uh.

__  
Sameer Basil   __29:10  
Uditha, I didn't really sorry to interrupt. I didn't really understand the in line chain the IT being exposed as tools. Could you explain that a little bit more?

__  
Uditha Bandara   __29:15  
Yeah.  
Yeah, I would.  
I will show some demo example then you can understand.  
Yeah you can see this is the that sub agent implementation. It it create a main agent using create agent in this library and.  
In a sub agent it created some research sub agent but it define as a tool. Can you see it define as a tool and.

__  
Sameer Basil   __30:06  
OK, so it's just a separate call, right?

__  
Uditha Bandara   __30:08  
Yeah separate code but it define as a tool not actually a agent. Then there is no any multi agent. It is in the multi agent section but it not actually using multi agent. It creates some tool and.  
Use that in main agent actually. Yeah, in the in the skills also it use the same things I will show.

__  
Sameer Basil   __30:25  
Yeah, all right.

__  
Uditha Bandara   __30:33  
Uh.  
Like uh.  
Load skills. Can you see in tools it load skill but skill also define as a tool actually. Actually there there's no any multi agent A to A communication in there. It define as a tool and use it.  
As separately separated responsible manner. Hope I understand, yeah.  
OK.

__  
Sameer Basil   __31:06  
Thank you, Editha.

__  
Uditha Bandara   __31:08  
Weather.  
Uh.  
And also we can use hosted agent also with this like if you host any agent in Asia Foundry.  
I couldn't prepare a demo but I will I can I think I can show using our language of documentations how we can connect foundry hosted agents. Also I think that Amazon Bedrock or other platform also we can.  
Connect those with the length length chain. Um.  
In Foundry we can create agent here, we can click on new agent and we can give a set of instruction and rule set here and we can give knowledge.  
This also this is actually a old foundry interface. In new foundry we can connect MCP servers also, but I'm not familiar with that new foundry where we are using.  
That old phone interface and because we are not using advanced stuff, we are we are using this for our 10 relevancy agent purposes.  
We give, we give some instruction set in there and also in knowledge base.  
And we can access those hosted agent also using length chain. That mean we don't need to create agent. I think we need to create agent but I will show some example then we can connect.  
That found the agent as a sub agent that mean as a tool, yeah.  
Yeah, we need to install this library 1st and sorry I don't have demo for this. I didn't have more time to prepare.  
And uh.  
Using those endpoints, we can give our agent ID and connect with the using Microsoft Intra ID actually and also we can connect that.  
We can host models also in Foundry like we already hosted model in Foundry and we are using those this model in that our agent.  
We can connect this model also from that length chain.  
I think it's so.  
This using Mr. model not uh.  
I think you can go through more about this using a bank Chain documentation. It has a very properly explain everything here.  
Because this is some basic agent concept, I didn't plan to go through deep concept in here.  
And I will go to my next slide.  
I will show here some advanced concept in lunch and also we can use human in the loop and and long term memory and also deterministic workflow and.  
Uh.  
Some more concept I will show.  
And also we can give gala.  
Sorry guys.  
That was some connection issue. Uh.  
I prepare some sample agent that used a length chain and create some of a real world implementation. Yeah, actually this is actually white white coding stuff according to my idea.  
Yeah, I will show the architecture and how it's working. Actually it's a vulnerability monitoring system that using, you know, some CV vulnerables some of have.  
Heard that we get a latest that CV vulnerables and analyze those and using a agent system and we can send a notification to teams also.  
Uh, this is the architecture of uh this uh agent system.  
Yeah, there are some several tools using here. I in here I use. I think you remember in explanation that multi agent concept there there was some.  
Skills thing, yeah. In skills we can define their roles and use tools, assign tools to them and working as a sub agent actually.  
I used several skills like team notify agent, risk analyze agent and CV vulnerable agent tools. Agent mean actual tools.  
Um.  
Yeah, it used those three skills CV fetching skill, this analyzer skill and notify skill and we are using a a free open source, not open source. I think it has a.  
Paid version also NAD API and fetch latest vulnerable information and and we using SQLite database also.  
To identify what are the already sent vulnerables to teams.  
Yeah.  
Are you sure how it's working?  
Actually I'm using this CLI interface. I didn't developed front end for this. We are using CLI and and do some things using CLI. I can say get latest vulnerables.  
co-agent, then need to process and get latest vulnerables using VulnerableDB.  
Yeah, you can see uh fetch uh, I think I in uh.  
System prompt I configured. I think I gave from test critical right it.  
Fetch only critical vulnerabilities in last seven days. You can see some critical vulnerabilities exposed in this week in here.  
I will uh.  
Venables get in seven days and send it to teams. I can send it to teams also.  
Yeah.  
This is the I use some test channel. We can see the those critical security alert in team.  
Yeah, actually I created some scheduler also that can run background and check every 30 minutes. What are the new available?  
Uh CV uh CV vulnerables and uh post into our teams uh channel. I will show how it's working.  
It is one day. I think no critical vulnerables. We can customize it.  
Yeah, so some TV also.  
I will change uh date this very uh that argument to uh two days.  
I think some show India.  
Oh.  
So yes, seems some issue that in schedule, but you can see it's saying notification to teams.  
Like we can run it, run it always and it check every 30 minutes if there are any.  
Vulnerable. Actually I define a text stack that we can fetch only some domain because I focus on this to our 9 NX.  
Uh.  
Therefore it's not fetching all uh security number numbers that are not relevant.  
Teams settings.  
I define as a text stack here that filter out only those related vulnerables.  
Sorry, I think uh.  
What may I ask?

__  
Poornima Kahatapitiya   __46:23  
Uh Udit like I saw when you were demonstrating this architecture, it showed us a sub base and skill. Did you use the skills concept or a sub base and concepting?

__  
Uditha Bandara   __46:34  
Yeah, it's still, it's still constant, actually, yeah.

__  
Poornima Kahatapitiya   __46:38  
So you are loading a specific instruction and a prompt at runtime based on the OK.

__  
Uditha Bandara   __46:41  
Yeah, yeah.  
Yeah, yeah, actually, yeah.  
Uh.  
If anyone have other questions, actually I finish my demo and presentation. Actually if you have any question you can ask now.

__  
Poornima Kahatapitiya   __47:29  
Do we have time or are we out of time?  
I think it is out here.

__  
Claudia Dias   __47:39  
We have time till 11:30.  
30.

__  
Poornima Kahatapitiya   __47:43  
OK, so I'll just add some. So this is about some foundations on Langin and Langraph that can use probably. So basically the difference between it is Langin. When it when they introduced Langin, it was mainly Python based. That's why using most of the functions within Python.  
So they they what they did was they had they introduced certain like like we have in certain functions. So what you can do is from line chain library you can invoke those function. But after that they did a update with something called runnables and.  
LCL language. So what runnable means? It's the same same thing as a function. It's a simple execution block, so it's a unique execution. So for an example, let's say you want to invoke a LLM call. That's a unique invocation.  
So that is and that is called a runnable. Then if you want to load memory, that is a simple another execution block. So that's also runnable. And then what they do is using LCL, that is the land chain expression language, they map these.  
Different runnables they they were they. What happens is you create a chain but that's why it's called Lang chain. So chain is like you map each of these runnables together to get a final output. So essentially so I think Sameer asked this question what the difference between.  
Tool call why you can't call it a multi agent system in Langen. So any Langraff you can call. The reason is Langen you have one single agent that uses a react pattern that is you first but.  
That is the reason and act where you first think. Then you plan an action, you execute it, you observe it and finally give a response. So there's a 11 major and then when you have so you can have tools. When you have tools in tools you can have LLM calls also added into.  
Tool which will act as a sub agent, but in the end all of them will talk to that main primary agent. So your final answer would come from your primary agent. So the difference between a tool call and a multi agent system is in a multi agent system. Each individual agent has the ability to give an output.  
Output response. But when we talk with language and you can't give an each individual agent can't give an output response. What you can do is you can invoke that tool call, get the response to your agent LLM and through your LLM only your final response would go up.  
So to avoid that what they brought was land graph. So what happens in land graph is through land chain you can build these individual agents and then it has a concept of like what it does is it build builds out a graph. So you have a node, you have edges and.  
If something called the state memory state. So what happens is an adjust the connection between each of these individual agents. So you can have conditionally conditional routing to go talk to each of these.  
What do you call the?  
Edges and then throughout each edge you have something called a global data object, a state object. So that state object is being passed. So in this state object the previous nodes execution results plus other stuff that you want can be inputted. So there only you can input stuff like.  
If you want human in the loop, then if you want to like you can have like cycles like saying this graph cycle needs to execute three times. So you can have all of those different states and patterns that you want in the data object that you introduce.  
Then also you can have subgraphs. So let's say on a node, node can be connected to a subgraph. So which can be with a conditional logic that you execute the subgraph and get a response and go and then same with human in the loop. Yeah that state you can define human in the loop needed and if we if it becomes true like let's say you get the.  
So at the good thing is at every node you can send a response back to the user. So let's say the user says you need some sort of approval or something you can execute it. Then they also brought a new thing called Lang Smith. So what happens is at every agent.  
Execution call. You can do a callback to Langsmith to send all of the responses that is that is used for mainly monitoring and observability. So you can send the prompt to the current model configuration along with the responses and then they have another thing called Langserve. What happens with Langserve is you can.  
Once you define like a land chain or a land graph, you can simply host it as a rest endpoint. So you can either do it your on your own where you can define like a Python past APN point or like something like that and.  
Or you can use langserve where langserve hosts your lang langraph or lang chain as a restrained point that you can call. So that those are the main concepts there. And then they brought this with this clouds cloud introducing skills. They brought a new thing called cloud skills. So lang scene skills. So what happens there is the difference is.  
I think like Uditha demonstrated before instead of so in a multi agent system what happens is you have to like you have to define a separate prompter module, a separate the whole separate LLM call goes in an.  
Agent but to simplify what happens is you define like a prompt in an instruction skill. So based on the user's request what happens is you have one model that model what it will do is it has a skill repository like a dictionary.  
Then it'll look based on the user's request. For an example, now I think there's a risk skill, right? You have to do that risk identifying. Yeah, So what happens is the risk analyzer, what if you context is on analysis of risk at that time it's a dynamic.  
The agent could know to load that skill as an instruction and then execute that instruction. So that is the difference of skill. So yeah, I just wanted to give that high level foundation right so that we know.  
Why we need to use names in this?

__  
Uditha Bandara   __54:32  
Thank you.  
There any other questions or?

__  
Claudia Dias   __54:56  
If there is no questions, we can wrap up.  
The call, right?

__  
Uditha Bandara   __55:04  
Thank you. Uh, I think.

__  
   __55:05  
Excellent.

__  
Uditha Bandara   __55:08  
Varunika, I have a question.

__  
Vieronicka Kanesamoorthy   __55:13  
No, no, sorry, that was a mistake.

__  
Uditha Bandara   __55:16  
Oh, then we can write up. Thank you all.

__  
Claudia Dias   __55:20  
All right. Thanks, Uditha.

__  
Dulan Withanage   __55:22  
Thank you. Bye.

__  
Uditha Bandara   __55:22  
Thank you. Bye bye.

__  
Diyanada Gunawardena   __55:22  
That's what they did. Thank you what they did.

__  
Sameer Basil   __55:23  
Thank you.

__  
Claudia Dias __stopped transcription

---
