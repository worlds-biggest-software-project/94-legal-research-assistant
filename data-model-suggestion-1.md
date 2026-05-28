# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Legal Research Assistant · Created: 2026-05-12

## Philosophy

This approach follows the proven architecture established by CourtListener and other mature legal data systems: every distinct concept in the legal domain gets its own table with explicit foreign keys enforcing referential integrity. Courts, dockets, opinion clusters, opinions, citations, statutes, and regulatory documents are all first-class relational entities with well-defined relationships.

The normalized model treats legal data as inherently structured and stable. A court opinion has a known set of metadata fields (date filed, court, docket number, judges, citation string), and those fields rarely change in kind even if values vary. By normalizing aggressively, we get strong data integrity guarantees, straightforward querying via JOINs, and compatibility with the bulk data exports from CourtListener (which uses PostgreSQL COPY TO against normalized tables).

This is the architecture that has been proven at scale: CourtListener manages 9+ million decisions across 2,000+ courts with a normalized PostgreSQL schema. It is the safest, most understood approach and aligns directly with existing open legal data infrastructure.

**Best for:** Teams that want a proven, well-understood architecture with strong data integrity, straightforward SQL querying, and direct compatibility with CourtListener's data model.

**Trade-offs:**
- Pro: Strong referential integrity; every relationship is explicit and enforced
- Pro: Direct alignment with CourtListener's schema makes bulk data ingestion straightforward
- Pro: Standard SQL tooling; no specialised query languages or extensions needed beyond pgvector
- Pro: Well-understood by most developers; easy to hire for
- Con: High table count increases schema complexity and migration overhead
- Con: Multi-jurisdiction metadata variations require either many nullable columns or auxiliary tables
- Con: Adding new entity types or metadata fields requires schema migrations
- Con: Citation network traversal via recursive CTEs is functional but slower than purpose-built graph databases

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Bluebook Citation (21st Ed.) | `citation_string` fields store Bluebook-formatted citations; `volume`, `reporter`, `page` columns parsed for structured lookup |
| ECLI (European Case Law Identifier) | `ecli` column on `opinions` table for EU/international cases; format `ECLI:[country]:[court]:[year]:[id]` |
| Akoma Ntoso / LegalDocML | `document_xml` column stores LegalDocML-formatted legislative text; structural elements mapped to `document_sections` |
| Dublin Core Metadata (DCMI) | Metadata columns (`dc_title`, `dc_date`, `dc_creator`, `dc_subject`) on document tables align with DCMI terms |
| ISO 3166-1/2 | `jurisdiction_code` uses ISO 3166 codes for country and subdivision identification |
| ELI (European Legislation Identifier) | `eli_uri` column on statutes table stores persistent ELI URIs for EU legislation |
| OpenAPI 3.1 | API layer documented with OpenAPI spec; schema mirrors relational structure |
| LKIF-Core Ontology | Entity relationships (norm, agent, document, time) follow LKIF-Core concepts |

---

## Core Legal Corpus Tables

### Courts

```sql
CREATE TABLE courts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(500) NOT NULL,                    -- "Supreme Court of the United States"
    short_name VARCHAR(100) NOT NULL,              -- "SCOTUS"
    abbreviation VARCHAR(50),                      -- "S.Ct."
    court_type VARCHAR(50) NOT NULL,               -- 'federal_appellate', 'state_supreme', 'federal_district', etc.
    jurisdiction_code VARCHAR(10) NOT NULL,         -- ISO 3166: 'US', 'US-CA', 'GB', 'EU'
    parent_court_id UUID REFERENCES courts(id),    -- hierarchical authority chain
    level INTEGER NOT NULL DEFAULT 0,              -- 0=trial, 1=appellate, 2=supreme/highest
    url VARCHAR(500),                              -- court website
    founded_date DATE,
    terminated_date DATE,
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_courts_jurisdiction ON courts(jurisdiction_code);
CREATE INDEX idx_courts_type ON courts(court_type);
CREATE INDEX idx_courts_parent ON courts(parent_court_id);
```

### Dockets

```sql
CREATE TABLE dockets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    court_id UUID NOT NULL REFERENCES courts(id),
    docket_number VARCHAR(200) NOT NULL,           -- "No. 21-1271"
    case_name VARCHAR(1000) NOT NULL,              -- "Biden v. Nebraska"
    case_name_short VARCHAR(300),                  -- "Biden"
    date_filed DATE,
    date_terminated DATE,
    date_last_filing DATE,
    nature_of_suit VARCHAR(200),
    cause VARCHAR(500),
    source VARCHAR(50) NOT NULL DEFAULT 'courtlistener', -- 'courtlistener', 'recap', 'govinfo', 'manual'
    source_id VARCHAR(200),                        -- ID in the source system
    pacer_case_id VARCHAR(100),                    -- PACER system ID if applicable
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dockets_court ON dockets(court_id);
CREATE INDEX idx_dockets_number ON dockets(docket_number);
CREATE INDEX idx_dockets_date_filed ON dockets(date_filed);
CREATE INDEX idx_dockets_source ON dockets(source, source_id);
CREATE INDEX idx_dockets_case_name_trgm ON dockets USING gin(case_name gin_trgm_ops);
```

### Opinion Clusters

```sql
CREATE TABLE opinion_clusters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    docket_id UUID NOT NULL REFERENCES dockets(id),
    date_filed DATE NOT NULL,
    date_filed_is_approximate BOOLEAN NOT NULL DEFAULT false,
    judges VARCHAR(1000),                          -- panel judges as text
    per_curiam BOOLEAN NOT NULL DEFAULT false,
    case_name VARCHAR(1000),
    citation_count INTEGER NOT NULL DEFAULT 0,     -- denormalized count of citing opinions
    precedential_status VARCHAR(50) NOT NULL DEFAULT 'published',
        -- 'published', 'unpublished', 'errata', 'in_chambers', 'relating_to'
    scdb_id VARCHAR(50),                           -- Supreme Court Database ID
    source VARCHAR(50) NOT NULL DEFAULT 'courtlistener',
    source_id VARCHAR(200),
    syllabus TEXT,                                 -- court-provided summary
    headnotes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_clusters_docket ON opinion_clusters(docket_id);
CREATE INDEX idx_clusters_date ON opinion_clusters(date_filed);
CREATE INDEX idx_clusters_status ON opinion_clusters(precedential_status);
CREATE INDEX idx_clusters_citation_count ON opinion_clusters(citation_count DESC);
```

### Opinions

```sql
CREATE TABLE opinions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cluster_id UUID NOT NULL REFERENCES opinion_clusters(id),
    author_id UUID REFERENCES judges(id),
    opinion_type VARCHAR(50) NOT NULL DEFAULT 'majority',
        -- 'majority', 'concurrence', 'dissent', 'per_curiam', 'plurality', 'concurrence_in_part'
    plain_text TEXT,                               -- plain text of opinion
    html TEXT,                                     -- HTML-formatted opinion text
    xml_text TEXT,                                 -- LegalDocML/Akoma Ntoso XML if available
    word_count INTEGER,
    sha1 VARCHAR(40),                              -- content hash for deduplication
    page_count INTEGER,
    download_url VARCHAR(500),                     -- original source URL
    ecli VARCHAR(100),                             -- ECLI identifier for EU cases
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_opinions_cluster ON opinions(cluster_id);
CREATE INDEX idx_opinions_author ON opinions(author_id);
CREATE INDEX idx_opinions_type ON opinions(opinion_type);
CREATE INDEX idx_opinions_sha1 ON opinions(sha1);
```

### Citations

```sql
CREATE TABLE citations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cluster_id UUID NOT NULL REFERENCES opinion_clusters(id),
    citation_type VARCHAR(50) NOT NULL,            -- 'official', 'parallel', 'specialty', 'lexis', 'westlaw', 'neutral'
    volume INTEGER,
    reporter VARCHAR(100) NOT NULL,                -- "U.S.", "F.3d", "S.Ct."
    page INTEGER,
    citation_string VARCHAR(300) NOT NULL,         -- "570 U.S. 529"
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_citations_cluster ON citations(cluster_id);
CREATE INDEX idx_citations_string ON citations(citation_string);
CREATE INDEX idx_citations_reporter ON citations(reporter, volume, page);
```

### Citation Map (Opinion-to-Opinion)

```sql
CREATE TABLE citation_map (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    citing_opinion_id UUID NOT NULL REFERENCES opinions(id),
    cited_opinion_id UUID NOT NULL REFERENCES opinions(id),
    depth INTEGER NOT NULL DEFAULT 1,              -- how many times cited in the opinion
    treatment VARCHAR(50),                         -- 'positive', 'negative', 'distinguished', 'overruled', 'followed', 'neutral'
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(citing_opinion_id, cited_opinion_id)
);

CREATE INDEX idx_citation_map_citing ON citation_map(citing_opinion_id);
CREATE INDEX idx_citation_map_cited ON citation_map(cited_opinion_id);
CREATE INDEX idx_citation_map_treatment ON citation_map(treatment);
```

### Judges

```sql
CREATE TABLE judges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name_first VARCHAR(200),
    name_middle VARCHAR(200),
    name_last VARCHAR(300) NOT NULL,
    name_suffix VARCHAR(50),
    born_date DATE,
    died_date DATE,
    gender VARCHAR(20),
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_judges_name ON judges(name_last, name_first);
```

### Judge-Court Appointments

```sql
CREATE TABLE judge_appointments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    judge_id UUID NOT NULL REFERENCES judges(id),
    court_id UUID NOT NULL REFERENCES courts(id),
    position_type VARCHAR(100) NOT NULL,           -- 'chief_justice', 'associate_justice', 'circuit_judge'
    date_start DATE,
    date_end DATE,
    appointer VARCHAR(300),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_appointments_judge ON judge_appointments(judge_id);
CREATE INDEX idx_appointments_court ON judge_appointments(court_id);
```

---

## Statutory and Regulatory Tables

### Statutes

```sql
CREATE TABLE statutes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title_number VARCHAR(50),                      -- "42" (Title 42 U.S.C.)
    section_number VARCHAR(100),                   -- "1983"
    statute_name VARCHAR(500),                     -- "Section 1983 - Civil Rights Act"
    full_citation VARCHAR(300) NOT NULL,            -- "42 U.S.C. § 1983"
    jurisdiction_code VARCHAR(10) NOT NULL,         -- ISO 3166
    eli_uri VARCHAR(500),                          -- ELI URI for EU legislation
    body_text TEXT,
    effective_date DATE,
    repeal_date DATE,
    source VARCHAR(50) NOT NULL,                   -- 'govinfo', 'eur_lex', 'state_code'
    source_id VARCHAR(200),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_statutes_citation ON statutes(full_citation);
CREATE INDEX idx_statutes_jurisdiction ON statutes(jurisdiction_code);
CREATE INDEX idx_statutes_title ON statutes(title_number, section_number);
```

### Regulations

```sql
CREATE TABLE regulations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cfr_title VARCHAR(50),                         -- "40" (Title 40 CFR)
    cfr_part VARCHAR(100),                         -- "Part 50"
    cfr_section VARCHAR(100),                      -- "50.4"
    regulation_name VARCHAR(500),
    full_citation VARCHAR(300) NOT NULL,
    jurisdiction_code VARCHAR(10) NOT NULL,
    body_text TEXT,
    effective_date DATE,
    agency VARCHAR(300),                           -- "Environmental Protection Agency"
    federal_register_citation VARCHAR(200),         -- "88 FR 12345"
    source VARCHAR(50) NOT NULL DEFAULT 'govinfo',
    source_id VARCHAR(200),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_regulations_citation ON regulations(full_citation);
CREATE INDEX idx_regulations_jurisdiction ON regulations(jurisdiction_code);
CREATE INDEX idx_regulations_agency ON regulations(agency);
```

---

## RAG and Vector Search Tables

### Document Chunks (for RAG retrieval)

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE document_chunks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_type VARCHAR(50) NOT NULL,              -- 'opinion', 'statute', 'regulation'
    source_id UUID NOT NULL,                       -- FK to opinions.id, statutes.id, or regulations.id
    chunk_index INTEGER NOT NULL,                  -- position within the document
    chunk_text TEXT NOT NULL,                      -- the text fragment
    token_count INTEGER,
    embedding vector(1536),                        -- OpenAI ada-002 or equivalent
    metadata_json JSONB,                           -- {page: 5, section: "II.A", headnote: "Due Process"}
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_chunks_source ON document_chunks(source_type, source_id);
CREATE INDEX idx_chunks_embedding ON document_chunks USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);
CREATE INDEX idx_chunks_metadata ON document_chunks USING gin(metadata_json);
```

### Full-Text Search Index

```sql
CREATE TABLE search_index (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_type VARCHAR(50) NOT NULL,
    source_id UUID NOT NULL,
    title VARCHAR(1000),
    body_tsvector TSVECTOR NOT NULL,               -- precomputed tsvector for full-text search
    jurisdiction_code VARCHAR(10),
    date_filed DATE,
    court_id UUID REFERENCES courts(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_search_fts ON search_index USING gin(body_tsvector);
CREATE INDEX idx_search_jurisdiction ON search_index(jurisdiction_code);
CREATE INDEX idx_search_date ON search_index(date_filed);
CREATE INDEX idx_search_source ON search_index(source_type, source_id);
```

---

## Research Session and User Tables

### Organizations (Tenants)

```sql
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(300) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    plan VARCHAR(50) NOT NULL DEFAULT 'free',      -- 'free', 'professional', 'enterprise'
    max_users INTEGER NOT NULL DEFAULT 5,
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
    role VARCHAR(50) NOT NULL DEFAULT 'researcher', -- 'admin', 'researcher', 'viewer'
    password_hash VARCHAR(200),
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_org ON users(organization_id);
CREATE INDEX idx_users_email ON users(email);
```

### Matters

```sql
CREATE TABLE matters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name VARCHAR(300) NOT NULL,
    description TEXT,
    client_name VARCHAR(300),
    status VARCHAR(50) NOT NULL DEFAULT 'active',  -- 'active', 'archived', 'closed'
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_matters_org ON matters(organization_id);
CREATE INDEX idx_matters_status ON matters(status);
```

### Research Sessions

```sql
CREATE TABLE research_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    matter_id UUID REFERENCES matters(id),
    title VARCHAR(500),
    jurisdiction_filter VARCHAR(10),               -- ISO 3166 jurisdiction constraint
    status VARCHAR(50) NOT NULL DEFAULT 'active',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_user ON research_sessions(user_id);
CREATE INDEX idx_sessions_matter ON research_sessions(matter_id);
```

### Research Queries

```sql
CREATE TABLE research_queries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES research_sessions(id),
    query_text TEXT NOT NULL,                      -- user's natural language question
    jurisdiction_filter VARCHAR(10),
    response_text TEXT,                            -- AI-generated response
    response_citations_valid INTEGER DEFAULT 0,    -- count of validated citations
    response_citations_invalid INTEGER DEFAULT 0,  -- count of hallucinated/invalid citations
    model_name VARCHAR(100),                       -- LLM model used
    latency_ms INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_queries_session ON research_queries(session_id);
CREATE INDEX idx_queries_created ON research_queries(created_at);
```

### Retrieved Documents (per query)

```sql
CREATE TABLE query_retrievals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    query_id UUID NOT NULL REFERENCES research_queries(id),
    chunk_id UUID NOT NULL REFERENCES document_chunks(id),
    rank INTEGER NOT NULL,                         -- retrieval rank position
    similarity_score FLOAT,                        -- cosine similarity
    was_cited BOOLEAN NOT NULL DEFAULT false,       -- did the AI cite this in its response?
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_retrievals_query ON query_retrievals(query_id);
CREATE INDEX idx_retrievals_chunk ON query_retrievals(chunk_id);
```

### Citation Validations

```sql
CREATE TABLE citation_validations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    query_id UUID NOT NULL REFERENCES research_queries(id),
    citation_string VARCHAR(300) NOT NULL,         -- the citation as generated by the AI
    matched_citation_id UUID REFERENCES citations(id), -- matched to corpus citation if valid
    matched_opinion_id UUID REFERENCES opinions(id),
    is_valid BOOLEAN NOT NULL,                     -- does this citation exist in the corpus?
    validation_method VARCHAR(50) NOT NULL,         -- 'exact_match', 'fuzzy_match', 'eyecite', 'not_found'
    confidence FLOAT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_validations_query ON citation_validations(query_id);
CREATE INDEX idx_validations_valid ON citation_validations(is_valid);
```

---

## Regulatory Monitoring Tables

### Monitor Configurations

```sql
CREATE TABLE regulatory_monitors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    created_by UUID NOT NULL REFERENCES users(id),
    name VARCHAR(300) NOT NULL,
    source_type VARCHAR(50) NOT NULL,              -- 'federal_register', 'state_docket', 'eur_lex'
    filter_agencies TEXT[],                         -- array of agency names to monitor
    filter_topics TEXT[],                           -- keyword/topic filters
    filter_jurisdictions TEXT[],                    -- ISO 3166 codes
    frequency VARCHAR(20) NOT NULL DEFAULT 'daily', -- 'hourly', 'daily', 'weekly'
    is_active BOOLEAN NOT NULL DEFAULT true,
    last_checked_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_monitors_org ON regulatory_monitors(organization_id);
CREATE INDEX idx_monitors_active ON regulatory_monitors(is_active);
```

### Monitor Alerts

```sql
CREATE TABLE regulatory_alerts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    monitor_id UUID NOT NULL REFERENCES regulatory_monitors(id),
    title VARCHAR(500) NOT NULL,
    summary TEXT NOT NULL,                         -- AI-generated summary of the change
    source_url VARCHAR(500),
    source_document_id VARCHAR(200),               -- Federal Register document number, etc.
    published_date DATE,
    severity VARCHAR(20) NOT NULL DEFAULT 'informational', -- 'critical', 'important', 'informational'
    is_read BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_monitor ON regulatory_alerts(monitor_id);
CREATE INDEX idx_alerts_date ON regulatory_alerts(published_date);
CREATE INDEX idx_alerts_unread ON regulatory_alerts(monitor_id, is_read) WHERE NOT is_read;
```

---

## Brief Drafting Tables

### Briefs

```sql
CREATE TABLE briefs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    matter_id UUID REFERENCES matters(id),
    title VARCHAR(500) NOT NULL,
    brief_type VARCHAR(50),                        -- 'motion', 'response', 'reply', 'memo', 'brief'
    jurisdiction_code VARCHAR(10),
    court_id UUID REFERENCES courts(id),
    status VARCHAR(50) NOT NULL DEFAULT 'draft',   -- 'draft', 'review', 'final'
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_briefs_user ON briefs(user_id);
CREATE INDEX idx_briefs_matter ON briefs(matter_id);
```

### Brief Sections

```sql
CREATE TABLE brief_sections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    brief_id UUID NOT NULL REFERENCES briefs(id),
    section_order INTEGER NOT NULL,
    heading VARCHAR(300),
    body_text TEXT NOT NULL,                       -- AI-generated or user-edited text
    is_ai_generated BOOLEAN NOT NULL DEFAULT true,
    source_query_id UUID REFERENCES research_queries(id), -- which research query generated this
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sections_brief ON brief_sections(brief_id);
```

### Brief Citation References

```sql
CREATE TABLE brief_citations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id UUID NOT NULL REFERENCES brief_sections(id),
    opinion_id UUID REFERENCES opinions(id),
    statute_id UUID REFERENCES statutes(id),
    citation_string VARCHAR(300) NOT NULL,         -- Bluebook-formatted citation
    pin_cite VARCHAR(100),                         -- specific page/paragraph reference
    is_validated BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_brief_cites_section ON brief_citations(section_id);
CREATE INDEX idx_brief_cites_opinion ON brief_citations(opinion_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Legal Corpus | 8 | courts, dockets, opinion_clusters, opinions, citations, citation_map, judges, judge_appointments |
| Statutory/Regulatory Corpus | 2 | statutes, regulations |
| RAG/Search | 2 | document_chunks (with pgvector), search_index (tsvector) |
| Users and Tenancy | 3 | organizations, users, matters |
| Research Sessions | 4 | research_sessions, research_queries, query_retrievals, citation_validations |
| Regulatory Monitoring | 2 | regulatory_monitors, regulatory_alerts |
| Brief Drafting | 3 | briefs, brief_sections, brief_citations |
| **Total** | **24** | |

---

## Key Design Decisions

1. **CourtListener-aligned schema for corpus tables.** The courts/dockets/opinion_clusters/opinions hierarchy directly mirrors CourtListener's proven data model, ensuring that bulk data imports from CourtListener's PostgreSQL COPY TO exports can be loaded with minimal transformation.

2. **Separate citations table from citation_map.** The `citations` table stores the bibliographic citation strings attached to an opinion cluster (e.g., "570 U.S. 529"), while `citation_map` stores the directional graph of which opinions cite which other opinions. This separation mirrors how Eyecite extracts citations (bibliographic lookup) versus how CourtListener builds its citation network (opinion-to-opinion linking).

3. **pgvector for RAG embeddings alongside PostgreSQL full-text search.** The `document_chunks` table uses the pgvector extension with HNSW indexing for semantic similarity search, while the `search_index` table provides traditional PostgreSQL `tsvector` full-text search. Both are needed: semantic search for natural-language queries, keyword search for precise citation or statutory section lookup.

4. **Multi-tenant via organization_id foreign key.** User data, matters, research sessions, and monitors are all scoped to an organization. PostgreSQL Row Level Security (RLS) policies can be applied using `organization_id` to enforce tenant isolation at the database level. The legal corpus tables (opinions, statutes, etc.) are shared across all tenants.

5. **Citation validation as a first-class entity.** Every AI-generated citation is recorded in `citation_validations` with its match status, enabling accuracy metrics (hallucination rate) to be computed per query, per session, and per model version. This directly supports the product's core differentiator: measurable citation accuracy.

6. **Court hierarchy via self-referencing parent_court_id.** The `courts` table supports jurisdiction-aware reasoning by encoding the authority hierarchy (trial -> appellate -> supreme) via `parent_court_id` and `level`. A query for binding authority in the 9th Circuit can traverse this hierarchy to find controlling courts.

7. **Separate tables for statutes and regulations.** While opinions, statutes, and regulations are all "legal documents," their metadata structures differ significantly (CFR title/part/section vs. U.S.C. title/section vs. opinion cluster metadata). Separate tables avoid excessive nullable columns and keep queries clean.

8. **Denormalized citation_count on opinion_clusters.** The `citation_count` field on `opinion_clusters` is denormalized from `citation_map` to enable fast sorting by influence without JOINing the citation graph on every query. This is updated via triggers or batch jobs.
