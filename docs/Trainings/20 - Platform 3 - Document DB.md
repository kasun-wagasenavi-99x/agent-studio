# 20 - Platform 3 - Document DB

> Consolidated training documentation generated from the `Trainings/20 - Platform 3 - Document DB` folder.

## Source Files

- Article - Platfrom 3 - Document DB.docx
- Training Content Used.pptx
- Transcript.docx

---

## Article - Platfrom 3 - Document DB

# Inside Agentri Platform 3: How DocumentDB Powers a Scalable Multi-Tenant AI Agent Platform
As AI agent platforms evolve, they require a data layer capable of handling dynamic data structures, supporting thousands of tenants, enabling real-time interactions, and scaling without sacrificing maintainability. Traditional relational databases often struggle to meet these requirements due to rigid schemas and complex migrations.

Within __Agentri Platform 3__, this challenge is addressed through __DocumentDB__—not as a standalone product, but as the platform's complete MongoDB-based document storage layer. DocumentDB serves as the backbone for storing everything from agent definitions and runtime data to conversations, logs, knowledge, and integrations.

This article explores how DocumentDB is architected, why MongoDB was selected, and the design principles that enable a scalable, resilient, and multi-tenant AI platform.

## What DocumentDB Means in Agentri Platform 3

In Agentri Platform 3, __DocumentDB refers to the entire MongoDB layer__ rather than a single collection or a cloud product.

The platform uses a __single MongoDB database containing approximately 20 collections__, each responsible for a different domain such as:

- Identity and tenancy
- Agent definitions
- Knowledge repositories
- Runtime documents
- Conversations and messaging
- Observability and logging
- Security and integrations

Data is stored as JSON/BSON documents, allowing each collection to evolve independently without requiring database migrations.

Rather than allowing application code to communicate directly with MongoDB, every request follows a layered architecture:

__Endpoint → Service → Repository → MongoDB__

This separation keeps database logic isolated while ensuring business rules remain independent of storage implementation.

# Why MongoDB Was the Right Choice
Agent platforms generate highly diverse data.

Agent instructions differ from conversation messages. Runtime documents differ from usage metrics. Logs have different structures from integrations. Attempting to normalize all of this into relational tables introduces unnecessary complexity.

MongoDB provides several advantages that align naturally with these requirements.

### Flexible Schema

Agent payloads constantly evolve as new capabilities are introduced.

Because MongoDB is schema-less, new fields can be introduced without expensive schema migrations or downtime.

This flexibility is particularly valuable when agents generate heterogeneous runtime content.

### Multi-Tenant Scalability

Agentri is built as a __multi-tenant SaaS platform__ where many organizations share the same infrastructure.

Instead of creating a separate database for every tenant, all tenants share one database.

Isolation is achieved through:

- Tenant identifiers on documents
- Tenant-aware queries
- Compound indexes beginning with tenant identifiers

This enables efficient scaling to thousands of tenants while maintaining strict data separation.

### Operational Efficiency

MongoDB also provides several operational capabilities that simplify platform management.

These include:

- Connection pooling
- Built-in TTL (Time-To-Live) indexes
- Change Streams for real-time messaging
- Horizontal scaling options
- Native support for document-oriented storage

Together these features reduce infrastructure complexity while improving performance.

# Configuration and Startup
The platform initializes DocumentDB during application startup.

Configuration values such as:

- Connection string
- Database name
- Connection pool size
- Retry settings
- Timeout values

are loaded from configuration files and can be overridden through environment variables.

A single __MongoDbClientService__ is then created as a singleton.

This client owns:

- The MongoDB driver
- Connection pooling
- Telemetry
- Collection access

Having one shared client prevents the application from opening unnecessary database connections while efficiently serving concurrent requests across multiple tenants.

## Startup Initialization

Before accepting traffic, the platform performs several initialization steps:

1. Read MongoDB configuration
2. Create the singleton MongoDB client
3. Register repositories and services
4. Synchronize indexes
5. Create missing collections
6. Seed default tenant and administrator data

Only after these steps complete does the application begin serving requests.

This guarantees every deployment starts from a consistent state.

# The Layered Architecture
One of the most important architectural principles is that __only the Repository layer understands MongoDB__.

Every request passes through four layers.

## Endpoint

Responsible for:

- Authentication
- Request validation
- DTO binding
- Routing

The endpoint never communicates directly with MongoDB.

## Service

The Service layer contains business logic.

Its responsibilities include:

- Validation
- Permission checks
- Tenant resolution
- Business rules

It determines *what* should happen, not *how* data is stored.

## Repository

The Repository layer is responsible for all database operations.

It:

- Builds MongoDB filters
- Executes CRUD operations
- Applies retry logic
- Maps BSON documents
- Retrieves collections

This is the only layer aware of MongoDB driver APIs.

## MongoDbClientService

Finally, repositories retrieve collections through the singleton MongoDbClientService.

The service manages:

- Database connections
- Connection pools
- MongoDB driver lifecycle
- Telemetry

This centralized approach keeps infrastructure concerns isolated from business logic.

# Writing Data: A Typical Request Flow
Consider an agent saving a runtime document.

The process follows a predictable sequence.

1. An agent sends an HTTP request.
2. The API authenticates the request.
3. The endpoint forwards the request to the Service layer.
4. The Service validates the request and applies tenant context.
5. The Repository builds the MongoDB query.
6. The Repository requests the appropriate collection.
7. MongoDB performs an upsert operation.
8. The response is returned to the client.

Because only the Repository communicates with MongoDB, every layer above remains database-agnostic and significantly easier to test.

# Multi-Tenant by Design
One of the defining characteristics of the platform is its multi-tenant architecture.

Instead of provisioning individual databases for every customer, all tenants share a common database.

Maintaining strict isolation therefore becomes essential.

Several architectural principles enforce this.

## Tenant Information on Every Document

Nearly every collection contains a tenant identifier.

This allows every query to be scoped to the correct organization.

## Tenant Context in the Service Layer

Tenant information is injected into the Service layer.

Repositories never trust incoming API requests to specify tenant information directly.

Instead, tenant context is resolved centrally before database queries are constructed.

## Compound Indexes

Every major query path begins with tenant identifiers.

For example:

tenant\_id \+ agent\_id \+ created\_at  

This keeps tenant-specific queries efficient even as the database grows.

## Role-Based Access

Beyond tenant isolation, agents themselves support:

- Owner access
- Read access
- Write access

This provides fine-grained authorization within each tenant.

## Logical Relationships

Unlike relational databases, MongoDB collections do not enforce foreign keys.

Instead, logical relationships between collections are maintained by application code.

This provides flexibility while keeping the document model lightweight.

# Collection Organization
The platform organizes approximately twenty collections into logical domains.

### Identity & Tenancy

Stores:

- Tenants
- Users
- Invitations
- OIDC configuration

### Agents & Workflows

Contains:

- Agents
- Activations
- Workflow definitions
- Knowledge

### Runtime Data

Holds operational information generated while agents execute.

This includes:

- Documents
- Secret Vault
- Processed events

### Messaging

Supports conversations through collections such as:

- Conversation threads
- Conversation messages
- Message feedback

### Observability

Captures operational insight using:

- Logs
- Activity history
- Usage metrics

### Security & Integrations

Contains:

- API keys
- Certificates
- External platform integrations

Although these collections are logically connected, their relationships are enforced in application logic rather than by database constraints.

# The Importance of the Documents Collection
Despite the name "DocumentDB," the __documents__ collection is only one part of the overall database.

It serves as the primary runtime data store for agents.

Each document may contain:

- Flexible JSON content
- Metadata
- Workflow identifiers
- Participant information
- Agent identifiers
- Tenant identifiers
- Expiration timestamps

Because runtime data varies significantly between workflows, storing it as flexible BSON documents allows the platform to evolve without changing database schemas.

# Indexing Strategy
Efficient querying is achieved through declarative index definitions.

Indexes are maintained in a YAML configuration file and synchronized automatically during application startup.

The platform uses several index types.

### Unique Indexes

Prevent duplicate business entities.

Examples include:

- Tenant identifiers
- Agent names within a tenant
- API keys

### Compound Indexes

Support high-performance queries involving multiple fields.

Most begin with tenant identifiers.

### TTL Indexes
Automatically remove temporary data such as:

- Logs
- Usage metrics
- Conversation messages

This keeps storage costs under control without scheduled cleanup jobs.

# Reliability and Operational Resilience
Several operational mechanisms improve reliability.

## Connection Pooling

Rather than opening a new database connection for every request, MongoDB maintains a configurable connection pool.

This reduces latency while supporting high concurrency.

## MongoRetryHelper

Database operations pass through a shared retry helper that handles transient failures using exponential backoff.

This improves resilience, particularly when running against Azure Cosmos DB's MongoDB API.

## OpenTelemetry

MongoDB command tracing can be enabled to improve observability and performance diagnostics.

## In-Memory Testing
Repositories can be tested independently using MongoDB-compatible in-memory databases, enabling fast integration testing without requiring production infrastructure.

# Real-Time Messaging
Most collections operate using standard request-response interactions.

Messaging is different.

The __conversation\_message__ collection leverages MongoDB Change Streams.

Whenever a message is inserted or updated:

conversation\_message  
        ↓  
Mongo Change Stream  
        ↓  
SignalR / Server-Sent Events  
        ↓  
Connected Clients  

This allows users to receive conversation updates in real time without polling the database.

Processed events prevent duplicate delivery, while TTL indexes automatically remove short-lived heartbeat messages.

# Key Takeaways
DocumentDB is much more than a document storage mechanism. It forms the data foundation of Agentri Platform 3, providing a flexible, resilient, and scalable persistence layer for AI agents.

Several architectural principles make this possible:

- A single MongoDB database supporting approximately twenty specialized collections.
- A clean layered architecture where only repositories interact with MongoDB.
- Multi-tenant isolation enforced through tenant-aware services and compound indexes.
- Declarative index management with automatic synchronization during startup.
- Flexible JSON/BSON storage that accommodates evolving AI workloads.
- Automatic lifecycle management through TTL indexes.
- Resilience through connection pooling, retry mechanisms, and centralized client management.
- Real-time messaging powered by MongoDB Change Streams.

Together, these design decisions allow Agentri Platform 3 to support diverse AI workloads while remaining maintainable, scalable, and ready for future growth.

---

## Training Content Used

### Slide 1

{ }

PLATFORM3

Document DB

### Slide 2

Agentri Platform 3  ·  DocumentDB

Introduction

2 / 38

DEFINITION

What "

DocumentDB

" Means in 

Agentri

 Platform

DocumentDB

 = MongoDB used as the central document-oriented database for the whole platform

Not Azure Cosmos DB "

DocumentDB

" as a product name — we use the MongoDB API (Atlas or Cosmos DB Mongo mode)

Not only the documents collection — that is one collection among many

Data is stored as JSON/BSON documents across ~20 collections in a single database

Application code accesses MongoDB through a layered .NET architecture 

     (Endpoint 

→ Service → Repository)

### Slide 3

Agentri Platform 3  ·  DocumentDB

Introduction

3 / 38

RATIONALE

Why MongoDB

Requirement

How MongoDB helps

Flexible agent data

Schema-less documents (content, metadata, nested objects)

Multi-tenant SaaS

Tenant-scoped fields + compound indexes on every hot path

Heterogeneous entities

Agents, messages, logs, metrics — each as its own collection

Horizontal scale

Sharding-ready, Atlas/Cosmos deployment options

TTL & retention

Built-in expiry indexes for logs, messages, metrics

Real-time messaging

Change streams on 

conversation_message

One database, many collections — shared infrastructure, consistent patterns.

### Slide 4

Agentri Platform 3  ·  DocumentDB

Configuration & Startup

4 / 38

CONFIGURATION

Configuration & Connection

Configuration keys (MongoDB section in appsettings / env vars):

Setting

Purpose

MongoDB:ConnectionString

Connection URI (MongoDB__

ConnectionString

 env override)

MongoDB:DatabaseName

Target database name

MaxConnectionPoolSize

 / 

MinConnectionPoolSize

Connection pooling (default max 100)

ConnectTimeout

, 

SocketTimeout

, 

ServerSelectionTimeout

Resilience (default 60s)

RetryWrites

, 

RetryReads

Driver-level retry (important for Cosmos DB)

Client: 

MongoDbClientService

 — singleton, implements 

IMongoDbClientService

Backend options: 

MongoDB Atlas  ·  self-hosted MongoDB  ·  Azure Cosmos DB (Mongo API)

### Slide 5

Agentri Platform 3  ·  DocumentDB

Configuration & Startup

5 / 38

STARTUP

Startup & Initialization

Read MongoDB config

    → Create MongoDbClientService (singleton)

    → Register repositories & services (DI)

    → MongoIndexSynchronizer.EnsureIndexesAsync()   ← mongodb-indexes.yaml

    → SeedData.SeedDefaultDataAsync()               ← bootstrap tenants/users

    → Application ready

Index sync (MongoIndexSynchronizer):

Reads mongodb-indexes.yaml at startup

Creates missing collections and indexes

Handles Cosmos DB restrictions (skips unsupported index drops)

TTL indexes applied automatically

### Slide 6

Agentri Platform 3  ·  DocumentDB

Architecture

6 / 38

ARCHITECTURE

High-Level Architecture

Agent API

cert auth

Web API

JWT / tenant

User API

messaging

Admin API

admin

Service Layer

business rules · tenant checks · permissions

Repository Layer

MongoDB CRUD · filters · MongoRetryHelper

MongoDbClientService

singleton MongoDB driver client

MongoDB Database  ·  ~20 collections

### Slide 7

Agentri Platform 3  ·  DocumentDB

Architecture

7 / 38

DIAGRAM

How DocumentDB Is Called — Request Flow

HTTP

Client

browser / agent

API

Endpoint

DocumentEndpoints

Service

DocumentService

Repository

DocumentRepository

Mongo

Client

MongoDbClientService

Collection

documents

Stage

Responsibility

Crosses to next via

API Endpoint

Auth, DTO mapping, routing

Calls a Service method

Service

Validation, tenant context, permission checks

Calls a Repository method

Repository

Builds filters, MongoRetryHelper, BSON mapping

Resolves an IMongoCollection<T>

MongoDbClientService

Singleton driver client, pool, telemetry

GetCollection<T>(name) on database

Collection

Stores BSON documents, applies indexes & TTL

Returns documents to repository

### Slide 8

Agentri Platform 3  ·  DocumentDB

Architecture

8 / 38

SEQUENCE

Example: Saving a Document (write path)

Agent

DocumentEndpoints

DocumentService

DocumentRepository

MongoDbClient

documents

POST /api/agent/documents

SaveAsync(dto, ctx)

validate + tenant scope

UpsertAsync(doc)

GetCollection<Document>("documents")

ReplaceOne(filter, doc, upsert=true)

WriteResult

Document

Result

200 OK

### Slide 9

Agentri Platform 3  ·  DocumentDB

Architecture

9 / 38

PATTERN

Layered Design Pattern

Every MongoDB feature follows the same pattern:

Layer

Responsibility

Examples

Endpoint

HTTP route, DTO mapping, auth

DocumentEndpoints, MessagingEndpoints

Service

Validation, tenant context, permissions

DocumentService, KnowledgeService

Repository

MongoDB queries, indexes, retry

DocumentRepository, ConversationRepository

Model

BSON field mapping ([BsonElement])

Document, Agent, ConversationMessage

Benefits

Testable  ·  DB-agnostic at service level  ·  Consistent error handling  ·  Shared MongoRetryHelper

### Slide 10

Agentri Platform 3  ·  DocumentDB

Architecture

10 / 38

APIS

APIs & MongoDB Usage

API

Auth

Primary collections

Agent API

Certificate

documents, knowledge, logs, flow_definitions, certificates

Web API

JWT + tenant

agents, documents, knowledge, conversation_*, logs

User API

Token / cert

conversation_message, conversation_thread

Admin API

Admin policy

usage_metrics, documents (data API), knowledge, activations

Apps API

Webhook / key

app_integrations, api_keys

Shared infrastructure: all APIs use the same MongoDbClientService and index synchronizer.

### Slide 11

Agentri Platform 3  ·  DocumentDB

Multi-Tenant Design

11 / 38

CONTEXT

Multi-Tenant Platform Context

Agentri is a multi-tenant AI agent platform:

Many tenants (organizations) share one MongoDB database

Each tenant has agents, activations, users, and data

Agents run workflows, store knowledge, produce documents, and exchange messages

Admins need cross-tenant visibility; regular users are tenant-scoped

DocumentDB must guarantee:

no cross-tenant data leakage  ·  efficient per-tenant queries  ·  clear ownership boundaries

### Slide 12

Agentri Platform 3  ·  DocumentDB

Multi-Tenant Design

12 / 38

PRINCIPLES

Multi-Tenant Design Principles

1

Tenant field on every collection

tenant_id or tenant on virtually all documents

2

Service-layer enforcement

ITenantContext injected; every query filtered by tenant

3

Compound indexes lead with tenant_id

e.g. tenant_id + agent_id + created_at

4

Agent-level RBAC

read_access / write_access / owner_access on agents

5

Admin APIs

explicit tenantId in URL path; separate auth policy

6

No DB-level FK constraints

isolation enforced in application code

7

Log sanitization

LogSanitizer on user-controlled values in logs

Result: one shared database, logically partitioned by tenant at query time.

### Slide 13

Agentri Platform 3  ·  DocumentDB

Operations & Indexes

13 / 38

OPERATIONS

Resilience & Operations

Mechanism

Purpose

MongoRetryHelper

Exponential backoff; Cosmos throttling (429), write conflicts

Connection pooling

Configurable max/min pool, idle timeout

OpenTelemetry

Optional MongoDB command tracing

TTL indexes

Auto-expire logs (15d), metrics (90d), messages (expires_at)

YAML index sync

Declarative, version-controlled index definitions

Mongo2Go tests

In-memory MongoDB for integration tests

### Slide 14

Agentri Platform 3  ·  DocumentDB

Operations & Indexes

14 / 38

INDEXES

Index Management Overview

Source: 

mongodb-indexes.yaml

  (schema: 

mongodb-indexes.schema.json

)

Index type

Purpose

Example

Unique

Business key / prevent duplicates

agents: name + tenant

Compound

Multi-field query patterns

documents: tenant_id + agent_id + type

Sparse

Optional fields only

documents: expires_at TTL

TTL

Automatic document expiry

logs: created_at (15d)

Background

Non-blocking index builds

Most production indexes

Rule:

Every query path should have a supporting compound index starting with 

tenant_id

.

### Slide 15

Agentri Platform 3  ·  DocumentDB

Operations & Indexes

15 / 38

DIAGRAM

Collections by Domain

Identity & Tenancy

tenants

users

user_invitations

tenant_oidc_config

Agents & Workflows

agents

activations

flow_definitions

knowledge

Runtime Data

documents

secret_vault

secret_vault_values

processed_events

Messaging

conversation_thread

conversation_message

message_feedback

Observability

logs

activity_history

usage_metrics

Security & Integrations

api_keys

certificates

app_integrations

### Slide 16

Agentri Platform 3  ·  DocumentDB

Operations & Indexes

16 / 38

DIAGRAM

Entity Relationships (logical, not enforced)

tenants

agents

users

documents

knowledge

activations

logs

conversation_*

usage_metrics

api_keys

app_integrations

conversation_thread  →  conversation_message  →  message_feedback

secret_vault  ↔  secret_vault_values  (1:1, shared _id)

### Slide 17

Agentri Platform 3  ·  DocumentDB

Operations & Indexes

17 / 38

SUMMARY

Indexes Summary (All Collections)

Collection

Unique indexes

Key search indexes

TTL

tenants

tenant_id

domain, created_by

—

users

user_id

email, tenant_roles.tenant

—

user_invitations

token

tenant_id, email+status

—

agents

name+tenant

tenant, access lists

—

activations

tenant+name+agent

tenant, agent+tenant

—

flow_definitions

—

agent, hash+workflow_type+tenant

—

knowledge

name+version+agent+tenant+...

name+agent+tenant

—

documents

—

tenant+agent+type, tenant+type+key

expires_at

conversation_thread

tenant+workflow+participant

tenant+status, tenant+agent

—

conversation_message

—

tenant+thread+created, request+direction

expires_at

message_feedback

tenant+message_id

—

—

logs

—

tenant+agent+created, workflow+level

created_at 15d

activity_history

—

(no YAML indexes)

started_time

 90d

usage_metrics

—

tenant+category+type+date, admin stats

created_at 90d

api_keys

tenant+name

hashed_key, tenant_id

—

certificates

Thumbprint

TenantId, ExpiresAt

—

secret_vault

—

(lookup by key + tenant in app)

—

secret_vault_values

_id implicit

—

—

app_integrations

tenant+agent+activation+name

tenant+platform, workflow_id

—

processed_events

document_id

—

—

### Slide 18

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

18 / 38

COLLECTION

tenants

Top-level tenant (organization) registry

PK (Primary Key)

_id (ObjectId)

UK (Unique Key)

tenant_id

IDX (Index)

domain, created_by

Fields

name, domain, description, logo, theme, timezone, enabled, agents[], permissions[], created_at, created_by, updated_at

LFK (Logical Foreign Key)

None — root entity; referenced by all tenant-scoped collections

### Slide 19

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

19 / 38

COLLECTION

users

User accounts, tenant roles, sys-admin flag

PK (Primary Key)

_id

UK (Unique Key)

user_id

IDX (Index)

email, is_sys_admin, tenant_roles.tenant + tenant_roles.is_approved

Fields

user_id, email, name, tenant_roles[] (tenant, roles[], is_approved), is_sys_admin, is_locked_out, lockout fields, created_at, updated_at

LFK (Logical Foreign Key)

tenant_roles[].tenant → tenants.tenant_id

### Slide 20

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

20 / 38

COLLECTION

user_invitations

Pending user invitations to a tenant

PK (Primary Key)

_id

UK (Unique Key)

token

IDX (Index)

tenant_id, email + status

Fields

email, tenant_id, roles[], token, status (Pending/Accepted/Expired), expires_at, created_at

LFK (Logical Foreign Key)

tenant_id → tenants.tenant_id

### Slide 21

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

21 / 38

COLLECTION

agents

Agent definitions, permissions, metadata

PK (Primary Key)

_id

UK (Unique Key)

name + tenant

IDX (Index)

tenant, tenant + created_at, owner_access, read_access, write_access

Fields

name, tenant, created_by, created_at, owner_access[], read_access[], write_access[], system_scoped, onboarding_json, description, summary, version, author, category, sample_prompts[], flows[]

LFK (Logical Foreign Key)

tenant → tenants.tenant_id

### Slide 22

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

22 / 38

COLLECTION

activations

Named activation instances of an agent (deployed configurations)

PK (Primary Key)

_id

UK (Unique Key)

tenant_id + name + agent_name (sparse)

IDX (Index)

tenant_id, agent_name + tenant_id, created_at, tenant + created_at

Fields

name, agent_name, tenant_id, description, participant_id, workflow_configuration (workflows[] with workflow_type, inputs[]), workflow_ids[], active, activated_at, deactivated_at, created_at, created_by

LFK (Logical Foreign Key)

tenant_id → tenant;  agent_name → agents.name

### Slide 23

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

23 / 38

COLLECTION

flow_definitions

Workflow source code, activities, parameters

PK (Primary Key)

_id

UK (Unique Key)

—

IDX (Index)

agent, hash + workflow_type, tenant + system_scoped, workflow_type + tenant + system_scoped, created_at, updated_at

Fields

workflow_type, agent, name, hash, source, markdown, activities[], parameters[], tenant, system_scoped, activable, summary, onboarding_json, created_at, updated_at, created_by

LFK (Logical Foreign Key)

agent → agent name;  tenant → tenant

### Slide 24

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

24 / 38

COLLECTION

knowledge

Agent instructions, prompts, reference content (versioned)

PK (Primary Key)

_id

UK (Unique Key)

name + version + agent + tenant_id + activation_name + system_scoped (sparse)

IDX (Index)

name + agent + tenant_id, agent + tenant_id, activation_name (sparse), version

Fields

name, content, type, version, agent, tenant_id, system_scoped, activation_name, description, visible, created_at, created_by

LFK (Logical Foreign Key)

agent → agent name;  tenant_id → tenant;  activation_name → activation

Latest version resolved via 3-step fallback (system → tenant → activation).

### Slide 25

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

25 / 38

COLLECTION

documents

Agent runtime / operational data (flexible JSON store)

PK (Primary Key)

_id

UK (Unique Key)

— (upsert by tenant + type + key is app logic)

IDX (Index)

tenant_id + agent_id + type + created_at, tenant_id + agent_id + type, tenant_id + type + key

TTL

expires_at (sparse)

Fields

key, content (BsonValue), metadata, agent_id, tenant_id, workflow_id, participant_id, activation_name, type, content_type, created_at, updated_at, expires_at, created_by, updated_by

LFK (Logical Foreign Key)

tenant_id, agent_id, workflow_id, participant_id, activation_name

APIs:  Agent API /api/agent/documents  ·  Web API /api/client/documents  ·  Admin /data

### Slide 26

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

26 / 38

COLLECTION

conversation_thread

Conversation session between agent and participant

PK (Primary Key)

_id

UK (Unique Key)

tenant_id + workflow_id + participant_id

IDX (Index)

tenant_id + status, updated_at, tenant_id + agent

Fields

tenant_id, workflow_id, workflow_type, agent, participant_id, status (Active/Archived), created_at, updated_at, created_by

LFK (Logical Foreign Key)

tenant_id, workflow_id, agent → agent name;  referenced by conversation_message.thread_id

### Slide 27

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

27 / 38

COLLECTION

conversation_message

Individual messages within a conversation thread

PK (Primary Key)

_id

UK (Unique Key)

—

IDX (Index)

tenant + workflow + participant + created, tenant + thread + created, tenant + thread + message_type + created, tenant + request_id + direction, tenant + status, message_type

TTL

expires_at  (heartbeat 1h, others 180d)

Fields

thread_id, request_id, tenant_id, participant_id, workflow_id, workflow_type, direction, message_type, text, data, status, scope, hint, task_id, origin, expires_at, created_at, updated_at, created_by

LFK (Logical Foreign Key)

thread_id → conversation_thread._id;  drives change stream → SignalR/SSE

### Slide 28

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

28 / 38

COLLECTION

message_feedback

User star ratings and comments on agent messages

PK (Primary Key)

_id

UK (Unique Key)

tenant_id + message_id  (one feedback per message per tenant)

IDX (Index)

— (unique index covers lookups)

Fields

message_id, thread_id, tenant_id, agent_name, workflow_id, workflow_type, participant_id, star_rating, reason_category, comment, submitted_by, submitted_at, created_at

LFK (Logical Foreign Key)

message_id → conversation_message._id;  thread_id → thread

### Slide 29

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

29 / 38

COLLECTION

logs

Agent and workflow log entries

PK (Primary Key)

_id

UK (Unique Key)

—

IDX (Index)

level + tenant + created + workflow_type, tenant + agent + created, tenant + workflow + level, tenant + activation + created, workflow_run_id

TTL

created_at  (15 days)

Fields

tenant_id, level, message, exception, agent, activation, workflow_id, workflow_run_id, workflow_type, participant_id, properties, created_at, updated_at

LFK (Logical Foreign Key)

tenant_id, agent, workflow_id, participant_id

### Slide 30

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

30 / 38

COLLECTION

activity_history

Temporal workflow activity execution records

PK (Primary Key)

_id

UK (Unique Key)

—

IDX (Index)

Not in current YAML  (queries on workflow_id, activity_id)

TTL

started_time  (90 days — documented, verify YAML)

Fields

activity_id, activity_name, started_time, ended_time, inputs, result, workflow_id, workflow_run_id, workflow_type, task_queue, agent_tool_names[], instruction_ids[], attempt, workflow_namespace

LFK (Logical Foreign Key)

workflow_id, workflow_run_id, instruction_ids[] → knowledge

### Slide 31

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

31 / 38

COLLECTION

usage_metrics

Flattened usage/billing metrics (one document per metric)

PK (Primary Key)

_id

UK (Unique Key)

—

IDX (Index)

tenant + created, tenant + category + type + created, tenant + agent + created, admin stats/timeseries indexes

TTL

created_at  (90 days)

Fields

tenant_id, participant_id, agent_name, activation_name, workflow_id, workflow_type, request_id, model, category, type, value, unit, metadata, created_at

LFK (Logical Foreign Key)

tenant_id, agent_name, activation_name, workflow_id

### Slide 32

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

32 / 38

COLLECTION

api_keys

Hashed API keys for agent/webhook authentication

PK (Primary Key)

_id

UK (Unique Key)

tenant_id + name

IDX (Index)

tenant_id, hashed_key (auth lookup)

Fields

tenant_id, name, hashed_key, agent_name, activation_name, type, workflow_name, participant_id, timeout_in_seconds, webhook_name, created_at, created_by, revoked_at, last_rotated_at

LFK (Logical Foreign Key)

tenant_id, agent_name, activation_name

### Slide 33

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

33 / 38

COLLECTION

certificates

X.509 certificates for Agent API authentication

PK (Primary Key)

_id

UK (Unique Key)

Thumbprint  (PascalCase — no BsonElement mapping)

IDX (Index)

TenantId, ExpiresAt, TenantId + IssuedTo

Fields

Thumbprint, SubjectName, TenantId, IssuedTo, IssuedAt, ExpiresAt, IsRevoked, RevocationReason, RevokedAt, CreatedAt, UpdatedAt

LFK (Logical Foreign Key)

TenantId → tenant;  IssuedTo → user

### Slide 34

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

34 / 38

COLLECTIONS

secret_vault  &  secret_vault_values

Encrypted secrets for agents (credentials, tokens)

secret_vault (metadata)

PK

_id

UK

key uniqueness per tenant (app-enforced)

IDX

None in YAML

Fields

key, tenant_id, agent_id, user_id, activation_name, additional_data, encrypted_value (legacy), audit fields

LFK

tenant_id, agent_id, activation_name

secret_vault_values (encrypted payload)

PK

_id  (same as secret_vault._id)

UK

_id implicit

Fields

ciphertext, created_at, updated_at

LFK

_id → secret_vault._id  (1:1)

### Slide 35

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

35 / 38

COLLECTION

app_integrations

External platform integrations (Slack, Teams, webhooks)

PK

_id

UK

tenant_id + agent_name + activation_name + name

IDX

tenant_id, tenant_id + platform_id, tenant_id + agent + activation, workflow_id

Fields

tenant_id, platform_id, name, description, agent_name, activation_name, workflow_id, configuration, secrets_encrypted, mapping_config, is_enabled, audit fields

LFK

tenant_id, agent_name, activation_name, workflow_id

### Slide 36

Agentri Platform 3  ·  DocumentDB

Per-Collection Deep Dive

36 / 38

SUPPORTING

Supporting Collections

processed_events

Purpose: 

Deduplicate MongoDB change-stream events

PK: 

_id

  ·  UK: 

document_id  (YAML: collection processed_event)

Fields: 

DocumentId, ProcessedAt

LFK: 

References change-stream resume token

tenant_oidc_config

Purpose: 

Per-tenant OIDC/SSO configuration (encrypted)

PK: 

_id

  ·  Fields: 

tenant_id, encrypted_payload, audit fields

LFK: 

tenant_id → tenant

### Slide 37

Agentri Platform 3  ·  DocumentDB

Background Processing

37 / 38

REAL-TIME

Background Processing & Real-Time

MongoDB change streams (not on all collections — conversation_message only):

conversation_message  (insert/update)

    → MongoChangeStreamService

        → SignalR  (ChatHub, TenantChatHub)

        → SSE  (Web API + User API)

        → MessageEventPublisher

Processed events collection prevents duplicate delivery

TTL on expires_at keeps heartbeat messages short-lived (1h)

DocumentDB is reactive for messaging, not for general CRUD collections.

### Slide 38

Agentri Platform 3  ·  DocumentDB

Summary

38 / 38

WRAP-UP

Summary & Key Takeaways

01

DocumentDB = entire MongoDB — ~20 collections, one database, shared client

02

Layered architecture — Endpoint → Service → Repository → MongoDB

03

Multi-tenant by design — tenant_id on every query; compound indexes

04

Declarative indexes — mongodb-indexes.yaml synced at startup

05

TTL for retention — logs, metrics, messages auto-expire

06

No SQL foreign keys — logical references enforced in code

07

Resilient — MongoRetryHelper, Cosmos compatibility, pooling

08

Four APIs — Agent, Web, User, Admin — same DocumentDB layer

09

Collections span identity, agents, knowledge, runtime, messaging, ops

10

documents is one collection — flexible agent data store among peers

### Slide 39

{ }

DISCUSSION

Q & A

### Slide 40

{ }

WRAPPING UP

Thank You

---

## Transcript

__Agentri Training (Physical session)-20260703\_093453-Meeting Recording__

July 3, 2026, 4:04AM

31m 35s

__  
Claudia Dias __started transcription

__  
Lahiru Fernando   __0:10  
Yeah, good morning everyone. So, today in this session, I will cover the current implementation of DocumentDB in the platform. So, basically, this will cover how the DocumentDB concept is used in the exchange.  
AI server and which can which can we can access uses the using the agent platform.  
So before going in deep, let me clarify what we mean by DocumentDB here. It uses MongoDB as the central document-oriented database for the entire platform. And the entire MongoDB is stored with all around 20 collections.  
that all behind one client and one database name. So it emphasizes the layered architecture where nothing talks to Mongo directly except the repository layer.  
So, the data is stored as the JSON-like documents all over the collections in a single database, and the application is accessing the database using the layered architecture, which I will cover in the latter part of my session.  
So, why MongoDB fits here? So, in agent platform agents payloads are heterogeneous, so it schema-less documents that let us evolve without migrations.  
So mainly the platform is based on a multi-tenant architecture. So the multi-tenant indexes lead with tenant ID. So per tenant queries stay fast.  
Also, we have some time to live indexes, which give us cost clean up for the logs, metrics, and messages we have in our platform. And chain streams power our real-time messaging path as well.  
So basically, it's a 1DB, many collections, shared client and shared patterns. So that is how the MongoDB is used in the HNT platform.  
So, when we go to the configuration and the connection of the MongoDB, all MongoDB configuration lives under the MongoDB section in the app setting.json file in the current implementation, and those can be overridden by the environment variables.  
And it uses different DB level settings as well.  
The server creates 1 Mongo client, and that client owns a pool of connections configured in the MongoDB config. Especially, there is a connection pooling mechanism here. We are connection pooling reuses.  
a bounded set of database connections. So the platform handles concurrent multi-tenant traffic efficiently.  
So it will work without opening a new connection for every query.  
So actually why it matters here is in the performance wise, when we are opening a DB connection is slow, so reusing is much faster. And when we consider in the concurrency, many API requests can run in parallel.  
So, each may connection from the pool and also in the protection when we consider the protection, so how many connections this app instance open, so you don't overwhelm the MongoDB. So, that is.\..  
Those are the important things we have to consider about the configuration of the MongoDB.  
So, uh, the.\..  
startup is fully declarative. It reads the config, register the single client, and then wires every repository and service into the dependency injection. So it ensure the indexes async runs before the app accept traffic.  
So it give the live database against MongoDB.  
And it will also apply what's missing there in the startup and see data bootstrapper default tenant and admin user. So a fresh deployment is usable.  
So it is.  
The startup and initialization processes working like that, so we can use this MongoDB Client Service as a singleton service, yeah.  
So, this gives and this gives a high-level architecture, how this.\..  
MongoDB is used within a platform, so we have several groups of APIs, like agent API, web API, use API, admin API, so all.  
They all funnel into the same vertical service layer 1st and then the repository and then the single MongoDB client service. So it will then finally go to the MongoDB database. So it is very important that nothing in the API or service layer touch the Mongo driver directly.  
So that single point of contact is what lets up swap Mongo backends and bolt on pre-try telemetry and the polling consistently.  
So this is how the collections are getting called in this architecture. So this is the call part for any DocumentDB operation. So a request enters at an API endpoint where all trans and the DTOS bound.  
And the endpoint then delegates to a service method. That's where the business rules and the tenant context get applied.  
and the service calls repository and which builds the Mongo filter, wraps the calls in Mongo retry helper and asks the MongoDB client service for the collection of the target type.  
Then the client service is a singleton that ONC collection connection pool and driver. The collection is the final hope here.  
So the only layer that knows about the MongoDB type is the repository. So the tenant isolation is done in the service layer. That is an important part. We have a multi-tenant architecture here. So the tenant isolation is a very important part we have to consider.  
In this platform, so it is done in the service layer, so it will.  
get all the data specific and scope to that particular tenant only.  
So this is an example of simple concrete writing part to the documents. So the agent sends an HTTP post to the documented points and then document points authenticates with  
The certificate, and then bind CDP, and then call the document service with the tenant context.  
Then the service validates and scopes everything by the tenant ID to get the scope data for the particular tenant. So it delegates to the document repository, which results the collection to the singleton client, and then to the.\..  
Uh, required upset of the things we need to do.  
So the blue arrows show the call chain and the green arrows show the return path. As you can see that notice how only the repository knows the Mongo driver. And in this architecture, everything above is testable without a database.  
So, when we go to the layer design pattern, so each layer has a single responsibility here. So, in points, no the HTTP and DTOS, but not MongoDB. The services, no business rules and tenant policy, but not the Mongo filters like.  
Then, repository, repositories, no.  
Mongo and indexes, but not the HTTP, and then models are JSON mapped plain objects here, so because each layer is narrow.  
We can use a unit test services against a mock repository and.  
Run repository test against, and we can use the repository test against in memory Mongo.  
So this gives a quickly walk through the main APIs we have and which collections it touch. So as I mentioned before, there are around 20 collections we have. So the agent API is for in cluster workflow execution.  
And uses and the web API is the dashboard where JWT and the tenant is used for the authorization part. And use API is the chat facing surface, so it lives in messaging.  
and the conversation rates. And the admin API has cross-tenant access via policies.  
And the apps API receives the webhooks.  
So the key point here is the same client, same indexes, the same retry helper, but only the authentic collections differ in different APIs.  
Uhh.  
So set up the multi-tenant story before then into the principle. So we don't run one database per tenant that doesn't scale to thousands of tenants. So instead, one database with every tenant is called collection carrying a tenant ID as an index.  
Sometimes it's called as tenant in some collections as well. The platform must guarantee no leakage between the tenants and efficient lookups for the tenant.  
So each agent has, each tenant has their agents, activations, users and data. And the agent run workflows, then they have the store knowledge and produce documents, exchange messaging, likewise. So those are scope.  
scope to that particular tenant.  
So there are several principles which we had to consider. First one, and the most important part is that every document carries a tenant marker, because we had to  
Scope down.  
The data to particular tenant, and then the tenant context is a request scope service, and the repository is full tenant from it, not from the API surface, and then we use.\..  
Compound index leads with the tenant ID, so per tenant queries hit it efficiently.  
I will show you how these component indexes are used in different collections later.  
Also.  
There are role-based access control at the agent level, and also the special admin part and some logical foreign key concepts are used, but it is not in the it is not enforced in the database level, but in the application code.  
We have used several indexing, like foreign key constraints.  
Also, we sanitize logs to prevent user control content from poisoning queries.  
So the operational consensus are baked in across the stack and Mongo retry helper, which is the shared escape hatch. So any Mongo goal goes through it. So we will get exponential back off of transition failures.  
So, pooling and tracing are configurable there, and the DTL that I told you is how we keep the storage costs bounded, and also we use some.  
we can use them some integration test fast and isolated in this concept.  
So, when we go to the how the collection, how the indexing now handle in the collection, we declare them once in the MongoDB index dot Chamal and then these.  
Synchronize applies them, so they are.  
unique indexes and some compound indexes and the TTL likewise several indexes are used here. So it will ensure that every query path should have a supporting compound index starting with the tenant ID. So it is very important.  
Potent when we go with the.  
scoping the data to the particular tenant. So that is the golden rule we use here.  
So I have grouped some collections we have according to their domain here. So you can see the identity and tenancy holds the tenant routes and the OIDC config. And  
the users likewise. And then the urgent agents and the workflows is the definition side. We are the agents, the activations, flow definitions, especially for the knowledges for the agents stored in those collections. And then we have some.  
Runtime collections, like documents, where are the.\..  
Actual data of the agents are stored, and then the secret vault, the secret vault values, and the process events, and when you go to the messaging part.  
It has several collections we used to store the conversations we had with the agents, the set conversation traits, conversation messages, the message feedbacks. And then we use some observability collections like logs, usage metrics, activity history.  
and some security and integrations like API keys, app integrations, and these certificates.  
So this is some kind of logical relationships we have in the collections, but it's not, but this is not enforced in the DB level. But logically, we have this kind of relationship there. The tenant collection is the main collection we have.  
every other, each and every other collection have a relationship with the tenant, because it's very important to identify those with the tenant ID, which is scope to that particular tenant.  
So, this gives the collections summary of the collections we have in our platform, the tenants users using mutations, agents, likewise, there are several collections we have and they use different unique indexes and  
different key search indexes as well. So I will go through them.  
One by one.  
So this is the main collection we have. So it is the top level tenant registry. So it has a unique key as the key tenant ID and it uses domain and created by indexes and there are several other fields as well. But in  
This one, we don't have any logical for it key applied because that is the root entity we have, the tenant, and this is referenced by all tenant scope collections.  
So, we have users, we choose the user accounts, tenant roles, then flags for the means likewise, so it has also several indexes and it uses that tenant ID as a logical foreign key which is connected to the.  
Tenant.  
Then we have you say notations.  
The unique keys token there. Then we have some indexes like tenant ID.  
e-mail and the status likewise, so status is the pending, accepted, expired. It is stored at several other fields as well.  
Then agents, which is an important collection we have. So it have agent definitions, their permissions, and their metadata in the fields. And it uses several indexes like the tenant and the created at.  
Then own access, read access, write access, likewise.  
Then we have activations. It named the activation instance of an agent, which is deployed configurations, which is the deployed configurations. And there are several indexes we used here. The agent name.  
plus tenant ID and tenant ID plus created that likewise. And it has two logical relationships with the tenant and then the agents collection.  
Then we have flow definitions. We are the workflow source codes, the activities, and their parameters stores. So it also has several indexes and it has logical relationships with the agent and the tenant.  
Then we have an important.  
collection named as knowledge, which store the agent instructions, prompts, and their reference content. So it has several indexes and also  
Three logical.  
relationships with the agent, tenant and then the activation as well.  
Then we have documents. This is where the agent runtime and operational data is stored. This is a very important collection we have. So it also have a TTL where expires at is set and also different indexes.  
used with the agent ID, tenant ID, then the created type, and the type also. And also it has several relationships with the other collections like tenant, agent, workflow, then the participant and activation. So in this collection,  
This collection is used to store the main agent runtime and operational data.  
So it is important to identify the tenant, also the agent, with their workflow ID in this.  
Collection.  
So it will scope the data related to that particular agent in that particular tenant.  
Then we have conversation traits and it store the conversation sessions between agent and participant.  
So this is where the conversation thread related data is stored, but not the conversation messages. For that, we use conversation message, another collection. So it restore the individual messages within the conversation.  
Okay.  
Then we have message feedback. So we in the platform we can use user star ratings and comments on an agent messages. So this is something we use for that to get to restore the feedbacks.  
Then we have logs, the agent and workflow log entries, and it has an important.  
Index we use TDL and also several other fields like the importantly the properties and the workflow run IDs likewise to identify logs for the.  
Agent and the workflows.  
Then we have activity history. It is the temporal workflow activity execution records. So it is used to store those data related to the temporal workflows.  
Then usage metrics, it is the usage and the billing metrics, the one document for the metric.  
Then API keys, it stored hashed API keys for agents and web book authentications.  
Then the certificates for the agent API authentication.  
And also secret world and secret world values. We use these for the encrypted secrets for the agents, their credentials and tokens.  
And then app integrations for external platform integrations like Slack, Teams and other webbooks.  
Uh, so, so, uh.\..  
We have some supporting collections also, process events, and tenant to ID or tenant to IDC configs.  
And.  
This is something special where the MongoDB becomes reactive because chain streams on conversation message feed Mongo chain stream service and each it is a service which.  
fans out to the single signaler for connected clients and  
There is also a TTL, keeps the collection link, and we only watch the messaging collection. Everything else stays on the request and the response we get. So this is something work in the background processing.  
And the real-time actually.  
So this is only reactive for the messaging, not for the general product collections.  
So, when I go with the summary of what I have covered in this session, so.\..  
Uh.\..  
DocumentDB is the whole MongoDB layer, the access to a straight three-layer architecture with tenant ID on every query, and.\..  
It declared it use with declarative indexes TDL for retentions and it use no in TB level enforced for increase, but we use some logical references enforced in the.  
Application code.  
have different group of APIs which use the same document DB layer.  
And.  
Document collection have different types of data stored with different set of collections which have some relationships between them. But as I mentioned before, those are only logical references enforced in the code level.  
So document is 1 collection, the document DB, and it is flexible agent data is stored among PS and it use with all the, it is shared with all the  
Tenants in this multi-tenant architecture, so.\..  
Be used service layer to.  
scope down the data for the specific tenants and the agents. So that is basically the.\..  
Main idea of how the document DB concept is used here in the platform 3.  
So that is what I wanted to cover in this session to give a basic idea about how the DocumentDB is used in the platform 3.  
Yeah, so do you have any questions?  
So, I think if there are no any questions, we can wrap up.

__  
Claudia Dias   __31:20  
Yeah, thank you, team. Thank you, Lahiru.

__  
Lahiru Fernando   __31:21  
Yeah.  
Thank you, thank you very much.

__  
Harshana Batagalla   __31:26  
Thank you, Larry.

__  
Yousuf Mohammed   __31:27  
Thank you, Lara. Bye.

__  
Claudia Dias __stopped transcription

---
