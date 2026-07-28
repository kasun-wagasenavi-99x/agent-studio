# 23 - Platform 3 - Human in the Loop

> Consolidated training documentation generated from the `Trainings/23 - Platform 3 - Human in the Loop` folder.

## Source Files

- Article - Platform 3 - Human in the Loop.docx
- Training Content Used.pdf
- Transcript.docx

---

## Article - Platform 3 - Human in the Loop

# Human in the Loop: Building AI Agents You Can Trust
AI agents are becoming increasingly capable of automating complex business processes—from drafting content and analyzing financial data to responding to customer inquiries. As organizations push toward greater autonomy, a fundamental question emerges:

Should AI always be allowed to make decisions on its own?

The answer, in many real-world scenarios, is no.

While modern AI models are remarkably capable, they are not infallible. They can misinterpret context, hallucinate information, overlook edge cases, or make decisions that conflict with organizational policies and compliance requirements. This is where __Human in the Loop (HITL)__ becomes an essential architectural pattern—not to slow AI down, but to ensure it remains reliable, accountable, and aligned with business objectives.

## From Binary Automation to Collaborative Intelligence

Traditional automation offered two choices: perform every step manually or automate the entire workflow. Early software systems, factory processes, and financial applications largely operated within these two extremes.

The arrival of AI agents initially followed the same philosophy. Organizations attempted to automate complete workflows:

- Content agents generated and published articles.
- Finance agents analyzed data and executed financial actions.
- Customer service agents responded to customers and closed support tickets autonomously.

Although this significantly improved efficiency, fully autonomous execution introduced new challenges. AI systems, despite their intelligence, lack perfect judgment. They can:

- Hallucinate information.
- Misinterpret user intent or business context.
- Violate organizational guidelines or brand standards.
- Make ethical mistakes.
- Struggle with uncommon or domain-specific edge cases.

Granting an AI agent complete authority is comparable to giving a highly capable new employee unrestricted decision-making power on their very first day.

For high-impact decisions, organizations require a balance between automation and human oversight.

## Why Human in the Loop Matters

Human intervention becomes valuable whenever an AI decision carries significant business impact or cannot easily be reversed.

Common scenarios include:

- Financial approvals
- Legal or compliance decisions
- Publishing external communications
- Customer-facing interactions
- Business-critical operational workflows

Beyond risk management, Human in the Loop also addresses accountability. Many organizations require an auditable human decision before critical actions are completed, whether due to governance policies, regulatory obligations, or stakeholder expectations.

Rather than replacing AI autonomy, HITL introduces strategic checkpoints where humans provide validation only when necessary.

## What is Human in the Loop?

Human in the Loop is a workflow design pattern that pauses an automated process at predefined checkpoints and requests human input before continuing.

Instead of allowing an AI agent to execute an entire workflow independently, the workflow temporarily waits for a human decision such as:

- Approve
- Reject
- Request changes
- Provide additional feedback

Once the human responds, the workflow resumes exactly where it stopped.

This enables organizations to combine AI speed with human judgment.

## The Hidden Challenge: Resuming Long-Running Workflows

Conceptually, pausing a workflow sounds straightforward. In practice, it is one of the hardest problems to solve.

Consider what happens when:

- The application restarts.
- The server crashes.
- A deployment occurs.
- A reviewer takes several days—or even weeks—to respond.

The workflow must preserve its complete execution state and continue exactly where it paused without losing variables, execution context, or previous progress.

Building this capability from scratch is both difficult and error-prone.

## Human in the Loop in the Xians Platform

The Xians platform addresses this challenge by leveraging __Temporal__, a durable workflow execution engine.

Rather than relying on an application process remaining alive, Temporal persists workflow state independently. This allows workflows to survive:

- Server restarts
- Deployments
- Infrastructure failures
- Long approval delays

When the reviewer completes a task, the workflow resumes from the exact execution point where it was suspended.

Human in the Loop capabilities are enabled per agent, allowing developers to decide which agents require human interaction while keeping fully autonomous agents lightweight.

## The Human in the Loop Lifecycle

Within the platform, the workflow follows a structured lifecycle:

1. An agent reaches a decision point.
2. The platform creates a Human in the Loop task.
3. A child workflow is created to manage the review process.
4. The task appears in Agent Studio or can be accessed through the REST API.
5. A reviewer examines the work, optionally edits it, and performs an action.
6. The completed decision signals the workflow.
7. The parent workflow resumes and continues execution using the human's response.

From the developer's perspective, this creates a clean separation between autonomous execution and human decision-making while maintaining workflow durability throughout.

## Three Interaction Patterns

Different business scenarios require different levels of human involvement. The platform supports three primary interaction patterns.

### 1. Create & Wait

The most common approach.

The agent pauses execution until a human responds. This pattern is ideal when the human decision directly determines the next step in the workflow.

Examples include:

- Publishing content
- Financial approvals
- Contract reviews

### 2. Start & Get Later

Here, the agent creates a review task but continues executing other independent work in parallel.

When the human eventually responds, the workflow retrieves the result and continues the dependent portion of execution.

This maximizes efficiency by eliminating unnecessary idle time.

### 3. Fire & Forget

Not every interaction requires a response.

Sometimes organizations simply want visibility into what the AI is doing.

In this pattern, the platform creates informational notifications while allowing the workflow to continue uninterrupted.

This is particularly valuable for:

- Audit trails
- Operational monitoring
- Human supervision without intervention

## Advanced Human in the Loop Patterns

As enterprise workflows become more sophisticated, Human in the Loop can evolve beyond single approvals.

### Parallel Reviews

Certain business decisions require multiple reviewers.

Instead of sequential approvals, the platform can create independent review tasks simultaneously for multiple stakeholders.

Different aggregation strategies can then determine the outcome:

- Majority approval
- All reviewers must approve
- First response wins

This is especially valuable for legal, compliance, and finance scenarios.

### Conditional Human in the Loop

Not every workflow deserves human review.

Organizations can define risk thresholds that determine whether a task requires approval.

For example:

- Low-risk workflows proceed automatically.
- High-risk workflows require human validation.

Thresholds may be based on:

- Financial value
- Customer risk
- Data sensitivity
- AI-assessed confidence

This dramatically reduces reviewer workload while preserving governance where it matters most.

### Multi-Stage Approvals

Complex workflows often require approvals across multiple organizational levels.

For example:

1. AI drafts an email.
2. A reviewer refines the content.
3. Management approves the final version.
4. The workflow proceeds with sending.

Each approval stage builds upon the previous one, creating structured governance for sensitive processes.

## Designing Better Human Experiences

Human in the Loop is not only about workflow architecture—it is also about reviewer experience.

Effective implementations should:

- Configure sensible timeout policies.
- Present concise summaries that help reviewers understand tasks quickly.
- Use meaningful, domain-specific actions instead of generic buttons.
- Give tasks descriptive, human-readable names.
- Route tasks only to intended reviewers to reduce unnecessary workload.

A well-designed review experience enables humans to make informed decisions quickly while minimizing interruption.

## The Future Is Collaborative Intelligence

The goal of AI agents is not to eliminate humans from business processes. Instead, it is to automate repetitive work while allowing humans to intervene where judgment, accountability, or expertise are required.

Human in the Loop represents this balance.

It enables organizations to confidently deploy AI into production by combining autonomous execution with strategic human oversight. Rather than choosing between manual processes and full automation, businesses gain a collaborative model where AI handles speed and scale while humans provide governance, trust, and critical decision-making.

As agentic AI continues to evolve, Human in the Loop will remain one of the foundational patterns for building intelligent systems that organizations can safely trust.

---

## Training Content Used

PLATFORM 3
HUMAN IN THE LOOP
https://xians.ai/
AGENTIC AI TRAINING

-- 1 of 24 --

The Evolutionary
Context
Why It Exists

-- 2 of 24 --

THE EVOLUTIONARY CONTEXT
Early automation was binary. You either ran the entire process manually where a human
doing every step or you automated everything and let machines run end-to-end.
In factory floors, financial systems, and early software, these were the only choices.
When AI agents arrived, teams initially treated them the same way, "Let the AI do it all."
A content agent would generate an article and publish it. A finance agent would analyze
data and move money. A customer service agent would reply and close tickets. Fully
autonomous, end-to-end.

-- 3 of 24 --

THE PROBLEM WITH FULLY AUTONOMOUS AI
High-stakes decisions: financial approvals, legal actions, compliance gates
Edge cases AI cannot confidently resolve without domain expertise
Accountability: who is responsible when AI gets it wrong?
Regulatory requirements: auditable human sign-off on critical actions
Trust gap: stakeholders need visibility into what AI decided and why
Irreversibility: some actions cannot be undone once taken
AI systems are incredibly capable but not infallible.
They hallucinate, misinterpret context, violate brand voice, make ethical errors, or simply lack the
institutional knowledge to handle edge cases.
Giving them end-to-end authority is like giving a very smart but very new employee full signing
authority on day one.

-- 4 of 24 --

Human In the Loop
(HITL)

-- 5 of 24 --

WHAT IS HUMAN IN THE LOOP?
A design pattern that pauses automated workflows at defined checkpoints to
request a human decision before proceeding.

-- 6 of 24 --

IMPLEMENTING HUMAN IN THE LOOP
The hard part is the resumption
If the server restarts, if the process crashes, if 3 days pass before the human
responds, the agent must still resume correctly.
This is what makes HITL hard to build from scratch.
Idea - What if a workflow could pause itself like a suspended function, wait for an
external event (human action), and then resume exactly where it left off, with all its
local variables intact, even across server restarts?

-- 7 of 24 --

HITL in
Xians Platform

-- 8 of 24 --

HITL IN XIANS PLATFORM
Built on Temporal, which is a durable workflow execution engine. So
workflows persist across restarts, crashes, and deployments
The wait is durable - if the server restarts while a human is reviewing, the
workflow replays deterministically back to exactly the same blocked state
HITL is disabled by default
Enable per agent: XiansAgentRegistration.EnableTasks = true

-- 9 of 24 --

TASK LIFECYCLE — END-TO-END FLOW
1 	Agent calls CreateAndWaitAsync(), CreateAsync() or StartTaskAsync()
2 	Temporal spawns child TaskWorkflow
3 	Task appears in Agent Studio UI / REST API
4 	Human reviews draft, optionally edits, adds comment
5 	Human performs action → Temporal signal fires
6 	Child workflow completes, parent resumes
7 	Agent reads PerformedAction, FinalWork, Comment, TimedOut

-- 10 of 24 --



-- 11 of 24 --

Demo

-- 12 of 24 --

Interaction
Patterns

-- 13 of 24 --

THE THREE INTERACTION PATTERNS
CREATE & WAIT
Agent pauses until human acts.
Most common pattern. Use when
the result determines the next
step.
Tasks.CreateAndWaitAsync()
START & GET LATER
Agent fires the task and does
other work in parallel. Retrieves
the result when ready.
Tasks.StartTaskAsync()
Tasks.GetResultAsync()
FIRE & FORGET
Notification only
Agent doesn't need a response.
Good for audit trails and
awareness tasks.
Tasks.CreateAsync()

-- 14 of 24 --

THE THREE INTERACTION PATTERNS

-- 15 of 24 --

Advanced Usage
Patterns

-- 16 of 24 --

PARALLEL REVIEWS
Fan out one decision to multiple reviewers simultaneously where each gets
their own independent TaskWorkflow
UseWorkflow.WhenAllAsync()to collect all results before proceeding
Aggregation strategies: majority vote, all-must-approve, first-to-respond
Each reviewer's decision is independent: different actions, different
comments, different timing
Example: legal + compliance + finance all review the same contract
simultaneously

-- 17 of 24 --

PARALLEL REVIEWS

-- 18 of 24 --

CONDITIONAL HITL — RISK-BASED GATING
Only the actions that exceed your risk threshold needs human review
Apply conditional logic before creating a task: auto-approve low-risk, gate
high-risk
Reduces human burden significantly while maintaining safety exactly where
it counts
Thresholds can be dynamic: loaded from config, feature flags, or even AI-
assessed risk
Threshold examples: dollar amount, order quantity, customer risk score,
data sensitivity level

-- 19 of 24 --

CONDITIONAL HITL — RISK-BASED GATING

-- 20 of 24 --

MULTI-STAGE HITL

-- 21 of 24 --

WHEN TO USE WHICH PATTERN

-- 22 of 24 --

BEST PRACTICES

-- 23 of 24 --

THANK YOU
https://xians.ai/
AGENTIC AI TRAINING

-- 24 of 24 --

---

## Transcript

__Agentri Training (Physical session)-20260626\_100305-Meeting Recording__

June 26, 2026, 4:33AM

32m 9s

__  
Claudia Dias __started transcription

__  
Povindu Samarasekara   __0:03  
in the loop today. So basically I'll be going into what the human in the loop is and why we would need such kind of a feature. And we'll be covering how we can integrate it with an agent in the CN's platform and maybe do a little demo as well.  
So I think you, most of you all have experience with the human in the loop features and the concept, but I thought of just starting from the beginning, starting from the basics, just in case someone would need a refresher or someone new would see this recording.  
So.\..  
First, let's go into why we need such kind of a concept, so.\..  
In the early days of automation, when we were transforming from the manual processes into automated processes with machines,  
We only had two choices. One is that we automate the entire process or we do the entire process manually. So in the early days, even in the factory flows, financial systems, early software, in everywhere, these were the two choices. But when the AI agents arrived,  
The teams initially treated them same way. We let the AI agents run the entire workflows automatically without any human intervention. So a content agent would generate an article and it would go into publishing it. A finance agent would analyze the data and.\..  
It would move money as well. A customer service agent would reply to the customer request, the customer inquiries, and close those tickets automatically, so the entire workflow would be fully autonomous end to end. The problem with this kind of autonomous AI is that all the AI systems.\..  
currently are incredibly capable, they can fail them sometimes. As we all know, they can hallucinate, they can misinterpret the context or the intent of the users, or maybe violate the brand voice or the marketing guidelines or the guardrails, or make some kind of ethical errors, or.\..  
Maybe simply like deep knowledge to handle the edge cases. So like as we all know, currently the most of the agents are paired with deterministic logic and an LLM and we all know that LLM can hallucinate and most of the time it may hallucinate. So.  
There's this problem with fully autonomous here.  
So giving them end-to-end authority to do the entire execution is like this example where we are giving a very smart but new employee full authority from the day one. So where this matters mostly is that when the decisions are high stakes, we are financial approvals, legal actions, or compliance gates.  
We need to reconsider it a little bit, whether we could give the AI the autonomous authority to run the workflows itself.  
Also, there can be the edge cases where AI cannot confidently resolve. And in some cases, we might need to have some kind of an accountable person when an AI gets it wrong or when an AI runs off its rail. And it may be kind of a regulatory.  
requirements by law, where an auditable human should be there when an autonomous AI agent runs.  
And there can be some kind of task gap with stakeholders where they need some kind of a human to supervise the AI workflow as well. And there can be some actions that cannot be undone once taken, like publishing an article or sending emails.  
We might need an human intervention before we do that irreversible task. So, all in all, where we need the human intervention is.\..  
places where maybe we need some kind of human input, or we need some kind of human intervention to update things that AI agent did, or maybe we need to let the human know what the AI is doing without any intervention, just letting.  
them know by VR notifications or something that AI is going in this path. So the human that is supervised in the workflow could look into that and stop the agent or maybe divert the agent into right path when it goes off the race.  
So, with all these things in mind, for these reasons, there are there's this concept called human in the loop, and, as the word suggests, it's simply a human is in the loop of the agent's execution or the agent's workflow, managing it, supporting it, and making sure that it.\..  
doesn't go off the rails and it does what it's supposed to do.  
So, as I said, it's a design pattern that poses the automated workflows at defined checkpoints at predefined checkpoints or predefined stages to make to request and human decision before proceeding into the next steps. So, this is what simply the human in the loop means.  
So when we are implementing this kind of human in the loop with our agents, the hardest part is how we resume the workflow. And as I said, when agent reaches a defined checkpoint, it pauses the workflow until  
it gets an trigger or it gets an response from the human. So the problem is that how do we resume it?  
We are, we make sure that it have all the memory and all the log variables within itself.  
So like there could be situations where the server restart until it waits for that response or the process crash or maybe a human can take three, four or maybe weeks to respond. And in either one of those.  
scenarios, the agent must resume correctly. So I think this is what makes the human in the loop hard to build from scratch. And so to address this problem, the people were kind of tackling with this idea where what if.\..  
Workflow could post details like a suspended function and wait for external event, the human action, and resume exactly where it left off with all its local variables and all these local states, even after server restarts. So, to bridge this gap.  
to address this gap.  
We could use the CNC ACP, or we could say that the CNC ACP has built-in features to address this gap and to accommodate this human in the loop features. So, with that, we'll move on to the CNC ACP or the CNC platform and how the human in the loop.  
piece integrated in there.  
So, how the CNS platform execute this or achieve this resuming functionalities using the temporal? So, as we all know, temporal is a durable workflow engine execution engine. So, what it simply does is that it persists the state.  
Of the agents, or the persist state of the workflows, and it persists across the restarts, crash, and deployment, and this wait is durable, which means that we could wait days, weeks, or months until a human has completed its review.  
And then start the agent or start the workflow from same exact state. So, when it comes to CMS platform, usually the human in the loop is disabled by the default for the agents, and we could just.\..  
Add the change of variable or change the option to enable it, so I'll talk you through in this regarding this in the demo.  
So if we kind of have a high level overview of how a task would work, a life cycle of the task, it runs as this. So when an agent needs to implement some kind of a human in the loop.  
task, it has three different ways to go and I'll explain it later. So for the time being, just let it start the task process. So what happens is that temporal kind of spawns a child workflow.  
For this specific task, and it pauses the main task until this child workflow is completed. So, for the users or the four humans, this task appears in the Agent Studio UI, or we could implement interact.  
with this using the REST API. And then the human can review this draft and edit it, maybe add comments, and.\..  
things like that, and the human can perform the action. And when the human performs the action, the temporal signal fires, it completes the child workflow, and it resumes the parent workflow. So the agent reads the performed action, final work, and things like that.  
So this is kind of a high level diagram of how it happens. So agent create this child temporal workflow.  
Then, this task is visible in the UI, then human can interact with this task. It may require some reviews or some edits, and then approve or reject or do the final action in the task, and then.\..  
Temporal closes or finishes the child workflow and gets back to the parent workflow.  
So if I move on to a simple demo, let me share my screen.  
Okay, so I think you can see my screen of VS Code, right?

__  
Yousuf Mohammed   __11:25  
Yep.

__  
Povindu Samarasekara   __11:26  
Yeah, so, so for the demo purpose, I've created just a small agent using the CNS lib, and I've connected it to the CN server and the agent studio. So, for to run this as prerequisite, you just need the CN server running.  
and they just do the up and running. So I've connected the agent to the CN server and if I move on to just let me share my whole screen.  
So.\..  
So if I move on to the agent studio, I can see.  
My agent, so let me just deactivate this and create a new one.  
Right, so I have this blog review agent.  
Configured with the agent studio, and I could just run a new activation from here, just as any other agent would work. So, what happens behind the scenes is that.\..  
What I have done is that I just configured it to and connected into the CNS platform.  
And what's different from an agent that doesn't use the human in the loop is that when we are registering this new agent with the platform itself, we are having the usual name description and things like that. And what's different and what's interesting is that the.\..  
We enable this variable called enable task, so that Agent Studio or the CN server know that this agent could produce or perform task and let them interact with the humans using the task.  
And I have registered some workflows, one for the main workflow and one for the conversation. So what does what this agent basically do is that this is a demo agent which drafts.  
post. So when a user gives it a kind of a topic and what is the intended.  
audiences, it draft workflow, workflow, or sorry, draft blog post, and let the human know that there is this task or there is this drafted blog post, and could you review it and could you approve, reject, or make any changes? So that's the basic.  
Basic workflow of this agent.  
So when it comes to the workflow, what it does is that it just generated draft and for the demo purpose, I'm not using any LLM, I'm just having this predefined draft and just producing it as a draft.  
just to save some token cost and just to make sure that demo works deterministically. So yeah, so moving forward, it just, it creates this, generates this draft and then it creates this human in the loop task. So what it does is that.  
It using a start task sync, it creates this child workflow, child task, as I mentioned earlier, and it says what are the actions that a human can do. It can approve, repeat changes, or reject this workflow, and I've added the.  
timeout as well just to make sure that this isn't run indefinitely. And so it creates this task and it listens or wait for the human decisions until the human decisions come back.  
So, if I just run it, run the agent, I could activate a new.  
workflow or a new instance where I can enter any kind of a topic. So I'll enter AI in healthcare and I can enter any kind of audience. I'll add software engineers.  
Then I add a new activation, so as I've configured my workflow to run the draft the blog post autonomously, and then create a task to prompt the user to whether approve, reject.  
to request any changes, it just directly create a task. So as you can see, there is this new task pending.  
We are human, or I could go through this drafted blog post and do any changes. So, as we configure, there is these three actions: approve, request changes, or reject. We could enter any kind of optional comments.  
and we could go through this draft.  
And if I think this draft is good or it is good to go to the next stages, I can just approve it and the task gets approved automatically.  
Let me just refresh so the task gets automatically approved and it configured the task completed and the agent continues its workflow. So this is simply what the human in the loop task would work with the agent studio.  
And so what happens is that after, so the agent waits for the human decision and when it gets the human decision back, it branches on the human decision and do the hits next items in the workflow.  
So it could, if the decision is timed out, it could do something else. Or depending on the action, if it is approved or requested changes or rejected, we could do different, different things with the agent.  
So.\..  
I think you got just a clear bit of understanding of how a human in the loop task would work and how a human could interact with the task of the agents.  
And for this interaction, there are a couple of these patterns we could utilize, depending on the scenario, depending on the business case.  
So, when it comes to interaction patterns, we could use something called Create Tenway.  
So this is where an agent pauses until human acts and it doesn't do anything else until the human gives its response. So we could use task.create and way testing to implement this.  
And another interaction pattern that we could use is that start and get later. So in here, what happens is that agent fires the task and stops the current workflow or the current task, but he could do other work in parallel. So I think we can see this kind of interaction.  
when we are working or interacting with the cloud code.  
So sometimes it creates, it prompts us to our request or our permission to go ahead with the task and doesn't do anything else. Or sometimes it could prompt us for permission, but two other parallel tasks without.  
that could run without other permission or other intervention. So these are the two main things that usually a task is how we configure a task or how we interact with the task. But also there is this third one.  
Cheese fire and forget.  
Yeah, there could be business cases, so there could be in situations where we don't need explicit.  
interaction from the human itself or we don't need any changes to be done or any approval or rejects from the human, but we need the kind of an observability from the human where we need to know what the agent is doing. The agent is doing this and this and this.  
An agent is going in the right direction in the right path, and the human itself can go through these logs or those notifications and make sure that the AI agent is running as intended and not going off the rails and manually.  
stop the process or post the process and do an intervention with the agent. So for that kind of scenarios, we can introduce this kind of interaction pattern where the agent fires and forgets the task, so it gives just notifications only.  
It doesn't need a response and it just runs its autonomous workflow as it is.  
So this is kind of a basic high-level.  
diagram of this whole process. We are in create and wait, the agent start the task, waits until human acts and resume and use the result.  
In start and get later.  
humans start the task, do other work in parallel, and when it gets the result, it continues the weighted task. Or in fire and forget, just fire the notifications and continue its workflow.  
So, so up until now, I think you got a clear understanding of how, why would we need human in the loop, how we how agents interact with humans using the human in the loop, and different interaction patterns.  
So let's move on to some of the advanced usage patterns that we could utilize or we could implement when it comes to human in the loop. So one of the things that we could do is that we could enable parallel reviews. So what happens is that  
We could fan out one decision to multiple reviewers. For example, let's say there is this PR review agent. So we need trans and we need to use the PR. It could get or request approval from multiple different users.  
Or, in this, in our case, multiple different software engineers with different levels, so that PR review is accepted within these multiple levels.  
So we could use different kind of strategies for this. We could use majority vote. We are, if the majority of the levels or the majority of the persons who need permission has voted, we could just go ahead with that.  
execution, or we could use some some kind of way we are all must approve or one just one response would be enough. So in these kind of cases, the each reviewer's decision is independent.  
There are different actions can be done, different comments can be done, different timings can be there.  
So this is especially important for things such as legal, compliance, finance, where all levels of engagements or all people review the same contract simultaneously.  
So this is kind of a basic overview or basic overview diagram of these kind of reviews.  
Okay, so another one of the advanced interactions that we could utilize is that conditional human in the loop.  
That we are, we could specify actions using some kind of risk thresholds, we are using some kind of conditional logic, only some kind of actions or some kind of workflows need the human intervention or and some kind of.\..  
workflows can auto approve based on some kind of conditional logic. So for example, if the workflow is a low risk workflow or this condition has a low risk to go off the rails, we could just use an auto approval process. So this reduces the human burden sequence.  
significantly for the users, so you could maintain safely, BI exactly counts, and make sure that humans doesn't burden with a lot of tasks unnecessary.  
So, these thresholds can be dynamic, we can load it from configs, feature flag, or we can even just use an AISS fix workflow or sub-agent to make to get an idea of if this is kind of a risky.  
workflow that we need human intervention or is this kind of a low risk workflow we could just move ahead with it.  
So likewise, based on like in a workflow, in a sample workflow, based on the amount of the financial decision, we could just auto approve or create a task for the human to review.  
And another one is that, as I said, we could utilize something called a multi-stage human in the loop. They can be different stages. So for, let's say, an email, we could draft the email and then do a human in the loop crown.  
Or stage, and we kind of refine this draft, and then.\..  
We could.  
Kind of go ahead with the workflow, and we can kind of elaborate or elevate this, escalate this decision into the upper management or the persons in the higher stages of the ladder to make sure that this.  
specific thing or this specific workflow only happens if all of those stages are completed without any problems. So this is also one of the architectural or interaction way that we could implement in the agentic workflows with the human.  
In the loop, where we could utilize this kind of a multi-stage workflow.  
So, with all of those things in mind, they are could be different, different.  
use cases or scenarios where we could use these kind of patterns to make sure that.  
We only burden the human with only the things it needs and we make sure that we go through a human when there is a risky process or risky step.  
So I won't go through all of these independently. You can get the idea of what these kind of scenarios happens and what kind of patterns we can use. And we can use some kind of best practices as well. So we could always set a timeout.  
We are we get auto approval, auto reject based on the use case or the based on the business case scenario. And we could use metadata.  
to let the reviewer know what are the basic things, kind of giving a human reviewer a summary of what are the basic things and what are the basic insight into what is this task so the human could go through it quickly and promptly.  
Without 10 days.  
Then, we could, when it comes to action, just without writing the generic actions like approve, reject, or request changes, we could write domain-specific actions, write, send reminder, wave, escalate, likewise, to make sure that reviewers can effectively.  
and efficiently analyze those tasks and make sure that humans can promptly attend to those tasks without any ambiguity or any kind of problems or any kind of unclearness.  
And we can name tasks for humans in a human-centric way.  
Like this example, we approve 5,200 order for Academy Corp without just going through the workflow oriented bay like order approval, one, two, three, 4, likewise.  
And.\..  
We can use some kind of a coding mechanism, such as survey parent clause for critical task. We make sure that task must complete regardless of state. We could set things such as survey parent clause to make sure that.  
the parent gets its callback correctly. And we could route with participant ID to make sure that the only the reviewer, the intended reviewer, sees the human in the loop task without burdening the others and without kind of leaking the information to other users.  
So with that, I think I've covered the basics of what the human in the loop is, why we would need such kind of a concept or such kind of features within our platforms, and how CNC implement this human in the loop within its platform built in using temporal.  
and how it works and how a simple agent would interact with CNC AI or CN server to create this kind of simple human-in-the-loop task and how a human could interact with those things as well. And we covered things such as interacting.  
interaction flows and some kind of advanced usage patterns or advanced workflows that we could configure with this. So I hope you got a clear idea and if you have any questions or maybe if you have anything to add into the conversation like.  
You guys all have experience with this, even in the client for you as well. Feel free to go do so, and yeah.  
So.  
Any kind of questions or any comments to add into the conversation?  
Mm.

__  
Claudia Dias   __31:54  
Team, if no one has questions, maybe we can wrap up.

__  
Povindu Samarasekara   __31:58  
Yeah.

__  
Claudia Dias   __32:00  
Thank you, Povindu.

__  
Povindu Samarasekara   __32:01  
Yeah, thank you.

__  
Yousuf Mohammed   __32:01  
Thank you, Povindu.

__  
Diyanada Gunawardena   __32:03  
Thank you, Bernadeth. Nice insight.

__  
Poornima Kahatapitiya   __32:04  
Excellent.

__  
Skenos Peniel   __32:05  
Awesome.

__  
Yousuf Mohammed   __32:06  
Eide.

__  
Lahiru Fernando   __32:06  
Thank you.

__  
Skenos Peniel   __32:07  
Eide.

__  
Claudia Dias __stopped transcription

---
