# 📚 RAG-Based AI Agent (n8n + Gemini + Pinecone)

This project implements a **Retrieval-Augmented Generation (RAG)** system using **n8n**.  
The AI agent answers user queries by retrieving relevant context from a **Pinecone vector database** and generating grounded responses using **Google Gemini**.

The system is designed to avoid hallucinations by strictly relying on **document-based retrieval**.

---

## 🧠 Project Overview

The solution is divided into **two independent but connected workflows**:

1. **Pre_Data_Processing**
   - Ingests documents
   - Generates embeddings
   - Stores vectors in Pinecone

2. **Final_Rag_Agent**
   - Accepts user queries
   - Retrieves relevant documents from Pinecone
   - Generates context-aware answers

This separation follows **real-world RAG architecture**.

---

## 🏗️ System Architecture

![Architecture Diagram](assets/architecture.png)

---

## 🔁 Workflow 1: Pre_Data_Processing

### 🎯 Purpose
Automatically index documents into Pinecone so they can be used later for retrieval.

### 🔄 Flow
- Monitors a Google Drive folder
- Detects newly uploaded files
- Downloads documents
- Converts content into embeddings
- Stores embeddings in Pinecone

### 📤 Output
A searchable **vector knowledge base** inside Pinecone.

---

## 💬 Workflow 2: Final_Rag_Agent

### 🎯 Purpose
Answer user questions using **retrieved document context**.

### 🔄 Flow
- User sends a chat message
- AI Agent decides whether to call Pinecone
- Relevant vectors are retrieved
- Gemini generates a grounded response
- Memory maintains conversation context

### 🛡️ Safety
If information is not found in documents, the agent clearly responds:
> “Not found in uploaded documents”

---

## 🔗 How the Workflows Are Connected

