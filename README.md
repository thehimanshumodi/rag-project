# 📄 RAG Project – Retrieval Augmented Generation System

A Retrieval-Augmented Generation (RAG) based Question Answering system that enables users to ask questions from large PDF documents using semantic search and vector embeddings.

This project solves the problem of LLM context window limitations by retrieving only the most relevant document chunks before generating an answer.

---

## 🚀 Project Overview

Large documents (100+ pages) cannot be processed directly by LLMs due to token limitations.  
This project implements a RAG pipeline to:

- Load and process PDF documents
- Split documents into smaller chunks
- Convert chunks into semantic embeddings
- Store embeddings in a vector database (FAISS / Typesense)
- Retrieve top-k relevant chunks
- Generate context-aware answers using an LLM

---

## 🧠 Architecture

User Query  
↓  
Convert Query to Embedding  
↓  
Vector Similarity Search (Top-K Chunks)  
↓  
Inject Retrieved Context into LLM  
↓  
Generate Final Answer  

---

## ✨ Features

- 📄 PDF Document Loader  
- ✂ Smart Chunking with Overlap  
- 🔢 Sentence Transformer Embeddings  
- 🗂 Vector Search (FAISS / Typesense)  
- 🤖 LLM Integration  
- 💬 Context-Aware Question Answering  
- ⚡ Handles Large Documents Efficiently  

---

## 🛠 Tech Stack

- Python  
- LangChain  
- FAISS / Typesense  
- Sentence-Transformers (all-MiniLM-L6-v2)  
- Groq / OpenAI (LLM)  
- Streamlit (Optional UI)  

---

## 📂 Project Structure

```
rag-project/
│
├── app.py
├── main.py
├── requirements.txt
├── README.md
├── .env.example
│
├── data/
│   └── sample.pdf
│
└── utils/
    ├── loader.py
    ├── embeddings.py
    ├── retriever.py
```

---

## ⚙ Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/thehimanshumodi/rag-project.git
cd rag-project
```

### 2️⃣ Create Virtual Environment (Optional but Recommended)

```bash
python -m venv venv
source venv/bin/activate     # Mac/Linux
venv\Scripts\activate        # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔐 Environment Variables

Create a `.env` file and add your API key:

```
GROQ_API_KEY=your_api_key_here
```

Do NOT push `.env` to GitHub.

---

## ▶ Running the Project

If using Streamlit:

```bash
streamlit run app.py
```

If using CLI version:

```bash
python main.py
```

---

## 📌 Example Query

Input:
```
What is overfitting in machine learning?
```

Output:
```
Overfitting occurs when a model learns training data too well, including noise, and performs poorly on unseen data.
```

---

## 📊 Key Concepts Used

- Embeddings
- Cosine Similarity
- Vector Databases
- Semantic Search
- Chunking Strategy
- Retrieval-Augmented Generation (RAG)

---

## 🎯 Use Cases

- Enterprise Knowledge Base Assistant  
- Research Paper QA System  
- Legal Document Search  
- Educational PDF Chatbot  
- Internal Company Document Assistant  

---

## 📈 Future Improvements

- Hybrid Search (BM25 + Vector)  
- Query Rewriting  
- Metadata Filtering  
- Response Citation Display  
- Deployment on Cloud (Render / Railway / AWS)  

---

## 👨‍💻 Author

Himanshu Modi  
AI / ML Enthusiast  
GitHub: https://github.com/thehimanshumodi  

---

⭐ If you found this project useful, consider giving it a star!