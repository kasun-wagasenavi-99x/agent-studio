# 03 - Combining Agentic Workflows with Classic ML Tasks

> Consolidated training documentation generated from the `Trainings/03 - Combining Agentic Workflows with Classic ML Tasks` folder.

## Source Files

- Article - Combining Agentic Workflows with Classic ML Tasks.docx
- Transcript.docx

---

## Article - Combining Agentic Workflows with Classic ML Tasks

## Beyond Prompts: Combining Agentic Workflows with Classical ML for Enterprise-Grade AI
As organizations accelerate their adoption of agentic AI, a critical realization is emerging - large language models (LLMs) alone are not enough. While agentic systems excel at understanding unstructured inputs and orchestrating actions, classical machine learning (ML) remains essential for statistical rigor, forecasting accuracy, explainability, and deterministic behavior.

This session explored how combining agentic workflows with classical ML tasks creates more reliable, scalable, and enterprise-ready AI systems using a practical Sales Agent proof of concept (POC) built with Xians.ai and ML.NET.

## Agentic AI: Intelligence in Motion
Agentic AI systems are typically powered by LLMs and operate within structured workflows. They:

- Interpret natural language
- Decide which tools or services to invoke
- Execute multi-step processes
- Respond conversationally

In this architecture, an LLM acts as the reasoning engine, while the workflow layer ensures coordination, state management, and orchestration.

Platforms like Xians.ai serve as a control plane for such systems. Importantly, Xians does not define how agents “think.” Instead, it provides governance, orchestration, monitoring, multi-tenancy, and durability around agents built using other runtimes (such as Semantic Kernel or Microsoft MAF).

In simple terms:

- The agent runtime is the brain.
- The control plane is the nervous system.

But even with this powerful setup, LLM-driven systems have limits.

## Where Classical ML Still Dominates
Classical ML is built for statistical learning on structured data. Unlike LLMs, which process language probabilistically, classical ML models are:

- Deterministic (same input → same output)
- Designed for large datasets
- Statistically explainable
- Optimized for numeric prediction

Common ML tasks include:

- Regression (predicting continuous values)
- Classification (assigning categories)
- Clustering (grouping similar data)
- Time-series forecasting (predicting future values from past trends)
- Anomaly detection (identifying unusual patterns)

Frameworks such as TensorFlow, PyTorch, and ML.NET enable training and deployment of such models.

Unlike LLMs, these models do not struggle with context windows. They can process tens of thousands or millions of structured data points without hallucinating.

This makes them ideal for enterprise use cases requiring accuracy, auditability, and reproducibility.

## Key Differences: Agentic AI vs Classical ML
The distinction becomes clearer when viewed side by side:

__Capability__

__Agentic AI (LLMs)__

__Classical ML__

Natural language understanding

Excellent

Not applicable

Determinism

Non-deterministic

Deterministic

Large dataset handling

Context-limited

Scales to large datasets

Statistical forecasting

Weak

Strong

Explainability

Narrative-based

Metric- and coefficient-based

Tool orchestration

Yes

No

LLMs are exceptional at reasoning over unstructured input and deciding what to do. Classical ML is exceptional at producing statistically grounded outputs.

The real power lies in combining them.

## The Sales Agent: A Practical Demonstration
To demonstrate this integration, a Sales Agent POC was built using:

- Xians.ai for orchestration
- Microsoft MAF as the agent runtime
- ML.NET for time-series forecasting
- Public U.S. retail sales data (2020-2026)

### How It Works
1. A user asks: *“Can you provide retail sales statistics?”*
2. The agent interprets intent.
3. It invokes a sales data service.
4. ML.NET processes the structured dataset.
5. A forecast or statistical summary is generated.
6. The agent explains the results in natural language.

For forecasting, ML.NET’s time-series API (SSA-based statistical prediction) was used. The model runs deterministically. When tested in separate chat threads, it returned identical forecast outputs for the same inputs-proving that the prediction engine was not influenced by LLM context.

This separation is crucial, and the LLM does not compute the forecast.

It delegates forecasting to ML and then explains the result.

## Why This Matters for Enterprise Systems
LLMs struggle with:

- Large-scale preprocessing
- Missing data handling
- Statistical normalization
- Pattern consistency
- Reproducibility

For example, if a dataset contains 20,000 rows with missing or noisy values, an LLM cannot reliably preprocess it step by step. A classical ML pipeline can.

Similarly, in anomaly detection or forecasting tasks, LLMs generate plausible explanations-but cannot guarantee statistical validity.

This is why deterministic ML pipelines should handle:

- Data cleaning
- Feature engineering
- Scaling and normalization
- Model inference

The agent should only:

- Understand the user request
- Trigger the correct workflow
- Present results conversationally

## From Tools to Deterministic Workflows
In the POC, ML services were initially exposed as “tools” for the agent. While functional, this approach introduces risk:

- The agent may hallucinate tool usage.
- The execution order may vary.
- Outputs may become difficult to audit.

A more robust pattern is:

1. Encapsulate ML steps into a deterministic workflow.
2. Predefine preprocessing → inference → post-processing steps.
3. Let the agent pass structured parameters into that workflow.
4. Return validated output.

In this model, the agent becomes an interface layer-not a decision-maker over statistical processes.

This significantly improves governance and reliability in enterprise systems.

## Advanced ML Integration: Training and Model Portability
For more sophisticated scenarios (e.g., deep learning forecasting or image recognition), frameworks like TensorFlow or PyTorch are required.

Trained models can then be exported using the Open Neural Network Exchange format (ONNX), an industry-standard model packaging format that enables interoperability across frameworks. These models can be:

- Hosted as services
- Loaded into ML.NET
- Integrated into agent workflows

This separation enables powerful hybrid architectures:

- Python for training
- ONNX for portability
- .NET for inference
- Xians for orchestration

## Cost and Efficiency Considerations
When it comes to tasks like image classification:

- LLM-based vision models are flexible but often expensive.
- Specialized ML models can be optimized for edge devices.
- Lightweight deep learning models can outperform LLMs in both cost and efficiency.

For production-ready classification models, datasets typically require:

- 10,000\+ labeled samples minimum
- Proper validation and testing splits
- Bias-variance management
- Overfitting control

In practice, datasets of 150,000\+ samples produce significantly stronger results.

For unsupervised scenarios, clustering algorithms such as K-means can group embeddings without labels. These clusters can later be manually labeled or used for downstream training.

## CRM and Enterprise Applications
In CRM systems, this hybrid model becomes especially powerful:

__Agent handles:__

- Lead discovery queries
- Conversational enrichment
- User-driven exploration

__ML handles:__

- Lead scoring
- Data validation
- Deduplication
- Anomaly detection
- Forecasting

For example:

- An agent answers, “What’s our Q2 sales forecast?”
- The ML service computes it.
- The agent explains the result clearly.

This produces a system that is:

- Conversational
- Deterministic
- Auditable
- Scalable

## The Architectural Takeaway
Agentic AI is not a replacement for classical ML.

It is a coordination layer.

LLMs are exceptional at:

- Language
- Intent detection
- Orchestration

Classical ML is exceptional at:

- Statistics
- Prediction
- Optimization
- Deterministic computation

When combined using a control plane like Xians.ai and a structured ML backend such as ML.NET, organizations can build AI systems that are not only intelligent but reliable enough for enterprise production.

The future of enterprise AI will not be prompt-only.

It will be workflow-driven, statistically grounded, and intelligently orchestrated.

---

## Transcript

__Agentri Training (Physical session)-20260220\_093412-Meeting Recording__

February 20, 2026, 4:04AM

40m 18s

__  
Claudia Dias __started transcription

__  
Kavish Nanayakkara   __0:12  
OK, So what I'm going to discuss today is about how combining agentic workflows with classical ML task can do great things and how why we are to like why we need why why there's a need where ML general ML task.  
Ask to be integrated with the agentic workers so.  
And so when it comes to agentic workflows and agentic Ki, we all know that it's basically driven by a LLM. So everything underneath is what actually happens is a processing unstructured data into.  
To a deterministic flow that where we can make decisions at the end of the day. So which is driven by and and there are so many technologies currently associated then we all know like CN's platform now acts as a.  
Orchestrator to try like orchestrating the infrastructure and everything to back the other frameworks like MFMF and Lang Jane or any other sort of HNDKI frameworks.  
And so that's what HNTKI is in a nutshell. So when it when we go to what classical ML is like, it's basically not actually.  
Totally processing the unstructured data, but also it's the it's a broad area where even a JDKI will fall into and as a subject and in this in this area we mainly focus on generating statistics.  
And which involve explainability and so many things. So there are so many algorithms as well associated in classical sort of ML process where in HDKI we see that we just provide a prompt and either in non deterministic manner there would be.  
Certain tools to be executed or else there can be workflows that are written in a deterministic manner and dynamically values would be plugged based on the framework we used and several things will be processed sequentially on the deterministic.  
So in end of the day, what actually happens is that user gives a prompt and the prompt or the initial trigger would be the user or scheduled workflow something and then we exactly know that the data that comes is unstructured then. But in classical ML there are different.  
Problems that different algorithms would be solving out, not a generalized solution so that it can be like a regression type of thing would be used to solve regression sort of problems like when we have a continuous series of values and.  
To predict or to generate the next value likewise and classification sort of algorithms would be used to classify whether to what cluster or pool this value should belong and all. So likewise clustering and then we have time series forecasting.  
Consider or we look into the past data and predict the next data like using lab counts and all. So likewise and anomaly detection sort of things. So this is where.  
Uh, classical ML would play handy over the HNTKIOMLLM driven task. So for certain frameworks that we mostly use in classical ML sort of environment is.  
TensorFlow and Pytorch and Scaler for simple sort of algorithms and algorithms and mainly TensorFlow and Pytorch for training or deep learning sort of algorithms and all. So for.net sort of environment I found this.  
Ml.net which is pretty much similar to the Sklearn library or the Saklearn library and also bit of Tensorflow. So it provides tools like that can that have API's that have the.  
Actually that the APIs that provide several endpoints to solve several problems like regression, sort of classification and everything and also to even to train neural networks and models. So this has several things like you guys can go through it like.  
How to do sentimental analysis, product recommendation, price prediction and all. So in this training session, I would be focusing on the sales forecasting part and how we can do it using ml.net integrated with CNCL.  
So uh, going ahead. Um.  
So how Agent DK differs from classical ML was something I spoke about. So basically converting mainly dealing with unstructured data-driven by a user, but classical ML has its own.  
Flavors for different problems to be solved, not a generalized solution. So strengths and weaknesses are like very good at understanding natural language and everything, but the classical ML it's not like that. So determinism comes here like AJTKI, we have a certain level of.  
On determinism in here because it's LLM driven, we don't know actually the output. We can't exactly expect this is going to be the output. Rather we try to uh hard code the determinism within the code unless that we can't exactly.  
Predict the output. But in a classical ML it is reproducible and when it comes to large data, we know that when things are LLM driven, it comes to this bottleneck where the context.  
A window comes as a challenge, so anything that goes beyond or comes near to the context window starts hallucinating or producing. But when it comes to classical ML, there is no limit in such a way like because it's on to our end on what we.  
We do and what we train and how the algorithm is designed. So and the explainability and explainable AI also came along with the LLMS because it's hard to predict and but when it comes to classical ML we know how to predict and everything. So these are few of the.  
Strengths and weaknesses. So um.  
So what problems each source is different. So by combining them together, actually we can do pretty much good task like solve a good amount of problems like where we need to involve some statistical data, but it cannot be.  
Done using LLM where the context window get pushed beyond and how we can use classical ML to get the summary or the statistics out of it so that we can feed an agent or LLM to generate the.  
Write out so.  
Um, so a mail task and algorithms like in industry would be like uh I rema as I say profit to LSTMS like sort of RNS would be used for uh time series sort of uh uh forecasting stuff.  
And likewise for classification these things and clustering views came in. So these sort of algorithms likewise and.  
So hope anyone have no problems. Um.  
Then moving ahead, so I would be demoing a real world agent that use a classical ML and also how the agent AI would back it to use a natural language and do a task.  
So in here I designed a sales agent, so the target was to actually come up with the super office data set. But As for the time being I couldn't make it set up, so I thought of going with the open source like openly available public.  
API to get the pull the data and do the develop the solution. So then I used this census data from USA like a data set about retail sales.  
And then I pull it to like from 2020 to 2026. Then I used the ml.net and along with CN's and MFA as the agent EDKI.  
Backbone and classical ML as a service to get the forecasting predictions and also the statistics so going forward.  
So this was a instance of the sales agent I ran. So if I ask can you provide some retail sales statistics, it was able to get the retail statistics as per the January. This is for the last like most updated latest.  
Data's latest information like it's in the like in the data set. It's only provided until January 2026. So it pulled the data and did the analysis and gave me this summer and if I asked to do me a forecast prediction for the next month.  
And it it did a forecast prediction to the next month. So it was it says that on the next month it is going to be approximately this much. To test this I use another another topic and just use the same prompt.  
So make to make sure that it's not uh biased to this sort of uh data which it uh produced in the chat context. So as per the other thread it.  
Gave me the same Uh forecast prediction. So proving that the forecasting it uses the forecasting algorithm on one end and did the forecasting based on the Uh uh time series forecast algorithm I have been using so.  
If I move to the code.  
So in services I use this the sales forecasting service. So in here I use the Microsoft ML like transforms and I use this time series API.  
And over over here I have created set up a simple service to get the forecasting summary and the time series. So on the sales data service I have written the necessary functions to.  
Get the time series data and the next predictions and everything and provided them as tools for the sales sub agent and next after doing that I have registered that agent as a supervise agent to the.  
CN's agentic orchestration platform. So this is how it was done. A very very simple setup. So one like this, this I did this in this way for the time being, but this is not the best.  
Way of doing it. So in this case I have been plugging them as tools for the agent. So now here comes the issue where like when it comes to this enterprise grade sort of applications when we give the agent this as tools, it's OK.  
See till the tools bulk is less it will know how to it will figure out things, but still it will hallucinate and we can't explain the output. So I would say as improvement what we can do is we can actually.  
Get the services and write a separate workflow, a deterministic workflow where for each of the scenario when we provide the year or the date to which the forecast prediction should be done and it runs the flow and gets me the exact output to the.  
Yes, dammit.

__  
Sameer Basil   __13:39  
Yeah, it's Kash. So here do we? So you get the data while the agent is running, right? And so where do we, where do we like train the sort of ML model?

__  
Kavish Nanayakkara   __13:45  
Yes, it fetches it.  
Yeah, so in here I'm using just algorithm for the forecasting. So from the API, so it's  
1.  
So I create a time series engine and then use this time series. It's a very very statistical sort of prediction model, very naive sort of a model. So in a in a production grid this won't work like this is from transforms time series.  
So in that case we will have to create a a separate model like in in this case I'm just feeding the data view into the pipeline and then feed it to the model and then.  
Use that specific forecasting engine to predict. So this will statistically do a prediction, but not not an exactly accurate prediction. So where an accurate prediction would come is as you said.

__  
Sameer Basil   __14:51  
Outlook.

__  
Kavish Nanayakkara   __14:55  
We will have to be concerning about training a specific model. In that case where it can be sort of a model that involves attention mechanisms as well to like identify the statistical patterns and everything in the forecasting.  
Series like it may involve like more than classical ML like deep learning sense as well. So in in such a pipeline we will have to. I don't think along with ml.net we can't we we will be able to do it because it will need a.  
A powerful framework like Tensorflow or Pytorch where we will have to write a script to train the model based on the latest data and then we host that model on a another like we can actually get the ONX type of like there is a.  
Like there is a extension type called ONX like for models we have we have ONX can be easily integrated with any of the frameworks. So then Microsoft ML supports this ONX sort of model type. So then actually we can write a Python script, train the model for this data set, then we can actually.  
Actually use that model in here in the workflow itself with the Microsoft ML and we can use to to do the predictions so that that is possible or else we can host that model as a service and then use that service as I have used in here.  
So that's that was how this was done then.  
Uh.  
So for the POC I used theml.net so it offers this sort of classical ML algorithms where I can do it because if I didn't use this I won't be able to actually.  
Let's say the data set is data set can have around 20,000 rows of data might exceed that even. So each of those data points we need to preprocess it. So some may lack missing data or it can contain noisy data and everything. So these things should be preprocessed.  
And remote, but LLMS don't understand how to do each of these preprocessing steps and match the attention only for the most important vital data and also to happen it on a sequential manner. It doesn't know it and it might hallucinate in missing data. So this is where the.  
ML algorithm would come into handy. Then using that we can actually generate the values and then it definitely the LLM model will understand. OK, this is it so.  
Some more problems it can solve is like image recognition. One of the a beautiful area like something is something like this like for an example face detection.  
Like LLMS to understand the visuals, but to understand human faces we will have to pre train them and again host those LLMS which would be costly. But actually we can train a simple model like for an example in.  
Google from teachable machine so this supports like training.  
Sort of classification models. So we can simply train a classification model for let's say a company that has 10,000 people and then for those phases and we can actually use this Onyx model along with ml.net to.  
Classify the faces and so the agent would be able to understand who with whom that with whom the agent is interacting. So that's one place where.  
This.  
Like connect combining classical ML and HDKI comes in handy and anomaly detections. So it's also another area that LLMS do fail because again due to the.  
Huge context, length of data and also a pattern matching if it is not trained because LLMs are trained on general data, not specifically for that, so it will fail in that end and recommendations and ranking like if we ask an LLM to generate a confidence.  
Level. Of course it will generate, but we can't ensure it because we can't explain it on the on one end because we don't know how exactly generated that score. It is basically based on the semantics. So it says OK, it's something like this. It's basically like human thing can.  
You a value but but ML models can actually do this ranking recommendations when we train it for that specific task really well then like statistically then how VN attention mechanism works so.  
Then like CRM sort of like enterprise grid applications. So when we come into these CRM, CRM applications like we are we are I would fit would be like lead discovery then enrichment sort of things and everything so.  
So in in these things, like even in enrichment, enriching fields and finding data out of the web, it still needs a sort of intelligence. Well, let's say if I use playwright, playwright would pull so much of data and like.  
The LLM model would be comparing each of these everything. But what if I could get them all to a structured table where only I consider the very necessary attributes I need and then I use a preprocessing algorithm or?  
Some sort of algorithm to clean whatever unnecessary and then use it to feed the LLM to get the most relevant ones. So it would do a better job than just scraping the so likewise.  
And also like generating scores like when it comes to validations and all.  
ML is, uh, more strong, so.  
And uh, yeah, so that's my presentation. So uh, any questions you guys have to ask?  
Yes.

__  
Sameer Basil   __22:02  
Yeah, this is more of a curiosity, Kavish, like in terms of cost, like cost or like compute power needed like ML models versus LLM models, let's say for example image classification.

__  
Kavish Nanayakkara   __22:05  
Yeah.

__  
Sameer Basil   __22:19  
The example you gave, which is like face identification, like an LLM can't do that, right? But let's say something that the LLM can do, like classifying maybe an animal, right? You take a photo like of a dog or a horse or some kind of animal. That's something an LLM can do generally pretty well.  
Would it be better to do it using an LLM or like a image classification like ML model? Like what? Is it more expensive? Are LLMs more expensive than the other or like what are the costs like?

__  
Kavish Nanayakkara   __22:48  
Yeah. So I like when it like so the caption comes here like whether this both of them are suitable in terms of accuracy like like when when we rank it on like considering the accuracy factor.  
So whether LLM would outperform the LML deep learning model will let do the best job. So it depends on how both of them are trained on one end and when it comes to cost when we have deep learning models that are trained on very huge amount of data.

__  
Sameer Basil   __23:04  
Yeah.

__  
Kavish Nanayakkara   __23:22  
And if it is not optimized, it will actually cost more when we try to deploy it. So that that comes as a issue. But like I was working for the previous few days on my if I be related to this image recognition and image processing stuff.  
So I came came across this Apple's this mobile flip sort of a model which is very optimized and does a pretty good job in a classification sort of task where it is very good in classifying images of let's say a cat and a dog and.  
Generating a score how like whether if I say if I give cat and dog 2 tags and if I ride 2 images of cat and a dog, it really generates a good score but also possible to run on edge device.  
So this is also another research area like most of the industries push like optimizing the models to embed them on a edge device. So when this happens, of course we can actually run that model on a a simple like it won't constrain more resource.

__  
Sameer Basil   __24:13  
Yeah.

__  
Kavish Nanayakkara   __24:29  
In that end, it would be less costly to run such a model and get that classification task done, rather using the vision ability or LLM to process the image so.

__  
Sameer Basil   __24:44  
Yeah, OK. And another just a follow up question when training let's say in a use case like images like what are what is the can you give us a sense of like the data set size for training like how like roughly how many images do we need to sort of I know it depends on the model as well but just this.

__  
Kavish Nanayakkara   __24:45  
Yeah.  
Yeah.  
Yeah.  
Yeah, yeah, so yeah. So what what I found is like the data set actually should be around more than like 10K. So if it is below that it's it, it, the accuracy is not that good because.

__  
Sameer Basil   __25:04  
Uh, yeah.

__  
Kavish Nanayakkara   __25:18  
Not only the accuracy we have this, we need to make sure the model that we trained is not overfitting as well and underfitting and on the other hand we we also need to ensure this bias and variance trade-offs of the model.

__  
Sameer Basil   __25:25  
Yeah.  
Yeah.

__  
Kavish Nanayakkara   __25:34  
And to do all of these, we need a very good validation data set, evaluation and a training set. So to to have all these things, we need a very diverse, very, very big amount of data. So the data set I deal with was 150K.  
Previously and it did a good job, so I feel like it should be at least above 10K of a data set for us to have a like a production ready non bias accurate sort of a solution.

__  
Sameer Basil   __26:08  
Yeah, so 10,000 plus images of like pre labeled and you know, stuff like that, right? OK.

__  
Kavish Nanayakkara   __26:13  
Yeah.  
Yeah, it depends because sometimes we don't need to actually have a label data set. Like in machine learning we have these supervised, unsupervised. So in in sort of unsupervised manner we can go with clustering algorithms to like we can embed those images.

__  
Sameer Basil   __26:21  
Yeah.

__  
Kavish Nanayakkara   __26:32  
Get the embeddings out of a, like let's say a transformer or some sort of a expert. Then we can use those embeddings to cluster the entire image pool and based on the clusterings we produce, we can actually deeply have several levels of clusterings as well.  
So we can actually oversight them and see at which which level the clustering has happened really well like images and then we can actually have tag have tags on them or we can directly use those clustered clustered images to train a model as well. It depends.

__  
Sameer Basil   __27:07  
OK.

__  
Kavish Nanayakkara   __27:07  
But it's really good when we have a label data set because it's easy to do it in a supervise man.

__  
Sameer Basil   __27:15  
Yeah, alright.

__  
Kavish Nanayakkara   __27:22  
Any other?  
Seems like I went too fast. Uh, it's 10.  
OK.  
Oh.

__  
Claudia Dias   __27:55  
If no one has questions, we can probably wrap up the call, but oh yeah, OK.

__  
Sameer Basil   __27:59  
I have one more question.

__  
Kavish Nanayakkara   __28:01  
OK. OK.

__  
Sameer Basil   __28:01  
In in clustering Kavish, just to just so that to make sure that I understand it. So in unsupervised learning, so let's say let's take the previous example of like specifying images. So I I do images of animals, it can't.

__  
Kavish Nanayakkara   __28:16  
OK.

__  
Sameer Basil   __28:20  
It can't really classify it, so it's the only use case we can use it for is something like visual like similarity or something like that. OK.

__  
Kavish Nanayakkara   __28:28  
Yes, yes, yes.  
So it's not like we can cluster them end of the day clustering them. We can have levels like there are there is this aggregation sort of clustering and hierarchical clustering where there are different algorithms we can use like K means.

__  
Sameer Basil   __28:38  
Yeah.

__  
Kavish Nanayakkara   __28:49  
To cluster things. So in that case more similar embeddings would gather together forming clusters. So still we can chunk those similar embedded clusters into more clusters.

__  
Sameer Basil   __28:51  
Yeah.

__  
Kavish Nanayakkara   __29:05  
So at a at a point we end up into a fine grain grain or like a leaf nodes where we have very similar ones clustered together. So we we need to see at which level the clustering has happened so well.  
So at at that level, actually we can label that data set as well, like this is cats and this set is this group is going to be dogs likewise, so it's possible.

__  
Sameer Basil   __29:37  
OK.

__  
Kavish Nanayakkara   __29:38  
But as you say, there can be overlappings and noisy noise as well, because sometimes a dog, there can be a dog that seems to be recognized as a cat, then not a dog. Yeah, so would be in the cat food.

__  
Sameer Basil   __29:52  
Yeah.  
OK.  
Amish, you mentioned that there was a better way of using ML models than than in the example you showed, which is that you had exposed Ms. tools, right? So the better way would be to train it beforehand and then just only load the model, right? Not train it.

__  
Kavish Nanayakkara   __30:31  
Yeah.  
Yeah, yeah, load the model and just and like have it in a workflow instead of passing it as tools. Like for an example for like we just like just think just loading a model doesn't do the work, but we need to also.

__  
Sameer Basil   __30:40  
OK.  
OK.

__  
Kavish Nanayakkara   __30:57  
So make sure we preprocess the data that is coming as a input. Sometimes it might not have fields, sometimes like we need to ensure that it's the the data is being normalized, so it's in the proper scale to fit to that model. So these steps are there, right? So it's better that we have a workflow for each of those steps.  
And it can. It might not be only one model doing the task, it can be multiple, multiple models also being involved. So for an let's say a forecasting task, but also involves some image data as well.  
So in that case we might use a image model on on the way as well. So let's say I can actually provide each of them as tools for the agent. OK, we have this API to call pass things to the image model and get the things out and we have the forecasting model and so on.  
Then the agent would know OK, first I need to pre process it like this and all these things, but they I we open a room for it to hallucinate as well. So I feel like without having it we exactly know that what should happen.  
And we in have that entire process in a a deterministic workflow and then what the agent would be doing is that based on the user's unstructured data, it would feed the correct structure to the.  
Workflow and get the correct output out of it.

__  
Sameer Basil   __32:29  
Yeah, OK.

__  
Kavish Nanayakkara   __32:32  
And how the these model APIs would work depends on our deployment. Like for an example we might go with ML like.net sort of simple one if it is a simple scenario, but if it is more sophisticating and needs more.  
Fine grain level of attention to be given like more training and everything. So then we might need to go with the more strong framework and train the model really well and host it somewhere else and make it available as a service like it depends.

__  
Sameer Basil   __32:57  
Yes.  
Yeah. And you mentioned something called like Onyx. Uh, Onyx.

__  
Kavish Nanayakkara   __33:14  
Yeah, ONNX.

__  
Sameer Basil   __33:15  
Oh, and then next is that like an industry wide standard or is it like an up and coming? Is it like new?

__  
Kavish Nanayakkara   __33:19  
Yeah, yeah. So it's like, yeah, it's like for an example, when we have a model, we we need to like for an example, when we train a neural network, we need to publish that, right? I mean we publish the weights, right? So to do that.  
The train weights need to be packaged into some bundle, right? Like for an example C\+\+, C, C\# getting bundled into DLL. Likewise we need to bundle it. So our next is a format where we used to.  
Bundle the weights and publish those weights. So then another actually another framework can actually use that, load those weights and use it, use the neural network to.  
Input things and get the output. So. So that's a format that we use.  
That is general and mostly widely used, like across many frameworks in common.

__  
Sameer Basil   __34:22  
OK, so when publishing to like a cloud service hosting it, so that's the type we have to use, right?

__  
Kavish Nanayakkara   __34:28  
Yeah, yeah. But when it comes to LLMS, it won't. It won't not be in ONX. It might be in a different format. But what I found was like we can even convert it to ONX as well.  
I don't know exactly the reason behind why the LLMS are not in on it's sort of a why it is not saved in that manner, maybe due to some of the optimization layers that that these LLM loading frameworks uses.  
But uh, many like many models, ML classical models and deep learning models can be uh.  
Uh, exported as on X format and then can be loaded in many frameworks.

__  
   __35:13  
OK.

__  
Kavish Nanayakkara   __35:36  
Any more questions?

__  
Claudia Dias   __36:07  
Um, maybe we can wrap up the call then.

__  
Kavish Nanayakkara   __36:11  
OK.

__  
Claudia Dias   __36:12  
OK. Thank you everyone.

__  
Sameer Basil   __36:15  
Yeah. Thanks, Kavish. Kavish. Bye, bye. Bye, Kavish.

__  
Dulan Withanage   __36:16  
Thank you. Bye. Thank you. Thanks, Kaish. Thank you, Kaish.

__  
Roshan Panditha   __36:16  
Thanks. Thanks, Clarish.

__  
Claudia Dias   __36:17  
Thank you, Kavish.

__  
Kavish Nanayakkara   __36:19  
OK.

__  
Diyanada Gunawardena   __36:20  
OK.

__  
Claudia Dias __stopped transcription

---
