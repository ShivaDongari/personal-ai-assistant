# Personal AI Assistant

> **This is an early learning project and is no longer developed.**

A small command-line assistant that chats through a language model running on your own computer and keeps simple notes and to-dos. I built it during an AI training program to learn how to connect an LLM to an application.

## What works today

- Chat with a local model through [Ollama](https://ollama.com), with the conversation kept in memory
- Notes and to-dos through commands, saved to local files

| Command | What it does |
|---|---|
| `/note <text>` | Save a note |
| `/notes` | Show all notes |
| `/todo <text>` | Add a to-do |
| `/todos` | Show all to-dos |
| `/done <number>` | Mark a to-do as done |
| `/clear` | Start a new conversation |
| `/help` | Show the commands |
| `quit` | Exit |

## What I would build next

The next step would be for the model to turn plain language, such as "remind me to pay rent on the 1st", into structured tasks. The format is designed in [docs/action-schema.md](docs/action-schema.md), but the model doesn't use it yet, so normal messages are chat only.

## Run it

You need Python 3 and Ollama.

```bash
ollama pull llama3
git clone https://github.com/ShivaDongari/personal-ai-assistant.git
cd personal-ai-assistant
pip install -r requirements.txt
python app.py
```

Set `OLLAMA_MODEL` in a `.env` file to use a different model. The notes and to-do commands work without Ollama.

## Project structure

```
app.py                     command loop, notes and to-dos
src/llm/openai_client.py   calls the local model
docs/                      architecture and planned action format
```
