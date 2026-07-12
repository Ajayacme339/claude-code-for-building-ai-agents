# Claude Code for Building AI Agents

Hands-on notebooks exploring how to build AI agents and multi-agent workflows
with the [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/).
Part of my 100 Days of AI Challenge.

## Notebooks

| Notebook | What it covers |
|----------|----------------|
| `Build_Multi_AI_Agents_Workflows.ipynb` | A multi-agent research pipeline (Researcher → Analyst → Writer) coordinated by a manager, with a Tavily web-search tool and a shared `SQLiteSession`. |
| `AI_Agents_with_Memory.ipynb` | Building agents that retain memory across turns. |
| `finance_advisor_no_memory.ipynb` | A finance-advisor agent without persistent memory. |
| `finance_advisor_with_memory.ipynb` | The same advisor extended with session memory. |

## Setup

1. Install dependencies:

   ```bash
   pip install openai-agents requests python-dotenv pydantic ipython
   ```

2. Create a `.env` file from the template and add your keys:

   ```bash
   cp .env.example .env
   ```

   You'll need:
   - `OPENAI_API_KEY` — from https://platform.openai.com/
   - `TAVILY_API_KEY` — from https://tavily.com/ (used for the web-search tool)

3. Open any notebook and run **Kernel → Restart & Run All**.

## Note

The real `.env` file is git-ignored and never committed. Keep your API keys private.
