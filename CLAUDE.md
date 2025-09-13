# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a maternity RAG (Retrieval-Augmented Generation) system designed to answer maternity-related questions using PDF documents as the knowledge base. The system uses Streamlit for the web interface and Python for the backend processing.

## Development Setup

Since this is a Python-based project with Streamlit:

```bash
# Install dependencies (create requirements.txt first)
pip install -r requirements.txt

# Run the Streamlit application
streamlit run app.py

# For development with hot reload
streamlit run app.py --server.runOnSave true
```

## Project Structure

This is a RAG application that will typically include:
- PDF processing and text extraction
- Vector embeddings for document chunks
- Vector database for similarity search
- LLM integration for answer generation
- Streamlit frontend for user interaction

## Common Commands

```bash
# Install common dependencies for RAG applications
pip install streamlit langchain openai chromadb pypdf2 sentence-transformers

# Run linting (if using)
python -m flake8 .
python -m black .

# Run tests (if using pytest)
python -m pytest

# Export dependencies
pip freeze > requirements.txt
```

## Architecture Notes

The maternity RAG system will likely follow this pattern:
1. **Document Ingestion**: PDF processing and chunking
2. **Embedding Generation**: Convert text chunks to vector embeddings
3. **Vector Storage**: Store embeddings in a vector database
4. **Query Processing**: Convert user questions to embeddings
5. **Retrieval**: Find relevant document chunks via similarity search
6. **Generation**: Use LLM to generate answers based on retrieved context
7. **Streamlit Interface**: Web UI for user interaction

## Language and Framework

- **Primary Language**: Python
- **Web Framework**: Streamlit
- **Purpose**: Maternity-focused RAG system using PDF knowledge base