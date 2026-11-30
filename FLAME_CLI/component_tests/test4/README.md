# Test 4: Autonomous assistant

Test 4 is the complete staged prototype: it adds tool calling, persistent memory, fast/heavy model routing, consensus generation, and command/file safety controls.

## Files

- `main.py`: CLI shell, slash commands, context assembly, tool-call loop, routing, consensus, and diagnostic retries.
- `core/llm_client.py`: model discovery, alias resolution, chat-completion wrappers, Qwen stop settings, and DeepSeek tag cleanup.
- `core/router.py`: lightweight code/heavy markers plus semantic model routing.
- `core/memory.py`: thread-safe JSON preference storage and safe context trimming.
- `tools/`: command execution, file operations, memory tool wrappers, and tool registration.
- `memory.json`: persistent preference data created under this stage directory.
- `data/`: retained data directory for stage-local databases/artifacts.

## Execution flow

1. `main.py` initializes memory, tool dispatcher, LLM client, and router.
2. A prompt is routed automatically or through a model command.
3. The current memory and strict system prompt are injected into chat history.
4. The model may return normal text or `tool_calls`.
5. Tool calls are dispatched, their JSON results are appended as `tool` messages, and the model gets another turn.
6. The loop permits up to five diagnostic turns and stops with an error if this limit is reached.

## Commands

- `/memory` displays persisted preferences.
- `/clear` removes session conversation context.
- `/heavy`, `/coder`, `/reasoning`, `/fast`, or `/gemma` run one prompt with an inline model alias.
- `/model <alias>` or `/use <alias>` locks the session model.
- `/auto` releases a model lock.
- `/lock` and `/unlock` control the current lock.
- `/consensus <prompt>` generates a draft and then refines it with a second model.
- `exit` or `quit` ends the process.

## Safety model

File tools reject paths outside the test4 project root. Command execution rejects dangerous patterns, requires interactive approval, resolves working directories inside the project root, and applies a timeout. These controls reduce risk but do not make arbitrary shell execution safe; user confirmation and sandbox boundaries remain important.
