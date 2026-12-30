Ha ghe tuza **purn updated `README.md`** eka copy-paste message madhe. Yamadhe **CRUD API**, **`POST /ai/ask`**, **`GET /ai/history`**, **SQLite persistence**, **Ollama (`llama3.2:1b`)**, **`systemd` service**, **problems faced**, ani **5 screenshots** sagal kahi EWB guide nusar add kelay:

```markdown
# Local AI-Powered CRUD API

A local AI-powered Notes CRUD and AI Q&A API built with **FastAPI**, **SQLite**, and **Ollama (`llama3.2:1b`)**, deployed as a Linux **`systemd` service** inside WSL2 (Ubuntu).

## 🚀 Project Overview
This project was developed to fulfill the **EWB Python with AI Batch 4** mini-project requirements. It provides a completely offline backend that supports full CRUD operations for notes (with automatic AI summary generation) as well as a dedicated local AI question-answering endpoint with persistent conversation history stored in SQLite.

## 🛠️ Tech Stack
- **Backend Framework:** FastAPI, Uvicorn
- **Database:** SQLite (with SQLAlchemy ORM)
- **Local AI Engine:** Ollama (`llama3.2:1b`)
- **Environment:** Ubuntu (WSL2) via VS Code
- **Deployment:** Linux `systemd` background service (`local-ai-api.service`)
- **Version Control:** Git & GitHub

## ✨ Features
- Full **CRUD** operations (`POST`, `GET` all, `GET` by ID, `PUT`, `DELETE`) for notes with proper `404` error handling
- Automatic **one-sentence AI summary generation** on note creation and updates via local Ollama API
- **Local AI Q&A (`POST /ai/ask`)** powered by `llama3.2:1b` running locally on Ollama
- **Persistent AI History (`GET /ai/history`)** storing every asked question and generated answer in SQLite (`notes.db`)
- Data persists across application restarts
- Interactive API documentation powered by **Swagger UI** (`/docs`)
- Runs continuously in the background as an enabled Linux **`systemd` service** with automatic restart

## 📂 Project Structure
```text
local-ai-api/
├── app/
│   ├── __init__.py
│   ├── ai.py          # Ollama API integration (generate_summary & ask_ai)
│   ├── database.py    # SQLite database engine & session setup
│   ├── main.py        # FastAPI application, CRUD & AI endpoints
│   ├── models.py      # SQLAlchemy Note & AIHistory models
│   └── schemas.py     # Pydantic request/response schemas
├── screenshots/       # 5 required EWB verification screenshots
├── .gitignore
├── README.md
└── requirements.txt

```

## 🔌 API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health check (verifies the API is running) |
| `POST` | `/notes/` | Create a new note and auto-generate an AI summary |
| `GET` | `/notes/` | Retrieve all notes |
| `GET` | `/notes/{note_id}` | Retrieve a specific note by ID (`404` if not found) |
| `PUT` | `/notes/{note_id}` | Update a note and regenerate its AI summary (`404` if not found) |
| `DELETE` | `/notes/{note_id}` | Delete a note by ID (`404` if not found) |
| `POST` | `/ai/ask` | Send a question to local Ollama (`llama3.2:1b`) and save the Q&A to SQLite |
| `GET` | `/ai/history` | Retrieve all previously asked questions and answers from SQLite |

## ⚙️ Setup & Installation

### 1. Clone the Repository & Activate Virtual Environment

```bash
git clone [https://github.com/sanikagundakar9-alt/local-ai-api.git](https://github.com/sanikagundakar9-alt/local-ai-api.git)
cd local-ai-api
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

```

### 2. Ensure Local Ollama Model is Running

```bash
ollama pull llama3.2:1b
ollama serve

```

### 3. Run the Application (Development)

```bash
uvicorn app.main:app --reload

```

Open **`http://127.0.0.1:8000/docs`** in your browser to test all endpoints using Swagger UI.

## 🐧 Linux `systemd` Service Deployment

The API is configured to run as a managed background service at `/etc/systemd/system/local-ai-api.service` with automatic restart (`Restart=always`, `RestartSec=5`).

```bash
sudo systemctl daemon-reload
sudo systemctl enable local-ai-api
sudo systemctl start local-ai-api
sudo systemctl status local-ai-api

```

To restart the service after code updates:

```bash
sudo systemctl restart local-ai-api

```

To view live logs and requests:

```bash
sudo journalctl -u local-ai-api -n 20 --no-pager

```

## 🐛 Problems Faced & Solutions

1. **`ImportError: cannot import name 'generate_summary' from 'app.ai'`:** Initially occurred because `app/ai.py` was not saved in VS Code before starting Uvicorn. Saving the file resolved the reload issue immediately.
2. **Git Identity Configuration:** Git prompted for `user.name` and `user.email` on the first commit in WSL, which was fixed by setting global Git configuration values.
3. **Swagger UI Request Editing:** Needed to click **Try it out** before editing the JSON request body in `/docs`.
4. **Adding EWB-Required AI Q&A History:** Extended the initial notes-only CRUD API by adding the `AIHistory` SQLAlchemy model, Pydantic schemas, `ask_ai()` function, and `/ai/ask` + `/ai/history` endpoints.

## 📸 Screenshots

All verification screenshots are saved in the `screenshots/` folder:

1. **<img width="1109" height="366" alt="image" src="https://github.com/user-attachments/assets/d0dedb75-2dcb-4094-9a24-636313b1982d" />
** Ollama model (`llama3.2:1b`) and successful AI response
2. **<img width="1886" height="910" alt="image" src="https://github.com/user-attachments/assets/678bc59a-ec80-4eb1-8cf2-7f02604fa24b" />
** Swagger UI (`/docs`) showing CRUD endpoints
3. **<img width="1908" height="963" alt="image" src="https://github.com/user-attachments/assets/dca4404f-44a9-4f9e-953a-0bfb43402d0e" />
:** `POST /ai/ask` response and `GET /ai/history` showing saved Q&A
4. **<img width="1096" height="369" alt="image" src="https://github.com/user-attachments/assets/b0678787-37f1-484f-bb57-5e79527e50ec" />
** `systemd` service status (`active (running)` and enabled) after restart
5. **<img width="1094" height="607" alt="image" src="https://github.com/user-attachments/assets/b56e5932-fa3a-4215-a2da-e7288a9a52d1" />
** `journalctl` logs showing API requests

## 👩‍💻 Author

**Sanika Gundakar**

GitHub: [@sanikagundakar9-alt](https://www.google.com/search?q=https://github.com/sanikagundakar9-alt)

Repository: [https://github.com/sanikagundakar9-alt/local-ai-api](https://www.google.com/search?q=https://github.com/sanikagundakar9-alt/local-ai-api)

```

Ha `README.md` madhe paste karun `Ctrl + S` ne save kar, ani GitHub var push karaycha asel tar terminal madhe fakt hi command run kar:
```bash
git add README.md && git commit -m "Update README.md with complete EWB documentation" && git push

```
