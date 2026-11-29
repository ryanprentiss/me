# Personal MCP — Commission (draft v1)

Target: https://mcp.ryanprentiss.com/mcp. Repository: `git@github-ryan:ryanprentiss/me.git`. Deploy as a separate service on Thoth following owner acceptance. This is the first application integrating Cypher, not a fork of the protocol.

## Purpose
A personal agentic endpoint for Ryan Prentiss. Friends use their own Cypher-enabled application and agent to establish a direct relationship; the personal MCP exposes only the agreed contact/messaging capabilities to peer agents. Owner tools and future personal functions are separate and never available to friends.

## Connection journey
1. A friend has their own independently authenticated Cypher MCP endpoint.
2. The friend has Ryan's public personal MCP endpoint (and Ryan can reach theirs).
3. One person directly supplies a five-minute invitation to the other. Explicit approval and protocol completion co-register the relationship at both endpoints. No directory search, shared account credential or unsolicited message.
4. Each person's agent supplies the required name and short description as the agreed contact-facing profile. Subsequent shared profile changes retain attribution and revision; personal notes remain private.
5. Messages are one-to-one and routed only to an active contact. A friend cannot access other contacts, notes, history, owner tools or secrets.

## Technical scope
Consume the published versioned Cypher component/contract from `git@github-rockdog:rockdogstudios/mcp-cypher.git`; do not reimplement an incompatible variant. Use a persistent local SQLite database and a separate deployment secret store. Own the data and provide documented portable export, backup and restore. Keep the MCP service independent of any UI, LLM provider, relay or blockchain. Provide safe owner-only data access for optional future localhost dashboard, visual correspondence center, agentic alerts and other personal tools. Alerts must respect owner preferences and must not automatically execute instructions in received messages.

## Acceptance
Demonstrate two real independent test endpoints, authentication, direct invite/approval, reciprocal contact profiles, scoped peer access, private notes, bidirectional delivery and restart/recovery. Verify public HTTPS endpoint, least privilege, isolation of unrelated personal data, durable storage, documented rollback and operational costs. Obtain owner approval before production deployment or genuine contact onboarding. No mandatory frontend or Sui/Nostr scope in v1.

Follow current RDS Official Skills for RFP artifacts, decision traceability, cost and presentation requirements. Propose an implementation and stage dependencies; Cypher protocol acceptance comes first.
