# 15 - Single Agent System with Hierarchical Skills

> Consolidated training documentation generated from the `Trainings/15 - Single Agent System with Hierarchical Skills` folder.

## Source Files

- Article -  Single Agent System with Hierarchical Skills.docx
- Training Content Used.pdf
- Transcript.docx

---

## Article -  Single Agent System with Hierarchical Skills

# When Single-Agent Systems Can Replace Multi-Agent Architectures - and When They Cannot
As AI systems become more advanced, multi-agent architectures have emerged as a popular way to solve complex problems. In these systems, multiple specialized agents collaborate through structured communication, with each agent handling a specific responsibility. While powerful, this approach introduces growing concerns around cost, latency, synchronization, and routing complexity.

A recent internal training session and supporting research explored an alternative approach: replacing multi-agent coordination with a single agent supported by an internal skill library. The findings revealed that, in many scenarios, a single-agent system with hierarchical skill routing can achieve comparable performance while significantly reducing operational overhead.

## The Strengths - and Hidden Costs - of Multi-Agent Systems
Multi-agent systems (MAS) work by coordinating specialized agents through explicit communication protocols. A planner agent may pass work to a researcher, which then hands out tasks to analyzers, reviewers, or executors. This structure enables modular reasoning, parallel processing, and domain specialization.

However, the architecture introduces several hidden costs:

- High token consumption
- Synchronization delays
- Context fragmentation
- Information loss during handoffs
- Increased routing overhead as systems <a id="_Int_6fURlgd6"></a>scale

The training discussion highlighted that even simple user requests can bounce between multiple agents unnecessarily. A message may pass through two or three agents before returning a response, increasing both cost and latency. In larger systems, these coordination layers compound significantly.

Another practical challenge observed in production systems was routing confusion between semantically similar agents. Requests were sometimes directed to the wrong agent, not because the <a id="_Int_RaTYXTID"></a>agents lacked capability, but because the system struggled to determine which specialized agent should handle the task.

This led to an important realization:

Many multi-agent workflows may actually be routing problems rather than genuine specialization problems.

## The Rise of Single-Agent Systems with Skills
The proposed alternative is a Single-Agent with Skills (SAS) architecture. Instead of multiple agents communicating externally, one agent maintains an internal library of skills and dynamically selects the correct capability for each task.

The workflow is straightforward:

1. Receive the user request
2. Understand the intent
3. Select the most relevant skill
4. Execute the associated tool or backend action
5. Return the result

Each skill contains:

- A semantic description
- Execution conditions
- The backend tool required for execution

Rather than external coordination between agents, the system performs internal routing between skills.

In practice, this approach has delivered substantial improvements. The research and implementation experience both showed approximately:

- 50% reduction in token usage
- 50% improvement in latency
- Comparable reasoning accuracy to multi-agent systems

The main tradeoff was <a id="_Int_jzp1DvNv"></a>reduced modularity.

## The Scaling Problem
Despite the efficiency gains, single-agent systems are not infinitely scalable.

One of the most important findings from the research was that performance degradation does not happen gradually. Instead, systems experience a sudden “phase transition.” Performance remains stable until a critical threshold is reached, after which routing and reasoning quality sharply decline.

The research described three stages:

1. __Stable Phase__ — performance remains steady as skills increase
2. __Critical Threshold__ — skill selection accuracy peaks
3. __Failure Phase__ — routing and reasoning quality collapse

This behavior was compared to human cognitive limits. As knowledge grows, performance improves up to a point, after which overload and confusion begin to emerge.

Importantly, the primary issue was not simply the number of skills.

The real problem was __semantic confusability__.

## Semantic Confusion and “Competitor Skills”
Single-agent systems struggle when multiple skills appear semantically similar. The model may understand that a required capability exists but fails to select the correct skill.

Examples discussed included:

- Create Invoice Type A
- Create Invoice Type B
- Get User Info
- Get Person Info

While technically different, these skills appear highly similar from the model’s perspective. This creates “competitor skills” — multiple skills competing for selection because their descriptions overlap semantically.

When the wrong skill is selected:

- Incorrect outputs are generated
- Errors cascade through downstream reasoning
- Reliability drops significantly

The research found that increasing competitor skills dramatically reduces routing accuracy, especially in smaller or lower-context models.

To mitigate this issue, two practical strategies were proposed:

- Merge semantically similar skills into broader parent skills
- Redesign skill descriptions and titles to create clearer semantic separation

## Hierarchical Skill Routing
To address scaling limitations, the research proposed a hierarchical routing architecture.

Instead of presenting the model with one large flat skill library, skills are organized into clusters.

For example:

- CRM Skills
	- Sales Skills
	- Invoice Skills
	- Accounting Skills

The routing process becomes hierarchical:

1. Select the appropriate cluster
2. Select the specific skill within that cluster
3. Execute the task

This approach reduces semantic confusion by narrowing the selection space at each step. The research found that hierarchical organization:

- Improves scalability
- Delays the performance collapse point
- Improves routing accuracy for larger skill libraries

Interestingly, each skill cluster can effectively represent what was previously an individual sub-agent in a multi-agent architecture.

In many cases, this means multi-agent systems can be “compiled” into a single-agent structure with clustered skills while retaining much of the original specialization.

## Simpler Instructions Perform Just as Well
Another key finding involved instruction complexity.

The research showed that highly detailed instructions did not significantly improve task accuracy compared to concise instructions.

For example:

- A short instruction describing the task clearly
- A long 30–40-line instruction with detailed step-by-step constraints

Both produced similar performance outcomes.

The recommendation was to prefer concise instructions because they:

- Consume fewer tokens
- Reduce context pollution
- Maintain similar execution quality

## When to Use Single-Agent vs Multi-Agent Systems
The research ultimately suggested that <a id="_Int_BpCOl2tA"></a>neither architecture is universally superior. The choice depends on the nature of the workflow.

### Single-Agent Systems Work Best When:

- Skill count is moderate
- Coordination between roles is limited
- Cost and latency are critical constraints
- Tasks require fast execution
- Context retention is important

Typical examples include:

- Customer support chatbots
- Lightweight workflow assistants
- Systems with frequent but simple requests

### Multi-Agent Systems Work Best When:

- Expertise areas are highly distinct
- Strong role separation is necessary
- Collaboration and state sharing are complex
- Independent agent monitoring is required

Complex research pipelines or workflows requiring independent reasoning stages remain better suited to multi-agent architectures.

## Conclusion
The research challenges the assumption that more agents automatically produce better AI systems.

In many cases, the inefficiencies observed in multi-agent systems stem not from reasoning limitations, but from coordination overhead and routing complexity. By replacing external communication with internal skill routing, single-agent systems can achieve comparable reasoning performance while dramatically reducing token usage and latency.

However, scalability introduces new challenges. As skill libraries grow, semantic confusion becomes the dominant failure mode. Hierarchical skill routing offers a promising solution by organizing capabilities into structured clusters that improve routing accuracy and delay performance collapse.

---

## Training Content Used

When Single-Agent with Skills
Replace Multi-Agent Systems
— and When They Fail
Multi-Agent Systems (MAS) are powerful but costly. This research
asks: can a single agent with an internal skill library match MAS
performance — and where does that approach break down? A
cognitive-science lens on LLM architecture.
ARCHITECTURE RESEARCH LLM REASONING COGNITIVE SCIENCE

-- 1 of 13 --

The Multi-Agent Paradigm: Strengths and Costs
How MAS Works
A MAS coordinates specialized agents through explicit
communication protocols — e.g., Planner → Researcher
→ Analyzer → Reviewer → Executor.
Hidden Costs
Strong reasoning comes at a price. MAS cost grows with
message length, coordination rounds, and
synchronization overhead.
✓ Modular reasoning 	✓ Parallel processing 	✓ Specialized expertise
  High token consumption 	  Synchronization delays 	  Context fragmentation

-- 2 of 13 --

The Single-Agent with Skills Architecture
Replace external coordination with internal routing. A single LLM hosts a skill library and selects the right skill per
task — no inter-agent messaging required.
Receive Task
Ingest user request and
intent.
Skill Selection
Semantic matching to pick
best skill.
Skill Execution
Invoke tool or backend to
run skill.
Output
Return result and finalize
response.
Each skill encodes a semantic descriptor, execution policy, and backend tool — compiling specialized agent behaviors
into reusable internal capabilities.

-- 3 of 13 --

Compiling MAS into SAS: A
Fundamental Reframe
Before: Multi-Agent
Multiple agents + explicit communication protocols +
coordination overhead
After: Single-Agent + Skills
One agent + skill library + internal routing mechanism
Key insight: Many multi-agent workflows may represent
routing problems rather than genuine specialization
problems — suggesting SAS is a more natural fit than
previously assumed.

-- 4 of 13 --

Experimental Findings: Performance vs. Efficiency
Single-Agent with Skills
↓ Token usage
Significant reduction
vs. MAS
↓ Latency
Faster end-to-end
execution
≈ Accuracy
Competitive reasoning on benchmarks
Multi-Agent Systems
↑ Modularity
Clearer separation of
concerns
↑ Overhead
Higher cost per
coordination round
≈ Accuracy
Comparable reasoning quality
Critical observation: SAS can replace MAS effectively up to a certain complexity threshold. Efficiency
gains do not imply unlimited scalability.

-- 5 of 13 --

The Scaling Problem: A Phase
Transition
As skill libraries grow, performance does not degrade gradually.
Researchers observed a sudden, sharp collapse — resembling a
phase transition, analogous to cognitive capacity limits in humans.
1 Stable Phase
Performance holds steady as skills increase
2 Critical Threshold
Skill selection accuracy peaks, then breaks
3 Failure Phase
Sharp decline in routing and reasoning quality

-- 6 of 13 --

Why Single-Agent Systems Fail
Semantic Confusability
The primary failure mode is not library
size alone — it is semantic similarity
between skills. When skill
boundaries blur, the selector routes to
the wrong skill even when the correct
one exists.
Blurred boundaries
Overlapping coding/debugging
tools become indistinguishable
Wrong routing
Incorrect skill chosen despite
capability being present
Cascading errors
Downstream reasoning fails from a
misrouted first step

-- 7 of 13 --

Proposed Solution: Hierarchical Skill Routing
Inspired by human cognitive organization, skills are grouped into clusters before selection — reducing semantic
confusion at scale.
Specific Skill
Fine-grained selected
capability for execution
Skill Cluster
Category-level grouping to
reduce confusion
Task Input
Initial user request or
instruction
This three-level hierarchy narrows the selection space at each step, improving accuracy as libraries grow.
Reduced confusion
Cluster-level selection narrows
the semantic search space
Better scalability
Hierarchical structure delays the
phase transition point
Improved accuracy
Initial experiments confirm gains
with large skill libraries

-- 8 of 13 --

Practical Guidelines: SAS vs. MAS
Prefer Single-Agent (SAS) when…
Moderate skill count
Low coordination needs between roles
Cost and latency are primary constraints
Tasks require fast, efficient execution
Prefer Multi-Agent (MAS) when…
Distinct, non-overlapping expertise is needed
Strong separation of roles is required
Complex collaboration with state sharing
Independent agent monitoring is needed
Design principle: Build hierarchical skills,
maintain clear semantic boundaries, and
control skill library growth deliberately.

-- 9 of 13 --

Competitor Skills

-- 10 of 13 --

Instruction Complexity

-- 11 of 13 --

Skill Selection Style

-- 12 of 13 --

Conclusions & Future
Directions
01
SAS replaces many MAS
workflows
With lower token cost, latency,
and communication overhead
02
Performance collapses
beyond a critical threshold
Driven by semantic confusability,
not just library size
03
Hierarchical routing is a promising path
Clustered organization delays the phase transition
Efficient AI systems depend not only on reasoning ability, but on
how knowledge and skills are organized.
Future work: adaptive routing methods, deeper study of LLM
cognitive limits, and scalable agent architecture design.

-- 13 of 13 --

---

## Transcript

__Agentri Training (Physical session)-20260522\_093305-Meeting Recording__

May 22, 2026, 4:03AM

22m 26s

__  
Claudia Dias __started transcription

__  
Skenos Peniel   __0:07  
Correct.  
So this session is about single, when can we have when single agent systems can replace multi-agent systems? And at what point can they kind of fail or what we need to kind of look at it? So right now I think most of us are working with multi-agent systems.  
They are quite powerful, but costly. So I'm actually presenting a research paper that explored how single agents with an internal skill set can match the performance of a multi-agent system with much less cost and latency.  
Yeah.  
So multi-agent system, right? How it works is we have specialized agent that communicate through specific protocols. For example, you might have a super agent that kind of hands off questions to another sub-agent, or we have agent-to-agent communication. So these are the main two pathways in how we communicate.  
within our XCM platform. Right now, this is quite strong. It's a strong paradigm. Sorry, but we have some issues with regards to the cost. For example, we have a simple message that can be done by a single agent. We might need to pass.  
between multi-agents, like maybe 3, two, three agents, because we have a specific agent designed for that specific use case. So we have the same message that's been passed through three agents and the response also back. So as for a simple two-tier multi-tier system, it might look okay at the start, but as the layers increase.  
you will notice that there comes a strong high cost in terms of price, latency, and also information loss as information is passed through multiple latents.  
So while they it we have it provides its own benefits such as modular reasoning, parallel processing, specialized expertise, but sometimes the high token usage, the synchronization delay and the context fragmentation is an issue. It can be an issue and can be a big issue, especially at scale.  
So why a single agent with the skills architecture, right? So what happens is we can replace this external coordination with a single agent internal routing, right? Picks.  
The correct skills in a library.  
Based on the requirement, so how it does, so there are three parts, so there are skill selection, like we look to see what skill or basically what actions it needs to do, right? It receives the user's request and understands the intent, then it invokes the skill or tool.  
And finally, outputs the result, right? So, a skill, it has a it has a description of what it can do when it can be when it can be executed, and which tool that it needs to use to execute the action that is required. The skills are like basically functionalities that an agent can do, and it's in.  
It's a very simple form. It's basically an MD file and document, right? So a skills and agent skills architecture would probably be a single agent with a library of skills that it can use.  
So, um.\..  
If you are compiling A multi-agent or MAS system into a single agent system, SAS, it's a fundamental reframe because we need to have to convert from multiple agents with specific protocols to a single agent with a single library which has an internal skill.  
skill routing mechanism, right? So one thing that we've identified is that in multi-agent systems, we might actually have to face routing problems, then specific like agent domain problems, right? This.  
For example, we've had in our project, our customer project, we've had issues where we had two agents that were very semantically similar and therefore had routing issues because the same user request, which was very similar requests, would often be routed to the wrong agent.  
So no matter how powerful that individual agent was, we had many issues, especially in terms of routing, especially if we had requests that required the required the coordination of multiple agents, because the routing overhead was quite high and it took a really long time to get a response.  
We also had issues where certain one sub patent would have a very good answer, but as it passes it back to the initial agent, the initial agent would kind of trim it down. So there are multiple issues that we have and most of the times we've noticed that they are highly linked to routing problems than actual.  
Special issues.  
Like, uh, x.  
So we have this paper, they did one benefit of this research is that they actually did testing at scale. So they have taken different kind of agents and different number of tools and they have that proper controlled test instead of like random.  
black box texting and what we've noticed is that single agent is also true for our project.  
because we have done this and we noticed that there is significant reduction in token usage, right? And significant reduction in latency. And we are talking about values of around 50%.  
Right, so this is the benefit, and it also gives accuracy comparative to a multi-agent system, right? But this comes with the cost of lack of modularity.  
But other than that, the benefit of it is quite good, right? But one thing we need to understand that a single agent system, right, can only replace a multiple multi-agent system up to a certain threshold, meaning.\..  
Just because a single agent can handle.  
really well than multi-agent, but there's a limit to how much it can handle. For example, it probably could handle only around 50 skills at most, and beyond that, it would kind of degrade the performance. So that is the main issue with a single agent system with skills as opposed to multi-agent. But, so there's a scaling problems, right?  
So, as hill library grow, performance does not, it does not really degrade gradually, right? So, what we observe is we initially have a stable phase, right? One second.  
Sorry, yeah, we have a stable phase. We are, we have a performance that holds ready, and at a certain point we have the skill accuracy kind of improves, and finally, at one point we will see a sharp decline in routing and reasoning quality as number of skills increase, the agent will struggle to.  
pick exactly what skill that it needs to choose. So this resembles very similar to how the cognitive capacity in humans, as we also understand more and more things. We remember our performance improves, but at one point, there is a point where we can't remember more than that, right? It's very similar to that. There is.  
A scaling problem when it comes through a single agent system.  
Now, this can be the, yeah, right? So, at that point, you have semantic confusion, right?  
And it's yeah, it's not just like it's not it not it's not just the library size that can be an issue, it also can be the semantic similarity between skills, right? Especially in a single agent system where all the skills are together, if the skills are if the skills are very semantically similar.  
it can easily route to the wrong skill, the same issue that we are getting when we have a multi-agent system, right? So if you have blurred boundaries between skills, if you have incorrect, wrong routing, right, you can also have cascading errors. Yes, so these are like.  
issues that can happen in a single agent system, especially if you are when you're reaching at scale.  
So, um.\..  
The solution that is proposed by to the again.  
One of the biggest reasons we didn't go for a skill single agent architecture in the past was, again, scaling issue, right? Can we scale up? So the proposed solution by this research paper is actually a hierarchical skill routing.  
Right, uh, so how what it does is, instead of having flat hierarchy of skills, we kind of um.\..  
We kind of hire, we kind of maintain a group cluster where we have clusters of skills where we first pick a cluster and then from that cluster we can pick a specific skill, right? So this kind of reduces semantic confusion and improves the accuracy of a model or an agent in selecting the skills.  
So we have the task input from the initial user.  
We have skills in clusters, for example, within CRM, we have invoicing skills, or we have, you know, accounting skills, or we have sales skills. And within the skills, we have the fine grain skill of exactly what we need to do, right? So this helps reduce confusion, better scalability, and improve accuracy.  
And as you might have figured, right, each skill cluster can actually represent a sub agent in itself. So if you had a CRM agent where you had a separate agent for customer, separate agent for sales, separate agent for invoicing, those.  
Agents are the ones that get converted into skill clusters. You can have a Invoice skill cluster, you can have a sales skill cluster. So this is a solution that proposed A hierarchical skill topic.  
So this I will move into results and stuff at the end of the presentation, but a practical guideline when we can choose between this is.  
When do the moderate scale up?  
When there's moderate skill count, low coordination between roles, and if there's a cost and latency, a primary constraint where you need stuff to execute fast, a single agent system might work better with hierarchical skill as opposed to a multi-agent. Multi-agent is best if you have distinct.  
over let me expertise, you have strong separation of role is required and you have complex collaboration state sharing that's really complex and you have like independent agent monitoring then a multi-agent.  
Agent might be a better fit, right? A best example is if you have simple queries that just bounce between agents and need to execute fastly a customer chat bot, a single agent might be better because it retains the context better, it's faster, and it's lower cost, but if you have a complex workflow.  
Yeah, let's say you give a lead, you give a lead name, and then you need one agent to research about it, another agent to kind of do a real-time tracking, and another one to kind of do another research. And if it's really complex and you need strong distinction, a multi-agent might be a better fit.  
But for more simple scenarios, a single agent with skills might actually be more beneficial in the long run.  
So these are a few key concepts that we've also, that the paper also highlighted, which I felt was important for us as AI developers to understand as we go into developing these agents.  
One is the concept of competitor skills, or you can even think of it as competitor tools, right? This kind of means when.\..  
A competitor tool is where two tools or computer skills are where two skills are very semantically similar that the model has a chance, the agent has a chance of picking the wrong one out of it. For example, if you have, if you have.  
creating, let's say, creating an invoice, you might have one thing, create invoice type one and create invoice type 2, right? Or you could have create C invoice, create D invoice, printed a bit, right? It might be very similar, but they do.  
Very different things, right? So it could it could be like, you know, something like get user info, get person info. They might be two different entities, but they are very similar.  
In the skill, at least looks like for the agent, these are competitive skills, so when we compared accuracy, the accuracy of the bottom, we had a skill count, really the accurate number of skills in the library, so when you compare the accuracy of skill selection.  
As the library increases based on the number of competitors, you can note that the more competitors you have, the high, sorry, you can see a great decrease in the accuracy of a model. So especially if it's a low context model, which is a mini model, you can see that it's just really, really low.  
So something that I think we can have a note during our development is to see if you are like, if our models are struggling, if our agents are struggling with routing issues or skill selection at any point, even a single or multi-agent, make sure that we are aware of any computer skills.  
So you could easily tell Claudia of us to kind of analyze and see once you give an idea of what a computer skills are. So that's something that we can reduce.  
For example, in one of our agents, we've had two kinds of invoices, the same invoicing agent or groups here. We had two separate skills for two types of invoices, which are what the end process for them are very different, but it's kind of very similar. So if the agent chose the wrong.  
Tool, you would get totally wrong result. So, what we did was we introduced the hierarchy panel part where we had one skill that was for invoice in general, and under that we listed these two invoices, and within that we kind of specified exactly how to choose between which of these tools, so you can combine.  
the skills to be a single skill, or we need to make sure that we change the description or the semantic meaning of the title of the skill so that the model does not confuse this. So that's something that we I think is good to keep in mind, especially when you're building high agents.  
Next, instruction complexity, right? So what this means is.\..  
You, when you instruct models to do agents to do things, you could give instructions at various different composite levels, right? For example, if we have.\..  
if you want an agent to kind of, let's say, log into.  
someone's Facebook page, we could give instructions like open facebook.com, log in with these credentials and full stop. So it's a very simple instruction or we could give way more complex instructions like log in to w.facebook.com slash this, click on the first page.  
Click on the URL or navigate to the URL that resembles the Facebook page, and you share these parameters. This is a login thing, and you know, and we are giving, you know, step by step, do not they deviate from this. Follow these to the point, and you give very, very, very complex steps, right? So, what.\..  
they've found out is that having simple instructions or having complex instructions does not have a significant impact on the accuracy.  
Yeah, so you could have a simple two, three line instruction, specify exactly what you need to do, versus a 30, 40 line instruction of what you need to do, and it won't really affect the accuracy of how the agent performs the task.  
The benefit of the complex instruction is that you actually give it more things to do, like, so you can, but if you can do it in lesser words, that's also better. And we would encourage to have a simple instruction with exactly what you need to do with all your constraints, rather than having a complex instruction because it's.\..  
It costs less, it's less tokens that you spend. Therefore, the model's context won't get polluted as much.  
Yeah, so simple instructions are the way to go.  
And finally.\..  
Yeah, so this again, it highlights the findings of this one. So it's a selection of a flat skills.  
selection of domain naive hierarchy basically means, so the interesting part in this is the second two points and the domain hierarchy based and confusability of here. So naive hierarchy or domain hierarchy basically means we have a single domain.  
for each skill and under that we have sub skills, for example invoice and invoice skills. We have sales and sales skills. So you can group it like that or confusability of there basically means you kind of group all the semantically similar skills together. For example.  
You could have a main skill saying data retrieval skill, and under that you will have all the data retrieval input skills for like sales invoices separately, and then you have data deletion skills, so you would kind of group the skills that the agent might confuse together, and despite these two methods, the accuracy is kind of pretty similar, so it doesn't really matter how you, so there are two.  
base you can kind of do it. But both of these kind of outperform a flat selection.  
So yeah, so this is the paper that we came across and we read and we implemented this architecture. We have our own bottleneck, own enhancements, bugs that we kind of had to fix on the way, right? But.\..  
The output of this is we went from, we did achieve approximately 50% improvement in speed and cost.  
So this is something I think it can be interesting to see in other projects also.  
Sorry.  
Yeah.  
So, this it, you can replace a single agent system in multi agent with many, you can replace many multi agent system work with a single agent system, right? You can identify at what point does your multi agent system, what point does performance degrade, right? And this hierarchical routing is a is a good.  
path that I think we can use, we can try out in our agents to kind of get the benefits of a single looking system while maintaining the performance of my data system. So yeah, so that concludes the presentation really. I'm open for a Q&A session.  
Do you have any questions?  
I think everything's really clear then.  
Yeah, I think we can probably conclude, correct?

__  
Claudia Dias   __21:47  
Yeah, OK. Thank you, Skenos.

__  
Skenos Peniel   __21:48  
It's alright, yes.

__  
Yousuf Mohammed   __21:53  
Thank you.

__  
Skenos Peniel   __21:53  
Okay.

__  
Poornima Kahatapitiya   __21:55  
Thank you, Sinith.

__  
Skenos Peniel   __21:56  
Alright, see you guys Wednesday.

__  
Chamindu Appuhamy   __21:57  
Skenos.

__  
Claudia Dias __stopped transcription

---
