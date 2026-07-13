# Retrieval-Augmented Generation (RAG)

**Retrieval-Augmented Generation (RAG)** is an architectural pattern that optimizes Large Language Model (LLM) outputs by pulling relevant, authoritative information from an external knowledge base before generating a response. It serves as a bridge connecting a generic model's reasoning capabilities with an organization's secure, up-to-date documentation without the extreme costs of retraining or fine-tuning. 

The core infrastructure operates in a four-stage loop:

```mermaid
graph LR
    A[User Query] --> B[1. Retrieval<br>Search Vector/DB]
    B --> C[2. Augmentation<br>Enrich Prompt Context]
    C --> D[3. Generation<br>LLM Output]
```

---

## The Production RAG Pipeline

Standard implementation architectures are built using a definitive two-part framework:

### Part 1: The Ingestion & Indexing Pipeline (Data Prep)
* **Document Parsing:** Files like PDFs, manuals, and internal wikis are extracted into raw text.
* **Chunking:** Text blocks are split into optimal semantic chunks (typically 200–500 tokens) so the context is focused enough for quick indexing.
* **Vector Embeddings:** A specialized mathematical embedding model converts those text chunks into multi-dimensional numerical values (vectors) that capture semantic meaning.
* **Vector Database:** The vectors are stored in specialized indices (e.g., Pinecone, Qdrant, Milvus) for rapid mathematical lookup.

### Part 2: The Retrieval & Inference Pipeline (Query Time)
* **Vectorizing the Query:** A user submits a query, which is immediately transformed into a vector using the exact same embedding model.
* **Semantic Retrieval:** The system performs a nearest-neighbor search inside the vector database to pull the most conceptually relevant document chunks.
* **Prompt Augmentation:** The retrieved textual data snippets are injected directly into the LLM's prompt context wrapper along with the user's original question.
* **Grounded Generation:** The hyper-intelligent LLM uses the newly provided reference facts to draft an accurate, specific response complete with source citations.

---

## Advanced Architectural Patterns

Modern enterprise RAG architectures go beyond basic similarity search to combat hallucinations and low retrieval precision:

* **Hybrid Search & RRF:** Combines semantic vector searching with classic keyword matching (BM25). It applies [Reciprocal Rank Fusion (RRF)](https://substack.com) formulas to perfectly retrieve both conceptual meanings and strict, exact product serial numbers.
* **Cross-Encoder Reranking:** Rather than trusting a standard database top-k cut-off, a lightweight secondary model aggressively reranks the top 20–50 chunks to isolate the exact 3–5 highest-quality passages before feeding the LLM.
* **Parent-Child Retrieval:** Indexes very granular, tiny "child" snippets (100 tokens) for crisp search precision, but retrieves the much larger "parent" document block (full page/section) to supply the LLM with robust surrounding context.
* **GraphRAG:** Integrates formal structural knowledge graphs alongside flat vector databases. This maps entity dependencies explicitly, solving complex "multi-hop" queries across broad systems.
