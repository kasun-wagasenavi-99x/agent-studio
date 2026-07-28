# 02 - RAG Agents - Building and Leveraging Knowledge-Driven Agent

> Consolidated training documentation generated from the `Trainings/02 - RAG Agents - Building and Leveraging Knowledge-Driven Agent` folder.

## Source Files

- Article - RAG Agents - Building and Leveraging Knowledge-Driven Agent.docx
- Transcript.docx

---

## Article - RAG Agents - Building and Leveraging Knowledge-Driven Agent

# RAG Agents: Building and Leveraging Knowledge-Driven Agents
Large Language Models (LLMs) are powerful, but they are not designed to operate live enterprise knowledge out of the box. They have knowledge of cut-offs, limited context windows, and a tendency to hallucinate when uncertain. In an enterprise setting, where critical knowledge lives across documents, PDFs, code repositories, tickets, and internal systems, relying purely on model memory is neither safe nor scalable.

The real objective is simple: deliver answers grounded in your organization’s data - not just in what the model was trained on. This is where Retrieval-Augmented Generation (RAG) and RAG-powered agents come into play.

## The Enterprise Knowledge Challenge
LLMs cannot load thousands of internal documents into a single prompt. Even if you attempt to provide large amounts of context, relevance becomes a problem - the model must decide what matters. When unsure, it may confidently generate incorrect answers. Fine-tuning is an option, but it is costly, requires large datasets, and introduces privacy considerations.

RAG offers a more practical path. Instead of retraining the model, you retrieve only the most relevant pieces of data at query time and provide them to the LLM as context. This keeps responses grounded while avoiding the need to modify the underlying model.

## What RAG Really Does
At its core, RAG is a smarter search system combined with generation. When a user asks a question, the system does not scan documents using keyword matching. Instead, it converts both the documents and the question into numerical representations called embeddings. These embeddings are high-dimensional vectors that capture semantic meaning.

Large documents are first split into smaller chunks. Each chunk is embedded and stored in a vector database. When a question is asked, it too is embedded, and the system performs a similarity search to find the closest matching chunks. Only the top relevant results - often referred to as top-k - are selected and passed into the LLM along with the user’s question.

Because the LLM now works with a focused, relevant subset of data, hallucinations are reduced, and accuracy improves. More importantly, the knowledge base can scale to thousands or even millions of documents, far beyond what a single prompt could hold.

RAG also avoids knowledge about cut-off issues. When documents are updated, you update embeddings - not the model itself. This makes the approach both cost-effective and privacy conscious.

## From RAG to Knowledge-Driven Agents
Basic RAG works well for direct question answering. However, it is still a single-shot process: retrieve once, generate once. Real enterprise scenarios often demand more.

This is where agents become important.

An agent is a system that reasons a user’s goal, decides which tools to use, calls those tools, observes results, and loops until it has enough information. In this setup, RAG becomes just one tool among many.

For example, an agent might retrieve documents using RAG, then call an API, then refine its question and retrieve it again. It can reformulate queries to improve search results or decide to stop and respond with “I don’t know” if similarity scores are too low. This iterative and reflective capability transforms simple retrieval into a structured reasoning process.

It is also important to understand that LLMs are stateless. Each request is independent. In agent systems, context must be explicitly managed and re-sent. Memory is engineered - not assumed.

When RAG is combined with agent reasoning, the result is a knowledge-driven agent capable of multi-step problem solving grounded in enterprise data.

## Working with Real-World Data
Enterprise knowledge rarely exists in plain text. PDFs require text extraction. Images may require OCR or AI-generated descriptions. Excel sheets and PowerPoints must be processed before embedding. Modern embedding models increasingly support multilingual and multimodal capabilities, but preprocessing remains a critical design consideration.

Another important design dimension is tuning. Chunk sizes, embedding dimensions, top-k values, and similarity thresholds all influence accuracy and cost. These are not one-size-fits-all settings - they depend on the use case.

## Evaluating and Operating in Production
Building a RAG agent is the only step. Evaluating it is important. Retrieval of quality must be measured through precision and recall. Generation quality must be checked for faithfulness - is the answer truly grounded in retrieved context? Citation enforcement helps trace responses back to source material.

In production, safety considerations matter. Access control determines who can query which knowledge collections. Prompt injections must be handled carefully. Hallucination cannot be eliminated entirely, but it can be reduced through thresholds, citation requirements, and fallback responses.

Cost and latency also require attention. Re-embedding only modified document chunks, limiting agent loops, and selecting appropriately sized models can significantly reduce operational overhead.

## The Bigger Shift
RAG solves the knowledge grounding problem. Agents solve reasoning and orchestration problems. Together, they enable AI systems that operate not just as chat interfaces, but as knowledge-aware enterprise assistants.

The shift is subtle but powerful: from static responses based on model memory to dynamic systems that retrieve, reason, validate, and respond based on live organizational data.

For teams building enterprise AI, starting with a minimal RAG pipeline and gradually layering in agent orchestration is often the most pragmatic path forward. It moves experimentation toward production-grade, knowledge-driven intelligence - which is ultimately where real value is created.

---

## Transcript

__Agentri Training (Physical session)-20260213\_093145-Meeting Recording__

February 13, 2026, 4:01AM

1h 30m 53s

__  
Claudia Dias __started transcription

__  
Claudia Dias   __0:04  
I will be coming.

__  
Sameer Basil   __0:09  
All right. Uh, do we wait for a few more minutes? Um.

__  
Chatura De Silva   __0:20  
Yeah, maybe. Or we have quite a number here already.

__  
Sameer Basil   __0:23  
Yeah.  
All right. OK, I'll get started then. Yeah, so the topic of this week is rag agents building and leveraging knowledge driven agent. All right, so let me just start.  
Yeah, I hope my screen is and the font is clear enough.

__  
Chatura De Silva   __1:00  
Yeah.

__  
Sameer Basil   __1:01  
All right, so LLMS have a very very apparent problem, which is the context size, right? So and also the knowledge cut off.  
Right. So whenever an NLM is trained after that, it doesn't have any knowledge of world events or anything that goes on, right? Or even your company's organization's information. So but because of the context issue, you can't load all of the information into the.  
The LLM as well as a prompt so so in your organization so docs, wikis, tickets and code might. You might have a lot of like thousands, 10s of thousands of documents, but the LLM can't really operate on it directly.  
So, and when it operates, when the LM operates on limited information, it also has a tendency to hallucinate because you're just relying on the training data that was used to that was used in during training time.  
Uh.  
Yeah, and though let's say you you have a limited amount of information and you paste all of it into the prompt itself. There's also the problem of relevancy because you're pasting everything. Now the LLM itself has to decide which to pick.  
Right. So those are also reasons why it can hallucinate, right? So the goal is to get grounded answers from your data and not just a model memory. So it's.

__  
Chatura De Silva   __2:41  
Oh.

__  
Sameer Basil   __2:46  
Yeah.  
So prompting only is the simplest model. So you whatever the information you have, you paste it into the model when you before you ask the question. The but the problem there is the limited context and data is only the the knowledge cut off is there.  
A more expensive sort of option is fine tuning the model, but this you need a lot of data to train it. So if you have like millions of documents, maybe this will work and you also need to pay every hour the the model is hosted.  
On the cloud provider, so but this also works pretty well. But what we are looking at today is rack. So here it's it's far cheaper because we aren't retraining in LLM or anything like that.  
We use something called embedding, so we'll look into that in the later slides and yeah, all right.  
So, so what is RAG? So to put it simply, RAG is a way to search the data set, the entire data set. So all the documents, all the code, whatever you have and find the most meaningfully similar pieces of data and only work with them.  
I highlighted only because this is where the relevancy comes in. So you don't overload the context context of the LLM with all the data, you just load only what you need. That way you keep hallucinations low and accuracy high.  
Yeah, so the benefits of this is that it doesn't hallucinate. There's no knowledge cut off because you you work with, you update the embeddings and it keeps internal knowledge private. So it's not once you if you fine tune a model, the model doesn't exist in your machine itself, right? Unless you have very powerful GPUs.  
It's hosted in a cloud provider and you also need to provide all the data to them. So this way your privacy concerns are also met. It's also far cheaper and easier than retraining a model. This rack agents also scaled really, really well.  
So an LLM itself maybe can handle maybe a few documents at most, right? But with RAG you can handle 10s of thousands, millions even and quite easily as well.  
Yeah, so this is sort of like a waterfall. Uh, sort of diagram here. Um.  
Let me yeah, so these are like the basic steps. So you the user asks a question and it goes through a process called embedding. I'll get into why what actually happens here in a later slide and.  
In the Vector DB is where we store the embeddings of the documents and so that's where we find the meaningfully similar pieces of data that we need and we get the relevant data and then the LLM can interpret it for us, but that the LLM step is not strictly.  
It's definitely necessary, but generally you pair those two together.  
Yeah, so the key components of the of a rag agent is the indexing, retrieval, prompting and generation. So this is basically the same thing that was shown in the earlier slide, but it goes through certain steps, so.  
The documents, before you prompt the LLM, you need to prepare that data. So it goes through a step of you prepare, you chunk the documents, you embed it. That means you convert it into vectors and then you store it in a vector DB.  
And then at query time you can run the similarity search and get the relevant information. And yeah, the LLM can interpret it. So what is? So I referred to something called embedding. So why?  
So what it means is, I mean, computers can't really work with textual data directly, right? It it's it's basically a really advanced calculator, so it can only, you know, technically work with numbers. So what we do is we convert plain text.  
So embedding models only work with plain text, by the way. And yeah, we convert plain text into a vector through something called an embedding model. So this is an embedding model is different from an LLM model, generally cheaper to run.  
And faster as well. And yeah, so the vector is a vector can be thought of as a coordinate, like in geometry in mathematics, so like XY coordinates. So it's something like that, but it has more dimensions XYZ like.  
In 700, maybe thousand, more than 1000 dimensions, but basically it's just a coordinate.  
Yeah. This is what it would look like. A vector like this would look like just a point in a graph.  
So OK, so in the embedding step, so this is you are preparing the rag agent or the rag system, right? So during this you need to process all the data that you have. So whatever millions of documents that you might have, you need to as a batch process all of this and put it into the vector DP.  
To vectorize all of this text. So here. So as a very simplified example, I got these from Wikipedia. It's like the first paragraph. So the descriptions we can convert it into vectors and they would exist in the vector DB as a points like this.  
The coordinates. Visually we can think of it like this, though it's heavily simplified here. Um.  
Yeah, so when we run similarity search, what happens is the so all the all these points exist, right? Apple, iPhone, Google, Google, Pixel and their descriptions, they exist in as points and when the user asks a question.  
That also gets we vectorize that as well, so that also becomes a coordinate in this sort of space, right? And then similarity search is basically finding out what are the closest data chunks that are there. So if we ask what phones do Apple make?  
The point would exist somewhere like here, very close to the iPhone, but quite far from Google, right? Because it's it's something else, right? So the the it actually exists. It's a statistical during training time, you know.  
When when data might exist. So when people talk about iPhones, it probably will be close to Apple rather than Google, right? So. So that's how the distances and where the exact locations are determined, yeah.

__  
Chatura De Silva   __9:59  
OK.

__  
Sameer Basil   __10:00  
OK. Uh, by the way, if if anyone has any questions, yeah.

__  
Chatura De Silva   __10:04  
Yeah, sorry. I think Poornima raised the hand first.

__  
Sameer Basil   __10:06  
Oh, yeah, sorry, I didn't see it. Yeah, go ahead, Puram.

__  
Chatura De Silva   __10:09  
Go ahead.

__  
Poornima Kahatapitiya   __10:09  
Yeah, so Sameer, like with recent breakthroughs with clip and all, now we have multimodal embeddings also, right? So what happens is they train a bunch of images with image and text.  
And they vectorize that. So yeah, I don't think right now it's only takes base. Now we can have multimodal embeddings also.

__  
Sameer Basil   __10:26  
Yeah.  
All right. All right. OK. Yeah. So I mean LLMS as well. Now multimodal models are coming through right with the latest GPT models and and so on. But yeah, so, so this is basically I'm laying the sort of foundation here.  
But yeah, even so when you whatever you embed, it in eventually becomes a vector, right? And the vectors are are always going to look like this. Yeah, and when you, but it's good information. I didn't know about that, that embedding support other sort of data formats.

__  
Poornima Kahatapitiya   __11:11  
Yeah, I'll drop it on. So that's the two models are clip and see clip. So they use a vision transformer to transform images into. So what what essentially happens is you take a image with a description and then you have the image vector and the image description vector.

__  
Sameer Basil   __11:12  
But yeah.  
Yeah.  
Alright.  
Yeah.

__  
Poornima Kahatapitiya   __11:31  
So the user query then matches with the description vector and returns the image.

__  
Sameer Basil   __11:32  
Yeah.  
Oh, OK. Yeah, I'm kind of getting to that. But yeah, alright. Yes, as it.

__  
Poornima Kahatapitiya   __11:37  
Yeah.

__  
Hasith Yaggahavita   __11:41  
Yeah, question. Now here words I can simply relate to like Apple, iPhone, Google, Google, Pixel. There are there are one one node.  
But when when you have a article like a paragraph, how does that resemble into this picture?  
Yeah, so we basically the the junk is he's always represented as the point.

__  
Sameer Basil   __12:07  
Yeah, so eventually, no matter how large the chunk is, it is always represented as a point. Hasith, I think I can hear myself better if you mute. OK, so yeah, so even though it's a paragraph, it's still going to be represented as a vector point.  
So these are not extremely accurate because these comes with. So these are kind of the limitations of a rag system. So even though so when you look at sort of the coordinates here, it goes into like 0.004 but and it goes actually I have sort of simplified it here.  
You might get the impression that they're extremely accurate, but they're they're not. They're sort of roughly in this area, and if you take a paragraph, it only sort of it's a rough area where this is like Apple or like a description of Apple.  
Is related to iPhones, but you know it's relative distances, so it doesn't. There is no like absolute. Apple is kind of similar to iPhone rather than Google, so that's how it works. So it's not like a very precise thing.  
It works on like relative distances and stuff like that.

__  
Hasith Yaggahavita   __13:21  
I hope that that's it. Yeah yes it it it did. Like these coordinates like in this vector you have. It's a multi dimensional vector like you you might have ten of these. What does it actually mean? Like each of these dimension? What does this?

__  
Sameer Basil   __13:22  
I hope that answered your question.

__  
Hasith Yaggahavita   __13:41  
Really, does this relate to something each of the dimension?

__  
Sameer Basil   __13:48  
I'm not actually sure to be honest, but the more dimensions you have, the more space there is to. So let's say. So currently we have three, right? So imagine you put like 10,000 documents here.

__  
Hasith Yaggahavita   __13:49  
Hello.

__  
Sameer Basil   __14:05  
You can notice that like everything will get saturated, like the dots are very close together. The coordinates are right. So when you search for like relevant chunks, everything comes up because everything's already close together. So you have saturated the space that you have in within those dimensions.  
Right. So if you like, that's like, let's say a 700 dimension model. So if you go to something like 1500, you basically have more space so you can fit more data points without it becoming too noisy. So the data points are there's more space between them.  
So that the intention of larger, like higher dimensions is to sort of fit more data into it and to help the scalability. But what exactly those dimensions mean? I'm not exactly sure. I mean, yeah.

__  
Hasith Yaggahavita   __14:53  
And something.

__  
Sameer Basil   __14:56  
Yeah, OK. And.

__  
Skenos Peniel   __14:59  
Yeah, actually, sorry. Yeah, just to the dimensions, those numbers actually don't mean anything. So they really don't mean anything. So the history behind this like just so initially when this whole textual agents, not agents like when you're looking at like text models.

__  
Hasith Yaggahavita   __15:00  
I get us.

__  
Sameer Basil   __15:07  
Yeah.

__  
Skenos Peniel   __15:19  
models, right? Like very, very early models, we had something called one-shot encoding. Basically, every single word had a, it would be like an array of 0001000000100, like you had like extremely large arrays where each word  
Had just a one in it for it to represent it that it's this word. So the initial models kind of went with something like this and each like for example each word was uniquely identifiable by the neural network.  
But it didn't make any sense. You couldn't get any similarity. So then they introduced this new method of something called embeddings, where they they transform a word into an embedding. So there's multiple ways to do it, right?  
One thing is they take a group of words and try to predict which word relates to most of it. So they train models for it. So basically how this embedding works is it will take words like Apple, iPhone and Google right and it will remove one of these words and let's say it will say Apple and iPhone, it will pair and it will rate the pair how good this.  
it. It will take Apple and Google as a pair to rate the pair how good is it, iPhone and Apple as a pair, sorry, iPhone and Google as a pair will rate how good it is and you get a score for it. So this training has been done to kind of on multiple thousands, millions of words so that when you kind of embed it, if  
If its word is similar, you will get a good score and you'll get a specific point. If the word is not similar, it will kind of be further apart. So that is the base kind of technology has kind of evolved into what you see right here. So these numbers literally don't mean anything, it's just but similar ones will kind.

__  
Sameer Basil   __17:11  
Yeah.

__  
Skenos Peniel   __17:12  
Have come into a similar place and.

__  
Sameer Basil   __17:15  
Yeah. So it's kind of like a statistical sort of thing, right?

__  
Hasith Yaggahavita   __17:15  
Spine little statistical or something.

__  
Skenos Peniel   __17:17  
Yeah, it's, it's, it's, it's principle component. It's something where you break something into multiple parts. So these they inherently don't mean anything, even the values don't mean anything, but the position wise kind of shows.  
How things are closely related. So the cool thing about this is for example if you do something like Apple plus sorry, Apple plus iPhone equals Google plus Pixel. So you can you can actually compute with this and.  
For example, you can do king king plus Prince minus queen equals Princess or something like that. So you can actually do arithmetics with these vectors and they will kind of give you will show relationships such as opposites similarly. So that's like the novelty.  
Behind this whole thing, the thing. So yeah, just sending that information.

__  
Hasith Yaggahavita   __18:13  
Yeah, quick, quick follow up to both of you. So that that means a particular model which is doing with the embedding. The vectors will be very specific to that model, right? Like you can't.

__  
Skenos Peniel   __18:30  
Yeah.

__  
Hasith Yaggahavita   __18:30  
We need to do the embedding with one model and use those embeddings to query on a different model. Yeah, we switched the model to all the previous.

__  
Sameer Basil   __18:31  
Yeah.  
No.  
Yeah, if you switch the model, you have to throw all of the previous embeddings away, yeah.

__  
Skenos Peniel   __18:40  
Yeah, yeah. So the embedding model is actually what decides on these numbers based on the similarity.

__  
Hasith Yaggahavita   __18:41  
Hmm.  
But.

__  
Skenos Peniel   __18:48  
Yeah.

__  
Hasith Yaggahavita   __18:48  
I should.

__  
Sameer Basil   __18:48  
Yeah. All right. Thank you, Skenos. That was very useful. I put in my, yeah.

__  
Poornima Kahatapitiya   __18:51  
Just to add on that, like the more dimensions you have, the more specific you you it's better in answering. If you have less dimensions, let's say it's 64. That means the model has been trained on a least amount of questions like you know said.  
Like is this a king? If you ask you give a certain number and then what you do is on a whole vector space you place that king like king word on a certain coordinate. So when we search what we do is we find that coordinate.  
So if you have more dimensions, then you have more vector points in the. It's then easy to specifically search certain items. So less dimensions means your accuracy gets low. More dimensions means it's better.

__  
Sameer Basil   __19:39  
Alright.  
Yeah, yeah, the dimensions things. There are so many like parameters you can sort of fine tune. One of it is the one I mentioned here, like K2. There are different dimensions and when it comes to chunking as well, overlaps, chunking algorithms, there's there's like so many sort of details you can.  
You can fine tune, but those kind of fall into like an experimental thing and depends on your the exact use case. Yeah, so I'll keep on going. Let's see. Yeah, so.  
So here top K results, just K means to how many results you want. So K if K is 2. So basically we search for the closest 2 results and we grab them, right? Yeah.  
So the topic is for this week is called rag agents, right? So rag and the agent part of it are two different things. You can consider them two different things. So rag alone can be considered.  
So we have, so we have full text search like Elastic search and things like that, right? So rag can be considered an upgrade from that where you don't have to specify the exact word. It gives you results based on meanings. So it's a.  
Way more powerful search, right? And yeah, so that's what's being mentioned here, right? So Rag alone just is like a very powerful search. The limitations there is there is no LLM to interpret it for you. There's no multi step reasoning.  
And there's no use of other tools. So tools come in where you want to use a rag, get the results, feed them into another tool, get some more results. Yeah, iterative refinement. So it will come into this again as well. So if the rag.  
Agent can't find proper results, so it forgets there is get some results, but they're too far away, as in the points are far away and the scores are lower. So using an LLM you can sort of prompt, it can automatically go for another round with the question slightly tweaked. So like a different question.  
Or maybe the words are the phrasing is adjusted so that you can get a a better answer, right? So that's what the agent part adds. It adds loops to use and planning over your knowledge and tools.  
Um, yeah, OK.  
So yeah, OK, so where can drag be used and like what kinds of data it can be used on? So yeah, so what Purima said. So this comes into play here like a little bit. So it an embedding model.  
So like it works, maybe at least the ones that are currently commonly in use. Maybe what Puri mentioned, the later models can this support, you know other data formats as well. But let's say you have PDFS.  
PowerPoints, Excel files, Word documents, and images as well. You can't really feed them into an embedding model directly, so you need to. There's always a preprocessing step unless all the data exists in plain text format or something, right? So.  
You extract the text. Let's say you have PDF, you extract the text and then you embed it. For an image you can do things. There are several ways you can do this. One is if the image has text, you can run a OCR on it, get the text from it, and then embed the extracted text.  
If there's an image with no text, let's say a photo of a sunrise or a beach, like there's no text to embed, right? So that way you can sort of get an AI sort of description out of it first and then that description you can embed that. So when you search, I mean this is how Google Photos and.  
Stuff like that works. So when you search for, let's say animals or pets in Google Photos, I mean you might have noticed already, right? It gives you the results. That's what it is. AI descriptions and it runs the embedding on top of it and then it.  
It can work on images indirectly, right? Purima, by the way, what you said, did you meant? Did you say that they work on images directly or like indirectly, like how I described here?

__  
   __24:12  
Yeah.

__  
Poornima Kahatapitiya   __24:15  
So this same concept we have models now Sammy. So what happens is the image itself is vectorized and embedded. You can directly put an image here.

__  
Sameer Basil   __24:18  
Yeah.  
To directly. All right, OK, all right, OK. So that's that something like that would save you the step of this preprocessing, so it would make it far easier to get you started on something else.  
OK, yeah, so we talked about the rag. We talked about this. So the agent is basically what works on top of the of the rag, right? It helps interpret the chunks because when you run a rag, you just get the chunks, the most similar pieces of text.  
And then you need to kind of interpret it afterwards, right? So that's where the agent parts comes in and planning, observing results.  
Yeah, so the rag is exposed to the agent as a tool.  
Yeah, that's all there is here.  
OK, let's go over.  
Yeah, we kind of talked about this. So a simple rack is just a more powerful search. Yes, Chandra.

__  
Chatura De Silva   __25:28  
Some a quick question like when LLM like if if you are referring to a domain area like where LLM also has a decent knowledge on on on something plus now you have a rack providing some.  
Additional or similar knowledge, but with some tweaking like how do you ensure that you get the most accurate kind of result?

__  
Sameer Basil   __25:49  
Yeah.  
Yeah, so that is sort of an issue with rag. You can kind of fall into it unless you properly take the precautions, which is like if you ask a question, is it answering it based on the rag, the data you have provided or is it answering it from the training data that the model already has?  
So there are several ways to fix it, which is one is to ask it for citations and the other is to check the scores. So if the scores are very low, it might the LLM might try to just come up with something with the data it has.  
So we don't want it to do that. So if the scores are very low, we want it to just say I don't know the answer so you can add those in. But if you if you don't like like what Chatura you mentioned like it happens. So if it it falls back automatically to and it basically helps in it, it just makes up things.  
And yeah, it tries to give you an answer. Yeah, alright, so.

__  
Akila Weeratunga   __27:00  
Oh, so I guess somewhere like to improve the accuracy, we can increase the dimensions also right of the embedding model. If we use the embedding model, yeah.

__  
Sameer Basil   __27:09  
Yeah, yeah, that definitely works. Increasing the size of the model works, but it tends to increase the price also marginally, I think. But yeah, it's something you can do. Yes, Kenos.

__  
Skenos Peniel   __27:24  
So actually in terms of practical use cases, we found that to get high accuracy with the rag it it's helpful on how you how you question your question really matters like what you the prompt that you ask the rag.

__  
Sameer Basil   __27:40  
Yes, yeah.

__  
Skenos Peniel   __27:42  
So it's sometimes more often better to fine tune the question that you're asking, because then that will kind of make sure you have better results. Another thing that you can do is you can kind of embed the question as part of the knowledge.

__  
Sameer Basil   __27:49  
Yeah.

__  
Skenos Peniel   __28:02  
That you, for example, let's say if there's a chunk or an article on article on, let's say how to identify cancer cells or something like that, right? So it's very if you embed questions like at the top of the document or somewhere the document such as.

__  
Sameer Basil   __28:13  
Yeah.

__  
Skenos Peniel   __28:20  
You know how to identify cancer cells? What are type of cancer cells? Like possible questions that a user could ask for this for this kind of article, then you'll get a much higher accurate response. So this is especially useful.  
When you have multiple documents which sound very similar.  
But there's like very like a single word or so that kind of changes. For example, a question you didn't understand that RAG compares the query that you asked with the content AI. So there are three kinds of you have two main you can do, you can do it semantically.

__  
Sameer Basil   __28:46  
Yeah.

__  
Skenos Peniel   __29:04  
Or syntax. That means you can kind of or text search. You can kind of match the word for word or you can kind of match the meanings. Sometimes if the question you notice that we've done the rags, but the question we've asked them is not part of the rag like that. What we are asking is not in the rag. So sometimes it's useful to also can embed questions in the rag.

__  
Sameer Basil   __29:06  
Yeah.  
Yeah.

__  
Skenos Peniel   __29:24  
So that it gives you much more higher.

__  
Sameer Basil   __29:27  
Yeah, alright. The embedding questions part is like new to me. So that's good to know. The the early thing you mentioned the the query being important. Yeah, that's true. There is a sort of pattern which is.  
The L the question you ask from the rack, you don't. It doesn't directly search. The LLM can sort of rephrase it and keep trying and then compare all the results at the end. So that's also something it's a it's a sort of pattern. So because the user's question might be, you know, maybe rushed or.  
You know, maybe the user doesn't, hasn't really thought about it that much when asking the question. So that's also pattern. But the query is very important. The question how it's typed. Yes, Hasit.

__  
Hasith Yaggahavita   __30:14  
Sorry for bombarding the with questions, but this is very useful. The question is related to what you said just now, like let's say if I asked.  
Who, who, who was the king of England in here XYZ right? But in the in the what you have is more different but same thing.  
Let's say it has the the ruler of UK United Kingdom, which is not England like like, but semantically oh, it's the same ruler is is same as a king.  
UK is same as the England. So this what you are saying is has to be resolved through LLM. The rank index will not be able to resolve semantic.  
Results. Is that so?

__  
Sameer Basil   __31:21  
Difference maybe shall I go first or maybe if you can add on top of it. So when the words change, let's say rulers and kings since since the question has king.

__  
Skenos Peniel   __31:21  
Alright.

__  
Hasith Yaggahavita   __31:22  
Difference. Uh, maybe. Uh, shall I go first? Or maybe this can?

__  
Skenos Peniel   __31:26  
Yeah, sure.

__  
Hasith Yaggahavita   __31:29  
So when the words change, let's say since since the question has and if the answer was it will be and.

__  
Sameer Basil   __31:38  
And if the answer was king itself, it will be far closer. And if the word if the if the results contain ruler, it would be like a little bit. It'll add a bit more distance even though it means the same thing.

__  
Hasith Yaggahavita   __31:45  
If the work results, but then it would be like a little bit more distance, even though it's means the same thing, right? So yeah, and that itself is not.

__  
Sameer Basil   __31:54  
Right. So yeah, and the the rag itself is not very smart. It it just calculates the the distance, but something like that what you said the.

__  
Hasith Yaggahavita   __32:02  
There is, but it it just contains the releases, but something like that, but he said the the.

__  
Chatura De Silva   __32:10  
I said probably you need to mute it.

__  
Sameer Basil   __32:12  
Uh, I said yeah, sorry.

__  
Hasith Yaggahavita   __32:13  
Yeah.

__  
Sameer Basil   __32:16  
Um.  
Yes. So what you so the LLM can catch those sort of things because you ask for something and the rag gave you the result which best fits, but maybe it didn't have all the data that and maybe what it it gave the best it could, but maybe it's completely irrelevant, right?  
So the LLM has to catch that and also you can compare distances as well, so you can have thresholds. So if the distances are in a further way than a specified amount, you know completely consider it as there is no answer or we don't have the data.  
So, yeah, so those are some strategies to sort of solve that, just kind of.

__  
Skenos Peniel   __33:01  
Yeah, so you said this right. So actually rags there are multiple kind of like millisearch, but we use a lot supports semantic search and text search and hybrid both right. So in a text search kind of scenario using a text search which is not really.

__  
Sameer Basil   __33:17  
Yeah.

__  
Skenos Peniel   __33:20  
A vectorized part of it's more like actual text search. Your issue will be there like the ruler and king. When you talk about semantic search, it can kind of identify that. But then the core principle of how that works is it's not exact matching, right? So you kind of take the word that you put ruler.  
Ruler will fall somewhere inside our dimensional space and that some is very close to king. It will probably be right next to the word king, right? So then we from that point of ruler, we kind of draw a circle around and find what's the closest ones and top five. So king will definitely be there.  
Right. So when you're talking in rag, it's since it's semantic, the actual word doesn't matter. Like if it's UK, England, Great Britain, right? British Empire, you know, the Empire that never the sun never sets on. All of those will be.  
Be very, very close to each other, right? So you don't really have that issue. But in practical use case, you've noticed that once you give full semantic search, that means you don't look at text search at all, it kind of hallucinates.  
Hallucinates in the sense that it will return multiple articles that are that mean the same thing, but might not be exactly what you want. For example, if you're talking about two.  
Like two types of cancer, right? So let's say there are two articles which are very, very similar, right? But you want article A, but article B uses the words that you queried way more than article A.  
So because of that you might kind of give that. So it's in practice it's a good you have to use hybrid kind of search where you do both text and semantic and you kind of need to play around with the values to see what kind of best fits your use case.

__  
Sameer Basil   __35:25  
Alright.

__  
Skenos Peniel   __35:26  
OK.

__  
Sameer Basil   __35:26  
Oh, I think it's Sankal's rest is and earlier. Um.

__  
Isanka Patabandige   __35:30  
No, no, I put it in the comments. I just wanted to give a small.

__  
Sameer Basil   __35:31  
Maybe uh.

__  
Skenos Peniel   __35:32  
Yeah.

__  
Sameer Basil   __35:33  
Oh, OK, OK.

__  
Poornima Kahatapitiya   __35:35  
Yeah, to to add on to that. So there's this new concept of like it's called like I said it's a mix of hybrid track plus agent track. So what agent track does is you basically have an router, an orchestrator.  
What it does is you don't blindly just search what what in that does is you blindly search then you have like a verification. So you take the citations and the information that comes and then the verification agent looks if it makes sense to.  
The required question and the answer and if it is only then only it will generate the answer. Then on the hybrid search what what happens is basically there's this thing called graph like. So what what you do is you keep you take a question and you map out the entities and relationships out of it.  
So for an example, if if you ask a question like did Steve Jobs bite Apple? And if you put Apple in simple or capital, it'll confuse between the Apple iPhone and the Apple like the fruit. So when when those things happen like you.

__  
Sameer Basil   __36:44  
Hmm, OK.

__  
Poornima Kahatapitiya   __36:47  
You can't get proper information. So what happens is in this graph like you maintain that entity relationship. So then you first do a graph query. Then the second one is you do a high bit query. That's a keyword query so that that one you can have keyword queries with this new vector stores.  
And then the third one is you do the semantic search and after you do all three, what you do is you do a preranking. So you have different preranking mechanisms like code here and all. And then out of all three the best answer that you get out of preranking, then you pass it into your orchestrator and the orchestrator verifies if.  
Based on the question that comes, if this answer makes sense, if not, it'll do a retry mechanism again. So that's a concept that's been introduced recently because of these type of incorrect information that's coming. So previously we used to only give an answer saying we don't.  
I don't know, but right now with this new approach we can give very specific like reference. It's called agentic graph, right?

__  
Chatura De Silva   __37:54  
Alright, OK.

__  
Sameer Basil   __37:58  
Yes, yourself.

__  
Yousuf Mohammed   __38:00  
No, just wondering how this will play out with different sort of languages and translations. Unless of course we have like some translating lay in the middle.

__  
Sameer Basil   __38:11  
I mean that used to be the case, but these embedding models are getting better, you know, every month, right? So now there are multilingual embedding models as well. So in task control we use multilingual models, right? And but otherwise, I mean what was what?  
Yousuf you described is what was done before. So as like Purima said, now the it's not even just text, it supports images and you know other kinds of data as well. So yeah, it'll keep. I think currently it's not every language, it's like the most popular and commonly spoken languages.  
But I think it'll keep expanding into to support more types like that, yeah.

__  
Akila Weeratunga   __38:53  
Yeah, I guess like Google text embedding 004 like that's the like latest model by Google and yeah, it's a multilingual model. So I guess yeah, all the like latest models do support multiple languages.

__  
Yousuf Mohammed   __39:08  
That sounds awesome.

__  
Sameer Basil   __39:09  
Yeah.  
Yeah, Chatura, I think you also had a question.  
Shatru, you raised your hand earlier, right?

__  
Yousuf Mohammed   __39:21  
I think he's in a call.

__  
Sameer Basil   __39:24  
Oh, he's is he? OK, all right. OK, then I'll just continue with the slides then.

__  
Yousuf Mohammed   __39:26  
Yeah.

__  
Sameer Basil   __39:33  
Yeah, yeah. So rag only is is just a a semantic version of search of just a full text search, right? So the agent can reason on top of the results. So that's where sort of very.  
Common sort of mistakes, you know the LLM can catch it and then sort of interpret it to us in a nicer way, in natural language, right? Right. So query reformulation is what Skenosio said, the question being very important when querying the rag.  
So the LLM can sort of reformulate the the data question and then sort of try out maybe 3-4 different variations of it and see if any results are better than the others, right? So there are other methods also here. We'll get to them.  
Yeah, so this is like a very basic diagram of what are the components involved. So you basically have the documents, you convert them into chunks and then you run them through the embedding model which converts it into vectors and you store them in the vector database. So this is usually done.  
Beforehand with all of your data and then at query time, the query also runs through the embedding model, gets turned into vector. Similarity search runs here and the results are fed into the LLM.  
The results and the initial question is fed into the LLM and then you know you get the response. The LLM though it doesn't directly have to go here. It can compare the scores and in the system instructions you can tell it to if the results are not satisfactory it to to run this process again with a different question.  
Right. So it can loop over this. There are different patterns. You you can be sort of very creative with these components here and then give a response to the user, right? Yeah.

__  
Hasith Yaggahavita   __41:35  
And something should should should should be the question come to the like is is there a pattern like that like we go back to the previous like yeah because.

__  
Sameer Basil   __41:36  
Yeah, uh.  
Yeah, because LLMS are stateless, right? So here it might tell to call the tool like initially the question goes into technically the LLM and then it says OK use this rag tool and so it gets the IT gets the results.

__  
Hasith Yaggahavita   __41:52  
And LM's, that's right.

__  
Sameer Basil   __42:06  
And when you come here, the the LLM call is over, right? So now the LLM, you need to send the question again because LLMs are stateless, right? It's an illusion LLM like we've been. So that's something that took me also some time to sort of get used to.  
When you in a chat in a in a particular session, when you ask questions and you get responses, each question you ask like the LLM doesn't know anything about what you asked it before. What it does is it basically just gets just collects all of the response, the chat history, maybe the last 20 messages or something and then sends it again.  
So it gives the illusion that it's the same conversation that's being continued. But actually it's not like that the LLM is completely stateless. It forgets all of it just after the request, unless you use some sort of memory behind the scenes, right? So that's why we need to send the question again, because.  
Once the LLM tells to use the rag tool, it kind of forgets it here.  
Yeah, alright. Um.  
So yeah, query reformulation is what I described earlier. So the LLM rewrites, rephrases the question and asks it again. Yeah, the rag is plugged in as a tool into the agent, right? So. So the rag it's there's no thing called.  
Like rag agent itself. So in an agent you can basically plug in a rag, but you can also plug in other things, right? Iterative retrieval is it can sort of loop over the the the results. If it's not satisfactory, you know try different sort of tactics.  
And yeah, so that's iterative and hybrid is basically you don't use. I mean, I think this is what Poornima and Skenos also mentioned. You don't purely rely on RAG, you will also rely on other things, maybe an API, maybe a database call.  
There's there will be another session on this, the hybrid part of it relating to databases especially. But yeah, RAG, you don't need to purely rely on RAG.  
So this is what a typical orchestrate like implementation would look like. So for the orchestration layer, you know langchain the most mature. Llama index is a very rag focused sort of framework, but you can also write your own code. It's just APIs at the end of the day, right? So.  
Yeah, embeddings. There are different dimensions. Open AI has models that Gemini should also be in here. Gemini has multilingual models as well. Pretty sure Open AI also has multilingual models.  
And you need somewhere to store the vectors. So that's where Vector DB is like Milbus, Quadrant, Task Control. We use Quadrant mostly. Milbus is good for getting started because you don't need to set up a database server, you can just you can use it as a library as a file. It's sort of similar to SQL.  
Light. So um, it's easy to get started. LLM, you know, could be anything. Um.  
Yeah.  
All right, yeah. So in drag, whatever agent you sort of build, there needs to be ways to measure how good it is, right? And this can kind of be.  
Subjective as well, because you know, when it comes to words and phrases, it's not really there's no like 1 correct answer, right? So that's there are some challenges when it comes to evaluating these.  
These agents, right? So I'll just explain the terms here. So precision means how close, how accurate the answer is, so how relevant it was, right? So this is where you can use thresholds like score based. So like if the score is too far away, you can sort of ignore it completely.  
Or you or fall back on some other searching strategy, right? Without, without right, right. Yeah, so recall is.  
Yeah, so recall is like how many like the K results like. So how many relevant results that you came up with? Where were the results very close together? And yeah, so these are also the relevance of top K So just because it gives you the.  
Top two results or top three results doesn't mean that it it's relevant to your question. It just means that it's the best it had. So so you need to compare the scores as well. Faithfulness here means this is what I think Chatura mentioned because if it doesn't have the results, the LLM.  
Step can sometimes be a problem. It can sort of come up with, you know, answers to your questions which are not grounded in your data. So it just makes something up and gives you the answer.  
Right asking the asking the agent to cite to add citations is also helps. It also helps a lot because you can sort of go in and check check those things right?  
Yeah, this is probably the best way to check it. End to end testing, which is you need humans. I mean there are several ways. One is it's evaluated by a human, usually by a domain expert, someone who knows the domain, and another way is having another agent.  
To sort of test it, I mean having another LLM agent to test your LLM agent, it I guess it could work, but it's sort of it. It's becoming more common, but it's it's still new. Usually what you have is human testing, evaluating the model and sort of scoring it.  
Right. And then you compare, you can compare like if you can change the parameters a little bit like thresholds and the K results and different embedding models as well. And then you let humans evaluate and then you can compare those things, right?  
Yeah, that's pretty much. There's a lot to get into in evaluations, but this is the end to end one is basically the most important thing you need to know is Chatura.

__  
Chatura De Silva   __48:52  
Yeah, Sameer, I I was wondering like now when it comes to rag type of use cases, there are different categories, right? Like for example, let's say we are building a rag for a some kind of a specificate like a ISO handbook or something like that.  
Like that or rack is for somebody's like Pengafix like knowledge consultancy.

__  
Sameer Basil   __49:20  
Yeah.

__  
Chatura De Silva   __49:21  
Are there any patterns that we can use to optimize it? Because for example in ISO, I mean you can't have have any kind of ambiguity like if you are referring to a control, ISO standard control, it has to go to that.

__  
Sameer Basil   __49:37  
Yeah.

__  
Chatura De Silva   __49:39  
That place because and and also in the use of the the standard, the requirements and the implementation are in two different areas. Also like if you're talking about security biometric, what is that control?

__  
Sameer Basil   __49:55  
Yeah, so the scores would become very, very useful here. So the scores need to be very high, right? It needs to be very close match, otherwise it needs to be considered and and in a situation like that where maybe the criticality is very high, it's probably best not to rely purely on rag itself and.

__  
Chatura De Silva   __49:56  
Then.

__  
Sameer Basil   __50:15  
Also maybe like a text search you can you can combine all those things, maybe run a text search 1st and if it gives and if you type it in a thing like ISO, maybe there are codes or policy, maybe I don't know numbers or maybe like the description itself exactly. If you type it, I mean a text search probably could give you.  
You you know assure hit to to the result that you want. So maybe run that first and maybe combine it with drag if if you type it, not exactly, but you know somewhat close. Yes Poornima.

__  
Poornima Kahatapitiya   __50:48  
Yeah, to to add on to that, so something we had a similar use case where we had policies. So some things that we did was one thing is the most important thing before retrieval is the whole indexing part. So when it comes to indexing these documents, there are some things that we need to consider. So first thing.  
Is like Shankar has mentioned chunking. So chunking is very important so so that when you're chunking these documents and put putting it into the vector store. So some of these policy documents might have tables, figures and there might be noise. So if there's noise that is being.  
And then if you if you use like a simple library by PDF, what happens is if you have a table it doesn't properly get the information out. So there are now like things like layout pass, llama pass. What they do is they look at the layout of your document and they also do a semantic chunking. So what happens?  
Previously what we used to do is something called recursive text splitting. So what we do is we wait until the end of a paragraph or until the end of a sentence and you just split it into a chunk. But when you do that, what happens is you lose some of the context and the meaning of the information. So what happens with the semantic?  
Layout chunking is it looks at the layout. If it's a table, it looks at the table, extracts the summary of the table, and that summary is only then chunked. Then if it's a paragraph, it doesn't suddenly in the middle remove it. So it waits until you get to a end of a semantic meaning and only chunk.  
So that is one one thing to improve this accuracy. So second thing is on this information we do metadata retrieval. So let's say if it is a policy about information security, while we are before we embed the document or index the document in the vector store, we take a metadata.  
Of that document saying this is about information security and then when we are embedding it we have a so on vector source we can have a metadata tags. So we have a metadata tag called information security and then what we do is we.  
So on the so So what essentially a vector database is it's a graph. It's a basic graph. There are in graphs in leaf nodes you have this information stored. So then what you do is on each of these the branches you say like if it is related to information security you store it in this branch.  
So when we do retrieval, we first do the hybrid retrieval like scanner said. Then we can find information security. If it's information security, we know all of these, all of the embeddings related to this is stored in this.  
Branches, these leaves. So you go into that and you only get specific stuff out of that. So that indexing part is very important when it comes to these policies and when when we want to make sure there's no ambiguity. Yeah, that's something we used to do.

__  
Hasith Yaggahavita   __53:49  
Yeah, we have this new case where we are working on a public news article index. We need to index news articles of, let's say completion like 99 and all.

__  
Poornima Kahatapitiya   __53:49  
That.

__  
Hasith Yaggahavita   __54:09  
What our competitors are doing. So we are going to index all of the news related to our competition in that type of a scenario because we want to search the news articles. Does it make sense for us to summarize the document?

__  
Poornima Kahatapitiya   __54:28  
Hmm.

__  
Hasith Yaggahavita   __54:28  
Uh, so that we remove noise and only uh index the.

__  
Poornima Kahatapitiya   __54:36  
Yes, yes. So one thing you can do has to this first. So when we summarize the document, so ideally when we did these some of these like agents previously. So one one thing that happened is this information gets new also right?  
So we need to have versions of this information as well. The second thing is once we summarize, we need to have a human in the loop to understand. Are you talking about automated process or we do it manually? Because if it's automated process, we need to have a human in the loop to verify if this summarize information out of an LLM or something.  
We have not lost lost context.

__  
Hasith Yaggahavita   __55:12  
Yeah, but but this, this could be like thousands of documents probably even in the loop. In this case, Akila, this is related to us if you are, if you are paying attention, yeah.

__  
Akila Weeratunga   __55:25  
Yeah, sure.

__  
Hasith Yaggahavita   __55:27  
Yeah. Uh, so we it has to be on domain and Uh and Uh probably we can't tell him the loop because we're talking about like 10,000 documents.

__  
Poornima Kahatapitiya   __55:35  
Hmm.  
Yeah, in that case as we need to do a precheck and see how well we we might have because summarization we would do using an LLM. So we might have to fine tune the prompt to a certain way where we don't miss information or add information because that's when when we do summarize.

__  
Hasith Yaggahavita   __55:54  
Yeah.

__  
Poornima Kahatapitiya   __55:56  
That's a that's a thing that happened. We used to also do summarizing. Sometimes we yeah.

__  
Sameer Basil   __55:59  
Let me interrupt like a little bit, Purim. So you mentioned, has it the scale of it. So with that scale, I'm not sure whether it's like a very good idea to send everything through LLMS because that's also going to involve like a lot of cost, right? Embeddings are generally cheaper when it.  
Because they're smaller models than rather than LLMS. So instead of, I mean the the only proper way to compare it is to actually run side by side and check which gives you the better results, right? Otherwise, you know embedding works pretty well and also keywords.  
Also, but sometimes before we jump into like rag and LLMS, sometimes simple methods might yield better results as well. Maybe area domains that we're interested in, you know them tied with embeddings I think would work pretty well the.  
The LLM part of it summarizing could help, but there's also the additional step and the cost of it, because summarizing doesn't mean that you can get rid of the embedding step, right? Because you need embeddings anyway to so.  
Yeah, it's kind of the you kind of have to, I think your experiment with both of like if like combining all of these things and maybe, yeah, that's the only true way to find out.

__  
Poornima Kahatapitiya   __57:23  
So for that Samin, you can use the semantic chunking so that you you don't lose meaning of the newspapers and if you have images, figures and all.

__  
Skenos Peniel   __57:23  
That's true, yeah.

__  
Poornima Kahatapitiya   __57:36  
Like those become noise and essentially if you have page numbers like headings. So all of these see the reason I'm saying this is the all of these converts into vectors. So if you have something with bullet points or something that is a noise vector.

__  
Sameer Basil   __57:36  
Yeah.  
Hmm, yeah.  
Yeah.

__  
Poornima Kahatapitiya   __57:51  
So when you do the retriever then that vector space becomes when when you have too much of noise also it it becomes bad. That's why we need to clean it up. So you can probably do a better like you can use one of the layout passes. Sorry not layout pass layout pass used to be good but now llama pass is really good.

__  
Skenos Peniel   __58:01  
Yeah.

__  
Poornima Kahatapitiya   __58:11  
You can probably use that and see to remove eliminate noise when you're chunking and indexing. So that's something you can do. Yeah, yeah.

__  
Sameer Basil   __58:17  
Alright, that's the one you suggested, right? I I've yet to try it, but yeah, OK.

__  
Skenos Peniel   __58:19  
Yeah.  
Yeah. So just a small comment as I think when you're dealing with large amounts of data, I feel we have to summarize the reason. For example, let's say you talk about.  
500 page insurance document, right? And insurance documents are quite big like it has all the let's say parts that you need to kind of go through if we were to load all of this into.  
The agent each time we run that is a huge cost because so it's let's say if you have a big document, apologies and we have a big document and if you let's say 100 agents are going to use this document.  
to make decisions every single day, and if we keep loading this, so then you might run into an issue where, you'll actually run into an issue where, for example, law documents, you have to go through law cases case by case. You will have to figure out that your model can't handle all the tokens.  
That it's getting right? Because if you send a lot of amount, huge amount of token, it'll start to hallucinate. Uh, because the number of tokens is huge, right? So then your option is you will have been.

__  
Sameer Basil   __59:41  
Skenos, this is the an embedding model or like you mean like an LLM?

__  
Skenos Peniel   __59:45  
I'm talking about the LLM, not the embedding model, right? So at the end of the day, let's say you vectorize large documents, right? And you have so much information.

__  
Sameer Basil   __59:47  
OK.

__  
Skenos Peniel   __59:57  
If you have the requirement to load all of this information, for example a case, you need an agent to analyze a full case study or let's say you have a case and you want it to get precedence from other cases. So you need to be large case documents. You will realize that your model can't handle these large files.  
Because of the limitation of the context, like the there is a context window, how much can actually handle, you might argue that OK, let's use a more larger model, but those models are significantly more expensive, the token cost.

__  
Sameer Basil   __1:00:23  
Yeah.  
Yeah.

__  
Skenos Peniel   __1:00:38  
It's not that you, it's not a retrieval. Reg is not a document retriever. It's not that you search for something and then you output the document. At the end of the day, the information that's stored in the document that's important for the agent to.  
Give an output right to the agent doesn't necessarily need you know the full article, but more often the essence of the article or the key information. And also you can kind of you can kind of summarize.  
I think the cool part of summarization is you can define exactly what you want in the summary, right? For example, let's say you have you are kind of summarizing a medical book, a full medical distance you can specifically.  
Say in the summary to keep out all the scientific names, the long names that people don't use, or you can specifically say to remove all the chemical parts which we know that in our use case we won't use and only to have the parts that we actually use what common people refer to. So then you can kind of actually significantly.  
frequently filter out information that you don't need in your summarization step. Uh So this I feel it's quite useful when you're talking in at scale. For simple use cases where you have like a simple document base, then it won't make much sense. But then there is advice.  
Advantages in summarization, I feel.

__  
Sameer Basil   __1:02:08  
Yeah. Skenos, I'm not sure. I'm, I'm not very familiar with the the law sort of use case and the domain, but I mean the you mentioned the sort of documents being large and not fitting into the context. I mean that's kind of like the same problem that we are trying to solve with RAG, right? I mean not.  
Load everything into the context of the LLM, but only the the data points that I mean the chunks of data that that are closest and might might be most needed to sort of answer the user's query.  
Right. But I'm not sure. But I mean in a, I mean, I would imagine in some cases you might need all of the context all at the same time, but then you then then it's a sort of limitation with LLMS, right? Not really with the, yeah.

__  
Chatura De Silva   __1:02:45  
Yeah.

__  
Sameer Basil   __1:03:00  
OK.

__  
Skenos Peniel   __1:03:00  
Yeah, like for example, what I'm saying is, let's say you need to take a decision on a certain, like in the case where you have large documents and you kind of need to refer, let's say case studies, you have 5 case studies, right? And you need to kind of the agent is to kind of take a decision on a final matter based on the case studies.  
You can't kind of take part of the story.

__  
Sameer Basil   __1:03:21  
You know.

__  
Skenos Peniel   __1:03:25  
Right. Let's say there's a case study. You can't expect the agent to take the middle part of the story and take a decision, right? It needs to kind of go through. Yeah, certainly not.

__  
Sameer Basil   __1:03:26  
Hmm. Yeah. OK. OK. I get what you mean, I think. Yeah. Yeah. All of it. All of it is important, right? Yeah. Yeah. OK. So I know what I just what just came to my mind was.  
I mean, it can also sort of collect context, so it can sort of. Instead of doing one loop, it can sort of go multiple loops and like search for all the relevant information and collect the chunks together, you know, try to.  
You know, different parts of the story. I mean, if the whole story is needed, I mean you kind of have to and that's when that's where like summarization could come into play again, right? You know, But I mean looping and also collecting chunks can also help. I mean that's kind of how cursor works as well when working with like large code bases and everything's.  
So it sort of collects the chunks together and then runs the LLM on top of it. But yeah, OK.

__  
Chatura De Silva   __1:04:26  
I remember in Pengafix the first version we had like lot of content. You know as it is we ended up putting it in the vector and then the the the results were not accurate some scenarios.

__  
Sameer Basil   __1:04:27  
Uh.

__  
Chatura De Silva   __1:04:44  
So I think team did another revision like structured it like index it and the index content all the concepts that are important in that article.  
And that gets vectorized again and I think that worked to a great extent.

__  
Sameer Basil   __1:05:08  
OK, Chatura, so I didn't get what you said. Like is it like a summarization thing or like do we extract like the most important information out of it or?

__  
Chatura De Silva   __1:05:17  
Yeah, summarizing, summarize, summarizing in the sense at the time we we basically put the data, we structure, take a like a index kind of approach and then put that also in into the document.

__  
Sameer Basil   __1:05:25  
Yeah.  
All right. OK.

__  
Chatura De Silva   __1:05:34  
Maybe if Charuka watches this offline, he can add comments later.

__  
Sameer Basil   __1:05:39  
8.  
Uh, yeah, Akila, you had raised your hand for a long time.

__  
Akila Weeratunga   __1:05:45  
Yeah, yeah, no, I mean, so, so like, is there like a limit of the number of documents we can have in like the like the store? Because yeah, I mean like I know in when you are doing like task control, like in the Google bucket you had like a lot of documents, so.  
Is the number of documents impacting performance or like what are your findings on that too?

__  
Sameer Basil   __1:06:09  
Yeah, the the number of documents do affect the performance because you need to calculate the distance to every single point, every other point, right? So it's far more expensive than a text search, and it generally runs on the GPU as well, which is more expensive.  
So there are ways to, you know, solve it or reduce the problem, which is one is metadata filtering, which we use in task control. But yeah, filtering beforehand and that way you can sort of eliminate all the unnecessary results and then search on only like a subset of the.  
Of of the results of of the full data set, yeah.

__  
Akila Weeratunga   __1:06:52  
Yeah.

__  
Sameer Basil   __1:06:52  
But yeah, it does have a that this, the number of vectors you have absolutely affects the performance. Yeah, it's Poornima.

__  
Akila Weeratunga   __1:06:53  
Oh, OK.  
Hmm.

__  
Chatura De Silva   __1:06:59  
6.

__  
Poornima Kahatapitiya   __1:07:00  
Yeah, yeah. So yes, like Simon said, if you have too many documents, it affects performance. But there are there are two ways how we index. OK, so there's one way we have a smaller. I mean on the leaf nodes, we have the index dimensions very small, so that leaf nodes are very small.  
Specific with information. Second thing is we have less amount of branches and leaf nodes, but we have a lot of information. So then when we take a search, basically when you go through the tree it just needs to go to 1 branch and one leaf and if all the information is there it can retrieve so it becomes more faster.  
But it adds the quality of information. There might be inaccuracies because you might get unwanted information. Second thing is you can have you can have the tree very large, but then you have to go through multiple branches and multiple leaves to get in specific information out. So then your search becomes slow. So you need to.  
It's a trial and error where you need to identify the best amount of what do you call information that you so so in in vector stores you can define this characteristic. It's called.  
I remember like did like the key.

__  
Sameer Basil   __1:08:12  
By the way, when you mentioned trees and like leaves, you are mentioning the indexes of the vectors, right? Indexes of the vectors, right? OK.

__  
Poornima Kahatapitiya   __1:08:17  
The vector store. Yeah, yeah, the vector store, vector store. Yeah, indexes of the.

__  
Yousuf Mohammed   __1:08:22  
More of like labeling sort of things, right?

__  
Poornima Kahatapitiya   __1:08:25  
No. So essentially what a vector store is, it's a graph database. So that's basically what a vector store is. So on this.

__  
Yousuf Mohammed   __1:08:32  
I was seeing like certain, yeah, so that's why I like seen certain vector source like they basically come up as like typical DPS. They just provide an additional column with the vector support where you can store your vector information.

__  
Poornima Kahatapitiya   __1:08:41  
Yeah.

__  
Sameer Basil   __1:08:44  
Yeah, Postgres and uh, MySQL as well, yeah.

__  
Poornima Kahatapitiya   __1:08:45  
Oh yeah, yeah, yes, yes, yes, yeah, yeah, yeah, yeah, yeah that. I'm not sure how those work, but I'm talking about the vector vector stores like Pinecone, VV, all of that.

__  
Yousuf Mohammed   __1:08:47  
Mm.  
Yeah.

__  
Sameer Basil   __1:08:57  
It's not technically a graph database, but you can look at it. We can visualize it as a graph database because because there are no nodes and edges where like in a typical graph. But so vectors. So like I said, searching through vectors is very expensive. You need to calculate the distance from the question.

__  
Poornima Kahatapitiya   __1:09:03  
Graph database. Yeah, yeah, yeah, yeah, yeah, yeah, yeah, yeah, yeah.

__  
Sameer Basil   __1:09:17  
To each and every data point you have. So one way of solving it is like what Portima said, there's those leaves and those are it's basically like a binary tree. You basically pre calculate the distances that there there might be and then you sort of run through that instead of actually calculating the.

__  
Poornima Kahatapitiya   __1:09:24  
Hmm.

__  
Sameer Basil   __1:09:32  
The distances at at query time, so that's one way of solving it. But you know in the end it's it's it's just a vector, right? In the coordinate you kind of have to like Yousuf said, like you don't really need a vector database. Postgres has has an has an extension.

__  
Poornima Kahatapitiya   __1:09:38  
Yeah.  
Yep. Hmm.

__  
Sameer Basil   __1:09:50  
And MySQL also the latest version supports vectors as a as a column. So but I'm not sure how efficient those are, but yeah, there is a performance impact. Yes, Akila.

__  
Poornima Kahatapitiya   __1:09:54  
Yeah, yeah.

__  
Yousuf Mohammed   __1:10:00  
Yeah.

__  
Poornima Kahatapitiya   __1:10:01  
Yeah.

__  
Akila Weeratunga   __1:10:03  
Yeah, so like if you take a SQL database, you decide the index on columns, right? So like let's say in the database you embed documents. So like how do you decide the indexes for those documents?

__  
Poornima Kahatapitiya   __1:10:10  
Hmm.  
Um.

__  
Sameer Basil   __1:10:17  
Sorry, I I didn't get your question.

__  
Akila Weeratunga   __1:10:20  
No, I mean like let's say in the normal SQL database we have like indexes on columns, right? So likewise, but in the vector database we don't have columns as such. We like store the documents and text right in vector databases, so.

__  
Sameer Basil   __1:10:26  
Yeah.  
Yeah.

__  
Poornima Kahatapitiya   __1:10:43  
Documents are in the your storage, so your you'll have a raw document storage and your chunks. So what we do is on the search we just find the data point and in the data point we have a metadata tag and a tag to a chunk.

__  
Akila Weeratunga   __1:10:46  
OK.  
Hmm.

__  
Poornima Kahatapitiya   __1:10:59  
Then what we do is from the Google storage, we Google storage app, not Google storage, whatever storage you have, you get the chunks out. So you what you do is you get something called data points. So data points are the ones you search. Inside the data points you have the reference to the chunk.

__  
Akila Weeratunga   __1:10:59  
OK.  
Mhm.  
Mm-hmm.

__  
Poornima Kahatapitiya   __1:11:17  
Then you fetch the chunk out. So it's not like you. I don't know in SQL if it's stored that way, but normally the chunks are stored in the storage and you take it out of the storage. But in SQL, yeah, yeah.

__  
Sameer Basil   __1:11:21  
Yeah.  
Yeah, what Poornima said is correct. Yeah, only the vector points are used for the search and everything, so only those are indexed. Maybe there's a way to index the other things as well, but generally the most important thing is the vector points, yeah.

__  
Akila Weeratunga   __1:11:32  
Mm.  
Yeah.

__  
Skenos Peniel   __1:11:41  
The vector points.

__  
Akila Weeratunga   __1:11:41  
And to like index on the.

__  
Chatura De Silva   __1:11:41  
A quick question when when you're chunking, like is it good to in certain use cases to honor the hierarchy of the data? I yeah, yeah.

__  
Poornima Kahatapitiya   __1:11:51  
Yes, yes, parent document. Yeah. So there's a concept called parent child document chunking. So what you do is you have smaller, you have a parent document. Let's say we have ISO 27001 is the parent and inside that inside that we have a child called information security and then inside that we can.

__  
Chatura De Silva   __1:12:05  
Mm.

__  
Poornima Kahatapitiya   __1:12:10  
Then I have another child. So when we search, we search the child. If the child's information is not enough, then we go to the parent. Then we so it's a we can do hierarchy. It's called hierarchy. That's definitely possible.

__  
Chatura De Silva   __1:12:12  
Yeah.  
Yeah.  
When you have that hierarchy and put it to the LLM, it knows the context a little bit more than the only referring to that specific paragraph or or line, right?

__  
Poornima Kahatapitiya   __1:12:33  
Yes, yes. So during retrieval we do these concepts called re ranking and there are retrieval things that we do. So during that stage itself if the information what we get is not enough then we can retrigger another search to sorry we have a reference to the.  
Parent, we take the parent chunk also. So then to the LLM we let's say we first send the child information. So during the ranking we identify the child information is not enough. Then we send the parent information also because we have that reference. So we don't have to go through another search, we just simply take the chunk out of chunk and send it here.

__  
Yousuf Mohammed   __1:13:07  
H.

__  
Chatura De Silva   __1:13:09  
Yeah.

__  
Yousuf Mohammed   __1:13:12  
So child and the parent can be like pretty far, but even then since we have like a pre defined reference, it's a matter of just retrieving it.

__  
Poornima Kahatapitiya   __1:13:12  
So they in that trick.  
Yes, yes.  
Exactly. Yeah. Yeah.

__  
Chatura De Silva   __1:13:23  
So looks like rack systems have like different design patterns like maybe if we can summarize maybe at a even later point like given different use cases like what are the.  
Best uh strategies, tactics uh might be useful.

__  
Sameer Basil   __1:13:44  
Yeah, and I think also it needs like the input of the different projects that I'd using the actual that actually using the different sort of strategies. Yeah, because one person isn't going to know all of these things, right? So yeah.

__  
Chatura De Silva   __1:13:51  
Yeah.

__  
Poornima Kahatapitiya   __1:13:57  
Yeah, and also it depends on the IT depends on the domain also like for an example summarization for something like a policy document, we can't summarize because it it needs to be word to word. So those type of things we we don't summarize then things that are like let's say the use case.

__  
Chatura De Silva   __1:13:58  
I can task control you guys. Sorry, sorry.  
Mm.

__  
Akila Weeratunga   __1:14:11  
Mm.

__  
Sameer Basil   __1:14:11  
Yeah.

__  
Poornima Kahatapitiya   __1:14:16  
It doesn't matter if it's need to be worked to it. Those things we can so like that we might have to define some like strategies that we can use and then probably publish it out so that someone can reference it.

__  
Sameer Basil   __1:14:20  
Yeah.

__  
Chatura De Silva   __1:14:23  
No.

__  
Akila Weeratunga   __1:14:30  
Yeah, I remember like in task control like so we can have like indexes in metadata level itself. Like let's say you talk about policy documents so we can have a metadata say type policy and then like in search so.

__  
Sameer Basil   __1:14:31  
Yeah.

__  
Akila Weeratunga   __1:14:48  
Like all. I mean, it's much more efficient because if the word policies contain in the user question. So yeah, yeah, yeah.

__  
Sameer Basil   __1:14:56  
Yeah, metadata filtering can definitely help because it only then it doesn't go outside of the document that you are sort of talking about, yeah.

__  
Akila Weeratunga   __1:14:59  
Yeah, yeah.  
Yeah.

__  
Sameer Basil   __1:15:08  
Alright, uh.

__  
Poornima Kahatapitiya   __1:15:09  
And another concept is this version control of documents. So that that's something we face with our production application. So like for an example a policy always updates, right. So when you do version controlling of documents, we need to have a pipeline mechanism where where.  
On the vector store, the previous data points like one way is you erase all of the previous data points related to the same same. Let's say if you have ISO 27,000 version one, we query that and we need to remove all of the data points related to it from the vector store and then we need to add the new one.  
Or the second way is we need to 1st map out the differences between policy one and policy two and identify the vector points to that and update. But the second one is a bit expensive to do. Normally what we did was the first one.

__  
Sameer Basil   __1:15:57  
Yeah, but what is the value? What is the value of like having doing that?

__  
Poornima Kahatapitiya   __1:16:02  
It's a business business value. So what happens is yeah, it's so some use cases when documents get updated, the information get needs to get updated. Otherwise I would give wrong, I mean outdated information, right?

__  
Sameer Basil   __1:16:04  
OK, OK. Domain specific sort of thing.  
Yeah, no, I get the documents being updated part, I mean, but like comparing it with the older version like.

__  
Poornima Kahatapitiya   __1:16:18  
So.  
Because the reason is, let's say you have, let's say the policy has changed within a small wording change. If you have the old policy it when we do a semantic search, we just take the cosine distance similarity, right? So we might reference that older document also, which is incorrect.

__  
Sameer Basil   __1:16:34  
Yeah.  
Yeah.

__  
Poornima Kahatapitiya   __1:16:45  
It's might be outdated information. That's why we we need to remove that information completely out of our vector store.  
That's why we need to keep that in mind. But let's say if the business use case says it's OK to give that information also, that's not gonna matter. But if the business use case is the when you upload a new version, it needs to only refer the new version and we need to remove those data points.

__  
Sameer Basil   __1:16:52  
Yeah.  
All right. OK. Yeah. So I think I'm at the end of my slides as well.  
Yeah, so these are some pretty basic things when it comes to this safety and production. So access control is basically this is not even like an AI thing, this is just a software like you know who gets like that I gauge and should have.  
The proper permission levels and you can so this comes to metadata filtering as well. You can have authorization levels like only some people can access all of the information in in the Vector DB. So yeah, prompt injection is not a RAG specific thing, but an AI specific.  
Issue. Yeah, so these are things that you need to be concerned about. Hallucination is also important because rag reduces hallucinations, but it doesn't solve it completely. So in the system prompt you need to kind of say that don't.  
To only answer data, you know answer questions based on the data that you can find and not to make things up. And you can also enforce things using thresholds and the score scoring of the rack. Citing sources also helps. This is something we do in task control.  
We can. It's easy to evaluate what the agent is saying. And yeah, if the the threshold, I mean if it's too low, you can tell the agent to say that it doesn't know. Yeah, cost and latency.  
So embeddings. So let's say embedding a document, let's say 100 page document is can be kind of. It's not pricey, but if you have a lot of documents and you're doing it all the time, if you're modifying it, making changes all the time, it can be expensive.  
Because if if let's say something changes on the document, you re embed the whole document, right? So actually if only the let's say 100 page document, if the 100th page is changed, you can keep the 99.  
You know documents as it is, and you can only change the the chunks that have actually changed. So that way you save some money, yeah.  
Limit agent steps. This limit agent steps is when you go through the iterative sort of pattern where the agent keeps retrying. Use smaller, smaller, faster models where possible because this relates to the dimensions because not every domain is very large and important.  
So if you can get away with using a smaller model and it gives you decent enough, good enough results, then you can. It should be fine. So yeah.  
So yeah, so the rag relates to vectorizing the the data that you have and then.  
Yeah, and and finding the results and then using that to generate, interpret those results, right? And the interpreting results apart comes from the agent and those two together is what makes a RAG agent.  
So that's just a basic summary of it. I would like to encourage everyone to sort of who's interested to check out Langchain specifically. They have like really good a tutorial on how to get a basic rag agent set up.  
Set up it. It doesn't take that much time. You can probably do it within an hour. It's very easy to set up and it gives you. It introduces you to the basic concepts of, you know, vectorizing, chunking and yeah, finding the results and also the parameters that you can sort of fine tune.  
Um.  
Yeah.  
We don't. Yeah, there's a Q&A slide also, but I think we should discuss a lot of things already. But yeah, I hope everyone is able to understand. Maybe not everything, but you know, at the maybe at the highest level of what a rag agent is.  
Um, yeah. Any questions that, uh, anyone has?

__  
Skenos Peniel   __1:21:40  
I have a question right? What would you consider right? Because you don't necessarily need to use track for everyone and you can also use text search, full text search.

__  
Sameer Basil   __1:21:42  
Yeah.

__  
Chatura De Silva   __1:21:48  
Yeah.

__  
Sameer Basil   __1:21:57  
Yeah.

__  
Skenos Peniel   __1:21:57  
So where would you kind of draw the line between using a full text search for something versus using a rack?

__  
Sameer Basil   __1:22:05  
Yeah, I mean, full text search is already quite powerful. I remember working with one a few years back and it can even account for things like typos. So you don't really. That's how good full text search is, right? Things like Elastic search and stuff like that.  
You know and different, so let's say in a.  
In a document you have the text, let's say running and you search just run. I mean full text search already supports it. You don't need meaning based stuff like that. Where meaning based comes into play is with larger domains and also where the user might not be technical.  
Or it's it's difficult to draw the line to be honest. But I mean let's I'll talk about something that I've worked with, let's say. So in task control we work in the construction domain and we work with a lot of like technical like systems, let's say ventilation systems or cooling.  
Or heat systems, fluid systems, stuff like that. So the The thing is though and those can be very specific. But when I ask question like I don't know all of these things, right. I might ask what are cooling systems but there's but in in that domain itself there's no specific like cooling thing. There are fluid systems there.

__  
Chatura De Silva   __1:23:11  
The.

__  
Sameer Basil   __1:23:26  
There are cooling like whatever I talk about air conditioning or refrigerants as in, you know, cold storage. So when you search cooling, when I just search something as simple as cooling systems, semantically it can figure out OK, it's kind of related to.  
You know, refrigerants, it's kind of related to air conditioning, though the word itself is not there. The word is it's not there at all, right? But rag systems, that's the only way you can answer a question like that using rag because a full text search doesn't work.  
In situations such as that, yeah, I hope that answers the the questions.

__  
Skenos Peniel   __1:24:04  
Yeah. Thank you.

__  
Sameer Basil   __1:24:06  
Yes, Poornima.

__  
Poornima Kahatapitiya   __1:24:09  
Sameer, when you were working, did you come across things like where on your documents you had codes and stuff like that? And then when you ask a question we got bunch of garbage out. Did you get some things like that?

__  
Sameer Basil   __1:24:24  
Uh.  
Not not yet at least, and we don't have code we have, but we have issues with things like tables. Currently we are not considering them because the scope is still quite limited, but we will. We have to tackle those things in the future, things like layouts, tables and.  
And yeah, still it's not we haven't really worked on those areas. I think that's when what you mentioned like layout passing stuff like that might become useful, but I have we have to try it.

__  
Poornima Kahatapitiya   __1:24:47  
Got it.  
So uh, another thing is.  
Mm.  
Yeah, another thing is about this, when we have domain specific information, there might be certain keywords, things like that. We have like the user might ask a question saying CLW, but sometimes that CLW is not there in the document, but it's like an abbreviation, so.  
These are some of the experiences that I've had. So do we do something like like can I say query rewriting where we match abbreviation to rewrite the query and like domain specific queries like domain specific I mean.  
Uh, mapping out certain keywords to certain things, those type of stuff.

__  
Sameer Basil   __1:25:40  
Yeah, so in situations like that you can. One thing that helps is it being making the agent iterative. So it does an initial search. It finds maybe something similar but not exactly and also have a high reasoning LLM model.  
So you might have noticed when cursor works, it does initial searches and then it thinks probably the first search does nothing, right? So it thinks OK, it thinks so maybe this didn't find the results. So let's go this way and maybe and when it comes to abbreviations and things like that in cursor, there are like variables right in code.  
So that variable might refer to several different things, right? So you can see if you expand the thinking step in cursor, you can sort of see how it tries to figure out is does it related? It questions itself like is it referring to this or that? So it searches both those things.  
So, so the iterative step really helps in cases like that. That way it gives you, it gives you give the rag agent more chances to hit get the right result.

__  
Poornima Kahatapitiya   __1:26:43  
Well, that's outside of the document embeddings, right? You keep the abbreviations side in the code on the agent level, right?

__  
Sameer Basil   __1:26:51  
I mean, you can't store a lot. Yeah, if it's a very few, you can. But if if it depends on the scale, if there's a lot, you can't load all of it into the the context, right?

__  
Poornima Kahatapitiya   __1:26:57  
Yeah.  
Mm.

__  
Sameer Basil   __1:27:06  
Yeah.

__  
Poornima Kahatapitiya   __1:27:08  
Got it. And does your client require context awareness checks? Because that's another thing where we need to summarize previous conversations and and that test the query and answer like an example if.

__  
Sameer Basil   __1:27:19  
Um.  
Our chats. Yeah, sorry, go ahead.

__  
Poornima Kahatapitiya   __1:27:25  
Yeah, for an example, let's say we first ask about cooling and then next question is how do we set it up? We it needs to refer to like we need to rewrite the question like how do we set up cooling? Do we do things?

__  
Sameer Basil   __1:27:38  
Yeah, we do have that. Yeah, we do have that working. So like I said, the LL, I mean what Purim asked of the others like, you know, it seems simple, but it's the fact that LMS are stateless. When you ask a question, it gives a result and when you ask a separate question, it forgets. It doesn't really actually know what.  
What's what you asked earlier? So Poornima was asking basically what you know. Basically what we do is we'll send the last 10 messages and the number 10 is configurable. So depends some answers. If the answers are very heavy, we can't really give or give it a lot of context. We don't do the summarizing step, Poornima.  
And task control? Not yet, but I think we might have to resort to that as well, because the last 10 messages might not always have everything the user might be referring to, yeah.

__  
Akila Weeratunga   __1:28:20  
Thanks.

__  
Chatura De Silva   __1:28:26  
Yeah.

__  
Poornima Kahatapitiya   __1:28:29  
So, so in that case, let's say our previous conversation has information to give out an answer. Do we still do a retrieval or do we answer it out of it? Or we if we don't, if we only don't have information, we do a retrieval.

__  
Sameer Basil   __1:28:43  
OK.  
OK, so this comes down to basically the reasoning part. So this is decided by the LLM, right? So this you can probably use the, you know, system instructions, that's that's your best tool here basically. Or you could either go with, you know, sort of like a land graph sort of model where you have like specific sort of.

__  
Poornima Kahatapitiya   __1:28:50  
Yeah.  
Um.  
Hmm.

__  
Sameer Basil   __1:29:06  
Decisions and you can split it off. OK, so you did the rag search once, you don't need to do it again. So this time now at this point onwards, just only a reason with the information you have so you can, but that depends on the prompt and you know on the exact use case.

__  
Poornima Kahatapitiya   __1:29:21  
Hmm.

__  
Akila Weeratunga   __1:29:25  
Yeah, another thing is I guess so users might switch contexts also, right? So they might like talk about something else and then then talk about another thing. So we also added like a intent checker recently, so.  
Based on the user question, we can decide whether the user asks about say a database question or about knowledge question. So that's also one one other technique. I guess we can add some kind of intent checker for say context switching scenarios.

__  
Sameer Basil   __1:30:00  
Yeah.  
All right. Does anyone have any more questions?  
Alright then.  
OK. Thank you everyone. Yes, as if you were about to.

__  
Hasith Yaggahavita   __1:30:18  
No, no. I just wanted to say thank you. Thanks, Amit. A great session. Really learned.

__  
Sameer Basil   __1:30:24  
OK.

__  
Chatura De Silva   __1:30:28  
Yeah. Thank you so much.

__  
Sameer Basil   __1:30:28  
Yeah. And thank you to everyone. I think I learned a few things as well, right? So Skenos, thank you. So yeah, very productive session and engaging as well. So yeah. All right. Thanks everyone.

__  
Akila Weeratunga   __1:30:30  
Thank you, Sameer.

__  
Chatura De Silva   __1:30:43  
Thank you so much. Until next time. Bye. Thank you, Simon. Bye.

__  
Sameer Basil   __1:30:44  
Bye then.

__  
Yousuf Mohammed   __1:30:44  
Thank you so much. Bye, bye.

__  
Peshala Liyanage   __1:30:45  
Thank you. Thanks, Sameer.

__  
Sameer Basil   __1:30:46  
Yes.

__  
Claudia Dias __stopped transcription

---
