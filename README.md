# Research Graph RAG System

## Overview

Research Graph RAG is a document intelligence system that combines Retrieval-Augmented Generation (RAG), Knowledge Graphs, and semantic search to answer questions from PDF and Excel documents.

The system supports:

* PDF and Excel document ingestion
* Semantic retrieval using FAISS
* Knowledge Graph construction and traversal
* Context-aware question answering
* Multi-document search
* Conversation memory
* Source citation and confidence scoring

## Tech Stack

* Python
* Flask
* FAISS
* Sentence Transformers
* NetworkX
* Pandas
* Groq API (optional for AI-generated answers)

## Project Structure

app.py – Flask application

graph_rag/ – Core Graph RAG implementation

data/pdfs – PDF documents

data/excel – Excel datasets

templates – Frontend UI

requirements.txt – Dependencies

## Setup Instructions

1. Clone the repository

git clone <repository-url>

cd RAG-SYSTEM-MAIN

2. Create a virtual environment

python -m venv venv

3. Activate the virtual environment

Windows:

venv\Scripts\activate

Linux/Mac:

source venv/bin/activate

4. Install dependencies

pip install -r requirements.txt

5. Create a .env file in the project root

Add:

GROQ_API_KEY=your_groq_api_key

6. Run the application

python app.py

7. Open:

http://localhost:5001

## Sample Features

* Ask questions from invoices and business documents
* Retrieve supplier information
* Graph-based relationship discovery
* Hybrid semantic and graph retrieval
* Source-backed answers

## Future Improvements

* Cloud deployment
* Larger document collections
* Advanced graph analytics
* Multi-user support
* Enhanced citation tracking

## Author

Manya Goel

B.Tech, Jaypee Institute of Information Technology
