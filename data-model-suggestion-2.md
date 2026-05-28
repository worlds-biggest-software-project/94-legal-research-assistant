# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Legal Research Assistant · Created: 2026-05-12

## Philosophy

This approach keeps core structural relationships in normalized relational columns (courts, opinions, users) but uses PostgreSQL JSONB columns extensively for metadata that varies by jurisdiction, document type, or source system. Instead of adding nullable columns for every possible metadata field across US federal, US state, EU, UK, Canadian, and Australian legal systems, variable metadata lives in typed JSONB columns with GIN indexes for fast containment queries.

The insight is that legal metadata is inherently heterogeneous: a US federal opinion has PACER data, a KeyCite history, and Bluebook citations; an EU case has ECLI identifiers, EuroVoc subject codes, and OSCOLA citations; a Canadian case has CanLII metadata. Trying to normalize all of these into relational columns produces a schema with hundreds of nullable fields. JSONB absorbs this variation cleanly while keeping the structural skeleton (court -> docket -> opinion, opinion -> citation -> opinion) in enforced foreign keys.

This is the approach favoured by modern SaaS platforms that need to ship an MVP quickly and iterate on metadata fields without running schema migrations for every new jurisdiction or data source. It is the sweet spot between the rigidity of full normalization and the chaos of pure document stores.

**Best for:** Rapid MVP development, teams planning multi-jurisdiction expansion, and projects where metadata requirements will evolve significantly as new legal data sources are integrated.

**Trade-offs:**
- Pro: New jurisdictions and data sources can be added without schema migrations — just new JSONB fields
- Pro: Fewer tables than the fully normalized model; simpler migration management
- Pro: GIN-indexed JSONB supports efficient containment queries (`@>`) and path queries (`->>`)
- Pro: Each document "carries" its jurisdiction-specific metadata without polluting shared columns
- Con: JSONB fields are not type-checked at the database level; application-layer validation is required
- Con: Complex JSONB queries can be harder to read and optimize than simple column references
- Con: Reporting and analytics on JSONB fields require extraction; not as straightforward as `SELECT column`
- Con: Schema documentation must explicitly describe JSONB structures since they are not enforced by DDL

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Bluebook Citation (21st Ed.) | Stored as structured JSON in `citation_data` JSONB: `{format: "bluebook", volume: 570, reporter: "U.S.", page: 529}` |
| OSCOLA | Stored in same `citation_data` JSONB with `format: "oscola"` for UK/Commonwealth cases |
| ECLI | Stored in `identifiers` JSONB: `{ecli: "ECLI:EU:C:2023:123"}` alongside other identifier systems |
| ELI | Stored in `identifiers` JSONB: `{eli: "http://data.europa.eu/eli/reg/2016/679/oj"}` |
| Dublin Core (DCMI) | `metadata` JSONB on documents follows DCMI terms: `{dc_title, dc_date, dc_creator, dc_subject}` |
| ISO 3166-1/2 | `jurisdiction_code` remains a relational column (not JSONB) because it is universal and queried on every request |
| Akoma Ntoso / LegalDocML | `content` JSONB includes `{xml_text: "...", content_format: "akn"}` when LegalDocML source is available |
| EuroVoc Thesaurus | EU-specific `metadata` JSONB includes `{eurovoc_concepts: ["6889", "3030"]}` for subject classification |
| LKIF-Core | Entity type taxonomy in `document_type` informed by LKIF-Core categories (norm, decision, regulation) |

---

## Core Legal Corpus Tables

### Courts

```sql
CREATE TABLE courts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(500) NOT NULL,
    short_name VARCHAR(100) NOT NULL,
    court_type VARCHAR(50) NOT NULL,               -- 'federal_appellate', 'state_supreme', 'eu_court', etc.
    jurisdiction_code VARCHAR(10) NOT NULL,         -- ISO 3166
    parent_court_id UUID REFERENCES courts(id),
    level INTEGER NOT NULL DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT true,
    -- JSONB for jurisdiction-specific court metadata
    metadata JSONB NOT NULL DEFAULT '{}',
    -- Example US: {"abbreviation": "S.Ct.", "pacer_court_id": "cacd", "url": "..."}
    -- Example EU: {"ecli_court_code": "C", "seat": "Luxembourg", "chamber_count": 10}
    -- Example UK: {"bailii_code": "UKSC", "neutral_citation_prefix": "[2024] UKSC"}
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_courts_jurisdiction ON courts(jurisdiction_code);
CREATE INDEX idx_courts_type ON courts(court_type);
CREATE INDEX idx_courts_parent ON courts(parent_court_id);
CREATE INDEX idx_courts_metadata ON courts USING gin(metadata);
```

### Legal Documents (unified table)

```sql
CREATE TABLE legal_documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_type VARCHAR(50) NOT NULL,            -- 'opinion', 'statute', 'regulation', 'order', 'brief'
    court_id UUID REFERENCES courts(id),           -- NULL for statutes/regulations
    jurisdiction_code VARCHAR(10) NOT NULL,         -- ISO 3166
    
    -- Universal fields (present for all document types)
    title VARCHAR(1000) NOT NULL,
    date_filed DATE,
    date_effective DATE,
    precedential_status VARCHAR(50),               -- 'published', 'unpublished', NULL for statutes
    
    -- Structured identifiers (varies by jurisdiction/source)
    identifiers JSONB NOT NULL DEFAULT '{}',
    -- US opinion: {"docket_number": "No. 21-1271", "scdb_id": "2022-050", "pacer_id": "12345"}
    -- EU case:    {"ecli": "ECLI:EU:C:2023:123", "celex": "62021CJ0311"}
    -- US statute: {"usc_title": "42", "usc_section": "1983", "public_law": "PL 88-352"}
    -- UK case:    {"neutral_citation": "[2024] UKSC 5", "bailii_id": "..."}
    -- CA case:    {"canlii_id": "2024canlii12345"}
    
    -- Citation data (structured, varies by citation standard)
    citation_data JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {"format": "bluebook", "string": "570 U.S. 529", "volume": 570, "reporter": "U.S.", "page": 529},
    --   {"format": "parallel", "string": "133 S.Ct. 2675"},
    --   {"format": "oscola", "string": "Case C-311/18 Schrems II [2020] ECLI:EU:C:2020:559"}
    -- ]
    
    -- Content
    plain_text TEXT,
    html_content TEXT,
    
    -- Source provenance
    source VARCHAR(50) NOT NULL,                   -- 'courtlistener', 'govinfo', 'eur_lex', 'canlii', 'manual'
    source_id VARCHAR(200),
    source_url VARCHAR(500),
    
    -- Flexible metadata (jurisdiction-specific, document-type-specific)
    metadata JSONB NOT NULL DEFAULT '{}',
    -- US opinion metadata:
    -- {
    --   "judges": ["Roberts, C.J.", "Sotomayor, J."],
    --   "per_curiam": false,
    --   "opinion_type": "majority",
    --   "syllabus": "...",
    --   "nature_of_suit": "Civil Rights",
    --   "cause": "42:1983 Prisoner Civil Rights",
    --   "word_count": 15230
    -- }
    -- EU case metadata:
    -- {
    --   "advocate_general": "Pitruzzella",
    --   "formation": "Grand Chamber",
    --   "eurovoc_concepts": ["6889", "3030"],
    --   "procedure_type": "Reference for a preliminary ruling",
    --   "subject_matter": "Protection of personal data"
    -- }
    -- US statute metadata:
    -- {
    --   "cfr_references": ["28 CFR Part 35"],
    --   "agency": null,
    --   "popular_name": "Civil Rights Act of 1964",
    --   "amendments": [{"date": "1991-11-21", "public_law": "PL 102-166"}]
    -- }
    
    citation_count INTEGER NOT NULL DEFAULT 0,     -- denormalized
    content_hash VARCHAR(64),                      -- SHA-256 for deduplication
    
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_docs_type ON legal_documents(document_type);
CREATE INDEX idx_docs_court ON legal_documents(court_id);
CREATE INDEX idx_docs_jurisdiction ON legal_documents(jurisdiction_code);
CREATE INDEX idx_docs_date ON legal_documents(date_filed);
CREATE INDEX idx_docs_status ON legal_documents(precedential_status);
CREATE INDEX idx_docs_source ON legal_documents(source, source_id);
CREATE INDEX idx_docs_identifiers ON legal_documents USING gin(identifiers);
CREATE INDEX idx_docs_citation_data ON legal_documents USING gin(citation_data);
CREATE INDEX idx_docs_metadata ON legal_documents USING gin(metadata);
CREATE INDEX idx_docs_citation_count ON legal_documents(citation_count DESC);
CREATE INDEX idx_docs_hash ON legal_documents(content_hash);
CREATE INDEX idx_docs_title_trgm ON legal_documents USING gin(title gin_trgm_ops);
```

### Citation Network

```sql
CREATE TABLE citation_links (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    citing_document_id UUID NOT NULL REFERENCES legal_documents(id),
    cited_document_id UUID NOT NULL REFERENCES legal_documents(id),
    depth INTEGER NOT NULL DEFAULT 1,              -- frequency of citation
    treatment VARCHAR(50),                         -- 'positive', 'negative', 'distinguished', 'overruled', 'followed'
    context_text TEXT,                             -- surrounding text where citation appears
    pin_cite VARCHAR(100),                         -- specific page/paragraph
    metadata JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "section_heading": "II. Analysis",
    --   "citing_page": 542,
    --   "quotation": true,
    --   "extracted_by": "eyecite"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(citing_document_id, cited_document_id)
);

CREATE INDEX idx_cite_links_citing ON citation_links(citing_document_id);
CREATE INDEX idx_cite_links_cited ON citation_links(cited_document_id);
CREATE INDEX idx_cite_links_treatment ON citation_links(treatment);
```

### Judges

```sql
CREATE TABLE judges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(500) NOT NULL,
    jurisdiction_code VARCHAR(10),
    is_active BOOLEAN NOT NULL DEFAULT true,
    metadata JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "name_first": "John", "name_last": "Roberts", "name_suffix": "Jr.",
    --   "born_date": "1955-01-27", "gender": "male",
    --   "appointments": [
    --     {"court": "Supreme Court", "position": "Chief Justice", "start": "2005-09-29", "appointer": "George W. Bush"}
    --   ]
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_judges_name_trgm ON judges USING gin(name gin_trgm_ops);
CREATE INDEX idx_judges_jurisdiction ON judges(jurisdiction_code);
CREATE INDEX idx_judges_metadata ON judges USING gin(metadata);
```

### Document-Judge Association

```sql
CREATE TABLE document_judges (
    document_id UUID NOT NULL REFERENCES legal_documents(id),
    judge_id UUID NOT NULL REFERENCES judges(id),
    role VARCHAR(50) NOT NULL DEFAULT 'panel',     -- 'author', 'panel', 'dissent_author', 'concurrence_author'
    PRIMARY KEY (document_id, judge_id, role)
);

CREATE INDEX idx_doc_judges_judge ON document_judges(judge_id);
```

---

## RAG and Vector Search

### Document Chunks

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE document_chunks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID NOT NULL REFERENCES legal_documents(id),
    chunk_index INTEGER NOT NULL,
    chunk_text TEXT NOT NULL,
    token_count INTEGER,
    embedding vector(1536),
    -- Chunk-level metadata for filtered retrieval
    chunk_metadata JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "section": "II.A",
    --   "heading": "Standard of Review",
    --   "page_start": 5,
    --   "page_end": 7,
    --   "contains_holding": true,
    --   "headnote_topics": ["Due Process", "Equal Protection"]
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_chunks_document ON document_chunks(document_id);
CREATE INDEX idx_chunks_embedding ON document_chunks USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);
CREATE INDEX idx_chunks_metadata ON document_chunks USING gin(chunk_metadata);
```

### Hybrid Search View

```sql
-- Materialized view combining semantic and full-text search
CREATE MATERIALIZED VIEW search_documents AS
SELECT
    ld.id,
    ld.document_type,
    ld.title,
    ld.jurisdiction_code,
    ld.date_filed,
    ld.precedential_status,
    ld.citation_count,
    ld.identifiers,
    ld.citation_data,
    to_tsvector('english', coalesce(ld.title, '') || ' ' || coalesce(ld.plain_text, '')) AS body_tsvector,
    ld.court_id
FROM legal_documents ld;

CREATE INDEX idx_search_docs_fts ON search_documents USING gin(body_tsvector);
CREATE INDEX idx_search_docs_jurisdiction ON search_documents(jurisdiction_code);
CREATE INDEX idx_search_docs_date ON search_documents(date_filed);
CREATE INDEX idx_search_docs_type ON search_documents(document_type);
```

---

## User and Research Session Tables

### Organizations

```sql
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(300) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    settings JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "plan": "professional",
    --   "max_users": 25,
    --   "default_jurisdiction": "US",
    --   "citation_format": "bluebook",
    --   "data_residency": "us-east-1",
    --   "sso_provider": "okta",
    --   "sso_domain": "lawfirm.com"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Users

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email VARCHAR(300) NOT NULL UNIQUE,
    name VARCHAR(300) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'researcher',
    preferences JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "default_jurisdiction": "US-CA",
    --   "citation_format": "bluebook",
    --   "theme": "dark",
    --   "notification_email": true
    -- }
    password_hash VARCHAR(200),
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_org ON users(organization_id);
```

### Research Sessions

```sql
CREATE TABLE research_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    matter_name VARCHAR(300),                      -- free-text matter reference
    title VARCHAR(500),
    status VARCHAR(50) NOT NULL DEFAULT 'active',
    session_data JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "jurisdiction_filter": "US-CA",
    --   "date_range": {"from": "2020-01-01", "to": null},
    --   "court_types": ["federal_appellate", "state_supreme"],
    --   "tags": ["employment", "discrimination"],
    --   "pinned_documents": ["uuid1", "uuid2"]
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_user ON research_sessions(user_id);
CREATE INDEX idx_sessions_org ON research_sessions(organization_id);
```

### Research Interactions

```sql
CREATE TABLE research_interactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES research_sessions(id),
    interaction_type VARCHAR(50) NOT NULL,          -- 'query', 'follow_up', 'document_upload', 'brief_draft'
    
    -- Input
    input_text TEXT,                               -- user's question or uploaded text
    input_file_name VARCHAR(300),                  -- if document upload
    
    -- Output
    response_text TEXT,                            -- AI-generated response
    
    -- Validation results
    validation_results JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {"citation": "570 U.S. 529", "valid": true, "matched_document_id": "uuid", "method": "exact_match"},
    --   {"citation": "123 F.3d 456", "valid": false, "method": "not_found", "confidence": 0.0}
    -- ]
    
    -- Retrieval metadata
    retrieval_data JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "model": "claude-sonnet-4-20250514",
    --   "chunks_retrieved": 15,
    --   "chunks_cited": 6,
    --   "latency_ms": 2340,
    --   "tokens_prompt": 8500,
    --   "tokens_completion": 2100,
    --   "citation_accuracy": 0.857
    -- }
    
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_interactions_session ON research_interactions(session_id);
CREATE INDEX idx_interactions_type ON research_interactions(interaction_type);
CREATE INDEX idx_interactions_created ON research_interactions(created_at);
CREATE INDEX idx_interactions_validation ON research_interactions USING gin(validation_results);
```

---

## Regulatory Monitoring Tables

### Monitors

```sql
CREATE TABLE regulatory_monitors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    created_by UUID NOT NULL REFERENCES users(id),
    name VARCHAR(300) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT true,
    last_checked_at TIMESTAMPTZ,
    config JSONB NOT NULL,
    -- {
    --   "sources": ["federal_register", "ca_oal"],
    --   "agencies": ["EPA", "FTC"],
    --   "topics": ["data privacy", "environmental"],
    --   "jurisdictions": ["US", "US-CA"],
    --   "frequency": "daily",
    --   "notify_emails": ["attorney@firm.com"],
    --   "notify_slack_webhook": "https://hooks.slack.com/..."
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_monitors_org ON regulatory_monitors(organization_id);
CREATE INDEX idx_monitors_active ON regulatory_monitors(is_active) WHERE is_active;
CREATE INDEX idx_monitors_config ON regulatory_monitors USING gin(config);
```

### Alerts

```sql
CREATE TABLE regulatory_alerts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    monitor_id UUID NOT NULL REFERENCES regulatory_monitors(id),
    title VARCHAR(500) NOT NULL,
    summary TEXT NOT NULL,
    source_url VARCHAR(500),
    published_date DATE,
    severity VARCHAR(20) NOT NULL DEFAULT 'informational',
    is_read BOOLEAN NOT NULL DEFAULT false,
    alert_data JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "document_number": "2026-12345",
    --   "agency": "Environmental Protection Agency",
    --   "action_type": "Proposed Rule",
    --   "cfr_references": ["40 CFR Part 50"],
    --   "comment_deadline": "2026-07-15",
    --   "affected_statutes": ["42 U.S.C. § 7409"],
    --   "ai_relevance_score": 0.92
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_monitor ON regulatory_alerts(monitor_id);
CREATE INDEX idx_alerts_unread ON regulatory_alerts(monitor_id, is_read) WHERE NOT is_read;
CREATE INDEX idx_alerts_date ON regulatory_alerts(published_date);
CREATE INDEX idx_alerts_data ON regulatory_alerts USING gin(alert_data);
```

---

## Brief Drafting Tables

### Briefs

```sql
CREATE TABLE briefs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    title VARCHAR(500) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'draft',
    brief_config JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "brief_type": "motion_to_dismiss",
    --   "jurisdiction": "US-CA",
    --   "court_id": "uuid",
    --   "citation_format": "bluebook",
    --   "matter_name": "Smith v. Jones",
    --   "filing_deadline": "2026-06-15"
    -- }
    sections JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {
    --     "order": 1,
    --     "heading": "Statement of Facts",
    --     "body": "...",
    --     "is_ai_generated": true,
    --     "source_interaction_id": "uuid",
    --     "citations": [
    --       {"string": "570 U.S. 529, 534", "document_id": "uuid", "validated": true, "pin_cite": "534"}
    --     ]
    --   }
    -- ]
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_briefs_user ON briefs(user_id);
CREATE INDEX idx_briefs_org ON briefs(organization_id);
CREATE INDEX idx_briefs_status ON briefs(status);
```

---

## Example JSONB Queries

### Find all EU cases by a specific Advocate General

```sql
SELECT id, title, date_filed, metadata->>'advocate_general' AS ag
FROM legal_documents
WHERE document_type = 'opinion'
  AND jurisdiction_code LIKE 'EU%'
  AND metadata @> '{"advocate_general": "Pitruzzella"}'
ORDER BY date_filed DESC;
```

### Find all documents with a specific ECLI

```sql
SELECT id, title, identifiers
FROM legal_documents
WHERE identifiers @> '{"ecli": "ECLI:EU:C:2023:123"}';
```

### Find citation validation failures in the last 7 days

```sql
SELECT
    ri.id,
    ri.input_text,
    jsonb_array_elements(ri.validation_results) AS failed_citation
FROM research_interactions ri
WHERE ri.created_at > now() - INTERVAL '7 days'
  AND ri.validation_results @> '[{"valid": false}]';
```

### Find opinions with Bluebook citations matching a volume/reporter

```sql
SELECT id, title, citation_data
FROM legal_documents
WHERE citation_data @> '[{"format": "bluebook", "reporter": "U.S.", "volume": 570}]';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Legal Corpus | 4 | legal_documents (unified), citation_links, judges, document_judges |
| RAG/Search | 1 + 1 MV | document_chunks (with pgvector), search_documents (materialized view) |
| Users and Tenancy | 2 | organizations, users |
| Research Sessions | 2 | research_sessions, research_interactions |
| Regulatory Monitoring | 2 | regulatory_monitors, regulatory_alerts |
| Brief Drafting | 1 | briefs (sections stored as JSONB array) |
| **Total** | **12 tables + 1 materialized view** | |

---

## Key Design Decisions

1. **Unified `legal_documents` table instead of separate opinions/statutes/regulations tables.** The `document_type` column discriminates, while JSONB `metadata` and `identifiers` columns absorb the type-specific and jurisdiction-specific fields. This cuts the corpus table count from 8+ to 4 and makes cross-document-type queries (e.g., "find all documents mentioning this topic in California") trivial.

2. **JSONB `identifiers` column for multi-system identifier lookup.** A single document may have a docket number, ECLI, CanLII ID, BAILII reference, PACER ID, and Bluebook citation. Rather than adding a column for each, the `identifiers` JSONB column stores all of them with GIN indexing for fast `@>` containment queries. Adding a new identifier system (e.g., AustLII) requires no schema migration.

3. **JSONB `citation_data` as an array of citation objects.** One opinion can have multiple citation formats (official reporter, parallel, Westlaw, Lexis, neutral). Storing these as a JSONB array of `{format, string, volume, reporter, page}` objects avoids a separate citations table while keeping citations queryable via GIN index.

4. **Brief sections as JSONB array instead of a separate table.** Brief sections are always loaded, saved, and rendered together as a unit. Storing them as a JSONB array in the `briefs` table eliminates JOINs for the primary use case (load/save a brief) while still allowing JSONB path queries for analytics.

5. **Research interactions combine query, retrieval, and validation in one row.** Instead of three separate tables (queries, retrievals, validations), each interaction is a single row with JSONB columns for validation results and retrieval metadata. This dramatically simplifies the research history UI (one query per row) while keeping all audit data.

6. **12 tables vs. 24 in the normalized model.** The JSONB approach halves the table count by consolidating type-specific and jurisdiction-specific variations into flexible columns. This reduces migration complexity, simplifies the ORM layer, and accelerates development velocity.

7. **Organization settings and user preferences in JSONB.** Plan limits, SSO configuration, default jurisdiction, citation format, and notification preferences are all stored as JSONB. This avoids a separate settings table and makes it trivial to add new configuration options without migrations.

8. **GIN indexes on every JSONB column.** All JSONB columns have GIN indexes to ensure that containment queries (`@>`) perform well even at scale. The trade-off is slightly larger index sizes and slower writes, but legal corpus data is read-heavy (many queries, infrequent updates).
