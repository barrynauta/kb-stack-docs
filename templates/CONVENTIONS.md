# Conventions

Copy this into the root of your knowledge base and edit the tables to match your own folders. It defines the file conventions that make the corpus searchable, filterable, and navigable by both humans and LLMs.

The frontmatter fields here are a superset of [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) v0.1, so a bundle following these conventions stays exportable to OKF without a translation step.

## File naming

Pick one pattern per folder and hold to it. Date-prefixing anything time-bound is the single highest-value naming decision: it makes chronological questions answerable from filenames alone.

| Folder | Pattern | Example |
|---|---|---|
| time-bound notes | `YYYYMMDD_<sanitized-title>.md` | `20260108_Weekly sync.md` |
| documents with no natural date | descriptive title | `Retention-policy-v3.md` |
| external reference material | source-document title or canonical short name | `Some-Standard-3.1-overview.md` |

Sanitization: strip `<>:"/\|?*` and newlines, then trim to 120 chars.

## Frontmatter standard

Every markdown file SHOULD start with a YAML frontmatter block. Required fields are marked **(req)**.

```yaml
---
title: "Weekly sync"           # (req) human-readable title, usually matches the H1
description: "Agreed to defer the migration to Q3 and assigned the rollback plan to the platform team."
                               # (req) one sentence, what this doc settles
type: meeting                  # (req) your controlled vocabulary, see below
date: 2026-01-08               # (req for anything time-bound) ISO date the artefact pertains to
project: project-a             # (req) which body of work this belongs to
tags: [planning, migration]    # free-form taxonomy tags
related:                       # other notes this links to
  - "[[20260105_Kickoff]]"
source: manual                 # manual | pdf-import | web
source_url: https://...        # canonical URL when the note derives from one
---

# Weekly sync

...body...
```

Notes:

- JSON-encode values inside YAML. It is valid YAML 1.2 and it survives unicode, quotes, and colons in titles without hand-written escaping.
- Skip a field when there is no meaningful value. Do not emit empty strings or `null`.
- Keep personal data out of frontmatter. Names and email addresses of third parties are the easiest thing to leak out of a knowledge base, because frontmatter is exactly what gets surfaced in search results and passed to a model. If you need to attribute a note, use initials or a short internal identifier.

### Writing a good `description`

This is the highest-value field for retrieval quality. It is short enough to embed cleanly, and it lets an agent scanning 20 search hits pick the right 3 without opening any of them.

1. **One sentence, 15 to 25 words.**
2. **Say what the document settles, not what it is about.** "Defers the migration to Q3" beats "Notes about the migration".
3. **Do not restate the title.** The title is already indexed.
4. **Name concrete nouns.** IDs, component names, organisations, dates. These are what lexical search matches on.
5. **Write it standalone.** It gets read detached from its folder.

| Bad | Good |
|---|---|
| "Meeting notes." | "Rejected the proposed rollback and set a re-test date of 2026-02-14, with the platform team owning it." |
| "About the standard." | "Element and relationship reference: layer definitions, allowed relationships, notation." |
| "Mail about the deadline." | "Confirms the deadline will not move, with the reasoning on budget-cycle timing." |

Backfilling this field across an existing corpus is the single highest-return piece of maintenance you can do. Write descriptions for old notes as you touch them, rather than treating it as a separate project you never get to.

## `type` values

Keep this list short and closed. A controlled vocabulary is what makes `type:` worth filtering on; if every document invents its own type, the field is noise.

| Type | Purpose |
|---|---|
| `meeting` | Notes from a meeting or call |
| `architecture` | Design and technical specifications |
| `reference` | External or canonical reference material |
| `manual` | Operational handbooks and procedures |
| `note` | Catch-all for personal notes and drafts |

## Linking

- Inline cross-references use `[[note-name-without-extension]]`.
- For a target in another folder, use a path-like form: `[[contracts/Payment-terms-v3]]`.
- A `[[link]]` to a file that does not exist yet is not an error. It marks something worth writing later.
- Reserve regular markdown links `[text](url)` for external URLs, so the two link types stay distinguishable.

## Per-folder index (`_index.md`)

Every meaningful folder SHOULD have an `_index.md` that:

1. Says what the folder contains in one or two sentences.
2. Lists 5 to 15 entry-point documents with one-line summaries.
3. Links related folders.

This is the progressive-disclosure layer. It gives an agent somewhere to start traversing from instead of guessing at filenames, and it is what OKF calls `index.md`.

## Don't

- Don't put raw HTML, base64 blobs, or long boilerplate headers in the body. They dilute embeddings and crowd out real content.
- Don't use tabs for list indentation. Use 2 spaces; many markdown parsers and chunkers treat tabs inconsistently.
- Don't let raw PDF-to-text dumps sit alongside curated notes without marking them. Broken pagination and OCR artefacts pull search results sideways. Mark them `type: reference` and note the quality in the folder's `_index.md`.
