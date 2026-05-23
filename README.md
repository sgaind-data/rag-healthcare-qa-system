# 🏥 RAG-Based Healthcare Q&A System using Vertex AI

## 📌 Overview
This project implements a **Retrieval-Augmented Generation (RAG)** based Question & Answer system in the healthcare domain using **Google Vertex AI, LangChain, and Vector Search**.

The system retrieves relevant information from documents and generates accurate, context-aware responses using LLMs.

---

## 🚀 Key Features
- 🔍 Semantic Search using Vertex AI Matching Engine
- 📄 Document ingestion and embedding generation
- 🤖 LLM-powered Q&A using Gemini
- 🔗 RetrievalQA pipeline using LangChain
- 📊 Evaluation of LLM performance (Claude, Gemini, GPT)
- 📈 Data analysis on word-counting accuracy

---

## 🏗️ System Architecture
1. Data Ingestion (PDF documents)
2. Text Chunking & Embedding Generation
3. Vector Storage (Vertex AI Vector Search)
4. Retriever Setup
5. LLM Integration (Gemini)
6. Retrieval-Augmented Q&A
7. Evaluation & Analysis

---

## 🧠 Technologies Used
- Python
- Google Vertex AI
- LangChain
- FAISS / Vector Search
- Jupyter Notebook
- Pandas, Matplotlib (EDA & Visualization)

---

## 📊 Evaluation & Analysis
The project includes analysis of LLM performance using:
- Accuracy comparison across models
- Error distribution visualization
- Scatter plot (Actual vs Predicted words)

### Key Findings:
- Gemini performed best (~56% accuracy)
- Claude showed moderate performance (~50%)
- GPT had lower accuracy (~8%)
- Most errors were small (clustered around -1 to 1)

---

## ▶️ How to Run
1. Set up Google Cloud & Vertex AI
2. Install dependencies:

3. Run notebooks in order:
- Data ingestion & embeddings
- Vector store setup
- RetrievalQA pipeline
- Evaluation

---

## ⚠️ Notes
- API keys and credentials are not included
- Ensure proper GCP authentication before running

---

## 💡 Future Improvements
- Add UI (Streamlit / Flask)
- Improve retrieval accuracy
- Add multi-document querying
- Deploy as API

---

## 👩‍💻 Author
Sarika Gaind  
MS in Advanced Data Analytics (AI) + MBA (Business Analytics)  
University of North Texas
