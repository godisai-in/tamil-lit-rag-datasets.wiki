# Tamil literature datasets for RAG

[Problem statement](https://github.com/tossconf/TossHack26-ProblemStatements/issues/1) | [Issues](https://github.com/godisai-in/tamil-lit-rag-datasets/issues) | [Project board](https://github.com/orgs/godisai-in/projects/9)

This is the intended approach. It is a starting point: change it through discussion on an issue.

## What we are building

A tool that takes a Tamil literary text such as Aathichoodi and produces clean, structured datasets that others can use to build question answering over that text.

## Intended approach

1. Keep the literary structure. A verse is the unit of retrieval; we do not cut text into fixed-size pieces.
2. Normalise Unicode (NFC) without changing the wording.
3. Produce two datasets: verse records for retrieval, and question, positive and hard-negative triples for embedding training.
4. Start with an existing multilingual embedding model plus BM25 keyword search, and measure it.
5. Fine-tune only after the baseline is measured, and keep it only if the numbers improve.

## Design

```mermaid
flowchart LR
    A[Source text and licence] --> B[Normalise]
    B --> C[Structure-aware chunker]
    C --> D[(Verse records)]
    D --> E[Question and negative generator]
    E --> F[(Training triples)]
    D --> G[Vector index]
    D --> H[BM25 index]
    G --> I[Rank fusion]
    H --> I
    I --> J[API and test screen]
    J --> K[Recall@K and MRR report]
```

## Sample workflow

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant App
    participant Index
    Dev->>App: Upload a text with its source and licence
    App->>App: Normalise and split into verses
    App-->>Dev: Show the verses for checking
    Dev->>App: Build dataset
    App->>Index: Store embeddings and keywords
    Dev->>App: Ask a question
    App->>Index: Search both and fuse the ranks
    Index-->>App: Matching verses
    App-->>Dev: Verses with work, section and number
    Dev->>App: Export dataset
```

Sample record:

```json
{"work": "Aathichoodi", "section": "uyir varukkam", "verse": 1,
 "text": "அறம் செய விரும்பு", "commentary": null,
 "source": "<where it came from>", "licence": "<licence>"}
```

## Plan

| Stage | Issues | Done when |
|---|---|---|
| Data | [1](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/1), [2](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/2), [3](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/3), [4](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/4) | Three works are stored as verse records with sources |
| Baseline | [6](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/6), [7](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/7), [8](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/8) | A question returns verses and the measures are reported |
| Training data | [5](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/5) | Triples are generated and a sample is hand checked |
| Fine-tuning | [9](https://github.com/godisai-in/tamil-lit-rag-datasets/issues/9) | Compared with the baseline |

## Open questions

- Which three works come first?
- Where do hand-written test questions come from, and who checks them?
- How are old literary words handled when a question uses modern Tamil?
