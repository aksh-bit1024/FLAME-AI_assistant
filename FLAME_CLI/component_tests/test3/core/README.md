# Test 3 core modules

## `llm_client.py`

Sends chat completion requests to Lemonade and returns the model response text.

## `router.py`

Classifies prompts and selects a model through the model mapping used in Test 2.

## `memory.py`

Defines `MemoryManager`, backed by SQLite:

- Creates `preferences(key, value)`.
- Stores arbitrary JSON-serializable values.
- Retrieves preferences with defaults.
- Trims chat history while retaining the system prompt.
