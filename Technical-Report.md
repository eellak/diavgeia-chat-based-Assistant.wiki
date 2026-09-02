# Technical Report — Delivered Architecture and Design Decisions

This page documents the **delivered** architecture of the Diavgeia chat-based assistant and
explains, point by point, where the implemented system **diverges from the original plan** and
why. Each decision below is a deliberate, evidence-led engineering choice — grounded either in a
measurement (our own retrieval benchmark) or in a clear separation of concerns — rather than an
omission. Where a component was deprioritised, we say so plainly and note the conditions under
which it would be revisited.

---

## 1. Purpose and Scope

The system turns Greece's national transparency platform, Διαύγεια, into a citizen-facing
assistant that answers natural-language questions about public-sector decisions, **grounded in the
original acts**. This report covers the assistant's architecture and the rationale for its design;
the dataset-construction and text-extraction work is a separate, prior effort that this system
*consumes* (see §4).

**Corpus figures referenced throughout:**

| Corpus | Size | Role |
|---|---|---|
| Validated demo index | **~50,000** decisions | The index behind the live demo and the evaluation |
| Open dataset on Hugging Face (`glossAPI/diavgeia`) | **~33 million** decisions | The curated, machine-readable corpus the assistant draws from |
| Full Διαύγεια platform | **76 million+** decisions, growing daily | The eventual production target |
| Original released research corpus | **~1 million** decisions (year 2021) | The first open, extracted corpus |

The assistant's design is **corpus-size independent**: a query retrieves a fixed number of
top-ranked decisions whether the index holds fifty thousand or seventy-six million, so growing the
corpus is an infrastructure task (more storage and nodes), not an engineering change.

---

## 2. Delivered Architecture

The system follows a Retrieval-Augmented Generation (RAG) design adapted to the Διαύγεια domain:

1. **Ingestion.** A loader streams the open `glossAPI/diavgeia` dataset directly into
   Elasticsearch — each decision indexed with a **Greek analyzer** *and* its **structured
   metadata** (ΑΔΑ, organisation, decision type, issue date, signers, units, thematic categories).
2. **Retrieval — two paths, chosen per question:**
   - **Structured path (counting / breakdown questions).** Countable questions ("how many…", "…by
     type / organisation / period") are translated into a query spec and answered by an **exact
     Elasticsearch aggregation** over the metadata, with IDs resolved to human-readable names via
     the Διαύγεια OpenData API. The answer is *computed*, not generated.
   - **Lexical retrieval path (everything else).** Multi-field **BM25** over the decision text
     *and* its boosted `subject`/title — the highest-signal field — returns the top-k decisions.
3. **Generation.** Google **Gemini** (via Vertex AI) synthesises the answer **only from the
   retrieved evidence**, cites each supporting decision by **ΑΔΑ with a clickable link** to
   `diavgeia.gov.gr`, and **declines when the evidence is insufficient** rather than inventing.
4. **Interface & sessions.** A Greek-first **Streamlit** UI with multi-turn chat, an evidence
   panel, and clickable citations; **Redis** holds session state.

---

## 3. Original Plan → Delivered

The original three-phase plan proposed rebuilding the extraction pipeline, adding a semantic layer
(embeddings + a knowledge graph), and upgrading retrieval to hybrid/semantic reranking. The
delivered system reprioritised these based on measurement and scope:

| Planned component | Delivered instead | Reason (detailed below) |
|---|---|---|
| Rebuild the extraction + OCR pipeline | **Consume the existing open dataset** on Hugging Face | Extraction is a separate, already-solved data-engineering track; the assistant uses its output (§4) |
| Knowledge graph over decisions/entities | **Structured metadata aggregation + lexical search** | The real query patterns are answered exactly by the metadata already indexed; a KG's cost was not justified for those patterns (§5) |
| Embeddings + hybrid retrieval + semantic reranking | **Lexical (multi-field BM25 + title boost)** | Measured: dense/hybrid did **not** beat lexical on this templated corpus; the benchmark caught it as a regression (§6) |
| Grounding, transparency, evaluation | **Delivered as planned** | Clickable ΑΔΑ citations, insufficient-evidence refusal, and a head-to-head benchmark |

**Measured results of the delivered system** (same 50,000-doc index, same model, only the system
changes): retrieval recall@5 **46% → 66%**, MRR **0.37 → 0.59**, quantitative exact-match
**0% → 92%**, off-topic refusal **0% → 88%**.

---

## 4. Text and Metadata: Using the Open Dataset Instead of Rebuilding Extraction + OCR

**What we did.** The assistant draws its text and metadata from the **already-published open
dataset** (`glossAPI/diavgeia`, ~33M decisions) rather than running a full document-extraction and
OCR pipeline inside the assistant.

**Why this is a deliberate boundary, not a skipped step.**

- **The extraction pipeline already exists as prior work.** Extracting clean text from Greek
  administrative PDFs is genuinely hard — dense legal phrasing, tables, stamps, signature blocks,
  scanned pages, and **broken character encodings in roughly 15% of documents** that decode to
  unusable glyphs. This was studied and solved separately: a reproducible pipeline that is
  **native-first** (`pymupdf4llm`, which is ~2,500× faster than OCR and gives excellent Markdown on
  healthy documents) with an **OCR fallback** for broken/scanned pages, benchmarked across ten
  methods. Among fallbacks, layout-aware **GlossAPI (Docling + RapidOCR)** best preserves structure,
  and **PaddleOCR v5** is the fastest quality option; Tesseract was excluded for poor Greek
  recognition. The **open dataset is the output of that pipeline.**
- **Separation of concerns.** Rebuilding extraction inside the assistant would couple two very
  different tracks. Full-corpus extraction is a **large-scale data-engineering effort**: the source
  PDFs for the full 76M-decision platform are on the order of **tens of terabytes**, require
  **privileged bulk and incremental data access**, and need heavy parallelised compute. The
  assistant's job is retrieval, grounding, and answering. Consuming a curated dataset lets the
  assistant **work today and scale by pointing its index at a larger slice of the same dataset**,
  independent of the extraction infrastructure.
- **Net effect.** The extracted, text-only corpus is compact (hundreds of GB for the full platform,
  versus tens of TB of PDFs), so it fits a normal search stack. Keeping extraction as an upstream
  data track — and consuming its published output — is the cleaner architecture.

**Open option.** If direct, high-throughput access to the raw document stream becomes available, the
same native-first + OCR-fallback pipeline extends to fresh or full-corpus extraction; nothing in the
assistant precludes it.

---

## 5. Structured Metadata and Lexical Search Instead of a Knowledge Graph

**What we did.** Instead of building a knowledge graph, the assistant answers relational and
quantitative questions through **exact Elasticsearch aggregation over the indexed metadata**, and
everything else through **lexical retrieval over the raw text**.

**Why.**

- **The metadata already encodes the relations a graph would model.** Every decision carries its
  organisation, signers, units, decision type, thematic categories, issue date, and related-ΑΔΑ
  references. Questions such as *"how many decisions did organisation X issue"*, *"…of type Y"*,
  *"…in period Z"*, or *"which bodies issued the most"* are answered **exactly** by a database
  aggregation over these fields — measured at **0% → 92%** exact-match on quantitative questions,
  where the previous approach could not count at all. For the actual citizen query patterns
  (counts, breakdowns, document lookup, grounded Q&A), a graph adds no accuracy over this.
- **A knowledge graph carries real cost and prerequisites we did not have.** Building a reliable
  graph needs **consistent entity normalisation** (canonicalising persons, legal references,
  locations, and financial amounts into stable entities) and **authoritative master-data
  registries** for organisations, units, signers, and legal acts — neither of which was available
  to us. It also needs a dedicated graph store to build and maintain. On top of this, the corpus is
  **heavily templated** (see §6), which makes automatic relation extraction from the raw text less
  reliable.
- **Simpler, exact, and verifiable wins here.** The metadata-driven path is deterministic — a count
  is computed, not estimated — and every answer is grounded in specific decisions. That is more
  trustworthy for a public-transparency tool than relations inferred into a graph.

**Open option.** A knowledge graph remains a natural future extension **if** multi-hop relational
use cases (e.g. amendment/revocation chains, co-signature networks) become priorities *and*
normalised entity registries become available to build it on.

---

## 6. Lexical (BM25) Retrieval Instead of Hybrid / Embedding-based Retrieval

**What we did.** Retrieval is **lexical**: multi-field BM25 over the decision text with a **boosted
title/subject**. We built and evaluated dense (embedding) and hybrid retrieval, and **did not adopt
them**, because they did not improve results on this corpus.

**The measurement.** On the same benchmark (recall@5), on the same index:

| Retrieval method | recall@5 |
|---|---|
| Single-field BM25 (old baseline) | 46% |
| **Multi-field BM25 + boosted title (delivered)** | **66%** |
| Dense (embeddings only) | 6–14% |
| Hybrid (BM25 + dense, RRF fusion) | 52–54% |

The lexical, title-boosted approach is the clear winner; **hybrid was a measurable regression**, and
the benchmark caught it before it could ship.

**Why dense loses on this corpus — the root cause.** Διαύγεια decisions are **heavily templated**:
hundreds of decisions share near-identical subjects (e.g. standard acceptance-of-results or ranking
templates). A separate boilerplate analysis confirmed that this templated structure is *pervasive*
across the corpus. Dense embeddings group documents **by meaning**, so they cannot distinguish
near-duplicate templated documents for **exact-document retrieval** — precisely what a
citation-grounded assistant needs. BM25 wins because it keys on the **rare distinguishing tokens**
that identify a specific act: protocol numbers, competition codes (e.g. "ΣΟΧ 3/2025"), and personal
or organisation names.

**A consistency worth noting.** The boilerplate study *deliberately* used embeddings (and avoided
BM25) to find templates — because embeddings group by meaning, which is exactly what surfaces
reusable templates. The **same property** that makes embeddings good at finding templates makes them
**poor at exact-document retrieval** in a templated corpus. Lexical search is therefore the right
tool for this job, not a fallback.

**Open option.** The embedding/hybrid code is retained in isolation and could be revisited with a
**stronger embedder** (e.g. a larger multilingual or a hosted embedding model) or on a
differently-structured corpus, if a future measurement shows a gain.

---

## 7. Summary of Changes and Open Options

| Area | Original plan | Delivered | Basis for the change | Open future option |
|---|---|---|---|---|
| Text & metadata | Rebuild extraction + OCR pipeline | Consume the open dataset | Separation of concerns; the pipeline exists and the dataset is its output | Extend extraction to fresh/full corpus given raw-stream access |
| Relational layer | Knowledge graph | Structured metadata aggregation + lexical search | Metadata already answers the target questions exactly (0→92%); a KG needs normalisation + registries we lacked | Add a KG if multi-hop use cases + normalised registries arrive |
| Retrieval | Embeddings + hybrid + reranking | Multi-field BM25 + title boost | Measured: hybrid did not beat lexical on this templated corpus | Retest with a stronger embedder / different corpus |
| Grounding & evaluation | Citations, transparency, benchmark | Delivered as planned | — | — |

**In one sentence:** we prioritised the components that measurably improve a
citation-grounded, exact-answering assistant over this specific corpus — an indexer, multi-field
lexical retrieval, exact structured aggregation, and grounding — and deprioritised components
(full extraction rebuild, knowledge graph, hybrid retrieval) whose cost was not justified by the
evidence or the target use cases, while keeping each as a clearly defined future option.
