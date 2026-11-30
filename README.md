# ⚖️ NyayaAssist AI

### AI-Powered Legal Document Assistant for Undertrial Prisoners

NyayaAssist AI is a full-stack AI-powered legal document assistant designed to help users understand complex legal documents through **document analysis, OCR, retrieval-augmented question answering, translations, and case timeline management**.

The system allows users to upload legal documents such as FIRs and receive simplified AI-generated explanations, ask questions about their documents, translate case information into Hindi, and manage important events in their case timeline.

> **Note:** NyayaAssist AI is an informational assistance system and does not provide legal advice or replace a qualified legal professional.

---

## 🚀 Live Demo

### Frontend
https://nyaya-assist.vercel.app/

### Backend API
https://nyaya-assist-backend.onrender.com

### API Health Check
https://nyaya-assist-backend.onrender.com/health

---

## ✨ Features

- 🔐 User registration and authentication
- 📄 Legal PDF document upload
- 🔍 PDF text extraction
- 🖼️ OCR support for scanned/image-based PDFs
- 🤖 AI-powered legal document analysis
- 🧠 Retrieval-Augmented Generation (RAG)
- 🔎 Semantic document question answering
- 🇬🇧 English document analysis
- 🇮🇳 Hindi translation
- 📅 Case timeline management
- ➕ Create timeline events
- ✏️ Update timeline events
- 🗑️ Delete timeline events
- 🔒 User-level case access protection
- 💾 Persistent case and user data
- ⚡ FastAPI REST API
- ⚛️ React frontend
- 🐳 Docker-based production backend
- ☁️ Vercel frontend deployment
- ☁️ Render backend deployment

---

# 🏗️ System Architecture

```text
                         ┌─────────────────────────┐
                         │       React Frontend    │
                         │      Vite + Tailwind    │
                         │        Vercel           │
                         └────────────┬────────────┘
                                      │
                                      │ REST API
                                      ▼
                         ┌─────────────────────────┐
                         │      FastAPI Backend     │
                         │         Python           │
                         │         Render           │
                         └────────────┬────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                 │                 │
                    ▼                 ▼                 ▼
             ┌─────────────┐  ┌──────────────┐  ┌─────────────┐
             │ PDF         │  │ AI Analysis  │  │ PostgreSQL/ │
             │ Processing  │  │ Groq API     │  │ SQLite DB   │
             └──────┬──────┘  └──────────────┘  └─────────────┘
                    │
            ┌───────┴────────┐
            │                │
            ▼                ▼
       pypdf/PyMuPDF    Tesseract OCR
            │                │
            └───────┬────────┘
                    │
                    ▼
             Extracted Text
                    │
                    ▼
          ┌─────────────────────┐
          │   RAG Pipeline      │
          │                     │
          │ Chunking            │
          │      ↓              │
          │ FastEmbed            │
          │      ↓              │
          │ FAISS Vector Search │
          │      ↓              │
          │ Relevant Chunks     │
          └──────────┬──────────┘
                     │
                     ▼
                Groq LLM
                     │
                     ▼
             AI Generated Answer
```

---

# 🧠 How the AI Pipeline Works

NyayaAssist uses two related but separate AI workflows.

## 1. Document Analysis

When a user uploads a legal PDF:

```text
PDF
 ↓
Text Extraction
 ↓
OCR fallback if required
 ↓
Extracted Document Text
 ↓
Groq LLM
 ↓
Structured Legal Analysis
```

The system first attempts normal PDF text extraction.

For scanned or image-based PDFs where no usable text layer is available, the system uses **Tesseract OCR** to extract the text.

The extracted text is then sent to the LLM for document analysis.

---

## 2. Document Question Answering using RAG

For document-based questions, NyayaAssist uses Retrieval-Augmented Generation.

```text
User Question
      ↓
Question Embedding
      ↓
Document Chunking
      ↓
FastEmbed
      ↓
FAISS Similarity Search
      ↓
Top Relevant Chunks
      ↓
Groq LLM + Retrieved Context
      ↓
Answer + Sources
```

The document is divided into overlapping chunks.

Each chunk is converted into an embedding using **FastEmbed**.

FAISS performs similarity search to retrieve the most relevant chunks for the user's question.

The retrieved chunks are then supplied to the Groq LLM as context so that the answer is grounded in the uploaded document.

---

# 🛠️ Technology Stack

## Frontend

- React
- Vite
- JavaScript
- HTML5
- CSS3
- Tailwind CSS
- Axios

## Backend

- Python
- FastAPI
- Uvicorn
- SQLAlchemy
- SQLite
- REST APIs

## AI / GenAI

- Groq API
- LLM-based document analysis
- Retrieval-Augmented Generation
- FastEmbed
- FAISS
- Semantic Search

## Document Processing

- PyMuPDF
- pypdf
- Tesseract OCR
- pytesseract
- Pillow

## Authentication & Security

- JWT
- Argon2 password hashing
- User-level authorization
- Protected case/document access

## Deployment

- Docker
- Render
- Vercel
- GitHub

---

# 📂 Project Structure

```text
nyaya-assist/
│
├── backend/
│   │
│   ├── app/
│   │   ├── main.py
│   │   │
│   │   ├── models/
│   │   ├── routes/
│   │   ├── schemas/
│   │   ├── services/
│   │   │
│   │   └── ...
│   │
│   ├── Dockerfile
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   │
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── api/
│   │   └── ...
│   │
│   ├── package.json
│   │
│   └── ...
│
├── .gitignore
└── README.md
```

---

# 🔐 Authentication

NyayaAssist implements user authentication using JWT-based authentication.

The authentication flow is:

```text
Registration
     ↓
Password Hashing
     ↓
Database
     ↓
Login
     ↓
JWT Token
     ↓
Authenticated API Requests
```

Passwords are not stored as plain text.

Argon2 is used for password hashing and JWT tokens are used for authenticated requests.

---

# 📄 PDF Processing

NyayaAssist supports both normal text-based PDFs and scanned/image-based PDFs.

### Text-based PDF

```text
PDF
 ↓
pypdf
 ↓
Extracted Text
```

### Scanned PDF

```text
PDF
 ↓
No usable text detected
 ↓
PyMuPDF renders page
 ↓
Tesseract OCR
 ↓
Extracted Text
```

This allows the system to process documents that do not contain a traditional searchable text layer.

---

# 🔎 RAG Implementation

The RAG system uses:

```text
FastEmbed
     +
FAISS
     +
Groq LLM
```

### Embedding Model

```text
BAAI/bge-small-en-v1.5
```

### Retrieval Process

1. Extract document text.
2. Split text into overlapping chunks.
3. Generate embeddings for each chunk.
4. Generate an embedding for the user's question.
5. Normalize the vectors.
6. Perform FAISS inner-product similarity search.
7. Retrieve the most relevant chunks.
8. Send the retrieved context to the LLM.
9. Generate an answer grounded in the retrieved document content.

The current retrieval configuration uses:

```text
Chunk Size: 900 characters
Chunk Overlap: 150 characters
Top K: 4
```

---

# 🌐 API Overview

The backend provides REST API endpoints for:

### Authentication

```text
POST /api/auth/register
POST /api/auth/login
```

### Documents / Cases

```text
POST /api/upload
GET  /api/cases
GET  /api/cases/{case_id}
```

### Document Q&A

```text
POST /api/cases/{case_id}/ask
```

### Translation

```text
POST /api/cases/{case_id}/translate
```

### Timeline

```text
GET    /api/cases/{case_id}/timeline
POST   /api/cases/{case_id}/timeline
PUT    /api/cases/{case_id}/timeline/{event_id}
DELETE /api/cases/{case_id}/timeline/{event_id}
```

> Endpoint names may evolve as the application is developed.

---

# 🐳 Docker Deployment

The production backend uses Docker because the application requires the system-level **Tesseract OCR** executable.

The Docker image is based on:

```text
python:3.14-slim
```

The image installs:

```text
tesseract-ocr
libgl1
libglib2.0-0
```

and then installs the Python dependencies from:

```text
backend/requirements.txt
```

The application is started using Uvicorn.

---

# ☁️ Deployment

## Frontend — Vercel

The React/Vite frontend is deployed on Vercel.

```text
GitHub
   ↓
Vercel
   ↓
React + Vite
```

Live frontend:

https://nyaya-assist.vercel.app/

---

## Backend — Render

The FastAPI backend is deployed as a Docker web service on Render.

```text
GitHub
   ↓
Render
   ↓
Docker
   ↓
FastAPI + Tesseract
```

Live backend:

https://nyaya-assist-backend.onrender.com

Health endpoint:

https://nyaya-assist-backend.onrender.com/health

---

# ⚙️ Local Development

## Prerequisites

Install:

- Python 3.14+
- Node.js
- npm
- Git
- Tesseract OCR

---

## Clone the Repository

```bash
git clone https://github.com/eshanroy/nyaya-assist.git
cd nyaya-assist
```

---

# 🐍 Backend Setup

Move into the backend:

```bash
cd backend
```

Create a virtual environment:

### Windows

```bash
python -m venv .venv
```

Activate it:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create:

```text
backend/.env
```

Add the required environment variables:

```env
GROQ_API_KEY=your_groq_api_key
JWT_SECRET_KEY=your_jwt_secret_key
FRONTEND_URL=http://localhost:5173
```

For production, use the corresponding environment variables configured in Render.

**Never commit `.env` or expose API keys publicly.**

---

# ▶️ Run the Backend

From the `backend` directory:

```bash
uvicorn app.main:app --reload --port 8001
```

Backend:

```text
http://127.0.0.1:8001
```

Health check:

```text
http://127.0.0.1:8001/health
```

---

# ⚛️ Frontend Setup

Open another terminal and move into:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

# 🔗 Local Architecture

When running locally:

```text
React
http://localhost:5173
        │
        │ REST API
        ▼
FastAPI
http://127.0.0.1:8001
        │
        ├── SQLite
        ├── PDF Processing
        ├── Tesseract OCR
        ├── FastEmbed
        ├── FAISS
        └── Groq API
```

---

# 🧪 Testing

The application has been tested across the major functional workflows.

### Authentication

- User registration
- Duplicate email validation
- Invalid login
- Valid login

### PDF Processing

- Valid PDF upload
- Invalid file type
- File size validation
- Text-based PDF extraction
- Scanned PDF OCR extraction

### Security

- Cross-user case access protection
- Authenticated API access

### AI Features

- Document analysis
- Document question answering
- RAG retrieval
- Hindi translation

### Timeline

- Create event
- Update event
- Delete event
- Persistence after restart

### Production

- Vercel frontend
- Render backend
- Docker deployment
- Production OCR
- Production PDF upload

---

# 🔒 Security Considerations

NyayaAssist handles potentially sensitive legal documents, so security is an important part of the system.

Implemented protections include:

- JWT authentication
- Password hashing using Argon2
- Protected API routes
- User-level case authorization
- File type validation
- PDF size validation
- Environment-based API key management
- No API keys committed to the repository

Users should still avoid uploading documents containing sensitive information to untrusted deployments.

---

# ⚠️ Disclaimer

NyayaAssist AI is intended to assist with understanding and organizing legal documents.

It does **not** provide legal advice, determine legal outcomes, or replace lawyers, advocates, courts, or other qualified legal professionals.

AI-generated information may contain errors and should be independently verified with appropriate legal professionals and authoritative sources.

---

# 🎯 Project Goals

NyayaAssist AI aims to make legal documents easier to understand by providing:

- Simplified document explanations
- AI-assisted document analysis
- Document-grounded question answering
- OCR for scanned documents
- Hindi translation
- Case timeline organization
- Accessible interaction with complex legal information

The project focuses on combining **AI, document processing, OCR, semantic retrieval, and full-stack web development** into a single practical application.

---

# 🔮 Future Improvements

Potential future improvements include:

- Multi-language OCR
- Support for additional Indian languages
- Improved legal-domain retrieval
- Citation-aware answers
- Legal precedent retrieval
- Advanced document comparison
- Automatic case-event extraction
- Voice-based interaction
- Improved document classification
- More comprehensive evaluation metrics
- Cloud object storage for documents
- Production-grade database infrastructure
- Enhanced audit logging

---

# 👥 Authors

### Eshan Roy
GitHub: https://github.com/eshanroy

### Prerit Singh
GitHub: https://github.com/ipreritsingh

### Urvi
GitHub: https://github.com/UC358

---

## 📌 Project

**NyayaAssist AI — AI-Powered Legal Document Assistant for Undertrial Prisoners**

Built with **React, FastAPI, Python, Groq, FastEmbed, FAISS, Tesseract OCR, Docker, Render, and Vercel.**
