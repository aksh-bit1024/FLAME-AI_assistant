# Test 2 core modules

## `llm_client.py`

Provides the shared OpenAI-compatible chat client used for both normal replies and routing classification.

## `router.py`

Contains `ModelRouter`:

- Sends a restricted system prompt to the LLM.
- Requests classification with low temperature.
- Normalizes the result to uppercase.
- Maps the intent to a Lemonade model name.
- Falls back to the general model on failure.
