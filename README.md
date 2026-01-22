# LangChain Document Processing & Embeddings (PDF/TXT/HTML/JSON)

This project demonstrates how to load documents from multiple sources (PDF, TXT, HTML files and JSON APIs), split the content into smaller chunks using LangChain text splitters, and generate embeddings using HuggingFace Sentence Transformers or Ollama (local/offline). This workflow is commonly used to build RAG (Retrieval Augmented Generation) systems such as document-based chatbots.

## What this project covers
- Document Loaders:
  - PDF: PyPDFLoader
  - TXT: TextLoader
  - HTML: BSHTMLLoader
  - JSON: requests API fetch
- Text Splitters:
  - RecursiveCharacterTextSplitter (for PDF/TXT)
  - HTMLHeaderTextSplitter (for HTML headings based splits)
  - RecursiveJsonSplitter (for JSON chunking)
- Embeddings:
  - HuggingFaceEmbeddings (recommended)
  - OllamaEmbeddings (local)

## Tech Stack
Python 3.10+, LangChain, LangChain Community, LangChain Text Splitters, LangChain HuggingFace, sentence-transformers, python-dotenv, requests, bs4, pypdf, Ollama (optional).

## Folder Structure
GENERATIVE AI/
│── Catalogue_Havells_Consumer_Industrial_Fans.pdf
│── cosmics.txt
│── file.html
│── notebook.ipynb
│── .env (optional)
│── README.md


## Installation
Create and activate environment (recommended):
- Conda:
```bash
conda create -n genai python=3.11 -y
conda activate genai


pip install -U langchain langchain-community langchain-text-splitters langchain-huggingface
pip install -U python-dotenv requests bs4 pypdf
pip install -U sentence-transformers
