# Insurellm Expert Assistant

English | [فارسی](README.fa.md)

A Retrieval-Augmented Generation (RAG) chatbot that answers questions about **Insurellm**, a fictional insurance technology company. It finds the relevant passages in a folder of Markdown documents, passes them to an LLM, and shows the answer next to the sources it used.

The project also includes a 150-question test set and a dashboard for measuring retrieval and answer quality.

## How it works

```mermaid
flowchart LR
    KB[Markdown knowledge base] --> C[Split into chunks]
    C --> E[Embed with all-MiniLM-L6-v2]
    E --> DB[(Chroma vector_db)]
    Q[User question] --> R[Retrieve top 5 chunks]
    DB --> R
    R --> L[gpt-oss-120b on Groq]
    L --> A[Answer and sources]
```

1. **Ingest:** documents are split into 1,000-character chunks with a 200-character overlap, embedded locally, and stored in Chroma.
2. **Retrieve:** the question, combined with the user's earlier messages, is used to find the 5 closest chunks.
3. **Answer:** the chunks and the conversation history are sent to the LLM.

## Tech stack

| Part | Tool |
|---|---|
| UI | Gradio |
| RAG pipeline | LangChain |
| Vector database | Chroma |
| Embeddings | `all-MiniLM-L6-v2` (Hugging Face, runs locally) |
| LLM | `openai/gpt-oss-120b` through the Groq API |
| Package manager | uv |

## Getting started

You need Python 3.12+, [uv](https://docs.astral.sh/uv/) and a [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/shsara9275/Rag.git
cd Rag
uv sync
```

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Never commit this file. It is already listed in `.gitignore`.

Start the chatbot:

```bash
uv run app.py
```

It opens in your browser. The embedding model is downloaded on the first run.

Example questions:

- Who founded Insurellm?
- Who won the IIOTY award in 2023?

### Rebuilding the vector database

A ready-made database is included in `vector_db/`. If you change anything in `knowledge-base/`, rebuild it:

```bash
uv run implementation/ingest.py
```

This replaces the existing collection.

## Evaluation

```bash
uv run --with litellm evaluator.py
```

`litellm` is imported by the evaluation code but is not yet listed in `pyproject.toml`, so it is added on the command line.

The dashboard runs two separate evaluations:

| Evaluation | Metrics | Calls the LLM? |
|---|---|---|
| Retrieval | MRR, nDCG, keyword coverage | No |
| Answers | Accuracy, completeness, relevance (1–5, scored by an LLM judge) | Yes, twice per question |

The full answer evaluation makes about 300 API calls, so check your Groq rate limits first.

The questions in `evaluation/tests.jsonl` cover seven categories: direct fact, temporal, spanning, comparative, numerical, relationship and holistic.

## Project structure

```text
├── app.py                  # Chatbot UI
├── evaluator.py            # Evaluation dashboard
├── implementation/         # Main RAG pipeline, used by the app
│   ├── ingest.py           # Builds vector_db
│   └── answer.py           # Retrieves context and answers
├── pro_implementation/     # Advanced pipeline (work in progress)
├── evaluation/             # Test questions and metrics
├── knowledge-base/         # 76 Markdown source documents
│   ├── company/
│   ├── contracts/
│   ├── employees/
│   └── products/
├── vector_db/              # Ready-made Chroma database
└── preprocessed_db/        # Database for the advanced pipeline (empty)
```

## Work in progress

`pro_implementation/` explores a more advanced pipeline: LLM-based chunking with headlines and summaries, query rewriting, and LLM re-ranking. It is **not connected to the app and does not run end to end yet**. Its ingestion and answering steps still use different embedding models, and its database has not been built.
