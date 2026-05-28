# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Legal Research Assistant · Created: 2026-05-12

## Philosophy

This approach recognises that legal research is fundamentally a graph problem. The citation network between opinions is a directed graph where depth of citation, treatment (positive/negative/distinguished/overruled), and authority hierarchy form weighted, typed edges. Jurisdiction hierarchies (trial -> appellate -> supreme) form a tree. Statutory cross-references create another citation web. Judge-court-opinion relationships form a bipartite graph. These graph structures are central to the product's differentiating features: jurisdiction-aware authority ranking, citation network exploration, and influence analysis.

The hybrid architecture uses PostgreSQL relational tables for operational CRUD (user management, research sessions, regulatory monitoring) and vector search (pgvector chunks), while a property graph layer — implemented either as graph tables within PostgreSQL (using recursive CTEs and a `graph_edges` table) or as a dedicated graph database (Neo4j/Apache AGE) — handles relationship-heavy queries. The citation network, authority hierarchy, and precedent analysis all run against the graph layer, while the research workflow and RAG retrieval run against relational tables.

This pattern is used in legal knowledge graph projects like the Italian legislative graph (265 constitutional provisions + 28,000 statutes + 5,700 Supreme Court cases modeled as Neo4j nodes/edges) and Dutch LIDO (case-law-to-legislation linking). Academic research (Arxiv 2406.14935, 2025) has demonstrated that property graph models enable advanced pattern detection in legislative systems that is impractical with flat relational queries.

**Best for:** Products where citation network analysis, authority influence scoring, conflict-of-interest detection, and multi-hop relationship traversal are core features — not just nice-to-haves.

**Trade-offs:**
- Pro: Citation network queries (shortest path, centrality, influence decay, circuit split detection) are orders of magnitude faster than recursive CTEs in PostgreSQL
- Pro: Natural fit for the legal domain: cases, statutes, courts, and judges form a rich, interconnected knowledge graph
- Pro: Graph algorithms (PageRank, betweenness centrality) directly answer "most influential case" and "most authoritative court" questions
- Pro: Multi-hop traversal ("find all cases that cite cases that overruled this case") is trivial in Cypher, painful in SQL
- Con: Operational complexity: two data stores (PostgreSQL + graph) must be kept in sync
- Con: Transaction boundaries span two systems; consistency requires careful coordination
- Con: Graph databases add deployment and infrastructure overhead
- Con: Smaller talent pool: fewer developers are proficient in Cypher/GQL than in SQL
- Con: Graph databases are not ideal for full-text search or vector similarity; still need PostgreSQL for RAG

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| LKIF-Core Ontology | Node types (Norm, Decision, Agent, Document) and edge types (cites, amends, overrules) follow LKIF-Core legal knowledge concepts |
| ECLI / ELI | Graph node properties include ECLI identifiers for cases and ELI URIs for legislation |
| Bluebook Citation | Citation edge properties include Bluebook-formatted strings and pin-cite data |
| Dublin Core (DCMI) | Document node properties follow DCMI vocabulary for metadata |
| ISO 3166-1/2 | Jurisdiction node hierarchy uses ISO 3166 codes |
| RDF / JSON-LD | Graph export capability follows RDF patterns for linked legal data interoperability |
| EuroVoc Thesaurus | Topic nodes use EuroVoc concept codes for EU-sourced documents |
| ISO/IEC GQL (Graph Query Language) | Query patterns align with the emerging ISO/IEC 39075 GQL standard |

---

## Graph Layer: Node and Edge Schema

### Node Types

```
(:Court {
    id: UUID,
    name: "Supreme Court of the United States",
    short_name: "SCOTUS",
    court_type: "federal_supreme",
    jurisdiction_code: "US",
    level: 2,
    is_active: true
})

(:Opinion {
    id: UUID,
    title: "Biden v. Nebraska",
    date_filed: "2023-06-30",
    opinion_type: "majority",
    precedential_status: "published",
    jurisdiction_code: "US",
    citation_strings: ["600 U.S. 477", "143 S.Ct. 2355"],
    ecli: null,
    word_count: 15230,
    content_hash: "sha256:...",
    source: "courtlistener",
    source_id: "cl-12345"
})

(:Statute {
    id: UUID,
    title: "Section 1983 - Civil Rights Act",
    full_citation: "42 U.S.C. § 1983",
    title_number: "42",
    section_number: "1983",
    jurisdiction_code: "US",
    effective_date: "1871-04-20",
    eli_uri: null,
    source: "govinfo"
})

(:Regulation {
    id: UUID,
    title: "National Primary Ambient Air Quality Standards",
    full_citation: "40 CFR § 50.4",
    cfr_title: "40",
    cfr_part: "50",
    cfr_section: "50.4",
    agency: "EPA",
    jurisdiction_code: "US",
    source: "govinfo"
})

(:Judge {
    id: UUID,
    name: "John G. Roberts Jr.",
    name_first: "John",
    name_last: "Roberts",
    is_active: true
})

(:Jurisdiction {
    id: UUID,
    code: "US-CA",
    name: "California",
    country: "US",
    level: "state"
})

(:Topic {
    id: UUID,
    name: "Due Process",
    category: "constitutional_law",
    eurovoc_code: null
})
```

### Edge Types

```
(:Opinion)-[:CITES {
    depth: 3,
    treatment: "positive",
    pin_cite: "534",
    context_text: "As this Court held in...",
    extracted_by: "eyecite",
    discovered_at: "2024-01-15"
}]->(:Opinion)

(:Opinion)-[:CITES_STATUTE {
    depth: 2,
    section_cited: "§ 1983",
    context_text: "Under 42 U.S.C. § 1983..."
}]->(:Statute)

(:Opinion)-[:OVERRULES {
    date: "2023-06-30",
    extent: "full"              -- 'full', 'partial', 'limited'
}]->(:Opinion)

(:Opinion)-[:DISTINGUISHES {
    date: "2024-02-15",
    basis: "factual"            -- 'factual', 'legal', 'procedural'
}]->(:Opinion)

(:Opinion)-[:DECIDED_BY]->(:Court)

(:Opinion)-[:AUTHORED_BY {
    role: "majority"            -- 'majority', 'concurrence', 'dissent'
}]->(:Judge)

(:Court)-[:PARENT_COURT]->(:Court)
-- SCOTUS -> Circuit Courts -> District Courts

(:Court)-[:IN_JURISDICTION]->(:Jurisdiction)

(:Jurisdiction)-[:PARENT_JURISDICTION]->(:Jurisdiction)
-- US-CA -> US

(:Judge)-[:APPOINTED_TO {
    position: "Chief Justice",
    start_date: "2005-09-29",
    end_date: null,
    appointer: "George W. Bush"
}]->(:Court)

(:Opinion)-[:HAS_TOPIC {
    relevance: 0.95
}]->(:Topic)

(:Statute)-[:AMENDED_BY {
    date: "1991-11-21",
    public_law: "PL 102-166"
}]->(:Statute)

(:Regulation)-[:IMPLEMENTS]->(:Statute)

(:Regulation)-[:ISSUED_BY {
    authority: "rulemaking"
}]->(:Agency)
```

---

## Graph Queries (Cypher)

### Find binding authority chain for a jurisdiction

```cypher
// All courts with binding authority over US-CA-CD (Central District of California)
MATCH path = (target:Court {short_name: "CACD"})-[:PARENT_COURT*]->(ancestor:Court)
RETURN [node IN nodes(path) | node.name] AS authority_chain
// Returns: ["Central District of California", "Ninth Circuit", "Supreme Court of the United States"]
```

### Find all cases that overruled cases cited by a specific opinion

```cypher
MATCH (opinion:Opinion {id: $opinionId})-[:CITES]->(cited:Opinion)<-[:OVERRULES]-(overruler:Opinion)
RETURN cited.title AS originally_cited,
       cited.citation_strings[0] AS citation,
       overruler.title AS overruled_by,
       overruler.date_filed AS overruled_date
ORDER BY overruler.date_filed DESC
```

### PageRank-based influence scoring

```cypher
CALL gds.pageRank.stream('citation-graph', {
    relationshipTypes: ['CITES'],
    maxIterations: 20,
    dampingFactor: 0.85
})
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS opinion, score
WHERE opinion.jurisdiction_code = 'US'
  AND opinion.precedential_status = 'published'
RETURN opinion.title, opinion.citation_strings, score
ORDER BY score DESC
LIMIT 50
```

### Detect circuit splits (same statute cited with different outcomes)

```cypher
MATCH (o1:Opinion)-[:CITES_STATUTE]->(statute:Statute)<-[:CITES_STATUTE]-(o2:Opinion)
WHERE o1.jurisdiction_code <> o2.jurisdiction_code
  AND o1.date_filed > date('2020-01-01')
  AND o2.date_filed > date('2020-01-01')
MATCH (o1)-[:DECIDED_BY]->(c1:Court)
MATCH (o2)-[:DECIDED_BY]->(c2:Court)
WHERE c1.level = 1 AND c2.level = 1  -- appellate courts
RETURN statute.full_citation,
       c1.short_name AS court_1, o1.title AS case_1,
       c2.short_name AS court_2, o2.title AS case_2
```

### Find the most-cited case on a topic within a jurisdiction

```cypher
MATCH (opinion:Opinion)-[:HAS_TOPIC]->(topic:Topic {name: "Due Process"})
WHERE opinion.jurisdiction_code STARTS WITH 'US'
  AND opinion.precedential_status = 'published'
WITH opinion, size([(other)-[:CITES]->(opinion) | other]) AS cite_count
RETURN opinion.title, opinion.citation_strings[0], cite_count
ORDER BY cite_count DESC
LIMIT 20
```

### Shortest citation path between two cases

```cypher
MATCH path = shortestPath(
    (a:Opinion {id: $caseAId})-[:CITES*..10]-(b:Opinion {id: $caseBId})
)
RETURN [node IN nodes(path) | node.title] AS path_cases,
       length(path) AS degrees_of_separation
```

---

## Relational Layer: PostgreSQL Tables

### Users and Tenancy (standard relational)

```sql
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(300) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    plan VARCHAR(50) NOT NULL DEFAULT 'free',
    settings JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email VARCHAR(300) NOT NULL UNIQUE,
    name VARCHAR(300) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'researcher',
    preferences JSONB NOT NULL DEFAULT '{}',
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
    title VARCHAR(500),
    matter_reference VARCHAR(300),
    jurisdiction_filter VARCHAR(10),
    status VARCHAR(50) NOT NULL DEFAULT 'active',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_user ON research_sessions(user_id);
CREATE INDEX idx_sessions_org ON research_sessions(organization_id);
```

### Research Queries

```sql
CREATE TABLE research_queries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES research_sessions(id),
    query_text TEXT NOT NULL,
    jurisdiction_filter VARCHAR(10),
    response_text TEXT,
    validation_results JSONB NOT NULL DEFAULT '[]',
    retrieval_metadata JSONB NOT NULL DEFAULT '{}',
    model_name VARCHAR(100),
    latency_ms INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_queries_session ON research_queries(session_id);
CREATE INDEX idx_queries_created ON research_queries(created_at);
```

### RAG Vector Search (PostgreSQL + pgvector)

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE document_chunks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID NOT NULL,                   -- references the Opinion/Statute/Regulation node ID in the graph
    document_type VARCHAR(50) NOT NULL,            -- 'opinion', 'statute', 'regulation'
    jurisdiction_code VARCHAR(10) NOT NULL,
    chunk_index INTEGER NOT NULL,
    chunk_text TEXT NOT NULL,
    token_count INTEGER,
    embedding vector(1536),
    chunk_metadata JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_chunks_node ON document_chunks(graph_node_id);
CREATE INDEX idx_chunks_jurisdiction ON document_chunks(jurisdiction_code);
CREATE INDEX idx_chunks_embedding ON document_chunks
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);
CREATE INDEX idx_chunks_metadata ON document_chunks USING gin(chunk_metadata);
```

### Full-Text Search (PostgreSQL)

```sql
CREATE TABLE search_index (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID NOT NULL,
    document_type VARCHAR(50) NOT NULL,
    title VARCHAR(1000),
    body_tsvector TSVECTOR NOT NULL,
    jurisdiction_code VARCHAR(10),
    date_filed DATE,
    citation_count INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_search_fts ON search_index USING gin(body_tsvector);
CREATE INDEX idx_search_jurisdiction ON search_index(jurisdiction_code);
CREATE INDEX idx_search_date ON search_index(date_filed);
CREATE INDEX idx_search_node ON search_index(graph_node_id);
```

### Regulatory Monitoring

```sql
CREATE TABLE regulatory_monitors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    created_by UUID NOT NULL REFERENCES users(id),
    name VARCHAR(300) NOT NULL,
    config JSONB NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT true,
    last_checked_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_monitor ON regulatory_alerts(monitor_id);
CREATE INDEX idx_alerts_unread ON regulatory_alerts(monitor_id, is_read) WHERE NOT is_read;
```

### Briefs

```sql
CREATE TABLE briefs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    title VARCHAR(500) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'draft',
    brief_config JSONB NOT NULL DEFAULT '{}',
    sections JSONB NOT NULL DEFAULT '[]',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_briefs_user ON briefs(user_id);
CREATE INDEX idx_briefs_org ON briefs(organization_id);
```

---

## PostgreSQL-Only Graph Alternative (Apache AGE or Recursive CTEs)

For teams that want graph query capabilities without a separate graph database, PostgreSQL offers two options:

### Option A: Apache AGE Extension

Apache AGE adds Cypher query support directly to PostgreSQL. The graph data lives in PostgreSQL tables managed by AGE, and Cypher queries run alongside SQL in the same transaction.

```sql
-- Create a graph
SELECT create_graph('legal_graph');

-- Create nodes
SELECT * FROM cypher('legal_graph', $$
    CREATE (:Opinion {
        id: 'uuid-here',
        title: 'Biden v. Nebraska',
        date_filed: '2023-06-30',
        jurisdiction_code: 'US'
    })
$$) AS (v agtype);

-- Query
SELECT * FROM cypher('legal_graph', $$
    MATCH (o:Opinion)-[:CITES*1..3]->(cited:Opinion)
    WHERE o.id = 'uuid-here'
    RETURN cited.title, cited.date_filed
$$) AS (title agtype, date_filed agtype);
```

### Option B: Relational Graph Tables

```sql
-- Generic graph tables within PostgreSQL
CREATE TABLE graph_nodes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    node_type VARCHAR(50) NOT NULL,                -- 'opinion', 'statute', 'court', 'judge', 'topic'
    properties JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE graph_edges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    edge_type VARCHAR(50) NOT NULL,                -- 'cites', 'overrules', 'decided_by', 'parent_court'
    source_id UUID NOT NULL REFERENCES graph_nodes(id),
    target_id UUID NOT NULL REFERENCES graph_nodes(id),
    properties JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_edges_source ON graph_edges(source_id);
CREATE INDEX idx_edges_target ON graph_edges(target_id);
CREATE INDEX idx_edges_type ON graph_edges(edge_type);
CREATE INDEX idx_nodes_type ON graph_nodes(node_type);
CREATE INDEX idx_nodes_properties ON graph_nodes USING gin(properties);
CREATE INDEX idx_edges_properties ON graph_edges USING gin(properties);

-- Recursive CTE for multi-hop citation traversal
WITH RECURSIVE citation_chain AS (
    -- Base case: direct citations from the starting opinion
    SELECT
        e.target_id AS cited_id,
        n.properties->>'title' AS title,
        1 AS depth,
        ARRAY[e.source_id, e.target_id] AS path
    FROM graph_edges e
    JOIN graph_nodes n ON n.id = e.target_id
    WHERE e.source_id = '<<starting_opinion_uuid>>'
      AND e.edge_type = 'cites'

    UNION ALL

    -- Recursive step: follow citations from cited cases
    SELECT
        e.target_id,
        n.properties->>'title',
        cc.depth + 1,
        cc.path || e.target_id
    FROM citation_chain cc
    JOIN graph_edges e ON e.source_id = cc.cited_id AND e.edge_type = 'cites'
    JOIN graph_nodes n ON n.id = e.target_id
    WHERE cc.depth < 3                             -- limit traversal depth
      AND NOT (e.target_id = ANY(cc.path))         -- prevent cycles
)
SELECT cited_id, title, depth
FROM citation_chain
ORDER BY depth, title;
```

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
├──────────────┬────────────────────┬──────────────────────────┤
│  Research    │   Brief Drafting   │   Regulatory Monitoring  │
│  Workflow    │                    │                          │
├──────────────┴────────────────────┴──────────────────────────┤
│                    Query Router                              │
│   "Is this a graph query or a relational/vector query?"     │
├──────────────────────┬───────────────────────────────────────┤
│   Graph Layer        │   Relational Layer (PostgreSQL)       │
│   (Neo4j / AGE)      │                                      │
│                      │   ┌─────────────────────────────┐    │
│   - Citation network │   │ Users, Sessions, Queries    │    │
│   - Authority chains │   │ Monitors, Alerts, Briefs    │    │
│   - Influence scores │   │                             │    │
│   - Circuit splits   │   │ document_chunks (pgvector)  │    │
│   - Topic graphs     │   │ search_index (tsvector)     │    │
│                      │   └─────────────────────────────┘    │
├──────────────────────┴───────────────────────────────────────┤
│                 Sync Service                                 │
│   Keeps graph nodes in sync with PostgreSQL records          │
│   Keeps citation_count denormalized from graph edge count    │
└──────────────────────────────────────────────────────────────┘
```

---

## Table Count Summary

| Category | Tables/Structures | Notes |
|----------|-------------------|-------|
| Graph Layer — Nodes | 7 node types | Opinion, Statute, Regulation, Court, Judge, Jurisdiction, Topic |
| Graph Layer — Edges | 10+ edge types | CITES, OVERRULES, DISTINGUISHES, DECIDED_BY, AUTHORED_BY, PARENT_COURT, IN_JURISDICTION, HAS_TOPIC, CITES_STATUTE, AMENDED_BY, IMPLEMENTS |
| PostgreSQL — Users/Tenancy | 2 | organizations, users |
| PostgreSQL — Research | 2 | research_sessions, research_queries |
| PostgreSQL — RAG/Search | 2 | document_chunks (pgvector), search_index (tsvector) |
| PostgreSQL — Monitoring | 2 | regulatory_monitors, regulatory_alerts |
| PostgreSQL — Briefs | 1 | briefs |
| PostgreSQL — Graph Alt. | 2 (optional) | graph_nodes, graph_edges (if using PostgreSQL-only approach) |
| **Total PostgreSQL** | **11** | Plus 2 optional graph tables if not using Neo4j |

---

## Key Design Decisions

1. **Graph for relationships, PostgreSQL for everything else.** The citation network, authority hierarchy, and topic graph live in the graph layer where traversal queries are efficient. User management, research sessions, RAG vector search, and regulatory monitoring live in PostgreSQL where CRUD operations and full-text search are straightforward. The query router directs each request to the appropriate store.

2. **Dual deployment options: Neo4j or PostgreSQL-only.** The schema supports both a dedicated Neo4j graph database (best performance for graph queries) and a PostgreSQL-only approach using either Apache AGE (Cypher in PostgreSQL) or relational graph tables with recursive CTEs. Teams can start with the PostgreSQL-only approach and migrate to Neo4j when graph query volume justifies the operational complexity.

3. **Graph node IDs match PostgreSQL record IDs.** The `graph_node_id` column in PostgreSQL tables (document_chunks, search_index) references the same UUID used as the node ID in the graph layer. This enables cross-store queries: retrieve chunks via pgvector, then look up their citation network in the graph.

4. **Citation treatment as typed edges, not properties.** Instead of a single CITES edge with a `treatment` property, strong treatment types (OVERRULES, DISTINGUISHES) are separate edge types. This enables Cypher pattern matching like `MATCH (a)-[:OVERRULES]->(b)` without property filtering, which is both more readable and faster for the graph engine.

5. **PageRank and centrality as graph algorithms, not SQL.** The "most influential case" feature uses the graph database's built-in PageRank algorithm (Neo4j GDS library), which runs in-memory on the graph structure. This is orders of magnitude faster than attempting PageRank via recursive SQL on millions of citation edges.

6. **Topic nodes enable semantic clustering.** Topics (Due Process, Equal Protection, First Amendment) are first-class nodes in the graph, linked to opinions via HAS_TOPIC edges with relevance scores. This enables graph queries like "find all cases related to Topic X within 2 citation hops of Case Y" which combine topical and structural similarity.

7. **Sync service maintains consistency.** A dedicated sync service listens for changes in PostgreSQL (new documents ingested, new citations extracted) and updates the graph layer. Conversely, graph-computed metrics (citation_count, influence scores) are written back to PostgreSQL for use in search ranking. Eventual consistency between the two stores is acceptable since legal corpus data changes infrequently.

8. **Circuit split detection is a graph pattern match.** Detecting circuit splits — where two appellate courts interpret the same statute differently — is a graph pattern: two Opinion nodes that both CITE the same Statute node, decided by different Court nodes at the same hierarchy level. This query is natural in Cypher and extremely difficult in flat SQL.
