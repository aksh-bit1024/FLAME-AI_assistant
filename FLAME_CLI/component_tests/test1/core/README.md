# Test 1 core

## `llm_client.py`

Wraps the OpenAI Python SDK:

- Configures base URL, API key, and default model.
- Sends `chat.completions.create()` requests.
- Accepts an optional model override and temperature.
- Returns response text or an error message.

This folder intentionally contains no routing or memory logic; those concerns are introduced in later stages.
