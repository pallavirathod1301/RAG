# RAG 

This Jupyter Notebook demonstrates the retrieval stage of a Retrieval-Augmented Generation (RAG) system using a C++ introduction document.

The notebook starts by loading and splitting a C++ text document, then converts the document chunks into embeddings, stores them in a FAISS vector database, and finally retrieves relevant information using similarity search.

## Objective

The objective of this notebook is to understand the basic retrieval pipeline used in RAG applications.

The notebook covers:

1. Loading a C++ text document
2. Splitting the document into smaller chunks
3. Extracting text from Document objects
4. Loading environment variables
5. Creating embeddings
6. Creating a FAISS vector database
7. Performing similarity search
8. Retrieving relevant C++ information

## Technologies Used

- Python
- Jupyter Notebook
- LangChain
- Ollama
- Hugging Face
- FAISS
- Sentence Transformers
- python-dotenv

## Project Structure

```text
AI_WORKSHOP/
│
├── C++_RAG.ipynb
├── C++_Introduction.txt
├── README.md
├── .env
└── .gitignore
