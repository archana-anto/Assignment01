# Assignment01
# 📄 Agentic RAG Document Assistant

An **Agentic Retrieval-Augmented Generation (RAG)** application that allows users to upload documents (PDFs) and either **summarize** them or **ask questions** based on their content. The system intelligently routes user queries to the appropriate tool using an LLM-powered decision layer.

---

## 🚀 Features

* 📂 Upload PDF documents
* 🧠 Intelligent query routing (Summarization vs Q&A)
* 🔍 Semantic search using vector embeddings
* 📊 Chunk-based document processing
* ⚡ Fast inference using Groq LLM
* 🌐 Simple UI with Gradio

---

## 🏗️ Architecture Overview

The system follows an **Agentic RAG pipeline**:

1. **Document Upload**

   * User uploads a PDF file via the UI.

2. **Document Loading**

   * PDF is loaded using `PyPDFLoader`.

3. **Text Chunking**

   * Documents are split into chunks using `RecursiveCharacterTextSplitter`.
   * Chunk size: 1000
   * Overlap: 200

4. **Embedding Generation**

   * Each chunk is converted into embeddings using:

     ```
     sentence-transformers/all-MiniLM-L6-v2
     ```

5. **Vector Storage**

   * Embeddings are stored in a **FAISS vector database**.

6. **Retriever Setup**

   * Top `k=3` relevant chunks are retrieved for queries.

7. **Agentic Routing**

   * A prompt-based router decides:

     * `summarize_document` → for summaries
     * `document_qa` → for question answering

8. **Tool Execution**

   * Based on routing decision:

     * Summarization tool processes the entire document in batches.
     * QA tool retrieves relevant chunks and answers using context.

9. **Response Output**

   * Displays:

     * Tool used
     * Final response

---

## 🛠️ Tech Stack

* **LLM:** Groq (`llama-3.1-8b-instant`)
* **Embeddings:** HuggingFace Sentence Transformers
* **Vector DB:** FAISS
* **Framework:** LangChain
* **UI:** Gradio
* **Document Parsing:** PyPDF

---

## 📦 Installation

Run the following in your environment (Colab recommended):

```bash
pip uninstall -y langchain langchain-core langchain-community langchain-text-splitters langsmith langchain-groq langgraph langgraph-prebuilt

pip install langchain==0.2.16
pip install langchain-core==0.2.43
pip install langchain-community==0.2.16
pip install langchain-text-splitters==0.2.4
pip install langsmith==0.1.147
pip install langchain-groq==0.1.5
pip install sentence-transformers faiss-cpu pypdf
```

---

## 🔑 Environment Setup

Set your Groq API key:

```python
import os
os.environ["GROQ_API_KEY"] = "your_api_key_here"
```

---

## ▶️ How to Run

1. Run all cells in the notebook.
2. Upload a PDF file via the interface.
3. Enter:

   * A **question** → triggers QA tool
   * A **summary request** → triggers summarization tool
4. View the response along with the tool used.

---

## 🧠 Core Components

### 1. Summarization Tool

* Processes document in batches
* Generates intermediate summaries
* Combines them into a final concise summary

**Workflow:**

```
Chunks → Batch Summaries → Combined Summary → Final Summary
```

---

### 2. Document QA Tool

* Retrieves top relevant chunks
* Uses them as context
* Generates grounded answers

**Prompt Constraint:**

> Answers are strictly based on retrieved context

---

### 3. Agent Router

* Uses LLM to decide tool dynamically
* Prevents unnecessary computation
* Enables flexible interaction

---

## 📊 Example Use Cases

* 📚 Academic paper summarization
* 🧾 Legal document analysis
* 📄 Resume or report insights
* 🔍 Extracting key information from large PDFs

---

## ⚠️ Limitations

* Only supports PDF input
* Performance depends on chunking strategy
* Router may occasionally misclassify queries
* Requires a valid Groq API key

---

## 🔮 Future Improvements

* Support for multiple file formats (DOCX, TXT)
* Better routing using classification models
* Memory for multi-turn conversations
* Streaming responses
* UI enhancements

---

## 👨‍💻 Author Notes

This project demonstrates:

* Practical implementation of **Agentic RAG**
* Integration of **LLMs + vector databases**
* Tool-based reasoning using LangChain agents

---

## 📜 License

This project is for educational purposes. Modify and extend as needed.

---
