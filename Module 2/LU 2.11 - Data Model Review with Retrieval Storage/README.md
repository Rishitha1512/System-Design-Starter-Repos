# Incident Retrieval Schema Repair — LU 2.11 Assignment

## What This Is

The platform is shipping its first AI feature: surface the **three most similar past incidents** when a responder opens a new one.

The retrieval schema stores embedded incident text in the `incident_chunks` table for vector similarity search. The original draft contained several intentional errors, including incorrect data types, a missing foreign key deletion rule, missing filter metadata, missing indexes, and an incorrect single embedding column on the `incidents` table.

This assignment repairs the retrieval schema according to the provided retrieval specification.

The authoritative incident records remain in the `incidents` table, while the derived retrieval data is stored separately in `incident_chunks`.

**All 20 pgTAP tests must pass before submission.**

---

## Prerequisites

| Tool | Why | Check |
|---|---|---|
| PostgreSQL (v14+) | Runs the test database | `psql --version` |
| pgvector | Provides vector storage and HNSW indexing | `SELECT '[1,2,3]'::vector;` |
| pgTAP | Test framework for schema validation | `pg_prove --version` |
| pg_prove | Runs pgTAP tests | `pg_prove --version` |
| Node.js + npm | Runs helper scripts | `node --version` |

### Docker Setup — PostgreSQL with pgvector

The official pgvector Docker image provides PostgreSQL with the pgvector extension.

```bash
docker run --name incident-pg \
  -e POSTGRES_PASSWORD=postgres \
  -p 5433:5432 \
  -d pgvector/pgvector:pg16
```

**Note:** Port 5433 is used on the host to avoid conflicts with other PostgreSQL containers already using port 5432.

Make sure pgTAP is also installed and available in the PostgreSQL instance used for testing.

### Installing pgvector manually

**macOS (Homebrew):**

```bash
brew install pgvector
```

**Ubuntu / Debian:**

```bash
sudo apt-get install postgresql-16-pgvector
```

### Installing pgTAP

**macOS:**

```bash
brew install pgtap
```

**Ubuntu / Debian:**

```bash
sudo apt-get install postgresql-16-pgtap
```

---

## Setup

### Step 1: Clone or fork the repository

```bash
git clone <repo-url>
cd incident-retrieval-repair
```

### Step 2: Make sure PostgreSQL is running

Start the Docker container:

```bash
docker start incident-pg
```

If the container has not been created yet, use the Docker command in the prerequisites section.

For the Docker setup above, configure the PostgreSQL client to use port 5433.

**Git Bash:**

```bash
export PGPORT=5433
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Create the test database and apply the schema

```bash
npm run db:reset
```

This resets the `incident_retrieval_test` database, enables the required extensions, and applies:

`migrations/001_retrieval_schema.sql`

### Step 5: Run the tests

```bash
npm test
```

All 20 pgTAP assertions should pass.

---

## Retrieval-Model Decisions

### Decision 1: Embedding Storage — pgvector

**Spec said:** Each incident chunk must store its own 1,536-dimensional embedding using the native `vector(1536)` type.

**Schema decided:** The `incident_chunks` table contains an `embedding vector(1536) NOT NULL` column. The pgvector extension is enabled using `CREATE EXTENSION IF NOT EXISTS vector;`.

**Reason:** pgvector provides native vector storage and similarity operators. It also supports efficient approximate nearest neighbour search using HNSW indexes. Storing embeddings as TEXT would prevent native vector similarity operations and efficient vector indexing.

### Decision 2: Foreign Key and ON DELETE CASCADE

**Spec said:** Every chunk must reference an existing incident through `incident_id BIGINT NOT NULL REFERENCES incidents(id) ON DELETE CASCADE`.

**Schema decided:** The `incident_chunks.incident_id` column uses BIGINT, is NOT NULL, and references `incidents(id)` with ON DELETE CASCADE.

**Reason:** The incidents primary key is BIGSERIAL, which uses BIGINT. A chunk has no independent meaning without its original incident. CASCADE ensures that deleting an incident automatically deletes all its associated chunks, preventing orphaned retrieval data.

### Decision 3: Filter Metadata and Denormalisation

**Spec said:** Each incident chunk must contain `team_id BIGINT NOT NULL` and `severity TEXT NOT NULL` as denormalised filter metadata.

**Schema decided:** Both columns are stored directly in the `incident_chunks` table.

**Reason:** Hybrid retrieval needs to filter chunks by team and severity while ranking them by vector similarity. Storing this metadata directly in the retrieval table avoids repeatedly joining the incidents table during retrieval and supports efficient filtered similarity searches.

---

## Rejected Shape

### Shape: Single Embedding Column on the Incidents Table

**What it was:** The original draft added a single `embedding TEXT` column directly to the `incidents` table.

**Why rejected:** An incident can contain a long, multi-paragraph description that needs to be divided into multiple smaller chunks. Each chunk must have its own embedding to support fine-grained retrieval.

**What would break:** A single embedding would represent the entire incident as one vector, losing chunk-level retrieval granularity. The system could not independently identify and retrieve the most relevant paragraphs from a long incident description. This would reduce retrieval precision and make it harder to surface the three most relevant past incidents and their resolutions.

The correct design stores multiple embedded chunks per incident in the separate `incident_chunks` table, maintaining a one-to-many relationship with `incidents`.

---

## What the Tests Check

| Category | Tests | What they check |
|---|---:|---|
| Table existence | 2 | `incidents` and `incident_chunks` exist |
| Column types | 7 | Correct BIGINT, TEXT, vector(1536), and TIMESTAMPTZ types |
| NOT NULL | 6 | Required columns cannot contain NULL |
| Foreign key | 1 | `incident_chunks.incident_id` references `incidents.id` |
| Indexes | 2 | HNSW ANN index and B-tree index exist |
| Rejected shape | 1 | `incidents.embedding` does not exist |
| ON DELETE CASCADE | 1 | Deleting an incident also deletes its chunks |

**Total: 20 pgTAP assertions.**

---

## Schema Design Summary

The retrieval model uses two separate tables:

### 1. incidents

The authoritative table containing the original incident records.

- `id BIGSERIAL PRIMARY KEY`
- `title TEXT NOT NULL`
- `description TEXT NOT NULL`
- `team_id BIGINT NOT NULL`
- `severity TEXT NOT NULL`
- `status TEXT NOT NULL`
- `created_at TIMESTAMPTZ NOT NULL`

### 2. incident_chunks

The derived retrieval table containing the individual text chunks and their embeddings.

- `id BIGSERIAL PRIMARY KEY`
- `incident_id BIGINT NOT NULL REFERENCES incidents(id) ON DELETE CASCADE`
- `chunk_text TEXT NOT NULL`
- `embedding vector(1536) NOT NULL`
- `team_id BIGINT NOT NULL`
- `severity TEXT NOT NULL`
- `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`

### Required Indexes

**HNSW index:**

```sql
CREATE INDEX idx_incident_chunks_embedding
  ON incident_chunks USING hnsw (embedding vector_cosine_ops);
```

Supports approximate nearest neighbour searches using cosine distance.

**B-tree index:**

```sql
CREATE INDEX idx_incident_chunks_incident_id
  ON incident_chunks (incident_id);
```

Supports efficient lookups of chunks belonging to a particular incident.

---

## Common Errors

**ERROR: type "vector" does not exist**

Enable pgvector using:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

Make sure pgvector is installed in the PostgreSQL instance.

**ERROR: access method "hnsw" does not exist**

Check that the installed pgvector version supports HNSW indexing.

**ERROR: foreign key constraint cannot be implemented**

Ensure both `incidents.id` and `incident_chunks.incident_id` use BIGINT.

**ERROR: pg_prove: command not found**

Install pgTAP and make sure `pg_prove` is available in PATH.

**ERROR: connection to PostgreSQL failed**

Check that the Docker container is running and that the configured PostgreSQL port is correct.

**ERROR: role does not exist**

Check the database connection settings and the PostgreSQL username used by the npm scripts.

---

## Workflow

```bash
# 1. Edit the retrieval schema
# migrations/001_retrieval_schema.sql

# 2. Reset the test database
npm run db:reset

# 3. Run all pgTAP tests
npm test

# 4. Check modified files
git status

# 5. Stage the required files
git add migrations/001_retrieval_schema.sql README.md

# 6. Commit the changes
git commit -m "fix: repair the incident retrieval schema to match the spec"

# 7. Push the required branch
git push -u origin retrieval-schema-repair
```

---

## Submission

Submit a GitHub Pull Request from the `retrieval-schema-repair` branch to the original repository.

The PR must include:

1. Modified `migrations/001_retrieval_schema.sql`.
2. Updated `README.md` containing exactly three retrieval-model decisions and one rejected shape.
3. Evidence that all 20 pgTAP tests pass, preferably the `npm test` output in the PR description.

**Required branch name:** `retrieval-schema-repair`

**Expected result:** All 20 pgTAP assertions passing.

---

## Project Structure

```text
incident-retrieval-repair/
├── migrations/
│   └── 001_retrieval_schema.sql
├── tests/
│   └── schema.test.sql
├── README.md
└── package.json
```

The retrieval specification is the source of truth. No additional columns or changes to the tests are required.
