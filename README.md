# RAG Assistant

A clean, beginner-friendly **Retrieval-Augmented Generation (RAG)** assistant that answers questions over your own PDF documents — with a vector database, embeddings, and citation-backed responses.

![demo](docs/screenshots/demo.gif)

## Why this project?

Most people use AI as a black box. This repo is a small, readable, end-to-end RAG pipeline — from PDF → chunks → embeddings → vector store → retrieval → LLM answer — written so a beginner (student, non-tech background, or working professional) can follow every step.

It fills a real gap: the material that explains *why* RAG works is much harder to find than the material that shows *how* to call an API.

## Features

- 📄 Load PDFs from a folder
- ✂️ Smart chunking with overlap
- 🔢 Embeddings (OpenAI or free local model)
- 🗄️ Vector store (ChromaDB)
- 🔍 Top-k retrieval
- 🤖 LLM answer with source citations
- 🖥️ Simple Streamlit UI
- 🆓 Works with free/local models too

## Architecture

```text
PDF → Chunking → Embeddings → ChromaDB
                                   ↓
User query → Embed query → Similarity search → Top-k chunks
                                   ↓
                        LLM (chunks + query) → Answer + citations
```

See [docs/architecture.md](docs/architecture.md) for details.

## Quick Start

```bash
git clone https://github.com/Developer-Vinayak/rag-assistant.git
cd rag-assistant
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # add your API key
streamlit run app.py
```

## Usage

1. Put your PDFs in `data/sample_docs/`
2. Click **Ingest** in the UI (or run `python -m src.ingest`)
3. Ask questions — answers come with cited chunks

## Roadmap

- [ ] Support `.txt`, `.md`, `.docx`
- [ ] Local embedding model (sentence-transformers)
- [ ] Hybrid search (keyword + semantic)
- [ ] Chat history / memory
- [ ] Deploy to HuggingFace Spaces

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md). Look for `good first issue` labels.

## License

MIT © Vinayak Mishra
