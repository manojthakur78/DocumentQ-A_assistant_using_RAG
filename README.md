# 📄 Document Q&A Assistant using RAG

A Retrieval-Augmented Generation (RAG) based Document Question Answering system built with LangChain, Hugging Face Embeddings, and Astra DB Vector Store.

## 🚀 Features

- Upload a PDF document
- Extract text using PyPDFLoader
- Split documents into chunks
- Generate embeddings using Hugging Face (`BAAI/bge-small-en-v1.5`)
- Store embeddings in Astra DB Vector Store
- Retrieve the most relevant document chunks
- Answer user queries based on the uploaded document

## 🛠️ Tech Stack

- Python
- LangChain
- Hugging Face Embeddings
- Astra DB
- PyPDF
- Google Colab
- Astrapy

## 📂 Project Workflow

1. Install required libraries.
2. Load API keys and tokens.
3. Upload the PDF document.
4. Extract text from the PDF.
5. Split the document into chunks.
6. Generate embeddings.
7. Store embeddings in Astra DB.
8. Retrieve relevant chunks based on user queries.

## 📦 Installation

```bash
pip install langchain langchain-community langchain-huggingface \
langchain-text-splitters langchain-astradb \
astrapy cassio sentence-transformers \
huggingface_hub pypdf
```

## 🔑 Environment Variables

Create the following secrets in Google Colab:

- `ASTRA_DB_APPLICATION_TOKEN`
- `ASTRA_DB_API_ENDPOINT`
- `HF_TOKEN`

## ▶️ Usage

1. Open the notebook in Google Colab.
2. Add your API keys.
3. Upload a PDF document.
4. Run all cells.
5. Enter your question to retrieve relevant information from the document.

Example:

```python
query = "What is the agriculture target?"
results = retriever.invoke(query)
```

## 📸 Sample Questions

- What is the agriculture target?
- What is the current GDP?
- What are the key announcements in the budget?
