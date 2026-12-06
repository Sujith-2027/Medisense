MediSense 🩺
> RAG-Powered AI Medical Assistant for Context-Aware Symptom Analysis
![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.x-009688?style=flat-square&logo=fastapi)
![RAG](https://img.shields.io/badge/RAG-FAISS-orange?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
> ⚠️ **Medical disclaimer:** MediSense is an educational project. It does not provide medical advice, diagnosis or treatment. Always consult a qualified doctor.
Live demo: https://medisense-emw4.onrender.com
(Hosted on Render's free tier, so the first load may take about a minute while it wakes up.)
---
What is MediSense?
MediSense is an AI medical assistant that uses Retrieval-Augmented Generation (RAG) to analyse symptoms in context and hold multi-turn conversations. A safety filtering layer checks every query so that responses stay responsible and accurate.
---
Features
Symptom Analysis — Context-aware responses grounded in retrieved documents instead of the model's memory alone
Multi-turn Conversations — Follow-up questions that remember earlier messages
Safety Filtering Layer — Screens user queries and responses for unsafe medical guidance (TODO: add one line on what it blocks, e.g. dosage or diagnosis requests)
Modular Backend Routes — Separate routes for symptom intake, follow-up dialogue and health monitoring
Structured Database — SQLite storage for sessions and records (TODO: confirm what is stored)
Web Interface — Simple HTML/CSS front end
---
Tech Stack
Layer	Technology
Backend	Python, FastAPI
Retrieval	FAISS vector store (TODO: embedding model)
LLM	TODO: provider and model (e.g. OpenAI)
Database	SQLite
Frontend	HTML, CSS
Deployment	Render
---
Project Structure
```
Medisense/
├── TODO: main.py          # FastAPI application entry point
├── TODO: routes/          # Symptom intake, follow-up, health monitoring
├── TODO: safety.py        # Safety filtering layer
├── TODO: data/            # Knowledge base documents
├── TODO: index/           # FAISS index
├── templates/ or static/  # HTML/CSS
└── requirements.txt       # Python dependencies
```
(Replace the TODO lines with your real file names.)
---
Installation & Setup
1. Clone the repository
```bash
git clone https://github.com/Sujith-2027/Medisense.git
cd Medisense
```
2. Install dependencies
```bash
pip install -r requirements.txt
```
3. Set your API key
Create a `.env` file (never commit it):
```
OPENAI_API_KEY=your_key_here
```
(TODO: change the variable name if you use a different provider.)
4. Run the app
```bash
uvicorn main:app --reload
```
(TODO: adjust `main:app` to your real module name.)
Visit `http://localhost:8000` — interactive API docs are at `http://localhost:8000/docs`.
---
How It Works
```
User describes symptoms
        ↓
Safety filter checks the query
        ↓
FAISS retrieves relevant medical context
        ↓
LLM generates a grounded answer
        ↓
Follow-up questions continue the same conversation
        ↓
Session saved in SQLite
```
---
Screenshots
(TODO: add 2–3 screenshots in a `docs/` folder)
![Chat](docs/chat.png)
---
Limitations
Not a substitute for professional medical advice
Answers depend on the quality of the knowledge base
TODO: add any other limits you know of
---
Author
Sujith Thevar — GitHub | LinkedIn
---
Built by Sujith Thevar — MediSense © 2026
