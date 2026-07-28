# 19 - Platform 3 - Knowledge

> Consolidated training documentation generated from the `Trainings/19 - Platform 3 - Knowledge` folder.

## Source Files

- Article - Platform 3 - Knowledge.docx
- Training Content Used.pdf
- Transcript.docx

---

## Article - Platform 3 - Knowledge

# Agent Knowledge: Bridging the Gap Between AI Intelligence and Business Context
Large Language Models (LLMs) are remarkably capable, but they share a common limitation: they do not inherently understand the unique processes, policies, products, and business rules that define an organization. To deliver meaningful business outcomes, AI agents require access to domain-specific knowledge that extends beyond their pre-trained capabilities.

Within the XiansAI platform, this challenge is addressed through __Agent Knowledge__—a structured mechanism for equipping agents with business-specific information and instructions that guide their behavior in real-world scenarios.

## Why Agent Knowledge Matters
AI agents are ultimately designed to execute business-oriented workflows. While foundation models provide reasoning capabilities, business logic, organizational policies, product information, and workflow guidance must be supplied separately.

Agent Knowledge serves as the bridge between general AI intelligence and organization-specific requirements. It enables agents to access:

- System instructions and behavioral guidelines
- Product catalogs and business data
- Company policies and governance rules
- User preferences and personalization settings
- Workflow-specific instructions
- Runtime configuration data

By externalizing this information from the model itself, organizations can evolve business logic without retraining or redeploying AI models.

## A Private Knowledge Base for Every Agent
Each agent maintains its own isolated knowledge store. This ensures that knowledge remains securely separated between agents and tenants.

The platform follows an agent-centric design where:

- Agent A cannot access Agent B’s knowledge
- Identical knowledge names across agents do not conflict
- Multi-tenant isolation is built into the architecture
- Compliance and governance requirements can be supported more effectively

This isolation enables organizations to deploy multiple specialized agents while maintaining clear boundaries between their respective knowledge domains.

## Flexible Knowledge Formats
Business knowledge can exist in many forms. To accommodate different use cases, the platform supports three primary knowledge types:

### Text

Plain content such as FAQs, notes, and raw information.

### Markdown

Formatted documentation that can be version-controlled alongside application code.

### JSON

Structured data suitable for configurations, catalogs, and nested business objects.

This flexibility allows teams to represent both human-readable instructions and machine-friendly structured information within the same knowledge framework.

## Knowledge as Code
A key design principle is that knowledge evolves together with the application.

Knowledge files can be embedded within the project and uploaded during agent registration. This approach enables teams to:

- Version-control knowledge assets
- Track changes through standard development processes
- Maintain consistency across environments
- Eliminate the need for a separate content management system

As a result, business rules and agent behavior become part of the overall software lifecycle.

## Runtime Retrieval and Usage
Agents retrieve knowledge dynamically at runtime through Retrieval-Augmented Generation (RAG).

Developers can either:

- Retrieve a specific knowledge item by name
- List all available knowledge entries

Knowledge is stored using key-value semantics, where each knowledge item is assigned a unique name. Retrieval occurs using that exact key, enabling predictable and controlled access to business information.

This approach allows agents to inject relevant business context precisely when needed rather than embedding it directly into prompts or code.

## Progressive Fallback Strategy
One of the platform’s most powerful capabilities is its three-level knowledge hierarchy.

When knowledge is requested, the platform automatically follows a progressive fallback chain:

### Instance Scope

The most specific level, allowing overrides for a particular agent instance or activation.

### Tenant Scope

Organization-level customizations that apply across a tenant.

### System Scope

Platform-level defaults that provide a baseline configuration.

If knowledge is not found at the instance level, the platform automatically falls back to tenant-level knowledge and then to system-level knowledge.

This hierarchy provides a practical balance between standardization and customization. Organizations can define global defaults while allowing tenants and individual agent instances to tailor behavior to their specific needs.

## Performance and Scalability
To support high-frequency agent interactions, knowledge retrieval is optimized through built-in caching.

Key performance characteristics include:

- Automatic caching of knowledge reads
- A default cache time-to-live (TTL) of 10 minutes
- Cache invalidation on updates
- Reduced latency for repeated access patterns

These optimizations allow agents to retrieve business context efficiently without introducing unnecessary infrastructure complexity.

## Common Business Applications

Agent Knowledge can support a wide range of enterprise scenarios, including:

### System Prompt Management

Managing and updating agent instructions without modifying application code.

### Product Catalog Access

Providing agents with current product, pricing, inventory, or feature information.

### Runtime Configuration

Managing feature flags, thresholds, and operational settings dynamically.

### Workflow-Integrated Retrieval

Switching knowledge contexts automatically as agents progress through multi-step business workflows.

## Conclusion
The true value of enterprise AI emerges when intelligent models are combined with a business-specific context. Agent Knowledge provides the mechanism for achieving this by giving agents structured access to information, rules, and instructions that drive organizational processes.

Through support for multiple data formats, isolated knowledge stores, runtime retrieval, hierarchical fallback, and built-in performance optimizations, Agent Knowledge enables organizations to transform general-purpose AI into agents that understand and operate within their unique business environments.

In essence, Agent Knowledge closes the gap between what an AI model knows and what a business needs it to know.

---

## Training Content Used

Agent Knowledge
Powering agents with business-specific information via RAG
XiansAI Platform
"LLMs are smart, but they don't know your business."
xiansaiplatform.github.io/XiansAi.Docs

-- 1 of 8 --

02 / 08	
OVERVIEW
What is Agent Knowledge?
Each agent maintains its own private key-value store of business-specific data, retrieved at runtime through Retrieval-Augmented Generation
(RAG).
񐀀񐀀
System Instructions
Customized prompts and behavior rules
񐀀񐀀
Product Catalogs
Business data injected at runtime without retraining
񐀀񐀀
Company Policies
Governance rules and operational guidelines
⚙
User Preferences
Personalized settings per user or tenant
񐀀񐀀
Workflow Instructions
Step-by-step task guidance for each agent role
񐀀񐀀
Agent Isolation
Agent A cannot access Agent B's knowledge

-- 2 of 8 --

03 / 08	
DATA FORMATS
Supported Knowledge Types
񐀀񐀀
Text
Plain content — FAQs, notes, raw data strings
񐀀񐀀
Markdown
Formatted docs kept version-controlled
alongside code
{ }
JSON
Structured data — configs, catalogs, nested
objects
Version-controlled by design
Files are embedded in your project and uploaded during agent registration, so knowledge evolves with your codebase — no separate CMS required.

-- 3 of 8 --

04 / 08	
IMPLEMENTATION
Uploading Knowledge
Call UploadEmbeddedResourceAsync during agent initialization to push knowledge from embedded project files.
// Upload knowledge during agent registration
await knowledgeService.UploadEmbeddedResourceAsync(
"system-instructions",
"Prompts/system-prompt.md",
KnowledgeType.Markdown
);
await knowledgeService.UploadEmbeddedResourceAsync(
"product-catalog",
"Data/catalog.json",
KnowledgeType.Json
);
Version-controlled 	Agent-scoped 	Runs on init

-- 4 of 8 --

05 / 08	
RETRIEVAL
Reading Knowledge at Runtime
Get a specific item
var item = await knowledge
.GetAsync("system-instructions");
// item.Name → "system-instructions"
// item.Type → Markdown
// item.Value → "You are a helpful..."
List all knowledge
var all = await knowledge
.ListAsync();
foreach (var entry in all)
{
Console.WriteLine(entry.Name);
}
✓ Returns name, type, and value for each knowledge entry

-- 5 of 8 --

06 / 08	
FALLBACK STRATEGY
Progressive Knowledge Retrieval
When knowledge is requested, the platform walks a three-level fallback chain and returns the first match found — enabling sensible defaults with
per-tenant or per-run overrides.
1 Instance-Scoped
Specific to this agent run — highest priority, most specific override
↓ fallback if not found
2 Tenant-Scoped
Tenant-level customization — overrides system defaults for an entire organization
↓ fallback if not found
3 System-Scoped
Platform-level template defaults — baseline that always exists

-- 6 of 8 --

07 / 08	
NON-FUNCTIONAL FEATURES
Performance & Security
⚡ Performance
✓ Knowledge reads are cached automatically with a default 10-minute
TTL
🔒 Security
✓ Each agent has a completely isolated knowledge base

-- 7 of 8 --

08 / 08	
WRAP-UP
Common Use Cases
񐀀񐀀
System Prompt Management
Store and retrieve per-agent LLM system instructions — swap behavior without redeploying code
񐀀񐀀
Product Catalog Access
Inject current pricing, inventory, or feature data into agent context at query time
⚙ Runtime Configuration
Manage feature flags, thresholds, and toggles without environment variables or config files
񐀀񐀀
Workflow-Integrated Retrieval
Automatically switch knowledge context as agents move through multi-step workflows
Key Takeaway
XiansAI Knowledge bridges the gap between general LLM intelligence and your specific business data — with isolation, caching, and progressive fallback built
in.

-- 8 of 8 --

---

## Transcript

__Agentri Training (Physical session)-20260619\_093218-Meeting Recording__

June 19, 2026, 4:02AM

20m 2s

__  
Claudia Dias __started transcription

__  
Diyanada Gunawardena   __0:05  
I.  
Okay.  
Alright.  
Yeah, I hope everyone can see my screen.

__  
Yousuf Mohammed   __0:26  
Yep.

__  
Diyanada Gunawardena   __0:27  
Yeah, OK, so today topic is very interesting and very short, as well as we all know. So, today we are we had to talk about the knowledges, so.\..  
Um.\..  
So, we all know agent agents are bound with the business specific flow. So, so agent, so how do we convert the agentic behaviour to gain that business oriented or business logic oriented?  
We.  
So, in the CNC platform, the knowledge is the key for that. So, basically, the instructions, logics, and master data are kept in this knowledge, so.\..  
Let's dive in deep.  
what are the knowledges and how to use the knowledges. So first of all, before we going down, we have to figure it out what is the agent knowledge. So basically, agent knowledge.  
contain like system, as I mentioned, system instruction, product catalogs, company policies, or user preferences, basically workflow instructions, agents isolations, and also we have like prompts, likewise we are able to store.  
any of any of any kind of these documents inside the knowledge. So, basically, there is a three types three types of knowledge as supports on the axioms.  
Platform text markdown and Jason's so.  
Text mean the basic text and the markdown support the markdown formats and the JSON we know support the structural data.  
Templates, yeah. So, as we know, we are able to upload once it's started, once the excends, like once our agent started, we are able to upload our.  
knowledges and use those knowledges. So basically that how it was while also we are able to edit.  
We are able to edit the knowledges as well inside this here.  
Inside the knowledge base.  
We are able to edit these things. So basically this is a JSON knowledge that we have uploaded and we are able to upload the system like markdown markdown.  
Knowledge, Jayasiriwardena.  
So.  
And also.  
Yeah, so basically, that's the UI, the old UI also we have.  
Yeah, all the UI also we have the same functionality in the old UI, we are able to create knowledge you are using using using the UI, but not.  
In the studio.  
In here, we are able to create the markdown for a text or a JSON.  
And we are able to give the agent, we are able to select the agent, and there's activation name. We all know what the activation names that one agent does have can could have multiple multiple activations, so.\..  
We are able to.  
Create the knowledge.  
To particular particular activation aspect, so yeah, basically knowledge is something that we have to store, so it's a information that to use, yeah.

__  
Yousuf Mohammed   __5:38  
The end of.\..  
One question, so I think from the UI, this rules and schedules and system prompt. So are they like the names that you would use to upload or those like predefined ones in the platform?

__  
Diyanada Gunawardena   __5:41  
Yeah.  
Okay.  
Yeah.  
Not predefined, not not predefined, we are we are used those name, we are the, yeah, the there is like the the agent will use that one we need to use a particular knowledge.

__  
Yousuf Mohammed   __6:00  
Okay.

__  
Diyanada Gunawardena   __6:13  
We we use by the name here, the in here the name is sorry in here the name is product catalog and the first one is system instruction, so that's the name that we have the the use of this use as a key value key value like.  
this like key value store like the every knowledge is stored by the key. Key is the main. So when we are uploading or creating knowledge we have to you have to define that key and once once we need to.

__  
Yousuf Mohammed   __6:49  
Oh.

__  
Diyanada Gunawardena   __6:54  
get that thing, we have to use the exact same name. So basically.\..  
That's how it's work.  
And yeah, this is still some examples we are we we are able to in here in here get a sync method required a string which is the name of the the knowledge. So basically the most common 2 method that we have to use is get.  
One knowledge and list down all knowledge, so, so the the the platform lib is since lib is support those two, yeah, so basically that's the that's how it's work.  
So, and the scopes, this, this is, this is, this is where the where the things get a little bit tricky, so knowledge, yeah, so basically in CNS platform there is a three three scopes: system scope, tenant scope, and instance scope or activation scope, right?  
So, so when when we are defining the knowledge knowledge in our agent, like I will show some example in here, in here we have in here we have when we are when we are developing an agent.  
We might, we we have to we have to make the knowledge in here, so once once when when this agent started this knowledge will upload, we have to set it in here as well.  
Give me one second.  
Okay.  
Yeah, yeah, we have to upload these knowledge rules using this method, so once we uploading a knowledge, it's stored under the system scope, right? So when it's when it's.\..  
onboarding the agent into the agent level, sorry, tenant level, the knowledges will copy, like create a new instant, like new knowledge.  
Inside their tenant level, so we are able to override those tenant level tenant level knowledge without affecting a system level knowledge, and as same as that.  
In the activation, we are we are able to we are able to we are able to we are able to alter override as well. I will I will go with the examples to understand easily.  
So, I am creating a.\..  
Using here, I am creating a.\..  
Test, and this is test one, two, three, and.\..  
Yeah, so.\..  
This is one, right?  
So, I, I, I created created new test one, uh, like it.  
So, this the explanation at hash, so I'm going to.\..  
Refresh this, sir.  
Yeah, here, here now it is in that this the the the test at this something is on organization level, so I am able to override this thing in activation level here, override here.  
Go save it.  
One, this is like.\..  
Move to.  
To a gentle level.  
In jet level.  
Sit.  
Yeah, now, now it's it's uh.\..  
When, when?  
So, this.\..  
Yeah, now it is organization level override move to agent, right? So now I am going to.\..  
Yeah, wait, wait, wait.  
I have to change it on agent level.  
Intuition.  
Some lines.  
Now it's on agent level.  
Right now, it's on agent level, so once I overboard another instance.  
I mean, now I'm going to vote in here.  
And take.  
Not this this agent, this agent is.  
I appear as you are, so I'm going to overboard another agent in here.  
Abdul, if I can go get that.  
So, inside this.\..  
It has knowledge, it has our test knowledge, but it's a.\..  
Oops, something went wrong. It's Suren.  
Yeah.  
Yes.  
Yeah, something happened. I'm not pretty sure, because according to the logic, the it it should they should not be in organization level, it should be in agent level, so somehow that is how how it's worked.  
So we have 3 scopes, instance scopes and tenant scopes and the system scope. The base one is system scope and it's a deviate from the tenant scope and the tenant scope deviate from instance scope, deviate from tenant scope. Yeah. So.  
And.  
Yeah, so those are the performance and security measures and common use, as I mentioned in the presentation, the common use is the system from, product catalogs, runtime configurations, master data, workflow integration.  
Likewise, yeah, so that's the basic idea of the knowledge since lib. So, yeah, do you have any questions to discuss more?

__  
Yousuf Mohammed   __14:56  
Is it like a purely read-only sort of thing? So can you also update them during a, let's say, a session? Because I was thinking if we can use that as like a more of like a memory across different transfer sessions.

__  
Diyanada Gunawardena   __15:03  
Yes, yes.  
Yes, we, yes, Yousuf, we are able to, we are able to update as well, but Yousuf, currently, as I know, we are not using knowledge as that, so basically, if we are, we are in a, we are.\..  
We are, we need to update, like we used to like update information and get back, we use documents instead of knowledge, so, so, yes, it has that functionality, but, but, but.\..  
Knowledge, I think more of more focus on the the like getting information part.

__  
Yousuf Mohammed   __16:03  
Okay, okay, thanks.

__  
Diyanada Gunawardena   __16:10  
Yeah, is there anything else?

__  
Claudia Dias   __16:22  
If you don't have any questions, we can wrap up the call.

__  
Yousuf Mohammed   __16:28  
Yes.  
Thank you, guys. Thank you, Diyanada.

__  
Claudia Dias   __16:31  
Okay, thank you. Thank you, Diyanada. Okay. Okay, bye.

__  
Diyanada Gunawardena   __16:32  
Thank you, thank you. Bye.

__  
Dulan Withanage   __16:33  
I.

__  
Jude Bandara   __16:33  
Thank you, Thilina.

__  
Dulan Withanage   __16:34  
Thank you.

__  
Povindu Samarasekara   __16:35  
Thank you, Leordeanu.

__  
Peshala Liyanage   __16:36  
Thank Yousuf.

__  
Claudia Dias __stopped transcription

---
