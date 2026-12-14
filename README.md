# 🤖 CodeMentor AI

**CodeMentor AI** is a Java study agent where students can ask any Java question and get a clear, step-by-step explanation based on their own notes. The agent decides by itself when to use tools like a calculator, a notes reader or the current date and time.

---

## 🌟 Features

* 💬 **Ask Anything About Java**

  * Plain-language definition first
  * Everyday student-life example
  * Short steps and small commented code samples

* 📒 **Notes-First Answers**

  * Reads `java_notes.txt` before answering
  * Explains the topic the way it was taught in class

* 🛠️ **Tool Calling Agent**

  * `calculate`, `read_notes` and `get_current_time`
  * The agent picks the tool on its own
  * Tool activity is shown in the chat UI

* 📊 **Diagrams**

  * Mermaid diagrams rendered in the chat when a visual helps

* 👍 **Feedback and Progress**

  * Helpful / not helpful rating on answers
  * Study progress stats stored in the browser

---

## 🏗️ Tech Stack

### 🔹 Frontend

* React (Vite)
* Axios
* react-markdown
* Mermaid

### 🔹 Backend

* Python
* Flask, Flask-CORS
* Gunicorn

### 🔹 AI

* Google Gemini
* Google GenAI SDK (function calling)

---

## 📁 Project Structure

```
CodeMentor-AI/
│
├── agent.py            # Agent loop, tools, Gemini calls
├── app.py              # Flask API + serves the built frontend
├── java_notes.txt      # Java OOP notes used by the agent
├── requirements.txt
├── Procfile            # Deployment (Gunicorn)
├── tests/              # Backend tests
└── frontend/           # React app
    ├── src/
    │   ├── App.jsx
    │   └── mermaidUtils.js
    └── test/
```

---

## ⚙️ Agent Overview

* Single **LLM-based conversational agent** with a fixed set of tools
* Runs up to **3 reasoning rounds** per question
* Tools:

| Tool | What it does |
|------|--------------|
| `calculate` | Safely evaluates basic arithmetic (no `eval`) |
| `read_notes` | Reads the fixed `java_notes.txt` file |
| `get_current_time` | Returns the current date and time |

---

## 🔄 Workflow

1. User types a Java question in the chat
2. React sends it to `POST /api/chat`
3. Flask validates the message and calls the agent
4. Gemini answers directly or asks for a tool
5. The tool runs and its result goes back to Gemini
6. Final answer and the list of tools used return to the UI

---

## 🚀 Getting Started

### 1️⃣ Clone the repo

```bash
git clone https://github.com/koraderohan/CodeMentor-AI.git
cd CodeMentor-AI
```

### 2️⃣ Set up the backend

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3️⃣ Add your API key

```bash
export GEMINI_API_KEY=your_key  # PowerShell: $env:GEMINI_API_KEY="your_key"
```

Get a key from [Google AI Studio](https://aistudio.google.com/apikey).

### 4️⃣ Build the frontend

```bash
cd frontend
npm install
npm run build
cd ..
```

### 5️⃣ Run the app

```bash
python app.py
```

Open **http://localhost:5000**

> You can also chat in the terminal with `python agent.py`.

---

## 🔐 Environment Variables

Copy `.env.example` to `.env`:

```
GEMINI_API_KEY=your_gemini_api_key_here
CORS_ORIGINS=http://localhost:5173   # optional
PORT=5000                            # optional
```

Never commit your `.env` file.

---

## 🔌 API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/chat` | `{"message": "..."}` returns `{"answer": "...", "tools": [...]}` |
| POST | `/api/feedback` | `{"rating": "helpful" or "not_helpful"}` |
| GET | `/api/health` | Health check |

---

## 🧪 Tests

```bash
python -m unittest discover tests     # backend
cd frontend && npm test               # frontend
```

---

## ☁️ Deployment

A `Procfile` is included:

```
web: gunicorn --bind 0.0.0.0:$PORT app:app
```

Set `GEMINI_API_KEY` in your hosting platform and run `npm run build` in `frontend/` during deploy.

---

## 📸 Future Improvements

* 🧠 Quiz mode with scoring
* 📄 Upload your own notes
* ⚡ Streaming responses
* 📚 More topics (collections, exceptions, multithreading, JDBC)

---

## 🤝 Contributing

Contributions are welcome! Fork the repo and submit a PR.

---

## 💡 Author

Built by **Rohan Korade**
**CodeMentor AI — Ask. Learn. Code.**
