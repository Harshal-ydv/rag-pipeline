# 🤖 RAG Pipeline

A lightweight, local-first **Retrieval-Augmented Generation (RAG)** system that enables you to chat with your documents using AI. Built with Python and powered by Ollama for 100% privacy-focused document Q&A.

[![Python Version](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 🎯 What is RAG?

RAG (Retrieval-Augmented Generation) enhances AI by retrieving relevant information from your documents before generating answers. Instead of relying solely on training data, the AI gets context from your specific files, ensuring accurate and grounded responses.

## ✨ Features

- **Semantic Search** - Finds relevant information by meaning, not just keywords
- **Local AI Models** - Uses Ollama for complete privacy
- **Markdown Support** - Automatically indexes all `.md` files in the `docs/` folder
- **Fast Retrieval** - Cosine similarity-based vector search
- **Interactive Chat** - Command-line interface for natural Q&A
- **Context-Aware Answers** - Retrieves top-3 most relevant chunks per question

## 🔧 Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                         RAG PIPELINE                              │
└──────────────────────────────────────────────────────────────────┘

                    INDEXING PHASE (Startup)
                    ═══════════════════════
                             
    ┌─────────────────┐
    │  docs/*.md      │
    │  (Documents)    │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Text Chunking   │  Split by paragraphs (\n\n)
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Embed Model     │  nomic-embed-text
    │ (Ollama)        │  Text → 768-dim vectors
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Vector Store    │  NumPy array (in-memory)
    │ [chunk_vectors] │
    └─────────────────┘


                    QUERY PHASE (Runtime)
                    ═══════════════════════

    ┌─────────────────┐
    │ User Question   │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Embed Question  │  Question → vector
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Cosine          │  Compare with all chunks
    │ Similarity      │  Find top-3 matches
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Retrieve        │  Get matching text chunks
    │ Context         │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ LLM Generation  │  qwen3:4b-instruct
    │ (Ollama)        │  Context + Question → Answer
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Final Answer    │  Grounded response
    └─────────────────┘
```

## 📦 Prerequisites

- **Python 3.12+**
- **[Ollama](https://ollama.ai)** running locally
- **uv** (Python package manager) - [Installation guide](https://docs.astral.sh/uv/getting-started/installation/)

### Setting up Ollama

1. Install Ollama from [ollama.ai](https://ollama.ai)
2. Pull the required models:

```bash
ollama pull nomic-embed-text
ollama pull qwen3:4b-instruct-2507-q4_K_M
```

3. Verify Ollama is running:
```bash
ollama list
```

## 🚀 Installation

1. **Clone the repository**
```bash
git clone https://github.com/Harshal-ydv/rag-pipeline.git
cd rag-pipeline
```

2. **Install dependencies using uv**
```bash
uv sync
```

Alternatively, with pip:
```bash
pip install -r requirements.txt
```

3. **Add your documents**

Place your markdown files in the `docs/` directory:
```bash
docs/
  ├── employee_handbook.md
  ├── company_policies.md
  └── technical_documentation.md
```

## 💻 Usage

### Run the RAG pipeline

```bash
python rag.py
```

### Interactive Session

```
Indexed 42 chunks

Ask: What are the office hours?
[Retrieved context will be displayed]

The office is open from 9:30 AM to 6:30 PM, Monday to Saturday. 
It's closed on Sundays and company holidays.

Ask: 
```

### Exiting

Press `Ctrl+C` to exit the interactive session.

## ⚙️ Configuration

You can modify these constants in `rag.py`:

```python
OLLAMA = "http://localhost:11434"           # Ollama server URL
EMBED_MODEL = "nomic-embed-text"            # Embedding model
CHAT_MODEL = "qwen3:4b-instruct-2507-q4_K_M"  # Chat model
```

### Adjusting Retrieval

Change the number of chunks retrieved per query:

```python
def retrieve(question, k=3):  # Change k=3 to k=5 for more context
```

## ⚠️ Limitations

- **In-Memory Storage**: All vectors are stored in RAM; no persistence between runs
- **Simple Chunking**: Splits only on double newlines (paragraphs)
- **Re-indexing**: Documents are re-indexed on every startup
- **No Metadata**: Chunks don't track source file or location
- **Fixed Context Window**: Always retrieves top-3 chunks regardless of relevance score

## 🚀 Future Enhancements

Potential improvements for this project:

- [ ] **Vector Database**: Integrate ChromaDB/Pinecone for persistence
- [ ] **Advanced Chunking**: Implement overlapping windows and semantic splitting
- [ ] **Web UI**: Add Gradio/Streamlit interface
- [ ] **Multi-format Support**: Support PDF, DOCX, TXT files
- [ ] **Metadata Tracking**: Store source file and chunk position
- [ ] **Reranking**: Add cross-encoder for better relevance scoring
- [ ] **Chat History**: Maintain conversation context across questions
- [ ] **Hybrid Search**: Combine semantic + keyword search
- [ ] **Streaming Responses**: Real-time token generation display

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Author:** [Harshal-ydv](https://github.com/Harshal-ydv)
