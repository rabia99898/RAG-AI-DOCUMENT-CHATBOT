# RAG-Based AI Document Chatbot

A production-ready Retrieval-Augmented Generation (RAG) chatbot that answers questions from uploaded documents using Large Language Models.

## Features
- PDF document upload
- Text chunking & embeddings
- FAISS vector database
- Context-aware answers
- FastAPI backend
- Streamlit frontend
- Cloud deployment

## Tech Stack
Python, FastAPI, LangChain, OpenAI, FAISS, Streamlit

## How It Works
1. Upload document
2. Generate embeddings
3. Store in vector DB
4. Retrieve relevant context
5. LLM generates answer

## Installation
```bash
pip install -r requirements.txt
uvicorn backend.main:app --reload
streamlit run frontend/app.py
