# Retrieval-Augmented Generation (RAG)

**Retrieval-Augmented Generation (RAG)** is an architectural pattern that optimizes Large Language Model (LLM) outputs by pulling relevant, authoritative information from an external knowledge base before generating a response. It serves as a bridge connecting a generic model's reasoning capabilities with an organization's secure, up-to-date documentation without the extreme costs of retraining or fine-tuning. 

The core infrastructure operates in a four-stage loop:

```mermaid
graph LR
    A[User Query] --> B[1. Retrieval<br>Search Vector/DB]
    B --> C[2. Augmentation<br>Enrich Prompt Context]
    C --> D[3. Generation<br>LLM Output]
```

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

# Retrieval-Augmented Generation (RAG) Process Architecture

### Phase 1: Ingestion and Indexing (Off-Line)
1. **What it does:** It processes the split blocks of raw data resulting from the "Text Chunking" stage.
1. **Output:** It translates those written phrases into dense arrays of decimal numbers called vectors. These numerical patterns capture the deeper semantic meaning, context, and intent of the document chunks rather than just simple words.
1. **Destination:** These translated vector arrays are directly loaded into the Vector Database for spatial storage.

### Phase 2: Retrieval and Generation (On-Line)
1. **What it does:** When an end-user submits a new question ("User Query"), it passes through the exact same Text Converter at runtime.
1. **Output:** The converter converts that live question into a dynamic Query Embedding vector.
1. **Destination:** The system uses this newly generated query vector to run a mathematical "Search" lookup against the database, pulling the exact text blocks that are closest in meaning.

```mermaid
graph TB
    %% Define Global Style Archetypes
    classDef offline fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a;
    classDef online fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,color:#14532d;
    classDef db fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a;
    classDef llm fill:#fff7ed,stroke:#ea580c,stroke-width:2px,color:#7c2d12;

    subgraph Phase1 [PHASE 1: INGESTION and INDEXING]
        A[Data Sources<br>PDFs, Wikis, Manuals]:::offline --> B[Data Prep & Cleaning]:::offline
        B --> C[Text Chunking]:::offline
        C --> D[Text Converter]:::offline
        D --> E[(Vector Database)]:::db
    end

    subgraph Phase2 [PHASE 2: RETRIEVAL and GENERATION]
        F[User Query]:::online --> G[Query Converter]:::online
        G --> H[Search]:::online
        E <-->|Vector Match| H
        H -->I[LLM Prompt Augmentation]:::online
        I -->|Context Prompt| J[LLM Generation<br>ChatGPT, Claude]:::llm
        J --> K([Final Answer]):::llm
    end
```

