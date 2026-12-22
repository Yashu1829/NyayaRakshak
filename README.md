<div align="center">

# ⚖️ NyayaRakshak
### AI-Powered Legal Assistance System for India

**Bridging the gap between citizens and legal knowledge through Artificial Intelligence, Retrieval-Augmented Generation, and the Bharatiya Nyaya Sanhita (BNS) 2023.**

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Database-orange?style=for-the-badge)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-RAG-blue?style=for-the-badge)
![OpenRouter](https://img.shields.io/badge/OpenRouter-LLM-black?style=for-the-badge)

<br/>

**Making Indian legal information more accessible, understandable, and transparent.**

</div>

---

<!-- ABOUT THE PROJECT -->

## 📌 About The Project

**NyayaRakshak** is an AI-powered legal assistance system designed to help Indian citizens understand legal provisions, rights, and procedures through a conversational interface.

Understanding Indian laws and legal procedures can be challenging for ordinary citizens due to complex legal terminology and the difficulty of finding reliable legal information.

NyayaRakshak addresses this challenge using **Retrieval-Augmented Generation (RAG)** to retrieve relevant legal information from its knowledge base and generate context-aware responses.

The system integrates the **Bharatiya Nyaya Sanhita (BNS) 2023** and Supreme Court judgments to provide relevant legal information with supporting source citations.

---

## 🎯 Project Objectives

- Make Indian legal information easier to understand.
- Provide accessible information about BNS 2023 provisions.
- Retrieve relevant legal information using semantic search.
- Generate context-aware responses using Large Language Models.
- Improve transparency through legal source citations.
- Maintain conversation history for better user interaction.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| ⚖️ AI Legal Assistant | Conversational interface for asking Indian legal questions. |
| 📚 Legal Knowledge Retrieval | Retrieves relevant information from the legal knowledge base. |
| 🔍 Semantic Search | Uses vector embeddings and ChromaDB for similarity-based retrieval. |
| 🤖 AI-Powered Responses | Generates responses using an LLM through OpenRouter. |
| 📖 Source Citations | Displays supporting legal sources and available section/page references. |
| 👤 User Authentication | Supports user registration and login. |
| 💬 Chat Management | Creates, stores, retrieves, renames, and deletes chat sessions. |
| 📊 Indexing Status | Provides information about the indexed legal knowledge base. |

---

## 🏗️ System Architecture

NyayaRakshak follows a Retrieval-Augmented Generation architecture.

```text
              USER
                |
                v
        REACT FRONTEND
                |
                v
          FASTAPI BACKEND
                |
                v
          USER QUERY
                |
                v
        LLAMAINDEX RAG ENGINE
                |
                v
       QUERY EMBEDDING GENERATION
                |
                v
          CHROMADB
       VECTOR RETRIEVAL
                |
                v
       RELEVANT LEGAL CONTEXT
                |
                v
       OPENROUTER LLM
                |
                v
       CONTEXTUAL RESPONSE
                |
                v
       SOURCE CITATIONS
                |
                v
          USER RESPONSE
```

### 🔄 Working Process

1. The user submits a legal query through the React interface.
2. FastAPI receives and processes the request.
3. The RAG engine converts the query into an embedding.
4. ChromaDB retrieves relevant legal information.
5. Retrieved context is passed to the LLM through OpenRouter.
6. The LLM generates a context-aware response.
7. The response and available legal citations are returned to the frontend.

---

## 🛠️ Technology Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Vite

### Backend
- Python
- FastAPI
- Uvicorn
- Pydantic

### Artificial Intelligence & RAG
- Retrieval-Augmented Generation (RAG)
- LlamaIndex
- OpenRouter API
- Local text embeddings

### Database & Storage
- ChromaDB – Vector Database
- SQLite – User and conversation data storage

### Tools
- Visual Studio Code
- Git & GitHub
- npm
- Python Virtual Environment

---

## 📂 Project Structure

```text
NyayaRakshak/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── indexer.py
│   ├── preprocess_bns.py
│   ├── rag_engine.py
│   ├── requirements.txt
│   └── run.md
│
├── evaluation/
│   ├── evaluate_rag_100.py
│   ├── judge_rag_100.py
│   ├── bns_100_query_benchmark.csv
│   └── evaluation reports
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   ├── icons.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
└── .gitignore
```

**Note:** Legal source documents and generated vector database files are not included in this public repository. They must be prepared locally before running the complete RAG application.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Yashu1829/NyayaRakshak.git
```

```bash
cd NyayaRakshak
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=openai/gpt-4o-mini
LOCAL_EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
CORS_ALLOW_ORIGINS=http://localhost:3000,http://localhost:5173
```

Replace the API key placeholder with your own OpenRouter API key.

**Important:** Never upload your `.env` file or expose your API key publicly.

### 4. Prepare the Legal Knowledge Base

Obtain the required legal source documents and datasets separately.

Prepare the documents and generate the ChromaDB index using the project's preprocessing and indexing workflow.

The required source data and generated vector database are intentionally excluded from this repository.

### 5. Start the Backend Server

From the backend directory:

```bash
python -m uvicorn main:app --reload --port 8000
```

Backend API:

```text
http://localhost:8000
```

### 6. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Vite will display the local frontend address in the terminal.

---

## 🧪 Evaluation

The project includes an evaluation module to assess the performance of the RAG system.

The evaluation directory contains:

- Legal query benchmark dataset.
- RAG evaluation scripts.
- LLM-based evaluation scripts.
- Evaluation results and summary reports.

These components support systematic assessment of the legal question-answering system.

---

## 🚀 Future Enhancements

- Expand the legal knowledge base with additional Indian laws.
- Improve multilingual legal assistance.
- Enhance retrieval accuracy and response quality.
- Introduce advanced legal reasoning capabilities.
- Improve legal document citation and verification.
- Deploy the application for wider accessibility.

---

## ⚠️ Disclaimer

NyayaRakshak is an educational and informational AI project.

The information generated by this system should not be considered a substitute for professional legal advice. Users should consult qualified legal professionals for assistance with actual legal matters.

AI-generated responses may contain inaccuracies and should always be verified against authoritative legal sources.

---

## 👨‍💻 Author

**Yashwanth Chanda**

- GitHub: [@Yashu1829](https://github.com/Yashu1829)
- Project Repository: [NyayaRakshak](https://github.com/Yashu1829/NyayaRakshak)

---

<div align="center">

### ⚖️ NyayaRakshak
**Technology for Legal Awareness. AI for Accessible Justice.**

⭐ If you find this project interesting, consider giving it a star!

</div>