# 14 - Deploying Agents with Data Isolation

> Consolidated training documentation generated from the `Trainings/14 - Deploying Agents with Data Isolation` folder.

## Source Files

- Article- Deploying Agents with Data Isolation.docx
- Transcript.docx
- AI_Agent_Data_Isolation_Context_Guide 1.pdf
- Deploying-AI-Agents-with-Data-Isolation.pdf

---

## Article- Deploying Agents with Data Isolation

# Deploying Enterprise AI Agents with Secure Data Isolation
As AI agents become more autonomous and deeply integrated into enterprise systems, organizations are facing a new challenge: how to unlock the value of AI-driven automation without exposing sensitive data, systems, and tenant environments to security risks. During the recent training session on “Deploying Agents with Data Isolation,” the discussion focused on how enterprises can build scalable, compliant, and secure AI agent platforms by embedding strong isolation mechanisms directly into their architecture.

The session explored how modern AI agents differ from traditional applications. Unlike conventional systems that follow predictable workflows, AI agents are dynamic. They can reason, maintain memory, access APIs, execute tools, review documents, and interact with cloud services autonomously. This creates significant opportunities for automation and productivity, but it also dramatically expands the attack surface for enterprise systems.

The training content emphasized that enterprise AI agents require runtime-aware security models, where isolation exists not only at the application layer but across memory systems, APIs, orchestration layers, vector databases, execution environments, and observability systems.

## Why Traditional Security Models Are No Longer Enough

Traditional application security models were designed around predictable workflows and static access controls. However, AI agents operate differently. They dynamically access data, tools, and services at runtime, often making decisions autonomously. As highlighted during the session, static access control lists alone are no longer sufficient to secure these environments.

Instead, organizations now require contextual and runtime-aware security enforcement mechanisms that include:

- Isolation boundaries
- Observability and auditing
- Policy-driven execution
- Scoped access controls
- Runtime validation

The supporting guide reinforced that enterprise AI systems must integrate governance and compliance directly into AI platforms rather than treating security as an afterthought.

## Why Data Isolation Is Non-Negotiable

One of the key themes of the session was that data isolation is no longer optional for enterprise AI systems. Without proper isolation, organizations risk:

- Cross-tenant data leakage
- Unauthorized memory access
- Compliance failures
- Sensitive data exposure
- Long-term reputational damage

Data isolation ensures that information from one tenant, customer, or user never becomes accessible to another without proper authorization. This applies not only to databases but also to vector stores, memory systems, API credentials, orchestration layers, and execution environments.

The session introduced four core isolation principles:

1. Least privilege access
2. Context scoping
3. Ephemeral execution
4. Auditability and observability

These principles create the foundation for secure AI agent deployments.

## Understanding the Enterprise AI Threat Landscape

The session explored several critical security threats that modern AI systems face.

### Prompt Injection

Prompt injection was identified as one of the most dangerous attack vectors for AI agents. Malicious instructions embedded within retrieved content can manipulate an agent’s behavior, override system prompts, or attempt to access unauthorized information.

The training guide explained that runtime-aware isolation significantly reduces the blast radius of prompt injection attacks by enforcing strict boundaries around tools, memory, and execution contexts.

### Memory Poisoning

AI agents frequently maintain long-term memory and contextual history. Improperly isolated memory systems can allow one session to contaminate another, particularly in multi-tenant deployments.

To mitigate this, the session recommended:

- Namespace-isolated vector stores
- Tenant-scoped memory systems
- Memory expiration policies
- Strict session boundaries

### Over-Privileged Agents

Another common enterprise mistake is assigning excessive permissions to AI agents. The session used the example of an email agent that only needs permission to send emails but is instead granted full mailbox access.

The recommended approach was to implement least-privilege access and just-in-time credential issuance, ensuring agents receive only the permissions required for a specific task and duration.

### Cross-Tenant Leakage

Cross-tenant leakage remains one of the most serious risks in shared AI environments. Shared memory systems, logging pipelines, or vector stores can unintentionally expose customer data if tenant boundaries are not consistently enforced across every layer of the architecture.

The training repeatedly stressed that isolation must exist at every layer of the platform, not just within the application logic.

## Isolation Architectures for Enterprise AI

The session described isolation as a spectrum ranging from logical isolation to full hardware-level isolation. Different industries require different levels of protection depending on the sensitivity of the data being processed.

### Logical Isolation

Logical isolation uses software-enforced tenant boundaries such as:

- JWT tokens
- Tenant-aware APIs
- Scoped access controls
- Role-based permissions

This model is lightweight, scalable, and cost-effective, making it suitable for many SaaS applications. However, implementation bugs can completely compromise the isolation model if not carefully designed.

### Container-Level Isolation

Container-level isolation introduces stronger runtime boundaries using technologies such as Kubernetes namespaces, isolated network policies, and ephemeral containers.

Each tenant operates within separate namespaces while still accessing shared services through controlled boundaries. This significantly reduces runtime contamination risks between tenants.

### Hardware-Level Isolation

For highly regulated industries such as banking, healthcare, and government systems, hardware-level isolation becomes essential. The session explored trusted execution environments (TEEs), which use encrypted memory regions to protect workloads even from the host operating system itself.

The guide further explained that TEEs isolate sensitive execution environments from cloud infrastructure and operating systems, making them ideal for confidential workloads.

Although hardware-level isolation provides the strongest security guarantees, it also introduces higher operational costs.

## Multi-Tenant AI Agent Design Patterns

Enterprise AI platforms must treat multi-tenancy as an architectural concern from the beginning. The session outlined several critical requirements for secure multi-tenant deployments:

- Tenant identity propagation
- Isolated memory systems
- Scoped tool access
- Rate limiting
- Audit logging
- Session cleanup
- Namespace isolation

Tenant identity must propagate consistently across:

- API gateways
- Agent orchestration layers
- Tool execution systems
- Memory stores
- Audit systems

If the tenant context breaks at any stage, isolation fails.

## Protecting Agent Memory and Vector Stores

Vector databases introduce unique security challenges because embeddings themselves can reveal semantic relationships between tenants. The session emphasized that each tenant should maintain isolated namespaces or collections within vector databases.

Cross-namespace searches should never occur without explicit authorization.

Similarly, memory systems must remain tenant-scoped to prevent session contamination and unauthorized access to contextual history.

## Tool-Scoped Isolation

AI agents often interact with external tools and APIs. The training highlighted the importance of dynamically scoped tool access, where agents can only invoke tools explicitly authorized for their tenant and role.

This helps prevent:

- Privilege escalation
- Unauthorized actions
- Confused deputy attacks
- Unnecessary exposure to sensitive systems

Tool orchestration systems should evaluate tenant context, permissions, and entitlements before executing any tool request.

## AWS AgentCore, Bedrock, and Trusted Execution

The session also explored how cloud providers are embedding isolation primitives directly into AI infrastructure.

AWS AgentCore was presented as an orchestration platform that combines:

- Memory management
- Sandboxed execution
- Observability
- Scoped execution environments

Meanwhile, Amazon Bedrock supports secure multi-agent orchestration through:

- Scoped IAM roles
- Tenant-aware execution
- Isolated knowledge bases
- Partitioned storage
- Tenant-specific model contexts

The training also demonstrated how AWS Nitro Enclaves provide hardware-isolated execution environments for highly sensitive workloads, where memory remains encrypted even during runtime.

## Governance, Compliance, and Observability

Beyond technical implementation, the session strongly emphasized governance and compliance.

Organizations deploying AI agents must account for regulations such as:

- GDPR
- HIPAA
- SOC2
- CCPA/CPRA

This requires:

- Strong access controls
- Auditability
- Traceability
- Runtime monitoring
- Security validation

Observability was described as a critical component of secure AI systems. Every agent action, tool invocation, and response should be logged in a tenant-separated and tamper-resistant manner.

Without observability, organizations cannot confidently validate whether their isolation mechanisms are functioning correctly.

## The Importance of Isolation Testing

The session concluded with a discussion on red-team testing and security validation. Isolation mechanisms cannot simply be assumed to work; they must be continuously tested using:

- Attack simulations
- Automated validation pipelines
- Security regression testing
- Runtime anomaly detection

As highlighted during the session, “Isolation without testing is only a hypothesis.”

## Final Thoughts

The rapid rise of enterprise AI agents is transforming how organizations operate, automate workflows, and interact with business systems. However, the same capabilities that make AI agents powerful also introduce significant security and compliance risks.

The training session made one message very clear: isolation is the foundation of trustworthy enterprise AI systems. Secure AI deployment requires layered isolation across memory, orchestration, runtime execution, storage, APIs, and infrastructure.

Organizations that embed isolation, observability, and governance directly into their AI architecture will be far better positioned to scale AI safely, securely, and compliantly in the years ahead.

---

## Transcript

__Agentri Training (Physical session)-20260515\_093137-Meeting Recording__

May 15, 2026, 4:01AM

56m 48s

__  
Claudia Dias __started transcription

__  
Roshan Panditha   __0:04  
Hope you guys can see my screen, right?

__  
Claudia Dias   __0:08  
Yeah, can see.

__  
Roshan Panditha   __0:09  
All right. Yeah. Good morning, everyone. So thank you for joining for today's session. So today we are going to explore how enterprise AI agents can be deployed secretly using a strong data isolation. So as AI agent become more  
autonomous now, they gain access to sensitive system, APIs, databases, so and so, and also user context asset, right? That creates enormous value, but at the meantime, it's a significant security risk.  
Right, so in this session, so what we are going to do is like to see how organizations can build scalable, compliant and secure AI agent platforms with data isolation. I'll walk you through some of the.\..  
practical scenarios as said. Sorry, like I was planning to do a small demo also due to time constraint. I'll just show you guys how those things are implemented in the industry level.  
You know, with the in the industry, so let me move on with the next slide.  
Yeah, so yeah, this is the agenda for today. So, first we will talk about the the agent revolution, then why data isolation matters, then the threat landscape, and also the isolation architectures we can utilize within the within our projects and also multi-tenant patterns.  
and also how we can do the hardware level isolation and also platform deep dive. So that's what I was mentioning, like I was planning to do a demo with AWS and Vidar. And the next one is the governance and compliance and also what we could do.  
next in our projects. So move on to the next slide.  
Yeah, so I just added this slide because we have some interns as well, so.\..  
So, AI agents are fundamentally changing enterprise software systems, right? So, unlike traditional applications, like AI agents are autonomously and autonomous and capable of multi-step reasoning, and they can access API, execute code, review documents, so.\..  
And interact with the cloud services, and so, like, there are so many applications which we can implement with these AI agents, right? Of course, this creates a powerful, autonomous opportunity for organizations, but at the meantime, we dramatically expand the.\..  
the attack surface when it comes to security.  
So yeah, this is just the high level, like what is an AI agent? So basically agents must, like, it's more than the chatbot now, right? It combines recently memory workflow tools and external integrations currently, and also agent can maintain context across sessions and execute.  
task autonomously. And of course, they can also access sensitive enterprise systems and business data if you are not doing the data isolation properly, right? And also, because of these capabilities, the strong security boundaries become essential. That's why.  
We need to think about how we can do the isolation.  
for that particular agents. So moving on to next.  
So, this is just a high level view, the how the agent adaptation search until now. So, so organizations across industries are rapidly adopting agents. Of course, we as also we.\..  
Uh, adopting AI agents for our workflows as you know, right?  
So.  
Let's move on. Yeah, now let's see what are the isolation gaps we have and also why traditional security falls short with the AI implementations. So the traditional application security models.  
assume predictable workflows, right? But when it comes to AI agent operates, it operates very differently and because they are dynamically access data and tools at runtime, right? And static access control lists are no longer enough when it comes to the AI agent.  
Security.  
where we now need the contextual and runtime aware security enforcement aspect. So this includes the isolation, then the observation, and also policy-driven execution.  
So, next is why data is non-negotiable.  
So, basically, the isolation is not longer option for enterprise AI system, like almost all the system must have this isolation implemented in different layers. Like, I'll walk you through what are the layers we can, what are the layers and how we can implement those things in that relevant layers, and.\..  
Of course, without proper isolation, organization risk, cross tenant leakages and compliance failures. And also, even a single security incident can damage customer trust and their brand values, right? Pay more permanently. So we have to be very careful when we do this.  
And also the isolation, of course, the isolation protects the user data and also business values and the business data, and also enterprise ecosystem, and.\..  
Moving on.  
Yeah, let's see what is exactly we call data isolation in agent AI. So, the data isolation means ensure the information from one tenant, like, you know, like tenant never become access to another tenant, like.\..  
basically like we are not exposing any unnecessary data for that relevant.  
a person who is going to access that, right? Or an agent. So this applies to memory, also the vector databases, API credentials, and execution environments. And also the agent continuously move across systems and data sources nowadays based on the client requirements. We have to implement in that.  
type of flows as well, right? So therefore, the isolation boundary must exist across the entire architecture. So this is a bot neck. It's a technical requirement and also at the meantime, it's a governance requirements as you know.  
Yeah, so there are a.\..  
Four cross isolation principles. So the first principle is least privilege access. I think most of us utilize this in most of our projects. And also the next thing is the context scoping. So basically what happens is for each invocation, we will have a boundary.  
When we are retrieving the, and also the response responding all those, you know, responses, so it it it will have a context window as a boundary.  
So the next one is femoral execution, so no persistent state leads between sessions. And the next one is the audit and observability. This is very important when it comes to the isolation. So the every data access is logged and attribute and attributed and reviewable.  
It should be viewable as sale.  
And the also this will help us to audit and ensure every actually remain like recorded, and also it's pretty much give us the access to backtrack what exactly happened, and also that tracing.  
Backward, right? So.\..  
Yeah, so next let's see what are the threat landscape.  
and what could go wrong when it comes to agents. So basically this slide highlight the major attack vector targeting AI agents, right?  
So we can see the prompt injection. That's one of the.\..  
Basically, prompt injection, agent behavior, using malicious instructions, right? And also, the next thing is the memory poisoning.  
So it contaminates the long-term memory system of that agent and also next you have the cross tenant leakage exposes the one customer data to another customer. So that's one.  
Major threat, and also the next thing is the understanding the these risks is the first step forward security architecture design, so, so we.\..  
Basically, we have to understand what exactly happening in these four threat landscapes, and we have to see how we can omit all those security risks and properly maintain the isolation.  
So let's see what is except the prompt injection. Oh, sorry.  
So, the uh.\..  
is one of the most dangerous attacks in AI agent systems. Basically, the malicious instruction hidden inside the retrieved content can manipulate the agent.  
So, the attack attempt to override the system prompt and change change agent behavior, and also the this is where the isolation comes to picture, right? So, the isolation reduce blast radius if you have any propagation issue as such.  
And, uh.\..  
Also, the strict runtime boundaries, if you can implement the strict runtime boundaries, of course, you can prevent unauthorized access to sensitive system also within that. So I have added some examples when it comes to how the direct condition.  
could happen in a prompt and also how the indirect injection we are a tool could happen.  
Moving on to next.  
So then the second one is the memory poisoning.  
So.  
Of course, the AI agents often maintain a long-term conversation in memory, right? So of course, if memory is shared incorrectly, one session can contaminate another session. So this creates a serious risk in multi-tenant deployments.  
If you have a multi-tenant environment, of course, this will have a lot of.\..  
You know, see this risk of the exposing all those data within the tenants as well. So, there are some methodologies and the techniques we can utilize, so the name space isolation, vector databases, and the memory expiration policies we can implement for those as for those kind of scenarios.  
And also that will help us to mitigate those critical issues.  
We need that agent.  
And also, we have to make sure that the memory system must always remain tenant-scoped, because, yeah, of course, due to some client requirements, so, like, they might ask us to maintain one single, you know, storage for a 10.  
multi-tenant environments and in order to reduce the cost of their deployments and so on, right? But as architect, as engineers, we have to always make sure that we propose them and maybe let them know what are the actual risks.  
Could happen, yeah, beat that.  
So the next one is the over privileged agents and credentials. So one of this one of the biggest enterprise mistake is giving agent exclusive permissions. So and basically an agent that need.  
to send, well, let's take one example, like we have an agent that need to send one email, like it's an email agent, so whenever we want to send an email, we can give a, like the basic context, what we are supposed to send in that email.  
And so the agent, what it has to do is like it has to.\..  
Generate the body of that email and attach the relevant email address and send it to that relevant person. If you are maintaining an agent as such, as example.  
It's a common, like there's a common mistake where most of the time we will give the full mail access to that, so that's very risky when it comes to the security part, right? So that's why we have to make sure that we are giving only the relevant.  
permissions and also we have to make sure that we are giving that permission dynamically and also for that relevant scope only for the relevant tasks.  
So, we can utilize something like a just-in-time credential assurance, like it's a golden standard which utilizing the industry asset. So, basically, this radius the blast radius during the security incidents when it comes to the.\..  
the privileged agents.  
Moving on.  
So the next one is the cross tenant leakage.  
So, yeah, this is one of the examples what I have given here. So, so basically this demonstrate how cross-tenant leakage happen in a shared environment. So, we have a tenant and tenant B, so we have those PIIs, you know, both tenant and tenant B.  
Right.  
So we each tenant, of course, we have to make sure that we are not.  
leaking any of the information what tenant is having to tenant be right? That's the basic idea of.\..  
The cross leakage, right? So, the shared vector store and shared memory and shared log logging pipeline, if if you're having something as such, of course, that will create a risks, and also it could.  
initiate this type of cross tenant leakages and also the if tenant boundary are not enforced consistently and of course the sensitive data can leak the asset. So this is like one of the  
The common isolation failure often happen because of the implementation gaps. So that's why the isolation must exist at every architecture layer. So most of the time you will think, no, it should be an application layer or a, you know, the.\..  
Infrastructure layer, so, and so, like, there are a couple of layers, right? So, I'll show you what exactly I was talking about in this slide in the in a future slide, so I'll move on.  
This slide.  
Yeah, so let's see the isolation architecture.  
So, isolation exists on a spectrum from logical isolation and to a hardware isolation to awareness. Like, it's not only the logical isolation that what we are currently doing, right? Of course, we have to think about the hardware isolations also based on the domain.  
As example, like if we take an example like a bank or a like a healthcare provider, of course we have to have a multi-level isolation implemented, starting from the logical to the hardware isolation asset, because we are working with.\..  
Lot of sensitive information and PDIs in that, right?  
When it comes to the logical isolation, like, it's very fast and it's very lightweight. And of course, it's cost effective also, like, due to that, most of the applications will begin with the logical isolation at first, but.\..  
There are some situations where we have to have the control level isolation also, which provide stronger runtime boundaries.  
Uh.\..  
in our applications, right? And the next one is the hardware level isolation. So this delivers the highest security assurance for the entire product and the lifecycle of that product. So the most enterprise deployments combine multiple layers together, especially with like the larger products.  
Of course, they utilize these three layers together, and they do the isolation for each layer.  
So I'll start with the logical isolation. So when it comes to logical isolation,  
This uses software enforced tenant boundaries, so we can utilize JW token carrying tenant context throughout the system, and like the API validation with the tenant permissions before every action.  
So, and so, like, there are a couple of methods and implementation for what we do in applications, right?  
So, the main advantage of this logical isolation is like this scales very well for SAS environments.  
But however, like implementation, if you have implementation bugs, of course, this can completely break the isolation model because we have only one layer. We are basically working with the top layer of the application isolation practices, right? So.  
Here are some of the examples, like we can, it has an tenant ID, the J.W.T. token, IDC token, character and claims, so and so.  
Like that. So the next level, let's discuss about the container level isolation now. So this is one of the most practical approach for enterprise AI systems. So each tenant can run inside separate communities namespace.  
and dedicate security and network policies improve in the improved runtime security secured and runtime secured environment. So main advantage is the ports reduce long new state contamination risk in this level.  
And also, this creates a strong operational boundaries between tenants as it.  
So as you can see now, we have the tenant A with one namespace and also tenant B with one namespace, right? And also, of course, we have the shared services where both tenant can access.  
based on that, right? But with this isolation, what we do is the tenant T cannot access any of the resources from the tenant B and also.  
Bøe.  
How that the boundary control implement for this yard service name services Hasith?  
Next, the third layer.  
This is about the hardware level isolation. This is something we are not that familiar with, right? Because we do not get to work on this blade, right? But for the highest regulated industries,  
And for those kind of industries like hardware level isolation become essential. So, and also the trusted execution environment projects workloads using encrypted memories. And also even the host operation system cannot inspect sensitivity like that's the level.  
But they have implemented this isolation. So basically, even the host operating system cannot inspect sensitive data in a sense like you can imagine like how strict that isolation is in the hardware level, right?  
And this is very critical for financial systems, as I mentioned, like especially for banks, then the healthcare systems, and of course the government, governments like.\..  
Like, let's take one example as US. So they must be having this level of isolation when it comes to government workloads as well.  
So the main advantage of this is the hardware isolation provides the strongest level of assurance. So that's one of the good things. But the main advantage of this is this is very costly.  
So that's why most of the enterprise, like Microsoft, AWS, or Google, they do have this level of isolation.  
Because they have to maintain that to, you know, in order to.  
You know how their brand names and, like, in order to make it more secure for their products.  
So, next is the.\..  
Isolation trade-offs, so as you can see.  
So, every isolation strategy in all the trade-offs, right? So, so the logical isolation is cheaper, as you can see.  
But 20, and also you can see the secret level is medium, cost is low, but the scalability, of course, it's high.  
and generally it used in general SaaS applications. When it comes to container pods, content pods, so the security level is high, cost is medium, and the scalability is high, the asset. And we can new trace this for multi-tenant SaaS applications, as example. And of course, we have the VM isolation also.  
that I'll, I think I have a slide for that also, like in that.  
Security level is very high and now you can see that cost is high and scale bit medium. As I mentioned, the hardware one is the most costly one where the financial, governmental, healthcare, those type of organization do use this.  
isolation approach.  
So the next one is.  
A multi-tenant AI agent pattern.  
So, multi-tenancy required requires architecture first thinking, so each tenant need isolated memory and isolated tools and isolated data boundaries, and the security cannot be treated as an, you know, afterthought.  
when it comes to this pattern. And also the tenant context must propagate across every layer of the platform.  
And also, this is essential for building trustworthy enterprise CI systems as fit.  
So.\..  
These are the server requirements for multi-user agent deployments.  
One second.  
Yeah, so these are the seven critical requirements for secure multi-tenant deployment. So parent identity propagation must exist at every layer. That's one thing we have to have in our mind. And also the tool permissions must remain scope.  
To a parent context.  
And also the memory name spaces and the rate limits, audit logs, and session no tear down, and all those things are essential in multi-user agent deployments, and also missing any of these requirements.  
So, of course, it will weaken the overall isolation model we are going to be right, so we have to make sure that we are implementing that isolation model in these each of these layers.  
So that next is, yeah, tenant context propagation.  
So.  
Yeah, so the tenant identify, I mean, tenant identity must propagate consistently across the platform. This.\..  
includes like the API gateways, then the orchestration, tool routes.  
Memories roles and the audit systems, so and so like.  
those things and if that chain breaks at any stage, of course the isolation will fail, right? So as you can see, for each stage.  
We have this JWT claim for the API gateway, the agent orchestration. We are maintaining a tenant tidy as the isolation.  
A key there, and also for two routes we use a scope target data layer we have the RLS policies, then for memory we are utilizing namespace keys.  
And it comes to auditing loggers. We have those log entries. So as you can see now.  
We have these layers.  
Uhh.\..  
Every layer will have its own isolation mechanism.  
So, the next is the.\..  
Isolate how we can isolate vector vector stores. So basically this is how we can protect the agent memory.  
when it comes to the isolation. So the vector databases introduce a unique security challenges, of course, like embedding can reveal semantic relationship between tenants when you're doing the embedding, right? That could happen. So each tenant should have isolated names with the so collections.  
If you think about the tenant isolation or the isolation mechanism, so we had to make sure that the cross namespace search should never occur without any authorization. So that's the main objective of.  
having this type of isolation, like we have to make sure that we are not doing any cross namespace searches without having the proper authorization of that relevant request. And of course, the vectors from must always remain tenant scoped if we are.  
Bring a proper isolation.  
So, the next is the.\..  
Tool-scoped isolation, so, so this is like.\..  
This must follow strict level privilege principles.  
So when it comes to that, like agents should only access tool allowed for their tenant and the relevant role based on the roles. So, and also the, we have to make sure that the dynamic tool manifests are minimized in our.  
Access like when we are giving the access to those.  
tools and also we have to make sure that we reduce the unnecessary exposure for those.  
Dynamic tools and this dynamic tools.  
in order to make sure that we have the isolated environment. And also, of course, this prevent confused DPT attacks.  
And, and privilege escalations, and also the secure tool frustration is critical in this enterprise environments, so.\..  
Yeah, you can see like how.\..  
At least one example, so we have the agent orchestrator here, so which they will do the requests for those tools, and what the scope resolver does is they clearly evaluate the tenant context.  
And wrote the entitlement.  
Of the request, and based on that, it will see that the the read tools, write tool, or execution tools, you select the relevant tool, and in the meantime.  
They will have that, you know, tenant specific crawl defined for each tools here.  
So you can see these permission metrics there, right? Yeah, this is only way how we can do the scoping, scoped isolation.  
Yeah, moving on. So this is about how we can do the hardware isolation.  
and trusted execution, how we can implement the trusted execution environments. So when the software boundaries are inefficient, of course, we have to go for the hardware layer or the security layer as well, right? And also the trusted execution environment creates encrypted.  
Runtime enclaves.  
And also the sensitive workload execution, execute securely inside protected memory regions. So this is more applicable for those cloud services like what we use like HR, AWS, digital loads and so on. So like they do have this type of hardware isolation implemented.  
within their services.  
So, main advantages, this significantly reduce insider and infrastructure level risks. And of course, hardware isolation is increasingly important for enterprise CIA systems as well.  
Yeah, so let's talk about what?  
Is the trusted execution environment for AI agents? So, trusted execution environment protect agent execution at the hardware layer, as we all know now, so the memory when it comes to the the memory layer.  
it's remained encrypted even during the runtime. So whatever the transactions are happening between the memory and the application, it will be encrypted. And also the cloud providers cannot directly inspect those enclaved.  
Memory at all, because of the encryption layer, so this makes the the trusted execution environments ideal for healthcare, again, banks, and of course.  
For confidential works like, you know, military, so and so, like there are so many domains.  
where this can be utilized.  
So they provide an extremely strong isolation guarantee. That's the beauty of this type of environment.  
Yeah, so.\..  
Yeah, this is about the some of the isolated agent execution in practice, like I have taken the AWS Nitro for this.  
So this provides like runtime isolation, like isolated runtime environments for sensitive workloads. And also, Clave has no persistence storage and no external network access when it comes to that layer. And also, the sensitive operations happen entirely inside.  
The that that enclave, so that's totally isolated with that, and the only validated output are returned to the external systems, so of course this minimize the exposure and.  
The street.  
This is strengthening our compliance posture as field, right?  
So, here you can see one example.  
So we have EC2 parent instance here. So we have a parent application and also parent toys and the IM roles.  
So, we have this partition where we will be utilizing this local restock channel to connect with. So, this is work as only work as the the communication channel for this now. So, inside this, we have this agent runtime, totally isolated.  
And also, at the meantime, we have this KMS encrypted data where it's saying in memory.  
Only one.  
So, next.  
Yeah, so yeah, I wanted to do a small demo, but.\..  
We have another 20 minutes, so I'll walk you through the slide and I'll give you those. I have prepared a PDF also for you guys, so I'll share that in the chat so that you guys also can try it out. And so this is about the.\..  
The A.W. is Agent Co and Bedrock.  
So.\..  
So, basically, the cloud provides providers are now embedding isolation primitively directly into AI infrastructure, right? So, the AWS agent code and the MSN bedrock provides scoped execution and tenant-aware orchestration.  
So, it's these platforms give us that feature, and also they also include memory management and observability capabilities by default, and also this radius implementation. Basically, there is implementation burden for us as developers.  
And also, the enterprise-grade security become easier, and it's easy and operational with these two tools, so.\..  
Let's move on, so, so this is about the AWS agent core. So, so agent core, it combines orchestration, memory management, and secure execution, and also the tool execution occurs inside the sandbox environment.  
when it comes to the agent core and also the audit streaming remains immutable and observable.  
And also, these allow organization to deploy agents with strong infrastructure level isolation, so.\..  
Because of these features, it reduce operational complexity for enterprise teams. So as you can see now, we have the AWS agent core, that's the orchestration layer. And also we have some tool, we have the tool execution sandbox here.  
And which will invoke those, you know, lambda per invocation, and also, at the meantime, we have those identity and layer asset, where we have the Cognito, where it will utilize the session scoped IAM roles to do that, and it.\..  
to utilize the memory store with the DynamoDB scoped one and the tenant key DynamoDB tables will reside in that.  
And when it comes to audit audits and observability, so we have the CloudWatch and the CloudTrail, so of course those are mutable and audit streams, so we we that's what we can utilize.  
So, the.\..  
I'll show how the current isolation.  
how we can implement standard isolation in Amazon Bedrock with multi-agent environment now.  
Uh.\..  
So, so basically, this slide demonstrate how the bedrock supports the secure multi-agent orchestration, and.\..  
Scoped IM role in force tenant permissions as you can see. So let's take from the top. So we have the supervisor agent involved with the.  
routes task to a specialized sub-agent. So basically we have the handoffs implemented here, right? So, sorry, so we have the sub-agent one, sub-agent two, and sub-agent N.  
So, for each sub-agent, we have the scope IM execution role added.  
So, we have the like tenant ID, SQL tenant date, and we tenant in as such, right?  
For each data, we have the knowledge base.  
where the partition, we have the partition per tenant using SD prefix based isolation here.  
Similarly, we have the action groups for tenant.  
parameterized one and also the models, these modeling locations. So this will invoke bedrock models with ten specific context as you can see.  
Yeah.  
So this is about the multi-agent orchestration.  
Yeah, there are some patterns which we can utilize.  
Especially the code patterns, like either to implement this state in isolation, so, so the first one is the the session token.  
With the tenant scope, so essential token should contain tenant scope and permissions.  
And the next thing is the scope tool invocation, as we discussed earlier, so it must validate tenant context before executing that tool calls, and the third one is the the namespace scope memory writes, so the memory write always should.  
Give me namespace scoped.  
Uh.\..  
And the secure controls should be tested continuously, like any other product feature. What we do in order to realize, that's something we have to do.  
Having our mind.  
Yeah, when it comes to isolation, that the the AI and data governance also come into play right there.  
We have to always make sure that we have the proper governance mechanisms when we are doing the agent implementation with isolation.  
So.\..  
Let's take the.\..  
The first one is the data classification for agent workload.  
So not all enterprise data requires the same level of protection, of course. Like it can vary depending on the client requirement. But the public information must be like, let's assume now the public information may be widely used in a specific domain. Like maybe let's take.  
A.\..  
Uh, the healthcare system or something, as a.\..  
example. So we have to make sure that we are regulating all those confidential data.  
And also we have strict controls and approval processes implemented for this.  
And also the classification should drive access policies. Of course, we have to have the access policies and runtime behavior. And also at the meantime, we should enforce the security and also auditability also into the same implementation.  
The.  
So, when it comes to that, uh.\..  
There is something called row level security. So row level security enforce tenant isolation directly at the database layer. So even when agent query, she had the database or policies, databases or policy.  
Of course, the policy district, the visibility of that particular records with this.  
So the dynamic masking.  
Of course, we can utilize the dynamic masking also.  
in that flow which hide sensitive field from unauthorized users. And also there is one more thing called like we can define some actors. Like if we have a system where we are highly utilizing PIIs or any of the sensitive data, of course we can introduce.  
some when we are doing the actual call from the application.  
We will be utilizing the actual PIIs like all those data right in order to.  
Transfer that particular request to the agent, but we can introduce a new level or a new layer within the other application where we can have the predefined actors and predefined, you know, actions or similar scenario type of thing in the database where we will not be.  
utilizing the actual data, we will be utilizing the mapped actors and all those scenarios to be passed to the agent. So the agent will not have the actual data at all. So that's one of the.\..  
the secure way how we can utilize this the row level security.  
How we can implement the low-level security currently, to be honest, like we also currently is doing some research on that in order to implement, because we are in the we are working in the legal domain.  
So that's something pretty interesting. I think that's something which we have to look into going forward as well.  
So, these are the some of the basic examples where we can utilize the row level security flow and the dynamic data masking flows. Additionally, I was talking about the actors and those similar scenarios, but we can map together with the actual, you know, prompt or the request from the application.  
Play Erik, so those are few of the things.  
We can implement in order to mask those PIIs for the agent.  
Yeah, next is the the regulatory review rise for agent data isolation. So, basically, of course, when we are talking about isolation, we have to talk about the review drives also.  
So we have to know about the GDPR, HIPAA and SOC2 and CCPO, CPRA. All those required strong isolation and auditing capabilities, as you guys know. So the organization must approve the access control actually works.  
in the system and also the auditability and the traceability are essential for compliance validation for this type of regulatory and also the regular requirement like regulatory requirements are becoming increasingly  
Really strict for AI systems nowadays, so.\..  
Of course, we have to make sure that our agent.  
Running with proper data isolation.  
in each and every layer which we have discussed today.  
And yeah, this is a general slide which I have added like a.\..  
To show you the the how the observability will work with the isolated the isolated agent, so the of course the observability is the is a critical component of secure AI systems, and also every agent action.  
Tool call and responses should be logged in the.  
In the system, and also log must remain tenant separated and temporary assistant.  
in the system, right? And also the monitoring system should detect anomalies and suspicious behavior of the relevant agents. And also if you do not have an observable system, of course we cannot securely, like we cannot guarantee whether we have done a secure isolation for that.  
Relevant.  
Agent.  
So next quick things like how.\..  
to test whether you have implemented a proper isolation.  
So this is called a red team checklist.  
So, of course, the isolation without testing is only a hypothesis now, right? So.\..  
I think even you guys can check with this type of checklist whether you have implemented the proper isolation mechanism in your projects going forward. And of course, this include  
several attack simulation tests and automated secure gates as well.  
So, I'm not going to go on a detail due to the time constraints what I'm having at the moment, but I'll share a document with you guys.  
Yeah, so this is just a reference architecture I which come up with the.  
to like to show you how the production multi-ant agent platform.  
can be implemented.  
So.  
You can notice that the how tenant relation and the orchestration isolation runtime and audit logs work together with this slide. And also the isolation exists across the API execution.  
APIs, execution environment, and other vector stores and observability systems.  
And this layered model has significantly reduced the security risks of breaching those cross tenant, like a cross tenant breaching. And of course, it also improved the scalability and operational resilience asset.  
That is, and the and the operation reliability asset.  
And I think we are almost come to an end of the presentation.  
Yeah, these are the key takeaway of this session, so.\..  
So building isolation into your agent stacks. So there are a couple of things which we have discussed. So as you can see, how the isolation starts at identity and how to choose isolation tier to match data sensitivity.  
How the context, the execution context, eliminate state leads within the agents, and how we can have that namespace.  
So, for vectors, rows, and semantic search respects, like, basically, how we can do the isolation in the vectors, rows, and how we can give the least privileges, privilege to manifest, and how we reduce the blast radius.  
And we discussed about hardware, these, and also the audit - how important is the audit?  
For every agent actions, and also we discussed about how the test translation actually lead that actually.  
Ohh.  
That is, how important is that, and also we can do it as the checklist what I have shared called the direct team checklist in order to check whether we have implement the isolation properly.  
So this is what I wanted to share with you team. Like, if you have any questions, I think I might be able to take one or two. I have 3 minutes.  
All right.  
Claudia, are we good then?

__  
Claudia Dias   __55:59  
Yes, if anyone.  
If I mean they don't have any questions, I guess they are good.

__  
Roshan Panditha   __56:05  
All right, yeah, I share this, they can also I have prepared user, like, as I have only those diagrams and very limited information, I do have a PDF which I have generated through an AI, so I'll send it to you guys.  
All right.  
Okay, thank you, Team.

__  
Claudia Dias   __56:33  
K, thank you.

__  
Roshan Panditha   __56:35  
Yeah.

__  
Claudia Dias   __56:35  
Yeah.

__  
Kamalika Seneviratne   __56:39  
Thank you.

__  
Claudia Dias __stopped transcription

---

## AI_Agent_Data_Isolation_Context_Guide 1

Audience Context Guide – Deploying Agents with Data
Isolation
This document is designed as a companion guide for the presentation “Deploying Agents with Data
Isolation.” It provides additional technical context, explanations, and architectural insights for each slide in
the presentation. The goal is to help audience members better understand the concepts discussed during
the session and provide a reference document they can revisit after the presentation. The document covers
enterprise AI security, isolation architectures, Kubernetes deployment strategies, vector database isolation,
governance, compliance, observability, and production deployment best practices.

-- 1 of 41 --

Slide 1: Introduction
Slide Context
Overview of secure AI agent deployment and why data isolation matters in enterprise AI systems.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 2 of 41 --

Slide 2: Agenda
Slide Context
High-level roadmap covering AI agents, isolation models, security threats, governance, and implementation
patterns.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 3 of 41 --

Slide 3: The AI Agent Revolution
Slide Context
AI agents are autonomous systems capable of reasoning, planning, memory management, and tool
execution across enterprise systems.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 4 of 41 --

Slide 4: What Is an AI Agent?
Slide Context
Modern AI agents combine large language models with tools, APIs, memory systems, and workflows to
automate tasks.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 5 of 41 --

Slide 5: The Agent Adoption Surge
Slide Context
Organizations are rapidly adopting AI agents to improve productivity, automate workflows, and enhance
decision-making.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 6 of 41 --

Slide 6: Why Traditional Security Falls Short
Slide Context
Traditional application security models cannot fully protect dynamic AI agent workflows and runtime
interactions.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 7 of 41 --

Slide 7: Why Data Isolation Is Non-Negotiable
Slide Context
Data isolation protects tenants, prevents leakage, and ensures regulatory compliance in multi-tenant AI
systems.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 8 of 41 --

Slide 8: Defining Data Isolation
Slide Context
Isolation ensures data, memory, and execution contexts remain separated between users and
organizations.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 9 of 41 --

Slide 9: Core Isolation Principles
Slide Context
Least privilege access, context scoping, ephemeral execution, and observability are foundational
principles.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 10 of 41 --

Slide 10: The Threat Landscape
Slide Context
Prompt injection, memory poisoning, over-privileged tools, and cross-tenant leakage are major AI security
risks.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 11 of 41 --

Slide 11: Prompt Injection
Slide Context
Malicious prompts can manipulate AI agents into bypassing security boundaries or exposing sensitive
information.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 12 of 41 --

Slide 12: Memory Poisoning
Slide Context
Improperly scoped memory systems can contaminate future sessions and leak contextual information.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 13 of 41 --

Slide 13: Over-Privileged Agents
Slide Context
Agents should receive minimal permissions required for the task to reduce blast radius.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 14 of 41 --

Slide 14: Cross-Tenant Leakage
Slide Context
Shared memory, logs, or vector stores can accidentally expose tenant data without proper controls.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 15 of 41 --

Slide 15: Isolation Architectures
Slide Context
Isolation can be implemented logically, through containers, or using hardware-level protections.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 16 of 41 --

Slide 16: Logical Isolation
Slide Context
Tenant-aware APIs, JWT tokens, and scoped access controls provide software-level isolation.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 17 of 41 --

Slide 17: Container-Level Isolation
Slide Context
Kubernetes namespaces, network policies, and ephemeral containers improve runtime isolation.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 18 of 41 --

Slide 18: Hardware-Level Isolation
Slide Context
Trusted execution environments and encrypted memory provide the highest level of security assurance.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 19 of 41 --

Slide 19: Isolation Trade-Offs
Slide Context
Security, scalability, and operational cost must be balanced when selecting isolation approaches.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 20 of 41 --

Slide 20: Multi-Tenant AI Agent Patterns
Slide Context
Enterprise AI systems require tenant-scoped memory, tools, APIs, and audit systems.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 21 of 41 --

Slide 21: Seven Requirements
Slide Context
Identity propagation, isolated memory, scoped tools, logging, and session cleanup are essential
requirements.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 22 of 41 --

Slide 22: Tenant Context Propagation
Slide Context
Tenant identity must remain consistent across APIs, orchestration layers, memory, and logs.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 23 of 41 --

Slide 23: Isolated Vector Stores
Slide Context
Embeddings and semantic search systems must remain namespace-isolated per tenant.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 24 of 41 --

Slide 24: Tool Scope Isolation
Slide Context
Agents should only access tools explicitly authorized for their role and tenant.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 25 of 41 --

Slide 25: Hardware Isolation and TEEs
Slide Context
Trusted execution environments protect workloads using encrypted runtime enclaves.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 26 of 41 --

Slide 26: Trusted Execution Environments
Slide Context
TEEs isolate sensitive execution environments from host operating systems and cloud infrastructure.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 27 of 41 --

Slide 27: AWS Nitro Enclaves
Slide Context
Nitro Enclaves provide hardware-isolated execution for highly sensitive workloads.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 28 of 41 --

Slide 28: AWS AgentCore and Bedrock
Slide Context
Cloud providers now provide built-in orchestration and isolation capabilities for AI workloads.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 29 of 41 --

Slide 29: AWS AgentCore
Slide Context
AgentCore combines orchestration, memory isolation, sandboxed execution, and observability.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 30 of 41 --

Slide 30: Amazon Bedrock Multi-Agent Isolation
Slide Context
Bedrock supports scoped IAM roles, tenant-aware execution, and secure orchestration.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 31 of 41 --

Slide 31: Code Patterns
Slide Context
Isolation must be enforced directly in application code and runtime execution paths.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 32 of 41 --

Slide 32: AI Agent Governance
Slide Context
Governance frameworks define policies, compliance, permissions, and operational controls.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 33 of 41 --

Slide 33: Data Classification
Slide Context
Different types of enterprise data require different levels of security and governance.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 34 of 41 --

Slide 34: Row-Level Security
Slide Context
Database-level security policies enforce tenant-aware access restrictions.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 35 of 41 --

Slide 35: Regulatory Drivers
Slide Context
Compliance requirements such as GDPR, HIPAA, and SOC2 shape enterprise AI security design.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 36 of 41 --

Slide 36: Audit and Monitoring
Slide Context
Observability and monitoring are critical for detecting misuse and validating isolation.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 37 of 41 --

Slide 37: Testing Isolation
Slide Context
Red-team testing and automated security validation help verify isolation effectiveness.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 38 of 41 --

Slide 38: Reference Architecture
Slide Context
A production-grade architecture combines layered security and tenant-aware orchestration.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 39 of 41 --

Slide 39: Key Takeaways
Slide Context
Isolation is the foundation of secure and trustworthy enterprise AI systems.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 40 of 41 --

Slide 40: Next Steps
Slide Context
Organizations should assess current deployments, improve isolation, and automate security validation.
This slide explains an important concept related to enterprise AI agent security and scalable deployment
architectures. Organizations adopting AI agents must ensure strong isolation boundaries across memory
systems, APIs, orchestration layers, vector databases, and runtime execution environments.
The concepts presented in this slide contribute to building secure, compliant, and observable AI systems
capable of operating safely in multi-tenant enterprise environments.
Audience members should focus on how the discussed architecture patterns reduce security risk, improve
compliance posture, and support large-scale AI deployment strategies.
Key Audience Notes
• Enterprise AI agents require runtime-aware security models.
• Isolation must exist across memory, storage, networking, and orchestration layers.
• Observability and auditability are critical for enterprise trust.
• Cloud-native infrastructure patterns improve scalability and operational consistency.
• Governance and compliance should be integrated directly into AI platforms.

-- 41 of 41 --

---

## Deploying-AI-Agents-with-Data-Isolation

-- 1 of 40 --



-- 2 of 40 --



-- 3 of 40 --



-- 4 of 40 --



-- 5 of 40 --



-- 6 of 40 --



-- 7 of 40 --



-- 8 of 40 --



-- 9 of 40 --



-- 10 of 40 --



-- 11 of 40 --



-- 12 of 40 --



-- 13 of 40 --



-- 14 of 40 --



-- 15 of 40 --



-- 16 of 40 --



-- 17 of 40 --



-- 18 of 40 --



-- 19 of 40 --



-- 20 of 40 --



-- 21 of 40 --



-- 22 of 40 --



-- 23 of 40 --



-- 24 of 40 --



-- 25 of 40 --



-- 26 of 40 --



-- 27 of 40 --



-- 28 of 40 --



-- 29 of 40 --



-- 30 of 40 --



-- 31 of 40 --



-- 32 of 40 --



-- 33 of 40 --



-- 34 of 40 --



-- 35 of 40 --



-- 36 of 40 --



-- 37 of 40 --



-- 38 of 40 --



-- 39 of 40 --



-- 40 of 40 --

---
