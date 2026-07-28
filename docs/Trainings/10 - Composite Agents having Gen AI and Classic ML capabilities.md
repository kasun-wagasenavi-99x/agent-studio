# 10 - Composite Agents having Gen AI and Classic ML capabilities

> Consolidated training documentation generated from the `Trainings/10 - Composite Agents having Gen AI and Classic ML capabilities` folder.

## Source Files

- Transcript.docx

---

## Transcript

__Agentri Training (Physical session)-20260410\_093153-Meeting Recording__

April 10, 2026, 4:01AM

1h 5m 36s

__  
Claudia Dias __started transcription

__  
Samudra Kanankearachchi   __0:03  
I'll share my screen. Today's session it's about mainly how we can integrate machine learning into agentic system like that is where we should.  
Yeah, but I will start rather simple and give you a direction where how we can do this. Maybe even to extend this session to multiple session series because I think ML itself is a.  
Subject and agentic ML can be really complex, but it can be really valuable if you integrate in a right way to any business context regardless of the domain like it could be medical finance.  
Or whatever domain, I think there are a large number of new modern, I would say modern integration points in this domain we haven't thought of before, right? So that is where this will direct.  
But I will start something so I don't have slide as such, so I will be mainly operating from the IDE itself to explain my thinking behind this. So if you are familiar with what is happening with.  
I mean AI has been generative AI has been there for now almost three years. Like if you look at the initial round of ChatGPT and generative AI that's that's I would say that's the stage one which is very much primitive and more like chatbot.  
Kind of way of doing things. So you ask something and you'll generate content, so generating the next token based.  
Thing then it has evolved with different like people have tried to attach different tools like so LLM does the thinking process and you attach some executers like tools. It could be punch and call.  
And you try to get something done like LLM things and you also wanted to execute something on the business processes and that is where the next phase evolved, right? But if you really look at.  
The latest happening around open and code code, so it's much closer to how human evolve like if you take human system so it's not.  
Very close matches, but but at least on the surface you can map it. So I let's let's do some drawing actually. So I didn't had enough time to prepare.  
PowerPoints because this evolving and thoughts are changing all the time. So I think this is my thoughts in this morning, right? So you have a agent and.  
On the other hand, you have a human, right? So you have a human, you have a agent, right? So if you take agent today's most of the previous implementations up until now, so you have a massive brain as such, like if you take DPT 5.  
\.4 So it's a massive brain which knows everything, right? So in the same term, if you take a human, so you can think of a very mature human as a human with a massive brain and understands.  
Deep domains like medical, finance, so, so something similar, right? But if you really look at if you if you deploy a massive brain person in a real environment.  
I think brain matters a lot, but also it matters how you orchestrate this human in the real environment. That is very much important, right? So that is what you do like when you deploy a very.  
Even if you deploy a a very professional person, so you have to align with business, you have to have business rules, you have to have guardrails training. So you have to control these brains in a way that.  
To deliver some effective output and that is important, right? So you have various factors like guardrails, business rules and also you have long term memory like if if you take like.  
A person with in the industry for that's that's basically his exposure means it's a long term memory, right? So it's continuously evolving, happening and progressing, right? So same and it's full of skills, right?  
So brain is something, skill is something, right? So you can have a really good brain, but you can be less skillful to handle a business context, right? So those are two different concepts, right? So skill is very important on the job.  
That is what you master, right? So you master agent generation skill if you're part of agentic team, right? If you're part of, let's say ERP product, your skills related to ERP platform development, app development. So those are skills, right?  
When you build more and more skills, so you become a very comprehensive personality for that domain and it's a nested learning process, right? So keep in mind that nested learning is it's not a one time training, right? So every day you acquire new skills.  
And you evolve as a person, right? So whereas if you take this large language model based systems, you have a massive one time configured, we call it, it's a optimizer.  
It if we call it the optimizer and it's a one time thing and and it's massive right? But there's no such a concept called nested learning in LLM space up until now, right? So I I will talk about this a little later.  
Right. So we have to have a way to like maybe inside LLM fine tuning is a very comprehensive process unlike human. So human you have nested learning like you you go to school, you go to trainings, you go on the job, you learn. So it will.  
Eventually like happen something like similar to fine tuning. It's a combination of fine tuning and no long term external learning, but that system is already there. But if you look at open clo base, skill base.  
Tool base execution systems. Now we are trying to copy this architecture back to Agentic systems and that is what is happening on like if you take Manas, Manas, I think it's Facebook Agentic.  
Execution platform and open CLO on the other hand, even if you look at systems like Cursor Code Code. So I think more or less you have this concept evolving around these platforms.  
And now people are thinking about.  
People are thinking about developing this kind of platform platforms, right? Is it clear so far? So I want to clarify this first.  
Are you getting the direction?  
Hello.  
Am I audible?

__  
Vieronicka Kanesamoorthy   __8:47  
Yes, we can hear you.

__  
Kasun Gunathilaka   __8:47  
Well, you wouldn't be.

__  
   __8:49  
Yeah.

__  
Samudra Kanankearachchi   __8:51  
OK, OK. So I hope things are clear, right, the explanations. So otherwise you can keep us questions. So I think this is very important to understand as well. So let's see.

__  
Vieronicka Kanesamoorthy   __8:56  
Yes, it's clear.

__  
Samudra Kanankearachchi   __9:06  
Uh.  
A system thinking on the same line is like so I I'll explain bit of a a different analogy to the same. So they today they talk something about harness engineering.  
Harness engineering and agentic harnesses. So if you I I mean harness is the one which controls a horse to the right direction like if you are riding a horse.  
So having a horse itself, you cannot go through a journey, right? So. So if you want to make move from point A to B, you have to have a harness where you can control the horse in horse riding, right? So same concept if you apply to a vehicle so you can.  
Have a engine, right? But engine itself, yes you can move, but the outcome is unpredictable, right? You you can have an engine whether whether to crash it, whether to kill a person.  
That depends on how you control, right? So harness is the system that controls the behavior of the engine, right? And this is done by like if you take a vehicle, I think there are several actions like the speed control and the.  
The steering wheel, the dashboard indicators. So you build a very complete system around the engine so that you make a comprehensive vehicle so you can do a safe journey, right? So that is how you control like agent.  
Same concept. If you take LLM, LLM could be your engine, but around LLM if you don't build a proper harness. So if you don't do proper harness engineering, so you won't build a comprehensive system and that is bottom line right the way you.  
In the harnesses is attaching right tools, adding right skills, setting up proper guardrails, policies and agent hooks, and also connecting multiple agents together and define workflows.  
And that is how you build a harness to drive a good engineering process, right. So and that is what we have been doing all this time. If you look at CNC AI platform, if you look at any implementation on top of Openflow, Cloud Code, Cursor AI, so.  
Ultimately these are harnesses like harness building platforms where you can integrate different tools and get your whole thing out, whole complete set up out right. So I have been.  
Working on this line for quite some time now and my core focus around that is building platforms around data, not platforms around like.  
Chat conversational not, I mean I have been there, but I I was so keen on lately on how we can build platforms around data so that we can build agentic data platforms.  
So something like that. So that is high level, but I mean we are not there yet, but I can show you some pieces around that and the thinking behind the process, right. So at the core of it.  
So I have created a skill.  
Or sandbox. Let's see.  
Sir, under this dot cursor folder I have a series of skills, but I will first talk about this sandbox skill. So this skill is capable of executing any Python script, right? So Python is data having.  
The language. So if I can generate a code to perform a task and if I can execute that in a container, so that's that's a good minimal.  
Execution unit. So that is how I think like any given a data problem. So I have I have a concept called MapReduce here. So I think if you are familiar with MapReduce in data, so in data MapReduce is.  
When you have a large volume of data set, so you break it down into multiple clusters, so multiple combinations and each combination you reduce it to an average.  
Right. So so the whole problem become a combination of sub problems. So that is the whole idea. So and it's like in in the big data processing space, it's always uniform data processing. So you have to have a same kind of records.  
And you process it using multiple. You map multiple clusters into 1111 big solution and you reduce it into a small set. So that is the whole idea. But here I I don't have to have a uniform concept.  
So since now agents can understand dynamic context, so my approach is if I see any.  
Big problem. Let me see. I might have a small documentation here.  
So what I do is I can basically break down a big problem into multiple map into multiple areas and each area could be reflected as specialized skills, right?  
So in this case, I am going to try to process a medical data record. So let's say you have a chronic patient who's undergoing a diabetic history like for 20 years. So the patient management. So my focus here is to model.  
The data system belongs to a patient and it's 20 years history record, right? So it's a progress in disease, right? So that is the context. So what I do is I break down this whole solution.  
Into multiple skills, right? One is from report extracting into a CSC. So that's the one skill. So I have created a skill, a data extraction skill and then also I have a patient history skill which.  
He keep track of the historical trends in different parameters, right? So simple as that. So I I broke down this into.  
Two different skills, but reality, you can break it down into more skills so that you can manage very comprehensive reports, right? So, so, so, so for explanation simplicity, I broke it down into two.  
Skills, right? Which are the skills listed here. So patients history is 1 skill and the other one is extractor.  
CSV extractor. So usually your reports are text reports, right? So you have to extract important data elements into CSV's, right? So that is what this skill does. I will not go into details. I think you all understand the concept of skills. Have you wrote in a single skill?  
Uh.  
Are you familiar with skills?

__  
Poornima Kahatapitiya   __17:54  
Yes, I'm as far as I know I'm, I think most of us use, yeah.

__  
Samudra Kanankearachchi   __17:58  
Yeah, I I think these are very common concepts, right? It skill is a markdown plus scripts plus documentation plus so so that it's a kind of a executable unit specialized in one one area so he can perform some niche.  
Work using a skill right? In this in this case it's a these scripts will extract data from a report and it has the guardrails and descriptions how to extract and things like that. So that is that is what this skill is about right? The history skill will have schemas.  
And trends and how to extract and and that is what this skill desk and also I have build an ontology. It's a YAML based ontology. So this is the domain part of it right? So you have to sit with the.  
Doctor and say how do you look at data and how do how do you map these data elements and what indicates the positive progression of the disease and what indicates the negative progression of the disease, whether diseases like when you apply treatments, whether it's these parameters.  
Go down, up. So that is what the doctor and the patient does in the long run, right? So it's a.  
Parameter management, data management. So that is how you you go about with this chronic diseases, right. Every clinic time you you look at parameters and see OK with last time how far the disease has gone. So whether you need to upgrade into different drug or do you you can.  
Downgrade drugs and lifestyle changes. Those are the things that doctors control. So that knowledge has to be gone into this ontology, and that is what this ontology skill does, right?  
So I'll show you the outcome of this, right? So if I go to.  
Uh, it may. It takes time. Uh, so.  
I'm so.  
Skills. So I have runs.  
Let's see.  
Uh.  
See, probably I even have it here.  
Please bear with me. I have too many executions.  
No.  
So I did this actually today morning, only one hour to implement this so I can't sleep in Mexican.  
Probably, probably not here.  
Uh.  
Data reports. This is the report.  
Uh, leave a link.  
So you can see this is the report it has generated. So it has indicated this is the current parameter setting and these are the core KPI indicators whether goal has been met.  
So usually a doctor and patient, they go with the plan, right? So for next six months to reduce certain parameters like that it could be your HBA1C which is the three months sugar, the sugar average.  
And so they they look for different parameters and human vitals and say OK, within next month you have to keep this parameter at this level. In order to do this, you have to do this many exercises and also you have to reduce sugar intake.  
And and your own drugs. So that is how how you control, right? So when you see this current parameter, OK, things are not going well, right? The goals are not met. So next round even these kind of agents can.  
Generate the drug recommendations not not to like recommend to the patient but also but you have access global data access where you can see OK patient with this.  
Symptoms. These are the actions taken by other doctors to overcome this situation like that, right? So that kind of indicative visualizations and long term trends like now you can see certain parameters blood sugar level.  
It's 20 years started with 120, right. So this he didn't that diabetic 20 years back, right. So then progressively yes reach a diabetic level over around 10 years time. So, so you see where it leads up to.  
And the kidney state, right, cholesterol and this HDL and LDL levels. So, so you you have a complete picture of and this is very practical thing, right. So this is something a system and this is the harness actually I'm.  
I'm talking about, right? So you control the whole flow As for the the patient's need or the doctor's need, right? So this you do using.  
I mean, unlike this is unlike, I would say, I mean we have been talking about deterministic systems like deterministic flows, but this is more like not fully deterministic, like a human can have a freedom to think and free them to do things and things.  
Change dynamically and they evolve dynamically. So human kind of system development. Now suppose if I want to evolve this agentic harness to a next level. So what I will do is I will add more skills, add more tools.  
So that given explain scenario, it can pick up which tool to execute, which skills to do and you compose. So it does that map reduce thing right? So you map the skills and you pick the right skills to.  
Scenario and you when you reduce you will get the appropriate report and that is how I map this concept of map reduce into this kind of problems. It could be a finance thing right? So so if you are solving like identify let's say.  
Identifying a certain sales patterns in your e-commerce application so you can map like this right? So you can have data extraction skills and even you can have skills which will create your gold and silver data warehouses and do.  
Different queries and do summations, aggregations. So whole this setup can be skills right when you have those skills so you can dynamically describe the scenario you you might come and say OK I have seen.  
A symptoms of sales drop in this area, would you, would you be able to drill it down and explain it to me that that is kind of question you might ask? Yes, I think that's a question, yes.

__  
Poornima Kahatapitiya   __26:48  
Yeah, something. So on these skills. So I have a similar use case where I'm planning to use multiple skills. But one thing I want to know is now normally we we follow this architecture where we have a separate planner and then.

__  
Samudra Kanankearachchi   __26:56  
Yeah.

__  
Poornima Kahatapitiya   __27:08  
Uh, synthesizer that retrieves the skills like one or many skills and synthesizes the skills that you want and then execute it. Do you think we're wasting those like two other calls, LLM calls for a plan and a synthesizer?

__  
Samudra Kanankearachchi   __27:15  
Yes.

__  
Poornima Kahatapitiya   __27:25  
Is effective or doing it in one LLM call makes?

__  
Samudra Kanankearachchi   __27:27  
Yeah, this is, yeah, very good question. I think this is, this is the optimizations we should really focus now because I mean if you let the agent to do his own thinking process, right, it's just like human, right?  
So say you bring a very knowledgeable person and him to analyze a problem. Sometimes we have seen that knowledge is wasted because you try to do every analysis, but picking the right analysis might be restrict the right.  
Right analysis must be very helpful to avoid the race, right? Same concept I think we have to think through like if you let the agent to dynamically manage like you, you give large collection of skills.  
And let the agent to think and plan on his face. Then I think there's optimization to do there. Like now the concept is if you can limit the skills and if you can have guardrails, this is the way to think.  
I think that is the way to go in the business context. Imagine if you are trying to get, let's say you have no clue in data and you want agent to pick up whatever the pattern in data which is not surfacing.  
Up in such a situation, I think we we should give freedom to pick many skills as possible and identify patterns. I think it's always contextual, so you have to control it, Poornima.

__  
Poornima Kahatapitiya   __29:20  
Got it. Got it. Yeah.

__  
Samudra Kanankearachchi   __29:21  
Yeah, I think the the, I think this is these are the optimizations. I mean we don't have the control over LLM fine tuning because it's costly. But now the trend is you fine tune the harness basically by putting guardrails and controls over harness.

__  
Poornima Kahatapitiya   __29:22  
Yeah.  
Mhm.  
Mm-hmm. Yeah.

__  
Samudra Kanankearachchi   __29:40  
Then you have a good space to control and that optimization has to be done. Otherwise it will be very costly like on the long run. I I mean I see the my bill like when I when I execute this.  
My expenses are very high in token token usage, but if I control if you know exactly like I I mean for certain problems. If you take ML or data analysis, I mean the solution space is already there, like if you are a good data scientist or statistician.  
Then you exactly know which which tool to pick and which path to go. And if you feed that as a instruction set, then the agent will not think actually, right? But if you are a weak.  
In like which tool to use and these statistical tools and that knowledge, then you let the LLM to figure it out and that will be a waste, right? So that is how I think. I think that there could be different other analogies.  
Right. OK, let's see. I will show you.  
I mean if you are not not so familiar in this context, probably path to go is through hobby hobbies, right? So I mean do little smaller experiments first, so I will I will show you.  
Few experiments I did. I mean this is this is I created this like I mean one of the first thing I have to make is make it fun right? If if if we make it fun you will try different things right?  
And then when you try different things like continuously, then you will build up concepts and that's it. That is how I always go about this, right? So I did a few very basic level experiments started with like.  
Building a sine curve. So this is a very primitive thing that you can do right? In a Python code you can generate whatever mathematical graphs, right? So that is very primitive, right? So what I did was like when you have the sandbox.  
So you have a agent who will generate the the code for sine curve and you execute and this is what you see. So agent generate the simple code and when you execute in my sandbox it's a docker sandbox.  
So you get this curve out right? That is very simple right? Then I did something like I'm so keen on this special curves like rows plot.  
So some interest in mathematical curves, so.  
The basic version and the animated version right? So you you can do animations right? So now if you look at this, if you aggregate many skills like this.  
Probably in next Vishak time I might create a agentic tolerant, right? So you you you use mathematical curves to animate the right? So very easily. I mean you can do it so very. I think that's a very fun exercise could be.  
Right. So directly you don't don't think this is not industrial skills, right? But I think you also have something fun to work with. Then only you tend to go home and do these kind of skill creations and ultimately you will figure out how to make a skill.  
And then you can see this like sometimes this code code can be very very complex right? So I I think if you go up in I will explain this very basic. I will not go through it. This is the basic question of cross plot.  
And I think this is a bit interesting.  
So I if you are familiar with Max curve fitting like find the minimum points, Max points, turning points, differential equations, finding the turning points.  
I mean these are very important skills to have for a agent like today if you do basic analysis you will go about basic machine learning models to identify turning points like if if they are.  
Some massive sales drop in your sales data, right? So you have to find them, right? So probably what we have done in the past is using classic ML techniques, right? But when you have this level of skills who can identify turning.  
Using this kind of tooling very easily you can figure this out and you can log. There's a there's a sales drop in your data set last week for example. So what you will do is in the background worker you will.  
Just figure out the sales deviation and you will log it as a statement. You don't record any other thing, right? There's a sales drop and this is the sales drop and you will write the characteristics of the sales drop. OK, there the the sales drop is.  
20% or something like that. So then you have the sales deviation history in textual format, right? So when you have that, I mean your agentic existing agentic platforms can very easily can catch it because it's a textual analysis, right? So you.  
Do text based analysis and you will say OK there's a sales fluctuation and need to drill it down. Then you go with the real classic ML approach because you have now.  
You have captured the signal, signal is 30%, so it's not absolute, but I think what businesses are looking also not the absolute sick signal, it's looking at the trend, right?  
So I think to the level now we can operate AI because you can generate this now as a code so you can capture these patterns in data unlike in the previous era. I mean this is a simple thinking, very simple thinking, but if you if you are really sitting down.  
And if you build up an engine which can capture this, I think there is some other area to look for, right? The pattern detection and like anomaly detection, pattern detection.  
And you have to convert this into the business explanations. So So what what I have is the raw data layer. So on top of this if you describe the skill which can convert this into ontology and say OK this this is what actually business.  
Reflection so you can convert this into a managerial understanding.  
Right, so I will just.  
Show you another. I can run it at the moment.  
Sorry, uh, I think, uh, I will not be buying that here, but uh.  
I was building on top of a ERP platform.  
Right this.  
Yeah, this is the one. It's OK and create.  
Is it OK if I deep go deep down into this level? OK, I'm conceptually I think I explained the approach, but I'm just explaining this. I think when you need to map this.  
Think into your business. You need to go into skill extraction. So here my thinking is.  
Yeah.  
Yes.  
But yeah, probably I I will just, uh, explain the thinking behind it. Uh.  
I think this is very practical for you to do in any business. So you start with. In my case I start with a skill which explain a data dictionary. Data dictionary is the underlying schema of.  
The data set. In my case my agent's supposed to.  
Track order details. So what I did was initially I created a data dictionary skill by wrapping on top of order API and this data dictionary has the schema about order data.  
Right then the next step is like when you have the field details, you can very easily generate Python code which can do data extraction and necessary tooling code, tooling code.  
For like the list the data find different patterns so the code generation happens, then finally it execute that generated code over a.  
Sandbox and it will generate uh.  
That's so that that was the flow. Uh.  
I think that.  
Yeah, I will skip the the execution of that tooling. I think it was like some weeks ago I did, but I I I'm not sure it's now run about anymore.  
Any questions so far?

__  
Poornima Kahatapitiya   __42:17  
Yeah, I have one question some. So this is on generation. So ideally what LLMS do is they just predict and exit. So it's not deterministic always. So if you run the same thing three times, you might get three different things with minor variation.

__  
Samudra Kanankearachchi   __42:26  
Yes.

__  
Poornima Kahatapitiya   __42:34  
So when when it comes to things like very deterministic things like code generation, how do we in our workflows ensure that it becomes deterministic? Like do we have a mechanism where once once something is generated and it's OK?  
We approve it and then we save it in probably like a database of it is to retrieve if the same part comes back again.

__  
Samudra Kanankearachchi   __42:55  
Yes.  
Yeah, yeah, yeah, yeah, yeah. Mostly I think that is the way to do go about it. Like let's say even these skills like, I mean to generate it all the time, like let's break it down into two, two steps, right?  
One is the accuracy of the generated code. Let's say you have a data set like in this case medical data set. So medical data set. So if you have a proper definition like without directly looking at report.  
So you go about like you pick a domain expert and you draft the instruction and the guardrails properly. Then you are most of the deterministic part of the definition is done right? So if you say if we are done.  
Diagnostic if you are running a diagnostic on a patient using human vitals, right? So then there your vital parameters are fixed, right? So that means the systolic pressure and and then also you.  
You take count of like heart rate variation, so so that that is fixed by medical definition, right? So that part cannot vary, right? So that you put it into your instruction set and the guardrails. So even if you generate code multiple times.  
So what it will generate is the same logic more or less. There can be deviations in the instructions generated, but most probably output is fixed because you define the schema and you say OK, this is the output format I want, but code generated.  
Code can be there. There can be slight deviations in one generation to another, but because of the garden your output input and output is fixed. So in between I think even if the logic changes, but if it constantly produce the same.  
Output that we can say deterministic right from the business process point of view, right in that way we face it and the 2nd factor to look at why should we generate same code again and again so that we have to avoid.  
Like if the logic is generated and it's remaining same, then I think we have to not to regenerate next time. Then we have to cache the code and cache the code and like just like the LLO some kind of dynamic.  
Library. So it's a library. Once it is generated and if it is fixed, it's a library. Then we load the library and execute it on the dynamically on the runtime. So that architecture we have to bring it into the system, right? But in such condition I think.  
We can say these are almost deterministic. I mean it change thought process can change but the fixed action there like how you look at parameters and what parameters you are look for. I think those are fixed medical terms in that sense the process.  
This is deterministic, but there are situations where you give too much freedom to LLL. For example, identify some any pattern in data like you can say OK, you can say identify sales deviations that.  
It's a deterministic process, but if you say identify any abnormal pattern in data, that's non deterministic right? Because LLM has more freedom to think OK, what patterns I should look at then LLM thinks and right still you can have also have some kind of.  
Guardrails say OK, think under this set of set, don't deviate too much. So I think guardrails together with static rule set will control this. I think it it finally boiled down to.  
Whether the business actually OK to give freedom to have non determination in the business processes or whether you have to have consistent results and you determine by rules. That's how I think at this moment but this.  
Things might change. That is my feeling.

__  
Poornima Kahatapitiya   __47:47  
Got it. So so some of the right things like very heavily policy oriented piece like medical and all of that. It's not during development, it's after production also we need to test for drift and things like that right and retrigger like.

__  
Samudra Kanankearachchi   __48:04  
Yes, yes, yes, yes. So we have to go with proper drift management techniques. I mean like execution time guardrails like you have to have we call them evals like in modern terms.

__  
Poornima Kahatapitiya   __48:04  
Pump changes, skill changes as.  
Yeah.  
Mm.

__  
Samudra Kanankearachchi   __48:21  
So test cases and eval tests are critical part of these kind of agentic harnesses like you have to have evals to say OK this model is because in the classic terms it's a fixed rule. So once it is say it's working.  
It's working so it doesn't change because you don't change the code in classic code example. But this like together with data biases things can change right? So for that you have to have evals where I can say what is the level of accuracy and now what is the?  
Like accuracy plus logging of miscalculations, right? Let's say if it is 9090% accurate, but there's a 1010% deviations, so deviation has to be logged so that expert can validate. So validating 10% is not a big problem, right? So so.  
So I think it is not fully AI driven as such because this can have a lot of false negative. So those has to be manually think about and maybe certain model will validate the failing.  
The false positive that kind of strategies we can we can go go with and then we can even let agent to figure out how you go about false positive the evaluation curves. So I think.

__  
Poornima Kahatapitiya   __49:44  
Hmm.

__  
Samudra Kanankearachchi   __49:55  
That is how I think at this point. This this fairly new. I mean running ML in agentic.

__  
Poornima Kahatapitiya   __49:57  
Mhm.  
Yeah. So do you think some of the LLM's right now, I mean in 2026 I evolved enough to do self healing, self corrective actions like if you have the workflow design or do you think manual intervention is?

__  
Samudra Kanankearachchi   __50:17  
Yes, not the LLM, not the LLM, but the harness LLM. I think that will be fixed like if you say 5.4 that will be fixed. So you I don't think it will help fill into another version at the LLM level.

__  
Poornima Kahatapitiya   __50:20  
Yeah.  
Honest.  
Hmm.  
Mm.

__  
Samudra Kanankearachchi   __50:42  
Make it more 90 plus kind of accuracy so that can be healed actually. So it's correction of the harness what will happen, not the LLN.

__  
Poornima Kahatapitiya   __50:57  
OK, got it.

__  
Samudra Kanankearachchi   __50:58  
I think Google is trying to come up with this. They have this new paper called Nested Learning. So nested learning is a process human best right? So if we if we get a feedback cycle instantly we can change right? Not like LLM it can't.  
But next generation of LLMS will be like that. So LLM will what it will have is learning skills and I mean skills basically how to use, how to learn just like us, right? So we we learn because we knew how to learn like that. That is what we did in.  
Universities and schooling, right? And primary education. So we learn how how to learn, right? So now we apply our learning skills to build something, right? So the future LLMs will adapt that. So LLM will be nothing but.  
Like a primary language model which understand the language skills and then the learning skills and basic some other like human alignment kind of skills and they will be much thinner and they can auto learn into their next regressive.  
Versions so that the domain skills will acquire on top of the basic language model so that that will be very specific and just like how human will evolve.  
I think that is that is already happening. So it's in Google that's I I have read about it and they have a few prototypes, but what you have seen is doing the same nested learning concept outside.

__  
Poornima Kahatapitiya   __52:28  
Hmm.  
Yeah.  
Um.  
Hmm.

__  
Samudra Kanankearachchi   __52:44  
They'll so on the harness we do the same. Uh.  
That is what you have seen now. This is basically actually dynamically you can even create skills. So I have tried that like in in my ERP system I build skills dynamically. So it's like just like human right? You build up dynamic.  
And you'll discover new skills, then suddenly you will have skills that we haven't seen before.  
Oh.

__  
Poornima Kahatapitiya   __53:19  
OK, so did you by the read this thing by AWS called Arbiter architecture? Yeah.

__  
Samudra Kanankearachchi   __53:25  
Yes, yes, yes, yeah, yeah, yeah. So I think in a way it's it's also talking about the same thing, the same thing in different context. So I think what's happening is now almost every vendor knows this is the limitation.

__  
Poornima Kahatapitiya   __53:34  
Same thing, yes.

__  
Samudra Kanankearachchi   __53:44  
Of the language model and but we have to work on this and that's what has happened with open CLO trend. I mean with open CLO. So they they they started this concept at least and now you see different variations of open CLO.

__  
Poornima Kahatapitiya   __53:51  
Mm.

__  
Samudra Kanankearachchi   __54:04  
Adapting these concepts.  
Oh.

__  
Poornima Kahatapitiya   __54:07  
Do you think in the future there'll be an instance where we don't need to have domain specific models like Med Lama law specific models or it'll be like general purpose everyone?

__  
Samudra Kanankearachchi   __54:19  
Uh.  
But businesses need it right? So I don't think that will be the case. At least you you have you will have derived derived models using generative general models because.

__  
Poornima Kahatapitiya   __54:25  
Mm.

__  
Samudra Kanankearachchi   __54:41  
Domains. They actually need it right? Probably in the short term instead of domain driven models. I mean this is intermediate state I would say. So what skills and what we see.  
It's a intermediate statement, but what really should happen is like a real fine tuning happened. Skill fine tuning should happen in the level so to make it a little native.  
Because it is slow, I write long term memory, it's very slow. I can see like when you execute how these models align into a process is pretty slow. But in if you take real human architecture if it is very much closer to.

__  
Poornima Kahatapitiya   __55:16  
Hmm.

__  
Samudra Kanankearachchi   __55:34  
Real brain like the neuroplasticity, then things are pretty fast, so I think that those adjustments has to be there. I don't think this will be the final way.  
Domains will adapt this since you don't have a fine tuning option because of the cost. Now we are playing it with the intermediate approach. That is how I think.

__  
Poornima Kahatapitiya   __56:00  
Yep.

__  
Samudra Kanankearachchi   __56:04  
Probably one year down the line things will be different like when when the nested learning that's it built into language models. So we will go away from this skill based approach.

__  
Poornima Kahatapitiya   __56:20  
I think with all of the now the researchers that they do, they're trying to reduce the cost of maintaining and hosting a model. So there'll come a time where we can host our own SLN in like a mobile phone or something like that.

__  
Samudra Kanankearachchi   __56:35  
Yeah, yeah, you know.

__  
Poornima Kahatapitiya   __56:36  
That that's like I think hardware wise if they enhance to that.

__  
Samudra Kanankearachchi   __56:41  
Yes, yes.  
I think in most of the use cases we are using just a fraction of the language model. So I I think in a way it's a waste infrastructure based. So so when you have your own hosted model I think what you will have.

__  
Poornima Kahatapitiya   __56:52  
Mhm.

__  
Samudra Kanankearachchi   __57:03  
Is a Shrinken model where which has your own essential elements, so it will be become more thinner and lighter.  
So you can host a private infrastructure with lesser cost, so that will eventually happen.  
I think what I experience is like having a private tiny language model was a trend that we discussed maybe one year back, one, 1 1/2 year back. Then I thought, OK, this will come rapidly.  
Where I can have my own private hosted language model running very fast and that is that was my impression at that time. But now one year on the line when I see I think the discussions at its discussion level, I haven't seen that.  
It's it has gone exponentially to a level that I feel OK, I can have my own private model or 9 NX can have own private model so that that is not there yet, right. So even after one year. So I think it's it's far, far.

__  
Poornima Kahatapitiya   __58:25  
Yeah.

__  
Samudra Kanankearachchi   __58:27  
So far from a hardware point of view to have a private language model for a company, still it's a it's a nightmare because of the cost.  
Factors. You can have tiny models but they are slow. Probably you can have private models to like smart systems because you are talking about on no selecting a switch very primitive command set. But if you are to go with this kind of medical term analysis.  
This is a kind of a complex domain. I think we are far from being private models.

__  
Poornima Kahatapitiya   __59:12  
Yeah, I also saw that right now they we don't have data to to train on, so they are running this data augmentation since synthesis data on Earth and training, yeah.

__  
Samudra Kanankearachchi   __59:23  
Yeah, yeah, yeah, yeah. Synthetic data, yes.

__  
Poornima Kahatapitiya   __59:28  
Yeah.  
But then there'll come a point in the future where there no will be no more real data. Everything would be either generated data or synthetic data, right? Yeah.

__  
Samudra Kanankearachchi   __59:42  
Yes, but as far as I think it's fine. By the way, I mean I I also have generated large collection of medical data. But if it does serve the purpose, let's say you, you know a certain pattern, a patient pattern.  
But you don't have the patient, let's say. So a very good example is Wilson's disease. So it's around, I don't know the ratio, it's a very low ratio that this this kind of patients find in the world, but their character.

__  
Poornima Kahatapitiya   __1:00:04  
Mm-hmm.  
Mhm.

__  
Samudra Kanankearachchi   __1:00:21  
If you can model using synthetic data and if you can progress with the disease and if you can find solutions to disease, I think I I think it it's vital to find out how synthetic data can be used in practical terms like.

__  
Poornima Kahatapitiya   __1:00:39  
Mhm.  
Um.

__  
Samudra Kanankearachchi   __1:00:42  
Data which mimic the real characteristics. So I think those are very important elements when it comes to like modeling finance, modeling medicine and even to modeling education.

__  
Poornima Kahatapitiya   __1:00:43  
Hmm.  
Yeah.

__  
Samudra Kanankearachchi   __1:00:59  
So I think that.

__  
Poornima Kahatapitiya   __1:00:59  
Yeah.  
I think they have a modeling physics, you know, like different physics situations, simulation, yes, yes.

__  
Samudra Kanankearachchi   __1:01:04  
Uh.  
Simulations, yes. And the whole simulations now now which happens in Iran war. So I think so very interesting space.

__  
Poornima Kahatapitiya   __1:01:13  
Yes.

__  
Samudra Kanankearachchi   __1:01:23  
As far as you have money, you can do.

__  
Poornima Kahatapitiya   __1:01:26  
Yeah.

__  
Samudra Kanankearachchi   __1:01:31  
Are there's any questions so I I can I can help you like if you have any specific cases in your own projects so you can reach me on this because this is one of.  
Very interesting area because my background also comes with this data like I'm a and kind of like my base degree and then thereafter after many years. So I work with the classic form of BIAIML.  
So manual flow, I know it. So now I can very easily relate what will be agentic form and I would love to see more projects are approaching in this like So what will be your future dashboard will look like?  
The I mean manual dashboard and what will be your agentic dashboard and what is your data analysis flow and how? I mean maybe the agentic analysis flow has to be completely different from how we have been looking at data in the past. So I think these are.  
Things to discover and the process to discover, so open to have chats discussions. So I'm actively working on this. So if you have any use cases, talk to me.  
I can help you out so together we can find out.  
OK. I think that's what I have been prepared for. No big plans. So we'll we'll try to try to coordinate with Claudia and we'll have another follow up session which I will go through some advanced ML techniques how we can.  
And use advanced segment for pattern detection or something like that.  
If no questions, I can wind up.  
Sounds like no. OK then have a nice day. Bye bye.

__  
Poornima Kahatapitiya   __1:03:56  
Because I'm.

__  
Claudia Dias __stopped transcription

---
