# Test 4 tools

This package exposes OpenAI-compatible function schemas and executes approved tool calls.

| File | Responsibility |
|---|---|
| `dispatcher.py` | Registers tools and routes `(name, arguments)` to Python callables |
| `system.py` | Interactive, timeout-controlled shell execution inside the project root |
| `files.py` | Sandboxed read, write/append, and directory-list operations |
| `memory_tool.py` | Function schemas and wrappers around the persistent memory manager |

Tool results use a JSON-friendly status structure such as `status`, `error`, `exit_code`, or successful payload fields. The model receives these results and may diagnose failures or retry safely.
