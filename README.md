# 🧠 Agentic AI RAG System – Gold Digger Chatbot

An end-to-end **Agentic AI system** that simulates a real business chatbot for a premium jewelry brand (**Gold Digger**), powered by a full **RAG pipeline + automation workflows**.

---

## 🚀 Overview

This project demonstrates how to build a **production-style AI system** that goes beyond simple chatbots.

It:
- Retrieves real data (RAG)
- Understands user queries
- Generates context-aware responses
- Executes actions (lead collection & logging)
- Continuously updates its knowledge base

---

## 🎥 Demo

▶️ Watch the system in action:  
[[ VIDEO LINK ](https://drive.google.com/file/d/1mMzxg6euJ56fIB8T-eyMmQlp2OJkZiN5/view?usp=sharing)]

---

## ⚙️ Tech Stack

- n8n – Workflow automation & orchestration  
- Pinecone – Vector database for semantic search  
- OpenAI (LLMs) – Response generation  
- Google Drive – Dynamic knowledge source  
- Google Sheets – User data logging (Leads)  
- HTML/CSS – Simulated business website  

---

## 🔄 System Architecture

### 1️⃣ Data Ingestion Pipeline

- Trigger: New file uploaded to Google Drive  
- File is automatically:
  - Downloaded  
  - Processed  
  - Chunked (Recursive Text Splitter)  
  - Converted into embeddings  
  - Stored in Pinecone  

📌 Workflow:  
`N8N/Goldsmith to Pinecone.json`

---

### 2️⃣ AI Agent (RAG + Actions)

- Receives user queries from chatbot interface  
- Uses vector search (Pinecone) via "goldsmith" tool  
- Retrieves relevant context (RAG)  
- Sends context to LLM (OpenAI)  
- Generates accurate responses  

💡 The agent:
- Uses only retrieved data (no hallucination)  
- Follows strict system rules  
- Maintains a professional business tone  

---

### 3️⃣ Lead Collection System

After answering any question, the agent:

- Asks for:
  - Name  
  - Email  
  - Phone  
  - Interest  

- Automatically stores data in Google Sheets  

📌 Use case:  
AI-powered lead generation system  

---

### 4️⃣ Frontend Simulation

- Simple HTML interface (`frontend/test.html`)  
- Simulates a real business chatbot experience  

---

## 🧠 Key Features

- Full RAG pipeline (Retrieval-Augmented Generation)  
- Automated knowledge base updates (Google Drive → Pinecone)  
- Agentic AI behavior (retrieval + reasoning + actions)  
- Lead collection & logging system  
- Workflow automation using n8n  
- Context-aware responses  

---

## 📁 Project Structure

```
├── N8N/
│   ├── Goldsmith-to-Pinecone.json
│   └── gold-rag-app.json
│
├── data/
│   ├── Q&A-Gold.txt
│   └── product-details.txt
│
├── frontend/
│   └── test.html
│
├── assets/
│   └── demo-video.mp4 (or screenshots/)
│
└── README.md
```


---

## 📚 Data Layer

The system uses business-related data stored in:

- `data/Q & A Gold.txt`

This file contains:
- Customer questions & answers  
- Product-related information  
- Business details  

📌 This data is:
- Uploaded to Google Drive  
- Processed automatically  
- Converted into embeddings  
- Stored in Pinecone for retrieval  

---

## ⚡ How It Works


User → Chat UI → n8n Webhook
→ AI Agent
→ Pinecone (Vector Search)
→ LLM (Response Generation)
→ Answer + Lead Collection
→ Google Sheets


---

## 🔐 Notes

- API keys are not included  
- Requires setup for:
  - OpenAI API  
  - Pinecone  
  - Google Drive & Sheets  

---

## 🎯 Key Learnings

- Building Agentic AI systems  
- Designing RAG pipelines  
- Automating workflows with n8n  
- Integrating LLMs with real tools  
- Creating business-ready AI solutions  

---

## 👨‍💻 Author

**Abdulrahman Salah**  
AI Engineer | Agentic AI & RAG Systems Builder  

---

## 🤝 Let's Connect

If you're interested in AI Automation, RAG systems, or Agentic AI — feel free to connect.
