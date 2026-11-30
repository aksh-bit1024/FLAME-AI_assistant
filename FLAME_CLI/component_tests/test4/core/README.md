# Test 4 core modules

## `llm_client.py`

`LLMClient` uses the OpenAI SDK against `http://localhost:8000/v1` and discovers available Lemonade models. It:

- Resolves internal aliases such as `coder`, `reasoning`, or `heavy_general`.
- Falls back to discovered or aliased model names.
- Adds stop tokens and token settings for Qwen models.
- Provides an optional tool schema list to chat completions.
- Removes DeepSeek `<think>...</think>` content from visible answers.

## `router.py`

`LLMRouter` uses fast local pattern checks for code and slash commands, then a Gemma router model for semantic classification. It measures routing latency and can return:

- `coder`
- `reasoning`
- `heavy_general`
- `general_default`
- `fast_tool`
