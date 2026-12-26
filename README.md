# 🤖 TaskBot

### A chat-powered task manager, backed by SQLite and built with Streamlit + LangChain

TaskBot lets you manage everyday tasks in plain language. Ask the assistant to add a task, see what needs doing, update its status, or remove an item. The app uses a local SQLite database and an LLM-powered agent to turn your requests into task operations.

> **Example:** “Add a task to prepare the project demo” or “Show my pending tasks.”

---

## ✨ Features

- 💬 Chat interface for natural-language task management
- ✅ Create, view, update, and delete tasks
- 🗂️ SQLite storage in `my_task.db`
- 📌 Task statuses: `pending`, `in_progress`, and `completed`
- 🧠 LangChain SQL agent with conversation state during the app session

## 🧰 Tech stack

| Component | Technology |
| --- | --- |
| User interface | Streamlit |
| Agent framework | LangChain and LangGraph |
| Language model | Groq (`openai/gpt-oss-120b`) |
| Database | SQLite |

## 🚀 Getting started

### Requirements

- Python 3.10 or newer
- A Groq API key

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-folder>
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure your API key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Keep `.env` private; it contains a secret key and should not be committed.

### 5. Start TaskBot

```bash
streamlit run streamlit_app.py
```

Streamlit will print a local URL to open in your browser.

## 💡 What you can ask

- “Create a task called Submit the report with a description of the final review.”
- “List my tasks.”
- “Mark task 3 as completed.”
- “Change the status of Prepare slides to in progress.”
- “Delete task 2.”

Be specific when several tasks have similar titles. The assistant works with the `tasks` table and supports these statuses: `pending`, `in_progress`, and `completed`.

## 🗃️ Data and privacy

Tasks are stored locally in `my_task.db`, created automatically if it does not already exist. The app sends chat requests to Groq to generate responses and perform database operations. Avoid entering sensitive information unless you are comfortable sending it to the configured model provider.

## 📁 Project structure

```text
Task-Bot/
├── streamlit_app.py   # Streamlit interface and task agent
├── requirements.txt   # Python dependencies
├── my_task.db         # Local SQLite task database (created on first run)
└── .env               # Local API key configuration (not committed)
```

## 🔐 Configuration notes

The app currently selects the `openai/gpt-oss-120b` model through `ChatGroq`. Ensure your Groq account supports the configured model. The database is a local SQLite file, so tasks are available to this project instance on the same machine.

---

<p align="center">Made for getting things done, one chat at a time ✨</p>
