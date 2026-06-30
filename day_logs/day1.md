Day 1 — Environment Setup + First LLM API Call
Goal
Set up the development environment and successfully make a first API call to an LLM, proving the basic plumbing (env vars, API key, virtual environment) works end to end.
What I installed

Python 3.11+ — core language
VS Code — IDE, with Python extension
Git — version control
Virtual environment (venv) — isolated Python environment for this project
groq (pip package) — Python SDK to call Groq's free LLM API
python-dotenv (pip package) — loads environment variables (like API keys) from a .env file instead of hardcoding them

Accounts created

GitHub — for version control and to host the public project repo
Groq (console.groq.com) — free LLM API provider, generated an API key from here

Project structure created
genai-rag-assistant/
├── day_logs/
├── src/
├── data/
├── tests/
├── requirements.txt
├── README.md
└── .gitignore
Step-by-step process followed

Created project folder and the structure above
Created and activated a virtual environment:

   python -m venv venv
   venv\Scripts\activate

Created a public GitHub repo (genai-rag-assistant) and connected local folder to it via git init, git remote add origin ...
Created .gitignore to exclude venv/, .env, __pycache__/ from version control
Signed up on Groq, generated an API key
Created a .env file in the project root containing:

   GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx

Installed dependencies:

   pip install groq python-dotenv

Wrote src/app.py to load the API key and send a test prompt to Groq's LLM, printing the response
Hit and fixed two errors:

Error 1: python-dotenv could not parse statement starting at line 1 — caused by a malformed .env file (wrong format/encoding)
Error 2: GroqError: api_key client option must be set — caused by running the script from inside src/ while .env lived in the project root, so load_dotenv() couldn't find it
Fix: corrected .env formatting (KEY=value, no quotes/spaces) and used Path(__file__).resolve().parent.parent / ".env" to force load_dotenv() to find the file regardless of working directory


Ran the script successfully from project root — received a valid LLM response, confirming API connectivity

Key learnings

.env files must be plain KEY=value format, no quotes or spaces around =
load_dotenv() only looks in the current working directory by default — file location and execution location both matter
Virtual environments isolate project dependencies and avoid polluting global Python install
.gitignore is essential to avoid leaking API keys into a public GitHub repo

app.py - code

from groq import Groq
from dotenv import load_dotenv
import os

load_dotenv()
client = Groq(api_key=os.getenv("GROQ_API_KEY"))

response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "Explain RAG in 3 sentences."}]
)
print(response.choices[0].message.content)