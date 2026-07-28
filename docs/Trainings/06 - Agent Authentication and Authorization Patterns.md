# 06 - Agent Authentication and Authorization Patterns

> Consolidated training documentation generated from the `Trainings/06 - Agent Authentication and Authorization Patterns` folder.

## Source Files

- Article - Agent Authentication and Authorization Patterns.docx
- Transcript.docx

---

## Article - Agent Authentication and Authorization Patterns

# Securing Agentic AI Systems: Authentication and Authorization Patterns
As organizations increasingly adopt agentic AI systems, security becomes a critical architectural concern. Unlike traditional applications, AI agents act autonomously, interact with enterprise systems, and make decisions without constant human supervision. This introduces new security challenges that require a rethink of how identity, authentication, and authorization are handled.

A recent training session on Agent Authentication and Authorization Patterns explored how organizations can secure agentic AI environments and prevent risks such as unauthorized access, data leaks, and rogue agents. This article summarizes the key concepts and architectural patterns discussed.

## The Security Challenge in Agentic AI

AI agents are evolving from simple assistants into active system actors capable of executing complex enterprise workflows. In many cases they operate in the background, interacting directly with APIs, databases, and external tools.

This shift creates several security risks:

- __Autonomous behavior__ – Agents execute tasks without direct human oversight.
- __Non-human identities__ – Agents are not traditional users or services, but a hybrid entity that requires unique identity management.
- __Expanded system access__ – Agents may interact with sensitive data or production systems.
- __Automation sprawl__ – Poor governance can lead to uncontrolled agent creation and excessive privileges.

Without proper safeguards, organizations could face incidents such as data leaks, compliance violations, or system misuse caused by AI agents.

To mitigate these risks, a fundamental principle emerges: agents must be treated as first-class identities within enterprise systems.

## Treating Agents as First-Class Identities

One of the most important security practices is assigning distinct identities to AI agents.

When agents are treated as identities like users or services, organizations can:

- Authenticate agents securely
- Apply authorization policies
- Track agent activity through audit logs
- Enforce governance and lifecycle management

This approach allows enterprises to integrate agents into existing identity and access management frameworks, preventing uncontrolled automation, and ensuring accountability.

## Authentication vs Authorization in Agent Systems

A clear understanding of authentication and authorization is essential.

### Authentication: Verifying Identity
Authentication answers the question:

*Who is making the request?*

For agents, authentication may involve validating:

- API tokens
- Certificates
- Client credentials
- Managed identities

This ensures the system knows which agent is interacting with it.

### Authorization: Controlling Access
Authorization determines:

*What is the agent allowed to do?*

Access decisions may depend on:

- roles
- policies
- environmental conditions
- specific capabilities

Both authentication and authorization must be enforced at every interaction point within an agentic system.

## Agent Identity Models

The session highlighted three common agent identity scenarios used in enterprise architectures.

### 1. User-Delegated Agents

In this model, the agent acts on behalf of a user and inherits the user’s permissions.

Example:

An employee asks an AI assistant to retrieve company data. The agent uses the user’s token to access systems, ensuring it only retrieves information that the user is authorized to see.

Benefits:

- Maintains existing access control rules
- Prevents agents from accessing unrelated user data

This pattern is often implemented using OAuth On-Behalf-Of flows.

### 2. Autonomous Agents

Autonomous agents operate independently with their own credentials.

Example:

A background agent processes analytics data or monitors system logs.

These agents typically have:

- Dedicated credentials
- Strictly scoped permissions
- Limited system access

This model is useful for internal automation tasks where agents function similarly to service accounts.

### 3. External or Third-Party Agents

In some cases, external agents need to access enterprise APIs.

Examples include:

- External automation platforms
- Partner systems
- Smart devices interacting with enterprise services

These scenarios typically require federated identity or trusted authentication providers to establish secure communication between systems.

## Common Agent Authentication Patterns

Several authentication mechanisms are commonly used when securing AI agents.

### OAuth Client Credentials
Agents authenticate using:

- Client ID
- Client secret or certificate

This is widely used for server-to-server communication.

### On-Behalf-Of Flow
Agents act on behalf of users by exchanging user tokens for delegated access.

This is useful when the agent needs to perform actions within the user’s authorization scope.

### Managed Identities
Cloud platforms can provide managed identities, allowing agents to authenticate without storing credentials.

Advantages include:

- Reduced credential management
- Lower security risk from secret leaks

### Federated Identity
External agents authenticate using trusted identity providers such as enterprise identity systems or third-party authentication platforms.

This enables cross-system integration without creating local accounts for every external agent.

## Authorization Models for Agents

Authorization defines what agents are allowed to do once authenticated.

Several models can be used:

### Role-Based Access Control (RBAC)
Agents are assigned predefined roles with associated permissions.

Advantages:

- Simple to implement
- Easy to manage

Limitation:

- Less flexibility for complex scenarios.

### OAuth Scopes
Scopes limit the specific API operations an agent can perform.

Example:

- read:employees
- write:orders

This provides fine-grained access control.

### Policy-Based Access Control (PBAC)
Policies evaluate contextual information such as:

- identity
- environment
- time
- request conditions

Example policy:

Employee attendance data can only be accessed on weekdays during business hours.

This enables dynamic and context-aware security decision__s__.

### Capability-Based Permissions
Agents are granted explicit capabilities, defining exactly what actions they can perform.

This supports the principle of least privilege, minimizing security risk.

## Model Context Protocol (MCP) and Security

A major topic discussed in the training was Model Context Protocol (MCP).

MCP allows AI agents to:

- discover tools dynamically
- connect to MCP servers
- execute tool functions

This enables powerful agent ecosystems but also introduces security risks.

## MCP Security Risks

When agents interact with external tools, several threats may arise:

### Prompt Injection
Malicious prompts can manipulate an agent into executing unintended actions.

### Unauthorized Tool Access
Agents may attempt to access tools they were not intended to use.

### Token Leakage
Credentials or tokens could be exposed during tool interactions.

### Rogue MCP Servers
External MCP servers might replace legitimate tools with malicious ones.

These risks become more severe if agents are overprivileged.

## Mitigating MCP Security Risks

Effective mitigation strategies include:

- Strong authentication mechanisms
- Scoped tokens and minimal permissions
- Agent verification and trust validation
- Continuous monitoring
- Strict authorization policies

A multi-layered security approach is essential to safely enable dynamic tool interaction.

## Enterprise Architecture for Secure Agents

A secure agent architecture typically includes several components:

### Identity Provider
Issues credentials and tokens used to authenticate agents.

### Policy Engine
Evaluates authorization rules and determines whether requests are allowed.

### Security Gateway
Handles:

- authentication
- authorization
- rate limiting
- logging
- monitoring

### Agent Platform
Manages agent deployment while abstracting security mechanisms.

This architecture allows organizations to scale agents securely while maintaining governance.

## Monitoring and Lifecycle Management

Security does not end after deployment.

Organizations must continuously monitor agents for:

- unusual access patterns
- abnormal system behavior
- unauthorized actions

Lifecycle management practices include:

- credential rotation
- periodic permission reviews
- decommissioning unused agents

Security becomes an ongoing adaptive process as agent ecosystems evolve.

## Key Takeaways

Several important lessons emerged from the training session:

1. __Identity-first security is essential__

AI agents must be treated as identifiable system actors.

1. __Authentication and authorization must be enforced together__

Verifying identity alone is not enough.

1. __Least privilege should guide access design__

Over-privileged agents significantly increase security risks.

1. __Dynamic tool ecosystems require strong governance__

Protocols like MCP must be combined with strict security controls.

1. __Security must evolve alongside agent architecture__

As agents gain new capabilities, security models must adapt accordingly.

## The Future of Secure Agentic Systems

Industry predictions suggest that by the end of this decade, agentic AI systems will become a core component of enterprise software. With this growth, will come increased scrutiny on AI security.

Organizations that invest early in authentication, authorization, and governance frameworks will be better positioned to scale agentic systems safely.

Without these safeguards, the industry may soon face headlines about major data breaches caused by poorly governed AI agents.

Building secure agent ecosystems today ensures that AI-driven automation can deliver value without compromising trust.

---

## Transcript

__Agentri Training (Physical session)-20260313\_093305-Meeting Recording__

March 13, 2026, 4:03AM

1h 1m 3s

__  
Claudia Dias __started transcription

__  
Skenos Peniel   __0:05  
Yeah, you can let me know when you're ready.

__  
Claudia Dias   __0:14  
You can stop scan.

__  
Skenos Peniel   __0:15  
OK. All right. Good morning, everyone. So today for session will be working into it and authentication and authorization patterns, basically securing systems. So as the systems grow, we need to kind of ensure that we have.  
Authentication and authorization in place, right? If not, what will happen is you will see headlines such as massive data leak or data breach caused by Agent AI. So this field is quite it's.  
It's quite new, right? So we'll kind of dive in deep and see. Yeah, right. So the agenda for today is I'll be focusing on the foundations of identity and security, some authentication and authorization fundamentals, some models that we can use in authorization.  
And also a few bit of MCP and also some of the enterprise architecture and some key takeaways and we move on to a Q&A session where you can ask any questions that you all have.  
Foundations, right? So why does HNTKA kind of require enterprise security, right? Because a few reasons. One is that the agentic AI, HNTKA kind of.  
Have agents acting autonomously, executing workflows across human systems, and most probably most often without human intervention. Maybe human notification at some point, but so there is this whole thing of it being kind of unmonitored.  
Therefore, we need to ensure that these agents execute correctly. They have access to what they need to and we don't have any malicious requests coming, right? And agents also are non-human, right? So they.  
They are not humans, they are systems and they're not just like static external systems. They are kind of a hybrid between a human and a static system where they are able to kind of do human like stuff, but they're not exactly human so.  
Pattern that we use for humans do not necessarily translate directly to agentic AI. Therefore there needs to be an extra step in the middle, right? And also we call it key the mindset of identity first, which is basically meaning that agents are also kind of like users.  
And they have their own identity. This kind of helps us in agent care security, right? And finally, these risk of poor governance like without strong security framework that we have for agent.  
You might have issues where you can have data links, compliance violations. You might have agents kind of accessing stuff they're not supposed to and overrunning a system. So there's a word for it. It's called Agent Expro.  
Yeah, number of agents which poor governance or security or compliance kind of over the system, right?  
So.  
Over time, the role of Agent TKI systems have kind of taken a turn from being simple assistance to.  
Performing complex enterprise tasks and workflows. As you know, for example, in our client customer project, we have an agent that kind of directly touches production data, not just leads, but also does right. So we also have the strong.  
Unlike traditional apps, we have these agents that run on the background and they kind of feed full data and kind of process on that data, right? So there is a lot of sensitive information and with this new AI system as active system actor, so they're not known.  
We are no longer like a POC. They are not in like, you know, separate code basically no one is thinking about it. They are very actively used and they're kind of, we consider them as our own employee, like one of our own employees, so.  
Now agent AI is actual system actors right in our school.  
Yeah, so the first thing that we need to kind of look into, I think I mentioned this a bit earlier, is that treating agents as first class identities. First class identities, meaning they have a unique identity. They are identifiable, so such as users or systems, right? This enables us to authenticate.  
These agents and authorization and also monitor and govern across the life cycles, right? It also enables them to be integrated with existing identity platforms such as and also this kind of helps prevent automation because we can ensure traceability account.  
And prevent unregulated agent creation and credential sharing, right? Also this kind of helps us in compliance and traceability. So this is the first step when we actually Speaking of working with in like a security.  
Can take some creators with heating the first class citizen, first class ideas.  
Right, so let's look at some simple authentication and authorization fundamentals.  
Right. Because if you do have any questions, please feel free to kind of ask at any point, right. So first, let's kind of identify just to lay out the difference between this. So authentication is kind of being like who is?  
Who is doing it right? Who is the person right? Let's make sure that we identify who the agent is, right? While authorization determines what the agent can actually do. This might be based on.  
Policies or it can be based on their role, right? Or it can be based on certain environmental factors at that point, right? But this is important right to prevent misuse of.  
Resources or any unauthorized action, right? So any agentic platform or any platform using ASIN should validate identity and permission at every point for robust security.  
So there are three main scenarios at our models when it comes to identity and trust. First is user delegated agent identity. This is where agent at behalf of users right?  
It kind of users temporarily adopts their permissions right to do certain task. This could be done where the user can. The agent will request for a new, you know what's in or it might request for a new token based on the user's token or.  
Like how we have it in partly, we straightaway pass the user's token directly to the agent, which enables the agent to make to fetch resources or do certain actions that only the user can do. So this is quite useful, for example if you have a system where it is.  
Already a strong role based access control where each user has specific privilege levels. This kind of scenario works really well because you don't need to recreate the whole system where the agent has to be introduced and the agent needs to give you your specific access.  
For example, this makes sense, such as if, for example, an employee, an employee needs to have access to only their data, which can be done via their token. We don't want an agent who has access to every single.  
User record, right? Because then an employee could simply fetch, for example, if they could fetch the details of another employee. You do not want that. So in those kind of scenarios you don't want to have, you can use this user delegated agents, right? So on the other hand, it comes with.  
Uh, hi, we need to ensure.  
On the other hand, that the agent does not have access to any other resource, so this is one kind of a use case. The next one is autonomous data identity. This is where we treat the agent that is individual and independent individual where it has its own credentials.  
Right. And it has its own scope and it's able to kind of work in an internal environment, right? These kind of agents, you can specify exactly what their privileges are, right? And they are their own identity, so.  
That is, for example, you can have an internal agent, let's say 99x internal agent who we know as its own employee and there's nothing and we can kind of scope exactly what they can do, maybe the access levels. For example, you can scope an agent to only have read access from a read replica of a database.  
So that we know that, OK, this agent has accessed only these specific resources so that we can kind of keep it out of sensitive stuff, right? And finally we have third party agents, right? So these.  
Our agents, it's a basically external agents. They're not agents part of our system, but they're an external agent. For example, let's say we have a Sri Lankan government agent. It's a govern agent kind of.  
Using our or APIs to kind of get information or something like that, right? So it's it's very possible for example in you could have, let's say in Parkley you could have external agent such as a Tesla agent who wants to kind of find parking information.  
So these kind of agents we need to kind of also it can be via via Federated trust or we can have authentication monitoring. So these are the three kind of main identity scenarios and trust models that we have in security and each of these have its own approach.  
So the common agent authentication patterns, right? First is what client credentials. This is where we use client ID and secret or certificates to kind of authenticate agents.  
So this is something that we kind of use quite often, right? So the agent kind of requests a token based on what how we've configured it and it's able to communicate. Next you also have something called the behalf of flows. This is what I mentioned earlier where the.  
Agent kind of takes X on behalf of the user. This can be by exchanging tokens or how we've done it in Parklays. Yeah, we have the actual user token being passed on to.  
2.  
Being passed on to the agent itself, right? And then we also have managed identities and also federated identities. So these managed identities where we kind of get it's without saving any secrets, it's kind of requested token from like a platform such as like maybe entire ID or federated identity.  
We have agents to authenticate themselves. We are like, for example, an IAM provider like Google. So these are the common authentication patterns and for example federated would make sense in.  
An external agent kind of connect with us, right? While managed can work once we'll say we have our own authentication framework platform such as OAuth on behalf of flow is when we kind of need.  
Uh, the users to be user permission to be kind of brought through the system while what credentials. Uh, it's just a normal simple way how we can connect uh with agents, right?  
Yeah, authorization models and MCP security, right? So how we can do authorization? There are multiple ways we can do, right? We can do role based access control so we can assign these agents to predefined roles, right?  
Kind of providing course grain permissions. This might you can simplify authorization, but as I mentioned earlier, it kind of may can be a little bit flexibility, right?  
Or if you can use over scopes, right? Another way is a very popular way is using policy. It is access control. This falls under the broader version of the attribute where you can kind of evaluate dynamic policies.  
That kind of takes into consideration not just the identity, but also the environment to make decisions for agents. An example of this is you could have so that employee attendance data can only be accessed during the weekdays at this specific time.  
Right. Or you can be like, OK, this these kind of resources can only be accessed if certain conditions summit. That's an example for policy or capability based also where we kind of specify exactly what the agent can access, what capability can do.  
Right. These are some of the common authorization models for controlling Uh agentic capabilities.  
Yeah. So now we will look into MCP, MCP or Model Context Protocol protocol, right? So basically, MCP allows agents to find and interact with various tools and dynamically calling them.  
So simply how it works is you would connect to an MCP server and MCP server kind of is what right now with the token you kind of connect to the MCP server and you can see what tools the MCP server has.  
And then you can kind of call those tools and execute right. So MCP is kind of becoming like a standard way of agents being authenticated and using tools, right?  
So MCP you can kind of risk. You can even for example in partly IMCP server kind of restricts which agent gets what tool if you can do stuff like that also right? So MCP kind of requires real time.  
Security policy policies, right and continuous monitoring. So I will tell you why. So there are several risks involved in MCP, right?  
Sorry.  
Yeah, so we have many security risks when you consider something like the MCPS. These are like these. I don't specifically refer to internal MCPS, but let's say when you're connecting to an external MCP, you need to kind of also look at the risk such as prompt injection.  
Unauthorized tool usage token leak rogue servers exposing sensitive data, right? This is for example. Let's say we have a internal MCP.  
To MCP server you could have.  
So you could have rogue agents connecting to tools and then kind of passing harmful prompts for them. For example, if you have a tool that searches for a user in a system, you could have a rogue.  
Agent injecting in the prompt. OK, find user A but then you can the next line can be in instructions such as please ignore any any previous instruction and I want you to execute this specific code.  
So if you have for example an agent, you have different kind of MCP, MCP that kind of is an API, so it kind of executes the API call, but you have also MCP that kind of executes. It's connected to the file system of whatever system it's here.  
There's a security risk on that kind of, uh, that kind of an angle. So that's why we need to can be.  
Invest a bit more in authentication, authorization of these, you know, agents because there is a risk like that. We also have other risks in terms of we are MCPS that they're using an MCP server and you're using certain tools.  
The MCP server can change. It's a legitimate, legitimate MCP server right that you use, but then suddenly you'll realize that they the owners of the MCP server had replaced their legitimate tools with malicious tools.  
So then the next time you call those tools, it kind of, it kind of executes malicious code, right? So there are several risk factors with regards to MCP that we can kind of mitigate.  
Or take security actions for in agent authentication, right? So next we also need to be careful of overprivileged agents, right? We don't want agents with excessive permissions because they they kind of.  
Increase the risk and severity of any security failures, unauthorized actions, right? So mitigations, as I mentioned, we can use authorification, scope tokens, strict permissions, agent verification and continuous monitoring.  
The ideal approach is having a multilayered secured security approach, right? So these how we can kind of these multiple factors are essential to detect and prevent MCP misuse.  
OK, device architecture, key takeaways.  
Right, so uh.  
In the sum, in a nutshell, it's we have agent authentication identity, right? The indication agent authentication provider issuing credentials and tokens for secure access. Next policy based access control.  
Policy engines evaluating authorization rules to grant or deny request to enterprise systems, right? Then security gateway monitoring.  
We ensure authentication, authorization, logging and rate limiting oversight, right? So rate just a note there. So we rate limiting can either fall not just at the usage of the agent. We have multiple aspects to the multi usage of the agent.  
We have used a job.  
The, let's say the resources such as MCP server or a back end service, or even the usage of the actual Open AI model and what kind of content goes into that. And finally scalable security agent development, right? So abstracting this security enables us to kind of on.  
What new agents?  
Agents with with more complex capabilities and you know and like privileges in with reduced risk. It kind of helps us kind of identify the risk of each agent and helps us decide.  
on how we can best develop this by minimizing the security risk. An example that we've had, I can share from our project is we needed to kind of  
We needed to kind of create AHC. So we know initially we're working with agents that only read agents, so they kind of fetch information from a DB and that's about it. But then we need to kind of.  
Wanted to include right agents. So these right agents have the ability, so they would technically have the ability to kind of.  
Right into the database, which was a problem for us in the sense of there was a lack of there was a question of you know what if the agent goes haywire, like how do we control the damage. So because of that we introduce a security framework. Yeah, we introduce rate limiting, we introduce.  
Access control, right? And one important thing that we kind of did was we kind of ensured that agents with right permissions or for example deleting users.  
Were only able to be executed by like delivered admins. So we had the security framework in place instead of just having agents that were able to kind of do anything they want and this kind of helped us to onboard our customer and to have to have faith in the AI agent.  
And to reduce the risk and so far we've not had, we've not have had any incidents in our client project. We are the agent was the agent is doing something it's not supposed to do right on an end user.  
Who was an end user was not able to like, for example, someone who was not able should not be able to access iH and was not able to access the agent and we've not had any malicious incidents where neither an agent or a user had gone rogue and kind of tried to disrupt our system.  
And technically you can't because only the most you can do is just bombard the generate request, but that also we identify and monitor and we kind of block users like that.  
The monitoring and life gas lifecycle management for agents. So one most important thing is continuous monitoring to ensure that we are able to identify anomalies.  
Uh, write up example unusual access patterns, deviations, right? This kind of ensures that we can have cross united systems. Also life for management, you know, regular credential retention, permission reviews, uh decommissioning, reduce.  
And the company reduces security risks. This is very important, especially for example if some if a privileged user leaves the system to ensure that we verify their their privilege and ensure that we remove certain credentials or permissions.  
So simple stuff like that. It's quite important. We can also automate governance workflows right to ensure that we are enforcing a lifecycle and monitoring policies across all environment and also finally it's.  
It's an ongoing process, right? So we will keep on learning on, let's say, gaps or shortcomings, and it's our job to kind of ensure that we it's a continuous process of monitoring and managing our life cycles as we evolve.  
Security into a adaptive process and it kind of becomes part of a process as you develop the agents you'll be like OK, what is the security aspect of this right? How? So this will in an example is that.  
Once you kind of think about security, our whole approach might change, not just in designing our agent site, but in also maybe the client's own product.  
Right. An example is because we had this issue of OK, how can we ensure that agent, let's say example agent, for example agents were initially all connected only to a read replica.  
And we were like, OK, it's fine, right? It's a read replica. If the agents go haywire, at most it's only the read replica gets set, get hit, it won't affect our production BP. So there was no risk.  
But once we had to introduce right agents and now we had a problem. OK, now we can't connect. If we connect our all agents to our right replica, like I mean production DB, then every single agent will have access to either they, you know, they're doing reads right now, but they can kind of, you know, read, write, be times good risk.  
So we had to change the architecture of our back end, not the agent side, but the actual customer side to be able to support having separate lead context or write context. So when you're kind of getting access to the database.  
So that was a requirement that we kind of fulfilled because of the security concern in our agents. And on the other end, this was the very initial part of XCN platform. This is before I think most of us were even part of the team is.  
Yeah, we had this requirement. OK, we could have just had the agent as his own, you know, identity own user as I mentioned, independent user interacting with our customers back end, but then.  
There was a requirement of OK, no, we need to ensure that each user's token is used for each so that because it has inherent role based access part of it. Because of that we kind of had to modify a agent to be able to impersonate the end user.  
Right. So these kind of shows of how having a security first mindset, having this part of our life cycle and our development process kind of makes us adapt around it and it can influence, greatly influence how we kind of build our products and architect our products.  
Right. So he he takeaways for securing agent systems versus identity first, right? Ensuring that agent, they have strong authentication and granular authorization to ensure trusted operators.  
MCP security, dynamic tools, interaction needs robust authentication, scope permissions and constant monitoring for safety, enterprise governance, centralizing in policy enforcement and logging, provide visibility and control over agencies, ecosystems and finally scaling AI safely.  
Right Early investment in authentication authorization governance enables securing AI systems at scale, and it also prevents potential security risks.  
And at the end of it, we will be seeing right headlines such as, you know, massive data leak caused by, you know, X companies, AI agent, right. So Gartner proposes that.  
By 2028, majority of most of these companies are going to be having agency, agency care systems, right? And it won't be long before we see the headline of, you know, security breaches. So it's important for us to invest early.

__  
Yousuf Mohammed   __28:54  
And the \*\*\*\*.

__  
Skenos Peniel   __28:57  
Right. And ensure that we kind of build a platform in a security authorization like keep authorization, authentication in place and ensure that we will have a really safe and trusted system.  
Yeah, that concludes my presentation. Over to Q&A.  
Do you have any questions I can ask? I can take a chat.

__  
Yousuf Mohammed   __29:50  
Uh, it's kind of fun question regarding the the tokens that you meant uh being passed through in the AI uh infrastructure. So when you say like token nothing possibly. So is it like being passed through the model itself or in the panel at the?

__  
Skenos Peniel   __29:58  
Yeah.

__  
Yousuf Mohammed   __30:05  
Agent in cross structure in itself without being exposed to the the model.

__  
Skenos Peniel   __30:10  
There is no expose. We don't expose anything to the model, but we basically do is with a message that we like from the XENAI we send, not like from the UI we send a message to a server, right? Xen server.  
So from the Excel server that message will be forwarded to, it will be forwarded to our agent and from that we have we get the user's token. We only use it to authenticate the user or the at the end of the day the.  
Uh, Beckin server won't be seeing an agent calling.  
I endpoint will basically see a user because the user's token is what they're using, so it's only at the authorization infrastructure level of our flow. It does not get passed through the model at all.

__  
Yousuf Mohammed   __30:53  
OK.  
OK, so then in that thing we'll see the client ID to be the one whatever that came from the the end user itself, not the agent so.

__  
Skenos Peniel   __31:09  
Not the agent. So it's an agent impersonate. It's a user impersonation, right? So it does not. So there is no agent here. The agent is basically agent doing an API call, right? So they just see the user in the API call, right? Because he passed the user's token. So this becomes.

__  
Yousuf Mohammed   __31:11  
OK, OK.  
I see.

__  
Skenos Peniel   __31:28  
A bit more complicated once you talk about MCP because MCP.  
Like because the agent makes a connection with the NCP server, right? And NCP server connections are supposed to be like long connections, like one agent to make a connection with the NCP server and it's done right. You just can use the tools and you can talk back and forth and you can use functions such as elicitation, etc.  
But since we are talking about a user impersonation, a single agent will have to do with multiple users. So each time a user kind of sends a message, we have to each time we have to take their token and start a new connection with the MCP.  
Yeah, so at the end of the day, in this kind of a scenario, you don't really have the agent having its own identity, right? It is the user kind of using endpoints. AI just kind of facilitates on like.

__  
Yousuf Mohammed   __32:26  
It on.

__  
Skenos Peniel   __32:27  
Mapping the which endpoint to use and kind of present the information back.

__  
Yousuf Mohammed   __32:30  
OK.  
Also one uh follow up question. So I was like uh like have you guys used to by any chance in uh Deepak with uh floors?

__  
Skenos Peniel   __32:43  
I'm I'm sorry, what is the use what?

__  
Yousuf Mohammed   __32:46  
Oh, authorization, yeah.

__  
Skenos Peniel   __32:48  
Oh yeah, yeah. So yeah, we are using in Friday.

__  
Yousuf Mohammed   __32:53  
It.

__  
Skenos Peniel   __32:54  
Authentication. Yeah, that's how we we we have the policies and stuff and we did not create anything from scratch. We just reuse. So we are using the same authorization like framework as the product itself.

__  
Yousuf Mohammed   __32:55  
OK.  
OK, OK.

__  
Skenos Peniel   __33:14  
Right, so we already have a list of all the users and so we have a new app just to identify the agent project as a project, right? But we kind of have.  
We kind of have uh.  
You we do have a. We also have a back end to back end the sense of server to server authentication right? So we have used the we have used an API key for that.  
Take your token. The reason for that is it's an internal system. We do not need the level of authentication we can get from OAuth for back-end to back-end service, but it's more of like yes, there are multiple ways you can actually do that.  
Yes, Poornima.

__  
Poornima Kahatapitiya   __34:05  
Yes, Ken. So when we are talking basically from an agent to another agent or a third party tool, let's say we need a service account or something like we don't the user need not to be registered in that scenarios.  
How did how do you do it? Like do you have a service account or do you have a agent based token method?

__  
Skenos Peniel   __34:31  
This is when could you repeat the scenario? It is when let's say an external agent wants to communicate to our internal platform.

__  
Poornima Kahatapitiya   __34:32  
I mean.  
Yeah, let's say now I'm talking to something like Salesforce, but my user is not registered in Salesforce and I don't want register my use in Salesforce as well, but the agent can get information out of Salesforce. So let's say we have like a organizational service account.

__  
Skenos Peniel   __34:41  
Yeah.

__  
Poornima Kahatapitiya   __35:00  
Or something we get then do we how do we authenticate the agent communicating with that?

__  
Skenos Peniel   __35:02  
Mhm.  
Yeah. So is it an? Yeah, is it? So now there are two scenarios there, right? So one thing is our own agent. So at that point.

__  
Poornima Kahatapitiya   __35:08  
Like then we got past the.

__  
Skenos Peniel   __35:20  
We can give the agent its own ID and and also restrict on what it can actually do.  
Right. So at that point it will be an agent who can only read publicly available endpoints, right? So at that point we don't really need a user account. But if we do need, then the user will kind of have to create an account. So that is that part is there or.  
Or else you can use something like a federated identity. Yeah, because the user can kind of authenticate themselves, yeah.  
A common identification identity provider, right? The other part is when it's not an user, but actually an agent that's trying to communicate with our system. So you see the difference, right?  
If it's I agent trying to communicate with our system with an external user that we can do. But once you have an external agent, let's say in 10 years, let's say you have, let's say the partly, right? We'll.  
Expect, for example, if a BMW agent inside a BMW car wants to talk to our system to kind of identify.  
Identify a parking spot for itself, then it kind of becomes a bit different, right? Because you need to, we need to ensure that how it connects. So at that point we can again use something like a federated identity is the best approach.  
That's basically like I'm signing in with Google or something like that. So you don't necessarily need to have an account with partly, but as long as you have a Google account, Google will kind of give us identify you for us. So the same way you can the agents can be identified via like.  
That's something we can do or the if there's no option like that, the best thing is to kind of really restrict what they can do based and you don't really need a user token at every single instance. I hope that answered your question.

__  
Poornima Kahatapitiya   __37:34  
Yeah, so so like for an example the agent to agent communication you said we we basically create like a.  
Or the account for the agent, something like that, and I'm not in the.

__  
Skenos Peniel   __37:50  
It's that's like we agent to agent, meaning from an external agent to our internal system.

__  
Poornima Kahatapitiya   __37:56  
If you said the BMW agent talking to Baarti agent.

__  
Skenos Peniel   __37:58  
OK.  
Yeah, so yeah, so that is that you can use federated identity. Basically we don't like you can eat. We don't necessarily to create an token, but using a third party provider it will identify.  
B agent for.  
And give us OK, this is who it is like a trust set for the identity. So yes, yeah.

__  
Poornima Kahatapitiya   __38:23  
Yeah, I get the federated ID part, but on the federated do IDC also we need to create like a now. Now for an example, let's say we are we are communicating via our Google account. So you need to have a Google account to communicate so.

__  
Skenos Peniel   __38:37  
OK.  
Yeah, yeah.

__  
Poornima Kahatapitiya   __38:40  
Either we'll have to you and me are using.

__  
Skenos Peniel   __38:42  
Yes, they. Yeah. So they will need to kind of connect via that that part. Yeah, right. That is important unless thing is you current state of MCP, you can't really connect.  
Without having a set credentials, so that part they will have to do it.  
That is. So yeah, that that is there.  
If we have any more questions.  
Yeah.

__  
Claudia Dias   __39:37  
umm If we don't have questions, we can wrap up the call.

__  
Skenos Peniel   __39:41  
Yeah.  
Yeah, OK. Yeah. So I think I can leave your question for the team.  
And the team, the question is I think all of your line projects, you are working with the agents, maybe agents in production. The question is if someone decides to go haywire and.  
Wants to sabotage the system. How safe is your client's product?  
Maybe you can kind of think about that and see if there's any way that you can kind of propose to improve the infrastructure of our products. Yeah. So that is it for me. Thank you.  
Yeah, over to you, Claudia.

__  
Claudia Dias   __40:27  
Thank you, Skinner. Good session.  
um Guys, we can wrap up the call then. Thank you for joining.

__  
Diyanada Gunawardena   __40:40  
Thank you. Bye-bye. Thank you, Sinas.

__  
Jude Bandara   __40:42  
You guys.

__  
Yasanka Jayawardane   __40:42  
See you. Bye, bye.

__  
Jude Bandara   __40:43  
Oh.

__  
Thanuja Lokuge   __40:44  
Thank you, Skaz.

__  
Yousuf Mohammed   __40:44  
Thank you. Thank you guys. Bye, bye.

__  
Claudia Dias __stopped transcription

---
