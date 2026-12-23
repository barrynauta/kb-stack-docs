# A local-first knowledge base for LLM retrieval and reasoning

[![License](https://img.shields.io/github/license/barrynauta/kb-stack-docs)](LICENSE)

Notes as plain markdown on disk, indexed locally, searchable by an agent, and reasoned over with local graphs. No metered API for retrieval, no vendor store, no data leaving the machine unless you deliberately send it.

This repository documents the architecture and ships the pieces that are generic enough to be reused. It is a reference for building your own, not a product. Nothing here is supported.

## Why this shape

Three constraints drove every decision.

**Markdown files are the substrate, not an export of one.** The notes are the primary artefact. Every tool reads and writes the same directory of `.md` files. Nothing owns the corpus, so any tool can be swapped out without a migration. If all the tooling below disappeared tomorrow, you would still have a folder of readable notes.

**Retrieval runs on-device.** Embedding, reranking, and query expansion happen locally against a local index. This is partly privacy and partly economics: retrieval fires on every question, so a metered embedding API turns "search my notes" into a recurring bill and a rate limit.

**Structure is carried in frontmatter, not in a database.** A note's type, date, tags, and one-line description live in its own YAML header. That keeps the metadata portable, diffable, and greppable, and it survives the index being deleted and rebuilt.

The result is close to what Google Cloud later specified as the [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing): a directory of markdown with YAML frontmatter, per-folder index files, and a graph formed by ordinary links. The conventions in `templates/CONVENTIONS.md` are a superset of OKF v0.1, so a knowledge base built this way stays exportable to it without a translation step.

## Architecture

```mermaid
flowchart TB
    subgraph corpus["Corpus"]
        MD["~/knowledge-base/<br/>markdown + YAML frontmatter"]
        SRC["source repository clone<br/>authoritative spec (e.g. FTA)"]
    end

    subgraph index["Index layer"]
        QMD["qmd<br/>BM25 + vector + rerank"]
        SQL[("SQLite<br/>+ sqlite-vec")]
        GGUF["local GGUF models<br/>embed / rerank / expand"]
    end

    subgraph graphs["Reasoning graphs"]
        TKG["Graphiti<br/>temporal graph:<br/>facts with validity windows"]
        NEO[("Neo4j")]
        STR["graphify<br/>structural graph:<br/>communities + bridges"]
    end

    subgraph models["Generation"]
        OLL["Ollama<br/>on-device LLM"]
        CC["Claude Code<br/>agent runtime"]
    end

    subgraph iface["Interfaces"]
        CLI["CLI"]
        MAIL["email"]
        CHAT["chat bot"]
    end

    subgraph maint["Maintenance"]
        HYG["nightly hygiene digest"]
        BAK["backup + retention"]
    end

    MD --> QMD
    QMD <--> SQL
    QMD <--> GGUF
    MD --> TKG
    TKG <--> NEO
    MD --> STR
    QMD -- MCP --> CC
    TKG -- MCP --> CC
    QMD -- MCP --> OLL
    SRC -- validate --> CC
    CC --> CLI & MAIL & CHAT
    OLL --> MAIL
    HYG -- reads --> QMD
    MD --> BAK
```

### Layer 1: the corpus

A single directory of markdown. Folders group by subject area, one level deep where possible. Every file carries frontmatter with a closed `type` vocabulary, a date where the content is time-bound, and a one-sentence `description`.

Two conventions do most of the work:

- **`description` in frontmatter.** One sentence, 15 to 25 words, saying what the document settles. This is the highest-leverage field in the whole system. It is short enough to embed cleanly and it lets an agent triage twenty search hits without opening any of them. Filling it in across an existing corpus measurably improves retrieval quality.
- **`_index.md` per folder.** A short statement of what the folder holds plus five to fifteen entry points. This is the progressive-disclosure layer. Without it an agent has to guess at filenames; with it, it has somewhere to start traversing.

See `templates/CONVENTIONS.md` for the full standard.

### Layer 2: the index

[qmd](https://github.com/tobi/qmd) (MIT) does hybrid retrieval: BM25 lexical search, vector search, and a reranking pass over the merged candidates. It stores everything in one SQLite file using `sqlite-vec`, and chunks structured content with tree-sitter rather than splitting on character counts.

Configuration is a single YAML file declaring collections:

```yaml
collections:
  knowledge-base:
    path: /path/to/your/knowledge-base
    pattern: "**/*.md"
    context:
      "": One-paragraph description of the whole corpus.
      notes: What lives in the notes folder.
      reference: What lives in the reference folder, and any quality caveats.
```

The `context` block is easy to skip and worth more than it looks. These are hand-written, per-folder descriptions that the index returns alongside results, so an agent knows what kind of thing it just found. This is where you record that a folder is authoritative, or stale, or a pile of raw PDF-to-text dumps whose OCR artefacts drag searches sideways.

Keep derived content in a **separate collection** from source notes. If an assistant saves its own answers back into the corpus and those answers are indexed alongside the originals, it will eventually cite its own earlier summary as a primary source. Splitting collections and pinning searches to the source collection prevents that feedback loop.

### Layer 3: the models

Three small GGUF models run in-process for retrieval, loaded through `node-llama-cpp`:

| Role | Rough size |
|---|---|
| Embeddings | 300M |
| Reranking | 0.6B |
| Query expansion | 1.7B |

They total under a gigabyte and run comfortably on a laptop. Retrieval never leaves the machine.

Generation is separate and has two tiers. [Ollama](https://ollama.com) provides on-device generation for anything cheap or sensitive: writing frontmatter descriptions, distilling a question into a search query, synthesising an answer when the content must not leave the machine. A hosted model handles the harder reasoning. Splitting these matters, because the cheap tier is what makes bulk operations over thousands of files affordable at all.

The fully-local path is worth calling out on its own: retrieval on the small GGUF models feeds a grounded answer written by the on-device Ollama model, so a question can be asked and answered with nothing leaving the machine. It sits below a hosted frontier model in raw quality, which is the deliberate price of the private lane; reach for the hosted tier only when a task is worth it.

### Layer 4: reasoning graphs

Retrieval finds the right passage; it does not, on its own, reason over how facts relate or how they change. Two graphs sit alongside the index for that, both built from the same corpus and both optional.

A **temporal knowledge graph** ([Graphiti](https://github.com/getzep/graphiti), MIT) decomposes notes into entities and facts, and stamps every fact with a validity window: when it became true and when it was superseded. That makes the store time-aware, so "what did we believe about X in March, and what changed since" is answerable without re-reading the source notes in date order. Extraction, embeddings, and reranking run on the local models; the graph itself lives in a local Neo4j, and it is exposed to agents over MCP like the index. Scope it to a subset of the corpus (conversation logs, curated documents) rather than the whole thing, because local extraction costs a couple of minutes per document.

A **structural graph** (`graphify`) answers a different question: not what the corpus says, but how a body of documents is wired. It clusters a document set into communities and surfaces the central nodes and the bridges between concerns, and emits an HTML report plus a JSON graph for arbitrary multi-hop and shortest-path queries. Where the temporal graph is time-aware, this one is a snapshot.

The division of labour is the point: `qmd` for content, the structural graph for shape, the temporal graph for change over time.

### Layer 5: the agent runtime

The index is exposed to agents over MCP, in two modes:

- **HTTP daemon** for interactive sessions. One long-running process under a service manager, agents connect to a local port.
- **stdio** for headless jobs, launched per invocation with strict config so the job inherits nothing from your interactive setup.

That second point is the non-obvious one. An unattended job that inherits your global MCP config will pick up servers whose credentials come from an interactive vault or keychain prompt, and it will hang forever waiting for a GUI dialog nobody is there to click. Headless jobs should declare exactly the servers they need and nothing else.

### Layer 6: interfaces

The same index answers from several front ends. All of them are **query** paths; none of them ingest external content into the corpus.

- **CLI.** A `think`-style command that searches the corpus and returns a cited answer plus an explicit gap analysis: what the corpus does not cover, what looks stale, what contradicts. The gap analysis is the useful half, because it tells you what to write next.
- **Email.** Send yourself a message with a marker in the subject; a local job polls over IMAP, answers from the index, and replies in-thread. This exists to reach a local knowledge base from a locked-down machine where you cannot install anything or open a tunnel. Only the question and the answer cross the wire. A variant routes entirely through the on-device model so no corpus content reaches any external API.
- **Chat bot.** A messaging front end for the same thing on a phone. [NanoClaw](https://github.com/qwibitai/nanoclaw) (MIT) is one way to do this: it runs agents in containers, each with its own isolated filesystem, and treats chat channels as installable skills.

If you build an email or chat interface, three safeguards are not optional: mark your own outbound messages with a header and skip them on the way back in, or two bots will talk to each other forever; hold a lock file so slow runs do not overlap; and default to a dry-run mode so a misconfigured poll cannot send anything.

### Layer 7: maintenance

Keeping the corpus healthy is three jobs.

- **A nightly hygiene pass** reads notes changed in the last week plus a watchlist of topics you care about, then reports staleness, likely contradictions, probable duplicates, and coverage gaps. Give it read-only access. A maintenance agent that can edit the corpus is a maintenance agent that can quietly corrupt it.
- **Consistency against a source of truth.** Where the corpus documents a system that has its own authoritative repository, keep a read-only clone of that repository alongside the notes and have an agent check what the notes claim against what the source actually says, for example validating architecture documents against the functional and technical architecture (FTA) they describe, and flag where the two have drifted apart. The clone is a reference for consistency checks only: never indexed into the corpus, never republished.
- **Backup** with generation-based retention (daily, weekly, monthly). Two details earn their keep: archive symlinks as symlinks rather than following them, or a self-referential link will duplicate a whole subtree into the archive; and when writing into a synced cloud folder from a background job on macOS, stage the file, delete the old one, then rename, because the sandbox permits create and unlink but denies rename-over-existing.

## Quickstart: adding information

Everything arrives locally. Either drop a file in the right folder, or update an existing note. There is no external sync to configure and nothing to authorise.

### 1. Write the file

Copy `templates/note-template.md` into the folder that fits, and name it. Date-prefix anything time-bound:

```bash
export KB=~/knowledge-base
cp templates/note-template.md "$KB/notes/20260115_Retention decision.md"
```

Fill in the frontmatter. Only four fields are required:

```yaml
---
title: "Retention decision"
description: "Keeps 7 daily, 4 weekly and 12 monthly snapshots, with pruning driven by the union of the three sets."
type: note
date: 2026-01-15
project: project-a
---

# Retention decision

We are keeping 7 daily, 4 weekly and 12 monthly snapshots...
```

Link related notes with `[[note-name]]` as you write. A link to a note that does not exist yet is not an error; it marks something worth writing later, and it is how the graph densifies over time.

### 2. Write the description

This is the field worth spending thirty seconds on. One sentence, 15 to 25 words, saying what the note settles rather than what it is about. Do not restate the title, and name the concrete nouns you would search for later.

It is the difference between a search result you can triage from the hit list and one you have to open to understand. Across a few thousand notes that difference compounds, so it is worth backfilling old notes as you touch them rather than only writing it for new ones.

### 3. Re-index

```bash
qmd update && qmd embed
```

`update` picks up added, changed, and deleted files. `embed` generates vectors for whatever changed. On a few files this is instant; on a few thousand it takes minutes.

### 4. Check it landed

```bash
qmd query "what did we decide about retention" --json -n 5
```

If the note does not come back, the usual causes are: the file is outside a configured collection path, it does not match the collection's glob, or `embed` has not run since it was added.

### Adding a whole folder

Declare it in the collection config with a `context` line describing what it holds, then:

```bash
qmd update && qmd embed
```

Write an `_index.md` for it while the content is fresh in your mind. It is the one piece of maintenance nobody goes back and does later.

## Setup from scratch

```bash
# 1. Index
npm install -g @tobilu/qmd

# 2. Local generation
brew install --cask ollama-app
ollama pull qwen3          # ~5 GB, good enough for frontmatter descriptions

# 3. Corpus
mkdir -p ~/knowledge-base/{notes,reference}
cp templates/CONVENTIONS.md ~/knowledge-base/

# 4. Declare collections, then build the index
$EDITOR ~/.config/qmd/index.yml
qmd update && qmd embed
qmd status
```

Then wire the index into your agent over MCP, and add the maintenance jobs once you have enough notes for them to have something to say. The reasoning graphs are a later add-on: stand them up only once the corpus is large enough that "how is this wired" and "how did this change" are questions you actually have.

Order matters more than it looks. Get the conventions and the folder taxonomy settled before you have thousands of files, because retrofitting frontmatter across an existing corpus is a batch job you have to supervise, whereas writing it correctly from the start is free.

## Lineage

This setup is assembled from other people's ideas, and the good parts are theirs.

- **Building a Second Brain**, Tiago Forte. The underlying premise: an external, durable store of your own notes that you actually retrieve from, rather than a write-only archive. The discipline of capturing in a form your future self can find is the whole foundation, and it long predates anything here being automatable.
- **[garrytan/gbrain](https://github.com/garrytan/gbrain)**. The direct inspiration for the CLI layer, and specifically for the `think` verb: ask a question, get a synthesised and cited answer plus an explicit analysis of what your knowledge base does not cover. The gap analysis was the idea worth taking. The version described here is a reimplementation on a no-keys stack, because the original depended on a paid embedding API and a second document store, and this design already had local hybrid search and did not want a second copy of the corpus.
- **[qmd](https://github.com/tobi/qmd)** by Tobias Lütke. The retrieval engine. Local hybrid search with on-device models is what makes the economics work.
- **[Graphiti](https://github.com/getzep/graphiti)** by Zep. The temporal-knowledge-graph layer: entities and facts with explicit validity windows, so the store reasons about how knowledge changed over time rather than only its current state.
- **[NanoClaw](https://github.com/qwibitai/nanoclaw)**. Containerised agents with chat channels as installable skills, and a reference for how to structure a personal agent that outlives a single session.
- **Andrej Karpathy's LLM wiki** framing, and the **[Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)** that later specified it: a shared markdown library that both people and agents read and maintain, rather than a pile of documents an agent re-reads from scratch every time.

## What is in this repository

| Path | Contents |
|---|---|
| `README.md` | This document |
| `templates/CONVENTIONS.md` | The frontmatter and naming standard. Copy into your corpus root and edit |
| `templates/note-template.md` | Starting point for a new note |

This repository is documentation and conventions, not an implementation. The index, reasoning-graph, interface, and maintenance layers are described above but not shipped: they are tightly coupled to one person's mail provider, chat account, corpus, and folder taxonomy, so publishing them as runnable code would be more misleading than useful. The architecture and the conventions are the transferable parts.

## Licence

MIT. See `LICENSE`.
