# 🧠 Advanced Multi-Document Knowledge-Based Chatbot (Advanced RAG)

This project implements an **Advanced Retrieval-Augmented Generation (RAG) system** that enables conversational question-answering over **multiple documents** such as PDFs, TXT files, and DOCX files. The goal of this project is to demonstrate how real-world, production-grade RAG systems are designed beyond basic vector search pipelines.

---

## 🚀 Project Highlights

* 📄 Multi-document ingestion (PDF, TXT, DOCX)
* 🧩 Parent–Child Document Retrieval for better context preservation
* 🎯 Maximum Marginal Relevance (MMR) to reduce redundant retrieval
* 🧠 Contextual Compression to remove irrelevant text before generation
* 💬 Conversational memory for multi-turn interactions
* 📚 Source document attribution for transparency

This architecture significantly improves answer accuracy and reduces hallucinations compared to naive RAG implementations.

---

## 🏗️ Architecture Overview

```
User Query
   ↓
Conversational Memory
   ↓
Contextual Compression Retriever
   ↓
Parent–Child Document Retriever (MMR)
   ↓
FAISS Vector Store (Child Chunks)
   ↓
Parent Documents (Full Context)
   ↓
LLM (Answer Generation)
```

---

## 🛠️ Tech Stack

* **Python 3.10+**
* **LangChain (latest version)**
* **OpenAI / Chat-based LLMs**
* **FAISS** (Vector Database)
* **Jupyter Notebook**

---

## 📂 Project Structure

```
advanced-rag-multi-doc/
│
├── data/
│   ├── sample.pdf
│   ├── notes.txt
│   └── report.docx
│
├── Advanced_Multi_Document_RAG.ipynb
├── chroma_index/
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/advanced-rag-multi-doc.git
cd advanced-rag-multi-doc
```

### 2️⃣ Create Virtual Environment (Recommended)

```bash
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install langchain langchain-openai langchain-community faiss-cpu pypdf python-docx tiktoken
```

### 4️⃣ Set Environment Variable

```bash
export OPENAI_API_KEY="your_api_key_here"
```

---

## ▶️ How to Run the Project

1. Open the Jupyter Notebook:

```bash
jupyter notebook Advanced_Multi_Document_RAG.ipynb
```

2. Run the notebook cells step-by-step to:

   * Load and preprocess documents
   * Create embeddings and vector store
   * Build advanced retrievers
   * Chat with the knowledge base

---

## 💬 Example Usage

```python
query = "What is HTML?"
result = qa_chain.invoke({"question": query})
print(result["answer"])
```

### View Source Documents

```python
for doc in result["source_documents"]:
    print(doc.metadata)
```

---

## 🧠 Why This Is an Advanced RAG Project

| Feature                | Benefit                           |
| ---------------------- | --------------------------------- |
| Parent–Child Retriever | Maintains full document context   |
| MMR Search             | Avoids redundant chunks           |
| Contextual Compression | Reduces noise and token usage     |
| Conversational Memory  | Enables follow-up questions       |
| Source Attribution     | Improves trust and explainability |

---

## 📈 Possible Enhancements

* 🔁 Corrective RAG (automatic re-querying)
* 🧠 Agentic RAG using LangGraph
* 🔍 Hybrid Search (BM25 + Vector)
* 📊 RAG evaluation using RAGAS
* 🌐 Web or API-based interface

---

## 🧾 Resume Description

> **Advanced Multi-Document RAG Chatbot**
> Built a production-grade Retrieval-Augmented Generation system using LangChain and FAISS. Implemented Parent–Child document retrieval, MMR-based semantic search, and Contextual Compression to improve response accuracy and reduce hallucinations. Designed a conversational chatbot supporting multi-format document ingestion with source attribution.

---

## 👨‍💻 Author

**Sahil Soni**
GenAI (Advanced RAG + LLM) / AI/ML Engineer 

---

⭐ If you found this project useful, consider starring the repository!
