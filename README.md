<div align="center">

# 🩺 MediSense

### RAG-Powered AI Medical Assistant

*Context-aware symptom analysis • Multi-turn chat • Built-in safety layer*

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-RAG-FF6F00?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)

[🌐 Live Demo](https://medisense-emw4.onrender.com) • [✨ Features](#-features) • [🧠 How It Works](#-how-it-works) • [🚀 Quick Start](#-quick-start) • [📸 Screenshots](#-screenshots)

</div>

---

> [!WARNING]
> **⚕️ Medical disclaimer:** MediSense is an educational project. It does **not** provide medical advice, diagnosis or treatment. Always consult a qualified doctor.

> [!NOTE]
> **⏳ Live demo tip:** Hosted on Render's free tier, so the first load may take about a minute to wake up.

---

## 📌 At a Glance

| | |
|---|---|
| 🎯 **Goal** | Give safe, context-aware symptom guidance using RAG |
| 🧠 **Core idea** | Retrieve trusted context first, then generate the answer |
| 🛡️ **Safety** | Every query passes through a filtering layer |
| 💬 **Chat** | Multi-turn, follow-up aware |
| 🌐 **Status** | Deployed on Render |

---

## ✨ Features

| | Feature | What it does |
|---|---|---|
| 🔍 | **Symptom Analysis** | Answers grounded in retrieved documents |
| 💬 | **Multi-turn Chat** | Remembers earlier messages for follow-ups |
| 🛡️ | **Safety Filter** | Screens unsafe medical requests (TODO: e.g. dosage, diagnosis) |
| 🧩 | **Modular Routes** | Separate routes for intake, follow-up and health monitoring |
| 🗄️ | **SQLite Storage** | Structured records (TODO: confirm what is stored) |
| 🖥️ | **Web UI** | Simple HTML/CSS interface |

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| ⚡ Backend | Python, FastAPI |
| 🔎 Retrieval | FAISS (TODO: embedding model) |
| 🤖 LLM | TODO: provider and model |
| 🗄️ Database | SQLite |
| 🎨 Frontend | HTML, CSS |
| ☁️ Deployment | Render |

---

## 🧠 How It Works

```mermaid
flowchart LR
    A["🧑 User describes symptoms"] --> B["🛡️ Safety filter"]
    B --> C["🔎 FAISS retrieves context"]
    C --> D["🤖 LLM generates answer"]
    D --> E["💬 Follow-up questions"]
    E --> F[("🗄️ SQLite session")]
```

---

## 🚀 Quick Start

**1️⃣ Clone**
```bash
git clone https://github.com/Sujith-2027/Medisense.git
cd Medisense
```

**2️⃣ Install**
```bash
pip install -r requirements.txt
```

**3️⃣ Add your API key** — create a `.env` file *(never commit it)*
```
OPENAI_API_KEY=your_key_here
```
> TODO: change the variable name if you use another provider.

**4️⃣ Run**
```bash
uvicorn main:app --reload
```
> TODO: replace `main:app` with your real module.

🌍 App: `http://localhost:8000`  •  📚 API docs: `http://localhost:8000/docs`

---

<details>
<summary>📁 <b>Project Structure</b> (click to expand)</summary>

```
Medisense/
├── TODO: main.py        # FastAPI entry point
├── TODO: routes/        # Intake, follow-up, monitoring
├── TODO: safety.py      # Safety filtering layer
├── TODO: data/          # Knowledge base documents
├── TODO: index/         # FAISS index
├── static/ or templates/
└── requirements.txt
```

</details>

---

## 📸 Screenshots

| 💬 Chat | 🩺 Symptom Result |
|:---:|:---:|
| ![Chat](docs/chat.png) | ![Result](docs/result.png) |

> TODO: add images to a `docs/` folder.

---

## ⚠️ Limitations

| Limit | Detail |
|---|---|
| 🚫 Not medical advice | For learning and demo only |
| 📚 Knowledge base | Answers are only as good as the documents indexed |
| TODO | Add any others you know of |

---

## 👨‍💻 Author

**Sujith Thevar**

[![GitHub](https://img.shields.io/badge/GitHub-Sujith--2027-181717?style=flat-square&logo=github)](https://github.com/Sujith-2027) [![LinkedIn](https://img.shields.io/badge/LinkedIn-sujith--thevar-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/sujith-thevar)

<div align="center">

⭐ *If you found this useful, consider starring the repo!* ⭐

</div>
