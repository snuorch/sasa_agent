# sasa_agent

sasa_agent è un AI Agent scritto in Python basato su LangChain,
progettato per eseguire task automatici, utilizzare tool esterni e
automatizzare workflow tramite Large Language Models (LLM).

## Descrizione

**sasa_agent** è un agente AI che utilizza LangChain per orchestrare
Large Language Models e tool personalizzati, consentendo di
automatizzare operazioni, interrogare API, eseguire task e creare
workflow intelligenti.

## Features

-   Tool Calling Agent
-   Integrazione con LLM (OpenAI, Azure OpenAI, ecc.)
-   Architettura estendibile
-   Tool personalizzati
-   Automazione task
-   Base per sistemi multi-agent

## Requisiti

-   Python 3.11+
-   pip
-   Virtual environment
-   API Key OpenAI

## Installazione

git clone https://github.com/snuorch/sasa_agent.git\
cd sasa_agent

python3 -m venv .venv\
source .venv/bin/activate

pip install -r requirements.txt

## Configurazione

Creare un file `.env`:

OPENAI_API_KEY=your_api_key_here\
MODEL_NAME=gpt-4o\
TEMPERATURE=0

## Avvio

python main.py

## Roadmap

-   [ ] Memory
-   [ ] Web search
-   [ ] FastAPI
-   [ ] Docker
-   [ ] Kubernetes

## Licenza

MIT

## Autore

snuorch
