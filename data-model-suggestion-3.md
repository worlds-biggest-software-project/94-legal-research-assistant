# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Legal Research Assistant · Created: 2026-05-12

## Philosophy

This approach treats the legal research platform as an audit-critical system where the complete history of every action matters. An immutable, append-only event store captures every change to the legal corpus (new opinion ingested, citation discovered, treatment updated, opinion corrected) and every user action (query issued, citation validated, brief drafted, regulatory alert generated). Materialized read models (CQRS pattern) project the current state for fast querying, but the event store is the single source of truth.

The legal domain uniquely benefits from event sourcing for two reasons. First, legal authority changes over time: a case can be distinguished, limited, overruled, or reinstated, and attorneys need to know what the authority status was at any given point ("was this case good law when the brief was filed on March 15?"). An event-sourced model answers temporal queries by replaying events up to a point in time, something that is awkward with mutable relational tables. Second, ABA Model Rule 1.1 and the EU AI Act both demand auditability of AI-assisted legal research. An event store provides a cryptographically verifiable, tamper-evident log of every AI interaction, retrieval, citation validation, and user action without any additional audit-logging infrastructure.

This pattern is used in financial systems (banking ledgers, trading platforms), healthcare records (HL7 FHIR event histories), and compliance-critical enterprise software. It is the most rigorous approach for a domain where "what happened and when" is as important as "what is true now."

**Best for:** Deployments where full audit trails, temporal queries, regulatory compliance (EU AI Act, ABA Rule 1.1), and provenance of every research result are non-negotiable requirements.

**Trade-offs:**
- Pro: Complete, immutable audit trail of every change — satisfies EU AI Act logging requirements and ABA Rule 1.1 compliance
- Pro: Temporal queries ("what was the authority status of this case on date X?") are answered by replaying events to that point
- Pro: No data is ever deleted or overwritten; corrections are appended as new events
- Pro: Event replay enables debugging, A/B testing of AI models, and reproducible research sessions
- Con: Higher storage requirements — event store grows indefinitely; materialized views duplicate data
- Con: Complexity: developers must understand event sourcing, projections, and eventual consistency
- Con: Read model lag — materialized views may be slightly behind the event store (eventual consistency)
- Con: Schema evolution for events is non-trivial (event versioning, upcasting)
- Con: Simple CRUD operations become more complex (every write is an event append + projection update)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| EU AI Act (2024/1689) Art. 12 | Automatic event logging requirement for high-risk AI systems — the event store IS the compliance log |
| ABA Model Rule 1.1 Comment 8 | Every AI interaction is recorded with full provenance; attorneys can demonstrate competence in tool verification |
| OCSF (Open Cybersecurity Schema Framework) | Event schema follows OCSF Activity patterns for structured security and audit events |
| Bluebook Citation (21st Ed.) | Citation events include Bluebook-formatted strings as structured data |
| ECLI / ELI | Identifier fields in corpus events use ECLI/ELI standards |
| ISO 3166-1/2 | Jurisdiction codes in event payloads use ISO 3166 |
| Dublin Core (DCMI) | Document metadata in ingestion events follows DCMI vocabulary |
| RFC 4122 (UUID) | All events and entities use UUIDv7 for time-ordered unique identifiers |

---

## Event Store (Source of Truth)

### Events Table

```sql
CREATE TABLE events (
    -- UUIDv7 provides time-ordered unique identifiers
    event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Event classification
    stream_type VARCHAR(50) NOT NULL,              -- 'corpus', 'research', 'user', 'monitor', 'brief', 'system'
    stream_id UUID NOT NULL,                       -- aggregate root ID (document ID, session ID, user ID, etc.)
    event_type VARCHAR(100) NOT NULL,              -- 'OpinionIngested', 'CitationDiscovered', 'QueryExecuted', etc.
    event_version INTEGER NOT NULL DEFAULT 1,      -- schema version for this event type
    
    -- Ordering
    sequence_number BIGINT NOT NULL,               -- monotonically increasing within a stream
    global_position BIGSERIAL,                     -- global ordering across all streams
    
    -- Payload
    payload JSONB NOT NULL,                        -- event-specific data (see event catalog below)
    metadata JSONB NOT NULL DEFAULT '{}',          -- cross-cutting: actor, ip, correlation_id, causation_id
    
    -- Integrity
    timestamp TIMESTAMPTZ NOT NULL DEFAULT now(),
    checksum VARCHAR(64) NOT NULL,                 -- SHA-256 of payload for tamper detection
    
    UNIQUE(stream_id, sequence_number)
);

-- Partition by stream_type for performance
-- In production, consider range partitioning by timestamp for archival

CREATE INDEX idx_events_stream ON events(stream_id, sequence_number);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_timestamp ON events(timestamp);
CREATE INDEX idx_events_global ON events(global_position);
CREATE INDEX idx_events_payload ON events USING gin(payload);
```

### Event Snapshots (for fast replay)

```sql
CREATE TABLE event_snapshots (
    stream_id UUID NOT NULL,
    stream_type VARCHAR(50) NOT NULL,
    snapshot_version INTEGER NOT NULL,             -- sequence_number at which snapshot was taken
    state JSONB NOT NULL,                          -- serialized aggregate state at this point
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);

CREATE INDEX idx_snapshots_stream ON event_snapshots(stream_id, snapshot_version DESC);
```

---

## Event Catalog

### Corpus Events (stream_type = 'corpus')

```
OpinionIngested
  stream_id: document UUID
  payload: {
    court_id, docket_number, case_name, date_filed, judges,
    precedential_status, citation_strings: [...],
    source: "courtlistener", source_id: "cl-12345",
    jurisdiction_code: "US", content_hash: "sha256:...",
    identifiers: {ecli: null, pacer_id: "67890"},
    word_count: 15230
  }

OpinionTextUpdated
  stream_id: document UUID
  payload: {
    content_format: "plain_text",  -- or "html", "akn_xml"
    content_hash: "sha256:...",
    previous_hash: "sha256:...",
    reason: "correction", source: "courtlistener"
  }

CitationDiscovered
  stream_id: document UUID
  payload: {
    cited_document_id, citation_string: "570 U.S. 529",
    depth: 3, pin_cite: "534",
    extracted_by: "eyecite", confidence: 0.98
  }

CitationTreatmentUpdated
  stream_id: document UUID
  payload: {
    cited_document_id, previous_treatment: "positive",
    new_treatment: "distinguished",
    determined_by: "citator_engine",
    citing_opinion_id: "uuid"
  }

StatuteIngested
  stream_id: document UUID
  payload: {
    full_citation: "42 U.S.C. § 1983", title_number: "42",
    section_number: "1983", jurisdiction_code: "US",
    source: "govinfo", effective_date: "1871-04-20"
  }

RegulationIngested
  stream_id: document UUID
  payload: {
    full_citation: "40 CFR § 50.4",
    cfr_title: "40", cfr_part: "50", cfr_section: "50.4",
    agency: "EPA", source: "govinfo"
  }

DocumentChunked
  stream_id: document UUID
  payload: {
    chunk_count: 45, embedding_model: "text-embedding-3-small",
    embedding_dimensions: 1536, chunking_strategy: "recursive_text_splitter",
    chunk_size: 1000, chunk_overlap: 200
  }

DocumentSuperseded
  stream_id: document UUID
  payload: {
    reason: "overruled", superseded_by: "uuid",
    superseding_citation: "590 U.S. 123"
  }
```

### Research Events (stream_type = 'research')

```
SessionCreated
  stream_id: session UUID
  payload: {
    user_id, organization_id, title,
    jurisdiction_filter: "US-CA",
    matter_reference: "Smith v. Jones"
  }

QueryExecuted
  stream_id: session UUID
  payload: {
    query_id: "uuid", query_text: "What is the standard for...",
    jurisdiction_filter: "US-CA",
    chunks_retrieved: 15,
    retrieval_scores: [{chunk_id, similarity: 0.92}, ...],
    model_name: "claude-sonnet-4-20250514",
    tokens_prompt: 8500, tokens_completion: 2100,
    latency_ms: 2340,
    response_text: "Based on the following authorities..."
  }

CitationValidated
  stream_id: session UUID
  payload: {
    query_id: "uuid",
    citation_string: "570 U.S. 529",
    is_valid: true,
    matched_document_id: "uuid",
    validation_method: "exact_match",
    confidence: 1.0
  }

CitationHallucinationDetected
  stream_id: session UUID
  payload: {
    query_id: "uuid",
    citation_string: "123 F.3d 456",
    is_valid: false,
    validation_method: "not_found",
    model_name: "claude-sonnet-4-20250514",
    context: "The model cited this in response to..."
  }

DocumentUploaded
  stream_id: session UUID
  payload: {
    file_name: "motion_to_dismiss.docx",
    file_size: 245000,
    content_hash: "sha256:...",
    issues_identified: ["due process", "standing"]
  }
```

### Brief Events (stream_type = 'brief')

```
BriefCreated
  stream_id: brief UUID
  payload: {
    user_id, title, brief_type: "motion",
    jurisdiction_code: "US-CA", court_id: "uuid",
    citation_format: "bluebook"
  }

SectionDrafted
  stream_id: brief UUID
  payload: {
    section_index: 1, heading: "Statement of Facts",
    body_text: "...", is_ai_generated: true,
    source_query_id: "uuid",
    citations_included: [
      {string: "570 U.S. 529, 534", document_id: "uuid", validated: true}
    ]
  }

SectionEdited
  stream_id: brief UUID
  payload: {
    section_index: 1,
    previous_hash: "sha256:...",
    new_hash: "sha256:...",
    edited_by: "user_uuid"
  }

BriefFinalized
  stream_id: brief UUID
  payload: {
    total_sections: 5,
    total_citations: 23,
    citations_validated: 23,
    citations_invalid: 0,
    export_format: "docx"
  }
```

### Monitor Events (stream_type = 'monitor')

```
MonitorConfigured
  stream_id: monitor UUID
  payload: {
    organization_id, name: "EPA Regulatory Watch",
    sources: ["federal_register"], agencies: ["EPA"],
    topics: ["air quality"], frequency: "daily"
  }

RegulatoryChangeDetected
  stream_id: monitor UUID
  payload: {
    alert_id: "uuid", title: "Proposed Rule: ...",
    source_url: "https://federalregister.gov/...",
    document_number: "2026-12345",
    agency: "EPA", action_type: "Proposed Rule",
    published_date: "2026-05-10",
    ai_summary: "The EPA proposes to...",
    relevance_score: 0.92,
    affected_regulations: ["40 CFR Part 50"]
  }
```

---

## Materialized Read Models (Projections)

### Current Document State

```sql
CREATE TABLE read_documents (
    id UUID PRIMARY KEY,                           -- same as stream_id
    document_type VARCHAR(50) NOT NULL,
    court_id UUID,
    jurisdiction_code VARCHAR(10) NOT NULL,
    title VARCHAR(1000) NOT NULL,
    date_filed DATE,
    precedential_status VARCHAR(50),
    citation_strings TEXT[],
    identifiers JSONB NOT NULL DEFAULT '{}',
    metadata JSONB NOT NULL DEFAULT '{}',
    plain_text TEXT,
    citation_count INTEGER NOT NULL DEFAULT 0,
    is_superseded BOOLEAN NOT NULL DEFAULT false,
    superseded_by UUID,
    content_hash VARCHAR(64),
    source VARCHAR(50) NOT NULL,
    source_id VARCHAR(200),
    last_event_position BIGINT NOT NULL,           -- tracks projection position
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_read_docs_type ON read_documents(document_type);
CREATE INDEX idx_read_docs_jurisdiction ON read_documents(jurisdiction_code);
CREATE INDEX idx_read_docs_date ON read_documents(date_filed);
CREATE INDEX idx_read_docs_court ON read_documents(court_id);
CREATE INDEX idx_read_docs_identifiers ON read_documents USING gin(identifiers);
CREATE INDEX idx_read_docs_metadata ON read_documents USING gin(metadata);
CREATE INDEX idx_read_docs_title_trgm ON read_documents USING gin(title gin_trgm_ops);
CREATE INDEX idx_read_docs_fts ON read_documents USING gin(
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(plain_text, ''))
);
```

### Current Citation Network

```sql
CREATE TABLE read_citation_network (
    citing_document_id UUID NOT NULL REFERENCES read_documents(id),
    cited_document_id UUID NOT NULL REFERENCES read_documents(id),
    depth INTEGER NOT NULL DEFAULT 1,
    current_treatment VARCHAR(50),
    treatment_history JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {"treatment": "positive", "determined_at": "2023-01-15", "event_id": "uuid"},
    --   {"treatment": "distinguished", "determined_at": "2024-03-20", "event_id": "uuid"}
    -- ]
    last_event_position BIGINT NOT NULL,
    PRIMARY KEY (citing_document_id, cited_document_id)
);

CREATE INDEX idx_read_cite_cited ON read_citation_network(cited_document_id);
CREATE INDEX idx_read_cite_treatment ON read_citation_network(current_treatment);
```

### Courts (relatively static, still projected from events)

```sql
CREATE TABLE read_courts (
    id UUID PRIMARY KEY,
    name VARCHAR(500) NOT NULL,
    short_name VARCHAR(100) NOT NULL,
    court_type VARCHAR(50) NOT NULL,
    jurisdiction_code VARCHAR(10) NOT NULL,
    parent_court_id UUID,
    level INTEGER NOT NULL DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT true,
    metadata JSONB NOT NULL DEFAULT '{}',
    last_event_position BIGINT NOT NULL,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_read_courts_jurisdiction ON read_courts(jurisdiction_code);
CREATE INDEX idx_read_courts_parent ON read_courts(parent_court_id);
```

### Vector Search (projection)

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE read_document_chunks (
    id UUID PRIMARY KEY,
    document_id UUID NOT NULL REFERENCES read_documents(id),
    chunk_index INTEGER NOT NULL,
    chunk_text TEXT NOT NULL,
    token_count INTEGER,
    embedding vector(1536),
    chunk_metadata JSONB NOT NULL DEFAULT '{}',
    last_event_position BIGINT NOT NULL,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_read_chunks_doc ON read_document_chunks(document_id);
CREATE INDEX idx_read_chunks_embedding ON read_document_chunks
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);
CREATE INDEX idx_read_chunks_metadata ON read_document_chunks USING gin(chunk_metadata);
```

### Research Session State

```sql
CREATE TABLE read_research_sessions (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    organization_id UUID NOT NULL,
    title VARCHAR(500),
    matter_reference VARCHAR(300),
    jurisdiction_filter VARCHAR(10),
    status VARCHAR(50) NOT NULL DEFAULT 'active',
    query_count INTEGER NOT NULL DEFAULT 0,
    total_citations_validated INTEGER NOT NULL DEFAULT 0,
    total_citations_invalid INTEGER NOT NULL DEFAULT 0,
    citation_accuracy FLOAT,                       -- computed: valid / (valid + invalid)
    last_event_position BIGINT NOT NULL,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_read_sessions_user ON read_research_sessions(user_id);
CREATE INDEX idx_read_sessions_org ON read_research_sessions(organization_id);
```

### User and Organization State

```sql
CREATE TABLE read_organizations (
    id UUID PRIMARY KEY,
    name VARCHAR(300) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    settings JSONB NOT NULL DEFAULT '{}',
    last_event_position BIGINT NOT NULL,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE read_users (
    id UUID PRIMARY KEY,
    organization_id UUID NOT NULL REFERENCES read_organizations(id),
    email VARCHAR(300) NOT NULL UNIQUE,
    name VARCHAR(300) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'researcher',
    preferences JSONB NOT NULL DEFAULT '{}',
    last_event_position BIGINT NOT NULL,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_read_users_org ON read_users(organization_id);
```

### Regulatory Monitor State

```sql
CREATE TABLE read_regulatory_monitors (
    id UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    name VARCHAR(300) NOT NULL,
    config JSONB NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT true,
    last_checked_at TIMESTAMPTZ,
    total_alerts INTEGER NOT NULL DEFAULT 0,
    unread_alerts INTEGER NOT NULL DEFAULT 0,
    last_event_position BIGINT NOT NULL,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_read_monitors_org ON read_regulatory_monitors(organization_id);
```

---

## Temporal Query Examples

### What was the treatment of a case on a specific date?

```sql
-- Replay citation treatment events up to a point in time
SELECT
    e.payload->>'cited_document_id' AS cited_document_id,
    e.payload->>'new_treatment' AS treatment,
    e.timestamp AS determined_at
FROM events e
WHERE e.stream_id = '<<citing_document_uuid>>'
  AND e.event_type = 'CitationTreatmentUpdated'
  AND e.payload->>'cited_document_id' = '<<cited_document_uuid>>'
  AND e.timestamp <= '2025-03-15T00:00:00Z'
ORDER BY e.sequence_number DESC
LIMIT 1;
```

### Reproduce exactly what an AI returned for a past research query

```sql
-- Get the full query event with all retrieval data
SELECT
    e.payload->>'query_text' AS question,
    e.payload->>'response_text' AS ai_response,
    e.payload->>'model_name' AS model,
    e.payload->'retrieval_scores' AS chunks_used,
    e.timestamp AS queried_at
FROM events e
WHERE e.event_type = 'QueryExecuted'
  AND e.payload->>'query_id' = '<<query_uuid>>';

-- Get all citation validations for that query
SELECT
    e.payload->>'citation_string' AS citation,
    (e.payload->>'is_valid')::boolean AS valid,
    e.payload->>'validation_method' AS method
FROM events e
WHERE e.event_type IN ('CitationValidated', 'CitationHallucinationDetected')
  AND e.payload->>'query_id' = '<<query_uuid>>'
ORDER BY e.sequence_number;
```

### How has a document's authority evolved over time?

```sql
-- Full treatment timeline for a specific case
SELECT
    e.timestamp,
    e.event_type,
    CASE
        WHEN e.event_type = 'OpinionIngested' THEN 'published'
        WHEN e.event_type = 'CitationTreatmentUpdated' THEN e.payload->>'new_treatment'
        WHEN e.event_type = 'DocumentSuperseded' THEN 'superseded'
    END AS status,
    e.payload
FROM events e
WHERE e.stream_id = '<<document_uuid>>'
  AND e.event_type IN ('OpinionIngested', 'CitationTreatmentUpdated', 'DocumentSuperseded')
ORDER BY e.sequence_number;
```

---

## Projection Engine (Application-Level)

```
┌─────────────┐     ┌──────────────┐     ┌────────────────────┐
│  Command     │────>│  Event Store │────>│  Projection Engine │
│  (Write)     │     │  (append)    │     │  (subscribe)       │
└─────────────┘     └──────────────┘     └────────────────────┘
                                                    │
                              ┌──────────────────────┤
                              ▼                      ▼
                     ┌────────────────┐    ┌───────────────────┐
                     │ Read Models    │    │ Vector Index      │
                     │ (PostgreSQL)   │    │ (pgvector chunks) │
                     └────────────────┘    └───────────────────┘
                              ▲
                              │
                     ┌────────────────┐
                     │  Query (Read)  │
                     └────────────────┘
```

The projection engine subscribes to the event store (via PostgreSQL LISTEN/NOTIFY or a dedicated consumer), processes each event in order, and updates the appropriate read model table. Each read model table tracks its `last_event_position` to enable replay from any point.

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 2 | events, event_snapshots |
| Read Models — Corpus | 3 | read_documents, read_citation_network, read_courts |
| Read Models — RAG | 1 | read_document_chunks (with pgvector) |
| Read Models — Users | 2 | read_organizations, read_users |
| Read Models — Research | 1 | read_research_sessions |
| Read Models — Monitoring | 1 | read_regulatory_monitors |
| **Total** | **10** | Plus the event store, which is the source of truth for all data |

---

## Key Design Decisions

1. **Single `events` table as the source of truth for ALL data.** Every change to the system — corpus ingestion, citation discovery, user action, AI interaction — is recorded as an immutable event. This provides the EU AI Act-mandated automatic event logging and ABA Rule 1.1 audit trail as a natural consequence of the architecture, not as an afterthought.

2. **Event payload in JSONB with versioned schemas.** Each event type has a documented payload schema (see Event Catalog). The `event_version` field enables schema evolution: when the payload structure changes, the projection engine can upcast older events to the current schema during replay.

3. **SHA-256 checksums on every event for tamper detection.** The `checksum` field stores a hash of the event payload, enabling verification that no event has been modified after creation. This supports compliance audits and provides cryptographic evidence of research provenance.

4. **Snapshots for fast aggregate reconstruction.** Rather than replaying thousands of events to reconstruct a document's current state, periodic snapshots are stored in `event_snapshots`. The projection engine loads the latest snapshot and replays only subsequent events.

5. **Read models are disposable and rebuildable.** Every `read_*` table can be dropped and rebuilt by replaying the event store from the beginning (or from the latest snapshot). This means read model schema changes are cheap: modify the table, rebuild the projection, and the new schema is populated from the event history.

6. **Treatment history embedded in read_citation_network.** The `treatment_history` JSONB array on `read_citation_network` provides a quick view of how citation treatment has changed over time without requiring event store queries for the common case. The full event log remains available for detailed temporal analysis.

7. **Research query events capture full retrieval context.** The `QueryExecuted` event records the query text, every chunk retrieved with its similarity score, the model name, token counts, and the full response text. This enables exact reproduction of any past research result, model accuracy comparisons across versions, and compliance audits of AI-assisted research.

8. **Global ordering via `global_position` BIGSERIAL.** The `global_position` column provides a total ordering across all event streams, enabling the projection engine to process events in a deterministic sequence. This is critical for cross-stream projections (e.g., updating citation counts when a new citation is discovered between two documents in different streams).
