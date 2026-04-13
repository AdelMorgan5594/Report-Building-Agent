# Document Assistant

A multi-agent AI document assistant built with **LangChain** and **LangGraph** for answering questions, summarizing documents, and performing calculations on document-based data.

## Overview

Document Assistant is designed to process and reason over documents using a specialized multi-agent workflow. Depending on the user’s request, the system routes tasks to one of three agents:

- **Q&A Agent** — answers specific questions about document content
- **Summarization Agent** — generates summaries and extracts key points
- **Calculation Agent** — performs document-based mathematical calculations

The assistant also maintains conversation context across turns using persistent state and memory.

## Features

- Intent classification for intelligent request routing
- Multi-agent architecture powered by LangGraph
- Structured outputs with Pydantic schemas
- Document retrieval support
- Tool-based calculations with input validation
- Conversation memory and session persistence
- Support for financial and healthcare document workflows

### Prerequisites
- Python 3.9+
- OpenAI API key

### Installation

1. Clone the repository:
```bash
cd <repository_path>
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file:
```bash
cp .env.example .env
# Edit .env and add your OpenAI API key
```

### Running the Assistant

```bash
python main.py
```


## Project Structure

```text
doc_assistant_project/
├── src/
│   ├── schemas.py        # Pydantic models
│   ├── retrieval.py      # Document retrieval logic
│   ├── tools.py          # Agent tools
│   ├── prompts.py        # Prompt templates
│   ├── agent.py          # LangGraph workflow
│   └── assistant.py      # Main assistant logic
├── sessions/             # Saved conversation sessions
├── main.py               # Application entry point
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation