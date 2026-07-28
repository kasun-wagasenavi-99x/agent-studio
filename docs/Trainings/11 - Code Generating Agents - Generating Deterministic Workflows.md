# 11 - Code Generating Agents - Generating Deterministic Workflows

> Consolidated training documentation generated from the `Trainings/11 - Code Generating Agents - Generating Deterministic Workflows` folder.

## Source Files

- Article -Code Generating Agents - Generating Deterministic Workflows.docx
- Training Content Used.pdf
- Transcript.docx

---

## Article -Code Generating Agents - Generating Deterministic Workflows

## From SQL to Code: Building a Smarter Data Agent
### The Problem: Making Data Accessible to Everyone
The core problem explored in this session was simple.

A user, technical or not, should be able to:

- Connect to a database
- Ask questions in plain English
- Receive answers as tables, charts, and insights

All of this without writing SQL, building dashboards, or relying on data analysts.

The goal is not limited to databases. It also extends to structured data such as large datasets and flat files.

### The First Approach: Tool-Based Interaction
An initial idea was to wrap every database operation as a tool. For example:

- Get tables
- Get schema
- Query table
- Join tables

While this aligns with common agent design patterns, it creates several issues:

- Every intermediate result is passed through the model’s context window
- Large datasets overwhelm the context
- Multiple tool calls are required for a single query
- Cross-database queries are not possible

This approach forces the model to reason over raw data, which is not scalable.

### Moving to SQL Generation
The next step was to let the agent generate SQL queries.

This reduces multiple tool calls into a single query, but there are still limitations:

- Full result sets are returned to the model
- SQL dialect differences such as MySQL and SQL Server create inconsistencies
- There is no support for post-processing or chart generation
- The system is limited to querying only

SQL improves querying but does not solve the broader problem.

### The Shift to Code Generation
The key idea was to let the agent generate code instead of SQL.

In this model:

- The agent writes Python code
- The code runs in a sandbox environment
- Only the final result is returned

This allows the agent to:

- Query data
- Apply additional filtering
- Generate charts
- Use logic such as conditions and loops

As highlighted in the session:

SQL answers a query. Code solves a problem.

### Why SQLAlchemy?
SQLAlchemy was chosen as the interface for database interaction.

The reasons are:

- It is widely used and appears frequently in training data
- It provides a unified abstraction over different SQL dialects
- It simplifies how database operations are handled

Instead of writing raw SQL, the agent generates SQLAlchemy-based Python code.

### The Introspection Pipeline
Before generating code, the agent must understand the database structure.This is handled through an introspection pipeline with three steps:

#### 1. Connect and Inspect
The system connects to the database and extracts:

- Tables
- Columns
- Foreign keys

#### 2. Schema Generation
Each table is converted into a Python file representing an ORM class.

#### 3. Annotation
An agent enriches these schema files by:

- Adding descriptions
- Explaining fields
- Suggesting joins
- Identifying implicit relationships

Sample data is used to improve this process, helping identify relationships that are not explicitly defined.

The final output is a set of annotated Python schema files that act as the grounding layer.

### The Query Agent
The query agent works as a conversational system with an agentic loop and a small set of tools:

- List schemas
- Read schema
- Execute code
- Ask user questions

Instead of loading everything into context, the agent:

- Scans available schemas
- Loads only what is needed
- Generates and executes code

If needed, it asks follow-up questions to clarify user intent.

### Managing Context Efficiently
A key design focus is controlling how much data is exposed to the model.

Mechanisms include:

- Results are always returned in tabular format
- If row count exceeds a threshold such as 50, results are truncated
- The model is informed when results are partial

Different context modes are also supported:

- Full context includes all previous outputs
- Compact mode includes only summaries of tool activity
- Minimal mode includes only user and assistant messages

This ensures efficient use of the context window.

### Cross-Database and Advanced Processing
By generating code, the agent can go beyond traditional SQL.

Within the sandbox, it can:

- Connect to multiple databases in one session
- Run queries across them
- Combine results using pandas
- Perform in-memory processing

This enables cross-database aggregation and more advanced workflows.

### Visualization and Extended Capabilities
Since the agent operates in Python, it can:

- Generate charts using libraries like matplotlib
- Transform data using pandas
- Perform analysis within the same execution

Querying, processing, and visualization happen together.

### Handling Real-World Data Challenges
#### Implicit Relationships
Not all databases define relationships clearly. By analyzing sample data, the system can infer hidden relationships and suggest joins.

#### Business Context
A limitation identified is the lack of domain-specific understanding, such as mapping internal field names to business terms.

A proposed improvement is to:

- Allow user-editable annotations
- Add additional business context to schemas

### Beyond Databases
This approach can be extended to flat files such as:

- CSV
- JSON
- Excel

The agent uses pandas to read and process these files directly, creating a consistent experience across data sources.

### Conclusion
This approach changes how data systems are built:

- From tool-based orchestration to code generation
- From querying data to solving data problems
- From rigid interfaces to conversational interaction

By combining code generation, schema introspection, and sandbox execution, users can interact with data in a more natural and scalable way.

---

## Training Content Used

-- 1 of 15 --

Code Generation Agents
How I built a data agent

-- 2 of 15 --

The Problem I Wanted to Solve
A non-technical person should be able to:
Connect their database
Ask questions in plain English
Get answers — tables, charts, insights
No SQL. No dashboards. No waiting for a data analyst.
And it should work on any structured data source — not just databases.

-- 3 of 15 --

The First Obvious Idea
Wrap every database operation in a tool.
agent → get_tables()
← ["orders", "products", "customers", "order_items" ...]
agent → get_schema("orders")
← [schema → context]
agent → get_schema("order_items")
← [schema → context]
agent → query_table("orders", limit=1000)
← [1 000 rows → context]
agent → query_table("order_items", limit=5000)
← [5 000 rows → context]
agent → join_tables("orders", "order_items", on="order_id")
← [6 000 rows → context]
Note: Every intermediate result transits the context window — the model reasons over raw rows. Multiple round-trips per question, and cross-
database queries are impossible.

-- 4 of 15 --

What About Raw SQL?
Better — the agent generates one query instead of chaining tool calls.
But it hits a ceiling quickly:
Full result set still returns to context
No cross-database queries — SQL has no concept of two connections
No post-processing or charts in the same step
Dialect fragmentation — Postgres, MySQL, SQL Server all differ
SELECT p.Name, SUM(oi.Quantity * p.Price) AS Revenue
FROM OrderItems oi
JOIN Products p ON oi.ProductId = p.Id
GROUP BY p.Name
ORDER BY Revenue DESC
LIMIT 5

-- 5 of 15 --

What If the Agent Wrote Code?
One program. Sandbox execution. Only the answer comes back.
If the result exceeds 50 rows, Tessera returns the first 50 and tells the agent: "Result truncated — 50 of N rows returned." The agent
decides whether to refine.
"SQL answers a query. Code solves a problem."
rows = [dict(r) for r in result]
# rows is the only thing that leaves the sandbox
# 5 rows, not 5 000
from ecommerce.Products import Products
from ecommerce.OrderItems import OrderItems
with Session(engines['ecommerce']) as session:
result = session.execute(
select(Products.Name,
func.sum(OrderItems.Quantity * Products.Price).label('Revenue'))
.join(OrderItems, Products.Id == OrderItems.ProductId)
.group_by(Products.Name)
.order_by(func.sum(OrderItems.Quantity * Products.Price).desc())
.limit(5)
).mappings().all()

-- 6 of 15 --

Why SQLAlchemy?
The model knows it deeply — the most widely used Python ORM, present across millions of repos and training data.
It speaks every SQL dialect through a unified interface — swap the engine, the code stays the same.
Traditional tool-calling gives the agent a stamp set. Code generation gives it a paintbrush — the schema files are the palette, the
sandbox is the canvas.

-- 7 of 15 --

Why Code Generation Wins
TOOL-CALLING 	RAW SQL 	CODE GENERATION
Intermediate data in context 	Everything 	Full result set 	None
Cross-DB 	No 	No 	Yes
Post-processing 	Model, mentally 	No 	pandas / numpy
Charts 	Separate call 	No 	matplotlib, same script
Control flow 	No 	No 	Loops, retries, conditionals
Before it can write code, the agent needs a grounding artifact.
In an ideal world — dump the entire schema into context and start asking questions.
For small databases, you can.
But at scale — 50 tables, annotated, with sample data and relationship graphs — youʼd blow your context window before asking a
single question.
So the agent needs something it can query selectively.
Load summaries first. Load full detail on demand.

-- 8 of 15 --

Introspection Pipeline
DB
Connection
① ConnectAndInspect
───────────────
EF Core introspects schema
tables · columns · FKs
② GenerateSchemaFiles
───────────────
One .py per table
SQLAlchemy ORM classes
③ AnnotateRelationships
───────────────
Samples rows · GPT-4o
enriches
summary · column notes
implicit FKs · joins ·
archetype
schemas/
{slug}/*.py
Runs once per connection. Output: a folder of self-describing Python files — the agent's grounding artifact for this database.

-- 9 of 15 --

What the agent reads to decide relevance 	What the agent codes against
A self-describing, type-safe SDK — for one table.
Suggested joins:
JOIN Categories ON Products.CategoryId = Categories.Id
"""This table stores products available for sale,
including categories, prices, stock levels
and creation timestamps.
Table archetype: transactional
Columns:
Id 	int 	NOT NULL — Primary key
CategoryId 	int 	NOT NULL — FK to Categories
Name 	nvarchar(200) NOT NULL — Product name
Price 	decimal(10,2) NOT NULL — Selling price
StockQuantity int 	NOT NULL — Current stock level
IsActive 	bit 	NOT NULL — Available for sale?
CreatedAt 	datetime2 	NOT NULL — Creation timestamp
"""
class Products(Base):
__tablename__ = "Products"
__table_args__ = {"schema": "dbo"}
Id = Column(
Integer, primary_key=True
)
CategoryId = Column(
Integer,
ForeignKey("Categories.Id")
)
Name = Column(
String(200), nullable=False
)
Price = Column(
Numeric(10, 2), nullable=False
)
StockQuantity = Column(
Integer, nullable=False
)
IsActive = Column(Boolean, nullable=False)
CreatedAt = Column(DateTime, nullable=False)

-- 10 of 15 --

The Query Agent
list_schemas()
read_schema(table)
execute_code(script)
ask_user(question)
User
Question
Conversational Agent
──────────────
Streaming loop · 30 rounds
Scan summaries
Pick relevant tables
Load .py on demand
Cache for turn
Docker sandbox
Python · SQLAlchemy ·
pandas
Self-corrects · max 5×
Pause turn
Await response · Resume
Streamed
Response

-- 11 of 15 --

Comparison with Runbyte
RUNBYTE 	TESSERA
Domain 	MCP tool orchestration 	Database / data querying
Grounding artifact 	Generated TypeScript modules from MCP tools 	Generated Python schema files from DB
Sandbox 	WASM / QuickJS 	Docker
Context problem solved 	Tool definition bloat at scale 	Schema size at scale
Primary win 	Up to 98.7% token reduction 	Natural language → data
"Tessera is essentially Runbyte applied to the data layer."

-- 12 of 15 --

Demo

-- 13 of 15 --

What This Pattern Actually Gives You
Cross-DB queries — two SQLAlchemy connections, one Python script, joined in pandas
pandas / numpy — aggregate, correlate, reshape, compute rolling averages in the sandbox
matplotlib / seaborn — chart generation in the same script, returned as an image
Control flow — loops, conditionals, retries, all free inside the generated code
In-sandbox filtering — fetch 100k rows, return a 5-row summary, context never sees the bulk data
Auditability — the generated code is inspectable, replayable, debuggable
Privacy — sensitive data flows from source to result without ever transiting the model context

-- 14 of 15 --

Beyond SQL
The same pattern — no introspection pipeline needed.
Drag and drop `.csv` · `.jsonl` · `.xlsx` · `.parquet`
pandas reads the file directly in the sandbox. Same agent. Same code generation. Same interface.
Open design question:
For databases, the introspection pipeline generates annotated schema files — a rich, type-safe grounding artifact.
For a raw CSV, all you have is a file. How do you give the agent an equally useful surface to work with?
df = pd.read_csv("/data/orders.csv")
result = (
df.groupby("category")["revenue"]
.sum()
.sort_values(ascending=False)
.head(10)
.reset_index()
)
rows = result.to_dict(orient="records")

-- 15 of 15 --

---

## Transcript

__Agentri Training (Physical session)-20260417\_093242-Meeting Recording__

April 17, 2026, 4:02AM

59m 38s

__  
Claudia Dias __started transcription

__  
Yousuf Mohammed   __0:04  
Yeah, so first of all, good morning guys, and I'm not sure we'll come to it, but I think the title goes as the today's session goes has more to do with the code generating agents, and I think it was the last session that I.\..  
The kind of presented in this series was more in line with the code generation agents, but yeah, you can also think of it more of like something along deadlines, so to, yeah, I think I'll get the presentation slightly.  
And I'll try to make sure this one doesn't take a couple of hours like the last time. I'll just try to keep it relatively short. So yeah, and also, yeah, so a bit of a thing with code generation agents and.\..  
I mean, more on that later, but I think even the last couple of sessions that we had in this series was mainly to do with the, I would call them data agents. So how would you exactly, you know, like interact with databases through natural language or through.\..  
Agents, right? So, this is more of like a reflection of a bit like my journey on how I built this data agent, right? So.\..  
Yeah, so the essential problem that I wanted to solve was more of like, you know, a non-technical person, an individual should be able to sort of, you know, like query a database. When I say query, but not just like, you know, asking basic questions, but more of like.\..  
you know, get, you know, like tables, charts and insights and whatnot. And I mean, I wouldn't really, you know, scope it down to just non-technical people. I think even technical people will be like, you know, really fancy having such a system where they can like, you know, directly.  
Interact with the databases without having to, you know, like poke through, you know, lots of SQL and manual coding and whatnot, which, of course, is can become, you know, like.\..  
I would say cognitively tough, right? So yeah, so essentially this is the problem that I wanted to solve. And the other thing is, yes, so ultimately, at least the ultimate goal is that it shouldn't be really restricted to just.  
Databases, maybe I should be able to interact with the the flat files too, because if you take this big data or, like, you know, all maybe scenarios that you would have, you would have to, you know, like work with the, you know, like millions of rows and probably even more.  
Right, so just wanted to keep those things in mind as well. And now, when it comes to an agent that you want to build that is, let's say, wants to interact with the database, I think the first obvious idea that  
that someone could have a set wrap every database operation in a tool because now when you dive into this agentic world, I think the general idea is that what essentially becomes an agent is basically an in a loop with having access to, let's say, tools and memory and.\..  
You know, like a proper harness in the surrounding, so in that philosophy, I think wrapping operations in a tool kind of makes sense, but in that case, they will probably have something like this, right? So, probably have some tools saying, like, get tables and get schema and you know, code a table.  
Now, this could be at the basic level. And now let's imagine that you want to join multiple tables, so which means that you might think of having a separate, you know, like a tool to sort of join tables. And as you can see, this is essentially  
reinventing the wheel because we already have a clear or a well-defined and a very matured language which might be even more mature than some of the programming languages because it has been there like since forever. So we already have SQL, right? So which is the probably the standard.  
way to interact with database. And I mean, it's not just this declarative thing. So with this wrapping everything in a tool, I think you can also run into several other issues, right? Because when I say query table, then it means that I'm going to.  
Fish everything into the model, which is definitely not sustainable. Of course, up to, let's say, even 500 rows probably makes sense, but I wouldn't say makes sense, but we can do it, but you know, like it's not exactly scalable because essentially you don't really want to pollute your context window because with LLMs.  
probably the, I wouldn't say the unfortunate thing could be even the fortunate thing as still. The one limiting factor is that they have a limited context window, right? So they aren't essentially a silver bullet that you can feed everything into it. So.  
Then I think, and step over, this will be, like I mentioned, we can think of using row SQL, right? So then we just tell the agent, fine, okay, now I just have this set of schemas, so generate a query, right? So then I can probably imagine having a.\..  
A tool called execute SQL, so to which this code will be passed. So, in this scenario, the one thing that kind of me a bit was one thing with SQL is that they have different dialects, right? So, even though it's.\..  
It has with the standard set of operations. Now, imagine you know, MySQL and SQL, so, and even with SQLite and SQL, that you have different conventions, right? Their own flavorations, so that's one thing, and then when you get this full result again, yes, there's a chance that.\..  
that you could fetch. I mean, there's no control over like what sort of how many rows that you are targeting, right? So, and also the other thing is that you are only limited to SQL in this case. And of course, you don't really get the chance to do post-processing or charts, right?  
unless you have specific tools around it. But even for those tools to work, then it's a matter of having an execute SQL tool, and then you might have to have another tool saying generate chart. Now, for these two tools to interact, now they have to flow between the context window. And like I said, we are trying to.  
save the context window or utilize the context window in the most efficient manner. So yeah, so then the, I think the next iteration will be more of like, okay, what if the agent wrote code? Now this might seem family given the audience here as well, given my previous session that I mentioned.  
So I think applying the similar philosophy here, right? So it's essentially having the agent writing a program instead, right? So the code in this case will be something like this. So this is, of course, Python. Now, if I, if this seems a bit.\..  
Take now, yes, no, this is not really like cross equal in this case, but this is more of like, yeah, if I flow it up a bit now.  
I wish I could highlight all the lines here, but it's trying to be too smart. But anyway, now in this code block, so this is where it imports certain stuff and essentially starts the session as well. So I'll explain that in a bit. And then there is session to execute.  
And you can see it has this ORM like query. Now, to some of you all, this might seem familiar if you have worked with the SQL Hakami. So this is essentially the most popular ORM that is out there for in Python for SQL. So  
The idea here is that we have the agent write SQL Academy code, and I'll get to that in a bit. And talking about this returning results now, in this case, if the agent wants to do additional filtering on top of what it could do with the SQL.  
It can do that too, because essentially the agent gets the access to a sandbox environment, a Python sandbox environment, where it can write whatever the code it needs to, right? And yes, so essentially the SQL, I would say SQL answers.  
query, but in this case, the code sold something a bit at the bit of a higher level. And yes, to justify why I have chosen SQL Academy, right? Now, if you think about these LLM models, of course, they are nowadays, they are trained on trillions of parameters.  
and they have seen, you know, like millions of repos and training data and whatnot. And you know, SQL Archemy being the standard to the industry standard Python ORM. Of course, the models have seen it millions of times. So which means that they know how to write the SQL Archemy code.  
without really, you know, getting itself confused. And the other reason, now you can imagine, like instead of wrapping things into an ORM, we could have also, like, you know, have the unified way of saying, just write the code.  
with the SQL code in line to it. But then I felt something here was that now, like I mentioned, SQL comes in different dialects, right? But for example, if it takes SQL, so for an example, so you can't really say like.  
Create table if not exists, which is which works with the MySQL, but it doesn't in SQL Server, so those things we had to keep in mind, right? So, instead of like having to go down that direction, now if you have like an ORM interface, so just like it makes a developer easy to, you know, like reason out.  
can interact with the database in a more higher granular level. So likewise, I wanted to give the agent that capability as well. So, and on top of that, the way I, the analogy I'm imagining is more of like this code generation.  
is that essentially giving the agents more of like a paintbrush, right? So the paintbrush in this case will be the code generation and a canvas, right? So it's essentially like creating it as an artist. The canvas, I would say it's more of like the sandbox environment. So yeah, and expanding on.  
Why code generation wins? Now, if you do a quick comparison between tool calling to raw SQL code generation, so, like I mentioned, with intermediate data in context with tool calling, you would have to flood everything, right? All the intermediate, flood them, flood them to the.\..  
to the agents, the elements context window. But with Pro SQL, you might actually have some sort of granular control, the way that, given the way that you design your operations, of course. And with code generation, you don't really have much to worry about this intermediate data.  
the context. And the other thing that I wanted to sort of stress on is that give this cross DB, cross DB capabilities. So when I mentioned this Python Sandmæl, one thing I didn't mention in the previous slides for that it is not just SQL.  
that I'm targeting or I'm trying to involve here. So we can also think how scientific packages like Pandas and NumPy and even charge generation libs can be useful, for example, matplotlib. So because if you think about it, we already have these things at disposal.  
So, it's more of like giving the agents the capability to use them in the most efficient manner, right? So, I think you get the idea from this quick compression as well, and also feel free to jump in at the moment and ask questions, of course. So, yeah, now I'm done boasting why.  
code generation wins, right? Now, essentially, the other question is now how do you get this thing into work? Now, in a perfect world, I would imagine that you can have an agent and you can dump all these schemas into the context and you should be able to.  
You know, like ask questions right away, but the, like I mentioned, the AM models have the limiting factors too, like with anything they have a limited context window, so there's only a certain number of schemas that you can, you know, like dump into the context without having it hallucinate, so that's where we have to think about how do we.\..  
like, you know, like make the agent or the model understand what sort of schemas that we have. So if I go into the next section, yes, now in the agent that I've been working on, so I have a main 2 components I would say. So first part is this introspection pipeline.  
And I'll get to the next part later. So what I mean by the introspection pipeline is that, so in this agent, when you connect a database, this agent, the first thing it does is it of course connects and it goes through this pipeline. So it starts with the connect and inspect. So it uses EF go under the hood.  
because I'm using a it has a binary in the backend. So it does a quick introspection and like figures out all the tables and the columns and foreign keys and whatnot. And in the next step in the workflow, it goes for this schema generation. So it essentially converts this.  
the understood schema into Python files. So when I say Python files, these are more of like ORM classes, which I'll show in a while. And in the third step, that's where it makes use of an agent. So until this point from pipeline step one to pipeline step 2, it's more of like static.  
static code. But at step 2, yeah, it makes use of an agent. So now this agent, it goes through each and every scheme that it has, and it tries to annotate them. So when I say annotate, now for each and every field, it tries to generate a  
description that makes sense at the same time. Now, if you can't relate now, not in every case that you would really have foreign key between tables. So in certain cases, you might avoid having a foreign key, even though that you would be merging them and joining them.  
Now, in the second of a step that you would have figured out the explicit foreign keys, but you wouldn't really know implicit relationships unless you are someone that who has really worked with that database. So now, with the use of agent, we also try.  
to find this implicit hidden relationships as well. So now in this annotate relationships step, we also pass sample data. So for each table or each schema, so we pass there, you know, existing fields and, you know, like the explicit relationships.  
as well as the sample data so that the introspection agent have a better idea on how these schemas fit together. So at the end, so it generates again the Python files, but this time with more annotations and as you can see here.  
So this is the final output of this scheme, I would say. So when the agent wants to understand something about this schema, so it has this header portion. So in the header portion, okay, we explain what this schema does. At the same time, on top of  
the basic information. We also like give a suggested join and if there are implicit relationships, we sort of depict that as a linear. And at the footer section of this Python file, the agent can see, okay, what is essentially the ORM class here.  
So, this ORM class is what the this handbooks also ends up importing, ultimately.  
And yes, so the next component that I mentioned is this the query agent. Now, in the query agent, this you can imagine more of like a very, you know, a conversational agent with an agentic loop. So, it has a few tools. So, first one is the schemas, as you would expect.  
So when you say list schema, so it just picks up the tables. And when you say read schema, it just picks up the Python file on demand and then say execute code. So this is where the agent get the chance to write the code and pass it to the execute code tool and get the result back.  
And then at the end, the assist ask you a question, ask you a questioning tool as well. So during this loop, if the agent feeds like asking a very specific question from the user, it can use this tool as well. So this you can imagine more of like similar to how elicitation works with the in MCB works.  
The model context protocol works.  
Now, being a quick comparison with RunByte, I'm assuming most of the audience might be familiar with RunByte, so mapping these philosophies, so mapping this idea into RunByte. Now, in RunByte, the domain was more of like what we are trying to solve, was more of like MCP tool orchestration.  
And the main problem there was that the total, you know, the tool definition, the bloat that can occur at the same time, the intermediate tool results being bloat in the context. But in this case, I don't mind the name Tessera. It's the name that I'm calling the agent. I'll get to that later.  
So the domain here is, of course, like I mentioned, it's database or data query, right? And the problem that we're trying to solve is this schema size, and of course, having the raw coding capabilities, in this case, which is similar to what we had to run by Tassel. And the primary,  
The achievement here in this case is that the ability to convert the natural language model, the mass code, and getting, you know, like derived data out of them, and the grounding artifact now in RunByte, if you can remember, it was.  
Basically, TypeScript is the case being generated using MCP tools or from MCP tools, but in this case you can map them as Python schema files which will fetch from the DB. And moving on, yeah, you can imagine this Tessera agent is essentially  
Run byte, but applied at the the data layer.  
Now to show a quick demo, as you can see, I have the Tessera opened. And this is basically an agent, I would like to call it. And to give you a bit of a walk through the UI, so over here at the top, you get to connect.  
With multiple databases, so when I say add, so I can you mention, like, specify what is the database name and the underlying dialect, and as well as the, you know, the host and the typical stuff, and of course, username and password, and currently I have connected to two databases, so this is a.\..  
test database that I built surrounding the e-commerce domain, right? And then, of course, I have an open DB, which I brought down from Kaggle, of course. And so this one is in SQL Server dialect, and this one is in MySQL. And in the left-hand side, you can see sessions. So sessions, you can imagine  
Team to be more of like, of course, different chats that you could be having. So, here you get your conversation or interface. Now, if I open a new session, so I get to choose which database that I want to target. Of course, you can target multiple databases as well, but for this chat.  
session, I'll just go with the e-commerce database. So here, and to give, yeah, I'll just say a quick hello and see how it responds.  
Now, given it, say, of course, say e-commerce database, I'm pretty sure I'm going to have something like a customer entity, right? So if I ask something as simple as, let's say, who is my biggest customer?  
So as you can see, it has to use this list schemas tool and it has read the two schemas explicitly.  
And of course, at the end, the execute code as well. So yeah, from the data, it has figured out the biggest custom is Bob Fletcher, and also it spits out this result. Now this result, I can click on here, and this is just open in the right hand side as a full result. And he also get the chance to download this as a CSV.  
in many places. And if I closely observe the code that it has used, so as I showed earlier, so it has imported the schemas which were generated, and then it has written the code to execute this particular ORM like dialect imperative code.  
And at the end, of course, it's a pretty straightforward query, I would say, with the join and group by and whatnot. And if I were to show how these schemas look like in the runtime, so here I have given this browse schema section. So this is essentially a schema browser.  
So, here I could choose, okay, which DB I want to browse. Now, if I take the Uber DB, I'll just go back to the e-commerce one. Now, if I say customers, so this is essentially the annotated schema that the agent can see. So,  
If you can have a look, so this is the implicit relationship that it has figured out. Now this implicit relationship would have been difficult to figure out unless we really expose this to the agent, right? So yeah, so this is the one good gain that we get out of it. And also this also gives the hint.  
So, it comes to enjoy, like, how it can exactly join. So, if I also go with this oldest one, then.\..  
So it also have a similar setup here with implicit relationships and suggested joins and whatnot.  
And now, if I go further and ask her.  
What are they?  
Tables I have.  
And it's quick respond as well. And I think I was initially experiment with GPT-41 and 4.0, and I switched to 5.4 mini somewhat recently. Now, probably I can ask something as more abstract as let's plan a marketing campaign.  
This might be a hit or miss, but let's find out.  
Okay.  
And also at the bottom, you can see the context being a context window current utilization. So since it's GPT 5.4 mini, we get the context window up to 400,000 tokens.  
So now we test run multiple scripts, right? And then it has figured out the bunch of users that we can target.  
If I say, let's go with the.\..  
Okay, then, like, you don't really have any one-time bias.  
Yeah, okay, just keep on conversing, of course. So I hope you get the idea where you can, of course, like interact with your data, like, you know, without really having to have any, you know, like any sort of boilerplate around it. So it's basically the agent talking to the database the way I see it, right? So  
Probably I can also ask an insert query, right? For example, if I say, let's forget about it.  
Let's create a new product.  
So, of course, it can handle this, you know, insert code, it's just fine as well, so if I say.\..  
Provide suggestions.  
Base from the current products.  
Also, one more thing is that, as you can see, this data being fed back into the model, so there's a clear restriction in the sandbook, so the environment. So, if the row count is, let's say, is configurable, if it's above 50, then we make sure we don't really.\..  
pull or like put everything into the context window to just make sure like we truncate the number of rows which are being fit to the model and then we just just tell the model like there are more but of course like we don't make them like see into you because it's too impractical to flood the context window. So that is something that is taken.  
Care to fund the tool, then if he can see this.  
Yeah, the creation query. Yeah, I think it keeps on.  
Let's stick to the.  
Yeah, it just keeps on conversing like a, yeah, likewise. So that was my conversation with this e-commerce database, I would say. And if I want to also generate charts, now, since we have Python, you know, sandbooks, you of course have access to all these lips and whatnot.  
OK, let's depict the.  
Categories.  
Right there.  
Yeah, Poornima.

__  
Poornima Kahatapitiya   __29:52  
So you said like for straightforward, I mean the columns are properly named and all, this is okay. But let's say we have an existing database where we have something called an SU PC ID, which is essentially an order ID, but when we type here we put something like order ID.  
Do we have a place where we can give that business rule context saying order IDs map to something like a CUPC ID or something?

__  
Yousuf Mohammed   __30:21  
Yes, I think so. Essentially, the way I see it, the coding is only as strong as, like, to what extent it can understand it, right? So then it means the introspection has to be really good. And like you said, maybe they are, maybe even the agent probably.  
really doesn't know a business context that we have. So in that case, actually we wanted to keep this, make this annotations like user editable. So for example, now let's say if this addresses schema is editable. So then as the user, I can go here and then kind of mention.  
Okay, this is one other business context that I have, which of course, wasn't picked up at the introspection step. But that would be useful to have, but that's not something that is added yet. And on top of that, now, since of course, scales are popular, I was also like picturing maybe we should be able to plug specific schemas as well.  
To model around this domain specific context, but this currently, it's relying solely on the introspections capabilities, so introspection which sees all the tables and, like, you know, few of the sample data as well, but yes, so likewise, it will be useful to have skills and yeah, custom annotations as well.

__  
Poornima Kahatapitiya   __31:38  
Mm.  
Cool, so this in at this introspection stage, essentially what the agent first does is goes through probably SQL or DDL scheme and identify the tables and then the relationships, and does it give it out to us where we can edit maybe?  
How the relationships map, and if the relationships need to map, or.\..

__  
Yousuf Mohammed   __32:08  
Ohh.  
Yes, so it's more of like a, I can completely show how the, that thing also runs behind the scenes. So for example, if I say add a new server, so I'll let the same MySQL instance.  
probably the different name there. So if I say over DB2 now, soon as I add the connection, as you can see, it's pending. So it's pending, it's running the introspection behind the scenes. Now let's say at any point if your data schema changes, then you can also go with this free introspect. So it can't see.

__  
Poornima Kahatapitiya   __32:32  
Mm.  
Mm.  
Mm.  
Mhm.

__  
Yousuf Mohammed   __32:42  
the whole pipeline again. Now, in this schema generation and the annotation process, you don't really get to interact with that agent. But then, like I mentioned, now when you go to browse schema, now this is essentially the output that it gives. So some of it is statically.

__  
Poornima Kahatapitiya   __32:51  
Mhm.  
Mm-hmm.

__  
Yousuf Mohammed   __33:01  
generated using of course code rules, but this information, for example, this explanations and you know field level explanations and this implicit relationships. Now these were discovered by the agent. Now if these were editable, so like you said, we get the chance to like give further annotations.

__  
Poornima Kahatapitiya   __33:04  
Mhm.  
Mm-hmm.  
Mhm.

__  
Yousuf Mohammed   __33:21  
For example, here I can see, I mean, I'm the one who knows, okay, what are the indexes that I could be having, right? So I can also give more suggested joins here if I get a chance to edit it, but currently straight only in this UI. So it's a matter of making it, yes, right, possible as well.

__  
Poornima Kahatapitiya   __33:21  
Mm.  
Mm.  
Cool, cool, cool.  
Right, how does, like, if you don't mind this, how does the introspection happens? Like, does it go through like the like in a SQL database, the DDS came and identify this, or does it just do we give like the whole?

__  
Yousuf Mohammed   __33:49  
Ohh.

__  
Poornima Kahatapitiya   __33:54  
I mean, the raw database, yeah.

__  
Yousuf Mohammed   __33:55  
We actually, we actually give more of like an intermediate state, so we introspect the existing tables, right, using of course reflection, and we get them out and we turn them into markdown, a markdown format. So, essentially what happens is that if I go back to the.\..

__  
Poornima Kahatapitiya   __34:11  
Mm-hmm.

__  
Yousuf Mohammed   __34:15  
the schemas that we have. So for each and every schema that we have, we run a parallel agent, right? So it's actually done individually, but then addresses schema when this base schema runs. So when I say base schema, it is a schema without these annotations. So when that runs, still it sees the other.

__  
Poornima Kahatapitiya   __34:21  
Mhm.  
Hmm.

__  
Yousuf Mohammed   __34:35  
because when this addresses introspection is done, it also knows there are another table called customers, and these are the fields that customers have. And now if the agent sends us, the customers can be something that is relevant to the addresses, then that agent has a tool to get more information about that customer.

__  
Poornima Kahatapitiya   __34:41  
Mm.  
Mm.

__  
Yousuf Mohammed   __34:54  
customer table. So while that agent runs, now even that agent, even though they are running in parallel, they also can inspect other tables. So they get that capability. So then the addresses specific agent, if it wants to know, okay, whether the customers or orders.

__  
Poornima Kahatapitiya   __34:56  
Okay.  
Mmh.

__  
Yousuf Mohammed   __35:14  
might be relevant, then it gets to pull that information in. So when I say pull that information in, it gets to also pull some of the sample data set. So it has a bit of understanding on how this can be relevant. Because at the end of the day, now, there might be like certain things that you can't do.  
tail just from the column names itself, right? So that's where the sample data becomes useful. I mean, you can't send all the data in, of course, but at least say a configurable amount of number. I would say that will be like sufficient.

__  
Poornima Kahatapitiya   __35:36  
Yeah, exactly.  
Mm.  
Cool, cool, cool.  
Thanks.

__  
Yousuf Mohammed   __35:48  
Thanks for that question.

__  
Hasith Yaggahavita   __35:50  
Yousuf, just a follow up to what Poornima asked.  
This is fantastic, right? I'm blown away to see this service so good. When, if you go back to that schema, right, if we attach here, let's say on the right side, if we attach another agent.  
built-in agent where users are able to converse and suggest changes and for example given a domain-driven language set of terms so that it can actually improve the.\..  
Tagging process.  
Right, think about that, like should we attach a simple agent onto the onto the same window, or let's say on the right side?

__  
Yousuf Mohammed   __36:51  
That will be fantastic, I suppose.

__  
Hasith Yaggahavita   __36:53  
Yeah, cool.

__  
Yousuf Mohammed   __36:54  
I mean, yeah, at actually at the introspection phase, I wanted to make that like a conversation or two, just like this one, but then I feel now that will add just too much of it stuff into the V1, but then I think maybe in this UI it makes more sense, so initially it gets a chance to like go with its own assumption.  
But then we can always come back and revise our schemas. I think that will make it much more usable, I would say.

__  
Hasith Yaggahavita   __37:20  
Yeah.  
Yeah.  
Cool.

__  
Yousuf Mohammed   __37:25  
Yeah, we'll, of course, think about it. Thank you.  
And now, yeah, back to our conversation here or the session. Now it's asking that it can also do a bar chart out of this.  
Sure, let's do a bar chart. And also I have given this small button or the toggle here where I have get to like toggle between to what level that you can see this the tools information. So if I switch between let's say summary to detail. So if I can go  
If I go up, I can see what are the parameters, it list schemas, to list schemas, it passes, to list schemas, it has passes log filter, so it is the e-commerce database, and if you say read schema, then yeah, this is how it makes the tool call, and this is the response out of it.  
And yes, if I inspect the code again.  
Now, in this case, it has, of course, made use of, I would assume, at here, and it has managed to.  
Give me a shot out of the test.  
And as you can notice, even up to this instance, we barely have made any use of our context window.  
Actually, at the absolute minimum, in my opinion.  
And now if you go to play around with the over DB, right?  
I start new efficient as well.  
So if I ask something as simple as.\..  
What are the?  
Frequencies, I will just ask to.  
Tables you have access to.  
So if I say again, if I say, okay, figure out the locations.  
Eat more strips.  
Now, I'm guessing this is more of like a failure scenario, which I also wanted to see, but luckily we have. So as you can see, it would try to kind of rewrite the query if something goes wrong. And yeah, so then it also like ends up reporting what could have.  
In possibly the reason.  
So we can also like change the like direct it towards something.  
For example, if I say, show me the.\..  
Let me see.  
Specific table.  
Oh yeah, I think this is more of a different issue, I suppose.  
Text Kitty.  
Yeah, so back to the again, a customer specific question, but this time this was actually found in the trips TB or trips table, right? And also.  
What are the charts we can make out from this?  
the data stored in.  
The pricing is fast, to be honest, compared to ChatGPT 4.  
But this, and also like I said, we also get to connect to multiple DBs. So in that case, if I ask, what are the tables out there? So it should be able to, of course, list out from the board, the DBs, and it also knows which dialect it has under the hood.  
And if I say, let's create a new trip.  
So this is where it goes that elicitation mode. So now, okay, when I said, let's skip new trip, it has tried to go with that agentic loop, but now it knows, okay, like it needs additional details, right? So it also like specifically say that if I'm not sure about the columns that I need to mention, it's also.  
Find to give me that information, it seems. I'm not sure about the.\..  
Columns.  
You will have to guide me through.  
Yes, so it also knows, of course, which ones are really required and which ones are, of course, optional. So it knows of the test. And if you also go back to some of the stuff that I was sort of working on previously, I was mostly kind of playing around with this charts and whatnot.  
So this is one such shot, I think I just did yesterday.  
But this, I think, yeah, like we discussed, and also, like I mentioned, we had this free introspection.  
So, if I feel that the schemas and stuff have changed since my initial, you know, conversations, then yeah, we can go with that option. And I actually wanted to make that auto, for example, have like a, you know, a probe that checks if the schema is identical to what we have.  
Otherwise, it will just have to go and, like, start re-inspect by itself, right?  
I think that's all I wanted to show as far as the demo goes.  
And yes, too, and of course, we have seen what this pattern actually gives, right? It supports CrossDB queries, and of course, with the pandas, and the other thing now, in the typical terms, you don't, it's not really convenient when you want to, you know, like combine.  
You know, like aggregate and call multiple DBs, right? But since we have access to pandas in this case, you actually can like pull up, you know, queries from multiple DBs and then have pandas like aggregate them for you more of like an intermediate layer, right? And at the same time, you get the charting.  
The chart libraries and you.

__  
Hasith Yaggahavita   __45:19  
How do you do it? Yousuf, will Panda export the tables as CSV files?

__  
Yousuf Mohammed   __45:27  
Not really. So for example, if I say so in this session, now let's say let's query.  
Two tables or one table each.

__  
Hasith Yaggahavita   __45:38  
Mhm.

__  
Yousuf Mohammed   __45:44  
So, in this case, that also should happen inside the sandbox itself. So, for example, if I say just run 2 independent queries.  
and join by the user ID. So it might not really work because they don't really have any cross-living IDs. But I'm just trying to get the code out of it.  
But let's assume that it's more of like two different DBs from the same space, which might be sharing some sort of GUID, so correlation IDs, right? So I hope this one is it.  
Oh yeah, now in this case I think it has gone for the usual like normal like control flow code, but let's say it picks up from both the sessions. So when I say sessions, the e-commerce DB and the Uber DB, so it should be able to use pandas to work with the out.  
put the result, it has picked out from here. So for example, if I say, let's use Pandas instead for aggregation.

__  
Hasith Yaggahavita   __46:56  
Yeah.

__  
Yousuf Mohammed   __47:06  
I think typically it goes to pandas if you have like lots of rows.

__  
Hasith Yaggahavita   __47:11  
Yeah, yeah, yeah, probably it's providing it to the database, the results, so I can, and do usually pandas are very good at CSV operations.

__  
Yousuf Mohammed   __47:23  
It's something like this in this case, right?

__  
Poornima Kahatapitiya   __47:25  
Mm.

__  
Yousuf Mohammed   __47:26  
So now we are at test on with.

__  
Hasith Yaggahavita   __47:28  
Mm.

__  
Yousuf Mohammed   __47:29  
BUS.  
So, in that case, yeah, yeah, please go on.

__  
Poornima Kahatapitiya   __47:31  
So.  
These 2 different, let's say we are querying from 2 DBs and we want to aggregate. Are these running in two sandboxes or the same sandbox? Because then we have to have the sandbox.

__  
Yousuf Mohammed   __47:44  
It's all the same sandbox actually. Yes, whatever that you are seeing here, this is essentially what's being run in that sandbox as well. So the same sandbox, it has connections to what, so when you say new session here, right? So whatever the DB that you select, the connection that you.  
Tick here, so within that session lifetime, it has access to them, the sandbox has access to them, so it can access whatever the code writes.

__  
Poornima Kahatapitiya   __48:03  
Hmm.  
Ohh.  
Right, so something like a Pandas data frame, probably it's in memory that they can access when it's required, right? Something like that.

__  
Yousuf Mohammed   __48:12  
Segregation and.  
Yes, it is.  
Exactly.  
And also like there can be certain SQL queries where that you don't want to really, for example, you know, query on a column like status, because it can be a table that is so huge and might not really have index. So in that case, you can probably, you know, like.  
Postpone such filtering to the in-memory, so that you don't really burden the SQL server, but you get the, you know, probably the huge payload out of it, or huge number of transitions out of it, and you have your own server taking care of that post-processing or post-filtering step, so those stuff I think.

__  
Hasith Yaggahavita   __49:03  
Alright.

__  
Poornima Kahatapitiya   __49:03  
Mm.

__  
Yousuf Mohammed   __49:03  
Probably we can think of them as more of like domain driven, low skill, or the, you know, like custom annotated sort of information, I would say.

__  
Poornima Kahatapitiya   __49:12  
Got it, so at any.\..

__  
Hasith Yaggahavita   __49:13  
Here.  
No, I was saying there are, if you go back to that query, it has this read SQL, Panda, Panda read SQL function. You can, you could also do read CSV and then.  
I really read SQL usually put it into the memory. But if you say read CSV, then it will create a CSV and operate on the CSV, which probably will be better for data tables which are gigabytes large.

__  
Yousuf Mohammed   __49:39  
Mm.  
That is the next slide. Yes, Supun, go ahead.

__  
Hasith Yaggahavita   __49:55  
Ha.

__  
Poornima Kahatapitiya   __49:58  
So like, just wanted to understand at any point with where we communicate with the LLM, it's just a code generation that we expect out of the LLM, right? If it's like something like, let's say we want to create a report, do we get the code by it and create, I mean the Python code and create the report or at some point do we send data like.  
Draw data to an element, let the element.  
Yeah.

__  
Yousuf Mohammed   __50:39  
It might see data which were returned in the previous results. That's a possibility, as long as that's something that we have attached in the context window. But unless otherwise, the whole idea is to also try to make sure the model doesn't see, like, you know, bulk data.

__  
Poornima Kahatapitiya   __50:55  
Mm.

__  
Yousuf Mohammed   __50:58  
And that's exactly why I had made a, you know, really important sort of a decision here. So in all these sandbox results that you see, you also get to see a CSV output, right? So this is more of like a tabular data. So I have forced these sandbox to only written a tabular data. So it always has written dictionary.

__  
Poornima Kahatapitiya   __51:10  
Hmm.  
Mhm.

__  
Yousuf Mohammed   __51:19  
The main reason for that is, for example, let's say it can return strings, just plain strings, then I'll have to account or custom, it's a custom, you know, data types, so then I'll have to account for how I'm going to fill them, because when I'm returning, when I'm having this handbooks, all this written tabular data, I can I get the chance to see.

__  
Poornima Kahatapitiya   __51:23  
Mm.  
Mm.

__  
Yousuf Mohammed   __51:38  
how many number of rows it tests. So if it is less than 50, okay, I'm okay with the model seeing it. But if it is more than that, then I make sure the sandbox doesn't see it to make that filtering like predictable or deterministic. So that's the reason to make the sandbox written always this rows.  
Sort of tabular information as a dictionary, so even if I ask something, I think I think I probably asked that before.  
So even if I ask something as simple as who's the biggest or least pending customer, so even in that case, I'm always getting a tabular information. I mean, this could have been a custom, you know, class itself, right? But it doesn't go for that. It always makes sure it goes with a rows like.

__  
Poornima Kahatapitiya   __52:18  
Hmm.  
Mm.

__  
Yousuf Mohammed   __52:31  
Declaration here, so then I get the chance to filter it out if it is something the modal is not supposed to say.

__  
Poornima Kahatapitiya   __52:37  
Nice.

__  
Yousuf Mohammed   __52:40  
So yeah, we get the in sandbox filtering and the readability and of course, the replay bit factor. And previously, of course, if you want to make sure, I mean, you already do that, but let's say we always want to make sure model doesn't really see anything. Then what we can do is that we can cut off the 50 threshold down to zero. So we make sure that the model  
doesn't see any of the data that we have. And on top of this, this is more of like at the agent infrastructure level, I would say. And it's actually configured at the agent level. So this context window management, I have given three options to the back end.  
So when I say three options here, so like you saw here, so when I asked a question, and for example, if I ask a follow-up question based on this information, so the following chat remembers what it had before. So.  
to optimize it further without, like, you know, giving this full chat history to the agent. So it's actually configurable. So if you set that chat configuration or history configuration down to compact version, so in the compact version, the agent doesn't always get the two outputs.

__  
Hasith Yaggahavita   __53:45  
Dev.

__  
Yousuf Mohammed   __53:59  
So it might get like a summarized tool output saying, okay, in the last agent pick loop, we ran these sort of tool calls with these, you know, arguments, but it doesn't see the output. So that is actually more of like a measurement to kind of manage this context window better. So the demo I'm doing now is actually in the full context.  
full context window capability, so which means that the context window has all the previous tool call results. But if I reduce it down to compact, so then it won't really see the tool call results, but it only see the tool calls it had made at the high level. And then there's the other option, which is like more frugal, where you can.  
like cut off all these tool calls, so then it will only, the follow up chats will only see the previous user and the assistant messages. So it won't really know what were the previous tool call results were. So that's more of like something at the context window level.  
So going forward, yeah, so looking beyond SQL, looking further into what we can do further to make it even more. Yeah, so I'm also thinking we can kind of like allow users to bring in CSV files and like large JSON files and, you know, like Excel and whatnot.  
So in that case, it will be more of like, yes, the read CSV. So instead of saying read SQL, it could be more of like, you know, more of like a connector being the SQL aspect here. So it's more of like you also be drag and drop files here. And then you can likewise interact with this large data files.  
Because if you think about this large data files now, they are usually already like fetched out from an OLAP, an analytical database, and they are readily available. So I'm guessing such an agent should be interactable with that test. I actually built an agent that works with.  
The, you know, such use cases too, so I think it's a matter of combining both of them into the same space domain.  
And, yes, I would say that's about it for this session, and if you have any questions, feel free to shoot them up.

__  
Poornima Kahatapitiya   __56:20  
I have one leg.  
I mean, use case now, because I have some use cases, I think.

__  
Yousuf Mohammed   __56:27  
Not yet. It's behind the paywall, but no, I can actually make this available. So I think currently it's kind of, you know, like more towards the local environment. I don't think I have like proper Docker compose files, but I'll just try to, you know, like make this suitable so that anyone can really have access to it. I'll do it.

__  
Poornima Kahatapitiya   __56:40  
Hmm.  
Yeah, maybe at least we can sync up to understand the flow, so that.\..

__  
Yousuf Mohammed   __56:49  
Yousuf.  
Yeah, we can have a chat on that, Dev.

__  
Poornima Kahatapitiya   __56:52  
Amazing.  
Except.

__  
Hasith Yaggahavita   __56:55  
I have the same exact question because I can see we can immediately use it on one other use case. I'll try to get their permission with this is Barkley. I can ask because they we discussed about this sometime back and they said that they are ready to test.  
on their actual data if there's something serious available on this space, which we have now, I feel, a great job.

__  
Yousuf Mohammed   __57:26  
Thank you, thank you.

__  
Hasith Yaggahavita   __57:28  
And the Support Office is coming.  
in a week's time.  
We should see Yousuf if if we present this in a CRM on the CRM database.  
Like, doesn't need to be super office, but on a see sample CL them type of a database where.  
Like what you showed earlier, let's try a marketing campaign, right? That's a fantastic thing, right? And then it engages in a conversation and build a list of people and plan for it and then that will be a game changer.

__  
Yousuf Mohammed   __58:19  
Yes, looking forward to it. And also regarding the queries, I actually wanted to like, you know, that marketing campaign thing, right? So I think essentially as business people, right, like they will be more towards those like high level questions, right? Because they don't really, not gonna ask, okay, what are the columns that I have in my table because they don't really care.  
This, like, only we want to interact with the unlinked data, so actually we want to see, like, we can, if we can, like, really reach that extensive asset, which I think seems to perform fine.

__  
Hasith Yaggahavita   __58:50  
Yeah, if we can think of the such abstract business minded queries 203, and if you can assemble a demo, I'll get a slot for you to present to the supervis team.

__  
Yousuf Mohammed   __59:06  
Yep, thank you.

__  
Hasith Yaggahavita   __59:08  
Support.

__  
Yousuf Mohammed   __59:15  
Seems like we don't have any questions yet. Then I guess, Claudia, we can wind up.  
If.

__  
Claudia Dias   __59:23  
Yeah, I will stop the recording. I think Poornima has something to demo to say.

__  
Yousuf Mohammed   __59:31  
K.

__  
Poornima Kahatapitiya   __59:31  
Ohh yeah, let me show that.

__  
Claudia Dias __stopped transcription

---
