# Database and Workspace Structure

This document summarises how the **LLM-HPC system** stores artifacts, job outputs, and provenance using a **hybrid design**: real files on disk plus a lightweight **SQLite index**.

This approach is practical for HPC workflows because it keeps the system:

- fast,
- easy to debug,
- portable,
- and reproducible.

---

## Workspace Layout

```text
llm_hpc_workspace/
├── job_<hash>/        # Real artifacts (ORCA outputs, plots, logs, etc.)
├── latest/            # Symlink to the most recent job
└── llm_hpc.db         # SQLite index (sessions + artifact metadata)
```

### What lives on disk

Each `job_<hash>/` directory stores the real job artifacts, such as:

- ORCA outputs (`.out`, `.gbw`, `.hess`, etc.)
- generated ORCA inputs (`.inp`)
- geometry files (`optimized.xyz`)
- logs (`stdout`, `property.txt`)
- plots (IR, Raman, UV-Vis, SCF, MO diagrams)

### What lives in SQLite

The `llm_hpc.db` file stores metadata, not the large files themselves.  
It includes:

- `sessions` — one row per interactive session
- `artifacts` — job metadata, messages, file paths, logs, and errors
- `artifacts_fts*` — FTS5 full-text search index over artifact content

---

## Why a Hybrid Design Works Best

Using **files on disk + SQLite metadata** is better than storing everything inside a database.

### 1. Large HPC outputs should remain as files

ORCA outputs and generated plots can be large, and some are binary.  
Storing these directly in SQLite would cause:

- rapid database growth,
- slower copying and backups,
- slower read/write performance,
- and greater corruption risk if one DB file holds everything.

### 2. HPC workflows expect real files

In practice, HPC users want to inspect outputs directly with normal tools, for example:

```bash
ls job_<hash>/
tail job_<hash>/stdout
```

They may also want to use tools like `grep`, `scp`, or `rsync`, or open files in external viewers.  
That becomes awkward or impossible if everything is stored as database blobs.

### 3. Debugging is much simpler

A self-contained job folder is easy to inspect and reason about.  
You can immediately see:

- what input was used,
- what output was produced,
- what logs were generated,
- and which plots were saved.

### 4. Provenance stays clean

SQLite records:

- what ran,
- when it ran,
- which session it belonged to,
- and where the files are located.

This keeps provenance clear without storing unnecessary raw bytes inside the DB.

---

## SQLite Structure

SQLite is a good fit here because it is **serverless** and lightweight.  
The database is just a file that Python can read directly.

### Core tables

#### `sessions`
Stores one row per interactive session, including basic metadata such as names and timestamps.

#### `artifacts`
Stores session-linked artifacts such as:

- messages,
- job logs,
- file paths,
- and errors.

A foreign key from `artifacts.session_id` to `sessions` helps maintain provenance integrity.

---

## Full-Text Search with FTS5

The system uses **SQLite FTS5** to support fast text search over stored artifact content.

Example query:

```sql
SELECT * FROM artifacts_fts WHERE artifacts_fts MATCH 'benzene';
```

The FTS table acts as an index over text content, making history search much faster.

You may also see supporting internal tables such as:

- `artifacts_fts_data`
- `artifacts_fts_idx`
- `artifacts_fts_docsize`
- `artifacts_fts_config`

These are internal FTS index structures and are not meant for direct manual use.

### External content optimisation

The FTS schema uses external-content indexing:

```sql
CREATE VIRTUAL TABLE artifacts_fts
USING fts5(content, name, content='artifacts', content_rowid='rowid');
```

This means the FTS table indexes text stored in `artifacts` instead of duplicating it, which helps:

- reduce disk usage,
- keep the database smaller,
- and improve efficiency.

---

## Why PNGs Should Not Be Stored in SQLite

Although storing plots inside SQLite may sound convenient, it causes more problems than benefits.

### Main issues

- **Database bloat**: many plots can quickly make the DB very large
- **Performance slowdown**: large BLOBs slow writes, reads, and checkpointing
- **Less portable job folders**: job directories stop being self-contained

One of the best parts of the current design is that each job folder naturally contains:

- the ORCA input,
- the ORCA output,
- logs,
- and plots.

That makes the folder easy to zip, inspect, move, or reproduce later.

---

## Summary

The current architecture — **files on disk plus a SQLite metadata index** — is a strong fit for HPC workflows.

It keeps:

- large binaries on disk,
- metadata and provenance in SQLite,
- text search fast through FTS5,
- debugging simple,
- and job folders portable and reproducible.

Overall, this hybrid model is simple, robust, and HPC-friendly.
