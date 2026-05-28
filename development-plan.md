# Legal Research Assistant — Development Plan

> Project: Legal Research Assistant (Candidate #94)
> Created: 2026-05-25

---

## Table of Contents

1. [Technology Decisions](#technology-decisions)
2. [Project Structure](#project-structure)
3. [Phase Dependency Graph](#phase-dependency-graph)
4. [Phase 1: Foundation and Legal Corpus Ingestion](#phase-1-foundation-and-legal-corpus-ingestion)
5. [Phase 2: Search Infrastructure](#phase-2-search-infrastructure)
6. [Phase 3: RAG Research Engine](#phase-3-rag-research-engine)
7. [Phase 4: Citation Validation and Citator](#phase-4-citation-validation-and-citator)
8. [Phase 5: Jurisdiction-Aware Reasoning](#phase-5-jurisdiction-aware-reasoning)
9. [Phase 6: Authentication, Multi-Tenancy, and Research Sessions](#phase-6-authentication-multi-tenancy-and-research-sessions)
10. [Phase 7: Brief Drafting Assistant](#phase-7-brief-drafting-assistant)
11. [Phase 8: Statutory and Regulatory Corpus Expansion](#phase-8-statutory-and-regulatory-corpus-expansion)
12. [Phase 9: Regulatory Monitoring Agent](#phase-9-regulatory-monitoring-agent)
13. [Phase 10: API Layer and MCP Server](#phase-10-api-layer-and-mcp-server)
14. [Phase 11: Citation Network Analysis and Graph Layer](#phase-11-citation-network-analysis-and-graph-layer)
15. [Phase 12: Production Hardening and Compliance](#phase-12-production-hardening-and-compliance)
16. [Definition of Done (Global)](#definition-of-done-global)

---

## Technology Decisions

### Data Model: Hybrid Relational + JSONB (Data Model Suggestion 2), augmented with Event Audit Log

**Rationale:** Data Model Suggestion 2 (Hybrid Relational + JSONB) is the recommended foundation for the following reasons:

1. **MVP velocity.** 12 tables vs. 24 (Suggestion 1) means fewer migrations, simpler ORM mappings, and faster time to first working prototype. The unified `legal_documents` table avoids the overhead of managing 8+ corpus tables at the start.
2. **Multi-jurisdiction extensibility.** JSONB `identifiers` and `metadata` columns absorb jurisdiction-specific variations (ECLI, CanLII, BAILII) without schema migrations. This is critical because the project will start with US case law and expand internationally.
3. **CourtListener compatibility preserved.** The relational skeleton (court hierarchy, citation network, document chunks) still aligns with CourtListener's data concepts, enabling straightforward bulk data ingestion from CourtListener's public API and bulk downloads.
4. **Audit trail from Suggestion 3 as an add-on.** Rather than a full event-sourced architecture (high complexity, CQRS overhead), we adopt a targeted audit log table inspired by Suggestion 3 for AI interaction logging. This satisfies EU AI Act Article 12 (automatic event logging) and ABA Model Rule 1.1 (competence auditability) without the operational cost of event sourcing.
5. **Graph layer deferred.** Suggestion 4's graph capabilities (PageRank, circuit split detection, citation path traversal) are Phase 11 work. PostgreSQL recursive CTEs are sufficient for MVP citator functionality. Apache AGE or a dedicated graph database can be introduced when citation network analysis becomes a core product feature.

### Core Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Language** | Python 3.12+ | Dominant language in legal NLP; Eyecite, Juriscraper, and CourtListener tooling are all Python; strong LLM SDK ecosystem |
| **Web Framework** | FastAPI | Async-native, OpenAPI 3.1 spec auto-generation, Pydantic validation, strong typing, high performance |
| **Database** | PostgreSQL 16+ with pgvector, pg_trgm extensions | Proven at scale by CourtListener (9M+ decisions); pgvector for embedding search; JSONB with GIN indexing for flexible metadata; tsvector for full-text search |
| **ORM / Query Builder** | SQLAlchemy 2.x (async) + Alembic | Mature, supports JSONB natively, Alembic for versioned migrations |
| **Vector Embeddings** | text-embedding-3-small (OpenAI) or all-MiniLM-L6-v2 (local) | 1536-dim for cloud; 384-dim for local/self-hosted deployment; configurable per deployment |
| **LLM** | Claude (via Anthropic SDK) with fallback to local models (Llama 3, Mistral) | Claude for hosted SaaS; local models for on-premises deployments with attorney-client privilege constraints |
| **Citation Extraction** | Eyecite (BSD, Python) | 50M+ citations tested; purpose-built for legal citation extraction; maintained by Free Law Project |
| **Court Scraping** | Juriscraper (BSD, Python) | Official CourtListener scraping library; covers 400+ US courts |
| **Task Queue** | Celery + Redis | Corpus ingestion, embedding generation, citation extraction, and regulatory monitoring are all background tasks |
| **Frontend** | Next.js 15 (React) | Server components for SEO, streaming for research responses, strong ecosystem |
| **Authentication** | OIDC (via Auth.js / NextAuth) with OAuth 2.0 + PKCE | Standards-compliant; supports SSO for law firm enterprise deployments |
| **API Documentation** | OpenAPI 3.1 (auto-generated by FastAPI) | Industry standard; enables client SDK generation |
| **Containerisation** | Docker + Docker Compose (dev); Kubernetes (prod) | On-premises deployment target requires containerised architecture |
| **CI/CD** | GitHub Actions | Standard OSS CI/CD; free for public repositories |

### Embedding Strategy

The system supports two embedding modes:

1. **Cloud mode (default):** OpenAI `text-embedding-3-small` (1536 dimensions). Used for the hosted SaaS deployment. Offers best-in-class retrieval quality for the cost.
2. **Local mode (on-premises):** `all-MiniLM-L6-v2` or `nomic-embed-text-v1.5` via sentence-transformers. Runs entirely on local hardware. Required for deployments where queries must not leave the network (attorney-client privilege, GDPR data residency).

The `document_chunks.embedding` column dimension is configurable at deployment time. The embedding model is recorded in chunk metadata for mixed-model corpora.

---

## Project Structure

```
legal-research-assistant/
├── .github/
│   └── workflows/
│       ├── ci.yml                    # lint, type-check, unit tests
│       ├── integration.yml           # integration tests (database, APIs)
│       └── release.yml               # build + publish containers
├── docker/
│   ├── Dockerfile.api                # FastAPI backend
│   ├── Dockerfile.worker             # Celery worker
│   ├── Dockerfile.frontend           # Next.js frontend
│   └── docker-compose.yml            # local development stack
├── alembic/
│   ├── alembic.ini
│   └── versions/                     # versioned schema migrations
├── backend/
│   ├── app/
│   │   ├── main.py                   # FastAPI application entry point
│   │   ├── config.py                 # settings (Pydantic BaseSettings)
│   │   ├── database.py               # async SQLAlchemy engine + session
│   │   ├── models/                   # SQLAlchemy ORM models
│   │   │   ├── court.py
│   │   │   ├── legal_document.py
│   │   │   ├── citation_link.py
│   │   │   ├── judge.py
│   │   │   ├── document_chunk.py
│   │   │   ├── user.py
│   │   │   ├── organization.py
│   │   │   ├── research_session.py
│   │   │   ├── research_interaction.py
│   │   │   ├── brief.py
│   │   │   ├── regulatory_monitor.py
│   │   │   ├── regulatory_alert.py
│   │   │   └── audit_log.py
│   │   ├── schemas/                  # Pydantic request/response schemas
│   │   ├── api/                      # FastAPI routers
│   │   │   ├── search.py
│   │   │   ├── research.py
│   │   │   ├── citations.py
│   │   │   ├── briefs.py
│   │   │   ├── monitors.py
│   │   │   └── admin.py
│   │   ├── services/                 # business logic
│   │   │   ├── rag_engine.py         # retrieval-augmented generation
│   │   │   ├── citation_validator.py # post-generation citation checking
│   │   │   ├── citator.py            # subsequent history / treatment
│   │   │   ├── jurisdiction.py       # authority hierarchy logic
│   │   │   ├── embedding.py          # embedding generation (cloud/local)
│   │   │   ├── search.py             # hybrid search (semantic + keyword)
│   │   │   ├── brief_drafter.py      # brief section generation
│   │   │   └── regulatory_agent.py   # Federal Register monitoring
│   │   ├── ingestion/                # corpus ingestion pipelines
│   │   │   ├── courtlistener.py      # CourtListener bulk + API import
│   │   │   ├── govinfo.py            # GovInfo / Federal Register
│   │   │   ├── chunker.py            # document chunking strategies
│   │   │   └── eyecite_extractor.py  # citation extraction via Eyecite
│   │   ├── mcp/                      # Model Context Protocol server
│   │   │   └── server.py
│   │   └── tasks/                    # Celery task definitions
│   │       ├── ingest.py
│   │       ├── embed.py
│   │       ├── extract_citations.py
│   │       └── monitor_regulatory.py
│   └── tests/
│       ├── unit/
│       ├── integration/
│       └── fixtures/
├── frontend/
│   ├── src/
│   │   ├── app/                      # Next.js App Router
│   │   ├── components/
│   │   └── lib/
│   ├── package.json
│   └── tsconfig.json
├── scripts/
│   ├── seed_courts.py                # seed court hierarchy data
│   ├── import_courtlistener.py       # CLI for bulk import
│   └── benchmark_citations.py        # citation accuracy benchmarking
├── pyproject.toml
├── LICENSE
└── README.md
```

---

## Phase Dependency Graph

```
Phase 1 ──► Phase 2 ──► Phase 3 ──► Phase 4
  (Corpus)   (Search)    (RAG)       (Citator)
                │                       │
                │                       ▼
                │                   Phase 5
                │                   (Jurisdiction)
                │                       │
                ▼                       ▼
            Phase 6 ◄──────────────────┘
            (Auth/Multi-tenant)
                │
        ┌───────┼───────┐
        ▼       ▼       ▼
    Phase 7  Phase 8  Phase 9
    (Briefs) (Statutes)(Reg Mon)
        │       │       │
        └───────┼───────┘
                ▼
            Phase 10
            (API/MCP)
                │
                ▼
            Phase 11
            (Graph/Network)
                │
                ▼
            Phase 12
            (Production)
```

**Critical path:** Phase 1 -> 2 -> 3 -> 4 -> 5 -> 6 (MVP release gate)

**Parallel tracks after Phase 6:** Phases 7, 8, and 9 can proceed in parallel once Phase 6 is complete.

---

## Phase 1: Foundation and Legal Corpus Ingestion

**Goal:** Establish the project skeleton, database schema, and a working pipeline that ingests US case law from CourtListener into the local database.

**Duration estimate:** 3-4 weeks

### Task 1.1: Project Scaffolding

**What:** Create the repository structure, configure tooling (linting, formatting, type checking), and set up CI/CD pipelines.

**Design:**

```python
# pyproject.toml (key sections)
[project]
name = "legal-research-assistant"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.30",
    "sqlalchemy[asyncio]>=2.0",
    "asyncpg>=0.30",
    "alembic>=1.14",
    "pydantic>=2.10",
    "pydantic-settings>=2.6",
    "celery[redis]>=5.4",
    "eyecite>=2.7",
    "httpx>=0.28",
    "pgvector>=0.3",
]

[project.optional-dependencies]
dev = ["pytest>=8.3", "pytest-asyncio>=0.24", "ruff>=0.8", "mypy>=1.13"]
local = ["sentence-transformers>=3.3"]  # for on-premises embedding

# backend/app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str = "postgresql+asyncpg://localhost/legal_research"
    redis_url: str = "redis://localhost:6379/0"
    courtlistener_api_token: str | None = None
    embedding_provider: str = "openai"  # "openai" or "local"
    embedding_model: str = "text-embedding-3-small"
    embedding_dimensions: int = 1536
    llm_provider: str = "anthropic"
    llm_model: str = "claude-sonnet-4-20250514"
    anthropic_api_key: str | None = None

    class Config:
        env_file = ".env"
```

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: pgvector/pgvector:pg16
        env:
          POSTGRES_DB: legal_research_test
          POSTGRES_PASSWORD: test
        ports: ["5432:5432"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -e ".[dev]"
      - run: ruff check .
      - run: mypy backend/
      - run: pytest backend/tests/unit/ -v
      - run: pytest backend/tests/integration/ -v
```

**Testing:**
- Verify `ruff check .` passes with zero warnings on empty project
- Verify `mypy backend/` reports no errors
- Verify `docker compose up` starts PostgreSQL 16 with pgvector extension enabled
- Verify `pytest` discovers and runs a trivial smoke test
- Verify GitHub Actions CI workflow runs green on initial push

### Task 1.2: Database Schema — Core Tables

**What:** Create Alembic migrations for the core legal corpus tables: `courts`, `legal_documents`, `citation_links`, `judges`, `document_judges`.

**Design:**

```python
# backend/app/models/court.py
from sqlalchemy import Column, String, Integer, Boolean, ForeignKey, Index
from sqlalchemy.dialects.postgresql import UUID, JSONB, TIMESTAMP
from sqlalchemy.orm import relationship
import uuid

class Court(Base):
    __tablename__ = "courts"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    name = Column(String(500), nullable=False)
    short_name = Column(String(100), nullable=False)
    court_type = Column(String(50), nullable=False)
    jurisdiction_code = Column(String(10), nullable=False)  # ISO 3166
    parent_court_id = Column(UUID(as_uuid=True), ForeignKey("courts.id"))
    level = Column(Integer, nullable=False, default=0)  # 0=trial, 1=appellate, 2=supreme
    is_active = Column(Boolean, nullable=False, default=True)
    metadata_ = Column("metadata", JSONB, nullable=False, server_default="{}")
    created_at = Column(TIMESTAMP(timezone=True), server_default=func.now())
    updated_at = Column(TIMESTAMP(timezone=True), server_default=func.now(), onupdate=func.now())

    parent_court = relationship("Court", remote_side=[id])

# backend/app/models/legal_document.py
class LegalDocument(Base):
    __tablename__ = "legal_documents"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    document_type = Column(String(50), nullable=False)    # 'opinion', 'statute', 'regulation'
    court_id = Column(UUID(as_uuid=True), ForeignKey("courts.id"))
    jurisdiction_code = Column(String(10), nullable=False)
    title = Column(String(1000), nullable=False)
    date_filed = Column(Date)
    date_effective = Column(Date)
    precedential_status = Column(String(50))
    identifiers = Column(JSONB, nullable=False, server_default="{}")
    citation_data = Column(JSONB, nullable=False, server_default="[]")
    plain_text = Column(Text)
    html_content = Column(Text)
    source = Column(String(50), nullable=False)
    source_id = Column(String(200))
    source_url = Column(String(500))
    metadata_ = Column("metadata", JSONB, nullable=False, server_default="{}")
    citation_count = Column(Integer, nullable=False, default=0)
    content_hash = Column(String(64))
    created_at = Column(TIMESTAMP(timezone=True), server_default=func.now())
    updated_at = Column(TIMESTAMP(timezone=True), server_default=func.now(), onupdate=func.now())
```

**Testing:**
- Run `alembic upgrade head` against an empty database; verify all tables created
- Run `alembic downgrade base` and verify clean rollback
- Insert a sample court hierarchy (SCOTUS -> 9th Circuit -> C.D. Cal.) and verify parent-child relationships via query
- Insert a sample legal document with JSONB identifiers and metadata; verify GIN index is used via `EXPLAIN ANALYZE`
- Verify `pg_trgm` trigram index on `title` supports fuzzy matching with `%` operator
- Verify `pgvector` extension is enabled and the `vector` type is available

### Task 1.3: Court Hierarchy Seed Data

**What:** Create a seed script that populates the `courts` table with US federal courts (Supreme Court, 13 Circuit Courts, 94 District Courts) and state supreme/appellate courts, establishing the `parent_court_id` authority hierarchy.

**Design:**

```python
# scripts/seed_courts.py
FEDERAL_HIERARCHY = {
    "scotus": {
        "name": "Supreme Court of the United States",
        "short_name": "SCOTUS",
        "court_type": "federal_supreme",
        "jurisdiction_code": "US",
        "level": 2,
        "children": [
            {
                "name": "United States Court of Appeals for the First Circuit",
                "short_name": "1st Cir.",
                "court_type": "federal_appellate",
                "jurisdiction_code": "US-01",
                "level": 1,
                "children": [
                    {"name": "District of Massachusetts", "short_name": "D. Mass.",
                     "court_type": "federal_district", "jurisdiction_code": "US-MA", "level": 0},
                    # ... remaining districts
                ]
            },
            # ... all 13 circuits
        ]
    }
}

async def seed_courts(session: AsyncSession):
    """Recursively insert court hierarchy with parent_court_id references."""
    async def insert_court(court_data: dict, parent_id: uuid.UUID | None = None):
        court = Court(
            name=court_data["name"],
            short_name=court_data["short_name"],
            court_type=court_data["court_type"],
            jurisdiction_code=court_data["jurisdiction_code"],
            level=court_data["level"],
            parent_court_id=parent_id,
        )
        session.add(court)
        await session.flush()
        for child in court_data.get("children", []):
            await insert_court(child, court.id)

    await insert_court(FEDERAL_HIERARCHY["scotus"])
    await session.commit()
```

**Testing:**
- Run seed script against empty database; verify 200+ court records created
- Query `SELECT * FROM courts WHERE parent_court_id IS NULL` returns exactly 1 row (SCOTUS)
- Query for 9th Circuit children returns 15 district courts
- Verify `level` values: SCOTUS=2, Circuit Courts=1, District Courts=0
- Re-running the seed script is idempotent (no duplicates)

### Task 1.4: CourtListener Bulk Data Ingestion Pipeline

**What:** Build a pipeline that downloads CourtListener bulk data exports (court opinions as JSON), transforms them to the `legal_documents` schema, and loads them into PostgreSQL.

**Design:**

```python
# backend/app/ingestion/courtlistener.py
import httpx
from eyecite import get_citations

class CourtListenerIngester:
    BULK_DATA_URL = "https://www.courtlistener.com/api/bulk-data/"
    API_BASE = "https://www.courtlistener.com/api/rest/v4/"

    def __init__(self, session: AsyncSession, api_token: str | None = None):
        self.session = session
        self.client = httpx.AsyncClient(
            headers={"Authorization": f"Token {api_token}"} if api_token else {}
        )

    async def ingest_bulk_opinions(self, court_slug: str) -> int:
        """Download and ingest all opinions for a court from bulk data."""
        url = f"{self.BULK_DATA_URL}opinions/{court_slug}.json.gz"
        count = 0
        async with self.client.stream("GET", url) as response:
            for opinion_json in self._stream_json_objects(response):
                doc = self._transform_opinion(opinion_json, court_slug)
                self.session.add(doc)
                count += 1
                if count % 1000 == 0:
                    await self.session.commit()
        await self.session.commit()
        return count

    def _transform_opinion(self, raw: dict, court_slug: str) -> LegalDocument:
        """Map CourtListener opinion JSON to LegalDocument model."""
        citations = []
        for cite in raw.get("citations", []):
            citations.append({
                "format": "bluebook",
                "string": f"{cite['volume']} {cite['reporter']} {cite['page']}",
                "volume": cite["volume"],
                "reporter": cite["reporter"],
                "page": cite["page"],
                "type": cite.get("type", "official"),
            })
        return LegalDocument(
            document_type="opinion",
            jurisdiction_code=self._court_to_jurisdiction(court_slug),
            title=raw.get("case_name", "Unknown"),
            date_filed=raw.get("date_filed"),
            precedential_status=raw.get("precedential_status", "published"),
            identifiers={
                "docket_number": raw.get("docket_number"),
                "courtlistener_id": str(raw.get("id")),
                "pacer_id": raw.get("pacer_case_id"),
            },
            citation_data=citations,
            plain_text=raw.get("plain_text"),
            html_content=raw.get("html_lawbox") or raw.get("html"),
            source="courtlistener",
            source_id=str(raw.get("id")),
            source_url=f"https://www.courtlistener.com/opinion/{raw['id']}/",
            metadata_={
                "judges": raw.get("judges_str"),
                "per_curiam": raw.get("per_curiam", False),
                "opinion_type": raw.get("type", "majority"),
                "word_count": len((raw.get("plain_text") or "").split()),
            },
            content_hash=hashlib.sha256(
                (raw.get("plain_text") or "").encode()
            ).hexdigest(),
        )
```

**Testing:**
- Unit test `_transform_opinion()` with 5 sample CourtListener JSON fixtures covering: majority opinion, per curiam, unpublished, multi-citation, and missing fields
- Integration test: ingest 100 opinions from a test fixture file; verify 100 rows in `legal_documents`
- Verify deduplication: re-ingesting the same 100 opinions produces 0 new rows (matched by `content_hash`)
- Verify JSONB `identifiers` query: `SELECT * FROM legal_documents WHERE identifiers @> '{"courtlistener_id": "12345"}'` returns the correct row
- Verify `citation_data` array: `SELECT * FROM legal_documents WHERE citation_data @> '[{"reporter": "U.S.", "volume": 570}]'` finds the correct opinion
- Performance: ingesting 10,000 opinions completes in under 60 seconds on a local PostgreSQL instance

### Task 1.5: Citation Link Extraction (Eyecite Integration)

**What:** After opinions are ingested, run Eyecite on each opinion's plain text to extract citation references, then resolve them to existing `legal_documents` rows and populate the `citation_links` table.

**Design:**

```python
# backend/app/ingestion/eyecite_extractor.py
from eyecite import get_citations, resolve_citations
from eyecite.models import FullCaseCitation

class CitationExtractor:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def extract_and_link(self, document_id: uuid.UUID) -> int:
        """Extract citations from a document and create citation_links."""
        doc = await self.session.get(LegalDocument, document_id)
        if not doc or not doc.plain_text:
            return 0

        citations = get_citations(doc.plain_text)
        full_citations = [c for c in citations if isinstance(c, FullCaseCitation)]

        link_count = 0
        for cite in full_citations:
            cited_doc = await self._resolve_citation(cite)
            if cited_doc and cited_doc.id != document_id:
                link = CitationLink(
                    citing_document_id=document_id,
                    cited_document_id=cited_doc.id,
                    depth=cite.metadata.parenthetical_count or 1,
                    context_text=cite.matched_text()[:500],
                    pin_cite=str(cite.metadata.pin_cite) if cite.metadata.pin_cite else None,
                    metadata_={
                        "extracted_by": "eyecite",
                        "reporter": cite.groups.get("reporter", ""),
                        "volume": cite.groups.get("volume", ""),
                        "page": cite.groups.get("page", ""),
                    },
                )
                await self.session.merge(link)  # upsert on unique constraint
                link_count += 1

        await self.session.commit()
        return link_count

    async def _resolve_citation(self, cite: FullCaseCitation) -> LegalDocument | None:
        """Look up a citation in the corpus by volume/reporter/page."""
        citation_string = f"{cite.groups['volume']} {cite.groups['reporter']} {cite.groups['page']}"
        result = await self.session.execute(
            select(LegalDocument).where(
                LegalDocument.citation_data.op("@>")(
                    f'[{{"string": "{citation_string}"}}]'
                )
            )
        )
        return result.scalars().first()
```

**Testing:**
- Unit test: feed known opinion text with 5 embedded citations into `get_citations()`; verify 5 `FullCaseCitation` objects returned
- Integration test: ingest 2 opinions where Opinion A cites Opinion B; run citation extraction on A; verify 1 row in `citation_links` with correct `citing_document_id` and `cited_document_id`
- Test unresolvable citation: Opinion cites a case not in the corpus; verify no `citation_link` row created and no error raised
- Test deduplication: running extraction twice on the same document produces the same number of `citation_links` (upsert behavior)
- Test `pin_cite` extraction: Opinion citing "570 U.S. at 534" produces `pin_cite = "534"` on the link

---

## Phase 2: Search Infrastructure

**Goal:** Enable full-text keyword search and semantic (embedding-based) vector search over the ingested case law corpus.

**Duration estimate:** 2-3 weeks

### Task 2.1: Document Chunking Pipeline

**What:** Split ingested opinion text into overlapping chunks suitable for embedding and RAG retrieval. Store chunks in the `document_chunks` table.

**Design:**

```python
# backend/app/ingestion/chunker.py
from typing import Generator

class RecursiveTextChunker:
    """Split legal documents into overlapping chunks, respecting section boundaries."""

    def __init__(self, chunk_size: int = 1000, chunk_overlap: int = 200):
        self.chunk_size = chunk_size
        self.chunk_overlap = chunk_overlap
        self.separators = ["\n\n\n", "\n\n", "\n", ". ", " "]

    def chunk_document(self, text: str, metadata: dict | None = None) -> Generator[dict, None, None]:
        """Yield chunk dicts with text, index, token_count, and metadata."""
        chunks = self._recursive_split(text, self.separators)
        for i, chunk_text in enumerate(chunks):
            yield {
                "chunk_index": i,
                "chunk_text": chunk_text.strip(),
                "token_count": len(chunk_text.split()),  # approximate
                "chunk_metadata": {
                    **(metadata or {}),
                    "char_start": text.index(chunk_text) if chunk_text in text else None,
                    "char_end": (text.index(chunk_text) + len(chunk_text)) if chunk_text in text else None,
                },
            }

    def _recursive_split(self, text: str, separators: list[str]) -> list[str]:
        """Split text recursively using progressively finer separators."""
        if len(text) <= self.chunk_size:
            return [text] if text.strip() else []

        sep = separators[0] if separators else " "
        remaining_seps = separators[1:] if len(separators) > 1 else []
        parts = text.split(sep)

        chunks = []
        current = ""
        for part in parts:
            candidate = current + sep + part if current else part
            if len(candidate) <= self.chunk_size:
                current = candidate
            else:
                if current:
                    chunks.append(current)
                if len(part) > self.chunk_size and remaining_seps:
                    chunks.extend(self._recursive_split(part, remaining_seps))
                else:
                    current = part
        if current:
            chunks.append(current)

        # Add overlap
        return self._add_overlap(chunks)
```

**Testing:**
- Unit test: 3,000-character document split into 3 chunks of ~1,000 chars each with 200-char overlap
- Verify chunk boundaries respect paragraph breaks (never split mid-sentence when possible)
- Verify chunk metadata includes `char_start` and `char_end` positions
- Edge case: document shorter than `chunk_size` produces exactly 1 chunk
- Edge case: empty document produces 0 chunks
- Performance: chunk a 50,000-word opinion in under 100ms

### Task 2.2: Embedding Generation Service

**What:** Generate vector embeddings for each document chunk and store them in `document_chunks.embedding` via pgvector.

**Design:**

```python
# backend/app/services/embedding.py
import openai
from sentence_transformers import SentenceTransformer

class EmbeddingService:
    def __init__(self, settings: Settings):
        self.provider = settings.embedding_provider
        if self.provider == "openai":
            self.client = openai.AsyncOpenAI()
            self.model = settings.embedding_model
        else:
            self.local_model = SentenceTransformer(settings.embedding_model)
        self.dimensions = settings.embedding_dimensions

    async def embed_texts(self, texts: list[str]) -> list[list[float]]:
        """Generate embeddings for a batch of texts."""
        if self.provider == "openai":
            response = await self.client.embeddings.create(
                model=self.model,
                input=texts,
                dimensions=self.dimensions,
            )
            return [item.embedding for item in response.data]
        else:
            embeddings = self.local_model.encode(texts, normalize_embeddings=True)
            return embeddings.tolist()

    async def embed_and_store_chunks(
        self, session: AsyncSession, document_id: uuid.UUID, chunks: list[dict]
    ) -> int:
        """Embed chunks and insert into document_chunks table."""
        texts = [c["chunk_text"] for c in chunks]
        embeddings = await self.embed_texts(texts)

        for chunk_data, embedding in zip(chunks, embeddings):
            chunk = DocumentChunk(
                document_id=document_id,
                chunk_index=chunk_data["chunk_index"],
                chunk_text=chunk_data["chunk_text"],
                token_count=chunk_data["token_count"],
                embedding=embedding,
                chunk_metadata={
                    **chunk_data.get("chunk_metadata", {}),
                    "embedding_model": self.model if self.provider == "openai" else "local",
                },
            )
            session.add(chunk)

        await session.commit()
        return len(chunks)
```

**Testing:**
- Unit test with mocked OpenAI client: verify embedding dimensions match `settings.embedding_dimensions`
- Integration test: embed 10 chunks and store in database; verify `SELECT COUNT(*) FROM document_chunks` returns 10
- Verify HNSW index creation: `EXPLAIN ANALYZE` a cosine similarity query uses the index
- Test local mode: switch to `sentence-transformers` and verify embedding generation works offline
- Test batch size handling: 500 chunks are processed in batches of 100 without API rate errors

### Task 2.3: Hybrid Search Service (Semantic + Keyword)

**What:** Implement a search service that combines pgvector cosine similarity (semantic search) with PostgreSQL tsvector full-text search (keyword search) using reciprocal rank fusion (RRF).

**Design:**

```python
# backend/app/services/search.py
from pgvector.sqlalchemy import Vector

class HybridSearchService:
    def __init__(self, session: AsyncSession, embedding_service: EmbeddingService):
        self.session = session
        self.embedding_service = embedding_service

    async def search(
        self,
        query: str,
        jurisdiction_code: str | None = None,
        date_from: date | None = None,
        date_to: date | None = None,
        limit: int = 20,
        semantic_weight: float = 0.6,
    ) -> list[SearchResult]:
        """Hybrid search combining semantic similarity and keyword matching."""

        # 1. Semantic search via pgvector
        query_embedding = (await self.embedding_service.embed_texts([query]))[0]
        semantic_results = await self._semantic_search(
            query_embedding, jurisdiction_code, date_from, date_to, limit=limit * 2
        )

        # 2. Keyword search via tsvector
        keyword_results = await self._keyword_search(
            query, jurisdiction_code, date_from, date_to, limit=limit * 2
        )

        # 3. Reciprocal Rank Fusion
        fused = self._reciprocal_rank_fusion(
            semantic_results, keyword_results,
            semantic_weight=semantic_weight, k=60
        )
        return fused[:limit]

    async def _semantic_search(self, embedding, jurisdiction, date_from, date_to, limit):
        query = (
            select(
                DocumentChunk.id,
                DocumentChunk.document_id,
                DocumentChunk.chunk_text,
                DocumentChunk.embedding.cosine_distance(embedding).label("distance"),
            )
            .join(LegalDocument, DocumentChunk.document_id == LegalDocument.id)
            .order_by("distance")
            .limit(limit)
        )
        if jurisdiction:
            query = query.where(LegalDocument.jurisdiction_code.startswith(jurisdiction))
        if date_from:
            query = query.where(LegalDocument.date_filed >= date_from)
        if date_to:
            query = query.where(LegalDocument.date_filed <= date_to)
        result = await self.session.execute(query)
        return result.all()

    def _reciprocal_rank_fusion(self, semantic, keyword, semantic_weight, k=60):
        """Combine two ranked lists using RRF scoring."""
        scores = {}
        for rank, item in enumerate(semantic):
            scores[item.document_id] = scores.get(item.document_id, 0) + (
                semantic_weight / (k + rank + 1)
            )
        for rank, item in enumerate(keyword):
            scores[item.document_id] = scores.get(item.document_id, 0) + (
                (1 - semantic_weight) / (k + rank + 1)
            )
        sorted_ids = sorted(scores, key=scores.get, reverse=True)
        return sorted_ids
```

**Testing:**
- Integration test: ingest 50 opinions, embed them; search for "due process equal protection" returns opinions containing those concepts
- Verify jurisdiction filter: searching with `jurisdiction_code="US-CA"` excludes New York cases
- Verify date filter: searching with `date_from=2020-01-01` excludes older cases
- Verify RRF fusion: a document that ranks #1 in semantic and #1 in keyword appears first in fused results
- Verify semantic-only mode (`semantic_weight=1.0`) returns pure vector search results
- Performance: search over 10,000 embedded chunks returns results in under 500ms

### Task 2.4: Search API Endpoint

**What:** Expose the hybrid search service as a FastAPI endpoint with query parameters for jurisdiction, date range, and result limit.

**Design:**

```python
# backend/app/api/search.py
from fastapi import APIRouter, Depends, Query

router = APIRouter(prefix="/api/v1/search", tags=["search"])

@router.get("/", response_model=SearchResponse)
async def search_cases(
    q: str = Query(..., min_length=3, description="Search query"),
    jurisdiction: str | None = Query(None, description="ISO 3166 jurisdiction code"),
    date_from: date | None = Query(None, description="Earliest filing date"),
    date_to: date | None = Query(None, description="Latest filing date"),
    limit: int = Query(20, ge=1, le=100, description="Max results"),
    session: AsyncSession = Depends(get_session),
):
    service = HybridSearchService(session, get_embedding_service())
    results = await service.search(
        query=q,
        jurisdiction_code=jurisdiction,
        date_from=date_from,
        date_to=date_to,
        limit=limit,
    )
    return SearchResponse(query=q, count=len(results), results=results)
```

**Testing:**
- API test: `GET /api/v1/search/?q=due+process` returns 200 with JSON response
- Verify response schema matches `SearchResponse` Pydantic model
- Test validation: `q` shorter than 3 characters returns 422
- Test `limit` bounds: `limit=0` returns 422; `limit=101` returns 422
- Verify OpenAPI spec at `/docs` includes the search endpoint with all parameters documented

---

## Phase 3: RAG Research Engine

**Goal:** Build the core retrieval-augmented generation pipeline: accept a natural-language legal question, retrieve relevant case law chunks, and generate an AI-synthesised answer with inline citations.

**Duration estimate:** 3-4 weeks

### Task 3.1: RAG Pipeline Core

**What:** Implement the end-to-end RAG pipeline: question -> embedding -> retrieve chunks -> construct prompt -> LLM generation -> structured response with citations.

**Design:**

```python
# backend/app/services/rag_engine.py
from anthropic import AsyncAnthropic

class RAGEngine:
    SYSTEM_PROMPT = """You are a legal research assistant. Answer the user's legal 
question using ONLY the provided case law excerpts. For every factual assertion, 
cite the specific case using Bluebook format. If the provided excerpts do not contain 
sufficient information to answer, state that clearly. Do not fabricate or hallucinate 
citations. Every citation must come from the provided excerpts.

IMPORTANT: Structure your response as JSON with the following format:
{
  "analysis": "Your legal analysis text with inline citations...",
  "citations_used": [
    {"string": "570 U.S. 529", "document_id": "uuid", "pin_cite": "534", "proposition": "..."}
  ],
  "confidence": "high|medium|low",
  "caveats": ["Any limitations or qualifications..."]
}"""

    def __init__(self, search_service: HybridSearchService, settings: Settings):
        self.search = search_service
        self.client = AsyncAnthropic(api_key=settings.anthropic_api_key)
        self.model = settings.llm_model

    async def research(self, question: str, jurisdiction: str | None = None) -> RAGResponse:
        """Execute a RAG research query."""
        # 1. Retrieve relevant chunks
        chunks = await self.search.search(
            query=question, jurisdiction_code=jurisdiction, limit=15
        )

        # 2. Build context from retrieved chunks
        context = self._build_context(chunks)

        # 3. Generate response
        response = await self.client.messages.create(
            model=self.model,
            max_tokens=4096,
            system=self.SYSTEM_PROMPT,
            messages=[
                {"role": "user", "content": f"Legal question: {question}\n\nRelevant authorities:\n{context}"}
            ],
        )

        # 4. Parse structured response
        parsed = self._parse_response(response.content[0].text)

        return RAGResponse(
            question=question,
            analysis=parsed["analysis"],
            citations=parsed["citations_used"],
            confidence=parsed["confidence"],
            chunks_retrieved=len(chunks),
            model=self.model,
            latency_ms=response.usage.input_tokens,  # approximate
        )

    def _build_context(self, chunks: list) -> str:
        """Format retrieved chunks as numbered context for the LLM prompt."""
        context_parts = []
        for i, chunk in enumerate(chunks, 1):
            doc = chunk.document
            cite = doc.citation_data[0]["string"] if doc.citation_data else "Unknown citation"
            context_parts.append(
                f"[{i}] {doc.title} ({cite}), {doc.date_filed}\n"
                f"Document ID: {doc.id}\n"
                f"{chunk.chunk_text}\n"
            )
        return "\n---\n".join(context_parts)
```

**Testing:**
- Unit test with mocked LLM: verify prompt includes all 15 retrieved chunks with citation strings
- Unit test: verify system prompt instructs the LLM to cite only from provided excerpts
- Integration test: ask "What is the standard for qualified immunity?" with 50 case opinions ingested; verify response contains at least 2 inline citations
- Test empty corpus: asking a question with zero retrieved chunks returns a low-confidence response stating insufficient data
- Verify response JSON structure: `analysis`, `citations_used`, `confidence`, and `caveats` fields present
- Test jurisdiction filtering: asking about California law with `jurisdiction="US-CA"` retrieves only California-relevant cases

### Task 3.2: Streaming Research Response

**What:** Support server-sent events (SSE) for streaming the RAG response to the frontend, providing real-time feedback during the LLM generation phase.

**Design:**

```python
# backend/app/api/research.py
from fastapi.responses import StreamingResponse

@router.post("/api/v1/research/stream")
async def stream_research(
    request: ResearchRequest,
    session: AsyncSession = Depends(get_session),
):
    engine = RAGEngine(HybridSearchService(session, get_embedding_service()), get_settings())

    async def event_stream():
        # Emit retrieval phase
        chunks = await engine.search.search(
            query=request.question,
            jurisdiction_code=request.jurisdiction,
            limit=15,
        )
        yield f"data: {json.dumps({'phase': 'retrieval', 'chunks_found': len(chunks)})}\n\n"

        # Emit generation phase (streaming from LLM)
        async with engine.client.messages.stream(
            model=engine.model,
            max_tokens=4096,
            system=engine.SYSTEM_PROMPT,
            messages=[{"role": "user", "content": engine._build_prompt(request.question, chunks)}],
        ) as stream:
            async for text in stream.text_stream:
                yield f"data: {json.dumps({'phase': 'generating', 'text': text})}\n\n"

        yield f"data: {json.dumps({'phase': 'complete'})}\n\n"

    return StreamingResponse(event_stream(), media_type="text/event-stream")
```

**Testing:**
- Integration test: POST to `/api/v1/research/stream` and verify SSE events arrive in order: `retrieval` -> `generating` (multiple) -> `complete`
- Verify each SSE chunk is valid JSON with a `phase` field
- Verify the concatenation of all `generating` text chunks forms a complete response
- Test client disconnection: verify server cleans up resources when the client disconnects mid-stream
- Test timeout: requests exceeding 60 seconds are terminated gracefully

### Task 3.3: Research API (Non-Streaming)

**What:** Provide a synchronous JSON endpoint for non-streaming research queries, returning the complete response with citations in a single response body.

**Design:**

```python
# backend/app/api/research.py
@router.post("/api/v1/research", response_model=ResearchResponse)
async def execute_research(
    request: ResearchRequest,
    session: AsyncSession = Depends(get_session),
):
    engine = RAGEngine(
        HybridSearchService(session, get_embedding_service()),
        get_settings(),
    )
    result = await engine.research(
        question=request.question,
        jurisdiction=request.jurisdiction,
    )
    return ResearchResponse(
        question=result.question,
        analysis=result.analysis,
        citations=result.citations,
        confidence=result.confidence,
        chunks_retrieved=result.chunks_retrieved,
        model=result.model,
    )
```

**Testing:**
- POST a legal question; verify 200 response with complete analysis
- Verify every citation in `citations` array has `string`, `document_id`, and `proposition` fields
- Verify `confidence` is one of `"high"`, `"medium"`, `"low"`
- Test with invalid JSON body returns 422 with clear validation error
- Measure latency: median response time under 8 seconds for a 15-chunk retrieval

---

## Phase 4: Citation Validation and Citator

**Goal:** Implement post-generation citation validation (hallucination detection) and basic citator functionality (subsequent treatment tracking).

**Duration estimate:** 2-3 weeks

### Task 4.1: Post-Generation Citation Validator

**What:** After the RAG engine generates a response, validate every cited authority against the corpus. Flag any citation that does not match a document in the database.

**Design:**

```python
# backend/app/services/citation_validator.py
from eyecite import get_citations

class CitationValidator:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def validate_response(self, response_text: str) -> list[CitationValidation]:
        """Extract and validate every citation in an AI-generated response."""
        citations = get_citations(response_text)
        validations = []

        for cite in citations:
            if not isinstance(cite, FullCaseCitation):
                continue
            citation_string = self._format_citation_string(cite)
            matched_doc = await self._lookup(citation_string)

            validations.append(CitationValidation(
                citation_string=citation_string,
                is_valid=matched_doc is not None,
                matched_document_id=matched_doc.id if matched_doc else None,
                validation_method="exact_match" if matched_doc else "not_found",
                confidence=1.0 if matched_doc else 0.0,
            ))

        return validations

    async def _lookup(self, citation_string: str) -> LegalDocument | None:
        """Look up a citation string in the corpus."""
        # Strategy 1: exact match in citation_data JSONB
        result = await self.session.execute(
            select(LegalDocument).where(
                LegalDocument.citation_data.op("@>")(
                    json.dumps([{"string": citation_string}])
                )
            )
        )
        doc = result.scalars().first()
        if doc:
            return doc

        # Strategy 2: fuzzy match by volume/reporter/page
        parts = self._parse_citation_parts(citation_string)
        if parts:
            result = await self.session.execute(
                select(LegalDocument).where(
                    LegalDocument.citation_data.op("@>")(
                        json.dumps([{
                            "volume": parts["volume"],
                            "reporter": parts["reporter"],
                            "page": parts["page"],
                        }])
                    )
                )
            )
            doc = result.scalars().first()
            if doc:
                return doc

        return None
```

**Testing:**
- Test valid citation: "570 U.S. 529" present in corpus returns `is_valid=True` with correct `matched_document_id`
- Test hallucinated citation: "999 F.3d 12345" not in corpus returns `is_valid=False`, `validation_method="not_found"`
- Test fuzzy matching: "570 U. S. 529" (extra space) still matches "570 U.S. 529" in corpus
- Test parallel citation: "133 S.Ct. 2675" matches the same case as "570 U.S. 529" (same opinion cluster)
- Verify validation results are returned for ALL citations in the response, not just the first one
- Performance: validating 20 citations in a single response completes in under 2 seconds

### Task 4.2: Citation Accuracy Metrics

**What:** Track and report citation accuracy statistics: valid/invalid counts per query, per session, and globally. Store metrics in the `research_interactions` table.

**Design:**

```python
# Extend RAGEngine.research() to include validation
async def research_with_validation(self, question, jurisdiction=None):
    result = await self.research(question, jurisdiction)
    validations = await self.validator.validate_response(result.analysis)

    valid = sum(1 for v in validations if v.is_valid)
    invalid = sum(1 for v in validations if not v.is_valid)
    accuracy = valid / (valid + invalid) if (valid + invalid) > 0 else None

    # Store in research_interactions
    interaction = ResearchInteraction(
        session_id=...,
        interaction_type="query",
        input_text=question,
        response_text=result.analysis,
        validation_results=[v.model_dump() for v in validations],
        retrieval_data={
            "model": result.model,
            "chunks_retrieved": result.chunks_retrieved,
            "citations_valid": valid,
            "citations_invalid": invalid,
            "citation_accuracy": accuracy,
        },
    )
    self.session.add(interaction)
    await self.session.commit()

    result.validations = validations
    result.citation_accuracy = accuracy
    return result
```

**Testing:**
- Verify a response with 6 valid and 1 invalid citation reports `citation_accuracy=0.857`
- Verify `validation_results` JSONB in `research_interactions` contains all 7 validation objects
- Query: `SELECT AVG((retrieval_data->>'citation_accuracy')::float) FROM research_interactions WHERE created_at > now() - interval '7 days'` returns a meaningful aggregate
- Test with zero citations: `citation_accuracy` is `null`, not a division-by-zero error

### Task 4.3: Basic Citator (Subsequent Treatment)

**What:** Build a citator service that, given a case citation, returns all subsequent cases that cite it, categorised by treatment (positive, negative, distinguished, overruled, followed).

**Design:**

```python
# backend/app/services/citator.py
class Citator:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def get_citing_cases(self, document_id: uuid.UUID) -> CitatorReport:
        """Get all cases that cite this document, grouped by treatment."""
        result = await self.session.execute(
            select(CitationLink, LegalDocument)
            .join(LegalDocument, CitationLink.citing_document_id == LegalDocument.id)
            .where(CitationLink.cited_document_id == document_id)
            .order_by(LegalDocument.date_filed.desc())
        )
        rows = result.all()

        report = CitatorReport(
            document_id=document_id,
            total_citing=len(rows),
            by_treatment={},
            is_good_law=True,
        )
        for link, doc in rows:
            treatment = link.treatment or "neutral"
            report.by_treatment.setdefault(treatment, []).append(
                CitingCase(
                    document_id=doc.id,
                    title=doc.title,
                    citation=doc.citation_data[0]["string"] if doc.citation_data else None,
                    date_filed=doc.date_filed,
                    treatment=treatment,
                    context_text=link.context_text,
                )
            )
            if treatment in ("overruled", "superseded"):
                report.is_good_law = False

        return report
```

**Testing:**
- Ingest 3 opinions: A (2010), B (2015) cites A positively, C (2020) overrules A; verify citator for A returns 2 citing cases
- Verify `is_good_law=False` when any citing case has treatment "overruled"
- Verify `by_treatment` groups: A has `{"positive": [B], "overruled": [C]}`
- Test case with zero citing cases: returns `total_citing=0`, `is_good_law=True`
- Verify results are ordered by `date_filed` descending (most recent first)

### Task 4.4: Citator API Endpoint

**What:** Expose citator results via API endpoint.

**Design:**

```python
@router.get("/api/v1/citator/{document_id}", response_model=CitatorResponse)
async def get_citator(
    document_id: uuid.UUID,
    treatment: str | None = Query(None, description="Filter by treatment type"),
    session: AsyncSession = Depends(get_session),
):
    citator = Citator(session)
    report = await citator.get_citing_cases(document_id)
    if treatment:
        report.by_treatment = {t: cases for t, cases in report.by_treatment.items() if t == treatment}
    return report
```

**Testing:**
- GET `/api/v1/citator/{id}` returns 200 with `CitatorResponse` schema
- Test treatment filter: `?treatment=negative` returns only negative-treatment citing cases
- Test invalid UUID: returns 404 or empty report
- Verify response includes `is_good_law` boolean flag

---

## Phase 5: Jurisdiction-Aware Reasoning

**Goal:** Teach the RAG engine to understand binding vs. persuasive authority, rank results by jurisdictional relevance, and surface circuit splits.

**Duration estimate:** 2-3 weeks

### Task 5.1: Authority Hierarchy Service

**What:** Build a service that, given a target jurisdiction (e.g., "C.D. Cal."), determines the chain of courts with binding authority and assigns authority weights for result ranking.

**Design:**

```python
# backend/app/services/jurisdiction.py
class AuthorityHierarchyService:
    # Authority weight: higher = more authoritative for the target jurisdiction
    BINDING_WEIGHT = 1.0
    PERSUASIVE_SAME_CIRCUIT = 0.6
    PERSUASIVE_OTHER_CIRCUIT = 0.3
    PERSUASIVE_STATE = 0.2

    def __init__(self, session: AsyncSession):
        self.session = session

    async def get_binding_chain(self, jurisdiction_code: str) -> list[Court]:
        """Return the chain of courts with binding authority, from target up to SCOTUS."""
        # Recursive CTE to walk the parent_court_id chain
        stmt = text("""
            WITH RECURSIVE chain AS (
                SELECT id, name, short_name, court_type, jurisdiction_code, 
                       parent_court_id, level, 0 AS depth
                FROM courts
                WHERE jurisdiction_code = :jurisdiction
                  AND level = (
                      SELECT MIN(level) FROM courts WHERE jurisdiction_code = :jurisdiction
                  )
                UNION ALL
                SELECT c.id, c.name, c.short_name, c.court_type, c.jurisdiction_code,
                       c.parent_court_id, c.level, chain.depth + 1
                FROM courts c
                JOIN chain ON c.id = chain.parent_court_id
            )
            SELECT * FROM chain ORDER BY level ASC
        """)
        result = await self.session.execute(stmt, {"jurisdiction": jurisdiction_code})
        return result.all()

    async def compute_authority_weight(
        self, document: LegalDocument, target_jurisdiction: str
    ) -> float:
        """Compute how authoritative a case is for a given target jurisdiction."""
        binding_chain = await self.get_binding_chain(target_jurisdiction)
        binding_court_ids = {c.id for c in binding_chain}

        if document.court_id in binding_court_ids:
            return self.BINDING_WEIGHT

        doc_court = await self.session.get(Court, document.court_id)
        if doc_court:
            target_circuit = self._get_circuit(target_jurisdiction)
            doc_circuit = self._get_circuit(doc_court.jurisdiction_code)
            if target_circuit and doc_circuit and target_circuit == doc_circuit:
                return self.PERSUASIVE_SAME_CIRCUIT

        return self.PERSUASIVE_OTHER_CIRCUIT
```

**Testing:**
- Verify binding chain for "US-CA" (C.D. Cal.): returns [C.D. Cal., 9th Circuit, SCOTUS]
- Verify SCOTUS opinion gets `BINDING_WEIGHT=1.0` for any US jurisdiction
- Verify 9th Circuit opinion gets `BINDING_WEIGHT=1.0` for C.D. Cal. and `PERSUASIVE_OTHER_CIRCUIT=0.3` for S.D.N.Y.
- Verify a state supreme court opinion gets appropriate weight
- Test unknown jurisdiction code: returns empty binding chain and defaults to `PERSUASIVE_OTHER_CIRCUIT`

### Task 5.2: Jurisdiction-Aware RAG Reranking

**What:** After the initial retrieval, rerank results by combining similarity score with authority weight, so that binding precedent from the user's jurisdiction ranks higher than persuasive authority from other circuits.

**Design:**

```python
# Extend HybridSearchService with jurisdiction-aware reranking
async def search_with_authority(
    self,
    query: str,
    target_jurisdiction: str,
    limit: int = 20,
) -> list[SearchResult]:
    """Search with jurisdiction-aware authority reranking."""
    # 1. Get initial results (2x limit to allow for reranking)
    raw_results = await self.search(query, jurisdiction_code=None, limit=limit * 3)

    # 2. Compute authority weight for each result
    authority_service = AuthorityHierarchyService(self.session)
    scored_results = []
    for result in raw_results:
        weight = await authority_service.compute_authority_weight(
            result.document, target_jurisdiction
        )
        combined_score = (result.similarity_score * 0.5) + (weight * 0.3) + (
            self._recency_score(result.document.date_filed) * 0.2
        )
        scored_results.append((result, combined_score))

    # 3. Sort by combined score
    scored_results.sort(key=lambda x: x[1], reverse=True)
    return [r for r, _ in scored_results[:limit]]

def _recency_score(self, date_filed: date | None) -> float:
    """Score from 0 to 1 based on how recent the case is."""
    if not date_filed:
        return 0.0
    age_years = (date.today() - date_filed).days / 365.25
    return max(0.0, 1.0 - (age_years / 50.0))  # 50-year decay
```

**Testing:**
- Ingest 3 opinions on the same topic: SCOTUS (2020), 9th Cir. (2022), 2nd Cir. (2021); search with jurisdiction "US-CA": SCOTUS and 9th Cir. should outrank 2nd Cir.
- Verify binding precedent always outranks persuasive authority when relevance is comparable
- Verify more recent cases are preferred over older cases (all else equal)
- Test: searching with no jurisdiction returns results ranked by pure similarity (no authority weighting)

### Task 5.3: Inject Authority Context into RAG Prompt

**What:** Enhance the RAG prompt to include jurisdiction context so the LLM understands which cases are binding vs. persuasive for the user's jurisdiction.

**Design:**

```python
# Extend RAGEngine._build_context() to include authority annotations
def _build_context_with_authority(self, chunks, target_jurisdiction):
    context_parts = []
    for i, (chunk, authority_weight) in enumerate(chunks, 1):
        doc = chunk.document
        cite = doc.citation_data[0]["string"] if doc.citation_data else "Unknown"
        authority_label = (
            "BINDING AUTHORITY" if authority_weight >= 0.9
            else "PERSUASIVE (same circuit)" if authority_weight >= 0.5
            else "PERSUASIVE (other jurisdiction)"
        )
        context_parts.append(
            f"[{i}] [{authority_label}] {doc.title} ({cite}), "
            f"{doc.date_filed}, {doc.court.short_name}\n"
            f"Document ID: {doc.id}\n"
            f"{chunk.chunk_text}\n"
        )
    return "\n---\n".join(context_parts)
```

**Testing:**
- Verify binding cases are labeled `[BINDING AUTHORITY]` in the prompt context
- Verify the LLM response preferentially cites binding authority over persuasive authority
- Verify the response explicitly notes when it is relying on persuasive authority

---

## Phase 6: Authentication, Multi-Tenancy, and Research Sessions

**Goal:** Add user authentication, organisation-level multi-tenancy, and persistent research sessions so users can save and revisit their research history.

**Duration estimate:** 3-4 weeks

### Task 6.1: User and Organisation Models

**What:** Create the `organizations` and `users` tables, implement registration and authentication via OIDC/OAuth 2.0.

**Design:**

```python
# backend/app/models/user.py
class Organization(Base):
    __tablename__ = "organizations"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    name = Column(String(300), nullable=False)
    slug = Column(String(100), nullable=False, unique=True)
    settings = Column(JSONB, nullable=False, server_default="{}")
    created_at = Column(TIMESTAMP(timezone=True), server_default=func.now())
    updated_at = Column(TIMESTAMP(timezone=True), server_default=func.now())

class User(Base):
    __tablename__ = "users"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    organization_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"), nullable=False)
    email = Column(String(300), nullable=False, unique=True)
    name = Column(String(300), nullable=False)
    role = Column(String(50), nullable=False, default="researcher")
    preferences = Column(JSONB, nullable=False, server_default="{}")
    password_hash = Column(String(200))
    last_login_at = Column(TIMESTAMP(timezone=True))

# backend/app/api/auth.py
@router.post("/api/v1/auth/register")
async def register(request: RegisterRequest, session: AsyncSession = Depends(get_session)):
    org = Organization(name=request.organization_name, slug=slugify(request.organization_name))
    session.add(org)
    await session.flush()
    user = User(
        organization_id=org.id,
        email=request.email,
        name=request.name,
        role="admin",
        password_hash=hash_password(request.password),
    )
    session.add(user)
    await session.commit()
    token = create_jwt(user)
    return {"access_token": token, "token_type": "bearer"}
```

**Testing:**
- Register a new user; verify `organizations` and `users` rows created
- Login with correct credentials; verify JWT returned
- Login with incorrect password; verify 401 response
- Verify JWT contains `user_id`, `organization_id`, and `role` claims
- Verify duplicate email registration returns 409 Conflict
- Verify organisation slug uniqueness constraint

### Task 6.2: Row-Level Security and Tenant Isolation

**What:** Implement tenant isolation so that research sessions, briefs, and monitors belonging to one organisation are invisible to another.

**Design:**

```python
# Middleware that injects organization_id filter on every query
class TenantMiddleware:
    async def __call__(self, request: Request, call_next):
        user = get_current_user(request)
        if user:
            request.state.organization_id = user.organization_id
        return await call_next(request)

# Service layer: all queries scoped to organization
async def get_user_sessions(session: AsyncSession, user: User) -> list[ResearchSession]:
    result = await session.execute(
        select(ResearchSession)
        .where(ResearchSession.organization_id == user.organization_id)
        .where(ResearchSession.user_id == user.id)
        .order_by(ResearchSession.updated_at.desc())
    )
    return result.scalars().all()
```

**Testing:**
- Create 2 organisations with 1 user each; User A creates a research session; User B queries sessions and sees 0 results
- Verify direct API access to another org's session returns 404 (not 403, to avoid information leakage)
- Verify organisation admins can see all sessions within their org
- Test PostgreSQL RLS policies if enabled: direct SQL as one tenant cannot see another's data

### Task 6.3: Research Sessions and History

**What:** Implement research session management: create, list, update, and archive sessions. Each session groups related queries and tracks cumulative citation accuracy.

**Design:**

```python
# backend/app/api/research.py
@router.post("/api/v1/sessions", response_model=SessionResponse)
async def create_session(
    request: CreateSessionRequest,
    user: User = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    research_session = ResearchSession(
        user_id=user.id,
        organization_id=user.organization_id,
        title=request.title,
        matter_name=request.matter_name,
        session_data={
            "jurisdiction_filter": request.jurisdiction,
            "tags": request.tags or [],
        },
    )
    session.add(research_session)
    await session.commit()
    return research_session

@router.get("/api/v1/sessions", response_model=list[SessionSummary])
async def list_sessions(
    status: str = Query("active"),
    user: User = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    result = await session.execute(
        select(ResearchSession)
        .where(ResearchSession.user_id == user.id)
        .where(ResearchSession.status == status)
        .order_by(ResearchSession.updated_at.desc())
    )
    return result.scalars().all()

@router.post("/api/v1/sessions/{session_id}/query", response_model=ResearchResponse)
async def query_in_session(
    session_id: uuid.UUID,
    request: ResearchRequest,
    user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_session),
):
    # Verify session belongs to user
    research_session = await db.get(ResearchSession, session_id)
    if not research_session or research_session.user_id != user.id:
        raise HTTPException(404)

    # Execute RAG query and store interaction
    engine = RAGEngine(...)
    result = await engine.research_with_validation(request.question, request.jurisdiction)

    interaction = ResearchInteraction(
        session_id=session_id,
        interaction_type="query",
        input_text=request.question,
        response_text=result.analysis,
        validation_results=[v.model_dump() for v in result.validations],
        retrieval_data={...},
    )
    db.add(interaction)
    await db.commit()

    return result
```

**Testing:**
- Create a session; verify session appears in list
- Execute 3 queries within a session; verify all 3 interactions stored and retrievable
- Archive a session; verify it no longer appears in `status=active` list but appears in `status=archived`
- Verify session includes cumulative `citation_accuracy` across all queries
- Verify session `updated_at` is bumped on each new query

### Task 6.4: Audit Log Table

**What:** Create an append-only audit log table that records every AI interaction, citation validation, and user action for EU AI Act and ABA Rule 1.1 compliance.

**Design:**

```python
# backend/app/models/audit_log.py
class AuditLog(Base):
    __tablename__ = "audit_log"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    event_type = Column(String(100), nullable=False)  # 'query_executed', 'citation_validated', etc.
    actor_id = Column(UUID(as_uuid=True), ForeignKey("users.id"))
    organization_id = Column(UUID(as_uuid=True), ForeignKey("organizations.id"))
    resource_type = Column(String(50))     # 'research_session', 'brief', 'monitor'
    resource_id = Column(UUID(as_uuid=True))
    payload = Column(JSONB, nullable=False)
    checksum = Column(String(64), nullable=False)  # SHA-256 of payload
    created_at = Column(TIMESTAMP(timezone=True), server_default=func.now())

    __table_args__ = (
        Index("idx_audit_event", "event_type"),
        Index("idx_audit_actor", "actor_id"),
        Index("idx_audit_resource", "resource_type", "resource_id"),
        Index("idx_audit_created", "created_at"),
    )
```

**Testing:**
- Execute a research query; verify an audit log entry with `event_type="query_executed"` is created
- Verify `checksum` is a SHA-256 hash of the `payload` JSONB
- Verify audit log table has no UPDATE or DELETE triggers (append-only)
- Query audit log for a user's last 30 days of activity; verify chronological ordering
- Verify payload contains full query text, model name, citation count, and accuracy

---

## Phase 7: Brief Drafting Assistant

**Goal:** Enable users to generate draft brief sections with inline, validated citations, and export as Word documents with Bluebook formatting.

**Duration estimate:** 3-4 weeks

### Task 7.1: Brief CRUD Operations

**What:** Create the `briefs` table and API endpoints for creating, listing, updating, and deleting briefs.

**Design:**

```python
@router.post("/api/v1/briefs", response_model=BriefResponse)
async def create_brief(
    request: CreateBriefRequest,
    user: User = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    brief = Brief(
        user_id=user.id,
        organization_id=user.organization_id,
        title=request.title,
        status="draft",
        brief_config={
            "brief_type": request.brief_type,
            "jurisdiction": request.jurisdiction,
            "citation_format": request.citation_format or "bluebook",
            "matter_name": request.matter_name,
        },
        sections=[],
    )
    session.add(brief)
    await session.commit()
    return brief
```

**Testing:**
- Create a brief; verify it appears in the user's brief list
- Update a brief title; verify the change persists
- Delete a draft brief; verify removal
- Verify a user cannot access another organisation's briefs

### Task 7.2: AI Section Drafting

**What:** Generate a draft brief section for a specified legal argument, using the RAG engine to retrieve and cite relevant authorities.

**Design:**

```python
# backend/app/services/brief_drafter.py
class BriefDrafter:
    DRAFTING_PROMPT = """You are a legal brief drafting assistant. Draft a section
for a legal brief arguing the following position. Use ONLY the provided authorities.
Every legal assertion must be supported by a citation in Bluebook format. Include
pin cites (specific page references) where the source text supports them.

Output as JSON:
{
  "heading": "Section heading",
  "body": "The drafted section text with inline citations...",
  "citations": [
    {"string": "570 U.S. 529, 534", "document_id": "uuid", "pin_cite": "534",
     "proposition": "What this citation supports"}
  ]
}"""

    async def draft_section(
        self, brief_id: uuid.UUID, argument: str, jurisdiction: str
    ) -> BriefSection:
        # 1. Retrieve relevant authorities
        chunks = await self.search.search_with_authority(
            query=argument, target_jurisdiction=jurisdiction, limit=15
        )

        # 2. Generate draft via LLM
        context = self._build_brief_context(chunks)
        response = await self.llm.messages.create(
            model=self.model,
            system=self.DRAFTING_PROMPT,
            messages=[{"role": "user", "content": f"Argument: {argument}\n\nAuthorities:\n{context}"}],
        )

        # 3. Validate citations
        parsed = json.loads(response.content[0].text)
        validations = await self.validator.validate_response(parsed["body"])

        # 4. Append to brief sections JSONB
        section = {
            "order": await self._next_section_order(brief_id),
            "heading": parsed["heading"],
            "body": parsed["body"],
            "is_ai_generated": True,
            "citations": parsed["citations"],
            "validations": [v.model_dump() for v in validations],
        }
        await self._append_section(brief_id, section)
        return section
```

**Testing:**
- Draft a section on "qualified immunity standard"; verify output contains heading, body, and at least 2 citations
- Verify every citation in the drafted section passes validation against the corpus
- Verify pin cites reference specific page numbers within the cited opinion
- Test drafting with an empty corpus: returns a section with a caveat about insufficient authorities
- Verify the section is appended to the brief's `sections` JSONB array

### Task 7.3: Word Document Export

**What:** Export a completed brief as a .docx file with Bluebook-formatted citations, proper headings, and standard legal brief formatting.

**Design:**

```python
# backend/app/services/brief_exporter.py
from docx import Document
from docx.shared import Pt, Inches

class BriefExporter:
    def export_to_docx(self, brief: Brief) -> bytes:
        doc = Document()
        style = doc.styles["Normal"]
        style.font.name = "Times New Roman"
        style.font.size = Pt(12)

        # Title
        doc.add_heading(brief.title, level=0)

        # Sections
        for section in brief.sections:
            doc.add_heading(section["heading"], level=1)
            self._add_paragraph_with_citations(doc, section["body"])

        # Table of Authorities
        doc.add_page_break()
        doc.add_heading("TABLE OF AUTHORITIES", level=1)
        self._add_table_of_authorities(doc, brief)

        buffer = BytesIO()
        doc.save(buffer)
        return buffer.getvalue()
```

**Testing:**
- Export a brief with 3 sections; verify the .docx opens in Word/LibreOffice without corruption
- Verify font is Times New Roman 12pt
- Verify section headings are formatted as headings
- Verify Table of Authorities lists all cited cases alphabetically
- Verify Bluebook citation formatting (italics on case names, proper spacing)

---

## Phase 8: Statutory and Regulatory Corpus Expansion

**Goal:** Extend the corpus beyond case law to include federal statutes (US Code via GovInfo) and regulations (Code of Federal Regulations), enabling research that spans cases, statutes, and regulations.

**Duration estimate:** 3-4 weeks

### Task 8.1: GovInfo US Code Ingestion

**What:** Build an ingestion pipeline for the United States Code from GovInfo's bulk XML data. Parse USLM XML into `legal_documents` rows with `document_type="statute"`.

**Design:**

```python
# backend/app/ingestion/govinfo.py
class GovInfoIngester:
    BULK_URL = "https://www.govinfo.gov/bulkdata/USCODE"

    async def ingest_usc_title(self, title_number: str) -> int:
        """Ingest all sections of a US Code title from GovInfo XML."""
        xml_url = f"{self.BULK_URL}/{title_number}/xml"
        async with self.client.stream("GET", xml_url) as response:
            tree = etree.parse(BytesIO(await response.aread()))

        sections = tree.findall(".//section")
        count = 0
        for section in sections:
            doc = LegalDocument(
                document_type="statute",
                jurisdiction_code="US",
                title=f"{title_number} U.S.C. {self._get_section_number(section)}",
                date_effective=self._get_effective_date(section),
                identifiers={
                    "usc_title": title_number,
                    "usc_section": self._get_section_number(section),
                    "govinfo_id": section.get("identifier"),
                },
                citation_data=[{
                    "format": "bluebook",
                    "string": f"{title_number} U.S.C. § {self._get_section_number(section)}",
                }],
                plain_text=self._extract_text(section),
                source="govinfo",
                source_id=section.get("identifier"),
                metadata_={
                    "popular_name": self._get_popular_name(section),
                    "source_credit": self._get_source_credit(section),
                },
            )
            self.session.add(doc)
            count += 1

        await self.session.commit()
        return count
```

**Testing:**
- Ingest Title 42 (Public Health and Welfare); verify Section 1983 is present as a `legal_documents` row
- Verify `citation_data` contains "42 U.S.C. section 1983" in Bluebook format
- Verify `identifiers` JSONB contains `usc_title` and `usc_section` fields
- Search for "civil rights Section 1983" via hybrid search; verify the statute appears in results alongside case law
- Verify deduplication: re-ingesting the same title produces no duplicates

### Task 8.2: Code of Federal Regulations Ingestion

**What:** Ingest CFR data from GovInfo/Federal Register bulk XML into `legal_documents` with `document_type="regulation"`.

**Design:**

```python
async def ingest_cfr_title(self, cfr_title: str) -> int:
    """Ingest all parts/sections of a CFR title."""
    xml_url = f"https://www.govinfo.gov/bulkdata/CFR/{cfr_title}/xml"
    # Similar pattern to USC ingestion with CFR-specific metadata
    ...
```

**Testing:**
- Ingest 40 CFR (EPA regulations); verify Part 50 sections are present
- Verify `identifiers` contains `cfr_title`, `cfr_part`, `cfr_section`
- Verify `metadata` includes `agency` field
- Cross-reference: search for "air quality standards" returns both case law and 40 CFR regulations

### Task 8.3: Cross-Reference Linking (Cases to Statutes)

**What:** Extend the citation extractor to detect statutory citations (e.g., "42 U.S.C. section 1983") in case opinions and create `citation_links` between opinions and statutes.

**Design:**

```python
# Extend eyecite_extractor.py to handle statutory citations
from eyecite.models import FullLawCitation

async def extract_statutory_citations(self, document_id: uuid.UUID) -> int:
    doc = await self.session.get(LegalDocument, document_id)
    citations = get_citations(doc.plain_text)
    law_citations = [c for c in citations if isinstance(c, FullLawCitation)]

    count = 0
    for cite in law_citations:
        statute = await self._resolve_statutory_citation(cite)
        if statute:
            link = CitationLink(
                citing_document_id=document_id,
                cited_document_id=statute.id,
                metadata_={"citation_type": "statutory", "extracted_by": "eyecite"},
            )
            await self.session.merge(link)
            count += 1
    await self.session.commit()
    return count
```

**Testing:**
- Opinion citing "42 U.S.C. section 1983" creates a `citation_link` to the Section 1983 statute document
- Verify statutory citations are distinguishable from case-to-case citations in `citation_links.metadata`
- Verify the citator for a statute returns all opinions that cite it

---

## Phase 9: Regulatory Monitoring Agent

**Goal:** Build a background agent that monitors the Federal Register for regulatory changes and generates AI-summarised alerts for configured monitors.

**Duration estimate:** 3-4 weeks

### Task 9.1: Regulatory Monitor Configuration

**What:** CRUD endpoints for creating and managing regulatory monitors (what agencies, topics, and jurisdictions to watch).

**Design:**

```python
@router.post("/api/v1/monitors", response_model=MonitorResponse)
async def create_monitor(
    request: CreateMonitorRequest,
    user: User = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    monitor = RegulatoryMonitor(
        organization_id=user.organization_id,
        created_by=user.id,
        name=request.name,
        config={
            "sources": request.sources,  # ["federal_register"]
            "agencies": request.agencies,  # ["EPA", "FTC"]
            "topics": request.topics,
            "jurisdictions": request.jurisdictions,
            "frequency": request.frequency,
        },
    )
    session.add(monitor)
    await session.commit()
    return monitor
```

**Testing:**
- Create a monitor for EPA regulatory changes; verify it persists
- List monitors for an organisation; verify the new monitor appears
- Update monitor configuration; verify changes persist
- Deactivate a monitor; verify `is_active=False`

### Task 9.2: Federal Register Polling Service

**What:** A Celery periodic task that queries the Federal Register API for new documents matching configured monitors and generates alerts.

**Design:**

```python
# backend/app/tasks/monitor_regulatory.py
from celery import shared_task

FEDERAL_REGISTER_API = "https://www.federalregister.gov/api/v1/documents.json"

@shared_task
def check_regulatory_monitors():
    """Periodic task: check all active monitors for new Federal Register entries."""
    monitors = get_active_monitors()
    for monitor in monitors:
        new_docs = fetch_federal_register(
            agencies=monitor.config.get("agencies", []),
            topics=monitor.config.get("topics", []),
            since=monitor.last_checked_at,
        )
        for doc in new_docs:
            summary = generate_ai_summary(doc)
            create_alert(
                monitor_id=monitor.id,
                title=doc["title"],
                summary=summary,
                source_url=doc["html_url"],
                published_date=doc["publication_date"],
                alert_data={
                    "document_number": doc["document_number"],
                    "agency": doc["agencies"][0]["name"] if doc["agencies"] else None,
                    "action_type": doc["type"],
                    "cfr_references": doc.get("cfr_references", []),
                },
            )
        update_last_checked(monitor.id)

def fetch_federal_register(agencies, topics, since) -> list[dict]:
    params = {
        "conditions[agencies][]": agencies,
        "conditions[term]": " OR ".join(topics) if topics else None,
        "conditions[publication_date][gte]": since.isoformat() if since else None,
        "per_page": 50,
        "order": "newest",
    }
    response = httpx.get(FEDERAL_REGISTER_API, params=params)
    return response.json().get("results", [])
```

**Testing:**
- Mock Federal Register API; verify polling task creates alerts for matching documents
- Verify `last_checked_at` is updated after each poll
- Verify no duplicate alerts for the same Federal Register document number
- Test with no matching documents: no alerts created, `last_checked_at` still updated
- Test AI summary generation: verify summary is a coherent paragraph describing the regulatory change

### Task 9.3: Alert Notification and API

**What:** API endpoints to list, read, and dismiss alerts. Email notification for critical alerts.

**Design:**

```python
@router.get("/api/v1/monitors/{monitor_id}/alerts", response_model=list[AlertResponse])
async def list_alerts(
    monitor_id: uuid.UUID,
    unread_only: bool = Query(False),
    user: User = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    query = select(RegulatoryAlert).where(RegulatoryAlert.monitor_id == monitor_id)
    if unread_only:
        query = query.where(RegulatoryAlert.is_read == False)
    query = query.order_by(RegulatoryAlert.published_date.desc())
    result = await session.execute(query)
    return result.scalars().all()

@router.patch("/api/v1/alerts/{alert_id}/read")
async def mark_read(alert_id: uuid.UUID, session: AsyncSession = Depends(get_session)):
    alert = await session.get(RegulatoryAlert, alert_id)
    alert.is_read = True
    await session.commit()
```

**Testing:**
- List alerts for a monitor; verify chronological ordering
- Filter by `unread_only=true`; verify only unread alerts returned
- Mark an alert as read; verify `is_read=True` on subsequent query
- Verify unread alert count badge: `SELECT COUNT(*) FROM regulatory_alerts WHERE monitor_id=X AND NOT is_read`

---

## Phase 10: API Layer and MCP Server

**Goal:** Publish a public API with OpenAPI 3.1 documentation and build an MCP server so the legal research assistant can be used as a tool by LLM agents (Claude, GPT, etc.).

**Duration estimate:** 2-3 weeks

### Task 10.1: Public API Finalization

**What:** Consolidate all API endpoints under a versioned `/api/v1/` prefix, add rate limiting, and generate the OpenAPI 3.1 specification.

**Design:**

```python
# backend/app/main.py
from fastapi import FastAPI
from slowapi import Limiter

app = FastAPI(
    title="Legal Research Assistant API",
    version="1.0.0",
    description="AI-native legal research with grounded citations",
)

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter

app.include_router(search_router)      # /api/v1/search
app.include_router(research_router)    # /api/v1/research
app.include_router(citator_router)     # /api/v1/citator
app.include_router(briefs_router)      # /api/v1/briefs
app.include_router(monitors_router)    # /api/v1/monitors
app.include_router(auth_router)        # /api/v1/auth

# Rate limits
# Unauthenticated: 100 requests/hour
# Authenticated: 1000 requests/hour
# Research queries: 50/hour (LLM cost)
```

**Testing:**
- Verify `/openapi.json` is accessible and valid against the OpenAPI 3.1 schema
- Verify `/docs` renders the Swagger UI with all endpoints
- Verify rate limiting: 101st unauthenticated request returns 429
- Verify all endpoints return proper error codes (400, 401, 403, 404, 422, 429, 500)
- Verify CORS headers are configured for the frontend domain

### Task 10.2: MCP Server Implementation

**What:** Implement a Model Context Protocol server that exposes the legal research assistant's capabilities (search, research, citator) as MCP tools, enabling integration with Claude and other MCP-compatible LLM agents.

**Design:**

```python
# backend/app/mcp/server.py
from mcp.server import Server
from mcp.types import Tool, TextContent

server = Server("legal-research-assistant")

@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="legal_research",
            description="Answer a legal question using case law with validated citations",
            inputSchema={
                "type": "object",
                "properties": {
                    "question": {"type": "string", "description": "Legal research question"},
                    "jurisdiction": {"type": "string", "description": "ISO 3166 jurisdiction code"},
                },
                "required": ["question"],
            },
        ),
        Tool(
            name="case_search",
            description="Search for case law by keyword or legal concept",
            inputSchema={...},
        ),
        Tool(
            name="check_citation",
            description="Validate whether a legal citation exists and is good law",
            inputSchema={
                "type": "object",
                "properties": {
                    "citation": {"type": "string", "description": "Legal citation (e.g., '570 U.S. 529')"},
                },
                "required": ["citation"],
            },
        ),
        Tool(
            name="citator",
            description="Get the subsequent treatment history of a case",
            inputSchema={...},
        ),
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "legal_research":
        result = await rag_engine.research(arguments["question"], arguments.get("jurisdiction"))
        return [TextContent(type="text", text=json.dumps(result.model_dump()))]
    elif name == "check_citation":
        validation = await validator.validate_single(arguments["citation"])
        return [TextContent(type="text", text=json.dumps(validation.model_dump()))]
    ...
```

**Testing:**
- MCP client connects to the server and retrieves the tool list
- Calling `legal_research` tool returns a structured response with citations
- Calling `check_citation` with a valid citation returns `is_valid=True`
- Calling `check_citation` with a fabricated citation returns `is_valid=False`
- Verify the MCP server runs alongside the FastAPI app on a configurable port
- Test with Claude Desktop: verify the legal research tools appear and function correctly

### Task 10.3: API Documentation and SDK Generation

**What:** Generate client SDKs from the OpenAPI spec (Python, TypeScript) and publish API documentation.

**Design:**

```bash
# Generate TypeScript client for the frontend
npx openapi-typescript-codegen \
  --input http://localhost:8000/openapi.json \
  --output frontend/src/lib/api \
  --client fetch

# Generate Python client for integrations
openapi-python-client generate \
  --url http://localhost:8000/openapi.json \
  --output-path sdks/python
```

**Testing:**
- Generated TypeScript client compiles without errors
- Generated Python client can make a search request and receive typed results
- All API endpoints are documented with descriptions, parameter types, and example responses

---

## Phase 11: Citation Network Analysis and Graph Layer

**Goal:** Add advanced citation network features: influence scoring, citation path exploration, and circuit split detection. Introduce Apache AGE or a graph database for efficient graph traversal.

**Duration estimate:** 3-4 weeks

### Task 11.1: Citation Network Graph Materialisation

**What:** Materialise the citation network from `citation_links` into either Apache AGE graph tables (within PostgreSQL) or a dedicated Neo4j instance, enabling Cypher queries.

**Design:**

```sql
-- Option A: Apache AGE (PostgreSQL extension)
CREATE EXTENSION IF NOT EXISTS age;
SELECT create_graph('legal_graph');

-- Materialise opinions as graph nodes
SELECT * FROM cypher('legal_graph', $$
    UNWIND $opinions AS op
    CREATE (:Opinion {
        id: op.id,
        title: op.title,
        date_filed: op.date_filed,
        jurisdiction_code: op.jurisdiction_code,
        citation_count: op.citation_count
    })
$$, $1) AS (v agtype);

-- Materialise citation links as edges
SELECT * FROM cypher('legal_graph', $$
    UNWIND $links AS link
    MATCH (citing:Opinion {id: link.citing_id}), (cited:Opinion {id: link.cited_id})
    CREATE (citing)-[:CITES {
        depth: link.depth,
        treatment: link.treatment
    }]->(cited)
$$, $1) AS (e agtype);
```

**Testing:**
- Materialise 10,000 opinions and 50,000 citation links into the graph
- Verify node count matches `SELECT COUNT(*) FROM legal_documents WHERE document_type='opinion'`
- Verify edge count matches `SELECT COUNT(*) FROM citation_links`
- Run a simple Cypher traversal: `MATCH (a)-[:CITES]->(b) RETURN COUNT(*)` returns correct count

### Task 11.2: Influence Scoring (PageRank)

**What:** Compute PageRank-based influence scores for all opinions in the citation graph, enabling "most influential case" queries.

**Design:**

```python
# backend/app/services/citation_network.py
class CitationNetworkService:
    async def compute_influence_scores(self) -> int:
        """Run PageRank on the citation graph and update citation_count."""
        # Using recursive CTEs for PostgreSQL-only approach
        # or Neo4j GDS PageRank for graph database approach
        ...

    async def most_influential(self, jurisdiction: str, topic: str, limit: int = 20):
        """Find the most-cited cases for a topic in a jurisdiction."""
        ...
```

**Testing:**
- After running influence scoring, the most-cited case in the corpus has the highest score
- Verify jurisdiction filter: "most influential in 9th Circuit" excludes other circuits
- Verify scores are persisted and queryable via API

### Task 11.3: Circuit Split Detection

**What:** Detect potential circuit splits: cases where different appellate courts reach different conclusions on the same statutory provision.

**Design:**

```python
async def detect_circuit_splits(self, statute_id: uuid.UUID) -> list[CircuitSplit]:
    """Find appellate courts that cite the same statute with conflicting treatments."""
    query = """
    SELECT
        c1.short_name AS court_1, d1.title AS case_1, cl1.treatment AS treatment_1,
        c2.short_name AS court_2, d2.title AS case_2, cl2.treatment AS treatment_2
    FROM citation_links cl1
    JOIN legal_documents d1 ON cl1.citing_document_id = d1.id
    JOIN courts c1 ON d1.court_id = c1.id
    JOIN citation_links cl2 ON cl2.cited_document_id = cl1.cited_document_id
    JOIN legal_documents d2 ON cl2.citing_document_id = d2.id
    JOIN courts c2 ON d2.court_id = c2.id
    WHERE cl1.cited_document_id = :statute_id
      AND c1.level = 1 AND c2.level = 1
      AND c1.id != c2.id
      AND cl1.treatment != cl2.treatment
      AND cl1.treatment IN ('positive', 'negative')
      AND cl2.treatment IN ('positive', 'negative')
    """
    ...
```

**Testing:**
- Create test data: 2 circuit courts cite the same statute with opposing treatments; verify split is detected
- Verify no false positive: 2 circuits citing the same statute with the same treatment is not a split
- Verify API endpoint returns splits with both courts and their respective cases

---

## Phase 12: Production Hardening and Compliance

**Goal:** Prepare the system for production deployment with security hardening, performance optimisation, compliance documentation, and on-premises deployment support.

**Duration estimate:** 4-6 weeks

### Task 12.1: Security Hardening

**What:** Implement production security controls: TLS, CSP headers, SQL injection protection, input sanitisation, and secrets management.

**Design:**

```python
# Security middleware
app.add_middleware(
    TrustedHostMiddleware, allowed_hosts=settings.allowed_hosts
)
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)

# Content Security Policy headers
@app.middleware("http")
async def add_security_headers(request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["Strict-Transport-Security"] = "max-age=63072000; includeSubDomains"
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    return response
```

**Testing:**
- Verify TLS is enforced in production (HTTP redirects to HTTPS)
- Verify CORS rejects requests from unlisted origins
- Verify SQL injection attempt in search query is sanitised (parameterised queries)
- Verify JWT with expired token returns 401
- Run OWASP ZAP baseline scan with zero high-severity findings

### Task 12.2: Performance Optimisation

**What:** Optimise query performance, add connection pooling, implement caching for frequently-accessed data (court hierarchy, popular cases).

**Design:**

```python
# Connection pooling
engine = create_async_engine(
    settings.database_url,
    pool_size=20,
    max_overflow=10,
    pool_pre_ping=True,
    pool_recycle=3600,
)

# Redis caching for court hierarchy
@cache(ttl=3600, key_prefix="courts:")
async def get_binding_chain(jurisdiction_code: str) -> list[Court]:
    ...

# Materialized view refresh schedule
@shared_task
def refresh_search_materialized_view():
    """Refresh the search_documents materialized view concurrently."""
    session.execute(text("REFRESH MATERIALIZED VIEW CONCURRENTLY search_documents"))
```

**Testing:**
- Load test: 100 concurrent search requests complete with p95 latency under 1 second
- Load test: 50 concurrent research (RAG) queries complete with p95 latency under 15 seconds
- Verify court hierarchy cache hit: second request for same jurisdiction is 10x faster
- Verify connection pool: no connection exhaustion under sustained load
- Verify materialized view refresh does not block reads (CONCURRENTLY)

### Task 12.3: On-Premises Deployment Package

**What:** Create a self-contained Docker Compose deployment for firms and legal aid organisations that need to run entirely on-premises.

**Design:**

```yaml
# docker/docker-compose.production.yml
version: "3.9"
services:
  api:
    build:
      context: ..
      dockerfile: docker/Dockerfile.api
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:${DB_PASSWORD}@db/legal_research
      - EMBEDDING_PROVIDER=local
      - EMBEDDING_MODEL=all-MiniLM-L6-v2
      - LLM_PROVIDER=local
      - LLM_MODEL=llama-3.1-70b
      - LLM_BASE_URL=http://ollama:11434
    depends_on: [db, redis, ollama]

  worker:
    build:
      context: ..
      dockerfile: docker/Dockerfile.worker
    depends_on: [db, redis]

  frontend:
    build:
      context: ..
      dockerfile: docker/Dockerfile.frontend

  db:
    image: pgvector/pgvector:pg16
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine

  ollama:
    image: ollama/ollama:latest
    volumes:
      - ollama_models:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

volumes:
  pgdata:
  ollama_models:
```

**Testing:**
- `docker compose up` starts all services on a fresh machine
- Research queries work entirely offline (no external API calls)
- Verify local embedding model produces usable search results
- Verify local LLM produces coherent legal analysis with citations
- Verify data persists across container restarts (PostgreSQL volume)
- Verify no data leaves the machine (network isolation test)

### Task 12.4: EU AI Act Compliance Documentation

**What:** Prepare the technical documentation required by the EU AI Act for high-risk AI systems: system description, data governance, risk management, and human oversight design.

**Design:**

Documentation deliverables:
- Technical documentation describing the AI system's purpose, capabilities, and limitations
- Data governance documentation for the legal corpus (sources, provenance, quality controls)
- Risk management documentation identifying and mitigating hallucination risks
- Human oversight design: attorney verification workflow, citation validation UI, confidence indicators
- Logging specification: what the audit log captures, retention periods, access controls
- Conformity assessment preparation checklist

**Testing:**
- Verify audit log captures all fields required by EU AI Act Article 12 (automatic logging)
- Verify the UI displays a clear disclaimer that AI output requires attorney verification (ABA Rule 1.1)
- Verify confidence indicators are displayed on every research response
- Verify citation validation results are visible to the user before they rely on a response
- Review documentation against EU AI Act Article 11 checklist

### Task 12.5: Observability and Monitoring

**What:** Implement structured logging, metrics, distributed tracing, and alerting for production operations.

**Design:**

```python
# Structured logging
import structlog

logger = structlog.get_logger()

# Prometheus metrics
from prometheus_fastapi_instrumentator import Instrumentator

Instrumentator().instrument(app).expose(app, endpoint="/metrics")

# Custom metrics
research_latency = Histogram(
    "research_query_latency_seconds",
    "Time to complete a research query",
    buckets=[1, 2, 5, 10, 15, 30, 60],
)
citation_accuracy = Gauge(
    "citation_accuracy_ratio",
    "Rolling citation accuracy ratio",
)
corpus_document_count = Gauge(
    "corpus_document_count",
    "Total documents in the legal corpus",
    labelnames=["document_type"],
)
```

**Testing:**
- Verify `/metrics` endpoint returns Prometheus-formatted metrics
- Verify `research_query_latency_seconds` histogram records latency for each research query
- Verify `citation_accuracy_ratio` gauge reflects the rolling 7-day average
- Verify structured logs are emitted as JSON with `request_id`, `user_id`, and `event` fields
- Verify error logs include stack traces and correlation IDs

---

## Definition of Done (Global)

A phase is considered **done** when all of the following are satisfied:

1. **Code complete.** All tasks in the phase have implemented code merged to the main branch.
2. **Tests pass.** All unit tests, integration tests, and the specific test cases listed in each task pass in CI.
3. **Code reviewed.** All pull requests have been reviewed and approved by at least one other contributor.
4. **Documentation updated.** API documentation (OpenAPI spec) reflects new endpoints. Any new configuration options are documented.
5. **Migration tested.** Database migrations run cleanly on a fresh database (`alembic upgrade head`) and on the existing production schema (forward migration only, no data loss).
6. **No regressions.** All tests from prior phases continue to pass.
7. **Performance acceptable.** No endpoint exceeds the latency targets specified in its test cases.
8. **Security review.** No secrets in code, no SQL injection vectors, authentication enforced on all non-public endpoints.

### MVP Release Gate (after Phase 6)

The system is ready for a limited beta release when Phases 1-6 are complete, providing:
- Case law search (keyword + semantic) over CourtListener corpus
- RAG-based legal research with inline citations
- Post-generation citation validation (hallucination detection)
- Basic citator (subsequent treatment tracking)
- Jurisdiction-aware authority ranking
- User authentication and research session history
- Audit logging for compliance

### v1.0 Release Gate (after Phase 12)

The system is ready for general availability when all 12 phases are complete.
