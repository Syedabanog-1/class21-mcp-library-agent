

https://github.com/user-attachments/assets/fc231f07-17f9-482f-af96-30d69913c63a


# MCP Library Server with AI Agent

A Model Context Protocol (MCP) based library management system with an AI agent powered by Claude.

## Project Structure

```
class21/
├── server.py              # MCP Library Server
├── client.py              # FastMCP Client (direct tool calls)
├── agents_client/
│   ├── main.py            # AI Agent using Claude via LiteLLM
│   └── .env               # API Keys (not pushed to GitHub)
├── data/
│   ├── books.json         # Library books data
│   └── rules.json         # Library rules
└── pyproject.toml         # Project dependencies
```

## Features

- **MCP Server** — Exposes library tools, resources, and prompts via MCP protocol
- **Resources** — Read all books, single book by ID, library rules
- **Tools** — Issue and return books
- **Prompts** — Book recommendations by genre, overdue notices
- **AI Agent** — Claude-powered agent that uses MCP tools to manage books

## Setup

### 1. Install dependencies

```bash
uv sync
```

### 2. Create `.env` file inside `agents_client/`

```
ANTHROPIC_API_KEY=your_anthropic_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
```

## Running the App

### Step 1 — Start the MCP Server

```bash
uv run server.py
```

### Step 2 — Run the AI Agent (in a new terminal)

```bash
uv run agents_client/main.py
```

### Optional — Run the direct FastMCP Client

```bash
uv run client.py
```

## How It Works

```
agents_client/main.py
       │
       ▼
  Claude Agent (claude-haiku-4-5 via LiteLLM)
       │
       ▼
  MCP Server (http://localhost:8000/sse)
       │
       ├── issue_book(book_id)
       └── return_book(book_id)
```

1. The MCP server starts and exposes library tools over SSE
2. The AI agent connects to the MCP server
3. The agent uses Claude to understand requests and call the right tools
4. Results are returned as natural language responses

## Example Output

```
--- Issuing Book 1 ---
'Atomic Habits' (Book ID: 1) has been checked out.

--- Issuing Book 1 Again ---
The book is already issued and cannot be checked out again.

--- Returning Book 1 ---
'Atomic Habits' has been successfully returned.
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `fastmcp` | MCP server framework |
| `openai-agents` | Agent framework |
| `litellm` | Route to Claude/Anthropic |
| `anthropic` | Claude AI SDK |
| `python-dotenv` | Load environment variables |
