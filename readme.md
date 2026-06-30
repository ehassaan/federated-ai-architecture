# Federated AI Architecture: Agents as Tools, Data Left in Place

## Introduction

As organizations move from experimenting with AI assistants to deploying autonomous agents that act on real systems, a quiet but critical architectural question emerges: **how much should we centralize?**

The instinctive answer — for both data and identity — has often been "as much as possible." Build one big knowledge base. Give the agent its own service account. Index everything. Let the agent act on the organization's behalf.

A **federated AI architecture** takes the opposite stance. It treats AI agents as tools wielded by humans, not as independent actors, and it treats data as something that stays where it lives, with requests routed out to the source rather than the source being copied in. This article lays out the two foundational design principles of this approach and why they matter.

---

## Principle 1: Agents Are Tools, Not Employees

### The problem with agent-as-employee thinking

A common pattern in early agentic AI deployments is to give an agent its own identity — a service account, an API key, a bot user — and grant that identity broad permissions so it can "do its job." This mirrors how we'd onboard a new employee: give them a badge, a login, and access to what they need.

The problem is that an agent is not an employee. It has no judgment to second-guess an instruction, no accountability, no employment contract, and no skin in the game. When an agent has its *own* standing credentials, you inherit all the risk of a human employee (a credential that can be misused, exfiltrated, or over-scoped) without any of the offsetting safeguards (judgment, accountability, legal liability).

### The federated alternative: pass-through authentication

In a federated AI architecture, an agent never has its own ambient identity. Instead:

- **The human authenticates.** A user signs in with their own credentials (SSO, OAuth, whatever the organization already uses).
- **The agent inherits the user's context for the duration of the task.** When the agent calls a tool, queries a database, or hits an API, it does so *as the user*, using a delegated or passed-through token — not a separate service identity.
- **Access control decisions are made by the existing systems, using the existing rules.** If the user isn't entitled to see a record, the agent isn't either. There is no shadow privilege escalation introduced by the AI layer.
- **Ownership and responsibility stay with the human.** The agent is a tool the human is using, in the same sense that a spreadsheet or a search engine is a tool. The audit trail says "Alice, via her assistant, queried the sales database" — not "Agent-7 queried the sales database."

This has a few important consequences:

| Aspect | Agent-as-employee model | Agent-as-tool model (federated) |
|---|---|---|
| Identity | Agent has its own credential | Agent borrows the user's credential |
| Access scope | Defined by what the agent's role "should" need | Defined by what the *user* is already entitled to |
| Audit trail | Attributed to the agent | Attributed to the human |
| Privilege escalation risk | High — agent credentials tend to accrete permissions | Low — agent can never exceed the user it's acting for |
| Offboarding | Requires separately revoking agent access | Automatic — revoke the user, the agent loses access too |

### Why this matters in practice

This principle solves several problems at once:

1. **No standing over-privilege.** A service account created "to be safe" tends to accumulate access over time because revoking access is harder than granting it. Pass-through auth avoids creating that account in the first place.
2. **Accountability stays human.** When an agent takes an action with consequences, there is a person who authorized it, by virtue of being the identity the action ran under.
3. **Security boundaries don't need to be reinvented.** Existing role-based access control, data classification, and row-level security continue to work unmodified — the agent is simply another client of those systems, subject to the same rules as a human using a browser.
4. **Multi-agent and multi-tool environments stay simple.** As organizations adopt agents from many vendors, each with their own tools, you don't need a proliferation of agent-specific service accounts and the permissions sprawl that comes with them.

---

## Principle 2: Federated RAG — Data Stays With Its Owner

### The problem with the "one big knowledge base" model

The default architecture for giving an LLM access to organizational knowledge is retrieval-augmented generation (RAG): chunk documents, embed them, index them in a vector database, and retrieve relevant chunks at query time. Done across an entire organization, this typically means **centralizing everything** — pulling data out of its source systems (CRMs, data warehouses, ticketing systems, wikis, REST APIs) and copying it into one central index.

This works for a demo, but it creates real problems at scale:

- **Staleness.** Centralized indexes drift out of sync with the source of truth the moment data changes.
- **Access control collapse.** Once data is copied into a central store, the fine-grained permissions that applied at the source (this customer's data, this region's records, this person's HR file) have to be painstakingly reconstructed — and mistakes here are a serious risk.
- **Duplication of governance.** Every compliance, residency, and retention rule that applies to the source system now has to be re-implemented for the copy.
- **Scaling cost.** Re-indexing the entire organization's data every time something changes is expensive and slow, and it only gets worse as more sources are added.

### The federated alternative: query routing instead of data copying

A federated RAG architecture flips the model. Instead of pulling data to a central index, it pushes the *query* out to wherever the data already lives:

```mermaid
flowchart LR
    U[User + Agent] --> O[Federated Query Orchestrator]
    O --> A[REST API<br/>e.g. CRM, Ticketing]
    O --> B[Data Warehouse<br/>e.g. Snowflake, BigQuery]
    O --> C[Document Store<br/>e.g. SharePoint, Confluence]
    O --> D[Optional Local Index<br/>for low-churn / unstructured data]
    A --> R[Merged, Ranked Results]
    B --> R
    C --> R
    D --> R
    R --> U
```

The orchestrator's job is to:

1. **Interpret the query** and decide which source(s) are relevant.
2. **Translate the query** into whatever each source natively understands — a SQL query for a warehouse, a REST call for an API, a filtered search for a document store.
3. **Forward the user's credentials** to each source (tying back to Principle 1), so each system enforces its own access control natively.
4. **Merge and rank the results** before handing them to the model for synthesis.

Crucially, this doesn't mean indexing is forbidden — it means indexing becomes an *optional optimization*, not the default architecture:

- High-churn, highly structured, or tightly access-controlled data (financial records, customer data, live operational metrics) is queried live, at the source.
- Low-churn, broadly accessible, unstructured data (public documentation, policies, archived knowledge) can still be indexed into a vector store for fast semantic search — and that index simply becomes **one more federated source** the orchestrator can route to, alongside the live ones.

This gives you a single retrieval interface for the agent, while the underlying data remains under the governance of whoever actually owns it.

### Why this matters in practice

- **Freshness is automatic.** Since you're querying the source directly, there's no sync lag — the data is exactly as current as the system of record.
- **Access control is inherited, not reimplemented.** Because queries run as the authenticated user (Principle 1) and are routed to the real source, the source system's existing permission model is the permission model. There is no separate "RAG permissions" layer to keep in sync and audit.
- **Governance and compliance stay where they belong.** Data residency, retention policies, and regulatory controls don't need to be duplicated for a shadow copy.
- **Lower operational overhead.** No giant central index to keep fresh, re-embed, or re-index whenever schemas or source systems change.
- **Incremental adoption.** New data sources can be onboarded one at a time by writing a connector/translator, without redesigning the whole knowledge architecture.

---

## How the Two Principles Reinforce Each Other

These two design choices aren't independent — they form a coherent whole. Federated RAG only works cleanly *because* queries carry the user's real identity end-to-end. If queries to source systems used a generic "AI agent" credential instead, you'd be right back to needing to reconstruct access control for every connected source, which is exactly the failure mode federation is meant to avoid.

Put together, the federated AI architecture treats the agent as a thin, stateless layer that:

- **Borrows** identity from the human it's acting for, rather than owning identity itself.
- **Routes and translates** requests to the systems that actually own the data and the access decisions, rather than centralizing data and decisions.

The agent becomes powerful precisely because it doesn't need to be trusted with anything new — it operates entirely inside the trust boundaries that already exist.

---

## Practical Considerations and Trade-offs

No architecture is free of trade-offs. A few worth calling out:

- **Latency.** Querying multiple live sources per request is typically slower than a single vector search against a pre-built index. Caching, parallel fan-out queries, and selective indexing (per Principle 2) help mitigate this.
- **Connector maintenance.** Each source system needs a translator/connector that can take a natural-language-derived query and turn it into that system's native query language. This is engineering work that grows with the number of sources, though it's a one-time cost per source rather than a recurring re-indexing cost.
- **Credential delegation infrastructure.** Pass-through authentication requires the organization's identity provider and APIs to support delegated/on-behalf-of tokens (e.g., OAuth token exchange). Older systems built only for direct human login may need an adapter layer.
- **Cross-source reasoning.** When an answer requires combining live results from several systems, the orchestrator (or the model) needs to reconcile potentially inconsistent or differently-shaped data — this is a real engineering challenge, though no harder than the equivalent problem in traditional federated query engines.

These are solvable problems, and they're generally cheaper to solve than the alternative: rebuilding access control and freshness guarantees from scratch in a centralized AI data layer.

---

## Conclusion

A federated AI architecture is, at its core, a refusal to let the AI layer become a second, parallel system of identity and data — one that has to be kept in sync with, and trusted as much as, the real one. By making agents borrow human identity rather than holding their own, and by routing queries to data rather than copying data into the agent's world, organizations get AI systems that are easier to govern, harder to over-privilege, and naturally consistent with whatever access and freshness guarantees already exist in their systems of record.

The result is an architecture where AI capability scales without a corresponding scaling of risk — because the agent was never the thing being trusted in the first place. The human was, all along.