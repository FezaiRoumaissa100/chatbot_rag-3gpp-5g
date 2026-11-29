<div align="center">

# ChatGPP · RAG chatbot for 3GPP 5G specifications

Ask questions about the 5G system in English or French. Every answer is grounded in the official 3GPP documents, cites its section, and says so when the information is not there.

[![3GPP TS 23.501](https://img.shields.io/badge/3GPP-TS%2023.501-0055A4)](https://www.3gpp.org/ftp/Specs/archive/23_series/23.501/)
[![3GPP TS 24.501](https://img.shields.io/badge/3GPP-TS%2024.501-0055A4)](https://www.3gpp.org/ftp/Specs/archive/24_series/24.501/)
[![3GPP TS 23.502](https://img.shields.io/badge/3GPP-TS%2023.502-0055A4)](https://www.3gpp.org/ftp/Specs/archive/23_series/23.502/)
[![3GPP TS 33.501](https://img.shields.io/badge/3GPP-TS%2033.501-0055A4)](https://www.3gpp.org/ftp/Specs/archive/33_series/33.501/)
[![Release](https://img.shields.io/badge/Release-17%20%7C%2018-6f42c1)](#multi-release-and-multilingual)

[![arXiv RAG](https://img.shields.io/badge/arXiv-2005.11401-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2005.11401)
[![arXiv BGE M3](https://img.shields.io/badge/arXiv-2402.03216-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2402.03216)
[![arXiv RAGAS](https://img.shields.io/badge/arXiv-2309.15217-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2309.15217)
[![HF bge-base](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-bge--base--en--v1.5-FFD21E)](https://huggingface.co/BAAI/bge-base-en-v1.5)
[![HF bge-m3](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-bge--m3-FFD21E)](https://huggingface.co/BAAI/bge-m3)
[![HF reranker](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-bge--reranker--v2--m3-FFD21E)](https://huggingface.co/BAAI/bge-reranker-v2-m3)

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446)](https://www.trychroma.com/)
[![Gemini](https://img.shields.io/badge/Gemini%20API-4285F4?logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Ollama](https://img.shields.io/badge/Ollama-local%20LLMs-000000?logo=ollama&logoColor=white)](https://ollama.com/)
[![RAGAS](https://img.shields.io/badge/evaluated%20with-RAGAS-2ea44f)](https://docs.ragas.io/)

</div>

> INSAT, RT5, *Futurs réseaux mobiles*, mini-project 2026/2027. Supervised by Dr Mériem Afif.


| Manuscript | Presentation |
| :---: | :---: |
| [![Manuscript Screenshot](figs/paper_screenshot.png)](manuscript.pdf) | [![Presentation Screenshot](figs/presentation_screenshot.png)](presentation.pdf) |
| [Read the Paper](manuscript.pdf) | [View the Slides](presentation.pdf) |

### Prototype Demo
![Prototype Demo](figs/prototype.gif)



## Highlights

- **Grounded answers with verified citations.** Every claim ends with `[TS 24.501, Section 5.5.1.2]`. The UI turns citations into chips that open the source passage and shows whether each cited section really was in the retrieved context.
- **Four specifications, two releases.** TS 23.501, 24.501, 23.502, 33.501 in Release 17 and 18, with a `Compare` mode that contrasts both releases.
- **French and English.** Questions are translated for retrieval; the answer comes back in the language of the question (or the one you ask for: *"explain the AMF in French"*).
- **Cloud or local LLM.** Gemini API or any Ollama model, switchable from the UI.
- **Honest evaluation.** One script runs every ablation (router, reranker, hybrid, K, embeddings, rerankers, corpus size, releases, languages) and warns when a configuration cannot reach its expected sections.

## Architecture

```mermaid
flowchart LR
    Q[Question] --> P[Language and follow-up handling<br/>translate, condense, small talk]
    P --> R[Router<br/>spec and release]
    R --> V[Dense search<br/>ChromaDB + BGE]
    R --> B[BM25<br/>3GPP tokenizer]
    V --> F[Weighted RRF fusion]
    B --> F
    F --> X[Cross-encoder reranker]
    X --> C[Spec coverage selection]
    C --> G[LLM: Gemini or Ollama]
    G --> A[Cited answer<br/>+ citation check]
```

| Stage | Code | Notes |
|---|---|---|
| Ingestion | `src/ingestion/` | `.docx` parser (headings, tables, merged cells), structural chunker with `[spec, release, section]` header, table-aware splitting |
| Indexing | `src/indexing/` | One Chroma collection per embedding model, one shared BM25 index |
| Retrieval | `src/retrieval/` | Router, query processor, hybrid retriever, reranker |
| Generation | `src/generation/` | Provider-agnostic LLM layer, grounded prompt, citation verifier |
| API and UI | `src/app.py`, `interface/` | FastAPI with SSE streaming, React + Vite liquid-glass interface |

## Quick start

```bash
pip install -r requirements.txt
cd interface && npm install && cd ..
```

1. Put the `.docx` specifications in `data/raw/` with this naming (the release is the major version):
   `TS_23.501_V18.12.0.docx`, `TS_24.501_V18.14.0.docx`, `TS_23.502_V18.x.y.docx`, `TS_33.501_V18.x.y.docx`, and optionally the `V17.x.y` files.
2. Create `.env`: `LLM_API_KEYS=key1,key2` for Gemini (optional if you only use Ollama).
3. Build the knowledge base, then run:

```bash
python -m src.corpus                         # shows what was discovered
python src/ingestion/parser.py
python src/ingestion/chunker.py
python -m src.indexing.build_index --all     # bge-base, bge-m3, e5-base + BM25
python main.py                               # backend :8000 + UI :5173
```

**Local LLM:** `ollama pull qwen2.5:7b-instruct`, then pick it in the top bar of the UI.
Ollama's default context is too small for 15 chunks, so the code sets `num_ctx=16384` (`config.yaml`).

## Multi-release and multilingual

| Release selector | Behaviour |
|---|---|
| Auto | Rel-18 by default; "Rel-17" in the question switches release |
| Rel-18 / Rel-17 | Restrict retrieval to that release |
| Compare | Retrieves both releases and answers as *unchanged / changed / only in*, with release-tagged citations |

Reply language (top bar menu): *same as my question* (default) or *always English*. Citations, refusal sentence, acronyms, message and IE names always stay in English.

## Evaluation

```bash
python evaluation/tools/inspect_index.py                       # what is really indexed
python evaluation/eval_05_retrieval_suite.py --suite core --debug 5
python evaluation/eval_05_retrieval_suite.py --suite all       # k, embeddings, rerankers, scope, release, multilingual
python evaluation/eval_04_llm_comparison.py --llms gemini:gemini-3.5-flash-lite ollama:qwen2.5:7b-instruct
python evaluation/eval_03_generation.py                        # RAGAS on the chosen configuration
```

Datasets: `eval_dataset.json` (33 questions: 20 single-spec, 10 cross-spec, 3 out-of-corpus), `eval_dataset_ext.json` (TS 23.502, TS 33.501, Release 17), `eval_dataset_fr.json` (French).

### Retrieval results (30 in-corpus questions, K=15, pool=30, TS 23.501 and 24.501 only)

| Configuration | Recall@15 | Full hit | MRR | Cross-spec recall |
| :--- | :--- | :--- | :--- | :--- |
| Full pipeline (soft routing + coverage) | 0.783 | 0.700 | 0.628 | 0.55 |
| Hard routing (legacy) | 0.767 | 0.667 | 0.653 | 0.50 |
| No routing | 0.800 | 0.733 | 0.628 | 0.60 |
| No reranker | **0.833** | **0.767** | **0.688** | 0.60 |
| Vector only | 0.800 | 0.733 | 0.628 | 0.60 |
| BM25 only | 0.733 | 0.633 | 0.598 | 0.50 |

With 30 questions one question moves recall by about 0.03, so differences under 0.05 are noise. Findings so far: single-spec questions reach 0.90 to 1.00; cross-spec questions are the weak spot (0.50 to 0.60); the MiniLM reranker does not help once the candidate pool is 30. An earlier ablation that concluded the opposite used a pool of 15, which leaves nothing to rerank.

### Generation results (RAGAS, earlier pipeline)

Faithfulness 0.964, answer relevancy 0.795, answer correctness 0.638. Re-run `eval_03` to refresh these on the final configuration.

## Configuration

Everything is in `config.yaml`: embedding and reranker aliases, `top_k`, `candidate_pool`, `mode` (hybrid, vector, bm25), `routing` (off, hard, soft), `coverage`, default LLM, Ollama context size, `answer_language`.

## API

`POST /chat/stream` (SSE events `meta`, `sources`, `token`, `done`, `error`), `POST /chat`, `GET /models`, `GET /corpus`, `GET /health`.

## Project structure

```
├── main.py                 launches backend and frontend
├── config.yaml
├── src/
│   ├── app.py  pipeline.py  config.py  corpus.py
│   ├── ingestion/          parser.py  chunker.py  inspect/
│   ├── indexing/           embedder.py  build_index.py
│   ├── retrieval/          router  query_processor  hybrid  vector_search  bm25_search  reranker  selection  tokenizer
│   └── generation/         llm.py  generator.py  prompt.py  citations.py
├── interface/              React + Vite UI
├── evaluation/             datasets, eval_03/04/05, tools/
└── tests/                  pytest
```

## Limitations and next steps

- Cross-spec recall is the main weakness; ideas: query decomposition (one sub-question per spec), a reranker fine-tuned on 3GPP text, parent-section context expansion.
- Section numbers of the extended dataset must be checked with `evaluation/tools/verify_dataset.py`.
- `.docx` parsing drops figures; message flows drawn as images are not searchable.
- Generation metrics depend on an LLM judge and on the free-tier quota of the Gemini API.

## References

- Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*, NeurIPS 2020. [arXiv:2005.11401](https://arxiv.org/abs/2005.11401)
- Chen et al., *BGE M3-Embedding*, 2024. [arXiv:2402.03216](https://arxiv.org/abs/2402.03216)
- Es et al., *RAGAS: Automated Evaluation of Retrieval Augmented Generation*, 2023. [arXiv:2309.15217](https://arxiv.org/abs/2309.15217)
- Robertson and Zaragoza, *The Probabilistic Relevance Framework: BM25 and Beyond*, 2009.
- 3GPP TS 23.501, 24.501, 23.502, 33.501, Release 17 and 18. [3GPP archive](https://www.3gpp.org/ftp/Specs/archive/)
