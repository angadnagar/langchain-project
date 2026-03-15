# LangChain AI Project

A hands-on project exploring core concepts of **LangChain and AI agent development** using Python.
This repository demonstrates how to build AI-powered systems with **tools, agents, memory, structured outputs, and middleware**.

The goal of this project is to understand how modern **LLM-powered applications** work internally and how to integrate them into real-world applications.

---

## Project Structure

```
LANGCHAIN-PROJECT
│
├── generative-ai/
│   ├── 1.langchainintro.ipynb
│   ├── 2.tools.ipynb
│   ├── 3.agent.ipynb
│   ├── 4.agentwithmultipletools.ipynb
│   ├── 5.messages.ipynb
│   ├── 6.structuredoutput.ipynb
│   ├── 7.memory.ipynb
│   └── 8.middleware.ipynb
│
├── main.py
├── requirements.txt
├── pyproject.toml
├── README.md
└── .gitignore
```

Each notebook demonstrates a key LangChain concept used when building LLM applications.

---

## Concepts Covered

### 1. LangChain Introduction

* Understanding LangChain architecture
* Working with LLMs
* Prompt templates

### 2. Tools

* Creating custom tools
* Tool calling with LLMs
* Integrating external functions

Example:

```python
from langchain.tools import tool

@tool
def get_weather(location: str) -> str:
    """Get the weather at a location"""
    return f"It's sunny in {location}"
```

---

### 3. Agents

* Creating AI agents
* Letting models decide which tools to call
* Dynamic reasoning with LLMs

---

### 4. Agent with Multiple Tools

* Multi-tool agent workflows
* Tool selection logic
* Building complex AI pipelines

---

### 5. Messages

* System messages
* Human messages
* AI messages
* Conversation structure

---

### 6. Structured Output

* Generating structured responses
* JSON output from LLMs
* Schema validation

---

### 7. Memory

* Short-term memory
* Conversation memory
* Maintaining chat context

---

### 8. Middleware

* Intercepting agent execution
* Logging and debugging
* Custom processing layers

---

## Tech Stack

* Python
* LangChain
* OpenAI / LLM APIs
* Jupyter Notebook
* UV / pip package management

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/langchain-project.git
cd langchain-project
```

### 2. Create virtual environment

```bash
python -m venv .venv
```

Activate environment:

**Windows**

```bash
.venv\Scripts\activate
```

**Mac/Linux**

```bash
source .venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Add Environment Variables

Create a `.env` file:

```
OPENAI_API_KEY=your_api_key_here
```

---

### 5. Run the project

```bash
python main.py
```

or open the notebooks:

```
generative-ai/*.ipynb
```

---

## Learning Goals

This project focuses on understanding how to:

* Build AI agents
* Integrate tools with LLMs
* Maintain conversation memory
* Generate structured outputs
* Build modular AI pipelines

---
