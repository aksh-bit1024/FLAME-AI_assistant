# Test 2: Semantic model routing

This stage adds a model router in front of the basic chat client.

## Files

- `main.py`: terminal loop and chat history.
- `core/llm_client.py`: local chat-completion client.
- `core/router.py`: classifies prompts and maps intents to models.

## Routing behavior

`ModelRouter` asks a local model to classify each prompt as one of:

- `CODING`
- `SCHEDULE`
- `FILE_MGMT`
- `GENERAL`

Coding requests use `Qwen2.5-Coder-7B-Instruct-Hybrid`; schedule, file-management, and general requests use `gemma4-it-e4b-FLM`. Unknown or failed classifications fall back to `GENERAL`.
