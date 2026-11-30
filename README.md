# FLAME-AI Assistant

FLAME is a local, terminal-based AI assistant framework that runs through an OpenAI-compatible Lemonade server. Its source is organized as progressively complete component tests, allowing chat, routing, memory, and tool use to be studied and run independently.

## Project structure

| Path | Purpose |
|---|---|
| `component_tests/` | Staged standalone implementations from basic chat to autonomous tools |
| `component_tests/test1/` | Basic local chat |
| `component_tests/test2/` | Intent classification and model routing |
| `component_tests/test3/` | Rich terminal UI and SQLite memory |
| `component_tests/test4/` | Tool calling, JSON memory, consensus mode, and safety guards |
| `component_tests/component_tests/` | Nested mirror/copy of the staged test directories |

The stage directories are the primary documentation and runnable examples. Read the README in each stage for file-level implementation details.

## Requirements

The test stages require Python and the packages used by the code, including:

- `openai`
- `rich`
- Lemonade or another OpenAI-compatible local server

Install packages as needed, for example:

```powershell
pip install openai rich
```

Test 4 uses model discovery and additional tool behavior but does not require a separate web framework or database server.

## Running

Start Lemonade first, confirm the configured endpoint and model names, then run a stage:

```powershell
cd component_tests\test4
python main.py
```

Test 4 is the most complete stage. It accepts normal prompts, model aliases, and slash commands such as `/memory`, `/clear`, `/consensus`, `/lock`, and `/unlock`.

