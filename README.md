sasa_agent

AI Agent in Python basato su LangChain per automazione task, tool calling e integrazione con servizi esterni.

Descrizione

sasa_agent è un agente AI costruito con LangChain che consente di eseguire task automatici utilizzando Large Language Models (LLM) e tool personalizzati.

Il progetto può essere utilizzato come base per sviluppare:

AI agent autonomi

Workflow automatizzati

Integrazione con API

Automazione di operazioni su file, database o web

Sistemi multi-agent

L'obiettivo del progetto è fornire una struttura semplice ed estendibile per la creazione di agenti AI personalizzati.

Features

Tool Calling Agent

Integrazione con OpenAI / LLM

Architettura modulare

Estensione tramite tool personalizzati

Possibilità di aggiungere memory

Automazione workflow

Base per sistemi multi-agent

Requisiti

Python 3.11 o superiore

pip

API Key OpenAI (o altro provider LLM)

Virtual environment consigliato

Installazione
1. Clonare il repository
git clone https://github.com/snuorch/sasa_agent.git
cd sasa_agent
2. Creare ambiente virtuale
Mac / Linux
python3 -m venv .venv
source .venv/bin/activate
Windows
python -m venv .venv
.venv\Scripts\activate
3. Installare dipendenze
pip install -r requirements.txt
Configurazione

Creare un file .env nella root del progetto:

OPENAI_API_KEY=your_api_key_here

Eventuali altre variabili:

MODEL_NAME=gpt-4o
TEMPERATURE=0
Avvio del progetto
python main.py
Struttura del progetto

Struttura base del progetto:

sasa_agent/
│
├── main.py
├── requirements.txt
├── README.md
├── .env
└── .venv/

Struttura futura consigliata:

sasa_agent/
│
├── main.py
├── agent/
│   ├── agent.py
│   ├── tools.py
│   └── memory.py
│
├── config/
│   └── settings.py
│
├── prompts/
│   └── system_prompt.txt
│
├── requirements.txt
├── README.md
├── .env
└── Dockerfile
Esempio Tool LangChain

Esempio di tool personalizzato:

from langchain.tools import tool
import datetime

@tool
def get_current_time():
    """Restituisce data e ora corrente"""
    return str(datetime.datetime.now())

I tool possono essere utilizzati dall'agente per eseguire operazioni specifiche.

Come funziona l'Agent

Il flusso tipico è:

L'utente invia una richiesta

L'agente analizza la richiesta

Decide se usare un tool

Esegue il tool

Analizza il risultato

Restituisce la risposta finale

Questo processo è chiamato Tool Calling Agent.

Roadmap

Sviluppi futuri del progetto:

 Memory

 Web search tool

 Database tool

 File system tool

 FastAPI API

 Web UI

 Docker

 Docker Compose

 Kubernetes deploy

 Multi-agent system

 Scheduler task automatici

 Logging e monitoring

Tecnologie utilizzate

Python

LangChain

OpenAI API

dotenv

FastAPI (future)

Docker (future)

Kubernetes (future)

Esempio requirements.txt

Esempio dipendenze:

langchain
langchain-openai
langchain-community
python-dotenv
openai
tiktoken
Contributi

Le pull request sono benvenute.
Per modifiche importanti aprire prima una issue per discuterne.

Licenza

MIT License

Autore

Progetto sviluppato da snuorch
