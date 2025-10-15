# 🤖 AI Customer Support Chatbot

> **A modern, intelligent customer support chatbot powered by Google Gemini AI**

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![AI](https://img.shields.io/badge/AI-Google%20Gemini-orange.svg)](https://ai.google.dev/)
[![GitHub](https://img.shields.io/badge/GitHub-Repo-black.svg)](https://github.com/Harsh-Burman/Unthinkable.git)

---

> 💡 **"The future of customer support is here - intelligent, instant, and available 24/7."**

---

## 📋 Table of Contents

- [Features](#-features)
- [Installation Guide](#-installation-guide)
- [Quick Start](#-quick-start)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Customization](#-customization)
- [Troubleshooting](#-troubleshooting)

---

## ✨ Features

- **Google Gemini AI** powered responses
- Context-aware conversations
- 89+ FAQ entries, organized by category
- Modern, responsive chat UI (light/dark mode)
- Session management & conversation history
- Auto-escalation for out-of-scope queries
- SQLite database for persistence
- Confidence scoring and typing indicators

---

## 📦 Installation Guide

### Prerequisites

- Python 3.11+ (3.12 recommended)
- Git
- Google Gemini API Key
- Code editor (VS Code, PyCharm, etc.)

### Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/Harsh-Burman/Unthinkable.git
   cd Unthinkable_AI-Customer-Support-Bot-main
   ```

2. **Create a virtual environment**

   ```bash
   python -m venv venv
   venv\Scripts\activate  # On Windows
   # source venv/bin/activate  # On macOS/Linux
   ```

3. **Install dependencies**

   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   - Copy `.env.example` to `.env` and add your Gemini API key:

   ```bash
   copy .env.example .env
   ```

   - Edit `.env`:

   ```
   GEMINI_API_KEY=your-key-here
   FLASK_ENV=development
   FLASK_DEBUG=true
   ```

5. **Run the application**

   ```bash
   python app.py
   ```

6. **Open your browser**
   - Visit: [http://localhost:5000](http://localhost:5000)

---

## 🚀 Quick Start

```bash
git clone https://github.com/Harsh-Burman/Unthinkable.git
cd Unthinkable_AI-Customer-Support-Bot-main
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
# Edit .env and add your GEMINI_API_KEY
python app.py
```

---

## 🛠️ Tech Stack

- **Python 3.11+** (Backend)
- **Flask 3.0.0** (Web framework)
- **Google Gemini AI** (AI engine)
- **SQLite** (Database)
- **HTML/CSS/JS** (Frontend)

**Dependencies:**

```
Flask==3.0.0
flask-cors==4.0.0
google-generativeai==0.3.1
python-dotenv==1.0.0
```

---

## 📁 Project Structure

```
Unthinkable_AI-Customer-Support-Bot-main/
│
├── app.py                # Flask app & API routes
├── config.py             # Config settings
├── database.py           # SQLite manager
├── faqs.json             # FAQ entries
├── requirements.txt
├── .env.example
│
├── llm/
│   ├── __init__.py
│   └── llm_service.py    # Gemini AI service
│
└── static/
    ├── index.html        # Chat UI
    ├── styles.css
    └── script.js
```

---

## 🔌 API Endpoints

| Endpoint                     | Method | Description                   |
| ---------------------------- | ------ | ----------------------------- |
| `/api/session/create`        | POST   | Create new chat session       |
| `/api/session/<id>/status`   | GET    | Get session info              |
| `/api/session/<id>/history`  | GET    | Get conversation history      |
| `/api/session/<id>/escalate` | POST   | Escalate to human             |
| `/api/chat`                  | POST   | Send message, get AI response |
| `/api/faqs`                  | GET    | Get all FAQ entries           |
| `/api/health`                | GET    | Health check                  |
| `/api/test`                  | POST   | Test endpoint                 |

---

## 🎨 Customization

- **FAQs:** Edit `faqs.json` to add/modify support topics.
- **AI Behavior:** Edit `llm/llm_service.py` for prompt, temperature, etc.
- **Theme:** Edit `static/styles.css` for colors and styles.
- **System Prompt:** Update `_build_system_prompt()` in `llm_service.py`.

---

## 🐛 Troubleshooting

- **Gemini API errors:** Check API key in `.env`, model name in `llm_service.py`.
- **FAQs not loading:** Ensure `faqs.json` exists and is valid JSON.
- **Port in use:** Change port in `app.py` or kill existing process.
- **Module not found:** Activate virtualenv, reinstall dependencies.
- **Database locked:** Delete `customer_support.db` and restart app.
- **CORS errors:** Ensure `CORS(app)` is present in `app.py`.

---

## 📄 License

MIT License

---

## 🤝 Contributing

- Report bugs, suggest features, or submit PRs via GitHub.

---

## 🏆 Credits

- **Google Gemini AI**
- **Flask**
- **SQLite**
- **Open Source Community**
- **Developed by Harsh Burman**

---

**Made with ❤️ using Google Gemini AI**

**© 2025 Harsh Burman**

---
