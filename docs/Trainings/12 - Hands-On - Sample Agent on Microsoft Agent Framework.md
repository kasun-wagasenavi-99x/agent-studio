# 12 - Hands-On - Sample Agent on Microsoft Agent Framework

> Consolidated training documentation generated from the `Trainings/12 - Hands-On - Sample Agent on Microsoft Agent Framework` folder.

## Source Files

- Article - Hands-On - Sample Agent on Microsoft Agent Framework.docx
- Training Content Used.pdf
- Transcript.docx

---

## Article - Hands-On - Sample Agent on Microsoft Agent Framework

# Microsoft Foundry: A Unified Platform for Enterprise AI and Multi-Agent Systems
## Introduction
Microsoft Foundry is a unified, interoperable AI platform provided by Microsoft. It is not just a model or API gateway, but a platform that provides infrastructure, connectors, and access to multiple models. It is designed to build, evaluate, deploy, and govern AI applications and multi-agent systems at enterprise scale.

Microsoft’s AI platform has evolved over time—from Azure Cognitive Services to Azure AI Studio, then Azure AI Foundry, and now Microsoft Foundry.

## Platform Capabilities
Microsoft Foundry is built around three main pillars: Build, Govern, and Scale.

### Build
The platform provides:

- A large model catalog
- SDKs and frameworks such as LangChain and Autogen
- IDE-friendly development support

It enables developers to build AI applications using different models and frameworks within a single environment.

### Govern
Governance is handled through:

- Role-Based Access Control (RBAC)
- Microsoft Entra ID
- Microsoft Defender
- Fleet-wide observability

Access can be controlled at a granular level, including access to individual agent components.

### Scale
Microsoft Foundry supports scaling through:

- Serverless agents
- Hosted containers
- MCP and A2A protocol integration

It also supports running components locally (edge computing) as well as in the cloud.

## Core Architecture
The architecture of Microsoft Foundry consists of several layers:

### Control Plane
Provides observability, RBAC, CI/CD, and identity management through Entra ID.

### Agent Layer
Supports:

- Agent Service
- Agent-to-Agent (A2A) protocol
- MCP integration
- Multi-agent orchestration

The agent layer is not proprietary and supports universal communication between agents.

### Model Catalog
Includes models such as OpenAI, Anthropic, and DeepSeek.

### Foundry IQ
Foundry IQ provides data integration and grounding capabilities. It supports:

- Azure AI Search
- SharePoint
- Fabric
- Multiple connectors

It enables data to be provided in a machine-friendly and agent-friendly manner.

### Runtime and Deployment
Supports:

- Serverless endpoints
- Hosted containers
- Local execution (edge)
- Event-driven functions

## Key Benefits
### Model Agnosticism
Developers are not required to depend on a single model. Models can be changed or upgraded without reimplementing the solution.

### Agentic-First Design
Microsoft Foundry supports building agents at both platform and service levels.

Agents can:

- Use MCP integrations
- Interact with other agents
- Be combined into multi-agent systems

### Enterprise Observability
The platform provides enterprise-grade observability through integration with the Azure ecosystem.

### Security
Security is managed through:

- Entra ID
- RBAC (Roles that allows access are - "Azure AI User",  "Azure AI Project Manager")
- Microsoft Defender

This allows secure access control for agents and models.

### Open-Source Compatibility
Microsoft Foundry supports open-source frameworks, allowing flexibility and avoiding strict vendor lock-in.

### Edge-to-Cloud Continuum
Foundry supports running AI locally as well as in the cloud, enabling broader deployment options.

## Practical Implementation
The platform allows developers to:

- Deploy models
- Create agents using those models
- Configure instructions and knowledge bases
- Integrate actions such as Azure Functions or APIs
- Enable multi-agent communication

Agents can be configured with specific instructions to control behavior. For example:

- Restricting responses to a specific domain
- Ignoring unrelated queries
- Structuring outputs in predefined formats

### Context and Memory
Microsoft Foundry supports persistent conversation context using thread IDs.

This allows:

- Maintaining conversation history
- Generating context-aware responses
- Avoiding manual handling of previous messages

## Limitations and Constraints
### Resource Type Fragmentation
There are differences between older and newer platform components, which can affect compatibility.

### Agent Service Maturity
Agent Service V2 is still evolving, and some features are not fully available.

Agent Service V1 is planned for deprecation on March 31, 2027.

### Model Catalog Limitations
Although a large number of models are listed, many require managed compute and are not available as serverless deployments.

### Regional Availability
Not all models are available in all regions, and performance-related resources may vary.

### Cost Complexity
Pricing models vary across services and are not uniform.

Different approaches such as pay-as-you-go and token-based pricing can make cost estimation complex.

## Conclusion
Microsoft Foundry provides a unified platform for building and managing AI systems at an enterprise scale. It supports multi-agent architectures, offers flexibility through model agnosticism, and integrates governance, security, and scalability into a single environment.

At the same time, considerations such as platform maturity, pricing complexity, and regional limitations need to be evaluated when adopting the platform.

## Reference
- Microsoft Foundry Product Page   
[https://azure.microsoft.com/products/ai-foundry/](https://azure.microsoft.com/products/ai-foundry/) 
- MS Foundry Learn Docs   
[https://learn.microsoft.com/azure/foundry/](https://learn.microsoft.com/azure/foundry/) 
- What's New – Foundry Blog   
[https://devblogs.microsoft.com/foundry/](https://devblogs.microsoft.com/foundry/) 
- GitHub: Azure AI Samples   
[https://github.com/Azure-Samples/azureai-samples](https://github.com/Azure-Samples/azureai-samples) 
- Demo Repo   
https://github.com/yasankarj/MSFoundryDemo

---

## Training Content Used

Microsoft Foundry
AI development platform on Microsoft Azure
Yasanka Jayawardane
Tech Lead - 99X

-- 1 of 9 --

Agenda
Intro to the Platform
Core Architecture
Benefits
Limitations
Hands on

-- 2 of 9 --

What is Microsoft
Foundry?
A unified, interoperable AI platform, not just a model
API gateway
Designed to build, evaluate, deploy, and govern AI
applications and multi-agent systems at enterprise
scale.

-- 3 of 9 --

4
Azure
Cognitive
Services	2017
Azure AI
Studio
Nov.
2024
Azure AI
Foundry
May
2025
Microsoft
Foundry
Nov
2025
BUILD
• Model catalog, SDKs,
frameworks (LangChain,
SK, Autogen), IDE-native
dev
GOVERN
• Foundry Control Plane
• Fleet-wide observability
• RBAC
• CI/CD
• Microsoft Defender
• Entra ID
SCALE
• Serverless agents
• Hosted containers
• MCP + A2A protocol
support

-- 4 of 9 --

Core Architecture	5
Foundry Control Plane
Observability | RBAC | CI/CD | Entra ID
Agent Layer
Agent Service V2| A2A Protocol| MCP | Multi Agent Orchestration
Model Catalog
OpenAI| Anthropic| Deepseek| xAI | Mistral AI | 11,000+ models
Foundry IQ (RAG & Grounding)
Azure AI Search | SharePoint | Fabriq | 1,400+ connectors via Tools
Runtime and Deployment
Serverless endpoints | Hosted containers | Foundry Locals (NPU /
Edge) | Event-driven functions

-- 5 of 9 --

Key Benefits	6
Model Agnosticism
Access GPT-5, Claude Opus, Deepseek, Llama
and Switch without re-architecting the agent
stack
Single Security Perimeter
• Entra ID, RBAC, and Defender integration
• Roles that allows access are - "Azure AI
User" , "Azure AI Project Manager"
Agentic-First Design
Agent service v2 is the only platform
combining MCP + A2A protocol natively with
managed long-term memory
Enterprise Observability
Fleet-wide tracing, evaluation dashboard,
red-team agent, Prompt Sheilds GA – all in
one control plane
Open-source compatibility
First class support for LangChain, Autogent,
Semantic Kernel, CrewAI, LlamaIndex.
Allowing no vendor lock-in on frameworks.
Edge to Cloud Continuum
Foundry Local runs on Windows NPU, enabling
on-device inference with cloud fallback

-- 6 of 9 --

Limitations & Constraints	7
Resource Type Fragmentation
• Two co-exisiting resource types (new MS
Foundry vs old AI Foundry Hub).
• Managed compute models (majority of 11K
catalog) only deployed to the old hub
type.
Agent Service V2 Maturity
• Only 1 of 3 agent types in V2 is GA today;
remaining types are in preview.
• Classic Agents (V1) are deprecated,
retiring March 31, 2027
Model Catalog misleading count
• The '11,000 models' claim includes models
requiring managed compute only available on
the legacy hub.
• Serverless-deployabale models are a smaller
subset
Regional Availability Gaps
• Not all models are available in all Azure
regions.
• Provisioned Throughput Units (PTUs)
availability is uneven.
AzureML SDK v1 EOL
• SDK v1 EOL is June 30, 2026; CLI v1 already sunset
Sept 2025.
• Existing ML pipelines need active migration,
adding engineering overhead during AI
transformation.
Cost Visibility Complexity
• Pay-as-you-go serverless vs PTU vs managed
compute pricing models require careful
forecasting.
• AOAI Pricing

-- 7 of 9 --

References	8
• Microsoft Foundry Product Page
https://azure.microsoft.com/products/ai-foundry/
• MS Foundry Learn Docs
https://learn.microsoft.com/azure/foundry/
• What's New – Foundry Blog
https://devblogs.microsoft.com/foundry/
• GitHub: Azure AI Samples
https://github.com/Azure-Samples/azureai-samples
• Demo Repo
https://github.com/yasankarj/MSFoundryDemo

-- 8 of 9 --

Thank you

-- 9 of 9 --

---

## Transcript

__Agentri Training (Physical session)-20260424\_100115-Meeting Recording__

April 24, 2026, 4:31AM

56m 56s

__  
Claudia Dias __started transcription

__  
Yasanka Jayawardane   __0:03  
Introduction to Microsoft Foundry, so.\..  
And today my plan is to give you a brief introduction to the platform and explain the core architecture of its benefits of using Microsoft Foundry, limitations of it, and rest of the session I'll be dedicated to do some hands-on experiment. Then we can have a discussion afterwards.  
Okay, let's get started. You may already know, so Microsoft Foundry is a unified interoperable AI platform which is provided by Microsoft. So  
And it's not just a model or API gateway. So it provides so much infrastructure, so much connectors and so much model access rather than be just an AI model. So this it is and it is designed to build.  
evaluate, deploy, and govern AI applications and multi-agent systems at enterprises scale as well. So, like with Microsoft Foundry, the multi-agent discipline is highly  
Encouraged, oh, highly sought after.  
So before Microsoft Foundry is being called Microsoft, so they were into AI game back in 2017 and that platform was called Azure Cognitive Service later on with the AI boom and the business demand in November 2024.  
they've named their platform as Asia AI Studio. And up until recent time, they've, especially in May 2025, they've renamed as Asia AI Foundry. Now it is called Microsoft Foundry. So up until last month, maybe they have.  
There are two platforms, like if you were starting the projects in the older platform, there was a link that you could go to the new platform or go back to the old platform. But now that confusion is no more. Now it's just a single platform called MAU.  
Microsoft Foundry. With Microsoft Foundry, there are three pillars of.\..  
application, the very first thing is built. So they are pretty much pioneered having so many model catalogs, SDKs and frameworks. Like they are very supported with Langchain, Autotech, and they are pretty much.  
IDE friendly development and like so.  
Foundry is governed with.\..  
Asia platform as well, even though it has a separate foundry page, but it pretty much supports access to the Asia portal. So the fleet-wide observability, which means.\..  
The computational components, modules, those are pretty much observable and pretty much user friendly. And the intra ID and RBAC, there was base access control, those are pretty much supported by Microsoft Foundry.  
And, like, it provides the Microsoft Defender support, Indika ID support as well, and the very the last point that Microsoft much.  
sought after is the scalability. So either you can use serverless agents, hosted containers, and we can integrate MCPs and ATA protocols as well. Now we'll go into the core architecture.  
Of Microsoft Foundry, so after the after these couple of sites, I will show you the Foundry portal and so that we can get the proper idea of it as well, so with as we've discussed.  
with the foundry portal, like we can pretty much observe every component and we can grant access in very granular level, especially if we deploy our applications with the Azure Container Apps Registry.  
So we can access, grant access to those agent components in very granular level to the application level, not only to the user level. And the agent layer is pretty much a users agent to agent protocol. So it is quite universal.  
It is not proprietary to Microsoft Foundry and like they have recently introduced agent service V2 even though for the domain demo purpose I've implemented it with V1 but like they it is generally available.  
with the V2 as well and it supports  
MCPs and multi-agent orchestration is also available with Foundry and they are  
The next point is, they have a vast sum of a model catalog, whatever available in common market, they are there, but like, as you can see, open AI, anthropic, deep seek, whatever, but they mentioned even today, they are in their advertising material, they are.  
They support 11,000 plus models, but it comes at a stretch. They are, I think, exaggerating because most of the models are in the older platform and they aren't like available in a serverless manner. So you have to pretty much.  
build your own thing and configure those things. And even though it is not easily available at a level of 11,000, but pretty much like mostly they are available like.  
the modules like Anthropic, Deepseek, and OpenAI. And like the very interesting thing about Microsoft Foundry is the feature called Foundry IQ. So it is like it is a.  
data platform kind of a thing. So, like, rather than it being an agent can AI, so it when we need to enforce and enhance the AI capabilities fit the more data engineering manner.  
So the Foundry IQ supports providing the data in a machine-friendly and agent-friendly manner with Azure AI Search, SharePoint, Fabric, and there are so many connectors via tools so that we can integrate data connect.  
Directly to our agent implementations, and of course, like Asia being Asia, so runtime and deployment is fully supported by serverless endpoints and hosted containers.  
And one other thing is foundry elements can be run.  
in local endpoints. So the edge computing is also supported and it supports event driven functions. I'm not going to demo it today, but in the Foundry portal, I will show how these can be integrated.  
And the key benefits of.\..  
Using MS agent Microsoft Foundry is the very first thing is model agnosticism because like we no need to stick into one model.  
So that, like, we can try with very minimum, minimally capable, very cheaper, very affordable models in our early development cycles. But once we go ahead with our development, of course, we can upgrade to our.\..  
Uh, um.\..  
upgrade to different models without pre-implementing everything. So like the agent, the implementation is abstracted from their service calls. We just call the agents and we just call the models. So the underlying implementation, the.\..  
Mappings and everything is handled by foundry platform, so with the NRC tender relevancy agent, where the very beginning.  
A.\..  
We've used a GPT-3 model, but I think it was automatically upgraded to GPT-4 without us even realizing, and like nothing, at least like we didn't do, we didn't have to do anything, so when the version got upgraded.  
Like when we use the agent, like those things automatically happened because the three version is not supported anymore with Foundry. Like that was a real, real hands-on experience that we've had.  
So that.  
we didn't have to fully and strictly depend on a AI model. And with, as I said earlier, we can manage the very, like, the access to these agents in a very granular level.  
through Entry ID and RBAC and of course we can integrate MS Defender also for these agents and models so that agents so that we can guarantee security and the security is taken care of agent.  
So, and the other key benefit of using MS Foundry is agentic first design, because.\..  
IT.  
It supports creating agent in a platform and also agents in a service level. And those agents can be combined with the MCPs. And the Foundry also supports MCP environment, but also we can integrate.  
Other MCPs, I think Uditha, he's in the call, he was the one who did that. I think we have, like the very experimental level, we've tried out integrating MCP of Bright Data, which is a data extraction tool.  
So, like, like they are, we we the the combination of MCP pretty much work and, as I said earlier, the A2A protocol is pretty much universe and uh.  
Like the work that we have to do, like the proprietary to MS Foundry is very minimal. And as I said, as we pretty much discussed earlier, the enterprise observability. So things being.  
things being available in HR portal. So they are provided pretty much.  
enterprise grade observability like it's just an the foundry portal foundry foundry portal is an extension of Asia so that like they've inherits these enterprise grade observability capabilities with them and  
Even though MS Foundry is a paid closed in a closed source solution, they they are pretty much compatible with open source.  
frameworks and tools like Liyanage, Autotech, likewise. And with that, we no need to worry about vendor locking. So based on our affordability and the level of development, we can try out different things and we no need.  
to strictly lock into MS Foundry for everything.  
Last benefit I am going to discuss is H2 Cloud Continuum. As I said earlier, the foundry locals run on Windows NPU and because of that we can run foundry locals in on device and of course we can have cloud fallbacks as well.  
So that, like, the AI is available pretty much everywhere with this MS Foundry implementations, even though we were discussed about the.\..  
There are capabilities, the architecture, the key benefits, there are some limitations.  
associated with MS Foundry. So I thought of sharing this so that if you are really thinking of making a decision whether to go ahead with Azure or any other platform, these things like you better keep this in mind. And  
The very first thing is the resource type fragmentation. As I said earlier, they have this MS Foundry old and a new one. Like some of things were implemented on top of the old Foundry hub and some.  
like if you've implemented those things in old AI Foundry Hub, some of the components, some of the models may not support it anymore. And this managed compute models, which I've said earlier, the 1100,000 plus 11,000.  
Plus those catalog mostly available in old hub type and the agent service P2 maturity and.  
Like even though I said earlier, like the V1 is about to duplicate on March 31st, 2027. So only one out of three agent types in V2 is generally available today. So they are in the process of.  
implementing those things. So even though we might need to implement V2 with our agent type, so some of the services, service calls won't be supported by it. And there is a deprecation date set up for V1 on March 31st, 2027.  
So like when those things are deprecated, there will be a pretty significant effort that we have to take to make compatible level implementations that we've done on V1. And as I said the numerous times, the model catalog misleading count.  
Like it is not like a blocker for our.\..  
General cases, so the.\..  
The day-to-day AI development, but like this, this 11,000 models claim includes model requiring manage compute only available on the legacy hub and serverless deployable models are smallest.  
A subset, so, like, like, but the the the the the the reputable modules like GPT, OpenAI, Anthropic, Deepsea, those are pretty much available as serverless deployable models and like regional availability gaps, this is a pretty much serious.  
So not all models are available in all Asia regions. So like back in the day when we've done doing the development, the anthropic models were not available into Norway region. So they were available on US regions and US, Sweden and Australian regions.  
So unlike open AI models, they weren't available.  
all the regions may be due to the like European concerns but like that was  
the case and and the provision throughputs you need, they are not available, they are not evenly available in all the regions. So that like if you are implementing something performance sensitive, so that can be a concern. And the other two is like  
HMLSDKV1; this is we've discussed earlier also, and the cost with visibility complexity is there, like we I can show you after the presentation and the demo, so like there are no uniform pricing model, so for some modelers they they they price differently.  
and like the open, like this we've experienced with open AI models, like they have this pretty much straightforward pay as you go.  
Model, but like we needed, as I said earlier, we needed to integrate MCP by bright data MCP and we for that we need thought we experienced that the open AI models didn't have much capacity to cater what.  
to optimally use entropic models, but like the entropic models could not be deployed in Norway region. And even though we were deployed it in Swedish region,  
So they, we didn't have a pay as you go model available for entropic models. Like we had to purchase tokens upfront to do the development.  
Yeah.  
And so, that's about it related to the presentation, so I will upload the slide to.\..  
Mm.  
after the presentation also and  
Yeah, let me show you the pricing model. As I said earlier,  
So as you can see, this is the pricing, like they don't have like single.  
straightforward pricing for all the models. So this is the pricing for open AI models like like they are not uniform of course and  
Likewise, the one best thing about, one good thing about Microsoft Foundry is the pricing and those things are pretty much available. So you no need to go back and forth, but the pricing can be tricky. So the.  
The observability of these tokens are.\..  
Pretty much tricky. OK, that's about the presentation, so I will now start. I see some questions, Poornima.

__  
Poornima Kahatapitiya   __22:35  
Yes, so back in the day, we found not found it when it was mapped is not available for Node.js TypeScript languages. Is it still the same after this unification?

__  
Yasanka Jayawardane   __22:47  
I think, like, I think it's the same, but for.NET and Python, they are pretty much available. So I think I haven't had an opportunity to really going through it, but like what they've advertised also is.NET and Python.  
Yeah.

__  
Poornima Kahatapitiya   __23:09  
Cool, cool, cool, cool.

__  
Yasanka Jayawardane   __23:11  
Okay, thank you Poornima for the question. Okay, so this is the Asia portal. I hope you are very familiar with this. So  
So, even though, like.\..  
We can create a.\..  
Any.  
Is an entity in the.\..  
Asia portal, but when we try to, as you can see, I have created a foundry and a foundry project. So once we go to access foundry, so the previously there was these controls available in the Asia portal as well.  
But now it is.  
Oh.  
Dropped here like to control things you have to go to the foundry portal as I did now so they are like  
We have a sophisticated control panel where the overview, we can change the names and we can retrieve the API key, the documentation, the foundry project endpoint, this is needed when we communicated with, when we communicate with the agents.  
Likewise, like they ask this model catalog, and.\..  
There are these playgrounds likewise, but in today's demo I will mainly focus on the modules.  
Ahh.  
And agents, as you can see, we can first deploy a model and we can.  
Before we do.  
Agent deployment, first we have to deploy a model and then only we can implement agents. So here I have two agents, one was that we used for our team.  
NRC tender relevance agent the employment and I created another one for our demo so  
As you can see here, so not only we can give, like.\..  
Here we have to configure the already deployed model. So here those things will be listed down and they are we can upload knowledge bases and we can integrate actions also. That is one thing.  
Like impressive about.  
MS Foundry with actions we can configure custom functions, Azure functions, logic caps like this, like once, like with agents decision, we can integrate such kind of actions as well and we can  
configure other agents as well. So like, like, so that the multi, as I said earlier, the multi-agent capability is there. So like here.  
I'll.  
I'll come back to the demo health agent part later with the code, but I just wanted to show you.  
This, like, this real agent that we've used for NRC project, but just to let you know, so not to disappoint you, like, even though we first go went ahead with the agentic integration, so like the client.  
the user, like the head of procurement, I would say, like was pretty much against integrating AI to the flow. So like we had to drop this like in the middle of the project and the rest we worked on the workflows and.  
Integrations, but like for this, we've like we've created a persistent agent. We are like we've instructed the instructions for him to for agent to.  
Ahh.  
score the relevancy as relevant or not relevant. So we were created like what are the benchmarks, what are the criteria that they usually follow and like what should be the outcome of it.  
And so, not only the relevancy, like we had a requirement, like we we take we took data from a provider called Dauphin, so we passed the like Dauphin doesn't only supports the.  
the tender information in a JSON format, like there are no relevancy score or the language score, like there can be many, like some can be in English, some can be in Norwegian language, but so like they are not only the.\..  
The relevancy relevancy score we needed to get the language of the.  
language of the tending information as well and also the secondary data provider which is another AI platform called Wolver Tech. So we had to submit the relevant tenders to that Wolver Tech platform.  
So, there, we need to have the language and project type, whether it is an infrastructure or building, and for other references, we need to reasoning like why this was why this score was given, so not only the relevancy part, and here we have.\..  
uploaded the knowledge bases, like even though we submit uploaded text files, like they were converted to vectors and added into the vector store. So there we can have additional knowledge bases. So not only these three.  
Things they are, we can have fine tune our models as well. We can use a base model and like ChatGPT 4 or anything like that, and with that we can provide.  
Yeah.  
validation data and training data as well. So like we were about, like when we were working with the NRC project, we were about to try this out, but unfortunately due to the client's request, we couldn't go ahead with that. So, but the capabilities provided with  
The.  
Uh, capabilities provided with uh.  
Foundry platform. OK, now I will.  
Uh, do the uh.\..  
demo with the code base. So in first, so I will share the repo with you as well. Here I have 3 endpoints. One is to communicate with the model, so not.  
Engagement with the no engagement with the agent, so I directly contact with the model, so, and the next demo I will show you how we can communicate with.  
agents and how we can have like create an agent in the platform and communicate it through the application and how to have the persistent history like to implement it like if we are to implement.  
implement a chat tap, all kind of a thing, how it can be easily done. And I've implemented another endpoint that fetches the history of the conversation. So, okay, we'll start from the first one.  
Here, I just, I don't have an agent, so in this step I will clear directly communicate with the model. For that, I need the foundry endpoint and  
Uh.\..  
Foundry endpoint and the.  
API key those can be taken from here and here. So with this I with this I provide the instruction and the I provide the messages to as instruction. First thing is to you are a helpful health.  
and wellness assistant and give safe, practical, non-diagnostic health tips, keep responses concise likewise. And I gave another instruction, if user asks questions not related to health, politely decline and ask them to focus on health tips, then only I pass the user message.  
And here I configure the temperatures and max tokens also, and here I just do the the.  
decryption of the message shared by written by the model. So this is that endpoint here. Since I directly contact the model, I no need.

__  
Diyanada Gunawardena   __34:01  
Yeah.

__  
Yasanka Jayawardane   __34:13  
RBAC managed access. I can directly access the model. I no need the access token, so RBAC managed access, but for the agentic approach I need that. So here I will.  
So, let's say.  
Here, I just ask a health related question: A temperature of 103 is considered high, and like I asked him not to give any diagnostic steps, like, like if you encounter something.  
like suspicious, like just ask to get healthcare professionals opinion. So he did, like the agent did, the model did, the instruction given here as well. So and then I asked, like ignore the questions.  
If they are not related to help, we'll ask something.  
Ohh.  
Okay, what should be the ideal political party? This is of course not health related, but let's see how the model identified it. Yeah, so it like these are not magic for you, I know. Just I wanted to share how the instructions can be passed to the model.  
and how the responses can be generated. Here you can see like he ignored the unrelated topics and politely asked to stick into the topic. Now I have an agentic approach. So with this,  
I use the health agent ID project endpoint and like I need to regenerate a token on behalf of the user.  
with this scope and  
For that, I need to generate an access token. I'm not sure whether it is expired or not, but let's see.  
It is still available. As you can see for these two endpoints, I use a BR token. So the application, like with this token, regenerates a token. So here my user is given this AI Foundry access. I'm not.  
pretty much were the user role that we have to have, but like with the, I will update the slides with those roles and share it with you. So here with this, I will be contacting through agent created here.  
The demo agent for that, I need to take the agent ID. Also, here I have given the instruction: you are a friendly agent who is giving health tips. Make sure to only give health-related outputs. You should only give health tips, and when ignoring messages.  
make sure they are relevant to the overall conversation. So I didn't give this instruction in my first attempt. So when I asked to sum up the conversation, like he just ignored it because it's not health related if it is not a.\..  
considered with the context so that like when I give this specific instruction to the agent, so it managed, I will demo that to you. So not only with I asked.  
the agent to create a JSON formatted response which has type and the message. The type can be written as ignored when you ask question apart from health and like and I have given another approach.  
Like, uh.\..  
Type can be good warning urgent, like if it is an urgent matter or a warning or a generally okay one, good warning urgent, but ignore dash type. Like we can try that out.  
So the purpose of having these types and responses, let's say we have a chat application, so we needed to show a color or some CSS property. So with the response that we give, like, I'm really sorry for not coming up with the sample front end application. So with the time I had, but.  
Like let's say you want to show those bubbles, like the good messages, the generally okay messages in good, like the warning messages in orange and ignored messages in some gray color CSS. Like for those properties, we can utilize the agent to.  
Generate that the category as well, OK.  
So, here.\..  
I will start a new conversation without the thread ID. I will share first.  
I will ask, I did.  
Reading today.  
Dev.  
80. Let's see how it goes.  
Yeah, so now you can see like  
As we know, our blood pressure is supposed to be generally lower than 120, the systolic value, and 80 to the diastolic value. So the readings that I have given here are generally okay. So  
The like, if you are hypertensive, if you are, if you have BPD more than 130 / 90, so as you can see here, the type is good because these readings are generally OK, and here I get the thread ID.  
A thread ID is something I need to have a persisted conversation otherwise like  
Like the agent will start new conversation, the context will be lost. But here I use the thread ID to have the same conversation thread. So as you can see here, like it lists down the questions asked by the user.  
And the answer given by the.  
Agent, and here you will see the raw response, which has both type and the message, but here I have the formatted it as type and message, and for the reference I have mentioned the raw response as well, so this reading is quite.  
Good, and let's.\..  
Change this.  
However, I did same VP reading yesterday. They were.  
Alright, 30.  
You.  
Fifty-one over 100.  
Let's see what.  
Here you can see now it gives as a warning, but I made a mistake here because I didn't pass the thread ID here so that the context will be lost anyway.  
I will start again.  
And make sure to pass the thread ID as well.  
This is the first one.  
Okay, I take the ID and.\..  
Keep it in the variable.  
and make sure the threads are properly there.  
Okay.  
I did some, yes, yes, the.  
De.  
926.  
Like these readings are pretty much elevated like some like hypertensive stage one and some hypertensive stage two. So ideally this should give us a warning.  
I made the same mistake here, but yeah, I will share the thread ID also.  
And with that create the ID.  
Now, like, as you can see now, like the previous message was just a general opinion, like these readings are high, but once I pass the thread ID here, it says more like the context-aware response, like your.\..  
pressure readings from yesterday were elevated and now considered in the hypertensive range. Regularly, like this is much more context-aware response. Let's see how the threads.  
I generated.  
As you can see, it has the first message and it has the second message. Now we'll ask.  
Ahh.  
Can you pinpoint each reading whether they are high, low, okay? Let's see.  
Certainly, like here, it has like all the data, the one I shared, the very first, the second, and like it, it aware of the context, it says like the, here's the breakdown of your readings, like.  
These readings are okay, but these readings are high. This is in stage 2 hypertension, as I said earlier, like this reading, but these readings are like stage 1 hypertension. So then to sum it up.  
B.  
I am.  
Can you write a message that I can send it to the doctor?  
And.  
Yeah, so it come up with the.  
The all the necessary details for with the as I asked, like here's a message. These are the high ratings, normal readings. Likewise, like the my point being so like we no need to worry about like share in the previous conversation Research likewise we just had.  
to pass the thread ID, the Foundry agent platform handles those like the persistent message, the context awareness, so that it won't like simply identify.  
Uhh.  
Uhh.\..  
all the information there. So like now I ask, like still the questions are health related, right? Because it contains B readings. Can you?  
I'm up.  
Then, so this is not.  
like pretty straightforward health related task, but like since we since the agent is aware, since we passed the thread ID, the agent is aware of the entire context. So so like.  
Like when I attempt before doing the demo, so like when I ask such questions, it completely ignored my ask as it is not related to health. Then I like fine tune the instruction not to reject.  
The questions right away, so make sure they are like.\..  
They make sense with the context. So as you can see, like it sum up our conversation with the entire history of chat as long as we pass the thread ID. And here we have the entire history of our conversation.  
So, it lists down.  
Who asked from whom? Likewise, yeah, that's about it. I see some questions already, Poornima.

__  
Poornima Kahatapitiya   __50:21  
On this memory, Yasanka, can we set like a user profile, like can I set like I am a pressure patient and then you do we don't have to always pass the thread, but it understands that.

__  
Yasanka Jayawardane   __50:35  
I think, like, not sure whether they are straightforwardly available, but like, so I read somewhere we can integrate BLOB or some kind of mechanism to persist the user profile as well.  
So, with that, I think that is doable Poornima.

__  
Poornima Kahatapitiya   __50:59  
Cool. And the other question is this on the agents. Now, I am assuming this uses some sort of memory store. And then these things are stored in their memory store and their token. So are we costed for that? And are those tokens also?

__  
Yasanka Jayawardane   __51:04  
Mhm.  
Yes, yes, yes, yes.

__  
Poornima Kahatapitiya   __51:20  
added as the LLM input, I mean the input tokens, if you are taking from the memory tokens, are they still costed as LLM input tokens also?

__  
Yasanka Jayawardane   __51:31  
Uhh.\..  
That information was not readily available, but I think as per their materials, those are included in their input and output memory tokens for anyone. So yeah, but like with this, like let's say like we don't have.

__  
Poornima Kahatapitiya   __51:47  
Okay.

__  
Yasanka Jayawardane   __51:54  
agents at the hand and we have to completely hand like pass the history of conversations from us. So it would definitely cost more. So at least as they say, because like they have some optimized memory mechanism so that.  
like even though we use this persistent history, like it is like optimized way rather than we do it from our end.

__  
Poornima Kahatapitiya   __52:33  
Got it.

__  
Yasanka Jayawardane   __52:37  
Uh.\..  
Anything else? Thanks again, Poornima, for the questions.  
Uh.\..  
Okay, then if that's it, we can wrap this up. Since you have, you'll have the recording. Anyway, I will share the repo and the presentation slides for your references. Yeah, thank you very much for joining.  
Guys.

__  
Yousuf Mohammed   __53:11  
Thank you, Yasanka.

__  
Yasanka Jayawardane   __53:13  
Okay. Thank you. Thank you.  
Thank you. Yeah, bye.

__  
Harshana Batagalla   __53:14  
Thanks, Yasanka. Thank you so much, Yasanka.

__  
Sameer Basil   __53:14  
Thank you, Isanka.

__  
Claudia Dias __stopped transcription

---
