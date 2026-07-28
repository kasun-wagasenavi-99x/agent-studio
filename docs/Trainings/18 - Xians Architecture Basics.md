# 18 - Xians Architecture Basics

> Consolidated training documentation generated from the `Trainings/18 - Xians Architecture Basics` folder.

## Source Files

- Agentri Training (Physical session) (21).docx

---

## Agentri Training (Physical session) (21)

__Agentri Training (Physical session)-20260612\_093203-Meeting Recording__

June 12, 2026, 4:02AM

27m 25s

__  
Claudia Dias __started transcription

__  
Isanka Patabandige   __0:03  
Not going to be a technical in-depth session, but rather I was planning to.\..  
demonstrate how the CN score works. It's been a while actually. I went in and, you know, checked the inner workings of the CS, but the concept I believe is still the same that I will be demonstrating.  
Why I am actually doing this is like I feel some of the questions being asked by the users or the developers of the CNS, I felt like the reason for the question, question sometimes because of.\..  
So you know, because they lack the knowledge of how CNS works inside. So I am not going to, what do we say, describe what CNS is, what an agent is, what a control plane is, why a control plane is being used.  
that I'm not going to do here, but I feel there will be plenty of, there should be plenty of recorded sessions, right Claudia, regarding the introductions of CNS.

__  
Claudia Dias   __1:25  
Yes, yes, everything's recorded.

__  
Isanka Patabandige   __1:28  
Yes, so if anyone wants to know about more about CS, I think you can reach out to Claudia and you know, try to see these recordings that we did during this training session. So that being said, I actually created a slide, not me, my agent created a slide.  
But I felt like it's a bit too complex, so.\..  
So, let me let me quickly share the screen.  
So, I will try to draw a live diagram based on the knowledge or knowledge that I have related to inner workings of the CNs. So, basically, guys, CNs have several components in the in the.  
Architecture first one is the CN server, so I will actually draw here as we speak.  
So, CNS.  
Sverre is the main component here.  
Then we have, let's say, temporal connected to CNS.  
Right.  
Then temporal has two dependencies, one is elastic search and one is Postgres. Depending on how you configure, you can kind of like go with Postgres only if you want without going with elastic, but since that is temporal related complexities, I'm not going to bring it up in here.  
Then you have the.  
You have the front end OCNCUIUIO it could be agent studio.  
Or it could be client UI. It could be basically any client that connects to the server.  
And you have a.\..  
Mongo Client, Mongo Database.  
Which is the persistent, I mean, like a medium for the CNS, right? Yes.  
Thin.  
You have seen sleep.  
I'll make it a bit small.  
Oh.  
I'll take this one to here.  
Then you have your agent itself.  
Right.  
Now, the agent, the leap actually.  
Sits inside the.  
The agent, so let's.\..  
Take it to back.  
Is there a rectangle somewhere?  
Right.  
No.  
So, these are the basic components of the CS platform.  
And here, I'm not going to, there are more components like, you know, your OIDC provider, it could be, sorry, a key clock or intro, anything that is possible. So I'm not going to talk about secret here, I'm just going to cover the basic flow.  
So what you need to know is like how a message, so when you have users, right?  
And it's the actor.  
Right.  
So what happens behind the hood and the hood actually? So when a user sends some message.\..  
Right.  
Let's take a different arrow.  
Like, let's keep this one.  
This is how the message flow. So incoming message.  
Why I am explaining this is like the.\..  
Even this is the basis for the CNX platform as well, CNX agents as well. So when user sends a message.  
Hike.  
Frank.  
So, along this message, basically, sorry, you actually sends the message from here, yes, from the type the message from here, then the UI will basically send that message.  
Back to the Sverre.  
Along with some more metadata, right? So along with this, it sends the agent details.  
Participant.  
Odd.  
So all these details will be actually sent to the CN server.  
Then from the CN server, you, I mean like since agent itself is a workflow. So from the CN server, actually it decodes all these details and it identifies.  
What's the agent? Actually, the message should be passed. Basically, based on these details, it routes it back to the agent. So how it happens is like, people might think a message will come to the UI, UI to the server, server to the agents. That is not how it happens.  
So from since these are temporal backed workflows, the message is actually based on this information. The CN server identifies the temporal workflow, actually. So it's actually now a signal to the temporal workflow.  
from here to here.  
So, this comes as a signal.  
I'll just type it as a signal.  
Right.  
From the temporal only, it is actually forwarding back to the agent.  
Hi.  
Right, so this is basically the very, very core of the how how incoming messages are resolved in the CNS.  
So this we have to, I mean, we are following this way because like CNC is again backed by temporal. So all these agents are temporal workflows. So one way of, you know, communicating with the workflow is by sending a signal. So I, if none of this makes sense to you guys, I.  
Uh.\..  
recommend you to go and read temporal documentation so that you will get an understanding how temporal works. So this is these are workers. So we have workflows and workers here. So these concepts I think quite important if you are working in CNS.  
Right.  
So, this is the incoming flow, basically.  
Then what happens in the agent side?  
So if I basically copy the same thing.  
And let's say paste it here.  
And let's just delete back the.  
Now you have the message here, right?  
So you are sending a request to the basically message to an LLM, right? So from here what happens is.\..  
Depending on how you basically written the code, basically there will be an LLM code.  
Right.  
Right, there could be one or many tool calls.  
By the agent.  
By the LLM, basically depends on the framework you use to orchestrate the LLM course.  
So it could be tool one.  
These tools actually is inside the agent or execution layer.  
Just make the whole thing agent.  
Right.  
No.  
So it could be some tool invoking, so let's just not not draw a line there, but based on based on your request, there will be some, you know, orchestration here, some tool calls will be happening, and there will be a response generated, basically, right? So, how this response?  
comes back to the user. So that's the second, that's the outgoing message for CNS, incoming messages and outgoing messages. So based on the message type, the routes differ basically. So since we have the LLM call here, so what happens is the LLM.  
Response.  
comes back to the agent worker or the orchestration layer.  
Let's see.  
Help you!  
Right.  
from here.  
from the agent itself via the lib.  
This message will route to the CN server, not the not to the temporal. Yeah, it will come back to CN server.  
from the temporal.  
It will actually persist in the Mongo.  
Right.  
What happened there?  
Then from the Mongo, we have a change stream enabled, basically.  
So, through the Mongo chain stream.  
So every message we, I mean, like in coming into this Mongo collection will be streamed, and from this stream change stream, there's a there's a class called, I think, message hub from the message hub, basically using an SSC connection.  
Ohh, they ask this.  
This, if we take here, SSE.  
If you put it there, SSC, basically.  
Uhh.\..  
Message is actually route back to the browser.  
Then, subsequently, user will read that message.  
So this is extremely simple flow of how things work in CNC.  
Any questions there? I'm not going to go into technical details, but if you have any questions you can ask.  
So why I am sharing this again? Now, this is the core platform. This is how the core CNS platform works. So if you take CNS, I think they are.  
Several ways of communicating with an agent. One way is this, you know, chat flow. So there you have the data messages and the chat messages. Then you have the webhook or the integrations. So there are two main classes, I think.  
for this flow.  
I believe the class name is, let's take a.\..  
Define supervisor. There's a supervisor class where I actually basically routes all these chat messages back and forth.  
Sorry, it's actually from the server to the agent worker. But if you are coming from a webhook, actually, there's a class called integrator. So integrator has an own webhook message, and that will basically trigger the message back to the agent.  
Now, this as the basis of the things working, let's basically take this one.  
And let's see how the CNX works.  
So this will be, they have this since this is not a chat flow.  
Let's just see, we have GitHub icons.  
Yes.  
Right.  
So this will be a.\..  
So sorry, we will not have the CNS. We will have the CNS, but UI, but.\..  
Actually.  
Supposed to be here.  
IT.  
So, what happens is from the.\..  
GitHub, when you create a PR, what happens is webhook message will come to.  
CN server directly on with some, you know, details similar to this, you know, chat flow.  
Right.  
From the CN server, so with the incoming webhook details, it will basically send the workflow ID, agent details, some other metadata that is required to correctly identify the agents. So here it will be the CNX agent.  
I think they are this should be code code.  
Right.  
So, you have.\..  
Uh, plugins.  
And I think you have an executor.  
So I think the code runs inside the executor, but for the time being, I'll actually, I'm actually taking it out from the executor, but the.\..  
Load itself is actually, I mean, like inside the execute here.  
So what happens is when the PER is created, let's just get rid of this.  
Ohh.  
And.\..  
That.  
It will come to the CN server from the CN server with all the, you know, metadata coming in. It will call the on webhook method.  
From the on webhook method, it will identify the basically in that workflow, it will identify what CNX agent it needs to call into. Here, I think you have this rule set up as well.  
Ohh.  
How do I mention it? CNX rules.  
So from the, when the web book is received, basically it will evaluate all the rules, whether it satisfies, it qualifies basically for this web book event. And from there, it will identify the workflow. And again, it will be a temporal signal.  
As the the CNX agent itself is a temporal back the workflow.  
then a temporal signal will be sent back to CNX agent. And from there, what happens is like CNX will start the executor flow. From the executor flow, it will basically, I mean, certain details will be injected to here. I think, unsure whether it's coming from the temporal side or directly accessing here.  
I believe the attributes will be injected through the temporal signal. From here, basically, it will start the executor, select the code code plugin.  
And basically inside this executor, since it's a container, it will run the cloud code based on the plugin. And the response is again sent back.  
Similar, I mean, like if it's a PR, you need to add comments. I think agent will basically directly call the GitHub APIs. So I will paste it here.  
This flow, I am a bit unsure, but conceptually I think it is directly.  
Calling.  
End of.  
If you basically, what do you say, sometimes we go into the agent studio.  
And if I select Super Office, let's say Super Office Agent, talk to Agent.  
You can get the PRs review certain things done from this UI as well, right? Then if this is the flow.  
It will basically be similar to here.  
Basically, a user is sending some sort of a preview request. It will come to the basically through the studio UI. It will come to the CN server. CN will basically extract all the rules and everything and it will send a message to the temporal from the temporary.  
will start the CNX agent. CNX, the executor runs, the cloud code runs, and the response is actually sent back to the same way as here.  
So.\..  
Any questions? I hope exact technical technologies, classes use. I'm not going to cover here. It's been a while, that's why. But these are the basic flows, guys. Some of these things.  
slightly differ. I have to check with Hasith as well there, but I think the conceptually that is how the things work. So whenever if we implement on board or kind of like implement an agent and on board into the CNS, these are the basic flow.  
Basically it works. If it's based on a webbook, it goes through this route. This is specific to CNX agent, but more or less the concept is same. If you're sending a chat, that is how it is going to kind of like go to the agent and you know, coming back from the agent.  
Uh, hope, hope that clarifies things, so I.\..  
I thought like we can complete this in 20 minutes, but even 10 minutes more.  
Any questions? If not, I think that's pretty much it.  
Ohh.  
what I have planned for the day.  
All good, then. We can wind up, Claudia.

__  
Claudia Dias   __27:12  
Okay. Thank you, Team. Thank you, Isanka.

__  
Isanka Patabandige   __27:15  
Okay, have a good day. Bye.

__  
Malitha Perera   __27:18  
Bye.

__  
Harshana Batagalla   __27:20  
Thank you, Sanka. Bye.

__  
Dulan Withanage   __27:21  
Thank you, Fahim.

__  
Povindu Samarasekara   __27:23  
Thank you, Sameer. Bye.

__  
Diyanada Gunawardena   __27:23  
Is under.

__  
Claudia Dias __stopped transcription

---
