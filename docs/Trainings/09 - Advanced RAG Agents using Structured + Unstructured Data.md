# 09 - Advanced RAG Agents using Structured + Unstructured Data

> Consolidated training documentation generated from the `Trainings/09 - Advanced RAG Agents using Structured + Unstructured Data` folder.

## Source Files

- Article - Advanced RAG Agents using Structured + Unstructured Data.docx
- Training Content Used.pptx
- Transcript.docx

---

## Article - Advanced RAG Agents using Structured + Unstructured Data

# Advanced RAG Agents for Structured and Unstructured Enterprise Data
### Designing reliable AI agents for complex database environments
## Introduction
Building AI agents that can retrieve information from enterprise databases becomes significantly more complex as systems scale from a few tables to hundreds. The training content focused on how advanced RAG patterns can be used to help agents safely and accurately work with both structured database schemas and unstructured business contexts.

## The challenge of large database schemas
The core challenge begins with schema complexity. In small systems with three to five tables, agents can often generate reliable queries with minimal context. However, when working with customer databases that contain 100\+ tables, multiple foreign key relationships, and deeply connected entities, directly feeding schema definitions into an LLM quickly causes context window overflow, latency, and hallucination issues.

## Helping the agent understand the schema
To address this, the first step is to help the agent understand the schema using metadata. Instead of exposing the entire schema in a single prompt, each table is represented with descriptive metadata such as table summaries, columns, and related tables. This metadata is then stored in a vector database, so the system can retrieve only the most relevant parts based on the user’s question.

## Splitting table summaries and schema structures
A key improvement discussed in the material is splitting this metadata into two separate retrieval collections: one for table summaries and another for exact table structures. The summary collection contains the business meaning of each table, while the schema collection stores structural details such as columns, data types, and relationships.

When a user asks a question, the system first searches for the summary collection to identify the most relevant tables and then retrieves the matching schema structures needed to generate SQL. This two-stage retrieval flow improves relevancy and reduces confusion caused by similar columns across multiple tables.

## Adding unstructured business context
The training also highlighted the importance of adding more context through entity-level markdown files. These files can contain common user questions, domain-specific terminology, sample scenarios, SQL examples, and relationship notes for entities such as orders, purchases, or suppliers.

By vectorizing these documents and retrieving them alongside the table structure, the agent can generate SQL using both the schema and the business context of the system.

## The validation layer
Validation is another critical stage in the pipeline. Before any generated SQL is executed, a validator agent checks whether the query is safe and aligned with system rules.

The training content specifically emphasizes:

- allowing only SELECT statements
- blocking DELETE, DROP, and UPDATE operations
- validating whether tables and columns exist
- enforcing LIMIT clauses
- preventing access to restricted tables
- SQL injection prevention
- prompt manipulation safeguards

## Security precautions
Security precautions extend beyond the validator stage into the database itself. The recommended practice is to use a dedicated database user with read-only permissions so that even if the generated query is incorrect, the agent cannot modify production data.

The design principles also stress:

- never trusting the LLM blindly
- applying least privilege
- hiding sensitive tables
- logging all executed queries
- logging query timings for debugging and optimization

## Response generation
The response generation stage is treated as a separate responsibility. Once the SQL result is returned, another agent or workflow step converts the output into a user-friendly response.

The examples discussed include presenting the results as:

- tables
- summaries
- charts
- visualizations

This improves the end-user experience and makes the output easier to consume.

## Human feedback loop
An important improvement path covered in the session is the human feedback loop. End users can validate whether the answer is correct through positive or negative feedback.

The system can then store:

- the original user questions
- the SQL query executed
- whether the result was accepted

For similar future questions, this history can be reused to speed up query generation and improve reliability.

## When the data layer is within control
The training also explored a second architectural scenario where the data layer is fully within the team’s control.

In this case, instead of using a separate vector database, pgvector can be used directly inside PostgreSQL. This allows embeddings to be stored as vector columns within the same database and enables semantic similarity search using SQL itself.

For simpler systems with a small number of tables, this can remove the need for separate SQL generation workflows and make the agent's behavior more deterministic through predefined query tools.

## Workflow summary
The overall workflow presented in the training follows a clear sequence: sanitize the user question, embed it using the same embedding model used for stored vectors, retrieve relevant table summaries, fetch the matching schema structure, optionally add markdown-based entity context, generate SQL, validate the query, execute it safely, and finally convert the results into a user-friendly response.

The addition of feedback capture allows the workflow to continuously improve over time.

## Conclusion
The key takeaway from the training material is that reliable database agents depend on retrieval design, validation, security controls, and structured orchestration.

As schemas grow larger and user questions become more varied, separating summaries from schemas, combining structured and unstructured context, and enforcing safe execution boundaries become essential for accuracy and scalability.

---

## Training Content Used

### Slide 1

Akila Weeratunga

Tech Lead

99x

Advanced RAG Agents using Structured + Unstructured Data

### Slide 2

Terminology

RAG — A technique where an AI fetches relevant information from external sources before answering, so its responses are grounded in real data.

Vector Database — A special database that stores information as numbers (vectors) so you can search by meaning rather than exact keywords.

Semantic Similarity — A measure of how close two pieces of text are in meaning, even if they use different words (e.g., "car" and "automobile" are highly similar).

LLM Context Window — The maximum amount of text an AI can "see" and remember at one time during a conversation — like its short-term memory limit.

LLM Hallucination — When an AI confidently makes up facts that sound believable but are completely wrong or fabricated.

### Slide 3

Scenario one 

Create an agent that can retrieve information from a database

3 tables vs 100+ tables

### Slide 4

Problems

Schema Complexity – Understanding columns, joins & relationships across 100+ tables

Context Window Overflow – Too many schemas to fit in a single LLM prompt

Performance & Latency – Multi-step schema retrieval slows response time

Missing Relationships – Agent unaware of how tables relate without explicit context

Vague User Questions – Mapping ambiguous intent to the correct tables

### Slide 5

Solutions

Make the agent understand the schema.

How? Use metadata

### Slide 6

Where to store the metadata

Vector database

### Slide 7

Further improvement

Two separate documents per table

one vector for for table summary and one of table structure

### Slide 8

Adding more context

Create .md files for common user questions related to particular entities and feed that when generating sql

Document might contain sample user questions, context about the table and foreign key relationships and sql

Vectorise the document and use both document and table structure to generate sql query

### Slide 9

Validator Agent

Is it a SELECT only? (block DELETE/DROP/UPDATE) 

Do all tables exist in the database? 

Do all columns exist in those tables? 

Does it have a LIMIT to prevent massive result dumps? 

Is it hitting restricted/sensitive tables?

### Slide 10

Security precautions

Allow Only SELECT Statements

Database User with Read-Only Permissions

Table Blocklist

Table Allowlist (Better than Blocklist)

SQL Injection Prevention

### Slide 11

Response generator agent

Convert sql result to user friendly response

### Slide 12

Improvement - Human Feedback loop

Add ability for end users to accept or deny agent response. 

### Slide 14

Tech stack

### Slide 15

Design principles 

Never trust LLM blindly

Least privilege

DB user can only SELECT

Hide sensitive tables

Log everything

Always give user a useful response

### Slide 16

Scenario Two

Data layer within our control

3-5 tables

RAG based Querying

### Slide 17

PG Vector

pgvector is an open-source PostgreSQL extension that adds support for storing and querying vector embeddings directly in your PostgreSQL database.

It lets you store high-dimensional vectors (arrays of floating-point numbers) as a native column type and perform similarity searches on them — finding the most semantically "close" items efficiently.

### Slide 18

Example 

### Slide 19

Query tools

Agent can combine tools

### Slide 20

Thank you!

---

## Transcript

__Agentri Training (Physical session)-20260403\_093245-Meeting Recording__

April 3, 2026, 4:02AM

40m 19s

__  
Claudia Dias __started transcription

__  
Akila Weeratunga   __0:04  
The topic is advanced like agents using structured and unstructured data. So basically I'd be like talking about my experience creating agents that are retrieving information from a SQL database and then.  
Presenting to the user in a user friendly man. So I guess Sameer also has a lot of experience regarding this so.  
Anyways, before beginning, I guess it's yeah, there's some groundwork on the terminology we're going to use and I think most of you are already like familiar with these terms. So like this basically.  
A technique where like AI features information from external sources before answering and it can be probably like a document and most commonly a vector database. So a vector database and a like actually goes hand in hand.  
So I I mean maybe you already know that the advantage of vector database is that you can store information that and search for like semantic similarity as supposed to a structured database.  
And yeah, like I said, semantic similarities, how close like 2 pieces of information now it can be like text images or any other thing.  
And so also the context window is also going to be very important when we are talking about these agents because there's a certain limit of information that you can feed to the agent from at a given time.  
Maybe you already have experienced it. Let's say we have a SQL database of let's say 100 plus tables and if you try to feed the SQL statements of those 100 plus tables to the LLL from.  
It will exceed the context window and it won't be able to operate properly.  
And hallucination is another problem we faced. So if we don't give the information in a structured manner and then then they might hallucinate and you wrong answer, it always tries to give an answer, but.  
Sometimes, yeah, we most of us know that it gives really we are dancers. So like I said, the scenario is you have to create an agent that can give information from a database and.  
Like we said, this also can differ. So there might be scenarios where the database might belong to the customer and we might have less control of it. So we might have to tackle that situation in a different way to say where we have a situation where we.  
Have the option to decide and design the data layer by ourselves. Let's say like we can easily then create a schema with just three or four tables and then in that situation we have to tackle it to be differently than the original 100 plus table situation.  
So talking about the problems associated with like such a large schema, we can understand that there might be like a lot of tables and the context window overflow problem we just discussed and the performance problem also. So if you try to.  
Lot of information then the LLM might slow down and you answers with lot of delay.  
And also I guess with the start collection is QL schemas we get for increase and various relationships in the between tables. So LLM must be intelligent enough to handle that situations also.  
Yeah, so the step one of tackling this problem is actually help for to help the agent to understand the screen and the way we do that is.  
We need some kind of metadata that we need to feed the agent with. So here I'm just giving an example of a Jason structure, so this might be one way of.  
Giving that information to the agent. So here we have a sample JSON schema of the table description, the columns and related tables. But the problem is here also like we have to describe each table individually and that.  
Obviously we'll contain a lot of data, so the solution to that problem is to store this information in a database.  
And yeah, so I guess maybe I'll share one of the vector databases that you use, so.  
Open the nose.  
OK.  
So here's like, uh, already is actually what we use.  
Task control project. So so here like this can be like hosted in a Docker file or also there's the managed version of it and there's also like a free tier so you can easily use it for your like copy projects.  
And uh, yeah, so.  
Here's an instance of a vector database and we can store like various table related information here. So another point I want to make is if you go back to the slide, so like the scenario here is we.  
But tries it and so in the vector database and then when he was asked the question, he first converted to a vector using embedding model and then we were done like a similar research.  
The database.  
Get the tables that are associated with the user question. So like let's say user asks what are the orders due today. So we obviously have to search the orders table so.  
That mapping and table information we can store in the vector database and then feed the structure of the orders table and then allow the LLM to generate SQL code.  
So for the improvement steps, so here you can see we have the table description in the columns. We can split this description part to a separate collection and the structure to a separate collection. The reason is.  
Because sometimes like let's say we are storing the table name and the columns and you're also storing the data type for example here. So this if you store another table, say customers or something and.  
The columns also might be like similar and the data's also might be similar, so the LM might get confused with the relevancy score. So the best practice is to store the table summary in a separate collection and also the table section.  
Separate collection. For example, if you see here, yeah, like so we have a sample Postgre database with just three tables and we can store the summaries in a separate collection.  
So yeah, when we like store data points in quadrant, we can see like the plain text context also. So it stores the vector and also the plain text content. So you can see we have like a summary for each table.  
And uh.  
Oh, so if you see a table schema here, we store the structure in a yeah, separate collection. The advantage here is then when they say initially asking the question.  
The I mean the can like get information from the table summaries and let's say and like this has more context and more relevancy rather than the structure so.  
It can search the structure and I mean the summaries and get the appropriate tables and then it can query query the vector database again to get the structure. So this is like very important when we have like lot of tables.  
So we can say just return the top three or five tables to generate the SQL query.  
Yep. And another way of like improving accuracy is we found out that some like let's say so even though the table context is there, if we can.  
Feed the agent some additional context like depending on the project. So if we know beforehand that we are creating order management system and if we can have separate MD files for each.  
For each entity in the system like orders, purchases, supplies and so on, and if we can also write the MD file with some sample questions and sample scenarios.  
And where the user might query regarding those entities, those contexts also we can feed to the agent. So the agent will generate the SQL query based on the table schema and also.  
That those MD files. So that's another way we improved accuracy of those SQL legends.  
And the other thing we have to think about is validation. So these agents we can create as a agent pipeline like we used like chain and in line chain we had the opportunity of creating a graph.  
And have each agent as a node so that way we can assign responsibilities for each agent and it will be like more accurate in the end. So likewise we can also create a validate agent and the validator.  
Agent you can have logic to prevent like harmful queries, so we don't want the to execute say update or delete query against the database. So and also we have to ensure the proper result is returned.  
And also sometimes there might be queries that like take a long time to run. So that kind of logic we can put it in the validator agent. Another thing is.  
In the schema we can have like various tables which we don't usually want to associate with SQL queries like I don't know the sleep base tables and so on. So we can.  
Prevent decoding those tables using the validate agent.  
And yeah, like I said, the security precautions are also kind of the same. And now the important thing is it is best if you can give a separate user to the agent that has only read only permissions. So I guess if you run.  
The system in production might be in trouble if the agent like update or insert statements. So it is best if we can restrict the agent in the user level also.  
And also in the validate agent we can again have some security precautions as well. So like we can test with a. So there might be like users who try to.  
Manipulate the agent to execute like SQL injection queries and so on. So we must kind of write some logic to detect and block those queries also.  
And the other thing is the response, so.  
Like here the agent will give a based on the SQL uh execution but.  
At the end of the day we have to like interact with the user in a user friendly manner so we can create another agent that is responsible for generating like user friendly responses.  
And yeah, I mean, we can be creative with it as we like. We can create like charts, tables and visualizations so that we'll enhance the experience.  
And yeah, another thing I guess we discussed at task control and I don't know whether this is implemented at the human feedback loop, but if we can.  
Create AI mean the chat itself. Another good idea might be for the user to rate the answer with the it's a correct answer or not. In that way we can get some feedback and.  
Did the agent know that the query you executed was wrong? It might be the other way around. Also we can let's say we can have a separate table or something and store this result was correct and this is the SQL query executed and this is the user question.  
So in the future, if a similar question gets asked, we can search the table and execute that similar query. In that way we can save like a lot of time. So that's a.  
Like a improvement where we can like cache miss queries based on this human feedback.  
Yeah, I don't know what they see probably, but.  
Yeah, this is like the workflow I explained earlier. So you must ask a question and we thought we must like sanitize it for like SQL injection and stuff and then we have to 1st embed it.  
Uh, before searching the vector database. So the important thing here is uh.  
The embedding model should should be the same that we used to embed the vectors also.  
So.  
There might be like different embedding models for different purposes. So I guess we use Google's embedding model here for because it like supports multi languages so.  
Yes, and after embedding the user question, we can do a similarity search and 1st like I said earlier, we can search the table summary collection and find tables that most match the user's question and then we can get the.  
Table structure and also option the additional entity information using the MD files and then the agent generator SQL. And then of course there's the validation agent, the query executor, the response.  
And there's the feedback loop using the thumbs up or thumbs down buttons.  
So.  
Yeah, this is kind of the tech stack we used at task control. So I mean this kind of optional, I mean all the embedding ones I guess were from Lord, I mean open AI and Google.  
For orchestration, I guess if you are chaining multiple agents, I guess line chain would be like a very good option. And yeah, the embedding model like I said, yeah, text embedding 004 is like multilingual and.  
The tester of course you can. There are many SaaS products like Pinecone, Quadrant and this database of course is beyond our control. Mostly it's like customer controlled so.  
Maybe.  
No, I mean, OK.  
We can, yeah, just go to the design principles, so.  
One thing is not to trust the LLM blindly and have least privilege for the LLM and of course the read only user and other good practice is to log the query is executed, log the.  
Time for the query and because that will be like beneficial in the long term. So if the one problem I guess we all have is debugging agent. So I guess logging everything's best practice we can.  
Try to find out where the agent went from and of course always try to get a useful response to the end user. Yeah so.  
Let me quickly show some board that I created to demonstrate this scenario.  
Um, yeah, so.  
Here what I have done is I have just used the three tables I showed earlier and try to generate create an SQL agent. I mean agent appeal once based on this.  
Tables. So yeah, I didn't have time to like create a pipeline, pipeline or anything, but I have like just created functions for those each tables.  
I mean each uh uh agent.  
And uh.  
Yeah, so likewise.  
Yeah, and also you can see there are some table summaries which I generated, which I embedded to quadrant and also the schema structure.  
Structure so.  
To show the end result in action.  
So it's something like this and the scary thing is that like cursor was like able to create this in like you know hour below so.  
I guess in the future we just have to understand how to architect the software and the implementation part. We can use cursor or whatever we like. So since this is like just three tables, it's able to like answer.  
Very well. So let me just task with sample question.  
Um.  
Yeah, so.  
If you like, yeah.  
Run this QA query and then present the information in the user friendly manner.  
But the complexity arises actually when there's like a lot of tables and a lot of like following key dependencies and so on.  
So.  
Yeah, like where is like I said, like yeah, if you have the proper architecture and how to do it, I guess implementation is now kind of very recent.  
Offloaded to these IDs and yeah, the next scenario I want to discuss is if the data layers within our country.  
Like uh.  
They are like, so there might be scenarios where we don't have to interact with the customer database, so we just have to create an agent that is and we have the option of like creating it.  
Data layouts and if that's the case, a very good option would be like PG vector because we don't need a separate vector database like quadrant or anything. We can just have one database and what PG vector is is it's like a Postgres.  
Extension and simply you can enable it and in the table you can just add a column saying you know description or something and then you can create the type vector.  
So example might be like this.  
Yes, so this allows like storing data in vector format in Postgre itself and again you can just use a like a simple SQL query to.  
Uh.  
Find like relevant documents.  
And uh, yes, also there's some indexing stuff also going on there, so.  
And yeah, so at the end of the day it's pretty simple. And the other thing is we can skip the SQL generation part altogether if we are doing such a scenario, so because we already know.  
What table has the embedding and we can kind of like simply create tools for the agent. Let's say the tool say find relevant documents or something and then we can kind we since you already know the query.  
That will make the more the engine more deterministic and yeah you can add additional tools to filter by to add filter by metadata like let's say filter by data or something so.  
For the agent, you can add more tools in that scenario. So yeah, I mean if the situation is not so complex, I guess this is like a PG vector is like a very good option there.  
Yeah. So I guess those are the slides I have and so if you have like any questions I can maybe answer.

__  
Yousuf Mohammed   __25:06  
Akila, so yeah, so I think you have couple of vector collections or store site. So are you also storing the table columns in the vector database?  
2.

__  
Akila Weeratunga   __25:22  
Yeah, like we store the entire table structure, so.  
If you can see.

__  
Yousuf Mohammed   __25:36  
Yes.

__  
Akila Weeratunga   __25:37  
And yeah, so currently I'm just sorting this like Jason structure, but it doesn't have to be like Mr. Jason or anything. You can just create like, yeah, one Jason document per table and this will be used by LLM to.  
General disk.

__  
Yousuf Mohammed   __25:55  
Also when a query comes in, I'm guessing both of these vector stores are being sort of semantic searched or coded and no primarily are you sort of coding the summaries table, summaries store, this table, this table schema store.

__  
Akila Weeratunga   __26:04  
Um.  
Yeah, initially I will be, yeah, quoting the summaries. So let's say you you ask like what are the suppliers having the order picks or something. Then I will be quoting these collections and identify supplier table is the most relevant table.

__  
Yousuf Mohammed   __26:18  
Yeah.

__  
Akila Weeratunga   __26:30  
Then again I will be querying the schema collection to get the table structure and then based on that only I will be yeah generating the query.

__  
Yousuf Mohammed   __26:39  
I see.  
Also the table schema coding. It's not really going to be a semantic search, right? It's more of like just given this key, just get me the document I see.

__  
Akila Weeratunga   __26:46  
No.  
Yeah, yeah.

__  
Yousuf Mohammed   __26:53  
Yeah, I was a bit confused like why do you sort of have to semantic search the column columns and stuff. But yeah, that makes sense. And regard to the chat history now since you mentioned, so I'm guessing it's more of like an agent pipeline, right? Query comes in and sort of goes through several steps of agents and whatnot.

__  
Akila Weeratunga   __26:56  
Oh.  
OK.  
Um.

__  
Yousuf Mohammed   __27:11  
So the chat history like are you sort of only persisting it to the main agent and keeping the other agents more or less stateless. So the the conversation history is kind of made aware to other sub agents as well.

__  
Akila Weeratunga   __27:12  
Hmm.  
Yeah, I guess the conversation history, of course we can give access only to the main agent and we have, we have to I guess have some kind of user mapping there also, right. So the user mapping.  
And there is a conversation history. I guess we can store it separately and let the main agent handle it like this.

__  
Yousuf Mohammed   __27:50  
I see if it's OK, not the follow up sort of a question. So yeah, since we have sort of reg that is supposed to kind of minimize the context utilization I suppose. So have you like run into like any use cases where you ask a question but.

__  
Akila Weeratunga   __28:05  
Mm.

__  
Yousuf Mohammed   __28:10  
Since the the rack pipeline wasn't able to retrieve the most relevant table, which kind of messed up the the output.

__  
Akila Weeratunga   __28:19  
Yeah, the relevancy score, yes, like we'll find we might encounter such scenarios. So I guess the relevancy score like that's the similarity baseline, right? I mean.

__  
Yousuf Mohammed   __28:19  
It.  
Hmm.

__  
Akila Weeratunga   __28:36  
When doing a similarity search, you can fine tune it to a between a value of 0 to one. So one way is just fine tuning it to identify the correct threshold. I guess for like Google embedding models it's like 0 point.  
Six and another thing I guess it's also since you mentioned the context window. So yeah, I mean we have run into scenarios where we store like lot of check history and.  
Feeding the entire context to the agent might result in like this context overflow scenario. So in that case also I guess we should like limit the number of chat messages sent.  
And yeah, use that kind of like limiting techniques to, yeah, prevent those errors.

__  
Yousuf Mohammed   __29:35  
Mhm.  
Thank you.  
And.

__  
Sameer Basil   __29:43  
Akila, can you also like talk a little bit about, I know you talked about some of the like risks that the, you know, give read only access and stuff like that. Can you also talk about some like downsides that you have experienced with this sort of method?

__  
Akila Weeratunga   __29:59  
Which one did you?  
Mm.  
Hmm.  
Hmm.

__  
Sameer Basil   __30:23  
But you know.

__  
Akila Weeratunga   __30:25  
Yeah. So I guess one, yeah, like main, one of the main issues I guess we encountered was like when users ask questions, so.  
Especially in task control. So I mean they're like, I mean they can ask the let's say how many. So they they can ask the same question in different ways, like how many costs.  
Belong to this brand or how many automobiles. So cars and automobiles, they can mean the same thing, but like they are different words. So that kind of better it there might be scenarios where like they have this.  
Let's say enum value and the enum value is actually a row in the database and not a column or anything. In that case there might be problems.  
Like even if you was asked the question, they asked no way of like a for the agent to know that the information exists with with the table structure. So I guess there are like two ways to tackle that scenario. One is.  
I guess what we did initially, we actually, if it's possible, we can actually kind of create a large view of the tables and then.  
Embed the rows and store it in a vector database. If you want semantically similar, I mean if you want to search the data itself, that is 1.  
Where we try to solve it, but then the problem we had was we had to keep that with the still updated with the database and in the long term it was like very impractical. So yeah, the way you can tackle that data is if you know beforehand that the.  
You have this VM and users are going to ask question from this role related data itself you can.  
Add add some MD files with the proper context and feed it to the agent and this MD files also you can store it in the vector database. So let's say you ask question related to orders.  
And then we then at that time only we can retrieve that order SMD file and that way we don't have to like load everything. So that is one way of.  
Tackling that scenario, so regarding latency and everything I guess.  
Sameer, I guess you did a fix for that one right regarding the latency.

__  
Sameer Basil   __33:29  
Yeah, somewhat. Uh, like a little bit of improvements, maybe like 10%, but the overall latency was pretty much the same.

__  
Akila Weeratunga   __33:38  
OK, good.

__  
Sameer Basil   __33:38  
Because, I mean, we can't get rid of any of the steps, right? Like the one you mentioned in those slides, those steps kind of have to be there for it to be reliable and yeah, and safe.

__  
Akila Weeratunga   __33:44  
Mm.  
Mm.  
OK, uh.

__  
Yousuf Mohammed   __33:55  
Are they all using the same model? I'm just trying to understand the the model that can sort of occur from the the latest that can occur from the model itself.

__  
Akila Weeratunga   __34:06  
Model in the sense the embedding model or the like the.

__  
Yousuf Mohammed   __34:08  
Uh, the I would stay in the model since you had a bunch of uh hazes running.

__  
Akila Weeratunga   __34:13  
Yeah, I mean for the stuff like you can like if you're building like a lot of agents, we can maybe change someone like let's say the response agent. So it doesn't do any hard pressing. You can use GPT for for that one, but.  
Say for the main part where the we are, it's like accuracy is very important. You can use like a large model like JPD four or something for like the SQL generation part.  
We can anyway mix and match between the, yeah, the new models if you are using like a agent pipeline.

__  
Yousuf Mohammed   __34:51  
Mm-hmm. So in this summary, so, yeah, sorry.

__  
Sameer Basil   __34:52  
This.  
Yeah, just to add to that, Yousuf, I think we were doing a lot of LLM calls here and there because we get the to trigger the RAG results. The initial LM call is there and once the RAG returns the schema it you know we use the LLM to decide is this enough or do we call the RAG again?

__  
Yousuf Mohammed   __34:59  
Yeah.

__  
Sameer Basil   __35:14  
To get some more results and you know there's so many several LLM calls, right? So that also adds, it's not just the model, you know the the number of times we call the LLM also increases the sort of latency.

__  
Akila Weeratunga   __35:30  
I see.

__  
Yousuf Mohammed   __35:31  
Um.  
And since I'm guessing the summaries are built at the very beginning or probably as a preliminary step. So in the summary space like does it also establish the relationships between the the tables?

__  
Akila Weeratunga   __35:41  
Mm.  
No, I mean summaries, I guess it's just the context and so if we Scroll down here the following case and everything like I guess we stored in the table structure because it's only like.  
Yeah, decided when generally the SQL query, but I guess I see your point also. So I mean when user asks a question, I mean sometimes beforehand it might.  
Need to like query two or three tables, but uh yeah, I mean.  
Restore the foreign key columns and everything in the structure. Yeah, I think that was pretty accurate enough for our scenario.

__  
Yousuf Mohammed   __36:39  
That's it. That's it. Thank you.  
OK.  
OK.

__  
Akila Weeratunga   __36:50  
Yeah, I guess if there's no more questions, I guess you can wind up and yeah, if you I guess you need to be encounter a scenario where you need to be listening as a kind of agent to.  
Approach me or something regarding the text.

__  
Claudia Dias   __37:15  
Team, do we have any more questions?

__  
Akila Weeratunga   __37:26  
Yeah, seems like that's the trick. See. Yeah, yeah.

__  
Claudia Dias   __37:27  
I guess we can wrap up the call. Thank you.  
Akila.

__  
Akila Weeratunga   __37:33  
Thank you.

__  
Claudia Dias   __37:34  
And thank you everyone for joining.

__  
Diyanada Gunawardena   __37:35  
Thank you, I believe.

__  
Sameer Basil   __37:37  
Thank you.

__  
Yousuf Mohammed   __37:37  
Thank you. Have a nice day. Bye, bye.

__  
Akila Weeratunga   __37:38  
Thank you.

__  
Uditha Bandara   __37:38  
Thank you.

__  
Claudia Dias __stopped transcription

---
