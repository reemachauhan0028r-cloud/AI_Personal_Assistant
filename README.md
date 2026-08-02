# 🤖 AI Personal Assistant

A lightweight Flask web app that acts as your personal assistant — answer any question, and summarize emails — powered by the OpenAI API.

## Overview

This app provides a simple web interface with two tools: a general-purpose Q&A assistant and an email summarizer. Both are powered by OpenAI's Responses API.

## Features

- 💬 **Ask Anything** — a general-purpose assistant that answers any question you type
- ✉️ **Summarize Email** — paste in an email and get a concise 2–3 sentence summary
- ⚡ Simple Flask backend with two REST endpoints (`/ask`, `/summarize`)
- 🖥️ Clean, minimal web UI with async fetch requests and loading indicators

## Tech Stack

| Component | Technology |
|---|---|
| Backend framework | Flask |
| AI | OpenAI API (Responses API) |
| Config | python-dotenv |
| Frontend | HTML, CSS, vanilla JavaScript |

## Project Structure

> ⚠️ Note: in the current repo, the application files live inside `.vscode/` rather than the project root. You may want to move `main.py`, `static/`, and `templates/` up to the top level for a cleaner structure.

```
AI_Personal_Assistant/
└── .vscode/
    ├── main.py               # Flask app: routes for /ask and /summarize
    ├── static/
    │   └── style.css          # App styling
    ├── templates/
    │   └── index.html         # Web UI (Ask + Summarize forms)
    └── .env                    # Environment variables (OPENAI_API_KEY) — DO NOT COMMIT
```

> ⚠️ **Security note:** A `.env` file containing an API key was found committed in this repo. Rotate that key immediately in your OpenAI dashboard, then remove the file from git tracking (see setup below).

### Installation

```bash
git clone https://github.com/reemachauhan0028r-cloud/AI_Personal_Assistant.git
cd AI_Personal_Assistant
pip install flask python-dotenv openai
```

### Configuration

Create a `.env` file in the project root (do **not** commit this file):

```
OPENAI_API_KEY=your_api_key_here
```

### Run the App

```bash
python main.py
```

Then open **http://localhost:5000** in your browser.

## API Usage

### `POST /ask`

**Form data:** `question` — the question to ask the assistant.

**Response:**
```json
{
  "response": "The assistant's answer."
}
```

### `POST /summarize`

**Form data:** `email` — the email text to summarize.

**Response:**
```json
{
  "response": "A 2-3 sentence summary of the email."
}
```

