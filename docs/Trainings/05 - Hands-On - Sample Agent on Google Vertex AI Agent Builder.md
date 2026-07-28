# 05 - Hands-On - Sample Agent on Google Vertex AI Agent Builder

> Consolidated training documentation generated from the `Trainings/05 - Hands-On - Sample Agent on Google Vertex AI Agent Builder` folder.

## Source Files

- Article - Hands-On - Sample Agent on Google Vertex AI Agent Builder.docx
- Transcript.docx

---

## Article - Hands-On - Sample Agent on Google Vertex AI Agent Builder

# Hands-On: Building a Sample Agent with Google Vertex AI Agent Builder
Modern enterprise AI development is increasingly shifting toward agent-based architectures, where intelligent systems can reason, call tools, access knowledge, and autonomously execute workflows. A recent hands-on training session explored how to build such agents using Google’s Vertex AI Agent Builder, demonstrating how developers can leverage the Vertex AI ecosystem to create scalable generative AI applications.

This session combined a conceptual walkthrough of the Vertex AI platform architecture with a practical demonstration of building and interacting with a sample AI agent. The key takeaway was that Vertex AI provides an integrated environment where teams can select models, build agents, augment them with knowledge, and operate them securely in production. 

## The Vertex AI Platform in the Agentic AI Stack
At its core, Vertex AI is a unified cloud platform for machine learning and generative AI development. It allows developers to train custom models, access foundation models, and deploy AI applications within a single managed environment. 

The platform can be viewed as a layered architecture:

- __Platform Layer__ - Infrastructure and cloud services on Google Cloud
- __API Layer__ - Access to models and services via APIs and SDKs
- __Agent Layer__ - Tools for building AI agents with reasoning and tool usage
- __Governance Layer__ - Security, monitoring, evaluation, and compliance capabilities

This layered design enables organizations to move from experimentation to production-grade AI systems without leaving the platform.

Within this ecosystem, developers interact with Vertex AI in three main ways:

1. __REST APIs__ - Direct integration with services through authenticated endpoints.
2. __SDKs__ - Language-specific libraries (Python, Java, Node.js, .NET) that wrap API calls.
3. __Console/UI Tools__ - Visual interfaces such as Vertex AI Studio and Agent Builder.

While the console simplifies development, agents deployed through the platform can still be invoked programmatically via APIs once deployed.

## Exploring the Model Garden
One of the central components of Vertex AI is the Model Garden, which provides access to a wide range of foundation and partner models.

The Model Garden includes:

- __Google Gemini models__ for reasoning and multimodal tasks
- __Partner models__ from providers such as Anthropic, Mistral, and others
- __Open-source models__ from platforms like Hugging Face
- __Specialized models__ for tasks such as vision, translation, and speech processing

In total, the platform provides over 100 models that can be used directly or fine-tuned for specific applications. 

When selecting a model, developers typically consider factors such as:

- Latency requirements
- Reasoning capability
- Token limits
- Cost considerations

For example:

- Gemini Flash models prioritize low latency and fast responses, making them suitable for lightweight workflows or high-throughput systems.
- Gemini Pro models provide stronger reasoning capabilities, making them better suited for orchestration tasks or complex problem solving.

## Developing and Testing with Vertex AI Studio
Before deploying an agent, developers typically experiment with prompts and model configurations using Vertex AI Studio, which acts as a development playground.

Within the Studio environment, developers can:

- Select and test different foundation models
- Configure parameters such as temperature and token limits
- Test prompts and system instructions
- Observe output behavior before integrating the model into code

This workflow helps teams iterate quickly on prompt design and model selection before moving into full agent development.

## Core Inference Workflow
At the heart of most Vertex AI interactions is a unified inference method called __generateContent__, which acts as the main entry point for interacting with models. 

Vertex AI GenAI 

This call typically includes:

- __Prompt input__ (user message or context)
- __System instructions__ defining behavior and rules
- __Generation configuration__ specifying parameters such as temperature, token limits, and output format

The generation configuration also allows developers to enforce __structured outputs__, ensuring that responses are returned in a consistent format such as JSON. This is particularly important when LLM outputs must be directed into application workflows.

Additionally, each model response returns __u__sage metadata, including:

- Input token count
- Output token count
- Log probabilities for generated tokens

This metadata helps developers track costs, analyze model behavior, and debug responses.

## Structured Outputs and Reliable Automation
One common challenge when integrating LLMs into applications is the inconsistency of natural language responses. To address this, Vertex AI supports structured outputs, allowing developers to define the expected response format using JSON schemas or typed data models.

This ensures that responses adhere to a predefined structure-for example:

- Required fields
- Optional fields
- Default values
- Data types

By enforcing structured outputs, agents can reliably pass results into downstream services or APIs, making them suitable for automated workflows.

## Tool Use and Function Calling
A key capability of modern AI agents is the ability to interact with external systems. Vertex AI enables this through native tool interaction using function calls.

The typical workflow for tool usage is:

1. Define tools using OpenAPI schemas or function definitions
2. Allow the model to suggest a function call when appropriate
3. Validate the arguments before execution
4. Execute the tool in the application environment
5. Return the result to the model as context

The model then incorporates the tool response into its final answer.

This approach allows agents to perform tasks such as:

- Querying databases
- Calling APIs
- Triggering workflows
- Performing calculations

In essence, the LLM becomes the reasoning engine, while deterministic tools perform actual operations.

## Grounding and Retrieval-Augmented Generation
Another important feature demonstrated during the session was grounding, which helps reduce hallucinations by ensuring that responses are supported by trusted sources.

Vertex AI supports two primary grounding mechanisms:

### 1. Google Search Grounding
The model can retrieve information from the live web and provide citations for its responses.

### 2. Enterprise Grounding
Organizations can ground responses in __i__nternal data repositories, such as:

- PDFs and documentation
- Databases
- Knowledge bases
- Internal websites

This is typically implemented using Vertex AI Search or vector search pipelines, enabling Retrieval-Augmented Generation (RAG).

Grounding ensures that agent responses are traceable, accurate, and aligned with enterprise knowledge.

## Real-Time Interaction with Gemini Live API
For applications requiring real-time interaction such as voice assistants or streaming analysis, Vertex AI provides the Gemini Live API.

This API supports bi-directional communication using WebSockets, enabling:

- Voice-to-voice conversations
- Video frame analysis
- Real-time multimodal interactions

Although still in preview, the Live API demonstrates how agents can evolve beyond text-based interfaces into interactive multimodal systems.

## Operating Agents in Production
Once an agent is developed, it can be deployed using the Agent Engine, which provides a managed runtime environment for production operations.

Key capabilities include:

- Hosting code-based agents as scalable microservices
- Supporting frameworks like LangGraph and LlamaIndex
- Managing session state and memory
- Providing built-in telemetry and logging

The platform also includes enterprise governance features, such as:

- IAM-based access control
- audit logging of prompts and responses
- monitoring and observability
- security protections against harmful content

These capabilities ensure that AI agents can be operated securely and responsibly in enterprise environments.

## Conclusion
The hands-on session demonstrated how Vertex AI Agent Builder simplifies the process of developing intelligent agents by providing a unified environment for model selection, prompt design, tool integration, and deployment.

By combining capabilities such as:

- the Model Garden for model access
- Vertex AI Studio for experimentation
- structured outputs and tool calling for reliable workflows
- grounding and RAG for knowledge integration
- Agent Engine for production deployment

developers can move from simple prompt-based applications to fully autonomous agentic systems.

As enterprise adoption of generative AI continues to grow, platforms like Vertex AI are increasingly becoming the control plane for building, governing, and scaling AI agents in production.

---

## Transcript

__Agentri Training (Physical session)-20260306\_093226-Meeting Recording__

March 6, 2026, 4:02AM

1h 18m 14s

__  
Claudia Dias __started transcription

__  
Poornima Kahatapitiya   __0:04  
So team today we are basically going to talk about the Vertex AI platform and then the framework and basically I walk walk through you the main features within the platform and then also walk through some notebooks that I created on how we can use the platform and different features.  
So mainly if you take the Vertex AI platform, it's a cloud based unified platform for machine learning and generative AI applications. So you basically can.  
Use your training data sets and deploy your own machine machine learning models. That's called auto ML. As well as you can use some generative AI, it's not some. There's a lot where there is there are several components.  
So one thing is there's something called the model garden where you have the Google based foundational models as well as you have like partner models in that model garden as well where you can have access and you can talk to those models, LLM models and.  
So basically get your particular functions and data. So basically they have part models with anthropic, then with deepseek, then they have some.  
Small scale models as well from hugging phase. So it it has over 100 models there and then you can use each of them and then there are also specialized models along with LLM. So you have like Pali Lama and then.  
And then there are some vision models as well where you can use for different vision capabilities and translation capabilities and those kind of things. So what the platform offers is you have that model garden, then you also have something called the agent engine.  
It is a runtime environment where you can host, deploy and manage your agents. Then they have a new feature that they have introduced called agent design where you have like a UI flow of creating agents from the UI itself and deploying those agents.  
And then there is the whole governance part where you have, you can store your proms, manage your proms, manage your models, set your JNI evaluations, then set your observability. There are all of the agents that talk through it, say you can have logging, APM monitoring, different observability.  
And also you can set governance like security governance and ethical governance etcetera. So walk you through. So basically in vertex here you have the platform like I mentioned and then there are.  
Three main ways that you can communicate with the platform. So the first way is you can communicate through the APIs. So you have REST APIs for most of the services that are offered by the platform and you can these are authenticated APIs. So if you have created a Google project.  
There's something called the Google Authentication API. So via that API you can take a bearer token and through those bearer tokens you can connect to each of these different APIs with certain payloads and get results out. Then the 2nd way you can communicate with the platform is using SDKS.  
So you have SDKS for most of the languages. You have python.net, Java, Nodejs. I'll I'll show it, show them to you later. But with the SDKS you can communicate and what the SDKS do is they wrap.  
It's a wrapper over the APIs, so using that wrapper you can communicate with the platform as well. So the 3rd way you can communicate is using the console itself where you can log into the console and then using agent design and agent builder you can create your agents and deploy but when you.  
When you do that, you'll be vendor locked into a Google environment. So every time you want to configure your agents, you need to go to Google to do it. But once the agent is deployed, you can communicate with that agent with with the REST API.  
Um, so um.  
To build these agents you have something called the Vertex AI Studio where preliminarily you can set like the models and then the prompt configs for each LLM call and see how your LLM calls perform on the UI itself. So it's where you have like it's a studio where it's a playground.  
Where you can test your prompts and model configurations and see if everything is responding correctly and then you can translate that into your code. So the cool thing about Vertex AI is it has inbuilt.  
Safety response mechanisms where every time a response is generated out of Vertex AI, they have this inbuilt service to check for certain safety aspects that is for harmful content, sexually explicit content, hate speech, things like that. So you can set the threshold.  
The thresholds of how you want these to be measured and every time a response is generated out of an LLM, this would be measured against these different criteria that that's been set and it will be filtered out before you give the answer.  
So also Vertex AI has this advanced RAG engine. I think Sameer talked about this on a previous session, so I won't dig deep into it, but what the RAG engine does is you can host a RAG model. So you have something called the vector search.  
A vector search is a vertex AI is a vector database. Um so you can configure data uh vector database there or you can set like uh different rag corpuses. A corpus is like a knowledge and you can you can use it again into uh basically.  
Get your like base stage and stuff. Also with Gemini and most of the vertex AI models. So ideally with the Gemini models they support grounding. So what grounding means is.  
Whenever you get a response out, you can ground your response with citations and where the information came from. So there are two ways you can ground your information. One way is you can use Google search for grounding. So when you activate Google search.  
Every time you call the LLM, if it calls Google search, it will give you the citation references from where the information was taken. The 2nd way you can ground is within your own knowledge base. So if you can if you set like.  
Certain vector store or if you set like a storage bucket, you can ground your information within that.  
Or within the certain information that you uploaded there and then every time the LLM answers, it'll answer out of those information and information only and cite those resources. Not only, but it'll take those information out and you can cite those resource. So by default all of the calls within Vertex AI if you have hosted.  
Your agents with with agent runtime you can get cloud logs and observability within the vertexer platform itself. But if you're not hosting it on the agent engine and if you're hosting it manually, then you have to set your observability and logging.  
Based on your requirement.  
So basically like I said, you have this studio where you can test. That's the playground. Then you have the workbench. So you can basically connect all of these models within vertex AI to Colab.  
Colab is Google Colab is notebook where you can run Python notebooks and you can communicate with the vertexer platform. The other way is you can have this Google SDK. So this SDK comes like I said in multiple languages and you can get that SDK.  
And within your code itself, through the code you can communicate with the Vertex AI platform.  
So it is there is a certain aspect of a control plane within Vertex AI as well. So when you are talking to different resources within Vertex AI. So like I said how you can communicate with Vertex AI is you have to always be authenticated and it it's built to a Google.  
Visit but you can set like IEM roles and then service accounts where if you are using like an automated workflow you can create like a service account with certain permissions with different resources it can access.  
And then you can restrict how the agents communicate with the different resources within the Google GCP platform. So this can be to storage buckets, this can be to like BigQuery databases or fire store or different other things. So other things are basically it's the same as any other cloud.  
Platforms. You have the VPCs, the virtual private clouds, then the subnets, things like that. And then the other thing is audit clips.  
So the model garden, like I said, it's where you can see these multiple models. So I'll just show you what the model garden is. So the model garden looks like this. So you have like imagine is the image generation models that they have. Then you have VO which is for video generation.  
Then you have the text based models, LLMS as well where you have ranging from Gemini 3.12.5 to I think 2 but 1.5 is right now decommissioned. Then your partner models with LLM sorry Lama.  
Then also you have partner models with.  
Claude and then your partner models with Mistral with Jamba and there's multiple partner models as well. And then like I said, there are specialized models as well, like for an example if you want the image classification, you have these different models for that then.  
For translation you have these translation services, then text to speech. So you can basically categorize different or your different models and for those specialized activities also you have different models in this model garden. So how you can simply use a model is.  
Once you open up a model you will come to like this. This is the vertex A studio that I said where you can. It's a playground to test your models. So here you can basically select whatever model that you want. It can be a third party model or a fine tune model. So fine tune models are your own.  
Machine learning models so you can use auto ML to train your models and then deploy these models. Also auto ML. It's like a framework like if you have worked with AWS it's something like Sage Maker. So you can it controls the whole pipeline and you can hold this model and it will give out like a API.  
Endpoint and you can communicate with that API endpoint with your tune model. Um.  
So I'll just go to Gemini 3.0 and show you some things you can configure. So one thing is when you are selecting your model that that model will be either a thinking model or a non thinking model. So any model that is above Gemini two point.  
The five are all thinking models, so below 2.5 such as 2.0 flash 1.5 is decommission. Those are not thinking models. You don't have this thinking. So with thinking you have something called.  
You can set the level of thinking if you want to set a high level of thinking or low level of thinking. So what what happens with the setting up thinking is so you have a whole thinking budgeted the a set of tokens that are assigned for thinking.  
If you set a high level of thinking from your input tokens, a certain amount of tokens would be allocated for thinking itself. So your input token limit just for your prompt communication then gets less when you have high high level of thinking set. But so ideally with Gemini.  
2.5 You can set the thinking budget as well. Let me see if that's still there.  
Yeah, so you can set the thinking budget as well. So previously you can do that. It is Gemini 2.5 models where you can set the number of tokens that you want to set set aside for thinking. But now with the new models you can't set that. I'm not sure what the default amount of tokens is, but.  
Basically that's that's where thinking is used. So then you have this grounding. So grounding is what I mentioned earlier where you can ground the information, that is you can ensure that your information comes from certain references or.  
Certain area. So this can be on Google search or you can use your own data. It can be a rank engine or Vertex AI search as well. So what Vertex AI search is this is not the same thing I mentioned like vector search.  
So Vertex AI search is like a service offered by Vertex AI where you can set like your different marketing data or selling data, your website data, different things and it will. It's not a rag search but it it's a rag plus Elasticsearch mix kind of a thing so it.  
It'll it's it's a hybrid between elastic and like search something like that that's with vertex. So the other thing is structured output. I couldn't mention about that.  
Change the model to.  
So what structured output does is now whenever you're talking to an LLM, most of the time when you're running workflows and all, let's say you might want to take certain JSON outputs out so that whenever you're passing a certain content to LLM and you're getting the response out if you're.  
Passing it back again to another function, you might want to get a certain JSON output, but what happens is when you define the JSON output that you want in the prompt, it might not be always consistently giving the same response that comes out. There might be sometimes instances where it generates markdown sometimes.  
The keys are not properly formatted or there might be different various instances. So it's structured output. What happens is you can define like a Jason structured output that you want your response to come in. So I'll show that later in the demo how you can define that, but you can define like for an example if you want an.  
Inside the array, if you want an object, an area of objects, what needs to be in the area of objects? Then what needs to be mandatory fields? What can be optional fields? If mandatory fields doesn't have values, what is the default value that you want to pass? If it's a nullable value, nullable field, if it can be nullable, so you can define.  
Of that like you define a DTO and then in pipe. So it uses 2 minutes. One thing is there is a way you have to define the structured outputs in Google. So there is a format you can define it in that way or the other way is you can use Pythons. If you've worked at Python there's something called Pydentic. So Pydentic is like.  
You define the different BTU's and models, so you can define those pidantic models and those pidantic models also can be input. So what happens is when you have structured output, it always gives you gives it makes sure that the LLM always responds according to that structured output that you've given.  
So the other thing is you can set the region. So So what happens with this region is so for some models it supports global. So when it supports global, Google itself has its own load balance. So based based on the network traffic what it does is it routes to the.  
Closest possible server with the lowest latency, but for certain models, certain models are only within certain regions. So for an example if you take 2.0 flash, it only exists in certain servers. So you have like your central and it doesn't. I don't think it's there in the HR region, I'm not sure but.  
On certain regions only it's there so but when you have a certain region set, what happens is for an example if you set like US central one, that is where most of the US clients log into. So most of the applications are within US central one. So if you take a time period of about 6:30 PM in the evening that is when.  
The US time starts, the traffic becomes very large. So when the traffic becomes very large. So I'll just explain how these LLM calls happen. So there are two ways you can communicate with an LLM. So one way is you have this load balancing where what happens is based on the request parity.  
It falls into queue and based on your request where your request is in the queue only, it goes to the LLM. Then the second way is provision throughput. Provision throughput is expensive. You have to pay extra for that. So but what happens is it creates a separate instance of the LLM and you have a separate tunnel there where you don't.  
You have to go through the whole global traffic. Always your you have an independent tunnel to communicate with your LLN so it doesn't go through the global traffic. So but since provision throughput is expensive, most of the it's very expensive.  
Um.  
Let me see how much that is.  
Um.  
Yeah, but it's anyway a bit expensive. So what happens is with provision throughput. So since people don't use provision throughput, it uses the global load balancer when it uses that that.  
Depends on where your server is. Like I said, for certain time periods your latency would be higher than other time periods. So that's the difference between select in the region. Then the other thing is that I mentioned which is the safety filters that by default.  
This vertex AI provides the safety filtering so you can have either off or you can have set certain thresholds. You can block few block some block most so you have it for hate speech, dangerous content, sexual explicit content and harassment content.  
So the other things I think most of you know it's if you can say the temperature, the output token limit. So with Gemini 2.5 and above models you have an output token limit of 65,000 more than 65,000. Then you have something about the seed. So what the seed does is so if you take an LLM.  
Most of the time, but what an LLM does is it predicts the next sequence of tokens. So every time you predict the next sequence of token, it takes the highest probability and gives you a response. So if you ask the same question three times, you might get three different answers. So what from seed what they are trying to do is.  
They're trying. Whenever you have the same type of prompt that comes in, they they try to keep a reference to that prompt and if the same prompt is coming, they they have a. Also they are keeping a reference to the output tokens that are being generated.  
So with the prompt preference with seed, what happens is it generates like a randomized number and then once you set this number according to that number, what happens is the output it matches the output tokens and it it can continuously give you the similar type of answer. So you can 100% guarantee that the output tokens are going to be.  
But it uses to see to generalize these output tokens to match your previous output tokens so that you get a consistent answer, like mostly consistent answer if you're asking the same type of question multiple times.  
So then the other things are simple. You can either stream your responses, that is you get chunk by chunk or you can get after the whole generation is completed that is with this and then you can set system instructions also.  
Um.  
Yeah, so that's about the playground and the models.  
Um.  
Let's move on.  
Any questions? No.  
Yeah, so when you're choosing this model, so I I just set up a decision matrix because there are multiple models that you can choose so.  
What happens is you have to think about the certain aspects. So one thing is if you are using thinking models and if you are doing it with a very preliminary workflow, that is you don't need a lot of reasoning or thinking for you to get an answer and if your focus is on getting a quick answer.  
So the flash models are really fast. So what happens is it has very low latency and then for like static workflow executions you can. It's best that you can use flash models, but if you want certain high reasoning capabilities, if you're using orchestration or certain things.  
Ideally you can use the pro models, so the latest pro model is 3.1 right now. So we the the difference between the pro and flash models is there's a difference between the.  
Sizes of the input tokens as well, the amount of input token limits and things like that. So those type of things you have to consider when you're taking the model. So you you can also use partner models, but the difference between using partner models and models out of a text AI is.  
You don't get those safety features and you don't get the grounding features and the structured output. So those three are not available for partner models, they are only available for Gemini based models.  
Yeah, sorry.  
Um.  
So how you communicate with? I mean how you basically talk with vertex A and get your responses. So basically they the if you're using the API or the SDK, there's this function called generate.  
So that is what you use to communicate with your LLM model. So I'll show you in the demo what happens. So basically what you need to pass there is there's something called a generation config. So the generation config contains all of your model configurations, your temperatures, your structured output.  
If you had a structured output, what type of output you want and then what type of output you want. That is if you want a Jason output, if you want a text output, also it supports image outputs right now. So image output. All of that comes within something called generation config. So you have to pass the generation config into generate content. Along with that you have to pass the.  
Prompt so it can be your user prompt and then the system instructions as well and if you want to get the answer in a streaming fashion or if you want to get the answer after it has completed the functioning.  
Um.  
So Google by default offers with the SDK offers these things called paths. So paths is the way you structure the communication to the LLN. So here you can embed text.  
You can embed images as well. So images are embedded as base 64 strings so you can communicate with path. What happens is it creates this whole payload structure that needs to be structured in a way you can communicate with your LLM so you can have.  
The format it support, it supports text, it supports images, it also supports audio and then it supports video as well.  
So these are this is the generation config that I set said you can set like what type of MIME type you want. It can be application Jason application slash text or you can say application slash MP3 not show MP3 and.  
Different response times. Also with the response, when you talk to this LM, you get something called the usage metadata. So on the usage metadata you see how much amount of input tokens went, how much amount of output tokens were spent.  
Then you you can basically use that usage metadata to to calculate your cost. Along with that you also see the probability of selecting each of these tokens when generating output. So you see something called the log probability values. So you see for each response it made, what's the probability that went into choosing?  
In this output token, the other thing is if you have thinking enabled, you can also see the thinking process, the whole thinking part that the LLM did, what type of thinking it made and reasoning it made as well, so that can be used for tracing.  
And the debugging when you are doing uh uh development.  
So with all of the models that are within Vertex A, you can do tool interactions like you do with other models. These come as function calls. So you can define function calls and within function calls you can define the tools that you want to execute and then you can communicate with, I mean invoke those function calls.  
Just like you do with any other LLM. So there's a way you need to define your function call within the prompt and then you need to define the function call in a registry and then from that registry you need to map the function call on the LLM and then you can call the LLM basically. So that's what happens is what happens is you send the prompt.  
See in the prompt itself you identify the function call is required. Then it talks to the function registry, identifies the function, calls the function, gets the function output and then it incorporates that output within the LLM itself does this and then you generate the response out. So this is where the difference between.  
Assigning multiple tools to an LLM and then the multi skill approach and then the multi agent approach differs. So in the skill approaches what happens is you don't do this whole part. This part can be also done. So what happens is you don't have one prompt.  
You can have a prompt registry or that's called a skill registry where you have different prompts defined for different requests. So when the user sends a certain request, it looks at the request, it looks at its available skills. It then dynamically fetches that prompt at at runtime that's required and then it can do the whole other part.  
Functions the same. So with the scales what happens is you don't have to overload your context with a large prompt. You can have simple, smaller, smaller prompts and define it as scales and you can maintain your context window very small and based on the request you can load your instructions.  
Um.  
Yeah, this is basically about how you can enforce like certain validation, like I said, based on certain logarithmic parameters if if the log probabilities are not coming into a certain level. So based on the output that you get, you can have certain layers, middleware layers where you can check for this output.  
And then you can ensure that if certain conditions are not being met, those outputs are not passed back to your user.  
Yeah, so this is about grounding that I mentioned before where how you can ground and you can ground in two ways Google search and Vertex A search.  
Yeah, the other thing is the Gemina Live API. So the live API is when you have use cases where you have you need streaming responses or real time responses. For example like audio, like your speech, you have speech type of things.  
Things are like you want to get very you give a speech kind of a thing and you want to get the response at that time. It's a real time thing. You can use this live API so you have voice to voice and then you can have a certain video streams that you can input and then.  
You can do certain what you call analysis on those video streams and give it out frame by frame again. So live API is used for that. You can it. It can be done in text, video, audio in multi model but it's used for mainly real time streaming. But this is on right now preview mode. It's not on.  
In GA general availability, but it uses websockets like by by direction of websockets to communicate and get your answers.  
So the next one is batch predictions. So batch predictions is if you have large data sets and then you have a static. For example if you have like a a data set and you want to run an analysis on that data set and get a report out. So passing that all the time into your.  
Doing a synchronous call and asynchronous call won't make sense. I mean then you have to pass like let's say you have a data set of about 10,000 records, you'll have to do 10,000 requests and that takes a lot of time and.  
There's a lot of unwanted computational expenses and complexity there. So with batch prediction, what happens is you can upload your datasets into cloud storage in a JSON format, or you can upload it. You can add your datasets into.  
The query itself. Then you can run like you can either run a Cron job or you can run an event driven job whenever you upload for this to happen and then what happens is in the background it will run your whole LLM workflow and it's not going to be happening.  
Like you're doing a request, so like a normal LLM request, so it happens. All the things happen on the background itself, so Google will manage it for you the background task and then it will give out a it. After it completes its complete job, it will upload the responses back into your Google storage bucket.  
Saying like for an example, if you have 10,000 records and you want 10,000 reports, it'll upload 10,000 a file with a folder with 10,000 reports after it completes all of the 10,000 records. So that's what happens it.  
Batch predictions is asynchronous. So here you don't have to manage the asynchronous activity on your own or you have you need to like if you have 10,000 because you you want to maintain like splitting or things like that, you don't have to do it, you just can upload this whole data set into.  
To a BigQuery table or a cloud storage and then the LLM would pick from there, run the whole AI workflow and give the responses back into the storage bucket itself. So that is where best predictions can be useful.  
Um yeah, so the SDK. So the SDK is how you communicate and other way you can communicate. So it's just a wrapper like I mentioned. So what happens is here it has free tries, circuit breaking patterns.  
Like circuit breaking is like if if a certain Microsoft micro call service call is failing it can stop that or retry it and then time outs. All of that is handled by the SDK wrapper itself so you don't have to manually implement those things you can use out of the bugs from the SDK.  
Um.  
Yeah, before I go to these, I'll just anyone who has questions, I can just show you how some of these work as well.  
Um.  
All right. No questions.  
So let me show you how some of this work. OK, so so this is a notebook that I created to show how we can communicate with the vertexes. So I have a demo Google project and I'm using Mana 2.5 Flash.  
So like I said so this is how your this notebook will show you how you can communicate using the APIs and then this has I'll also show you how you can communicate using the SDK so.  
Like I said, when you're communicating with either using the SDK or the APIs, you need to have a Google project and you need to be authenticated. So there are two ways you can do that. One way is that is per user you have to download the G Cloud CLI and then you can run something called the G.  
Call out login and you can set like a default credential but that what happens there is for local development that's OK because then you'll be authenticating via your user account itself so but when you're going into production deployment.  
You can't use a user account at that time because there's no way of authenticating using a user account. So at that instances you'll need to create something called a service account. So creating a service account is not not that hard, you just have to go to GCPS IEM permissions.  
So you go into IEM and admin and then there's something called service accounts here, then you.  
Yeah, select your project and then you can create a service account here. After you create a service account you have to assign permissions to this service account. So Google by default has a role so like this is not like the so in in AWS you have.  
Standard roles as well, right? So similar to that IEM roles you have in Google also roles. So you have to set those roles so that you can have access to. For example, if you want vertex AI, you need to give either vertex AI complete access.  
Um.  
I think.  
Yeah so you can set like different like I I mean you have to set like the vertex AI permissions and yeah so here you see vertex AI user as a role then you can use vertex AI. So and then if you want to use like cloud functions or things like that you have to add those roles as well.  
And you can assign those permissions to the service account. And then what happens is you get like a JSON file. You can you get a downloadable JSON file. So you can have this JSON file like in your vault or like some sort of credential management system.  
And what you need to do is you need to. There's something called the Google Application credentials. So this is set globally as an environmental variable. You need to set this environmental variable to point to your service account.  
Then what happens is you can basically use this service account to authenticate. So what happens is now I I have set that service account and then this is the authentication endpoint for Google. So this is fine in any Google's resource you can use this authentication endpoint.  
And then you can and get the token for.  
So this is the URL to communicate with all of the the vertex AI model. So you have this AI platform APIs. Then you need to give your project ID and your location. So you can either give a certain location or you can set global here.  
Then you can you have to give the models that they're using here and then generate content. Generate content is the.  
API where you can call the and get the data. Um.  
So here then on the payload, basically you can set your system instructions and your user instructions. This is a simple way you can do it. But if you want to set like I said like model configurations and different generation configurations, you can set like the temporary to top piece.  
Stop sequencer when you want to stop. So for an example if you have like a multiple new lines coming in or if you have a certain stop keyword you can set all of those stop sequences and what happens is the stops generating content as soon as the stop sequence is made.  
Presence penalty and frequency penalty means if certain repetitive keywords are coming in, for example.  
For you can set like you don't want your response to have 99 X in your response. If 99 X is coming in, you can add like a presence penalty so that based on the presence penalty the LLM will not know not to generate 99 X when it's generating frequency penalties like if you have the similar word like if.  
If always and and and is generating, you can say like how many times you want N to be generated and if it's more than that it will stop generating N. So CD is what I said before that is if you it maps your input previous input tokens and output tokens and it ensures it tries to ensure.  
That you get a consistent answer. That's what you do with seed.  
The other thing is you the safety configurations. You can set the safety configurations like this where you so in the payload where you can set the categories and then the thresholds.  
So basically like you can then see like what type of safety threshold it was done. So for this it's it has I understood that these are negligible so it it has like a probability score measure that it does and based on the probability score.  
They have thresholds that are set based on the thresholds that you set here, and if it is greater than that, it will show that there's these kind of there's either hate speech or dangerous content, those kind of things. The other thing is the structured output part that I mentioned. So here.  
So this is where you can define a structured JSON coming up. So here basically this is the format that you need to define. So so there are things like if you want an array you can define this as an array. If you want a string as a string, if it's an object as an object, so when you define something.  
As an object, within the object you have to define the key value pairs and for each key what type of data type the value would be there. So for an example in my object I'm expecting a customer name and item, quantity, date and amount.  
And then I define like what type of data types each need to have. So when I then give the response give give like this type of user query I get the output in this format like this is the customer name value and these type of things. So this can be then Jason loaded so.  
I'll show you in this week.  
Yeah, you see something like so you get a very JSON output based on the one you have defined. So if you want nullable fields, things like that, you can define this needs to be nullable, this is this needs to be the default amount those types, then you can get these JSON outputs always.  
Uh.  
Yeah so this is about how you can use function calling with with the Gemini API. So you have to define like a function declaration and this has your function name basically. So this is my simple. It's like a currency exchange. You call this API and you get the currency exchange.  
So you define that function and then you define like the name in the function registry and then this description shows what this function would do so that the LLM knows when the question comes.  
Based on this description it will understand OK for these exchange rates because now this gives only exchange rates. I need to invoke this function. Then here then you can this gives the input parameters how the function needs to be called. So these are the.  
Input parameters that is expected. So you define those input parameters. Again, similar to this you you have to define the key and then the data type and then simply you can after you invoke you can get an answer so.  
Here you see like the thought. So the thinking model what type of thought went in. So here you see like average log probability. So this shows.  
Why the finish reason? So this can be either if you exceed tokens if the finish reason would be like tokens exceeded things like that. So this has actually because the generation has completed it has given then you get the usage metadata where you can. I said you can use for.  
Different calculations or different debugging. So prompt tokens is the user prompt, candidate tokens is how much of output prompts and then the total total token count. So on demand is the traffic type. But I said this is provision throughput on demand is based on the load balancing.  
And you get how many thought tokens were used. So there were 56 thought tokens that were used, things like that.  
So then what happens is you get this same, you get the answer by the function call.  
Yeah, so this is how you invoke the phone call and you get the answer. Yeah, this is the Google search grounding. So with the Google search grounding, what you need to do is there's something called a tool section on the payload that you need to enable in this tool section if you had this Google search.  
And here you can have like the in this inside this bracket you can have the parameters of which websites you want to talk to as well. So I I just have it blanket so that it does a normal Google search, but you can define like the website areas that it needs to search then it'll only search within those websites.  
As well and then you finally like you get the answer to like I have said vertex engine capabilities and site resources. So what happens is you you finally get the answer and you can see the web queries that was done. These are the web queries it has done on Google search and then also it it gives you all of the resources.  
It has looked at to get the answer. So these are the Google search resources. It has that. So the cool thing about this is you you don't need to do your web scraping or things like that. Using Google search it will search and it will give you.  
It will go to that website and it will get that information, scrape that content and give the answer back. That is how you can use the API. So the same thing, the same thing, you can use the SDK as well, but what the difference between the SDKS you need to you need to.  
Initialize a client, call this with the project ID and location and with the model ID. Then generate content is the function that you use to communicate with that generate API and get the answers. So it's similar to the other one. You have something called types generate config.  
Define the generation config. You can define all of the generation config like in the API and get answers.  
OK, so another thing with Gemini API is with the vertex AI and mostly it is again used with Gemini and there's something called context caches. So what the context cache is, is let's say you have large system prompts or like.  
Find information that you need to pass to every user query that you make. For an example, let's say you have a policy agent and you don't want to rack agent. It's just one policy document and you need to always answer within that policy document.  
What happens is you can set this information into a context cache so it is like a managed cache by Google. But the cool thing about this is anything that is fetched from the context cache doesn't add to your input tokens.  
So when you're calling the LLM, it doesn't add to input tokens, but and then you don't have to build a vector store and your rag engine separately like you don't need to have a rag agent or a vector store. What happens is this information. This can be a text or it can be like.  
Oh.  
Or you can put it into Google storage. So I just added these two example like papers into Google storage. So there are two papers. So let me try to show you what that is.  
So you see something like this this type of paper. So what happens is now if you're using an LLM and if you pass this as like a.  
ADF into the LLM like a basics code string. This would be added into input tokens but instead with context cache what happens is you can define like the time to leave for the context cache. It can be like it ranges from 30 minutes up to about a.  
Week. So you every time you do a call, what happens is information is taken from this context cache and it is added into your prompt, but it's not added as input to your prompt and it this information is also passed.  
When you're generating the output. So for an example here I have just added these two into Google storage and then added this as a context cache for like.  
This amount of time and so I I just say which paper focuses more on agent evaluation. So when I add this, so unless I add these PDFs as a basics depo or something like that to pass into the problem, it won't know.  
So the LM won't know, but with context cache what it does is since I've set a context cache here, it will use that context cache information to answer this question. So here it it says the first paper is about this and this is the explanation.  
So this can be used when you have like repetitive information or repetitive long prompts. So for example I I have this long base prompts. You can add text also you don't have to upload PDFs to Google store it. So you can have these large reference texts and all added into context cache so that if you have repetitive.  
LLM calls going in with using the same type of information. You can put it to a context cache so that it's not being used in your input tokens and to use that to answer. So here also like I have created the text cache and if I ask this question what are the key capabilities?  
Mentioned in the cache description. So I've just read about my client what my client does. So it will give an answer this what the client does is this, but my only input prompt is this from the context cache only this prompt was taken and this information was taken.  
So this is when you don't need to have rack agents and when you don't have multiple information you can use context caches.  
Alright, um, let's move.  
Anything OK?  
So on so I'll next talk about now. Now we know the development part of this using Vertex AI. The next thing is about deploying, packaging and observing. So for this only you have these agents one is.  
You have agent runtime. So agent runtime is where you can deploy your agents and host your agents as rest endpoints and you can communicate with those agents where you don't have to deploy a service manually on Kubernetes or like Fargate or whatnot it.  
This is a managed runtime where you can simply by the click of a button you can deploy that agent.  
Um.  
So in this agent engine, to use agent engine, you can use three main ways to deploy agents. One is you can have your custom agents built out of.  
A land graph or a framework and then you can use the agent runtime only to deploy agents. The other way is you can use Google's agent development kit. It is something similar to land graph, but it is an abstraction of the.  
Services provided by Vertexes. So it's not as you can't define like your orchestration graphs, orchestration reasoning where you have inbuilt different reasoning patterns and different communication functions. So with ADK you can use those functions and.  
Develop your agents and with runtime agent runtime you can deploy those agents and manage those agents. So what happens is with ADK and agent runtime you get a session memory inbuilt session memory.  
Uh.  
Mm.  
Yeah, you get inbuilt session memory. So the session memory comes in two ways. So you have something called the short term memory and then the long term memory. So short term memory is it maintains like an inbuilt cache where you don't have to deploy your own.  
Redis cache or any any sort of cache. It has its own cache where every time you have conversations or chat conversation it maintains that chat history and then it mean it gives you the short term memory in multi turn conversation. Then in the long term memory you have something called the agent memory bank. So what happens with?  
The agent memory bank is.  
It every time you set like it's for an example. If you've used a ChatGPT or cloud, you can set. When you add certain information, you can set those information into your profile. So similar thing happens with agent memory bank. You can add certain things into a profile.  
So that it doesn't take that short term conversation. So it goes into a long term memory. So what happens is under the hood is they have like a vector database. So what they do is they summarize this information and if you if you would say that add this to the long term memory it goes and adds this into the vector store and.  
And every time you're conversing, if a similar type of context is coming in, it uses the slack store to get that profile information and give an answer. I'll just show you how that works and it will make more sense.  
Um.  
Yeah so here now here I have just added like a state like now I have added a memory agent where it's like like if you use the BYD or something you can communicate with BYD and switch on the AC or things like that. So it's something similar to that where what what I've said.  
Is to do a certain voice action that is mentioning. So here what I've said is at at into the memory. I've said that I like to have my my temperature is 71 degrees. I want to have my temperature 71 degrees.  
So then this goes into my long term memory profile. So the next time when I ask a question.  
Like set the temperature the way I like it. It will set the temperature 71 degrees because it knows that previously I've set my temperature preference to 71. This goes into the long term memory profile. So that is how you can use long term memory. Short term memory is how you use like conversation chat issues. So that is.  
Something like if you have multi turn that here where you can add it to a session. So like I have add asked about this currency exchange again and I've said that always ask the use your function is only about currency exchange giving currency exchange so the next time.  
When I give the question, it will ask something like what currency exchange do you prefer? And if I give the currency exchange the the name, it will understand that it needs to perform a currency exchange so it it maintains like the conversation history there.  
So that is about how you can use agent memory so that that is an added advantage that comes with the ADK. And the other thing is with ADK is you can host this using runtime. So I've not hosted it but you need to define like a bucket where you.  
Where the what indicate what agent runtime does is it uploads your agent configurations into the bucket and using that bucket it will host that information host that agent. So other than that all of the communication and all of that looks the same.  
The AD key as well. It's just a wrapper on top of vertex SDK as well, but additionally you get these memories and runtimes, those things.  
Right.  
Yeah, so this is about the agent engine that I mentioned. And then yeah, when you host an agent with agent runtime default out-of-the-box, you get cloud tracing and login. So every time you call an agent, all of the prompts the toker.  
And so everything will be logged and you can see a trace of how this if you are doing function calls, what type of APIs will call, what type of responses you get, you get the whole trace as well.  
Um.  
Yeah, so this is about how we are, where we can use agent to engine runtime. That is, after you develop the agent when you want to deploy it, you can deploy it using agent runtime.  
Yeah, so I will not focus on that game scene.  
Yeah, the other thing is the evaluations. So another thing when we are doing development, one of the important things is about evaluating agents. So every time you do a prompter model change, you need to have a mechanism where you can run like different regression tests or.  
Certain evaluation, different ways to evaluate your your agent. So out-of-the-box, Vertex AI provides something called Gen. AI evaluations. That's an API. So in that it uses two main types of evaluations. One is called model evaluation, sorry computation evaluation. The other one is called.  
In computational evaluations, it uses 3 main matrices. One is rope, then you have BLU and then you have something the other one.  
Can't remember what the other one is. So anyway what the rogue does is it measures like your you you take the input text, you you take your expected output and then the output generated out of the module.  
Then you measure how similar your output is to your expected output. So this is not a semantic similarity, this is a keyword similarity. So it checks a keyword similarity or if how much amount, how many words within your expected output is there in.  
Your output generated. So you have rogue one means if you check for the first word, rogue L means you check for the longest common subsequence, then rogue 3 means you check for first three words, those type of things. Then you have something called BERT score merge score. So BERT score merge score is where you measure the semantics.  
Similarity between your output, expected output and the output generator. So there you you don't have to have a word to word matching. If the word is similar in the context then it will give you a better score.  
The other one is LLM as a judge. In LLM as a judge what happens is so I'll just show you that also. So in LLM as a judge what happens is we use a defined LLM model that will judge your agents output based on criterias that you set.  
So there's something called the 18 rubric that you have to set. So there you need to set like for an example. If you're looking for spelling mistakes, you can say need not to have these type of spelling mistakes and you can give like scores like 5 if there are more than 10 spelling mistakes, four if there are more than less than 9.  
Five mistakes, those type of. You can set a rate in rubric 2, three to one. You can set like a value and then what happens is based on the criteria that you've set and based on the ratings that you have set, what this LLM as a judge would do is it will judge it will take the output of your.  
Agent and it will evaluate that and give you a report out so.  
Here you can also give like the expected output. Again you have to define like the golden data set. So like now I have set like you have to give like what type of response you are expecting and then what happens is.  
So this will measure against the the output that you get against the expected output. So if you run this you will see like so this is computational metrics. So this is my expected output. So this is my prompt and this is my.  
Expected. This is my expected output. This is the reference and this is the output that I get from the model. So from that it has identified that rho Gale. So rho Gale means the longest common subsequence is 0.8. So higher this number that means it's not that good. Lower the number only it's good.  
So this is then the LLA message judge. So in the LLA message judge I've said that fluency needs to be clearly grammatically correct. You need to be faithful, provide the facts, these type of criteria and then I've said like.  
Plating rubric. So what happens is based on the outputs that I get, it will measure like this is the evaluation. Based on the evaluation criteria it will say like.  
Uh.  
Uh.  
Just not.  
Um, I can't see the.  
Yeah, I can't see the evaluation results for some reason, but you get like a table where you get something like this. You see like the quality of your answers, you get like you see the quality of your answers basically.  
Um.  
Yeah, so that's about evaluations. How you how you can use evaluations with vertex.  
Yes, well, Yep. So that is where you can use for testing, regression testing, things like that. When you in your CICD pipeline, you can use the evaluation API. Then the final thing is this model armor. So the model armor is another thing introduced by Vertex here that is for your security. So it it.  
You can have the model before you talk to Gemini and after you talk to Gemini or Gemini models or whatever partner model and get your responses where you can do.  
From the injection, prompt poisoning, data break attempts, all of the security attempts like you can have protection. It's like it's like a firewall for your LLM so you can have like data reduction. So what happens is when the response before you.  
If you have certain PII information, it will anonymize this or like mask this information before it goes to the LLM and after it comes from the LLM also it might you can if you want redact your data, then take detection, jailbreak, prompt poisoning, all of these things you can.  
Prevent from modulum. So it's basically a security tool, a security screening tool for LLMS that you use that also is provided out-of-the-box from Vertex AI. So you can use an API and basically set your different conditions and criteria that you want to.  
Uh, protect against and then uh.  
Uh, use that? Yep. So that's what I have for today. Uh.  
And yeah, I was.  
Able to complete it also.  
Yeah, so this is how the service account looks like. Uh, that's it. Any questions?  
Yes, I'm.

__  
Sameer Basil   __1:05:29  
Yes, for me I wanted to know about the long term memory and the short term memory. Like what are what is the sort of limits? What kind of limits do they have and how scalable is it?

__  
Poornima Kahatapitiya   __1:05:42  
Um, so uh.

__  
Sameer Basil   __1:05:45  
And what is it like typically used for? Like what are you? What are the like usual applications and what do you should? What shouldn't you do there?

__  
Poornima Kahatapitiya   __1:05:53  
Yeah, so basically if you are using, if you have a chat based conversation, you see you can use short term memory if you want to have like for an example human in the loop kind of activities or if you want to like let's say at the top of let's say you have a chat conversation at the top of the conversation you have asked.  
Something about it and if the user is asking back again about something that is at the top of the conversation, you can use short term memory there. So the other part where you can use short term memories in rag gauges where let's say.Um.Let's say you're building like something like a policy agent and out of the policy you are giving information. If the second question is also out of the same policy, you don't have to go through the whole retrieval process to retrieve that information back again if that information is found within your short term context and if you can answer within that short term context.That you have, you can use that short term memory to answer the question where you minimize the whole computation, cost and latency of calling, retrieving information from a regulation. So that is one way where you can use short term memory.  
In long term memories, what you can use is for an example.  
When you have workflows or things like that where you set profiles or set like predefined.  
I mean predefined conditions where now for an example, let's say you have a certain workflow. Let's say you have a a job where you fetch certain. Let's take the what do you call it? Percy for an example. So what you do is you always go through the.  
Internet and get potential customers, right? But let's say you're talking to certain websites and you want to always communicate with those websites. Let's say categories of websites, for an example only on Asia. Instead of always passing it in the prompt, you can.Set like a long term memory profile saying if the question, if the location of the customer is asking the question is from Asia, always only scrape through Asia then you don't have to always pass it. When you just simply put scrape it'll just understand OK this the uses.User has always expected the scraping content to come from Asia, so I'll use that to scrape. So that type of like when you want to set certain preconditions and all you can use the long term memory about the.What do you call limitations? So I think there is a time to live for long short term memory. It depends on how long a session is. Long term memory. Of course you can have it as long as you want.  
I'm not exactly sure of the costing behind it or things like that.

__  
Sameer Basil   __1:09:02  
Supported based on your like previous explanation. So it's it's faster than the rag, right? Because it's it doesn't have the extra additional step of retrieval, right? OK.

__  
Poornima Kahatapitiya   __1:09:10  
No, yes, yes. So there are two things I mean you can use. One thing is short. What happens with the short term memories, it will keep your conversation context. That's it. And if it can answer out of your conversation context, it'll answer.  
The other one is the context cache approach that I mentioned. So in the context cache you can have like defined information. It can be large documents or things, but it doesn't have to go through a rack and it doesn't. You don't need to always pass that information in in into your input tokens.

__  
Sameer Basil   __1:09:30  
Yeah.

__  
Poornima Kahatapitiya   __1:09:43  
For an example, let's say you like like you're answering out of a policy document, you can have that in a context cache and that information will be used to generate your answer. So the difference between short term memory and context cache is short term memory only keeps your chat conversation.  
That session context cache. You can input any type of data into it. You can load it and keep it for a certain time, so you can keep it up to a week. As far as I know, I don't have to check on it, but you can have a time to leave and then you can.

__  
Sameer Basil   __1:10:00  
OK. Yeah.  
OK, so it's always like time based, is it or?

__  
Poornima Kahatapitiya   __1:10:17  
It's time based here.

__  
Sameer Basil   __1:10:19  
OK.

__  
Poornima Kahatapitiya   __1:10:21  
But you can have like programmatically to say always if if time to leave it reset it. Yeah, yeah, yeah.

__  
Sameer Basil   __1:10:24  
Reset it again once when when it. Yeah, OK. Is there like token limits like that or?

__  
Poornima Kahatapitiya   __1:10:31  
Yeah, there is a minimum tokens for a for context cache is 1024. You need to have at least content for 1024 tokens and it can go up to I think.  
200,000 or something, I'm not sure.

__  
Sameer Basil   __1:10:58  
OK, it's pretty decent.

__  
Poornima Kahatapitiya   __1:11:00  
Yeah.  
10 MB.  
Goes up to 10 MB.

__  
Sameer Basil   __1:11:07  
No, that's huge then. OK.

__  
Poornima Kahatapitiya   __1:11:08  
Yeah, but minimum, there's a minimum amount. You can't have very small content. You need to have at least 2048 tokens.

__  
Sameer Basil   __1:11:17  
Hmm. All right. OK.

__  
Poornima Kahatapitiya   __1:11:20  
All right. Any other questions?  
Questions.

__  
Sameer Basil   __1:11:27  
Uh, just another question, Poornima. This is not something new about the seeding thing that you talked about with the LMS. I didn't really understand. Could you like, uh, explain that part again?

__  
Poornima Kahatapitiya   __1:11:34  
Yeah, yeah.  
Yeah, so So what happens is now if you if you are when you're using and so now with the and Geminate 3 models they have something called implicit caching also. So previously they didn't have implicit caching. So what happens with implicit caching is.  
Where you don't have to set the cache, where if you're talking to Gemini 3, always if that's your default model for a certain time period. I'm not exactly sure how long it is, but what happens is it.  
If the same type of prompt is coming in, it it will use that output. It has a set of output token so it it's like inbuilt cache where using that cache it will give you the answer back again. So instead of going through the whole generation part, otherwise it takes time for generation so you get a.  
Low latency and faster response with seed what happened?

__  
Sameer Basil   __1:12:33  
OK, so this is what they're talking about when they say like cache it or cache cache miss. When this, I think deepseek has like a the pricing is also different, yeah.

__  
Poornima Kahatapitiya   __1:12:40  
Yeah, yeah, yeah, yeah. Cache it or cache me 90% less pricing when you don't have to generate. But with seed what happens is now let's say you have to generate content always, then you can set like if if a similar type of prompt is coming.

__  
Sameer Basil   __1:12:44  
OK, yeah, yeah.

__  
Poornima Kahatapitiya   __1:12:58  
Similar type of output tokens are always generated out. So that's what seed does it it keeps it gives like a it's like a unique ID. It keeps like a unique ID for your input token and output token matching. So there's a whole inbuilt thing. I I'm not exactly sure how it works need to be be found that but what it tries.  
To do is if a similar type of input is coming in, it will always try to generate a similar type of output.  
So that is what seed does and what implicit cache in this is. It will not generate the output token at all. It will have a set of output tokens and use those output tokens to give you answer. That is the difference.

__  
Sameer Basil   __1:13:38  
OK. So so we generate the seed and we keep, we keep it on our side, right? And we when we call it again, we send the seed again.

__  
Poornima Kahatapitiya   __1:13:42  
Yeah, we have to keep it on safe.  
Yes, yes, yes, we send this e-mail here.

__  
Sameer Basil   __1:13:48  
OK. And like seat, I'm assuming it must be like a random chair, like maybe pretty lengthy also, but is there a chance that it can like what if two people get the same seat like randomly? Does it mean that is it shared globally or like?

__  
Poornima Kahatapitiya   __1:13:53  
Yeah, yeah.  
Then of course I don't know if when you randomize it if.

__  
Sameer Basil   __1:14:07  
Maybe it's long enough that it never. Maybe it's long enough that it never, you know, there's no possibility, like the likelihood is very low, but.

__  
Poornima Kahatapitiya   __1:14:10  
Yeah.  
Yeah, but but I think if you said the same seed, I think then they'll get the same answer. So I mean because it's just a unique ID, just a unique ID that you said it.

__  
Sameer Basil   __1:14:21  
Oh, OK.  
Yeah.

__  
Poornima Kahatapitiya   __1:14:29  
Um, I don't know where.

__  
Sameer Basil   __1:14:29  
By the way, I just realized like about cache, it's and I'm not sure whether you know this, but like do are caches like globally shared or it was just OK. So if I ask a question so like and I get an answer that's customized to me and someone else asks the same question.

__  
Poornima Kahatapitiya   __1:14:39  
Yeah, yeah, yes. So, uh, when you have.

__  
Sameer Basil   __1:14:48  
There's a chance that so if I have any sensitive data in the in my question and if someone else also hits the same cache, so that means data could leak, right? OK, OK.

__  
Poornima Kahatapitiya   __1:14:49  
Yes, yes, yes.  
Yes, yes, yes, yes, yes, exactly. Yeah, yeah.  
So to avoid that Sameer, you need to have provision throughput, but that's very expensive. So right now you have something called, what's it?  
You it's called. I can't remember what the name is, but yeah.

__  
Sameer Basil   __1:15:17  
But I guess, uh, they would also need to have that sensitive piece of information in the question itself. Otherwise they would miss the cache, right? So it's not, it's not that dangerous, I guess. Uh, OK.

__  
Poornima Kahatapitiya   __1:15:24  
Yes, yes, that's right. Yeah, yeah. But like that's where you can use model arm if you want to, like if you have very sensitive information to anonymize these things, redact, then you don't have those going into the model at all.  
So that's where Modelama comes in the picture.

__  
Sameer Basil   __1:15:41  
Hmm, yeah.  
OK, do all LLM models use the concept of the the caches or is it only some models?

__  
Poornima Kahatapitiya   __1:15:49  
A three above 2.5 Gemini models they use implicit caching, but like you said, I'm not 5% aware about deep sea. I don't if Claude also use it, but the latest models they have this inbuilt.

__  
Sameer Basil   __1:16:04  
OK, OK.

__  
Poornima Kahatapitiya   __1:16:14  
Like any other questions or?  
And I have a.  
Yeah, Varani.

__  
Vieronicka Kanesamoorthy   __1:16:23  
Yes, you said like for LLMS charge, we are giving the criterias to give the judgment. So in that case can we talk about like like what is that reliability and any any biasing?

__  
Poornima Kahatapitiya   __1:16:29  
Yes.

__  
Vieronicka Kanesamoorthy   __1:16:41  
Can we talk about?

__  
Poornima Kahatapitiya   __1:16:41  
Yes, yes we can. So if you can define those Veronica like saying if these type of inputs are coming in, consider them bias and if you can define like an ATM rubric for it, the LLM master judge would use it. So idea behind LLM master judge is you're you're like training.  
LLM to judge certain things based on the criteria that you have. So it it can be anything like for an example, let's say you you want to judge things based on 99 context, you can set those as well.  
So it it's just the instructions that you said.

__  
Vieronicka Kanesamoorthy   __1:17:17  
Right. Okay. Thank you.

__  
Poornima Kahatapitiya   __1:17:26  
Oh.  
Anything else?  
OK then, uh, sorry, Claudia, do you think we can wrap this up or?

__  
Claudia Dias   __1:17:59  
If there is no questions, we can wrap it up.

__  
Poornima Kahatapitiya   __1:18:04  
All right then. Thanks team. Thank you for listening in. Thank you. Yeah.

__  
Claudia Dias   __1:18:06  
Thank you, everyone. Excellent.

__  
Diyanada Gunawardena   __1:18:08  
Thank you. Thank you.

__  
Sameer Basil   __1:18:08  
Thanks.

__  
Claudia Dias __stopped transcription

---
