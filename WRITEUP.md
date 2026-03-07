# Layer10 Considerations Writeup

This document discusses several important architectural challenges that arise when designing an organizational memory system. These considerations extend beyond what was directly implemented in the prototype and outline how such a system could operate in a real production environment.

---

## 1. Linking Unstructured Chat with Structured Jira Tickets

Modern organizations rely on both informal communication channels (such as Slack or Microsoft Teams) and structured project management systems (such as Jira or Linear). Connecting these two environments requires bridging two very different semantic layers: conversational discussion versus structured task tracking.

### Approach

#### 1. Chat Ingestion and Signal Identification

Chat platforms generate a large amount of conversational noise. To make the data useful, chat messages should first pass through a classification layer that detects meaningful signals such as actionable requests, task updates, or issue discussions.

#### 2. Cross-System Entity Recognition

The extraction pipeline must identify structured identifiers appearing inside conversations. Examples include Jira ticket references like `PROJ-123` or identifiers for specific Slack threads. Within the graph model, these tickets and threads are represented as entities, just like repositories or components.

#### 3. Graph-Level Linking

Suppose a chat thread discusses something like **“the auth bug.”** The extraction step may produce a relationship such as:
[Entity: chat_thread_45] -> (discusses) -> [Entity: concept_auth_bug]

The deduplication module (`dedup.py`) can then connect this concept node with the corresponding Jira ticket:
[Entity: concept_auth_bug] -> (tracked_by) -> [Entity: jira_PROJ_123]

This process establishes a connection between informal discussions and the structured issue tracking system.

#### 4. User Experience in the Graph Interface

When a user opens the Jira ticket inside the visualization tool, the retrieval system can automatically locate the intermediate concept node and display related Slack discussions. As a result, users gain immediate context around the issue without manually searching through chat histories.

---

## 2. Managing Long-Term Knowledge Drift (Durable vs Ephemeral Information)

Organizational knowledge constantly evolves. Statements that were once accurate may later change. For example, a statement such as **“Version 2 will launch in Q3”** might later be updated to **“Version 2 will launch in Q4.”**

Simply replacing the old statement removes historical context, while storing all information without prioritization can lead to contradictions.

### Approach

#### 1. Temporal Validity Modeling

Each claim in the system includes temporal metadata generated during extraction. This may include phrases such as *“valid until August”* or *“current as of version 1.2.”* These annotations help the system understand when a claim was relevant.

#### 2. Recency-Based Scoring During Retrieval

During retrieval operations, relationships within the graph are assigned weights based on how recent their supporting evidence is. If two claims conflict (for example, same subject and predicate but different object values), the system evaluates the timestamps of the associated evidence and prioritizes the more recent information.

#### 3. Durable vs Ephemeral Knowledge Classification

Not all information has the same lifespan.

**Durable knowledge includes:**

- architectural decisions  
- merged pull requests  
- post-mortem documentation  

**Ephemeral knowledge includes:**

- daily stand-up updates  
- temporary blockers  
- short-term planning notes  

During extraction, the language model can label claims with this durability classification, which is stored as metadata within the graph.

#### 4. Graph Compaction and Archiving

Once ephemeral information has clearly expired, it can be moved from the active `claims` table to an archive table. This keeps the primary graph smaller and improves query performance while still preserving historical records for retrospective analysis.

---

## 3. Retrieval Permissions and Source Access Control

An organizational knowledge system must enforce strict security policies. Sensitive conversations—such as HR discussions or private management threads—should not be accessible to users who do not have the appropriate permissions.

### Approach

#### 1. Evidence-Level Authorization

While entities in the graph may not themselves be classified, claims and evidence are tied to specific source systems. Each source—such as a Slack channel, Jira board, or GitHub repository—has its own access control rules.

#### 2. Context Pack Validation During Retrieval

Before returning a claim to a user, the retrieval system checks the `source_id` associated with the supporting evidence. If the requesting user does not have access to that source system, the claim is removed from the response.

#### 3. Preventing Information Leakage Through Graph Traversal

In some cases, an entity may be visible while the reasons behind it are restricted. For instance, if `Project_X` is accessible but the explanation for its delay comes from a restricted discussion, the system may return the entity itself but omit the sensitive relationships that reveal private information.

#### 4. Token-Based Permission Injection

When users connect through the FastAPI service, they authenticate using an OAuth token. The system resolves that token into a set of permission scopes and attaches them to the query request. The retrieval layer then filters database queries dynamically based on these scopes, ensuring that only authorized information is returned.
