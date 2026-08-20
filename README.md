# 🤖 n8n RAG AI Agent

An AI-powered **Retrieval-Augmented Generation (RAG)** system built using **n8n**, **OpenAI**, **Pinecone**, and **Google Drive**.

The system automatically processes documents uploaded to Google Drive, converts their content into vector embeddings, stores them in Pinecone, and allows an AI Agent to retrieve relevant information and answer user questions.

---

## 🚀 Project Overview

This project consists of two n8n workflows:

### 1️⃣ Document Ingestion Pipeline

The first workflow automatically processes documents uploaded to Google Drive.

```text
Google Drive
     │
     ▼
Download File
     │
     ▼
Document Loader
     │
     ▼
Recursive Character Text Splitter
     │
     ▼
OpenAI Embeddings
     │
     ▼
Pinecone Vector Store
```

### 2️⃣ AI RAG Chat Agent

The second workflow provides an AI-powered chat interface.

```text
User
 │
 ▼
Chat Message Trigger
 │
 ▼
AI Agent
 │
 ├── OpenAI Chat Model
 │
 ├── Simple Memory
 │
 └── Pinecone Vector Store
          │
          ▼
     Relevant Documents
          │
          ▼
      AI Response
```

---

## ✨ Features

* 📄 Automatic document ingestion from Google Drive
* 🧠 Retrieval-Augmented Generation (RAG)
* 🔎 Semantic document search using vector embeddings
* 🗃️ Pinecone vector database integration
* 🤖 OpenAI-powered AI Agent
* 💬 Conversational chat interface
* 🧠 Conversation memory
* ⚡ Fully automated workflow using n8n
* 🔄 Automatic document processing pipeline

---

## 🛠️ Technology Stack

| Technology            | Purpose                 |
| --------------------- | ----------------------- |
| **n8n**               | Workflow automation     |
| **OpenAI**            | LLM and text embeddings |
| **Pinecone**          | Vector database         |
| **Google Drive**      | Document storage        |
| **RAG**               | Knowledge retrieval     |
| **AI Agent**          | Question answering      |
| **Vector Embeddings** | Semantic search         |

---

## 📂 Repository Structure

```text
n8n-rag-ai-agent/
│
├── workflows/
│   ├── ingestion.json
│   └── chat-agent.json
│
├── screenshots/
│   ├── ingestion-workflow.png
│   └── chat-agent-workflow.png
│
├── README.md
│
└── .gitignore
```

---

## 🔄 How It Works

### Step 1 — Upload a Document

A document is uploaded to the configured Google Drive location.

### Step 2 — Trigger the Workflow

The Google Drive Trigger detects the newly created file.

### Step 3 — Download the Document

n8n downloads the file for processing.

### Step 4 — Extract the Content

The Document Loader extracts text from the document.

### Step 5 — Split the Text

The Recursive Character Text Splitter divides the document into smaller chunks.

This improves retrieval accuracy and allows the embedding model to process manageable pieces of information.

### Step 6 — Generate Embeddings

OpenAI Embeddings converts the text chunks into numerical vector representations.

### Step 7 — Store in Pinecone

The generated vectors and their associated document content are stored in Pinecone.

---

# 💬 RAG Question Answering

When a user asks a question:

```text
User Question
      │
      ▼
   AI Agent
      │
      ▼
Pinecone Vector Search
      │
      ▼
Relevant Document Chunks
      │
      ▼
OpenAI Chat Model
      │
      ▼
Final Answer
```

The AI Agent uses the retrieved information from the vector database to generate a context-aware response.

---

## 🧠 What is RAG?

**Retrieval-Augmented Generation (RAG)** combines information retrieval with generative AI.

Instead of relying only on the knowledge stored in an LLM, the system first searches a custom knowledge base and then provides the relevant information to the language model.

```text
User Question
      ↓
Retrieve Relevant Information
      ↓
Add Retrieved Context
      ↓
LLM
      ↓
Generated Answer
```

This allows the AI system to answer questions based on **your own documents and knowledge base**.

---

## ⚙️ Setup

### Prerequisites

You will need:

* n8n
* OpenAI API account
* Pinecone account
* Google Drive account
* A Pinecone index
* OpenAI API credentials
* Google Drive credentials

---

## 🔐 Credentials

Configure the required credentials inside n8n:

```text
Google Drive Credentials
        +
OpenAI Credentials
        +
Pinecone Credentials
```

> ⚠️ **Never commit API keys, passwords, OAuth tokens, or other secrets to GitHub.**

The workflow JSON files should reference n8n credentials rather than exposing secret values.

---

## 📥 Import the Workflows

1. Open your n8n instance.
2. Create a new workflow.
3. Select **Import from File**.
4. Import:

```text
workflows/ingestion.json
```

5. Configure the Google Drive, OpenAI, and Pinecone credentials.
6. Import:

```text
workflows/chat-agent.json
```

7. Configure the required credentials.
8. Activate the workflows.

---

## 🧪 Example Use Case

Imagine a company has hundreds of internal documents.

Instead of manually searching through them, employees can ask:

```text
"What is the company's leave policy?"
```

The system:

1. Searches the vector database.
2. Retrieves the relevant document chunks.
3. Sends the retrieved context to the AI model.
4. Generates a response based on the available information.

---

## 📸 Workflow Screenshots

### Document Ingestion Workflow

Add your n8n ingestion workflow screenshot here:

```text
screenshots/ingestion-workflow.png
```

### AI Agent Workflow

Add your AI Agent workflow screenshot here:

```text
screenshots/chat-agent-workflow.png
```

---

## 🔮 Future Improvements

* [ ] Support multiple document formats
* [ ] Add document metadata filtering
* [ ] Improve chunking strategy
* [ ] Add authentication for users
* [ ] Add a web-based chat interface
* [ ] Add source citations to AI responses
* [ ] Add document update and deletion handling
* [ ] Add monitoring and error handling
* [ ] Deploy the system to a production environment

---

## 👨‍💻 Project

**n8n RAG AI Agent**

Built using:

**n8n + OpenAI + Pinecone + Google Drive**

---

## ⭐ If You Find This Project Useful

Feel free to ⭐ star the repository and explore the workflows.
